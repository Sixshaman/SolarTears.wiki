# Scene
I'm writing this article because I want to be able to easily remember how everything works.

There's a core scene class (`Scene`) and the renderable subsystems ("renderable scene"). At the time of writing, there are 4 renderable scene classes:  
`BaseRenderableScene`     — common data and methods for all rendering APIs;  
`ModernRenderableScene`   — common data and methods for D3D12 and Vulkan rendeing APIs;  
`D3D12::RenderableScene`  — specific data and methods to draw D3D12 scenes;  
`Vulkan::RenderableScene` — specific data and methods to draw Vulkan scenes;  
  
There are also plans to add `ClassicRenderableScene` class with common data and methods for OpenGL and D3D11 APIs, and `OGL::RenderableScene` + `D3D11::RenderableScene classes` for these specific APIs.

Most of the data different to D3D12 and Vulkan scenes only differs in data type, i.e. Vulkan scene has the list of textures as `std::vector<VkImage>`, and D3D12 scene has the list of textures as `std::vector<wil::com_ptr<ID3D12Resource1>>`.

## Core scene
The `Scene` class is the core system that binds together different possible components — input, rendering, potentially sound, physics, and animation. The class doesn't handle these specific tasks, it tells the subsystems to do it.

The `Scene` class stores the list of objects. Each object has a unique id, a location in the scene and the handles to the object components in different scene subsystems:
```cpp
struct SceneObject
{
	const uint64_t Id;

	SceneObjectLocation Location;

	RenderableSceneObjectHandle RenderableHandle;
};
```

The `SceneObjectLocation` is defined as a combination of the position, uniform scale and a rotation quaternion:
```cpp
struct SceneObjectLocation
{
	DirectX::XMFLOAT3 Position;
	float             Scale;
	DirectX::XMFLOAT4 RotationQuaternion;
}
```

It also has the methods to align the principal object axes with specific directions.


Besides the list of objects, `Scene` class also contains the camera parameters:
```cpp
PinholeCamera mCamera;
```

Thes `PinholeCamera` class defines the projection parameters of the camera — FOV, aspect ratio and near and far planes. It doesn't define the camera position, because the camera itself is treated just like any other scene object, with the special reserved `Id`. So to construct the view matrix needed to update per-frame data in the renderable component, the `Scene` class calculates it from the location of the object with `Camera` id.

Another thing the `Scene` class stores is, of course, the renderable subsystem pointer:
```cpp
BaseRenderableScene* mRenderableComponentRef;
```

Each frame the scene first processes the controls and updates the camera position based on the inputs. Next, it updates its subsystems in order. 

For now, the only subsystem to update is the renderable scene. Two things need to be updated: per-frame data and per-object data. These things get sent to the renderable scene one after another.


## RenderableSceneObjectHandle
To link the core scene objects with their renderable info, the `RenderableSceneObjectHandle` data type exists. It's defined as a 32-bit number where top 4 bits describe the object type (static mesh, non-static mesh, light, etc.), and the rest 28 bits define the renderable object id.

The renderable object id is guaranteed to be equal to per-object data index specific to the renderable scene. As such, it's directly used to update the object data, without any additional calculation. There's also a default value, 0x0fffffff, which describes and "invalid object handle". Every non-renderable `SceneObject` instance will have this default value for its `RenderableSceneObjectHandle`.

`RenderableSceneObjectHandle` is defined as a template type for the possibility of extending it to 64 bits.

## BaseRenderableScene
`BaseRenderableScene` contains the base logic and data types for rendering APIs. The most inner data piece is the list of renderable submeshes:

```cpp
std::vector<SceneSubmesh> mSceneSubmeshes; //All submeshes registered in scene
```

Each submesh stores the info needed for a single draw call:

```cpp
//Describes the info for a single drawcall
struct SceneSubmesh
{
	uint32_t IndexCount;    //Index count to draw
	uint32_t FirstIndex;    //First index in the index buffer to draw
	int32_t  VertexOffset;  //First vertex in the vertex buffer to draw
	uint32_t MaterialIndex; //The per-scene material index to apply to the mesh
};
```

Some scene objects can contain multiple submeshes with different materials. I.e. a building can be constucted from a submesh with concrete material and a submesh with glass material. To describe a composite object, another structure is used:

