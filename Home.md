Welcome to the Wave Library!

The purpose the library is to offer an extensive range of datasets, created using finite element analysis, that can be used to assess the performance of post-processing software for magnetic resonance elastography (MRE).

### **Geometry**
![](https://github.com/lyamhollis/geometry/blob/master/insert_model.jpg)

Geometries are 80 x 80 x 100mm<sup>3</sup> cuboids with an embedded cylindrical insert. The length of the cyindrical insert is varied from 2-100mm, whilst the diameter is varied from 5-30mm.

### **Material Properties**  

The shear modulus of the background material is 3kPa in all models. The shear viscosity of the inserts was varied from 4-9kPa. Both the background and the insert materials are viscoelastic conforming to the Kelvin-Voigt model with a shear viscosity of 1Pas. The density throughout the model is 1000kg/m<sup>3<sup>.

### **Data**

Displacement data has been extracted in all three spatial directions from five central slices in the yz-plane. The slices are 1mm apart and the pixel size within each slice is 1 x 1mm<sup>2</sup>.

The data has been uploaded to Github as a .mat file. Each file contains three 4-dimensional arrays entitled wx, wy and wz and relating to the displacements in the x, y and z directions respectively. The dimensions of the array are x,y,z,t and the size is 80x80x5x8.

