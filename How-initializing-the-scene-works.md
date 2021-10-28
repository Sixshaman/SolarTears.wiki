# Scene builders and scene descriptions

At the point of writing, the main renderable scene code was taking 641 lines. The code that initializes the scene was taking three times more. It's too much for the code that gets called once during startup and isn't needed after that. The initialization process also needs temporary data (for example, intermediate buffers). For this reason, the scene initialization code is moved to separate *scene builder* classes.

Each renderable scene class has a corresponding scene builder class. I.e. there's `BaseRenderableSceneBuilder` for `BaseRenderableScene`, `ModernRenderableSceneBuilder` for `ModernRenderableScene`, and two scene builders for API-specific scenes. Each scene class has its builder as `friend`. This only allows the builder to change the private data of the scene, without exposing any get/set APIs to other classes.

The programmer creates the scene builder when there's a need to (re)initialize the scene. The class takes a reference to the scene being initialized, and provides a `Build()` method. This method initializes everything in the scene. After that, the builder can be safely deleted with all its temporary data.


A different pattern is *scene description*. It's a declarative description of a scene, with information about the objects, geometries, materials, and how everything is connected together, without any logic code.

To initialize the scene, the programmer writes the scene description, creates a `SceneBuilder` class and passes the description to it. Then the programmer calls the `Build()` method.


# Core scene description + builder
The `SceneDescription` class stands in the very beginning of initializing the scene. Despite the name, it satisfies both a description and a builder patterns — it contains the method `BuildScene()` that initializes the `Scene` class. The reason is that core scene initialization code is short and there's not much need to store it in a separate class. 

The `SceneDescription` class maintains the list of objects to fill the scene with. It also stores the data for special scene objects (camera) and descriptions for scene subsystems (renderable scene, physically simulated scene, etc.).

The list of objects in the description is just a simple array:
```cpp
//Scene description objects
std::vector<SceneDescriptionObject> mSceneObjects;
```

Where `SceneDescriptionObject` contains all the info the scene object might need — id, location, and references to the components maintained by scene subsystems (renderable mesh, animation skeleton, etc). The id is assigned in the constructor and never changed, and the location is set with the `SetLocation()` method.

`SceneDescriptionObject` refers to the attached mesh (and potentially all other components) by the mesh name:
```cpp
//SceneDescriptionObject.hpp

std::string mMeshComponentName;

//...

const std::string& GetMeshComponentName() const;
void SetMeshComponentName(const std::string& meshComponentName);
```

The mesh name gets stripped during the scene build.

## Special scene objects
Returning to `SceneDescription`, I mentioned special scene objects. For now the only special object is the camera:
```cpp
//SceneDescription.hpp

//Special object description
SceneCameraComponent mSceneCameraComponent;
```

Where `SceneCameraComponent` is defined as FOV + aspect ratio. Every scene description contains exactly one camera scene object, and creating the new scene description automatically creates it. The scene camera component is the additional data for this object.

## Creating and changing scene objects
`SceneDescriptionObjects` can't be manually added to the scene description. Instead, `CreateEmptySceneObject()` method should be used:
```cpp
SceneDescriptionObject& CreateEmptySceneObject();
```

This method creates a new object with unique id and adds it to the scene description object list. It returns a reference to the newly created object.

To obtain the camera scene object (to set its location or attach a mesh to it), call `GetCameraSceneObject()`:
```cpp
SceneDescriptionObject& GetCameraSceneObject();
```

## Changing scene subsystems
`SceneDescription` also stores subsystem descriptions and methods that return an editable reference to them:
```cpp
//Scene subsystem descriptions
RenderableSceneDescription mRenderableComponentDescription;

///...
RenderableSceneDescription& GetRenderableComponent();
```

## BuildScene
As I said earlier, `SceneDescription` class is also a builder. This means it has a method to build the scene:
```cpp
void BuildScene(Scene* scene, BaseRenderableScene* renderableComponent, const std::unordered_map<std::string_view, RenderableSceneObjectHandle>& meshHandles);
```

Here, `scene` is the scene to be built, `renderableComponent` is the renderable scene subsystem that has to be already initialized, and `meshHandles` is a map "Mesh name -> renderable scene handle". This handle is the opaque reference to the scene object, and it's [explained](https://github.com/Sixshaman/SolarTears/wiki/How-the-scene-works#renderablesceneobjecthandle) in the "How the scene works" page.

The method itself does 4 things:
1. It fills the `Scene::mSceneObjects` vector, assigning `RenderableHandle` for objects with attached meshes;
2. It initializes the `Scene::mCurrFrameRenderableUpdates` vector for non-static scene objects, preparing to update them;
3. It sets the camera parameters from `mSceneCameraComponent` data;
4. It assigns scene subsystem components (`Scene::mRenderableComponentRef` gets assigned to `renderableComponent`, etc).

