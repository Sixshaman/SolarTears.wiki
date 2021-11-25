# Frame graph builders and frame graph descriptors
Similar to [the scene](https://github.com/Sixshaman/SolarTears/wiki/How-initializing-the-scene-works), the frame graph initialization process uses the *description* and the *builder* patterns. The reasons are similar — long initialization code suggests extracting it to the builder class, and for declarative rendering purposes the frame graph is described with separate logic-free class.

There are currently three frame graph builder classes: `D3D12::FrameGraphBuilder` and `Vulkan::FrameGraphBuilder` for the API-specific code, and `ModernFrameGraphBuilder` for the common code. Each frame graph class declares the corresponding builder as a `friend`.

The description class for frame graphs is called `FrameGraphDescription`.

To initialize the frame graph, the programmer creates a description object, fills it with passes and declares the connections between passes. Then the programmer creates a frame graph builder and calls its `Build` method, passing the description as a parameter.

To be continued...