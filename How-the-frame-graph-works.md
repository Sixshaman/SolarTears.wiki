A *frame graph* is a way to organize rendering process. The idea is to encapsulate each step of rendering a frame in a single pass. Each pass reads from some resources and writes to some resources, and all of the passes are connected in the programmer-chosen order. This allows to think about the rendering both in low-level (inside a pass) and high-level (connecting the passes). Besides that, it allows to efficiently record pass rendering in several threads. All cool kids use frame graphs.

# Render passes
The core part of the frame graph is a render pass. A pass defines the inputs, the outputs, and the operation transforming the input data into the output data. Some examples of passes:  
— G-buffer generating pass has no inputs and three outputs (colors, normals, depths). Its operation is rendering the colors to the first output, normals to the second and depths to the third;  
— Blur pass has one input and one output. The operation is blurring the input image and writing the result to the output;  
— SSAO pass has two inputs (normals and depths) and one output. The operation is reading the normals and depths from the inputs, calculating SSAO factor and writing it to the output.  

The outputs of one pass can be set as inputs of another pass. This is called _connecting_ the passes. If there are no cycles in the frame graph (the output of a later pass is never used as an input of earlier pass), then the passes form a _Directed Acyclic Graph (DAG)._

In SolarTears, the different passes are stored in Rendering/Common/FrameGraph/Passes/. Each pass defines the input resources and the output resources. Each resource has a `static` per-pass integer ID, defined in `PassSubresourceId` in each pass. The pass declares which of these ids are inputs and which ones are outputs, by defining `static` arrays `ReadSubresourceIds` and `WriteSubresourceIds`.

For example:  
— G-Buffer generate pass defines three values in `PassSubresourceId`: `ColorBuffer` for colors, `NormalBuffer` for normals, and `DepthBuffer` for depths. It defines a static array `WriteSubresourceIds` with all three values.
— Image copy pass defines two values in `PassSubresourceId`: `SrcImage` for input, and `DstImage` for output. It defines a static array `ReadSubresourceIds`, containing `SrcImage`, and a static array `WriteSubresourceIds`, containing `DstImage`.

Each pass also declares its type, by defining a `static` value of `RenderPassType`. G-buffer generating pass defines its type as `RenderPassType::GBufferGenerate`, copy pass defines its type as `RenderPassType::CopyImage`, and so on.

For declarative rendering purposes, each subresource ID in a pass also has a string name. Each pass defines a `static` method `GetSubresourceStringId()`, which returns the string subresource id from the integer ID.

At the end of the rendering process it's usually needed to present the result on screen. SolarTears defines the _present pass_, which has the backbuffer as an input and doesn't have any outputs. The present pass is special in a lot of ways that will be discussed later.

## Dependency levels
In most cases, the passes can be divided into groups, where the passes in one group don't depend on each other:
![image](https://user-images.githubusercontent.com/8112274/139436046-92e8ddaf-14cc-4199-9a15-c7ae4cd68715.png)

These groups are called _dependency levels_. Recording the commands for separate dependency levels can be done independently to different command lists, and then these command lists are executed in the dependency level order. For example, if there are 4 dependency levels in the frame graph, we can allocate 3 threads for the first 3 levels and record the last one in the main thread.

## Multi-frame passes
Some passes switch resources on a per-frame basis. For example, algorithms such as TAA use the data from the previous frame. Each frame the previous frame data gets swapped with the current frame data.

This presents a problem. If an input of a pass switches every frame, the output of the connected previous pass should switch every frame too. This requires either updating the inputs and outputs of passes every frame, or storing a copy of each pass for each per-frame input and output combination.

SolarTears adopts the second approach. The reason is that render passes are considered inseparable from their inputs and outputs. Thus, for each different per-frame input and output combination, a new render pass object is created. During rendering, the correct one is chosen every frame.

Because the backbuffer is a multi-frame resource, the present pass is multi-frame too. But there's a problem — in Vulkan or DirectComposition, the swapchain images can be acquired out-of-order. I.e. after backbuffer#3 we render to backbuffer#1, then to backbuffer#0, and so on. This affects choosing the pass, so `RenderPassFrameSwapType` enumeration is used to distinguish the cases:
```cpp
enum class RenderPassFrameSwapType
{
	Constant,
	PerLinearFrame,
	PerBackbufferImage
};
```

## Pass queue types
Modern APIs expose different GPU queues that can execute work asynchronously. This allows to additionally parallelize work on the GPU scheduler level. To know if a pass can be executed on dedicated queues, each pass defines a `static` value of `RenderPassClass`, which defines the type of work the pass does:
```cpp
enum class RenderPassClass: uint32_t
{
	Graphics = 0,
	Compute,
	Transfer,
	Present,

	Count
};
```

Graphics passes can only be executed on the graphics queue, compute passes can be executed on graphics and compute queues, and transfer passes can be executed on graphics, compute, and copy queues. The present pass is none of the three, so it gets it's own class.

# Frame graph config
Besides the input and output images, render passes depend on additional information such as viewport size and quality settings. All settings for the frame graph are stored in the `FrameGraphConfig` class.

Each pass requests the necessary settings from the config during frame graph build.

Currently, the only setting `FrameGraphConfig` defines is viewport size:
```cpp
//FrameGraphConfig.hpp

uint16_t mViewportWidth;
uint16_t mViewportHeight;
```

These settings are initialized before (re)creating the frame graph.

# ModernFrameGraph
The class `ModernFrameGraph` defines common methods and data structures for frame graph traversal in Vulkan and D3D12.

To be continued...