Nothing less, nothing more.

# RenderableSceneDescription
The class `RenderableSceneDescription` describes everything renderable in the scene. It binds together all renderable objects with assignable names. Each renderable object refers to one or multiple assets, also by name.

The main objects are meshes, which consist of multiple submeshes. Each submesh refers to a single geometry and a single material:
```cpp
struct RenderableSceneSubmeshData
{
	std::string GeometryName;
	std::string MaterialName;
};

struct RenderableSceneMeshData
{
	std::vector<RenderableSceneSubmeshData> Submeshes;
	uint32_t                                MeshFlags;
};
```

The `MeshFlags` parameter is optional flags for the mesh. Currently the only flag marks the mesh as a non-static object:
```cpp
enum class RenderableSceneMeshFlags: uint32_t
{
	NonStatic = 0x01,
};
```

The geometry data is just a buffer of vertices and a buffer of triangle indices. This mimics the most graphics API approach:
```cpp
struct RenderableSceneGeometryData
{
	std::vector<RenderableSceneVertex> Vertices;
	std::vector<RenderableSceneIndex>  Indices;
};
```

The material data for now is just a reference to a texture and a normal map:
```cpp
struct RenderableSceneMaterialData
{
	std::wstring TextureFilename;
	std::wstring NormalMapFilename;
};
```

## Renderable scene object storage
`RenderableSceneDescription` stores the hash tables of all the structs above:
```cpp
std::unordered_map<std::string, RenderableSceneMeshData> mSceneMeshes;

std::unordered_map<std::string, RenderableSceneGeometryData> mSceneGeometries;
std::unordered_map<std::string, RenderableSceneMaterialData> mSceneMaterials;
```

These hash tables map mesh names to meshes, geometry names to geometries and material names to materials. No surprises here.

To add a new object to the description, the programmer needs to create an empty mesh in the scene description using an `AddMesh()` method:
```cpp
void AddMesh(const std::string& name);
```

Then for each submesh, the programmer needs to initialize a material and a geometry, and add them to the `RenderableSceneDescription` using the corresponding methods:
```cpp
void AddMaterial(const std::string& name, RenderableSceneMaterialData&& material);
void AddGeometry(const std::string& name, RenderableSceneGeometryData&& geometry);
```

Finally, they create all required submeshes and add them to the mesh they created:
```cpp
void AddSubmesh(const std::string& meshName, RenderableSceneSubmeshData&& submesh);
```

If they want a dynamic object, they also need to mark the mesh as non-static:
```cpp
void MarkMeshAsNonStatic(const std::string& name);
```

An example of adding a scene object to the renderable scene description:
```cpp
DirectX::XMFLOAT3 objectPositions[] =
{
	DirectX::XMFLOAT3(-1.0f, -1.0f,  1.0f),
	DirectX::XMFLOAT3(-1.0f,  1.0f,  1.0f),
	DirectX::XMFLOAT3( 1.0f,  1.0f,  1.0f),
	DirectX::XMFLOAT3( 1.0f, -1.0f,  1.0f)
};

DirectX::XMFLOAT3 objectNormals[] =
{
	DirectX::XMFLOAT3( 0.0f,  0.0f, -1.0f),
	DirectX::XMFLOAT3( 0.0f,  0.0f, -1.0f),
	DirectX::XMFLOAT3( 0.0f,  0.0f, -1.0f),
	DirectX::XMFLOAT3( 0.0f,  0.0f, -1.0f)
};

DirectX::XMFLOAT2 objectTexcoords[] =
{
	DirectX::XMFLOAT2(0.0f, 1.0f),
	DirectX::XMFLOAT2(0.0f, 0.0f),
	DirectX::XMFLOAT2(1.0f, 0.0f),
	DirectX::XMFLOAT2(1.0f, 1.0f)
};

RenderableSceneGeometryData meshGeometry;
for(size_t i = 0; i < 4; i++)
{
	meshGeometry.Vertices.push_back(RenderableSceneVertex
	{
		.Position = objectPositions[i];
		.Normal   = objectNormals[i];
		.Texcoord = objectTexcoords[i];
	});
}

meshGeometry.Indices =
{
	0, 1, 2,
	0, 2, 3
};

RenderableSceneMaterialData material;
material.TextureFilename = L"Test1.dds";


renderableDescription.AddMesh("TestMesh");

renderableDescription.AddGeometry("Square", std::move(meshGeometry));
renderableDescription.AddMaterial("TestMaterial", std::move(meshMaterial));

renderableDescription.AddSubmesh("TestMesh", RenderableSceneSubmeshData
{
	.GeometryName = "Square",
	.MaterialName = "TestMaterial"
});
```

