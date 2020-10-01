![Scene Parser](https://squawker-ee149.firebaseapp.com/images/SceneParser.jpg)

## Parse Geometry Subroutine

This subroutine collects the geometry and material information from the Unity scene into a SceneParseResult data structure.

![Parse Geometry Sub-routine](https://squawker-ee149.firebaseapp.com/images/ParseGeometry.jpg)

### Get Geometry Instance Data

Request the geometry data as a list of floats from the renderer.

For example,
1. Sphere: Center position, Radius
2. Triangle: Vertex 0, Vertex 1, Vertex 2, Normal, Plane D, Area

**Returns:** List<float>
