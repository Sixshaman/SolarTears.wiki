# Frame graph builders and frame graph descriptors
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
To be continued...