```cpp
//Describes a single composite object
struct SceneMesh
{
	uint32_t PerObjectDataIndex;    //The index of the object data for the drawcall
	uint32_t InstanceCount;         //The instance count of the mesh
	uint32_t FirstSubmeshIndex;     //The start of the submesh span in mSceneSubmeshes
	uint32_t AfterLastSubmeshIndex; //The end of the submesh span in mSceneSubmeshes
};
```

It consists of the per-object data index, instance count, and a submesh span. Each mesh can have multiple instances to draw things like trees or gravestones. The instance count is stored per-mesh instead of per-submesh because it's likely that all parts of the object are instanced.

The `PerObjectDataIndex` member corresponds to the value of the `RenderableSceneObjectHandle` for the mesh.

`BaseRenderableScene` stores all meshes in a single array:

```cpp
std::vector<SceneMesh> mSceneMeshes; //All meshes registered in scene
```


All meshes in scene are divided to static non-instanced, static instanced, and non-static. Non-static meshes are assumed to constantly change their location, and their object data has to be uploaded to GPU every time it happens. Static instanced meshes only need to upload their location to the GPU once, so they can store it in the fast GPU-local memory. Finally, static non-instanced meshes don't have to store geometry separately from location at all, and their positional data can be baked directly into geometry.

`BaseRenderableScene` stores different mesh arrays in separate spans pointing to `mSceneMeshes`:
```cpp
Span<uint32_t> mStaticMeshSpan;          //Meshes that never move and have the positional data baked into vertices
Span<uint32_t> mStaticInstancedMeshSpan; //Meshes that never move and have the positional data potentially stored in fast immutable memory
Span<uint32_t> mRigidMeshSpan;           //Meshes that move and have the positional data stored in CPU-visible memory
```


The materials define how the light interacts with a surface during rendering. The material struct is defined as
```cpp
struct RenderableSceneMaterial
{
	uint32_t TextureIndex;
	uint32_t NormalMapIndex;
};
``` 


The per-object data is just the world matrix of the mesh:
```cpp
struct PerObjectData
{
	DirectX::XMFLOAT4X4 WorldMatrix;
};
```

`BaseRenderableScene` provides `PackObjectData` method to transform object location (position + scale + rotation quaternion) to per-object data (world matrix).


Now suppose we want to draw the multiple-instanced mesh. Each instance of the mesh has the same number of submeshes and same submesh geometries, but a different location and different submesh materials. We want to be able to refer to the object data for all mesh instances with a single `PerObjectDataIndex`, and to all different materials for a submesh with a single `MaterialIndex`.

Referring to the object data can be done with storing the data for multiple instances linearly and making `PerObjectDataIndex` refer to the data for the first instance only. The other data can be obtained by adding the instance index:


With all this information, the pseudocode to draw a mesh instance by instance would be something like:
```cpp
void DrawMesh(const SceneMesh& mesh)
{
    for(uint32_t submeshIndex = mesh.FirstSubmeshIndex; submeshIndex < mesh.AfterLastSubmeshIndex; submeshIndex++)
    {
        const SceneSubmesh& submesh = mSceneSubmeshes[submeshIndex];
        for(uint32_t instanceIndex = 0; instanceIndex < mesh.InstanceCount; instanceIndex++)
        {
            CopyObjectDataToObjectBuffer(mObjectDatas[mesh.PerObjectDataIndex + instanceIndex]);
            CopyMaterialDataToMaterialBuffer(mMaterials[submesh.MaterialIndex + instanceIndex]);
    
            DrawIndexedGeometry(submesh.IndexCount, submesh.FirstIndex, submesh.VertexOffset);
        }
    }
}
```

The difference between buffers for static instanced meshes and rigid meshes can either be solved using the GPU descriptors instead of direct buffer addresses, or calculate different buffer initial offset depending on the type of the mesh.


Besides per-object data, per-frame data is also defined. It consists of combined view-projection matrix:
```cpp
struct PerFrameData
{
	DirectX::XMFLOAT4X4 ViewProjMatrix;
};
```

`BaseRenderableScene` provides `PackFrameData` method to transform camera location (position + scale + rotation quaternion) and its projection matrix to per-frame data.


