# Data Driven Dragons 3D Model Viewer
_Radmer van der Heyde, Ian Hill, James Jang_
## Final Presentation
[VIDEO OF FINAL PRESENTATION](https://www.youtube.com/watch?v=RCSscc3nd88)

## Project Goals
* Understand the basics of [OpenGL](https://www.opengl.org/)
  * Graphics pipeline
  * Meshes
  * Shading
* Learn C++
* Render a Newell teapot

## OpenGL
* Cross platform API for rendering 2D and 3D graphics
* Runs on everything, including cell phones
* Mainly dealt with GL and GLU level

## C++ wrl loader
* Parse a SolidWorks file exported in WRL and render
* Wrl parser to generate a list triangle mesh
  * array of floats with length of nine
  * array of nine corresponds to three 3D points
* Renderer that rendered the triangles
  * pops an array and appends to the global vector
* Two threads: parser and renderer sharing queue

## Design Decisions
* Why threads?
  * To practice memory management
  * To improve speed
* Why modular?
  * There are other graphics libraries
* Why .wrl?
  * VRML format is human parsable (see example of cube below)
```
#VRML V1.0 ascii
Separator {
  MaterialBinding {
    value OVERALL
  }
  Material {
  ambientColor [ 0.792157 0.819608 0.933333 ]
  diffuseColor [ 0.792157 0.819608 0.933333 ]
  emissiveColor [ 0.000000 0.000000 0.000000 ]
  specularColor [ 0.396078 0.409804 0.466667 ]
  shininess [ 0.400000 ]
  transparency [ 0.000000 ]
  }
  Coordinate3 {
    point [
      -0.500000 0.000000 -0.500000, -0.500000 
      0.000000 0.500000, -0.500000 1.000000 
      -0.500000, -0.500000 1.000000 0.500000, 
      0.500000 0.000000 -0.500000, 0.500000 0.000000 
      0.500000, 0.500000 1.000000 -0.500000, 
      0.500000 1.000000 0.500000
    ]
  }
  IndexedFaceSet {
    coordIndex [
      6, 7, 4, -1, 4, 7, 5, -1, 2, 6, 0, -1,
      0, 6, 4, -1, 3, 2, 1, -1, 1, 2, 0, -1,
      7, 3, 5, -1, 5, 3, 1, -1, 2, 3, 6, -1,
      6, 3, 7, -1, 1, 0, 5, -1, 5, 0, 4, -1
    ]
  }
}
```
