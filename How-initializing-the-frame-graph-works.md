# Frame graph builders and frame graph descriptions
Similar to [the scene](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-scene-works), the frame graph initialization process uses the *description* and the *builder* patterns. The reasons are similar — long initialization code suggests extracting it to the builder class, and for declarative rendering purposes the frame graph is described with separate logic-free class.

There are currently three frame graph builder classes: `D3D12::FrameGraphBuilder` and `Vulkan::FrameGraphBuilder` for the API-specific code, and `ModernFrameGraphBuilder` for the common code. Each frame graph class declares the corresponding builder as a `friend`.

The description class for frame graphs is called `FrameGraphDescription`.

To initialize the frame graph, the programmer creates a description object, fills it with passes and declares the connections between passes. Then the programmer creates a frame graph builder and calls its `Build` method, passing the description as a parameter.

# FrameGraphDescription
The frame graph description is defined in [FrameGraphDescription.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Common/FrameGraph/FrameGraphDescription.hpp).

The description defines the list of render passes making up the frame graph. Each pass is defined by its type (G-Buffer pass/Blur pass/Copy pass/etc.). The passes are stored in a hash table, with a name assigned to each pass:
```cpp
std::unordered_map<RenderPassName, RenderPassType> mRenderPassTypes;
```

Each pass defines a set of resources with a unique string id for each resource. The frame graph description defines a name for each of the resources. **Two resources with a same name defined in different passes count as separate uses of a single resource**. This is how the connections between passes are specified.

An example of the description of a frame graph that renders the scene into a G-buffer and copies the result onto another image, would define:
— A G-buffer pass and a copy pass;
— The same resource name for `GBufferPass::ColorBufferImage` and `CopyImagePass::SrcImage`;
— A different resource name for `CopyImagePass::DstImage`.

All resource names registered in the frame graph description are defined in `mSubresourceNames` member variable:
```cpp
std::vector<SubresourceNamingInfo> mSubresourceNames;
```

Where `SubresourceNamingInfo` is the name of the pass with the resource, the string id of the resource defined in the pass, and the name of the resource:
```cpp
struct SubresourceNamingInfo
{
	RenderPassName PassName;
	SubresourceId  PassSubresourceId;
	ResourceName   PassSubresourceName;
};
```

To avoid the confusion, from now on the term *resource* will mean a named resource used by multiple passes. The term *subresource* will be used for per-pass usage of a resource without the context of the frame graph as a whole.

The resource name for the image used as a swap chain backbuffer is stored separately:
```
ResourceName mBackbufferName;
```

To make a pass write data directly into backbuffer, add an entry to `mSubresourceNames` with `.PassSubresourceName = mBackbufferName` and `.PassName` and `.PassSubresourceId` referring to the corresponding output subresource of the corresponding pass.

## Pass parameters
Each render pass class defines a set of standard parameters. These parameters are defined as `static` member variables and functions in each pass. The parameters are:  
— `PassType` defines the type of the pass (G-Buffer, Copy, Blur, Depth Prepass, etc.). This parameter is unique for each pass class;  
— `PassClass` defines the minimal queue type for the pass (Graphics/Compute/Copy);  
— `PassSubresourceId` defines all subresource ids in the pass;  
— `ReadSubresourceIds` lists the ids of all subresources used as inputs;  
— `WriteSubresourceIds` lists the ids of all subresources used as outputs.  

Each pass also defines a function that returns a string for each per-pass subresource id:
```cpp
static inline constexpr std::string_view GetSubresourceStringId(PassSubresourceId subresourceId);
```

All of this is used to order the passes in the frame graph using template magic, without having to construct any pass objects. This template magic is defined in [RenderPassDispatchFuncs.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Common/FrameGraph/RenderPassDispatchFuncs.hpp).

The functions defined in `RenderPassDispatchFuncs` acquire the pass metadata from the the pass with a given `PassType`. These functions are:  
— `GetPassClass()` returns the `PassClass` for the pass;  
— `GetPassSubresourceCount` returns the number of subresources in the pass;  
— `GetPassSubresourceStringId` returns the string id of the per-pass subresource with a given index;  
— `GetPassReadSubresourceCount` returns the number of inputs in the pass;  
— `GetPassWriteSubresourceCount` returns the number of outputs in the pass;  
— `FillPassReadSubresourceIds` puts the ids of input subresources into a given array;  
— `FillPassWriteSubresourceIds` puts the ids of output subresources into a given array.

Each of these functions calls a corresponding predefined template function. To choose a template function to call, it uses `CHOOSE_PASS_FUNCTION_WITH_TYPE` macro. This macro chooses an implementation for the provided `PassType` using a `switch` statement.

Functions `GetPassReadSubresourceCount()` and `GetPassWriteSubresourceCount()` use templates defined in [RenderPassTraits.h](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Common/FrameGraph/RenderPassTraits.h). These templates check if a pass defines `ReadSubresourceIds` and `WriteSubresourceIds` arrays. Thanks to this, defining them is not necessary if the pass has no inputs or no outputs.

# ModernFrameGraphBuilder
The class `ModernFrameGraphBuilder` contains the main bulk of code for initializing the frame graph.

The class is defined in [ModernFrameGraphBuilder.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Common/FrameGraph/ModernFrameGraphBuilder.hpp). It defines the `Build()` function for building the frame graph, helper private functions, and `virtual` functions for API-specific code.

The class stores the reference to the frame graph being initialized:
```cpp
ModernFrameGraph* mGraphToBuild;
```

## Pass and resource storage
Each resource in the frame graph spans several subresources, one per render pass it's operated on. Some parts of the build process traverse all subresources for each pass, and some parts traverse all subresources for each resource. This leads to a special data structure sufficient for the both cases.

The idea to store all subresources in the frame graph in a single list. Each render pass gets a continuous range in this list. Each element stores a reference to the usage of the same resource in the previous pass, and a similar reference for the next pass.

In other words, all subresources for each pass are stored in a _subarray_ of the entire subresource list. All subresources for each resource are stored in a _linked sublist_ of the entire subresource list. This linked list is circular.

