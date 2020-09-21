# Per Pixel GPU Ray Tracing Program

The pre pixel GPU ray-tracing program associates with each pixel on the image plane. 

## Overview

The image below illustrates the flow of the GPU ray-tracing program. Blocks in blue denote user-programmable shaders. Blocks in green denote framework code.

![](https://squawker-ee149.firebaseapp.com/images/GPU_FlowChart.jpg)

## GPU Program Interface

### Closest Hit Shader
Allow programming on how to shade at the ray hit point of a surface of primitive.

**Returns:** float3, the color at the ray hit point of a surface of primitive.

| Type | Argument | Description |
| ---- | -------- | ----------- |
| inout Ray | ray | The ray that hit the primitive |
| RayHit | hit | The RayHit that contains information about the ray-primitive intersection |
| float3 | ambientLightUpper | The ambient color |
| float3 | secondaryRayColor | The ray-tracing results from the combination of all its secondary rays |

**Naming Convention:** The name of the closest hit shader

***

### Number Of Ray
Returns how many primary rays should be cast from this pixel. It is part of the ray generation shader.

**Returns:** uint, number of primary rays

| Type | Argument | Description |
| ---- | -------- | ----------- |
| uint | width | The width of the overall output texture |
| uint | height | The height of the overall output texture |
| uint3 | id | The (x,y) coordinate of the pixel this program is associate |

**Naming Convention:** The name of the ray generation shader + NumberOfRay. For example: CustomOrthographicNumberOfRay()

***

### Miss Shader
Allow programming on how to handle rays that hit outside the scene, such as skybox.

**Returns:** Color

| Type | Argument | Description |
| ---- | -------- | ----------- |
| float3 | direction | The direction of the ray that did not hit anything in the scene |

***

### Ray Generation Shader
Allow programming on how the primary ray be generated for this pixel.

**Returns:** Ray struct

| Type | Argument | Description |
| ---- | -------- | ----------- |
| uint | width | The width of the overall output texture |
| uint | height | The height of the overall output texture |
| uint3 | id | The (x,y) coordinate of the pixel this program is associate |
| uint | iter | The iteration counter of this pixel, if there are multiple primary rays on this pixel |

**Naming Convention:** The name of the ray generation shader

***

### Secondary Ray Generation Shader
Allow programming on how the secondary rays dispatched from a hit point on the primitive.
The shader should return SecRaysAtHit structure that contains any secondary rays.

**Returns:** void

| Type | Argument | Description |
| ---- | -------- | ----------- |
| inout Ray | ray | The ray that hit the primitive |
| RayHit | hit | The RayHit that contains information about the ray-primitive intersection
| input SecRaysAtHit | secRaysAtHit | The 

**Naming Convention:** The name of the ray generation shader + _ + SecRays