# BaseRenderableSceneBuilder
The process of transforming the scene description into the ready-for-rendering data starts with `BaseRenderableSceneBuilder` class. Its purpose is:  
— To merge all the geometry data into a single buffer;  
— To detect all cases where the same geometry is reused for several meshes (instancing);  
— To put all scene meshes in sorted order to require the least amount of pipeline switches during rendering;  
— To build the flat object data list and assign object data indices to all non-static and instanced meshes;  
— To build the flat material list and assign the material indices to each submesh;  
— To build the flat texture list and assign the texture indices to each material.  

The class stores some temporary variables it needs during the build process. First, of course it needs the reference to the scene to initialize:
```cpp
BaseRenderableScene* mSceneToBuild;
```

Next, since one of the jobs of the class is to merge object geometries into a single buffer, it stores the buffer data:
```cpp
std::vector<RenderableSceneVertex> mVertexBufferData;
std::vector<RenderableSceneIndex>  mIndexBufferData;
```

The class also creates a temporary buffer for the material data and the list of the textures to be loaded:
```cpp
std::vector<RenderableSceneMaterial> mMaterialData;
std::vector<std::wstring>            mTexturesToLoad;
```

Finally, it stores the initial object data to be uploaded:
```cpp
std::vector<SceneObjectLocation> mInitialStaticInstancedObjectData;
std::vector<SceneObjectLocation> mInitialRigidObjectData;
```

The constructor of the class just takes the reference to the scene to build and saves it. After that no additional actions are needed and the `Build()` method can be called.

## BaseRenderableSceneBuilder::Build
The process of building the base renderable scene is divided into eight major steps:
1. Build the flat list of meshes sorted by submesh geometry names;
2. Detect the mesh ranges with the same geometry names, which describe multiple instances of the same mesh;
3. Sort the instance ranges into three buckets: static non-instanced, static instanced, non-static;
4. Initialize the mesh lists in `mSceneToBuild` with the sorted data;
5. Construct the merged vertex and index buffers and initialize submesh geometry ranges;
6. Construct the flat list of materials and initialize submesh materials;
7. Initialize the buffers of initial per-object data;
8. Assign a `RenderableSceneObjectHandle` to each renderable scene object in core scene description.

After all of that, `Bake()` function gets called, which sends us into `ModernRenderableSceneBuilder`.

## Building the sorted mesh list
The first step, building the list of meshes sorted by submesh geometries, is done in `BuildSortedMeshList()` function:
```cpp
//Step 1 of filling in scene data structures
//Creates a list of meshes sorted by submesh geometry names
void BuildSortedMeshList(const std::unordered_map<std::string, RenderableSceneMeshData>& descriptionMeshes, std::vector<NamedSceneMeshData>& outNamedSceneMeshes) const;
```

Where `NamedSceneMeshData` is just a mesh name + mesh info:
```cpp
struct NamedSceneMeshData
{
	std::string_view        MeshName;
	RenderableSceneMeshData MeshData;
};
```

This function goes through all the meshes in the scene description and puts them into the provided `outNamedSceneMeshes` vector. After adding a new mesh to the list, it sorts its `Submeshes` vector by the geometry name. This submesh-level ordering ensures the later correctness of the mesh-level ordering.

After putting the meshes into the list, the function sorts the list, comparing the meshes lexicographically by their submesh geometries. Note that a static and a non-static mesh are not equal even if their geometries are. The sorting handles it too.

## Detecting instance spans
The second step of the `Build()` function is to detect instance spans. It's done in the function with the same name:
```cpp
//Step 2 of filling in scene data structures
//Groups the mesh instances together 
void DetectInstanceSpans(const std::vector<NamedSceneMeshData>& sceneMeshes, std::vector<std::span<const NamedSceneMeshData>>& outInstanceSpans) const;
```

Since `sceneMeshes` is sorted by geometry, meshes with the equal geometries are stored next to each other in the array. The function `DetectInstanceSpans()` detects such cases, creates an `std::span` of equal geometries for each one, and writes it to `outInstanceSpans`.

The algorithm is pretty simple: put a marker at the start of the `sceneMeshes`, and remember the mesh under the marker. Then go through the list, comparing each mesh to the marked one. If the mesh geometries differ, add the span from the marker to this point to the span list, and shift the marker to the current point. Repeat until the end of the list.

## Sorting instance spans
The third step of the `Build()` function is to sort the instance spans obtained in step 2, and put them into 3 buckets: static non-instanced, static instanced and non-static. This is done in `SortInstanceSpans() function`:
```cpp
//Step 3 of filling in scene data structures
//Sorts the instance spans as (static meshes, static instanced meshes, rigid meshes)
void SortInstanceSpans(std::vector<std::span<const NamedSceneMeshData>>& inoutInstanceSpans);
```

If you check the function code, you'll see that it actually creates 4 buckets, making a difference between non-static instanced and non-static non-instanced meshes. In other places of the program this difference is never considered, but just in case this function handles it.

