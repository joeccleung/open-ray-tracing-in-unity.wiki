A simple closest hit shader that behaves as a diffuse shader.

![](https://squawker-ee149.firebaseapp.com/images/ClosestHitDisfuseShader.jpg)

# Interfaces

## 1. Closest Hit Shader

**Returns:** float3, the color at the ray hit point of a surface of primitive.

| Type | Argument | Description |
| ---- | -------- | ----------- |
| inout Ray | ray | The ray that hit the primitive |
| RayHit | hit | The RayHit that contains information about the ray-primitive intersection |
| float3 | ambientLightUpper | The ambient color |
| float3 | secondaryRayColor | The ray-tracing results from the combination of all its secondary rays |

## 2. Light shader

The shader will loop through each light and perform a shadow ray testing. If the light-of-sight from the hit point on the primitive to the light source is blocked, black color is returned to indicate the hit point is in shadow. Otherwise, the color from the light source is returned.

**Returns:** LightHit 

| Type | Argument | Description |
| ---- | -------- | ----------- |
| float3 | hitPos | The hit point in world space on the primitive |
| int | primitiveID | The primitive ID |
| int | lightID | The light ID |