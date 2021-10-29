A *frame graph* is a way to organize rendering process. The idea is to encapsulate each step of rendering a frame in a single pass. Each pass reads from some resources and writes to some resources, and all of the passes are connected in the programmer-chosen order. This allows to think about the rendering both in low-level (inside a pass) and high-level (connecting the passes). Besides that, it allows to process the passes separately from each other in different thread. All cool kids use frame graphs.

# Render passes
The core part of the frame graph is a render pass. A pass defines the inputs, the outputs, and the operation transforming the input data into the output data. Some examples of passes:  
— G-buffer generating pass has no inputs and three outputs (colors, normals, depths). Its operation is rendering the colors to the first output, normals to the second and depths to the third;  
— Blur pass has one input and one output. The operation is blurring the input image and writing the result to the output;  
— SSAO pass has two inputs (normals and depths) and one output. The operation is reading the normals and depths from the inputs, calculating SSAO factor and writing it to the output.  

The outputs of one pass can be set as inputs of another pass. This is called _connecting_ the passes. If there are no cycles in the frame graph (the output of a later pass is never used as an input of earlier pass), then the passes form a _Directed Acyclic Graph (DAG)._

In SolarTears, the different passes are stored in Rendering/Common/FrameGraph/Passes/. Each pass defines the input resources, the output resources, and the way to refer to these resources.

## Dependency levels
To be continued...