## ModernRenderableScene
The rendering approach in modern APIs shares some common elements regarding uniform data updates and storage:
— For better performance, the uniform data should be sub-allocated from a single buffer instead of creating a new buffer for each object;
— The uniform data can be persistently mapped onto RAM;
— The data in buffers has to be aligned to specific offsets;
— The data can't be uploaded to the parts of the buffer still used by GPU.

As such, `ModernRenderableScene` contains the common logic to handle these features.

First of all, it assumes that all uniform data frequently uploaded to GPU (frame data, per-object data for non-static-objects) is stored in a single large buffer. This buffer is assumed to be big enough to store the data for all frames in flight. The number of frames in flight is chosen in compile-time in the file RenderingUtils.hpp:

```cpp
//3 frames in flight for modern scenes is good enough
constexpr uint32_t InFlightFrameCount = 3;
```

Note that even though `ModernRenderableScene` actively uses the concept of multiple frames in flight, it never actually refers to the number in the class members.

Next, the large buffer for uniform data updates is further assumed to be persistently mapped into RAM. `ModernRenderableScene` stores the pointer to the start of the mapped buffer data:
```cpp
//Persistently mapped pointer into host-visible constant buffer data
void* mSceneConstantDataBufferPointer;
```

Since the data has to be aligned to specific offsets _(with different alignments for different APIs and GPU)_, the aligned data size is stored to simplify the address calculation:
```cpp
//Single-object constant buffer sizes, with respect to alignment
uint32_t mObjectChunkDataSize;
uint32_t mFrameChunkDataSize;
uint32_t mMaterialChunkDataSize;
```

Here `mObjectChunkDataSize` is the size of per-object data plus uniform data alignment, `mFrameChunkDataSize` is the size of per-frame data plus uniform data alignment, `mMaterialChunkDataSize` is the size of material data plus uniform data alignment. These values are only assigned once in the class constructor.

Since GPU-local data (materials and static object data) is not backed up in RAM, we need to store the size of the data explicitly:
```cpp
//GPU-local constant buffer data sizes
uint64_t mMaterialDataSize;
uint64_t mStaticObjectDataSize;
```
This information is also used to find the number of materials and static instanced objects in numerous cases, since this information isn't stored anywhere either.


To update the per-frame data, `ModernRenderableScene` provides `UpdateFrameData()` method:
```cpp
void UpdateFrameData(const FrameDataUpdateInfo& frameUpdate, uint64_t frameNumber) override final;
```

It accepts the frame data info (camera location and projection matrix) and the frame number. To update the data, it simply calculates the offset from `mSceneConstantDataBufferPointer` to the data for the current frame, calls `BaseRenderableScene::PackFrameData()` to construct a single `PerFrameData` structure, and `memcpy`s it to the mapped memory. This happens every frame, so there's no need to worry that GPU will see old data.


The algorithm to update the non-static per object data is much more sophisticated. First of all, there's no reason to upload the object data update if the object hasn't moved in the present frame. However, the recently data should persist for multiple frames, to update the portions of the buffer for all frames in flight. Second, in the case the object *does* move for several frames in a row, the persisted data should be updated too.

The traditional approach to mitigate these problems is to keep the dirty frames count within each object. In the case of object update the dirty frame count for the object resets to the number of frames in flight. Each frame the dirty frame count for each object is checked and if it's not zero, it decrements and the data gets copied into mapped memory.

I don't like this approach. It requires storing a small extra number, thrashing the beauty of the data alignment. Plus it requires making ugly checks each frame. I present another way to do it.

The algorithm uses several helper members. First, we obviously need a copy of the data to be uploaded to GPU. Since the number of updates can be quite small compared to the total number of objects in the scene, we create two lists. One list holds the data itself to be uploaded, another holds the indices of the meshes that the data corresponds to:

```cpp
//The rigid object data indices to update in the current frame, sorted. Used immediately each frame for rendering after updating
std::vector<uint32_t> mCurrFrameRigidMeshUpdateIndices;

//The object data that is gonna be uploaded to GPU. The elements in mCurrFrameDataToUpdate correspond to elements in mCurrFrameRigidMeshUpdateIndices
std::vector<PerObjectData> mCurrFrameDataToUpdate;
```

