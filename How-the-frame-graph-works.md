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
The class `ModernFrameGraph` defines common methods and data structures for frame graph traversal in Vulkan and D3D12. The main data is defined in API-specific classes.

The class stores the config of the frame graph:
```cpp
FrameGraphConfig mFrameGraphConfig;
```

Each API-specific frame graph stores the list of render passes. Each pass can have several per-frame copies, which are stored linearly in the list. `ModernFrameGraph` stores a frame span for each of the passes:
```cpp
std::vector<PassFrameSpan> mFrameSpansPerRenderPass;
```

Where `PassFrameSpan` is defined as begin + end + swap type:
```cpp
struct PassFrameSpan //Describes a set of passes switching within different frames
{
	uint32_t                Begin;
	uint32_t                End;
	RenderPassFrameSwapType SwapType;
};
```

Here, `SwapType` is used to distinguish between choosing passes within span by linear frame index or by swapchain backbuffer index. For single-frame passes, `SwapType` is set to `Constant` and `End - Begin == 1`.

To choose a pass within a frame span, `CalcPassIndex()` function is used:
```cpp
uint32_t CalcPassIndex(const PassFrameSpan& passFrameSpan, uint32_t swapchainImageIndex, uint32_t frameIndex) const;
```

This function returns flat linear pass index corresponding to either given backbuffer index or linear frame index in the given frame span.

`ModernFrameGraph` also stores the list of dependency level spans:
```cpp
std::vector<Span<uint32_t>> mGraphicsPassSpansPerDependencyLevel;
```

Each element in `mGraphicsPassSpansPerDependencyLevel` is a range in `mFrameSpansPerRenderPass` for the corresponding dependency level.

Both API-specific frame graphs store the list of all resource barriers needed during traversal. To get the barriers relative to the given pass, `ModernFrameGraph` stores the list of per-pass barrier spans:
```cpp
//Resource barrier spans. The ith element refers to barrier spans for ith render pass. The last element refers to barrier spans for swapchain acquire-present "pass"
std::vector<BarrierPassSpan> mRenderPassBarriers;
```

Where `BarrierPassSpan` is defined as a pair of spans, one for the barriers before the pass and one for the barriers after the pass:
```cpp
struct BarrierPassSpan
{
	uint32_t BeforePassBegin;
	uint32_t BeforePassEnd;
	uint32_t AfterPassBegin;
	uint32_t AfterPassEnd;
};
```

There's one more element in mRenderPassBarriers than the number of passes. This element refers to the present pass, describing the barriers to put before presenting the swapchain image and the barriers to put after acquiring the swapchain image.

# API-specific frame graphs
The frame graphs for both Vulkan and D3D12 share some common elements.

Both frame graphs store the linear list of texture resources with the memory for them:
```
//D3D12::FrameGraph
std::vector<wil::com_ptr_nothrow<ID3D12Resource2>> mTextures;
wil::com_ptr_nothrow<ID3D12Heap>                   mTextureHeap;

//Vulkan::FrameGraph
std::vector<VkImage>     mImages;
std::vector<VkImageView> mImageViews;
VkDeviceMemory           mImageMemory;
```

Both frame graphs store the list of resource barriers:
```cpp
//D3D12::FrameGraph
std::vector<D3D12_RESOURCE_BARRIER> mResourceBarriers;

//Vulkan::FrameGraph
std::vector<VkImageMemoryBarrier> mImageBarriers;
```

The barrier spans for each pass are stored in the parent `ModernFrameGraph`, as said earlier.

Both frame graphs store a flat list of render passes:
```cpp
//D3D12::FrameGraph, Vulkan::FrameGraph
std::vector<std::unique_ptr<RenderPass>> mRenderPasses; //All render passes, sorted by dependency level
```

As said in `ModernFrameGraph` part, the passes are stored in a flat linear list, with multiple copies for multi-frame passes. Each element is an instance of abstact `RenderPass` class.

The constructors of both frame graphs take the frame graph config and the references to device queue and command buffer interfaces. These references are saved to be used in traversal.

## API-specific descriptor storage
In both D3D12 and Vulkan, the resources are accessed via descriptors. But the way the descriptors are handled is vastly different between the two APIs.

D3D12 frame graph requires a single descriptor heap for all SRV, UAV and CBV resources across the entire engine. This heap is managed by another class, and a chunk of it is dedicated for the frame graph. D3D12 frame graph stores the start address in the heap for the frame graph descriptors:
```cpp
//D3D12::FrameGraph
D3D12_GPU_DESCRIPTOR_HANDLE mFrameGraphDescriptorStart; //The start of pass descriptor data
```

If this heap gets destroyed, all descriptors will be lost. To avoid this scenario, D3D12 frame graph stores copies of all descriptors in non-shader visible heap:
```cpp
//D3D12::FrameGraph
wil::com_ptr_nothrow<ID3D12DescriptorHeap> mSrvUavDescriptorHeap; //Have a non-shader-visible heap to store the descriptors, in case scene gets recreated and the shader-visible heap gets destroyed
```

D3D12 frame graph also stores two other non-shader visible heaps for RTV and DSV resources:
```cpp
//D3D12::FrameGraph
wil::com_ptr_nothrow<ID3D12DescriptorHeap> mRtvDescriptorHeap;
wil::com_ptr_nothrow<ID3D12DescriptorHeap> mDsvDescriptorHeap;
```

