Tonatiuh++ now features a new capability for generating axisymmetric CAD models. This tool allows users to define the generatrix (the profile curve) of a body of revolution through control point interpolation. The key features are:

* **Flexible interpolation**: user can define control points for the generatrix using two interpolation methods:
    1. Linear: for sharp, straight-edged geometries.
    2. Akima: for smooth, natural curves that avoid overshooting.
* **Mesh customization**: control over geometry via axial and circumferential resolution settings, which determine the density of the resulting surface mesh.
* **Visualisation**: preview of the generatrix and the surface geometry directly within the interface.
* **Export**: save surface mesh as `.obj` file.
* **Associate**: inclusion of the geometry in a existing surface node to leverage Tonatiuh++ capabilities.