The algorithm is built in such a way that `mCurrFrameRigidMeshUpdateIndices` always gets filled sorted by object index. It's not necessary, but it helps with cache coherence.

With these data structures, the updating is trivial:
```cpp
uint32_t frameResourceIndex = frameNumber % Utils::InFlightFrameCount;
for(uint32_t updateIndex = 0; updateIndex < currFrameUpdateCount; updateIndex++)
{
	uint32_t meshIndex = mCurrFrameRigidMeshUpdateIndices[updateIndex];

	uint64_t objectDataOffset = CalculateRigidObjectDataOffset(frameResourceIndex, meshIndex);
	memcpy((std::byte*)mSceneConstantDataBufferPointer + objectDataOffset, &mCurrFrameDataToUpdate[updateIndex], sizeof(PerObjectData));
}
```

Next, we need a list of leftover updates from the previous frame:
```cpp
//Leftover updates from the previous frame
std::vector<PerObjectData> mPrevFrameDataToUpdate;
```

After all the `memcpy`s happened, we simply `swap` the `mPrevFrameDataToUpdate` and `mCurrFrameDataToUpdate`. Now the only question is how to remove leftovers and add new updates as necessary.

The main requirement is to send the object updates sorted by their object data index. This may seem strict, but it's not that bad. If the objects are stored in BVH, the updated object list can easily be constucted in sorted order from the start, without the need to sort explicitly. The sorting plays a key role - since the results are sorted too as stated above, we can **merge** the old data with the new data as in regular array merge! Moreover, we can easily discard the old leftovers on the fly, when we find the newer data!

To implement it, we need two more arrays. Their purpose is to maintain a "flat" list of leftovers — meaning that instead of storing one copy of data stating it has 3 dirty frames, they store 3 copies of data. This may seem wasteful, but it simplifies the work, because it lets us not think about updating, checking and decrementing the counter. These data structures are:
```cpp
//Leftover updates to update all dirty data for frames in flight. Sorted by mesh indices, ping-pong with each other
std::vector<RigidObjectUpdateMetadata> mPrevFrameRigidMeshUpdates;
std::vector<RigidObjectUpdateMetadata> mNextFrameRigidMeshUpdates;
```

Where `RigidObjectUpdateMetadata` is defined as:
```cpp
struct RigidObjectUpdateMetadata
{
	uint32_t MeshHandleIndex; //Unique for each instance of the mesh (NOT the index into mSceneMeshes)
	uint32_t ObjectDataIndex; //Index into mCurrFrameDataToUpdate or mPrevFrameDataToUpdate
};
```

Here, MeshHandleIndex is just the index into the main per-object data buffer, and ObjectDataIndex is the index in mCurrFrameDataToUpdate that stores the data to send in per-object data buffer. Since both arrays may only partially be full, they always have {-1, -1} as the final element to mark the end. This saves us from storing the number of elements for each array.

Two arrays are needed to ping-pong the data between them. One frame `mPrevFrameRigidMeshUpdates` writes to `mNextFrameRigidMeshUpdates`, next frame they swap the roles.

With all this, we can finally talk about the update algorithm. It serves several purposes: picking the objects to update in the current frame from the leftovers and the new updates, discarding and replacing old leftovers, and merging new object updates into the leftover update list. The algorithm is:
1. Take an element from `mPrevFrameRigidMeshUpdates` (leftover);
2. Take an element from `rigidObjectUpdates` (new update);
3. Compare the object data index of both elements.
4. If leftover object index is less than new object index, add the leftover to the current frame updates. Add the remaining leftovers for the same object to mNextFrameRigidMeshUpdates.
5. If two indices are equal, add the new data to the current frame updates. Add (frames in flight - 1) copies of the new object update to mNextFrameRigidMeshUpdates. Discard the remaining leftovers.
6. If leftover object index is greater than new object index, add the new data to the current frame updates. Add (frames in flight - 1) copies of the new object update to mNextFrameRigidMeshUpdates.
7. Repeat steps 1-6 until both arrays are empty.
8. Swap `mNextFrameRigidMeshUpdates` and `mPrevFrameRigidMeshUpdates`.