In Vulkan there's no concept of a descriptor heap. Instead, all descriptors have to be grouped into descriptor sets. To avoid allocating separate memory for each pass, all descriptor sets used by Vulkan render passes are stored in the single large pool:
```cpp
//Vulkan::FrameGraph
std::vector<VkDescriptorSet> mDescriptorSets;
```

Each render pass in Vulkan refers to a range in this pool. These ranges store the pass-specific descriptors.

## Frame graph traversal
Both `D3D12::FrameGraph` and `Vulkan::FrameGraph` define the `Traverse()` function, which executes the traversal. The passes are recorded in parallel, using `ThreadPool`.

For each dependency level span, a new job is added to the thread pool. The job is to begin the per-thread command list, record the passes, end the command list, and signal the waitable object to notify that job has finished. The waitable object is implemented with `std::latch`, because it's faster than a list of `std::future`s and much faster than Win32's `WaitForMultipleObjects()`.

The thread pool takes one less job than the number of dependency levels. The last dependency level is recorded in the main thread. After that, the main thread waits for all other jobs to finish by waiting on `std::latch`.

Finally, the main thread gathers all recorded command lists into a linear buffer and sends them to execution via the command queue interface. The linear buffer for the command lists is stored within the frame graph:
```cpp
//D3D12::FrameGraph
//Used to track the command lists used to record the render passes
std::vector<ID3D12CommandList*> mFrameRecordedGraphicsCommandLists;

//Vulkan::FrameGraph
//Used to track the command buffers used to record the render passes
std::vector<VkCommandBuffer> mFrameRecordedGraphicsCommandBuffers;
```

This buffer is used only as a temporary per-frame storage.

Each API-specific frame graph defines helper functions for begginning and ending a command list. In both cases, the functions are implemented trivially.

Each API-specific frame graph also defines a helper function to record the passes within a dependency level. The function iterates through all per-frame pass spans for the given dependency level. For each per-frame span, the function chooses the `RenderPass` for the current frame with `CalcPassIndex`. Then it records before-pass barriers, the pass itself, and after-pass barriers to the given command list.

## API-specific render passes
Both D3D12 and Vulkan extend the base pass classes for all pass types. I.e. there's both `D3D12::GBufferPass` and `Vulkan::GBufferPass` for `GBufferPassBase`, `D3D12::CopyImagePass` and `Vulkan::CopyImagePass` for `CopyImagePassBase`, and so on.

Both APIs also define a generic `RenderPass` interface, with common methods for all passes within a given API. This interface defines an abstract `RecordExecution()` function, which is used to record the pass during frame graph traversal:
```cpp
//D3D12::RenderPass
virtual void RecordExecution(ID3D12GraphicsCommandList6* commandList, const RenderableScene* scene, const FrameGraphConfig& frameGraphConfig) const = 0;

//Vulkan::RenderPass
virtual void RecordExecution(VkCommandBuffer commandBuffer, const RenderableScene* scene, const FrameGraphConfig& frameGraphConfig) const = 0;
```

In both cases, the function takes a command list to record the pass, the reference to the scene, and the frame graph config.

The reference to the scene is only needed for passes that access the scene data — G-Buffer, visibility buffer, shadows, depth prepass, etc. The frame graph config contains all settings that passes might need, including viewport size.

For example:  
— `RecordExecution()` in G-Buffer generate pass sets up viewports and attachments, then renders all static unique scene objects with `RenderableScene::DrawStaticObjects()`, then renders all other scene objects with `RenderableScene::DrawNonStaticObjects()`;  
— `RecordExecution()` in image copy pass copies the data from one texture to another with `CopyTextureRegion()` (D3D12) and `vkCmdCopyImage()` (Vulkan).

## D3D12 frame graph and render pass details
Typically, D3D12 passes store the root signature, the pipelines used by the pass and the root signatures used by the pass. These objects get initialized in the pass constructor. The passes also store the descriptor tables used.

D3D12 render passes also have an additional method for getting the first pipeline used by the pass:
```cpp
virtual ID3D12PipelineState* FirstPipeline() const = 0;
```

This method is used to set the pipeline with `ID3D12GraphicsCommandList::Reset()`.

The traversal in the D3D12 frame graph isn't different from what was described in the general case.

## Vulkan frame graph and render pass details
The frame graph traversal in Vulkan is more complex than in D3D12. 

Since graphics queue and present queue in Vulkan can differ, we cannot assume that `PRESENT_SRC` barriers for swapchain images are executed on the graphics queue. Because of that, the `Traverse()` function in Vulkan frame graph is split onto 3 steps:
— Acquire pass (recording the `PRESENT_SRC -> ...` barrier on the present queue);
— Graphics passes (normal rendering);
— Present pass (recording the `... -> PRESENT_SRC` barrier on the present queue).

Each step synchronizes with the next one using a semaphore. These semaphores are stored in the Vulkan frame graph, one per step and per frame in flight:
```cpp
VkSemaphore mAcquireSemaphores[Utils::InFlightFrameCount];
VkSemaphore mGraphicsSemaphores[Utils::InFlightFrameCount];
VkSemaphore mPresentSemaphores[Utils::InFlightFrameCount];
```

The last semaphore activated by the traversal is returned in `outPostTraverseSemaphore` parameter of the `Traverse()` function.

A typical Vulkan render pass stores `VkPipeline` and `VkPipelineLayout` objects needed for pass recording, and all related `VkRenderPass` and `VkFramebuffer` objects. These objects get initialized in the pass constructor. The pass also stores a span from the frame graph pool of descriptors, that contains all the descriptors for the pass.