The sorting is done with a counting sort. First, it counts the meshes of each type. After that, it allocates the buckets of appropriate size and goes through the array again to fill the buckets in.

## Initializing scene arrays
The fourth step of the `Build()` function initializes `mSceneMeshes` in `mSceneToBuild`. This is done in `FillMeshLists()` function:
```cpp
//Step 4 of filling in scene data structures
//Allocates the memory for scene mesh and submesh data in the same order as sortedInstanceSpans
void FillMeshLists(const std::vector<std::span<const NamedSceneMeshData>>& sortedInstanceSpans);
```

Besides initializing `mSceneMeshes`, the function also initializes `mStaticMeshSpan`, `mStaticInstancedMeshSpan`, and `mRigidMeshSpan`. These spans correspond to the buckets in the previous step, and the ith element of `mSceneMeshes` corresponds to the ith element of `sortedInstanceSpans` passed in.

Three situations are possible for each instance span:  
— A span of 1 static mesh instance is a _static non-instanced_ mesh;  
— A span of N static mesh instances is a _static instanced mesh_ with instance count = N;  
— A span of M non-static mesh instances is a _non-static non-instanced_ mesh with instance count = N.  

First, the function chooses the current mesh span in the scene to edit (static, static instanced, non-static). `BaseRenderableScene::mStaticMeshSpan` gets chosen first, because all static non-instanced meshes are in the beginning of `sortedInstanceSpans`.

Then it goes through all instance spans obtained in the previous step. If it finds an instance span with different type of mesh, it switches the scene mesh span to edit and resets the per-object data index. If the instance span is of the same type, the object data index gets incremented and a new mesh gets added to the scene mesh list. The current mesh span expands by 1.

After going through all instance spans, we allocate the submesh array (without initializing the contents). After this step, `BaseRenderableScene::mSceneMeshList` is fully initialized.

## Merging scene geometry buffers
The fifth step of the `Build()` function is to merge the submesh geometries into a single buffer and initialize the submesh geometry ranges. The function `AssignSubmeshGeometries()` does this:
```cpp
//Step 5 of filling in scene data structures
//Loads vertex and index buffer data from geometries and initializes initial positional data
//Pre-sorting all meshes by geometry in previous steps achieves coherence
void AssignSubmeshGeometries(const std::unordered_map<std::string, RenderableSceneGeometryData>& descriptionGeometries, const std::vector<std::span<const NamedSceneMeshData>>& sceneMeshInstanceSpans, const std::unordered_map<std::string_view, SceneObjectLocation>& sceneMeshInitialLocations);
```

The function is split onto two parts — one for static non-instanced geometry and one for all other geometry. Static non-instanced mesh locations are baked directly into geometry, and this is where it's done.

During the static non-instanced pass, we go through `mStaticMeshSpan`. To get the positional data to bake, we first obtain the mesh name from the passed `sceneMeshInstanceSpans` (remember that ith instance span corresponds to ith element in `mSceneMeshes`). Next, we acquire the location from the passed `sceneMeshInitialLocations` hash table.

For each mesh, we construct the transformation matrix corresponding to the obtained location. After that, we go through all the submeshes of the mesh. For each submesh, we go through all its vertices. Each vertex gets transformed with the matrix and added to `mVertexBufferData`. Similarly, each index of each submesh geometry gets added to `mIndexBufferData`. We also initialize the `IndexCount`, `FirstIndex`, and `VertexOffset` parameters of the submesh.

Since each mesh in static non-instanced span has one instance by definition, its geometry is unique. Moreover, each geometry gets augmented with different positional data, which means no two static non-instanced meshes can refer to the same geometry.

For non-static or static instanced meshes the situation is different and two different meshes can refer to the same geometry data. For this reason, we create a table of geometry buffer ranges for each geometry name:
```cpp
std::unordered_map<std::string_view, GeometrySubmeshRange> geometryRanges;
```

Where `GeometrySubmeshRange` is just a triplet of (index count, first index, vertex offset). To initialize the submesh geometries, we go through the combined range of static instanced + non-static meshes. For each mesh, we go through all the submeshes as in static non-instanced pass.

Here, we check if the submesh geometry was already added to `geometryRanges`. If it was, we just initialize the submesh's `IndexCount`, `FirstIndex`, and `VertexOffset` parameters from the data already presented. If it wasn't, we add the submesh geometry to the buffer, add a new entry to `geometryRanges`, and initialize the submesh geometry range.

## Building scene materials
The sixth step of `Build()` is building the materials list and assigning the material indices to the submeshes. The function responsible for it is `AssignSubmeshMaterials()`:
```cpp
//Step 6 of filling in scene data structures
//Initializes materials for scene submeshes
void AssignSubmeshMaterials(const std::unordered_map<std::string, RenderableSceneMaterialData>& descriptionMaterials, const std::vector<std::span<const NamedSceneMeshData>>& meshInstanceSpans);
```

