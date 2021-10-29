A *frame graph* is a way to organize rendering process. The idea is to encapsulate each step of rendering a frame in a single pass. Each pass reads from some resources and writes to some resources, and all of the passes are connected in the programmer-chosen order. This allows to think about the rendering both in low-level (inside a pass) and high-level (connecting the passes). Besides that, it allows to efficiently record pass rendering in several threads. All cool kids use frame graphs.

# Render passes
The core part of the frame graph is a render pass. A pass defines the inputs, the outputs, and the operation transforming the input data into the output data. Some examples of passes:  
— G-buffer generating pass has no inputs and three outputs (colors, normals, depths). Its operation is rendering the colors to the first output, normals to the second and depths to the third;  
— Blur pass has one input and one output. The operation is blurring the input image and writing the result to the output;  
— SSAO pass has two inputs (normals and depths) and one output. The operation is reading the normals and depths from the inputs, calculating SSAO factor and writing it to the output.  

The outputs of one pass can be set as inputs of another pass. This is called _connecting_ the passes. If there are no cycles in the frame graph (the output of a later pass is never used as an input of earlier pass), then the passes form a _Directed Acyclic Graph (DAG)._

In SolarTears, the different passes are stored in Rendering/Common/FrameGraph/Passes/. Each pass defines the input resources, the output resources, and the way to refer to these resources.

## Dependency levels
In most cases, the passes can be divided into groups, where the passes in one group don't depend on each other:
![image](https://user-images.githubusercontent.com/8112274/139436046-92e8ddaf-14cc-4199-9a15-c7ae4cd68715.png)

These groups are called _dependency levels_. Recording the commands for separate dependency levels can be done independently to different command lists, and then these command lists are executed in the dependency level order. For example, if there are 4 dependency levels in the frame graph, we can allocate 3 threads for the first 3 levels and record the last one in the main thread.

## Multi-frame passes
Some passes switch resources on a per-frame basis. For example, algorithms such as TAA use the data from the previous frame. Each frame the previous frame data gets swapped with the current frame data.

This presents a problem. If an input of a pass switches every frame, the output of the connected previous pass should switch every frame too. This requires either updating the inputs and outputs of passes every frame, or storing a copy of each pass for each per-frame input and output combination.

SolarTears adopts the second approach. The reason is that render passes are considered inseparable from their inputs and outputs. Thus, for each different per-frame input and output combination, a new render pass object is created. During rendering, the correct one is chosen every frame.

## Pass properties
Modern APIs expose different GPU queues that can execute work asynchronously. 

To be continued...