Step 4 processes the case when the object needs to be updated with leftover data (dirty frames count > 0, no new updates for the object). Step 5 processes the case when the leftover data needs to be replaced with new one (current dirty frames count > 0, new update for the object is available). Step 6 processes the case when there's no leftover data for the object, but new one is available (current dirty frames count = 0, new update for the object is here).

Note that with this approach this function always needs to be called (with empty `rigidObjectUpdates` span in the case of no updates). Without it, the leftovers won't be processed as needed.

## Vulkan and D3D12 scenes
Both API-specific scene classes use similar approach to render objects. The architecture of the classes doesn't actually specify *the way* the objects are gonna be rendered. Instead, the scene classes only store the necessary buffers and textures.

Most of the data in the two scenes only differs by type. I decided that abstracting low-level details like buffers and images would be too expensive, so I put all the differently typed data in two separate classes.

Both scenes have a vertex and an index buffer, which hold the geometry data for all objects in the scene:
```cpp
//Vulkan::RenderableScene
VkBuffer mSceneVertexBuffer;
VkBuffer mSceneIndexBuffer;

//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Resource> mSceneVertexBuffer;
wil::com_ptr_nothrow<ID3D12Resource> mSceneIndexBuffer;
```

D3D12 scene also stores the vertex and index buffer views (this concept isn't used in Vulkan):
```cpp
//D3D12::RenderableScene
D3D12_VERTEX_BUFFER_VIEW mSceneVertexBufferView;
D3D12_INDEX_BUFFER_VIEW  mSceneIndexBufferView;
```

Both scenes have a method `PrepareDrawBuffers()`, which binds the vertex and index buffers to the provided command list. The parameters `IndexCount`, `FirstIndex`, and `VertexOffset` of SceneSubmesh refer to the data in these buffers.

Next, both scenes have two uniform buffers - one for static data (static object locations, materials) and one for dynamic data (non-static object locations, per-frame data):
```cpp
//Vulkan::RenderableScene
VkBuffer mSceneStaticUniformBuffer;  //Common buffer for all static uniform buffer data
VkBuffer mSceneDynamicUniformBuffer; //Common buffer for all dynamic uniform buffer data

//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Resource> mSceneStaticConstantBuffer;  //Common buffer for all static constant buffer data (GPU-local)
wil::com_ptr_nothrow<ID3D12Resource> mSceneDynamicConstantBuffer; //Common buffer for all dynamic constant buffer data (CPU-visible)
```


Both scenes also have the list of object textures. The Vulkan scene also stores the list of texture views (this concept is not used in D3D12):
```cpp
//Vulkan::RenderableScene
std::vector<VkImage>     mSceneTextures;
std::vector<VkImageView> mSceneTextureViews;

//D3D12::RenderableScene
std::vector<wil::com_ptr_nothrow<ID3D12Resource2>> mSceneTextures;

```

The parameters `TextureIndex` and `NormalMapIndex` in `SceneMaterials` are indices into these arrays.


Finally, both scenes store the memory objects for GPU-local buffers, CPU-visible buffers, and textures. We need three different memory objects because older GPUs require different memory objects for buffers and textures, and because CPU-visible and GPU-local data has different access flags on older GPUs. The objects are defined as:
```cpp
//Vulkan::RenderableScene
VkDeviceMemory mBufferMemory;
VkDeviceMemory mBufferHostVisibleMemory;
VkDeviceMemory mTextureMemory;

//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Heap> mHeapForGpuBuffers;
wil::com_ptr_nothrow<ID3D12Heap> mHeapForCpuVisibleBuffers;
wil::com_ptr_nothrow<ID3D12Heap> mHeapForTextures;
```

The data descriptors are stored completely from the scene. The scene does not and should not have to know how exactly its objects are used.


To draw objects, both scenes provide three methods: `DrawStaticObjects()`, `DrawStaticInstancedObjects()`, and `DrawRigidObjects()`. Each method simply goes through all the meshes in the corresponding object span, and for each mesh it goes through all its submeshes and emits a drawcall. All methods also accept a per-mesh callback that gets called for each mesh, and a per-submesh callback that gets called for each submesh. The callbacks are used to bind the necessary descriptors, set per-object push/root constants, and so on.

Three different methods are used because it's usually necessary to at least switch the pipeline (Vulkan) or pipeline state (D3D12) between drawing these sets of objects.