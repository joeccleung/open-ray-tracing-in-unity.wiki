# Per Pixel GPU Ray Tracing Program

The pre pixel GPU ray-tracing program associates with each pixel on the image plane. 

## Overview

The image below illustrates the flow of the GPU ray-tracing program. Blocks in blue denote user-programmable shaders. Blocks in green denote framework code.

![](https://squawker-ee149.firebaseapp.com/images/GPU_FlowChart.jpg)

## GPU Program Interface

### Number Of Ray
Returns how many primary rays should be cast from this pixel. It is part of the ray generation shader.

**Returns:** uint, number of primary rays

| Type | Argument | Description |
| ---- | -------- | ----------- |
| uint | width | The width of the overall output texture |
| uint | height | The height of the overall output texture |
| uint3 | id | The (x,y) coordinate of the pixel this program is associate |

**Naming Convention:** The name of the ray generation shader + NumberOfRay. For example: CustomOrthographicNumberOfRay()