![Passes](https://user-images.githubusercontent.com/8112274/144417539-02fbf577-adab-4a36-b6da-377c6e5808c8.png)

The entire subresource list is stored in `mSubresourceMetadataNodesFlat` vector:
```cpp
std::vector<SubresourceMetadataNode> mSubresourceMetadataNodesFlat;
```

Here `SubresourceMetadataNode` describes a single subresource:
```cpp
//Describes a particular pass usage of the resource
struct SubresourceMetadataNode
{
	uint32_t PrevPassNodeIndex;     //The index of the same resources metadata used in the previous pass
	uint32_t NextPassNodeIndex;     //The index of the same resources metadata used in the next pass
	uint32_t ResourceMetadataIndex; //The index of ResourceMetadata associated with the subresource

	RenderPassClass PassClass; //The pass class (Graphics/Compute/Copy) that uses the node
};
```

The members `PrevPassNodeIndex` and `NextPassNodeIndex` are indices of the subresource in the previous and the next passes, respectively. The member `ResourceMetadataIndex` is the index of the resource in the resource list. `PassClass` is the type of pass for the subresource.

In debug builds, the pass and resource names are also stored in the subresource to simplify the debugging.

Another array stores the resources themselves:
```cpp
std::vector<ResourceMetadata> mResourceMetadatas;
```

Where `ResourceMetadata` describes a resource:
```cpp
//Describes a single resource
struct ResourceMetadata
{
	ResourceName Name; //The name of the resource

	TextureSourceType SourceType;    //Defines ownership of the texture (frame graph, swapchain, etc) 
	uint32_t          HeadNodeIndex; //The index of the head SubresourceMetadataNode
};
```

Each resource stores a name (mostly for debugging purposes), an element of `TextureSourceType` that defines the ownership of the resource, and the index of the head subresource node in `mSubresourceMetadataNodesFlat\`.

The render passes are stored in another array:
```cpp
std::vector<PassMetadata> mTotalPassMetadatas;
```

Where `PassMetadata` describes a render pass:
```cpp
//Describes a single render pass
struct PassMetadata
{
	RenderPassName Name; //The name of the pass

	RenderPassClass Class; //The class (graphics/compute/copy) of the pass
	RenderPassType  Type;  //The type of the pass

	uint32_t DependencyLevel; //The dependendency level of the pass

	Span<uint32_t> SubresourceMetadataSpan; //The indices of pass subresource metadatas
};
```

Each pass stores the pass name, the pass class (Graphics, Compute, Copy), the pass type (G-Buffer, Copy, Blur, etc.). Additionally it stores the [dependency level](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#dependency-levels) of the pass, and the span of subresources in `mSubresourceMetadataNodesFlat` relative to the pass.

## Miscellaneous pass and resource list info
To iterate over all subresources in the pass, the programmer iterates over the pass subresource span:
```cpp
for(uint32_t index = pass.SubresourceMetadataSpan.Begin; index < pass.SubresourceMetadataSpan.End; index++)
{
    SubresourceMetadata& subresourceMetadata = mSubresourceMetadataNodesFlat[index];
    //Do subresource-specific actions...
}
```

To iterate over all subresources in the resource, the programmer iterates over the linked sublist, starting from the head node:
```cpp
uint32_t index = resource.HeadNodeIndex;
do
{
    SubresourceMetadata& subresourceMetadata = mSubresourceMetadataNodesFlat[index];
    //Do subresource-specific actions...
    index = subresourceMetadata.NextNodeIndex;

} while(index != resource.HeadNodeIndex);
```

The frame graph builder guarantees that:
— Indices of the passes in `mTotalPassMetadatas` vector will correspond to indices of the passes in the frame graph being built;
— Indices of the resources in `mResourceMetadatas` vector will correspond to indices of the textures in the frame graph being built.

The frame graph handles present passes differently from regular passes in a lot of cases. Because of that, `ModernFrameGraphBuilder` has separate ranges for regular and for present passes:
```cpp
Span<uint32_t> mRenderPassMetadataSpan;
Span<uint32_t> mPresentPassMetadataSpan;
```

## Multi-frame passes and resources
Some passes, such as TAA, need to switch the input and output resources each frame. To handle this, SolarTears [creates](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#multi-frame-passes) a separate pass object for each unique per-pass resource combination.

Resources used in multi-frame passes also require separate copies for each frame.

Since the passes in the frame graph correspond to `PassMetadata` list in the frame graph builder, each multi-frame pass spans multiple `PassMetadata` copies in the pass list. Similarly, multi-frame resources span multiple `ResourceMetadata` copies in the resource list.

Not every multi-frame pass switches in the same way across frames. Some passes switch linearly, going through per-frame pass objects in cyclic order:
![MultiFramePasses](https://user-images.githubusercontent.com/8112274/145206321-01820afc-7e5f-495c-bab3-2966366abd93.png)

Swapchain-dependent passes switch based on the current frame backbuffer index:
![MultiFrameSwapchainPasses](https://user-images.githubusercontent.com/8112274/145210143-e40b3b3f-8a8b-4735-af72-4ff830ef92da.png)

Each resource contains a member of `SourceType` which describes if the passes using it should switch on linear basis or based on the backbuffer index.

## Connecting multi-frame passes
Suppose a multi-frame pass A switches between 3 output resources, and is connected to a pass B with 1 input resource:  
![PassesN1](https://user-images.githubusercontent.com/8112274/147740870-00f746b3-4371-425f-942c-0197c82d9cae.png)

To separate the resources handled by pass B, we duplicate pass B three times:
![PassesN11N](https://user-images.githubusercontent.com/8112274/147741597-ae879011-32c6-48b7-8786-dca3b2690451.png)

A similar logic would apply in the opposite case, where the pass A has 1 output resource and the pass B has 3 input resources. In other words, we solve *1 -> N* and *N -> 1* connections by duplicating the passes.  

Consider another case, where a multi-frame pass A switches between 3 output resources, and a pass B switches between 2 input resources. How to connect these passes?  

The answer is we can't. Unfortunately, I wasn't able to think of a way to solve *M -> N* connections. The class `ModernFrameGraphBuilder` explicitly forbids it, throwing an error after detecting a connection between multi-frame passes with different number of frames.

## Helper subresources for multi-frame passes
Suppose a single-frame resource is used in a multi-frame pass. For example, single-frame pass A writes to a resource G, and then multi-frame pass B reads from this resource:
![PassesHelperResources](https://user-images.githubusercontent.com/8112274/147813625-726697a9-a0dd-4d24-a1cb-6835c4429ecb.png)

The linked list of the resource G's subresources looks like this:  
*Usage of G in A* -> *Usage of G in B#1* -> *Usage of G in A* -> *Usage of G in B#2* -> ...

We have a conflict. The span of the pass A's subresources has a single copy of the subresource G, but subresources connecting to B#1 and B#2 can't be the same object, because their `PrevPassNodeIndex` and `NextPassNodeIndex` are different.

To solve this problem, we introduce *helper subresources*. Their only purpose is to create unique nodes for the subresources used in multi-frame passes. Helper subresource nodes are never stored in pass subresource spans.

With helper subresources, the linked list of the resource G changes:  
*Usage of G in pass A* -> *Usage of G in pass B#1* -> ***Helper** usage of G in pass A* -> *Usage of G in pass B#2* -> ...

`ModernFrameGraphBuilder` stores all helper subresources in a separate range from regular subresources:
```cpp
//The sole purpose of helper subresource spans for each subresources is to connect PrevPassNodeIndex and NextPassNodeIndex in multi-frame scenarios
Span<uint32_t>              mPrimarySubresourceNodeSpan;
std::vector<Span<uint32_t>> mHelperNodeSpansPerPassSubresource;
```

# Building the frame graph
The build process consists of ten major steps:
1. Registering the passes and resources provided in the frame graph description;
2. Sorting the passes in the order of traversion;
3. Initializing the additional pass data;
4. Validating the subresource linked lists;
5. Amplifying multi-frame pass and resource objects;
6. Initializing the additional resource data;
7. Creating the resource objects;
8. Creating the render pass objects;
9. Creating the inbetween-pass barriers;
10. Initializing the additional data for traversing.

## Registering the passes and resources
The function RegisterPasses() takes the data passed in the frame graph description and uses it to initialize the lists of frame graph passes, resources, and subresources. The logic is split into two functions, `InitPassList()` for registering passes and `InitSubresourceList()` for registering resources.

**Registering passes**  
The function `InitPassList()` creates an entry in `mTotalPassMetadatas` for each render pass in the description. It also creates the entry for the present pass. For each created entry, it allocates an empty subresource span in `mSubresourceMetadataNodesFlat`.  

**Registering resources**  
The function `InitSubresourceList()` creates a new resource for each _unique_ resource name in the description. For all subresources using this resource name the function assigns the id of the resource. It also creates the resource for the backbuffer.  

After finishing this step, the builder has the list of passes, resources and subresources. Each pass refers to a subresource span, and each subresource refers to a single resource entry.

## Sorting the passes
In this section, we'll call pass B *adjacent* to pass A, if pass A writes to pass B.

The frame graph traverses the passes in topological order: if pass B is adjacent to pass A, then pass A is traversed before pass B. It imposes an order for the render passes, and we perform the *topological sort* to create this order. The algorithm described here is the same one as in the amazing [article](https://levelup.gitconnected.com/organizing-gpu-work-with-directed-acyclic-graphs-f3fd5f2c2af3) by Pavlo Muratov.

First, we build the data structure called *adjacency list*. For each pass, it stores the indices of all adjacent passes. We also maintain two flags for each pass: "already visited" and "currently processed". We use the first one to only process each pass once, and the second one to detect circular dependencies.

After creating these data structures, we iterate through passes and for each pass we perform the steps:
1. If the pass is marked as both "already visited" and "currently processed", we have found a circular dependency. Signal a critical error.
2. If the pass is only marked as "already visited", do nothing more.
3. Mark the pass as "already visited" + "currently processed".
4. Iterate through adjacent passes and recursively perform these steps.
5. Unmark the pass as "currently processed".
6. Add the pass to the list of sorted passes.

This approach puts the passes into depth-first order. The bottom-level passes make it first to the sorted list, and the top-level passes make it last. After iterating through passes, we reverse the list, so top-level passes become the first and bottom-level passes become the last.

Sorting the passes topologically lets us assign a [dependency level](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#dependency-levels) to each pass. These dependency levels further simplify the frame graph traversal and open the door for multi-threading.

The function `SortPasses()` implements the topological sort and assigns a dependency level to each pass.

**Building the lists of read and written subresources**  
To create the adjacency list, we need to know which passes are adjacent to each other. To do this, for each pass we build the set of input subresources and the set of output subresources, and then we check if these sets intersect for each pair of passes.

The function `BuildReadWriteSubresourceSpans()` creates these sets in the form of sorted lists of resource indices. It iterates over all passes and for each pass, it calls `FillPassReadSubresourceIds()` and `FillPassWriteSubresourceIds()` to obtain the subresource node indices of the input and output subresources of the pass. For each subresource node obtained, it gets the resource id of the subresource and stores it in the respective span.

After iterating over all passes, the function sorts all generated spans of input and output resource ids for passes.

**Building the adjacency list**  
Once we have the sorted spans of input and output resources for each pass, we can quickly check if two passes are adjacent. To do this, we simultaneously iterate over an input span of one pass and an output span of the other pass. If they have at least one common element, the pass with the input span is adjacent to the pass with the output span. This check is implemented in `ModernFrameGraphBuilder::SpansIntersect()` function.

To build the adjacency list, we iterate over all passes, and for each pass we iterate all other passes. For each pair of passes, we check if the input and output resource spans intersect, and if they do, we add the pair of passes to the adjacency list. This is done in `ModernFrameGraphBuilder::BuildAdjacencyList()` method.

**Topological sort**  
The next step is the topological sort itself, which is done in the `ModernFrameGraphBuilder::SortRenderPassesByTopology()` function.

First, we allocate the array for "already visited" and "currently processed" flags and recursively traverse the passes array, using `ModernFrameGraphBuilder::TopologicalSortNode()` method. This method uses this array and the adjacency list as the additional info, and calculates the new sorted index for the pass. This index is placed into `inoutPassIndexRemap` array.

Next, we remap the sorted index array from "Old pass index -> Sorted pass index" to "Sorted pass index -> Old pass index". We'll need this information to calculate the dependency levels.

Finally, we put `mTotalPassMetadatas` into the new sorted order.

**Assigning dependency levels**  
When render passes are sorted in topological order, we can calculate the dependency level for each pass. This is done in `ModernFrameGraphBuilder::AssignDependencyLevels()` function.

The algorithm goes as follows:  
1. Assign the dependency level 0 for each pass;
2. For each pass with dependency level D, recursively iterate over all adjacent passes. For each adjacent pass with dependency level A, assign the new dependency level A' = max(A, D + 1).

The adjacency list that we have stores the old pass indices, before the topological sort. This is why we need the "Sorted pass index -> Old pass index" mapping information. The function `AssignDependencyLevels()` uses this information along with the old adjacency list.

**Sorting render passes by the dependency level**  
The final step in pass sorting is the sort by dependency level. We need this to create separate blocks of render pass objects for each dependency level, which enables us independent multithreaded processing.

This step is done in `ModernFrameGraphBuilder::SortRenderPassesByDependency()` function. It's as simple as calling `std::stable_sort()` with the dependency level as the key.

After finishing this step, the builder knows the final order of render pass objects.

## Initializing augmented data 
The function `InitAugmentedPassData()` initializes various information both for the further frame graph building and final frame graph traversal:  
— Marking the passes to use dedicated compute and copy queues;  
— Creating the blocks of render pass objects with the same dependency level.

**Marking the passes to use dedicated queues**  
Remember that render pass objects store the queue type in `PassMetadata::Class` member. The function `AdjustPassClasses()` finds the optimal queue type for each pass and assigns it to each pass object.

Currently SolarTears doesn't support async compute and async copy, so `AdjustPassClasses()` simply assigns `RenderPassClass::Graphics` to each pass object.

**Creating the spans of pass objects with the same dependency level**  
Frame graph [stores](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#dependency-level-storage) separate spans for the passes with different dependency levels. The function `ModernFrameGraphBuilder::BuildPassSpans()` creates these spans in the frame graph.

Since we've previously sorted the passes by the dependency level, the task is trivial. We iterate over all passes and for ith pass we compare the dependency level to the level of (i-1)th pass. If they differ, we add the new span to the list.

After this step, we have most of the data for render pass objects initialized.

## Initializing the linked lists of subresources
Most passes need to know the states of their subresources in the previous and the next passes. To make it possible, each subresource node stores the indices of the nodes for the previous and the next pass. These indices are `SubresourceMetadataNode::PrevPassNodeIndex` and `SubresourceMetadataNode::NextPassNodeIndex`, respectively.

At this point of the build process, these indices are not yet initialized. The function `ValidateSubresourceLinkedLists()` initializes them.

Because we have sorted the passes in topological order, having pass A ordered before pass B means frame graph executes pass A before pass B. In turn, it means subresource nodes referred by these passes should have the same order.

To initialize the links between subresource nodes, we iterate over all subresource nodes for each render pass in topological order. To keep track of the subresource node links, we create an array to store the last found subresource node for each resource. For each subresource in the loop iteration we check this last node found. This is the subresource node for the previous pass, which we use to initialize `PrevPassNodeIndex` of the current subresource node and `NextPassNodeIndex` of the last subresource node.

After iterating over the passes, we need to connect the last and the final subresource nodes in each resource, making each resource's linked list circular. This is simple: after we iterated over all passes, the final subresource nodes for each resource are stored in the last subresource node array. And all subresource nodes that don't have `PrevPassNodeIndex` initialized are the first nodes of the resource. We use this information and traverse the subresource nodes again to initialize the circular links.

After this step, we have a linked list of subresources for each resource, and can traverse it both ways.

## Amplifying multi-frame passes and resources
Perhaps the most complex part of `ModernFrameGraphBuilder` is resource and pass amplification. This is done in `ModernFrameGraphBuilder::AmplifyResourcesAndPasses()` function. The function has four major steps:  
1) Preparing the resource remap information;  
2) Amplifying resources;  
3) Amplifying render passes;  
4) Amplifying subresources.  

The last step is what makes the function complicated. We've already initialized the links between subresource nodes in the previous step, and these links must be preserved in the amplified version. Moreover, in multi-frame contexts the links between subresources should be *cross-resource*: two resources belonging to adjacent frames should have their last and first subresource nodes connected. This is the reason we can't make the previous step of initializing the links after amplifying the resources; once we've done it, all context about inter-frame connections is lost.

The terms used here: **non-amplified** pass/resource/subresource refers to the object _before_ this step, **amplified** (range of) passes/resources/subresources refers to all per-frame copies of a single object, and **per-frame** pass/resource/subresource refers to a single copy of the object.

**Preparing the resource remap information**  
The function starts with preparing the _resource remap_ list. For each non-amplified resource, this list stores the span of amplified resource copies.

To do it, we check all resources referred by each pass, and for each resource we record the total frame count. Since we [can't connect](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#connecting-multi-frame-passes) an M-frame pass to an N-frame pass, we check that no resource has different non-1 frame count in multiple passes. The frame counts are recorded into span sizes in the resource remap list.

**Amplifying the resources**  
Next, we amplify the resources. We iterate over all resources and create [Frame Count] copies of each one. The base index of each amplified resource span gets recorded into the resource remap list.

**Amplifying the render pass objects**  
Next, we amplify the render passes. This step is trickier. Since passes can contain several multi-frame resources, we need to take each resource into account to find the total number of per-frame pass copies needed. Also, because frame graph [distinguishes](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#multi-frame-pass-storage) between swapping the passes linearly or by the backbuffer index, we need to find the pass' swap type. Both tasks are handled by `ModernFrameGraphBuilder::FindFrameCountAndSwapType()` function.

This function iterates over all resources referenced by the pass and calculates the total frame count as the least common multiplier of resources' frame counts. It also checks `TextureSourceType` member to see if the resource is a backbuffer, and if so, it sets the pass swap type to swap per backbuffer index. These values are used to initialize the entries of `mFrameSpansPerRenderPass` of the frame graph.

**Amplifying subresource nodes**  
The final and most complex part is amplifying the subresources. First, we allocate the memory for all new nodes, and for each non-amplified subresource record the index of the pass that owned it. We'll use this information to find the correct per-frame indices of the previous and next passes of the subresource.

After the preparation, we initialize three members of each subresource node: `PrevPassNodeIndex`, `NextPassNodeIndex` and `ResourceMetadataIndex`. To do it, we iterate over all amplified pass spans. For each per-frame pass object in each span we iterate over all allocated subresource nodes. 

To initialize the resouce metadata index of the subresource node, we first find the amplified resource span of the subresource's resource. This resource span is stored in the resource remap list. Using the `ResourceMetadataIndex` of the non-amplified subresource node, we get the resource span of the amplified subresource node. Then we find the resource frame index as <pass frame index> modulo <resource span size>. This is the `ResourceMetadataIndex` of the subresource node.

Finding the correct `PrevPassNodeIndex` and `NextPassNodeIndex` is tricky. The previous and the next pass for the subresource can either be in a different frame or in the same frame. The previous and the next pass can have different number of frames as the current pass. There even are scenarious forcing us to create [helper subresource nodes](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#helper-subresources-for-multi-frame-passes).

First thing to note: the amplification does not change the order of subresource nodes within the pass. All per-frame passes in amplified pass use the same semantics for each input and output subresource. Moreover, the original non-amplified pass uses the same semantics for its subresource too. This means that to calculate per-frame subresource id in the previous/next pass, we only need to find the per-frame index of the previous/next pass itself.

The functions `CalculatePrevPassFrameIndex()` and `CalculateNextPassFrameIndex()` serve this purpose for the previous and the next pass, respectively. Given the non-amplified index of the previous/next pass, the non-amplified index of the current pass, and the frame index of the current pass, they return the correct frame index of the previous/next pass.

Both functions return different results depending if the previous/next pass is within the same frame (i.e. the connection between subresource nodes does not cross frame bounds), or if it's actually in the previous/next frame.

Because we sorted the passes in the order of traversal, we can use non-amplified pass indices to check if two passes belong to the same frame or different frames:  
— If the previous pass index is LESS than the current pass index, they belong to the same frame.  
— If the previous pass index is GREATER than the current pass index, they belong to different frames.  
— If the next pass index is GREATER than the current pass index, they belong to the same frame.  
— If the next pass index is LESS than the current pass index, they belong to different frames.

![FramesPrevNext](https://user-images.githubusercontent.com/8112274/151698048-a2cb5eae-a12d-465f-8bb4-5b73315f946d.png)

If two passes belong to the same frame, the current pass frame index is the same as the previous/next pass frame index. Otherwise in the general case, the previous/next pass frame index is calculated with a formula:  
`<Previous pass frame index> = (<Current pass frame index> - 1) modulo <Common frame count>`  
`<Next pass frame index> = (<Current pass frame index> + 1) modulo <Common frame count>`  

Where _common frame count_ is the least common multiplier of frame counts of two passes.

Moving on. There are two possible cases for the frame index we just obtained: the previous/next pass either has enough frames for this index to be valid, or not. In the first case, we take the per-frame pass object with this pass index, take its subresource node span, and get the necessary subresource. That's it! This is the per-frame previous/next subresource node.

If the previous/next pass does not have enough frames, we need to create a [helper subresource node](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#helper-subresources-for-multi-frame-passes) for every possible extra frame. The function `AllocateHelperSubresourceSpan()` allocates the necessary number of helper subresources, using a given subresource as a template. The helper subresource with the extra frame index is the per-frame previous/next subresource that we need.

After finding previous/next subresource, we connect it to the current subresource, initializing `PrevPassNodeIndex` and `NextPassNodeIndex` of two subresource. If frame graph description is complete, these values should be initialized for all subresources after amplification.

After this step, we have all per-frame passes and resources initialized.

## Initializing additional resource data
The function `InitAugmentedResourceData()` initializes the various resource- and subresource-related data:  
— Head subresource nodes for each resource;  
— API-specific data for each subresource.

**Initializing resource head nodes**
To traverse all subresources of a given resource, we need to know at least one node of the subresourse linked list. We store this index in `HeadNodeIndex` member of each resource.

For convenience, `HeadNodeIndex` always refers to the earliest used subresouce. Using the fact that passes and their subresource spans are sorted in the order of traversal, we find the earliest subresource node by iterating over all subresources in `mSubresourceMetadataNodesFlat`, and checking if their resource's `HeadNodeIndex` is initialized. If it's not, it's the first time we encountered the usage of the resource; we initialize `HeadNodeIndex` with the current index.

**Initializing API-specific subresource data**  
The function `InitMetadataPayloads()` initializes API-specific subresource information. The function has different implementations in D3D12 and Vulkan. In both cases, it iterates over all pass objects and creates an additional API-specific record for each resource in the pass. The record contains info such as subresource format, pipeline usage flags, miscellaneous flags.

The record is initialized with pass-specific [template functions](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#pass-parameters) defined in each API. 

**Propagating API-specific subresource data**  
Some passes in the previous step don't have enough information to completely initialize API-specific subresource records. For example, the copy pass doesn't know anything about the formats of the input and output resources, besides the fact the formats should be equal. Fortunately, we can *propagate* this data from other subresources.

Two types of propagation are possible: _vertical propagation_ (between two subresources in a single resource) and _horizontal propagation_ (between two subresources in a single pass). The function `PropagateSubresourcePayloadData()` propagates the data in both ways, continuing until no data is propagated on the iteration.

The vertical propagation is implemented in API-specific `PropagateSubresourcePayloadDataVertically()` function. Both in D3D12 and Vulkan, we propagate the data from an earlier subresource to a later subresource. 

For example, consider a resource accessed by two passes. The first pass specifies RGBA8 format for the subresource, the second pass doesn't specify any. We *vertically propagate* RGBA8 from the first subresource to the second one, specifying that it should also use the same format.

The horizontal propagation is implemented in API-specific `PropagateSubresourcePayloadDataHorizontally()` function. In both D3D12 and Vulkan it has a different implementation for each pass.

For example, consider a copy pass. Suppose the input subresource has RGBA8 format, and the output subresource has unspecified format. We know that output subresource should have the same format as the input subresource. Hence, we **horizontally propagate** RGBA8 from the input subresource to the output subresource.

After this step, we have everything ready for the actual initialization of the real frame graph data.

## Creating the resource objects
The meaning of a "resource" we've been using up to this point is close to D3D12's `ID3D12Resource*` and Vulkan's `VkImage`. It is an object describing general texture properties.

The meaning of a "subresource" is close to D3D12's texture descriptor and Vulkan's `VkImageView`. It is an object describing a single usage of a texture.

We create API-specific texture objects using our `ResourceMetadata` records. Similarly, we create API-specific descriptor/image view objects using our `SubresourceMetadataNode` records. The API-specific functions `CreateTextures()` and `CreateTextureViews()` implement these two processes, respectively. The function `BuildResources()` encapsulates the two calls.

After this step, all API-specific resource data is initialized.

## Creating the render pass objects
The API-specific function `BuildPassObjects()` creates API-specific [render pass objects](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#api-specific-render-passes). Both in D3D12 and Vulkan, it iterates over `PassMetadata` records and creates a render pass object of corresponding type for each record.

After this step, all API-specific pass data is initialized.

## Creating the barriers
The frame graph stores [two sets](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#barrier-storage) of resource barriers per pass: the barriers before pass and the barriers after pass. The API-specific functions `CreateBeforePassBarriers()` and `CreateAfterPassBarriers` create the corresponding barriers for a given pass. Each API has its own rules for the barriers creation, and we'll talk about these rules later.

The function `BuildBarriers()` iterates over all `PassMetadata` records and calls these functions for each pass.

After this step, the frame graph is almost ready for the traversal.

## Initializing the additional data for traversing
The final step of the build process is initializing all additional data API-specific frame graphs might need. The API-specific function `InitializeTraverseData()` implements this step. In both D3D12 and Vulkan, it initializes the [temporary buffer](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#frame-graph-traversal) for the traversal.

This concludes the description of `ModernFrameGraphBuilder::Build()` function.

# API-specific frame graph builders
The classes `D3D12::FrameGraphBuilder` and `Vulkan::FrameGraphBuilder` implement the API-specific frame graph builder needs: storing specific per-subresource data, creating the actual pass objects, resource objects, and barriers.

Both API-specific builders have a `Build()` function that takes a `FrameGraphDescription` and an additional `FrameGraphBuildInfo` parameter containing the references to high-level manager objects such as memory manager or shader loader. The function saves these references and passes the work to `ModernFrameGraphBuilder::Build()`.

## Extended pass parameters
Each render pass [defines](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#pass-parameters) a set of standard parameters. These parameters are further extended for each API, again using the template magic. This magic is defined in [D3D12RenderPassDispatchFuncs.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/D3D12/FrameGraph/D3D12RenderPassDispatchFuncs.hpp) and [VulkanRenderPassDispatchFuncs.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Vulkan/FrameGraph/VulkanRenderPassDispatchFuncs.hpp). Each file defines:  
— The function `MakeUniquePass()` to create a `unique_ptr` of the pass of given type;  
— The function `RegisterPassSubresources()` to initialize the API-specific subresource metadata in a pass;  
— The function `PropagateSubresourceInfos()` to [horizontally propagate](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#initializing-additional-resource-data) the subresource metadata within a pass.

## Obtaining subresource information
To create render pass objects, we often need subresource-specific information. In particular, a render pass might need the resource objects or the subresource formats. This data is managed by the frame graph builder.

To provide the necessary data to each pass object, each API-specific builder defines a set of functions to obtain the data for the given subresource in a given pass:  
— `GetRegisteredResource()` returns the texture object associated with the subresource;  
— `GetRegisteredSubresource()` (Vulkan) and `GetRegisteredSubresource(SrvUav|Rtv|Dsv)()` (D3D12) return the view/descriptor associated with the subresource;  
— Other `GetRegisteredSubresource*()` functions return the subresource-specific data (format, state, etc.);  
— `GetPreviousPassSubresource*()` functions return the subresource-specific data for the previous pass of the subresource;  
— `GetNextPassSubresource*()` functions return the subresource-specific data for the next pass of the subresource.

Each API-specific builder defines its own set of functions like this. All functions are implemented similarly. They findd the flat subresource index for the given pass + per-pass subresource index combination, and take the necessary data from `mSubresourceMetadataPayloads` or `mSubresourceMetadataNodesFlat`.

## Subresource metadata payloads
Both API-specific builders also store additional data records for each subresource node. These records are called `subresource payloads` and stored in `mSubresourceMetadataPayloads` member of each API-specific frame graph. The ith element of `mSubresourceMetadataPayloads` corresponds to ith element of `ModernFrameGraphBuilder::mSubresourceMetadataNodesFlat`.

Both builders define `InitMetadataPayloads()` function that initializes all subresource payloads within the frame graph builder. The initialization happens in three steps:  
— Initializing the subresource payloads for "primary" passes. We iterating over all render passes and ask each one to initialize the provided subresource span. API-specific render passes define `RegisterPassSubresources()` function to do this;  
— Initializing the subresource payload for the backbuffer in the present pass. We obtain the necessary values from the swapchain;  
— Initializing the payloads of [helper subresource nodes](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#helper-subresources-for-multi-frame-passes). We copy the necessary values from the primary nodes.

Both builders also define the functions for horizontal and vertical [propagation](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#initializing-additional-resource-data) of the subresource data. The vertical propagation is heavily API-specific; the horizontal propagation happens using `PropagateSubresourceInfos()` functions defined for each pass type.

# D3D12 frame graph builder
The class `D3D12::FrameGraphBuilder` implements the specific methods for building `D3D12::FrameGraph`. It's defined in [D3D12FrameGraphBuilder.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/D3D12/FrameGraph/D3D12FrameGraphBuilder.hpp).

The class stores the reference to the frame graph being initialized:
```cpp
FrameGraph* mD3d12GraphToBuild;
```

The function `D3D12::FrameGraphBuilder::Build()` takes a `D3D12::FrameGraphBuildInfo` parameter. We use this parameter to pass `ID3D12Device*` for the D3D12-specific object initialization, `ShaderManager*` for shader loading and root signature creation, and `MemoryManager*` for allocating the memory for frame graph resources. We store these parameters in the frame graph builder and pass the work to `ModernFrameGraphBuilder::Build()`.

## Subresources in D3D12 frame graph builder
Each subresource payload in D3D12 builder defines the resource format in a pass, the resource state in a pass, the index of the descriptor in the corresponding heap, and additional flags:
```cpp
struct SubresourceMetadataPayload
{
	DXGI_FORMAT           Format;
	D3D12_RESOURCE_STATES State;
	UINT32                DescriptorHeapIndex;
	UINT32                Flags;
};
```

The only currently possible flag is `TextureFlagBarrierCommonPromoted`, indicating the resource does not require a transition barrier, and instead relies on [common state promotion](https://docs.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12#common-state-promotion).

Each pass can access the current format and the previous, current and next state of any of its subresources, using the [corresponding functions](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#obtaining-subresource-information).

## Subresource metadata propagation in D3D12 frame graph builder
The horizontal [subresource metadata propagation](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#initializing-additional-resource-data) is specific for each pass. Each D3D12 render pass defines a `PropagateSubresourceInfos()` function, which translates the metadata from pass subresources to other pass subresources.

On the other hand, the vertical propagation is implemented in the function `PropagateSubresourcePayloadDataVertically()` of the frame graph builder. The function iterates over all subresources of a given resource, and translates the metadata from each subresource to the next subresource. The translation follows the set of rules:  
1. If the next subresource has unspecified format, we translate the format from the current subresource to the next subresource.
2. If the current subresource has COMMON state, and the next subresource's state allows the [common state promotion](https://docs.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12#common-state-promotion), we mark the next subresource with `TextureFlagBarrierCommonPromoted` flag.  
3. If the current subresource is marked with `TextureFlagBarrierCommonPromoted`, and we don't call `ExecuteCommandLists()` before using the next subresource, and two subresources have the same state, the next subresource state should still count as "promoted from common". So we mark the next subresource with `TextureFlagBarrierCommonPromoted` too.  
4. If the current subresource is marked with `TextureFlagBarrierCommonPromoted`, and we call `ExecuteCommandLists()` call between subresource usages, and the current resource state is read-only, the resource state implicitly decays to COMMON. So if the next resource state is again promoteable from COMMON, we mark the next subresource with `TextureFlagBarrierCommonPromoted`.

We check for `ExecuteCommandLists()` call between subresource usages by checking the pass queue type of each subresource. If they are different, there's a definetely a `ExecuteCommandLists()` between the usages, otherwise the frame graph is ill-formed.

## Creating the textures in D3D12 frame graph builder
The implementation of `CreateTextures()` in the D3D12 builder creates the texture objects in three major steps:
1. Initializing the `D3D12_RESOURCE_DESC1` for each resource to create;
2. Allocating a single heap for all resources;
3. Creating each resource using `ID3D12Device8::CreatePlacedResource1()`.

To initialize the resouce descs, we iterate over all `ResourceMetadata` records in the frame graph. We skip the backbuffer resources, because swapchain manages their creation instead of the frame graph. For each resource, we also need to iterate over all its subresources to fill a few gaps:  
— The resource flags should include all possible states of the resource;  
— The resource format should be `TYPELESS` if at least two subresources have different formats;  
— For resources used as RTV or DSV, we want to know the format for the `pOptimizedClearValue` parameter in `CreatePlacedResource()`.

For non-`TYPELESS` resources, the format for `pOptimizedClearValue` is the same as the format in `D3D12_RESOURCE_DESC`. For `TYPELESS` DSV resources, we can calculate the depth-stencil format value from the typeless one. However, for RTV resources it's different. For example, if the resource format is R16_TYPELESS, we don't know if `pOptimizedClearValue` should contain `R16_UNORM` or `R16_FLOAT`. Because of this, we create a separate array for the optimized clear formats for typeless resources.

In addition, we mark each DSV resource with `D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE`, if we never use it as a shader resource.

After creating the list of resource descs, we allocate the memory for all resources, using `D3D12::MemoryManager`.

In the final step of creating the resources, we iterate over all `ResourceMetadata` records again. We check again if the resource is a backbuffer; if it is, we grab an image from the swapchain. Otherwise, we take the `D3D12_RESOURCE_DESC` we filled earlier for the resource and create an `ID3D12Resource*` object. In both cases, we add the resource to the frame graph resource list.

For each resource we create, we set the `InitialState` parameter of `CreatePlacedResource()` to the state of the last subresource. It effectively puts each resource in "just before the next frame" state.

## Creating the descriptors in D3D12 frame graph builder
The implementation of `CreateTextureViews()` in D3D12 frame graph builder creates SRV/UAV/RTV/DSV descriptors for the frame graph subresources. We only create new descriptors if necessary: two subresources within a resource with the same format and same usage share the descriptor, and some resource states (i.e. COPY_DEST) do not need a descriptor at all.

The frame graph manages the descriptor heaps of all three types: RTV, DSV and CBV/SRV/UAV. The last one is non-shader-visible and is only [used as backup storage](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#api-specific-descriptor-storage). The descriptor heap manager copies the descriptors from this heap to the shader visible heap after the frame graph initialization. This feature lets us manage the scene and frame graph descriptors separately.

We create the descriptors in the corresponding heap based on the subresource state:  
— If the state is `NON_PIXEL_SHADER_RESOURCE` or `PIXEL_SHADER_RESOURCE`, we create an SRV descriptor in the SRV/UAV/CBV heap;  
— If the state is `UNORDERED_ACCESS`, we create a UAV descriptor in the SRV/UAV/CBV heap;  
— If the state is `RENDER_TARGET`, we create an RTV descriptor in the RTV heap;  
— If the state is `DEPTH_READ` or `DEPTH_WRITE`, we create a DSV descriptor in the DSV heap.

[Helper subresources](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#helper-subresources-for-multi-frame-passes) do not have descriptors.

First, we need to find how many descriptors we need to create. For each descriptor heap type, we create a list of subresources. We'll use the ith subresource in each list to create the ith descriptor in the corresponding heap.

We iterate over all resources in the frame graph builder, and for each resource we iterate over its subresources. For each subresource we check the state. If the state requires a descriptor, we check if we already have a descriptor index for this (resource, format, descriptor type) triplet. If we do, assign this descriptor index to the subresource. Otherwise, assign a new one, remember it for this triplet, and store the subresource index in the per-heap subresource list. 

Now when we know the number of descriptors of each type, we create the descriptor heap objects. After that, we iterate over each list of subresources and create the descriptor object of corresponding type in the corresponding heap.

## Creating the barriers in D3D12 frame graph builder
The functions `CreateBeforePassBarriers()` and `CreateAfterPassBarriers()` create the resource barriers to execute before the given pass and after the given pass, respectively. In both cases, we have a set of rules indicating which barrier we need, and if we need a barrier at all. These rules depend on the on the previous/next resource state, previous/next pass queue, and on the common state promotion.

There are several principles these rules are based on:  
— If the state of a resource doesn't change between two passes, no barrier is needed;  
— If the state of a resource changes between two passes, and the rules for [common state promotion/decay](https://docs.microsoft.com/en-us/windows/win32/direct3d12/using-resource-barriers-to-synchronize-resource-states-in-direct3d-12#common-state-promotion) are followed, no barrier is needed;  
— If the state of a resource changes between two passes, and the subresource does not fall into the category of common state promotion/decay, we need a resource transiton barrier;  
— If the state of a resource changes between two passes, and two passes have different queue types, the barrier should belong to the pass that recognizes both states.

In case of ambiguity, where both after-pass barrier for the previous pass and before-pass barrier for the current pass are valid choices, we choose the first option.

For before-pass barriers, we compare each subresource in the pass with the subresource in the previous pass. The rules are:
1. If both passes have the same queue type, and both subresources have the same resource state, we don't need a barrier.
2. If both passes have the same queue type, the previous state was PRESENT, and the current subresource is marked as "promoted from common", the state is promoted from PRESENT. We don't need a barrier.
3. If both passes have the same queue type, and the current state is PRESENT, we have already created the barrier for this pair of subresources for the previous pass.
4. If both passes have the same queue type in other cases, we create a new transition barrier.
5. If the command queue switches from Graphics to Compute between passes, and the current subresource is marked as "promoted from common", we don't need a barrier.
6. If the queue switches from Graphics to Compute, the previous subresource is read-only and marked as "promoted from common", and the current subresource isn't marked as "promoted from common", the subresource state decays to COMMON on the `ExecuteCommandLists()`, but is not promoted again on the new queue. We create a new transition barrier.
7. If the queue switches from Graphics to Compute, and both subresources have the same resource state, we don't need a barrier.
8. If the queue switches from Graphics to Compute in other cases, we have already created the barrier for this pair of subresources for the previous pass.
9. If the queue switches from Compute to Graphics, and the current subresource is marked as "promoted from common", we don't need a barrier.
10. If the queue switches from Compute to Graphics, the previous subresource is read-only and marked as "promoted from common", and the current subresource isn't marked as "promoted from common", the subresource state decays to COMMON on the `ExecuteCommandLists()`, but is not promoted again on the new queue. We create a new transition barrier.
11. If the queue switches from Compute to Graphics, and both subresource states are recognized by the compute queue, we have already created the barrier for this pair of subresources for the previous pass.
12. If the queue switches from Compute to Graphics, and the new state is not recognized by the compute queue, we need a new transition barrier.
13. If the queue switches from Compute to Graphics, and both subresources have the same resource state, we don't need a barrier.
14. If the queue switches from Compute or Graphics to Copy, the previous subresource is read-only and marked as "promoted from common", the state decays to COMMON on the `ExecuteCommandLists()` call. Because COMMON is the only valid state on Copy queue, we don't need a barrier.
15. If the queue switches from Compute or Graphics to Copy in other cases, we have already created the barrier for this pair of subresources for the previous pass.
16. If the queue switches from Copy to Compute or Graphics, and the current subresource is marked as "promoted from common", we don't need a barrier.
17. If the queue switches from Copy to Compute or Graphics, and the current subresource is not marked as "promoted from common", we create a new transition barrier.

For after-pass barriers, we compare each subresource in the pass with the subresource in the next pass. The rules are:
1. If both passes have the same queue type, and both subresources have the same resource state, we don't need a barrier.
2. If both passes have the same queue type, the current subresource is read-only and marked as "promoted from common", and the next state is PRESENT, the state decays to PRESENT. We don't need a barrier.
3. If both passes have the same queue type, and the next state is PRESENT in other cases, we need a transition barrier to PRESENT.
4. If both passes have the same queue type in other cases, we'll create the barrier for this pair of subresources for the next pass. 
5. If the command queue switches from Graphics to Compute between passes, and the next subresource is marked as "promoted from common", we don't need a barrier.
6. If the queue switches from Graphics to Compute, the current subresource is read-only and marked as "promoted from common", and the next subresource isn't marked as "promoted from common", the subresource state decays to COMMON on the `ExecuteCommandLists()`, but is not promoted again on the new queue. We'll create the barrier for this pair of subresources for the next pass.
7. If the queue switches from Graphics to Compute, and both subresources have the same resource state, we don't need a barrier.
8. If the queue switches from Graphics to Compute in other cases, we need a transition barrier.
9. If the queue switches from Compute to Graphics, and the next subresource is marked as "promoted from common", we don't need a barrier.
10. If the queue switches from Compute to Graphics, the current subresource is read-only and marked as "promoted from common", and the next subresource isn't marked as "promoted from common", the subresource state decays to COMMON on the `ExecuteCommandLists()`, but is not promoted again on the new queue. We'll create the barrier for this pair of subresources for the next pass. We don't need a barrier.
11. If the queue switches from Compute to Graphics, the current subresource is read-only and marked as "promoted from common", and the next subresource state is PRESENT, the state decays to PRESENT. We don't need a barrier.
12. If the queue switches from Compute to Graphics, and both subresource states are recognized by the compute queue, we need a transition barrier.
13. If the queue switches from Compute to Graphics, and the new state is not recognized by the compute queue, we need a barrier, but we can't execute it on this queue. We'll create the barrier for this pair of subresources for the next pass.
14. If the queue switches from Compute to Graphics, and both subresources have the same resource state, we don't need a barrier.
15. If the queue switches from Compute or Graphics to Copy, the current subresource is read-only and marked as "promoted from common", the state decays to COMMON on the `ExecuteCommandLists()` call. Because COMMON is the only valid state on Copy queue, we don't need a barrier.
16. If the queue switches from Compute or Graphics to Copy in other cases, we need a new transition barrier.
17. If the queue switches from Copy to Compute or Graphics, and the next subresource is marked as "promoted from common", we don't need a barrier.
18. If the queue switches from Copy to Compute or Graphics, and the next subresource is not marked as "promoted from common", we need a barrier, but we can't execute it on this queue. We'll create the barrier for this pair of subresources for the next pass.

# Vulkan frame graph builder
The class `Vulkan::FrameGraphBuilder` is defined in [VulkanFrameGraphBuilder.hpp](https://github.com/Sixshaman/SolarTears/blob/master/Sources/SolarTears/Rendering/Vulkan/FrameGraph/VulkanFrameGraph.hpp). It implements methods to initialize `Vulkan::FrameGraph`.

The builder stores a reference to the frame graph being initialized:
```cpp
FrameGraph* mVulkanGraphToBuild;
```

The `Build()` function in the Vulkan frame graph takes an additional `Vulkan::FrameGraphBuildInfo` parameter. We use this parameter to pass `InstanceParameters*` and `DeviceParameters*` for extension- and GPU-specific limits, `MemoryManager*` to initialize the resources, `DeviceQueues*` to obtain the queue family indices, and `WorkerCommandBuffers*` to set up the initial resource states. We save these references and pass the work to the `ModernFrameGraphBuilder::Build()`.

## Descriptor validation in Vulkan frame graph builder
Unlike the D3D12 builder, the Vulkan builder has an additional step of _validating the descriptors_, implemented in `ValidateDescriptors()` function.

The frame graph in Vulkan [stores](https://github.com/Sixshaman/SolarTears/wiki/How-the-frame-graph-works#api-specific-descriptor-storage) all per-pass descriptors in a single large list. Each render pass refers to a range in this list. For several reasons, we can only create this list of descriptors after initializing all passes. The step of validating the desciptors iterates over all passes and initializes the range for each one.

The whole process of Vulkan descriptor management will be described in another article.

## Subresources in Vulkan frame graph builder
The [subresource payloads](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#subresource-metadata-payloads) in `Vulkan::FrameGraphBuilder` define several Vulkan-specific values for each particular subresource in its pass. These values are image format, aspect flags, layout, usage flags, pipeline stage flags, access flags, frame graph-specific image view index, and miscellaneous flags:
```cpp
//Additional Vulkan-specific data for each subresource metadata node
struct SubresourceMetadataPayload
{
	VkFormat           Format;
	VkImageAspectFlags Aspect;

	VkImageLayout        Layout;
	VkImageUsageFlags    Usage;
	VkPipelineStageFlags Stage;
	VkAccessFlags        Access;

	uint32_t ImageViewIndex;
	uint32_t Flags;
};
```

Two possible miscellaneous flags are `TextureFlagAutoBeforeBarrier` and `TextureFlagAutoAfterBarrier`, indicating that we don't create a before-pass barrier or an after-pass barrier, respectively, for the subresource. Instead, the resource state transition is managed by `VkRenderPass`.

The builder provides the methods to access these values for each particular subresource, as well as the previous and the next pass values, using the [corresponding functions](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#obtaining-subresource-information). We use these methods to initialize `VkSubpassDependency` values when creating render pass objects. 

## Subresource metadata propagation in Vulkan frame graph builder
As with the D3D12 builder, the horizontal [subresource metadata propagation]([propagation](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#initializing-additional-resource-data) is pass-specific and implemented in per-pass `PropagateSubresourceInfos()` functions. These functions translate the metadata from subresources to other subresources within a pass.

The vertical propagation is implemented in the frame graph builder. For the given resource, it iterates over its subresources, and for each subresource it translates the metadata to the next one, based on the set of rules:
1. If the next subresource has image `Aspect` flags uninitialized, we translate the flags from the current one;  
2. If the next subresource has its `Format` uninitialized, we translate the format from the current one;
3. If two subresources have the same queue family index and the same resource layout, but they have different `Access` flags, we translate the access flags from the current subresource to the next one **and the other way around.**

The last rule ensures that access mask for each subresource covers all possible states between two barriers.

## Creating the images in Vulkan frame graph builder
The implementation of `CreateTextures()` in the Vulkan builder creates all `VkImage` objects for the frame graph. It happens in four steps:
1. Creating a `VkImage` object for each non-backbuffer image;
2. Initializing a `VkImageMemoryBarrier` for each image to set the initial state;
3. Allocating the memory for all non-backbuffer images;
4. Executing the resouce state initialization barriers.

To create `VkImage` objects, we need to fill `VkImageCreateInfo` entries for each image. There are two things to consider. First, the usage flags should cover the usages of all subresources. Second, if at least two subresources have different formats, we need to set the `VK_IMAGE_CREATE_MUTABLE_FORMAT_BIT` flag. We iterate over all of subresources of each resource to initialize these values.

After initializing `VkImageCreateInfo`, we create a `VkImage` object and add it to the frame graph resource list. For each non-backbuffer image, we also fill a `VkBindImageMemoryInfo` structure, and initialize an entry in `FrameGraph::mOwnedImageSpans`. This entry in owned image spans marks the image as "managed by frame graph" instead of "managed by swapchain".

We add the backbuffer images directly to the frame graph resource list, without any extra steps.

After that, we initialize the initial state barrier for each image, including backbuffer ones. The barrier sets the resource layout, access mask, and queue family index. We take these values from the last subresource node of each resource, putting each image in "right before the next frame" state.

Next, we initialize the image memory using `Vulkan::MemoryManager` passed in the call to `Build()`. Finally, we record the image barrier calls, and wait for the graphics queue to execute them.

## Creating the image views in Vulkan frame graph builder
The implementation of `CreateTextureViews()` in `Vulkan::FrameGraphBuilder` creates all `VkImageView` objects for the frame graph subresources. We only create an image view if it's required: some subresource usages don't need an image view object, and two subresources of the same resource can share a `VkImageView` if they have the same format, same access mask, and same subresource slice.

We never create image views for [helper subresources](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-frame-graph-works#helper-subresources-for-multi-frame-passes).

There is only a handful of cases when we need an image view over an image. We check for them by checking the subresource usage flags. These cases are:  
— Accessing the image in shaders (`USAGE_SAMPLED_BIT`, `USAGE_STORAGE_BIT`, `USAGE_INPUT_ATTACHMENT_BIT`, `TRANSIENT_ATTACHMENT_BIT`);  
— Rendering to the image (`COLOR_ATTACHMENT_BIT`, `DEPTH_STENCIL_ATTACHMENT_BIT`, `TRANSIENT_ATTACHMENT_BIT`);  
— Using the image as fragment density map (`FRAGMENT_DENSITY_MAP_BIT_EXT`);  
— Using the image as shading rate mask (`SHADING_RATE_ATTACHMENT_BIT_KHR`).

For each resource in the frame graph builder, we iterate over its subresources and check if any of the bits above is set in the usage flags. If it's the case, we check if we already have an image view for this (resource, format, aspect mask) triplet. If we do, we assign the index of this image view to `ImageViewIndex` field of the subresource. Otherwise, we create a new image view, using the `CreateImageView()` helper function.

## Creating the barriers in Vulkan frame graph builder
The functions `CreateBeforePassBarriers()` and `CreateAfterPassBarriers()` create the before-pass and after-pass image memory barriers for the given frame graph pass. Both functions create the barrier based on the set of rules. These rules depend on the resource layout change and queue family change.

The general principles for these rules are:
— If neither queue family nor image layout of the subresource changes between two passes, no barrier is needed;
— If queue family stays the same, but image layout changes, we need the layout change barrier;
— If queue family changes, we need a pair of acquire + release barriers.

In case of ambiguity, where both after-pass barrier for the previous pass and before-pass barrier for the current pass are valid choices, we choose the second option.

The aspect mask for the barriers covers the aspect masks of both subresources in each barrier.

For before-pass barriers, we compare each subresource in the pass with the subresource in the previous pass. We don't need a barrier if the current subresource is marked with `TextureFlagAutoBeforeBarrier`, or the previous subresource is marked with `TextureFlagAutoAfterBarrier`. The rules are:
1. If both subresources have the same image layout and same queue family index, we don't need a barrier.
2. If both subresources have the same queue family index, and the current subresource has PRESENT layout, we have already created the barrier for this pair of subresources for the previous pass.
3. If both subresources have the same queue family index, but different image layouts in other cases, we create a layout change barrier.
4. If two subresources have different queue family indices and the same image layout, we create an image acquire barrier.
5. If two subresources have different queue family indices and different image layouts, we create an image acquire barrier with the layout change.
6. If two subresources have different queue family indices and the previous layout was PRESENT, we're transitioning the resource from the dedicated present queue. We create an image acquire barrier.
7. If two subresources have different queue family indices and the current layout is PRESENT, we're transitioning the resource to the dedicated present queue. We create an image acquire barrier.

For after-pass barriers, we compare each subresource in the pass with the subresource in the next pass. We don't need a barrier if the current subresource is marked with `TextureFlagAutoAfterBarrier`, or the next subresource is marked with `TextureFlagAutoBeforeBarrier`. The rules are:
1. If both subresources have the same image layout and same queue family index, we don't need a barrier.
2. If both subresources have the same queue family index, and the next subresource has PRESENT layout, we create a layout change barrier.
3. If both subresources have the same queue family index, but different image layouts in other cases, we'll create the barrier for this pair of subresources for the next pass.
4. If two subresources have different queue family indices and the same image layout, we need an image release barrier.
5. If two subresources have different queue family indices and different image layouts, we create an image release barrier with the layout change.
6. If two subresources have different queue family indices and the current layout is PRESENT, we're transitioning the resource from the dedicated present queue. We create an image release barrier.
7. If two subresources have different queue family indices and the next layout is PRESENT, we're transitioning the resource to the dedicated present queue. We create an image release barrier.

# Creating the frame graph 
After covering the internal details, we'll talk about how to use them.

We recreate the frame graph each time the window resolution changes. The window resize callback calls the `Engine::CreateFrameGraph()` function. In this function we initialize the frame graph config with the new resolution, fill up the frame graph description, and call `Renderer::InitFrameGraph()`.

Both D3D12 and Vulkan renderers recreate their internal `FrameGraph` object, initialize the frame graph builder, and call `Build().` After building the frame graph, the renderers reinitialize their descriptor heaps/descriptor pools. This process will be covered in separate articles.

At this point, the frame graph is ready for traversing.