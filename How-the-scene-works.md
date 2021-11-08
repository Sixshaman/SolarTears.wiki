I'm writing this article because I want to be able to easily remember how everything works.

Currently, there's a core scene class (`Scene`) and the different implementations of the renderable subsystem ("renderable scene"). At the time of writing, there are 4 renderable scene classes:  
`BaseRenderableScene`     — common data and methods for all rendering APIs;  
`ModernRenderableScene`   — common data and methods for D3D12 and Vulkan rendeing APIs;  
`D3D12::RenderableScene`  — specific data and methods for D3D12 scenes;  
`Vulkan::RenderableScene` — specific data and methods for Vulkan scenes.  
  
There are also plans to add `ClassicRenderableScene` with common data and methods for OpenGL and D3D11 APIs, and `OGL::RenderableScene` + `D3D11::RenderableScene classes` for these specific APIs.

Most of the data different to D3D12 and Vulkan scenes only differs in data type, i.e. Vulkan scene has the list of textures as `std::vector<VkImage>`, and D3D12 scene has the list of textures as `std::vector<wil::com_ptr<ID3D12Resource1>>`.

# Core scene
The `Scene` class is the core system that binds together different components — input, rendering, and potentially sound, physics, and animation. All these tasks are handled by the subsystems of the scene. Subsystems are separate classes, and the core `Scene` class doesn't deal with any subsystem-specific tasks.

The `Scene` class stores the list of scene objects. Each object has a unique id, a location in the scene and the handles to the object components in different scene subsystems:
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
This struct also has the methods to align the principal object axes with specific directions.

## Scene camera
The `Scene` class stores exactly one object representing the camera. The camera object is treated just like any other scene object, with special reserved `Id`. The camera location is stored in the `SceneObjectLocation` of this object.

Camera-specific parameters are stored in a separate `Scene` member:
```cpp
PinholeCamera mCamera;
```

The `PinholeCamera` class defines the projection parameters of the camera — FOV, aspect ratio, and near and far planes. 

The view matrix for the camera is constructed from the location of the object with `Camera` id. The projection matrix is constructed from `mCamera` parameters.

## Scene subsystems
Another thing the `Scene` class stores is the renderable subsystem pointer:
```cpp
BaseRenderableScene* mRenderableComponentRef;
```

During the update routine, the subsystems are updated in order:
1. Process the inputs and update the camera position;
2. Update all moving object positions;
3. Send updated camera and object data to the renderable subsystem.

## RenderableSceneObjectHandle
To link the scene objects with their renderable components, each scene object stores a `RenderableSceneObjectHandle`. It's defined as an alias to 32-bit unsigned integer. Non-renderable scene objects always have 0xffffffff for the value of `RenderableSceneObjectHandle`.

The renderable subsystem uses this handle as an id when updating the object data.

# BaseRenderableScene
`BaseRenderableScene` contains the base logic and data types for all rendering APIs. The innermost data piece is the list of renderable submeshes:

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

Some scene objects contain multiple submeshes with different materials. I.e. a building can be constucted from a submesh with concrete material and a submesh with glass material. To describe a composite object, `SceneMesh` structure is used:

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

It consists of the per-object data index, instance count, and a submesh span. Each mesh can have multiple instances, which helps drawing things like trees or gravestones. The instance count is stored per-mesh instead of per-submesh because usually all parts of the object are instanced.

For core scene objects with meshes, the `SceneObject::RenderableSceneObjectHandle` value corresponds to `SceneMesh::PerObjectDataIndex`.

`BaseRenderableScene` stores all meshes in a single array:

```cpp
std::vector<SceneMesh> mSceneMeshes; //All meshes registered in scene
```

The list of meshes in the scene is divided to static unique meshes and all other meshes. Static unique meshes have the positional data baked directly into geometry, and their `PerObjectDataIndex` is always -1. Other meshes, such as static meshes with multiple instances, or meshes with changeable position, store the positional data in a separate buffer, and take the data from the buffer each draw call.

`BaseRenderableScene` stores these parts in spans pointing to `mSceneMeshes`:
```cpp
Span<uint32_t> mStaticUniqueMeshSpan; //Meshes that have the positional data baked into vertices
Span<uint32_t> mNonStaticMeshSpan;    //Meshes with positional data stored in a constant buffer
```

