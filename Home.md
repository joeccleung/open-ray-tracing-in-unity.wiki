# A user-programmable ray-tracing framework for Unity

# Introduction

In this project, we will design and implement a ray-trace framework based on programming models presented by modern commodity GPUs. The framework will define and support replaceable processing modules in ray-tracing, such as ray generation, ray-object intersections, and illumination. The framework will be designed and implemented targeting general-purpose commodity GPUs and does not require special-purpose hardware. This feature will enable platform portability.


## Framework Architecture Overview

The framework consists of 2 major components:
* [Scriptable Render Pipeline](https://github.com/joeccleung/open-ray-tracing-in-unity/wiki/Scriptable-Rendering-Pipeline) - Parsing data from Unity scene to feed GPU ray-tracing program
* [GPU Ray-tracing program ](https://github.com/joeccleung/open-ray-tracing-in-unity/wiki/Per-Pixel-GPU-Ray-Tracing-Program)- Perform ray-tracing

![Image of System Overview](https://squawker-ee149.firebaseapp.com/images/System.jpg)