For single-instance meshes, we can reuse the materials. If two submeshes refer to the same material, we can store one copy of the material and set the same `MaterialIndex` for these two submeshes. Unfortunately, we can't do it for multiple-instance meshes, because the material for the instance is accessed with `MaterialIndex + InstanceId`. In other words, if a mesh has N instances, the `MaterialIndex` of its submeshes actually describes a range in the material list of size N. This range may or may not be unique; to simplify the case, the instanced submeshes always store unique copies of its materials.

First, the function allocates two hash tables — one for materials and one for textures. These tables are needed to reuse the materials for single-instance meshes and to reuse the textures, if the same one is encountered multiple times. Each encountered texture gets assigned an ID, which is stored as a value for each texture in the texture hash table.

Second, the function goes through all the meshes in the scene. For each mesh, it goes through all its submeshes. For each submesh, it goes through all the mesh instances. It's important to go through the submeshes before going through the instances, because the materials for different instances should be put next to each other.

For each submesh instance, we check if the material is already loaded (the material record exists in the material hash table). If it is, we can reuse the same material index (for a single-instance mesh) or duplicate the material data (for a multiple-instance mesh). If it's not loaded, we add a new record to the hash table and a new material to the buffer. 

For the newly added material, we check if the textures it references exist in the texture hash table. If they don't, we generate a new texture ID and add a record for the new texture to the hash table. If they do, we reuse the existing texture ID and write it to the material.

## Setting initial locations
The seventh step of the `Build()` function is to fill in the object data buffer with initial locations:
```cpp
//Step 7 of filling in scene data structures
//Initializes initial object data
void FillInitialObjectData(const std::vector<std::span<const NamedSceneMeshData>>& meshInstanceSpans, const std::unordered_map<std::string_view, SceneObjectLocation>& sceneMeshInitialLocations);
```

This function makes two passes, one for static instanced data and one for non-static data. The only difference is the buffers the data is put into. The static instanced data gets put into `mInitialStaticInstancedObjectData`, and the non-static data gets put into `mInitialRigidObjectData`. 

Both passes go through the corresponding mesh span in the scene, and for each mesh in the span they go through all mesh instances. The initial location for the instance is put into `PerObjectDataIndex + instance index` position of the corresponding buffer.

## Assigning renderable object handles
The eighth and final step of `Build()` is returning `RenderableSceneObjectHandle` for each mesh passed in the description. The function `AssignMeshHandles()` does it:
```cpp
//Step 8 of filling in scene data structures
//Builds a map of mesh name -> object handle
void AssignMeshHandles(const std::vector<std::span<const NamedSceneMeshData>>& meshInstanceSpans, std::unordered_map<std::string_view, RenderableSceneObjectHandle>& outObjectHandles);
```