The scene also defines the material type. The material controls how the light interacts with a surface during rendering. In current implementation,  the materials only contain a reference to the texture and a reference to a normal map:
```cpp
struct RenderableSceneMaterial
{
	uint32_t TextureIndex;
	uint32_t NormalMapIndex;
};
```

The materials themselves are stored in API-specific buffers, so `BaseRenderableScene` only defines the type.

`BaseRenderableScene` also defines the types for per-object data and per-frame data. Per-object data is just the world matrix of the mesh:
```cpp
struct PerObjectData
{
	DirectX::XMFLOAT4X4 WorldMatrix;
};
```

Per-frame data is the combined view-projection matrix:
```cpp
struct PerFrameData
{
	DirectX::XMFLOAT4X4 ViewProjMatrix;
};
```

`BaseRenderableScene` provides `PackObjectData` method to transform object location (position + scale + rotation quaternion) to per-object data (world matrix). It also provides a `PackFrameData` method to transform camera location and its projection matrix to per-frame data.


## Mesh instances and buffer data
Suppose we want to draw a multiple-instanced mesh. Each instance of the mesh has the same number of submeshes and same submesh geometries, but a different location and a different material. We want to be able to refer to the object data for all mesh instances with a single `PerObjectDataIndex`, and to all different materials for a submesh with a single `MaterialIndex`.

Referring to the object data is done with storing the data for multiple instances linearly and making `PerObjectDataIndex` refer to the data for the first instance only. The data for other instances can be obtained by adding the instance index:
![изображение](https://user-images.githubusercontent.com/8112274/138609643-7f56ec4e-5f25-491c-af7a-cacbe0fec546.png)

The materials are trickier to handle. They need to be stored per-instance, and the drawing is done per-submesh. I.e. first we draw all instances of submesh #0, then all instances of submesh #1, then all instances of submesh #2, and so on. This means that each submesh should define a separate material for each of its instances.

For single-instance meshes, if two submeshes have the same material, they can just refer to the same `MaterialIndex`. For multiple-instance meshes, it can only happen if the materials for _all_ instances of two submeshes are the same. Since it's too complicated to handle, SolarTears always duplicates the materials for multiple-instance meshes.


# ModernRenderableScene
The rendering approach in modern APIs shares some common elements regarding uniform data storage and updates:  
— For better performance, the uniform data should be sub-allocated from a single buffer instead of creating a new buffer for each object;  
— The data in uniform buffers has to be aligned to specific offsets;  
— The buffers for data upload can be persistently mapped onto RAM;  
— The data can't be uploaded to the parts of the buffer still used by GPU.  

`ModernRenderableScene` contains the common logic to handle these features.

First of all, it assumes that all uniform data frequently uploaded to GPU (per-frame data, per-object data for non-static-objects) is stored in a single upload buffer. This buffer is assumed to be large enough to store the data for all frames in flight. The number of frames in flight is chosen in compile-time in the file RenderingUtils.hpp:

```cpp
//3 frames in flight for modern scenes is good enough
constexpr uint32_t InFlightFrameCount = 3;
```

Next, the buffer to upload uniform data updates is further assumed to be persistently mapped into RAM. `ModernRenderableScene` stores the pointer to the start of the mapped buffer data:
```cpp
//Persistently mapped pointer into host-visible constant buffer data
void* mSceneUploadDataBufferPointer;
```

Since the data has to be aligned to specific offsets _(different offsets for different APIs and GPUs)_, the aligned data size is stored to simplify the address calculation:
```cpp
//Single-object constant buffer sizes, with respect to alignment
uint32_t mObjectChunkDataSize;
uint32_t mFrameChunkDataSize;
uint32_t mMaterialChunkDataSize;
```

Here `mObjectChunkDataSize` is the size of a single per-object data plus uniform data alignment, `mFrameChunkDataSize` is the size of per-frame data plus uniform data alignment, `mMaterialChunkDataSize` is the size of a single material plus uniform data alignment. These values are only assigned once in the class constructor.

All uniform data is stored in a single buffer. The buffer is divided onto 4 sections: material data, frame data, per-object data for static objects, and per-object data for non-static objects. The total sizes of these portions of the buffer are also explicitly stored:
```cpp
//GPU-local constant buffer data sizes
uint64_t mMaterialDataSize;
uint64_t mFrameDataSize;
uint64_t mStaticObjectDataSize;
uint64_t mRigidObjectDataSize;
``` 

## Uploading the data updates to GPU
The data updates happen in two steps. First the data is uploaded to the upload buffer. Then the data is copied from the upload buffer to GPU-local memory.

The reason for this architecture is to simplify the data usage. Since we can't upload the data to the memory currently read by GPU, we need to split the upload buffer into several per-frame sections. The immediate usage of the data from the upload buffer would require reading from the different parts of the buffer each frame. This logic can get complicated, especially when descriptors are added to the mix. Using the upload buffer only as intermediate storage constrains everything to the scene.

## Uploading per-frame data
To update the per-frame data, `ModernRenderableScene` provides `UpdateFrameData()` method:
```cpp
void UpdateFrameData(const FrameDataUpdateInfo& frameUpdate, uint64_t frameNumber) override final;
```

The method accepts the frame data info (camera location and projection matrix) and the frame number. To upload the data, it calculates the offset from `mSceneUploadDataBufferPointer` to the data for the current frame, calls `BaseRenderableScene::PackFrameData()` to construct a single `PerFrameData` structure, and `memcpy`s it to the mapped memory. This happens every frame, so there's no need to worry that GPU will see old data.

## Uploading per-object data
The algorithm to update per-object data is more sophisticated. First of all, there's no reason to upload the data update if the object hasn't moved in the present frame. However, the recently uploaded data should persist for multiple frames, to update the portions of the upload buffer for all frames in flight. In the case the object *does* move for several frames in a row, the persisted data should be replaced.

The traditional approach to mitigate these problems is to keep the dirty frames count within each object. In the case of object update the dirty frame count for the object resets to the number of frames in flight. Each frame the dirty frame count for each object is checked and if it's not zero, it decrements and the data gets copied into mapped memory.

I don't like this approach. It requires storing a small extra number, thrashing the beauty of the data alignment. Plus it requires making ugly checks each frame. I present another way to do it.

The method that updates the scene object data is called `UpdateRigidSceneObjects()`:
```cpp
void UpdateRigidSceneObjects(const std::span<ObjectDataUpdateInfo> rigidObjectUpdates, uint64_t frameNumber) override final;
```

The algorithm uses several helper members. First, we obviously need a copy of the data to be uploaded to GPU. Since the number of updates can be quite small compared to the total number of objects in the scene, we store it using two lists.

One list holds the data itself to be uploaded in the current frame. The list can be filled partially, so we also store the actual number of elements:
```cpp
//The object data that is gonna be uploaded to GPU. The elements in mCurrFrameDataToUpdate correspond to elements in mCurrFrameRigidMeshUpdateIndices
std::vector<PerObjectData> mCurrFrameDataToUpdate;
uint32_t                   mCurrFrameUpdatedObjectCount;
```

Another list holds the indices of the meshes that the data corresponds to:
```cpp
//The rigid object data indices to update in the current frame, sorted. Used immediately each frame for rendering after updating
std::vector<uint32_t> mCurrFrameRigidMeshUpdateIndices;
```

The element `mCurrFrameDataToUpdate[i]` holds the data to update the object with `mCurrFrameRigidMeshUpdateIndices[i]` id.

The algorithm is built in such a way that `mCurrFrameRigidMeshUpdateIndices` is always sorted by object index. It's not necessary, but it helps with cache coherence.

With these data structures, the updating itself is trivial. For each object update in `mCurrFrameDataToUpdate`, we get the corresponding object index from `mCurrFrameRigidMeshUpdateIndices`. Then we use this index to calculate the offset in the upload buffer, and `memcpy` the data.

After that the current frame updates become leftovers. The next frame some of the leftovers will be used to update the dirty data from previous frames in flight. Other leftovers will be discarded.

The list of leftover updates from the previous frame is stored in another class member:
```cpp
//Leftover updates from the previous frame
std::vector<PerObjectData> mPrevFrameDataToUpdate;
```

After all `memcpy`s are finished, we swap `mPrevFrameDataToUpdate` and `mCurrFrameDataToUpdate`. Now the only question is how exactly do we remove leftovers and process new updates.

The main requirement is to send the object updates sorted by their object data index. This may seem strict, but it's not that bad. If the objects are stored in a tree-like data structure (i.e. BVH), the updated object list can easily be constucted in sorted order from the start, without the need to sort explicitly. The sorting plays a key role - since the results are sorted too as stated above, we can **merge** the old data with the new data as in regular array merge! Moreover, this also allows us to easily discard the old leftovers on the fly!

To implement it, we need two more arrays. Their purpose is to maintain a "flat" list of leftovers — instead of storing one copy of the data stating it has 3 dirty frames, they store 3 copies of data. This may seem wasteful, but it simplifies the work, because it allows us to not think about updating, checking and decrementing the counter. These arrays are stored as the scene class members:
```cpp
//Leftover updates to update all dirty data for frames in flight. Sorted by mesh indices, ping-pong with each other
std::vector<RigidObjectUpdateMetadata> mPrevFrameRigidMeshUpdates;
std::vector<RigidObjectUpdateMetadata> mNextFrameRigidMeshUpdates;
```

Where `RigidObjectUpdateMetadata` is defined as per-object buffer index + leftover update index:
```cpp
struct RigidObjectUpdateMetadata
{
	uint32_t MeshHandleIndex; //Unique for each instance of the mesh (NOT the index into mSceneMeshes)
	uint32_t ObjectDataIndex; //Index into mCurrFrameDataToUpdate or mPrevFrameDataToUpdate
};
```

Here, `MeshHandleIndex` is just the index into the per-object data buffer for the update, and `ObjectDataIndex` is the index into `mCurrFrameDataToUpdate`.

Both of the leftover arrays have {-1, -1} as the final element to mark the end. This saves us from storing the number of elements for each array. Two arrays are needed to ping-pong the data between them. One frame `mPrevFrameRigidMeshUpdates` writes to `mNextFrameRigidMeshUpdates`, next frame they swap the roles.

With all this, we can finally talk about the update algorithm. It serves several purposes: picking the objects to update in the current frame from the leftovers and the new updates; discarding and replacing old leftovers; merging new object updates into the leftover update list.

***
Inputs: an old list of leftovers (`mPrevFrameRigidMeshUpdates`), a list of new object updates (`rigidObjectUpdates`).  
Outputs: a new list of leftovers (`mNextFrameRigidMeshUpdates`), a list of current frame updates (`mCurrFrameDataToUpdate`).

1. Take an element from the old list of leftovers.
2. Take an element from the list of new object updates.
3. Compare the object data buffer index of both elements.
4. If the index of the leftover is less than the index of the new update, add the leftover to the list of current frame updates. Add the remaining leftovers for the same object to the new list of leftovers.
5. If two indices are equal, add the new update to the list of current frame updates. Add (frames in flight - 1) copies of the new update to the new list of leftovers. Discard the remaining leftovers for this object.
6. If the index of the leftover is greater than the index of the new update, add the new update to the current frame updates. Add (frames in flight - 1) copies of the new update to the new list of leftovers.
7. Repeat steps 1-6 until both arrays are empty.
8. Swap the old list of leftovers and the new list of leftovers.
***

Step 4 processes the case when the object needs to be updated with leftover data (dirty frames count > 0, no new updates for the object).  
Step 5 processes the case when the leftover data needs to be replaced with new one (dirty frames count > 0, new update for the object is available).  
Step 6 processes the case when there's no leftover data for the object, but new one is available (dirty frames count = 0, new update for the object is available).

Note that with this approach this function always needs to be called, even when there's no updates (in this case an empty span of updates is passed). This is necessary to correctly process the leftovers.

# Vulkan and D3D12 scenes
Both API-specific scene classes use similar approach to render objects. The architecture of the classes doesn't actually specify *the way* the objects are gonna be rendered. Instead, the scene classes only store the data needed.

Most of the data in the two scenes only differs by type. I decided that abstracting low-level details like buffers and images would be too expensive, so I put all the differently typed data in two separate classes.

Both scenes have a vertex and an index buffer, which hold the geometry data for all objects in the scene:
```cpp
//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Resource> mSceneVertexBuffer;
wil::com_ptr_nothrow<ID3D12Resource> mSceneIndexBuffer;

//Vulkan::RenderableScene
VkBuffer mSceneVertexBuffer;
VkBuffer mSceneIndexBuffer;
```

D3D12 scene also stores the vertex and index buffer views (this concept isn't used in Vulkan):
```cpp
//D3D12::RenderableScene
D3D12_VERTEX_BUFFER_VIEW mSceneVertexBufferView;
D3D12_INDEX_BUFFER_VIEW  mSceneIndexBufferView;
```

Both scenes have a method `PrepareDrawBuffers()`, which binds the vertex and index buffers to the provided command list. The parameters `IndexCount`, `FirstIndex`, and `VertexOffset` of SceneSubmesh refer to the data in these buffers.

Next, both scenes have two buffers for uniform data — a buffer for main uniform storage and an intermediate upload buffer for dynamic data:
```cpp
//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Resource> mSceneConstantBuffer; //Common buffer for all constant buffer data (GPU-local)
wil::com_ptr_nothrow<ID3D12Resource> mSceneUploadBuffer;   //Common buffer for all dynamic upload data (CPU-visible)

//Vulkan::RenderableScene
VkBuffer mSceneUniformBuffer; //Common buffer for all uniform buffer data
VkBuffer mSceneUploadBuffer;  //Common buffer for all data to upload
```


Both scenes also have the list of object textures. Vulkan scene also stores the list of texture views (this concept is not used in D3D12):
```cpp
//D3D12::RenderableScene
std::vector<wil::com_ptr_nothrow<ID3D12Resource2>> mSceneTextures;

//Vulkan::RenderableScene
std::vector<VkImage>     mSceneTextures;
std::vector<VkImageView> mSceneTextureViews;
```

The parameters `TextureIndex` and `NormalMapIndex` in `SceneMaterial`s are indices into these arrays.


Both scenes also store the memory objects for GPU-local buffers, for CPU-visible buffers, and for textures:
```cpp
//D3D12::RenderableScene
wil::com_ptr_nothrow<ID3D12Heap> mHeapForGpuBuffers;
wil::com_ptr_nothrow<ID3D12Heap> mHeapForCpuVisibleBuffers;
wil::com_ptr_nothrow<ID3D12Heap> mHeapForTextures;

//Vulkan::RenderableScene
VkDeviceMemory mBufferMemory;
VkDeviceMemory mBufferHostVisibleMemory;
VkDeviceMemory mTextureMemory;
```

We need three different memory objects because older GPUs require having different memory objects for buffers and textures, and because CPU-visible and GPU-local data have different access flags on older GPUs.

## Drawing in API-specific scenes
To draw objects, both scenes provide two methods: `DrawStaticObjects()` and `DrawNonStaticObjects()`. Each method goes through all the meshes in the corresponding mesh span, and for each mesh it goes through all its submeshes and emits a drawcall. Both methods accept a per-submesh callback that gets called for each submesh, and the second method also accepts a per-mesh callback that gets called for each mesh. The callbacks are used to bind the necessary descriptors, to set per-object push/root constants, and so on.

Two different methods are used because it's usually necessary to switch the pipeline (Vulkan) or pipeline state (D3D12) between drawing these sets of objects.

The data descriptors are stored separately from the scene. The scene does not and should not have to know how exactly its objects are used.

## Uniform data updating in API-specific scenes
Uploading the uniform data in `ModernRenderableScene::UpdateRigidSceneObjects()` is only the first part of sending the object updates to the scene. The second part is copying the data from the upload buffer to the GPU-local uniform buffer.

Both D3D12 and Vulkan scenes provide a method for the latter, `CopyUploadedSceneObjects()`. This method copies the updated object data from CPU-visible to GPU-local memory using dedicated GPU copy queue. The updated object indices are acquired from `mCurrFrameRigidMeshUpdateIndices`.

After copying, the scene signals a fence (D3D12) or a semaphore (Vulkan) to synchronize the copy operation with rendering. The synchronization primitives are stored in the scenes:
```cpp
//D3D12::RenderableScene
UINT64 mUploadCopyFenceValues[Utils::InFlightFrameCount];

//Vulkan::RenderableScene
VkSemaphore mUploadCopySemaphores[Utils::InFlightFrameCount];
```

Both scenes provide a method to get the synchronization primitive for given frame. For D3D12 scene the method is called `GetUploadFenceValue()`, and for Vulkan scene it's called `GetUploadSemaphore()`.

D3D12 issues a command for each object data copied between the buffers. Vulkan allows copying all objects with a single command referring to different `VkBufferCopy` regions. These regions are placed into an intermediate array, which is stored in the Vulkan scene:
```cpp
//Vulkan::RenderableScene
std::vector<VkBufferCopy> mCurrFrameUploadCopyRegions;
```