Remember that `RenderableSceneObjectHandle` [consists](https://github.com/Sixshaman/SolarTears/wiki/How-the-scene-works#renderablesceneobjecthandle) of object type + index in the corresponding buffer, encoded in 32 bits. Each mesh instance gets a different renderable handle, to update different instances of the mesh separately. Static non-instanced objects don't have any renderable handle at all (there's no point to store the reference to these for now).

The function goes through all meshes in the scene. For each mesh, it goes through all its instances. For each instance, it constructs a `RenderableSceneObjectHandle` from the object type (static or non-static) and the object data index (`PerObjectDataIndex` + instance index).


# ModernRenderableSceneBuilder
The class `ModernRenderableSceneBuilder` initializes common scene rendering data for modern APIs. Most of its functions are virtual, because they the initialization works differently in Vulkan and D3D12. However, the order of initialization is generally the same for both API, and the main `Bake()` function is non-virtual.

The class stores the pointer to `ModernRenderableScene`:
```cpp
ModernRenderableScene* mModernSceneToBuild;
```

A part of the scene building process is loading the textures from files to memory. Another part is initializing the static object data buffers. `ModernRenderableSceneBuilder` stores the temporary buffers for this data:
```cpp
std::vector<std::byte> mTextureData;
std::vector<std::byte> mStaticConstantData;
```

The textures in D3D12 and images in Vulkan have specific alignment requirements. For this reason, `ModernRenderableSceneBuilder` also stores the texture alignment:
```cpp
size_t mTexturePlacementAlignment;
```

During the build the vertex data, index data, and static constant data is uploaded to buffers residing in the same GPU-local memory. The dynamic constant data is uploaded to a different buffer. The offsets to place these buffers into corresponding memory are stored in `ModernRenderableSceneBuilder` too:
```cpp
uint64_t mVertexBufferGpuMemoryOffset;
uint64_t mIndexBufferGpuMemoryOffset;
uint64_t mStaticConstantBufferGpuMemoryOffset;
uint64_t mDynamicConstantBufferGpuMemoryOffset;
```

Vulkan and D3D12 both require sending the data to GPU-local memory through an intermediate buffer. Both Vulkan and D3D12 scene builders create a single intermediate buffer for all the data to upload. The offsets to the different data parts from the start of the intermediate buffer are stored in `ModernRenderableSceneBuilder`:
```cpp
uint64_t mIntermediateBufferVertexDataOffset;
uint64_t mIntermediateBufferIndexDataOffset;
uint64_t mIntermediateBufferStaticConstantDataOffset;
uint64_t mIntermediateBufferTextureDataOffset;
```

The class also stores the size of the intermediate buffer, which is calculated during the build:
```cpp
size_t mIntermediateBufferSize;
```

## Baking the scene
_Baking_ is the process of initializing the data on the GPU side. This is done in `ModernRenderableSceneBuilder::Bake()` function. It consists of six major steps:
1. Prepare the info to create buffers;
2. Prepare the info to create textures;
3. Initialize the buffers and textures;
4. Upload the static data to the intermediate buffer;
5. Upload the initial dynamic data to the CPU-visible memory;
6. Send the intitialization commands to GPU.

## Preparing the buffer info
The first step initializes the API-specific information to create the buffers in scene. This is done in `InitializeBufferCreationData()` function:
```cpp
//Initialize the buffer data and API-specific info to create buffers
void InitializeBufferCreationData();
```

This function initializes the information to create the vertex buffer, the index buffer, the static constant buffer, and the dynamic constant buffer. It also initializes the necessary offsets and sizes of these buffers in memory. The information to create each buffer is initialized separately in `CreateVertexBufferInfo()`, `CreateIndexBufferInfo()`, `CreateStaticConstantBufferInfo()`, and `CreateDynamicConstantBufferInfo()` functions, respectively.

Another thing done in this function is preparing the static constant data to upload (static object locations and materials). This data is taken from `mInitialStaticInstancedObjectData`, which was initialized during `BaseRenderableSceneBuilder::Build()`, and placed in `mStaticConstantData` with required alignment.

## Preparing the texture info
The second step loads the textures from files and initializes the API-specific information to create textures. This is done in `InitializeTextureCreationData()` function:
```cpp
//Initialize the texture data and API-specific info to create textures
void InitializeTextureCreationData();
```

This function calls `AllocateTextureMetadataArrays()` to tell the API-specific scene how many textures should be created. After that, it loads a texture from each filename in `mTexturesToLoad` with `LoadTextureFromFile()` function. This function loads the texture data and places it at required alignments into a buffer. Then the data gets merged into `mTextureData`.

## Final texture and buffer initialization
The third step finishes the creation of textures and buffers. It's done in `FinalizeBuffersAndTexturesCreation()` function:
```cpp
//Create and allocate buffers and textures
void FinalizeBuffersAndTexturesCreation();
```

There are only two lines in the function. One calls `FinishBufferCreation()`, which inititializes the buffers, and another calls `FinishTextureCreation()`, which initializes the textures. These functions are vastly different in two major APIs, so they were left virtual.

## Uploading the data to the intermediate buffer
The fourth step is responsible for creating the intermediate buffer and filling it in, which happens inside `UploadIntermediateData()` function:
```cpp
//Upload the static data to the intermediate buffer
void UploadIntermediateData();
```

First it calls `CreateIntermediateBuffer()` to create the buffer itself. This is an API-specific function. Second, it calculates the total size of different data to put in the buffer — vertices, indices, static constant data, and textures. Then it maps the buffer with API-specific `MapIntermediateBuffer()` function, copies the data into appropriate offsets, and unmaps the buffer with `UnmapIntermediateBuffer()` API-specific function.

## Intializing dynamic buffer data
The fifth step is copying the data to dynamic buffers. This is done in `InitializeDynamicConstantData()` function:
```cpp
//Upload the dynamic data to CPU-visible buffer
void InitializeDynamicConstantData();
```

First if calls API-specific `MapDynamicConstantBuffer()` function and stores the returned mapped pointer in `ModernRenderableScene::mSceneConstantDataBufferPointer`. This pointer is gonna be mapped persistently and never change.

After that it initializes everything needed for object update algorithm. I.e. it allocates the storage for all helper buffers for data updating and puts the terminating {-1, -1} to the end of `mPrevFrameRigidMeshUpdates`. Finally, it gathers all initial object data from `mInitialRigidObjectData` and calls `UpdateRigidSceneObjects()` to send it to the correct locations in memory.

## GPU-side initialization
The final step of scene baking is sending the upload commands to the GPU. This is done in `HandleUploadCommands()` function:
```cpp
//Send the upload commands to GPU and wait
void HandleUploadCommands();
```

This function writes the necessary upload commands to the command buffers, submits them to GPU queue and waits for them to proceed. The three corresponding API-specific functions for that are `WriteInitializationCommands()`, `SubmitInitializationCommands()` and `WaitForInitializationCommands()`.

# API-specific scene builders
The classes `D3D12::RenderableSceneBuilder` and `Vulkan::RenderableSceneBuilder` define API-specific methods used by `ModernRenderableSceneBuilder`.

Each of the classes stores the reference to the scene they build (a pattern that should be familiar):
```cpp
//D3D12::RenderableSceneBuilder
RenderableScene* mD3d12SceneToBuild;

//Vulkan::RenderableSceneBuilder
RenderableScene* mVulkanSceneToBuild;
```

## API-specific buffer creation
The approach to creating the resources is very different in two major API. In D3D12, the memory for the resources is allocated first and the resource objects are created after. In Vulkan, it's the other way around. In practice, it means that to allocate buffers in D3D12, `D3D12_RESOURCE_DESC` objects must be available to acquire the amount of necessary memory for the buffers. In Vulkan, it's `VkBuffer` objects themselves.

For this reason, `D3D12::RenderableSceneBuilder` stores the resource descriptions for the buffer objects:
```cpp
//D3D12::RenderableSceneBuilder
D3D12_RESOURCE_DESC1 mVertexBufferDesc;
D3D12_RESOURCE_DESC1 mIndexBufferDesc;
D3D12_RESOURCE_DESC1 mStaticConstantBufferDesc;
D3D12_RESOURCE_DESC1 mDynamicConstantBufferDesc;
```

These descriptions are initialized in the constructor with the default values. The calls to `Create*BufferInfo()` in the first step of `ModernRenderableSceneBuilder::Bake()` simply initialize the `Width` parameter of the description.

On the other hand, `Vulkan::RenderableSceneBuilder` doesn't store any creation data. The `Create*BufferInfo()` in this class directly create the corresponding buffer objects in `mVulkanSceneToBuild`, with everything except memory initialized.

## API-specific texture handling
Textures are stored in GPU memory differently from buffers. The exact details are vendor-specific, and to initialize the texture, the programmer has to copy the contents from a buffer using special data structures.

In both APIs, the textures are divided into subresources. Each texture array slice, mip level, and plane (for multi-planar textures) is a different subresource. When initializing the texture data, each subresource should be initialized separately.

To initialize a texture in D3D12, `CopyTextureRegion()` command is used. It copies the data from a given `D3D12_PLACED_SUBRESOURCE_FOOTPRINT`, which describes the subresource data in the buffer, to a subresource with given index. Because of that, D3D12 scene builder stores all the subresource footprints for all subresources to be initialized:
```cpp
//D3D12::RenderableSceneBuilder
std::vector<D3D12_PLACED_SUBRESOURCE_FOOTPRINT> mSceneTextureSubresourceFootprints;
```

These footprinits refer to the locations in the intermediate buffer that stores the data for the subresources to initialize.

In Vulkan, `vkCmdCopyBufferToImage` is used to initialize multiple subresources in a texture. Each subresource initialization is described by a `VkBufferImageCopy` structure. Vulkan scene builder stores all instances of these structure needed to initialize the texture subresources in the scene:
```cpp
//Vulkan::RenderableSceneBuilder
std::vector<VkBufferImageCopy> mSceneImageCopyInfos;
```

These copy infos refer to the locations in the intermediate buffer as well as texture subresource address to initialize.

In both cases, the list of subresource initialize infos is flat — all subresources for all textures are stored in a single large list. To refer to the subresources for specific textures, a span is stored for each texture:
```cpp
//Vulkan::RenderableSceneBuilder, D3D12::RenderableSceneBuilder
std::vector<Span<uint32_t>> mSceneTextureSubresourceSpans;
```

For example, the subresource footprints for texture #3 in D3D12 scene are stored in `{mSceneTextureSubresourceSpans[3].Begin...mSceneTextureSubresourceSpans[3].End}` range of `mSceneTextureSubresourceFootprints`.

Besides initializing the texture data, the texture object itself has to be initialized too. As with buffers, D3D12 requires memory to be allocated before creating the texture objects, which is done in a later step. For this reason D3D12 only stores texture descriptions:
```cpp
//D3D12::RenderableSceneBuilder
std::vector<D3D12_RESOURCE_DESC1> mSceneTextureDescs;
```

Vulkan requires the opposite, and texture objects can be created on-the-fly during loading. However, Vulkan has the concept of image views, which is absent in D3D12. The scene can only refer to image views during rendering, not the images themselves. Creating an image view requires to know the image format, and there's no way to get the format of the created image. For this reason, the format of each image is explicitly stored in Vulkan scene builder:
```cpp
std::vector<VkFormat> mSceneImageFormats;
```

## API-specific texture initialization
`ModernRenderableSceneBuilder` defines two functions for initializing the data necessary to create textures. The first one, `AllocateTextureMetadataArrays()`, simply allocates the storage for per-texture info arrays described above. The second one, `LoadTextureFromFile()`, is called for each texture and does the actual loading the data as well as filling in initialization info.

Both APIs use helper libraries to load a texture from file. D3D12 scene builder uses [DDSTextureLoader12](https://github.com/microsoft/DirectXTex/tree/master/DDSTextureLoader) from DirectXTex library. Vulkan scene builder uses [DDSTextureLoaderVk](https://github.com/Sixshaman/DDSTextureLoaderVk), which is a fork of DDSTextureLoader12 adapted to Vulkan.

Both loaders create the texture object when loading the texure. This is fine in Vulkan — the empty texture object is exactly what we need at this moment. In D3D12 this isn't the case — the texture object gets put into commited memory instead of placed, and it returns `ID3D12Resource*` instead of `ID3D12Resource2*`. For this reason, the returned texture is only used to obtain its description with `GetDesc()` and deleted.

After loading the texture, we also need to fill in subresource initialization info. Luckily for us, DDS files store the subresources explicitly, which allows the loaders to return per-subresource initialization info with loaded texture data. This returned info gets transformed into appropriate formats and saved in the scene builder subresource info arrays.

Another thing to note is alignment. D3D12 requires each mip row in the subresource data to be 256-byte aligned. The function `D3D12::RenderableSceneBuilder::LoadTextureFromFile()` handles it too, putting the data to appropriate offsets in `outTextureData`.

## API-specific resource initialization finishing
As with the initial initialization, `FinishBufferCreation()` and `FinishTextureCreation()` are implemented differently in D3D12 and Vulkan scene builders.

Both in D3D12 and Vulkan, `FinishBufferCreation()` allocates the memory for scene buffers. In Vulkan, the only other thing done is binding the buffer objects to this memory. In D3D12, we also need to create the buffer objects themselves and create vertex and index buffer views.

With textures in `FinishTextureCreation()`, it's kinda the opposite. D3D12 only creates the texture objects. Vulkan binds the texture objects to memory, and also creates a `VkImageView` for each texture.

## API-specific mappable buffer handling
The builders for both APIs store the intermediate buffer object to upload the data to GPU. D3D12 creates the buffer as a commited resource, and Vulkan also stores the memory object for the intermediate buffer:
```cpp
//D3D12::RenderableSceneBuilder
wil::com_ptr_nothrow<ID3D12Resource> mIntermediateBuffer;

//Vulkan::RenderableSceneBuilder
VkBuffer       mIntermediateBuffer;
VkDeviceMemory mIntermediateBufferMemory;
```

The function `CreateIntermediateBuffer()` creates this buffer and allocates the memory for it. The function `MapIntermediateBuffer()` maps the whole buffer contents to RAM and returns the pointer to the mapped memory. The function `UnmapIntermediateBuffer()` unmaps the buffer contents.

A different function is `MapDynamicConstantBuffer()`. This function maps the dynamic uniform data buffer to RAM. Unlike the intermediate buffer case, there's no unmapping counterpart, because this buffer is mapped persistently.

## API-specific initialization command submitting
The final step in both scene builders is to send the commands to GPU to finish the resource initialization.

The first function called is `WriteInitializationCommands()`, which records the initialization commands into a command list. In D3D12, these commands are copying the data from the intermediate buffer to textures, copying the data from the intermediate buffer to scene buffers, and putting the textures and buffers into the correct state with barriers. In Vulkan, there's also one additional step in the beginning — putting the textures into the TRANSFER_DST image layout. It's necessary because the initial layout for textures in Vulkan must be UNDEFINED.

The second function, `SubmitInitializationCommands()`, calls `ExecuteCommandLists()` in D3D12 and `vkQueueSubmit` in Vulkan.

The third function, `WaitForInitializationCommands()`, waits for the sent commands to finish.

After that the scene is fully initialized.

# Scene creating
With all the internal details covered, we can talk about the scene initialization itself.

The main scene initialization happens inside `Engine::CreateScene()`. Here we reset the `Scene` object, and create and fill the scene description. Then we initialize the renderable scene subsystem by calling `Renderer::InitScene()` and passing the renderable scene description to it. After that, we call `SceneDescription::BuildScene()`.

The `Renderer::InitScene()` method creates the corresponding scene builder, builds the internal `Renderer`'s scene, and returns the reference to it. 

If you look at the code of `Renderer::InitScene()` for both Vulkan and D3D12, you'll see one more step after `RenderableSceneBuilder::Build()`, which is initializing the descriptors of the scene objects. The whole descriptor creation process is explained in another page.