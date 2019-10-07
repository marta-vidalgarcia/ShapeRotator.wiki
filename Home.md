# ShapeRotator 
## An R tool for standardised rigid rotations of articulated Three-Dimensional structures with application for geometric morphometrics
### Welcome to the ShapeRotator Wiki!
#### The quantification of complex morphological patterns typically involves comprehensive shape and size analyses, usually obtained by gathering morphological data from all the structures that capture the phenotypic diversity of an organism or object. Articulated structures are a critical component of overall phenotypic diversity, but data gathered from these structures are difficult to incorporate in to modern analyses because of the complexities associated with jointly quantifying 3D shape in multiple structures. While there are existing methods for analysing shape variation in articulated structures in Two-Dimensional (2D) space, these methods do not work in 3D, a rapidly growing area of capability and research. Here we describe a simple geometric rigid rotation approach that removes the effect of random translation and rotation, enabling the morphological analysis of 3D articulated structures. Our method is based on Cartesian coordinates in 3D space so it can be applied to any morphometric problem that also uses 3D coordinates (e.g. spherical harmonics). We demonstrate the method by applying it to a landmark-based data set for analysing shape variation using geometric morphometrics. We have developed an R tool (ShapeRotator) so that the method can be easily implemented in the commonly used R package geomorph and MorphoJ software. This method will be a valuable tool for 3D morphological analyses in articulated structures by allowing an exhaustive examination of shape and size diversity.


***

In this Wiki we illustrate the functions available within the ShapeRotator R tool and the basic steps required in order to successfully implement the rotation on a dataset of 3D coordinates. ShapeRotator allows the rigid rotation of sets of both landmarks and semilandmarks used in geometric morphometric analyses, enabling morphometric analyses of complex objects, articulated structures, or multiple parts within an object or specimen.



***

If you have any questions you can contact Marta Vidal-García at **marta.vidalga@gmail.com**



***

Citation:
M. Vidal-García, L. Bandara and J.S. Keogh. ShapeRotator: An R tool for standardized rigid rotations of articulated three-dimensional structures with application for geometric morphometrics. Ecology and Evolution. _In press._
DOI: 10.1002/ece3.4018




website: [http://marta-vidal-garcia.weebly.com](http://marta-vidal-garcia.weebly.com)



***

## To install the ShapeRotator R-tool from Github using devtools:
`install.packages("devtools")`
`library(devtools)`

`install_github("marta-vidalgarcia/ShapeRotator")`
`library(ShapeRotator)`

***

## Importing a dataset
We first import the two datasets to joing using the R package _geomorph_

`library(geomorph)`

For example, if we wanted to import a tps file we would do the following:

`data_1 <- readland.tps(“data_1.tps”, specID = “ID”, readcurves = F)`

`data_2 <- readland.tps(“data_2.tps”, specID = “ID”, readcurves = F)`

For more help on importing the GM datasets, please see Adams et al. (2017) and the associated help files in _geomorph_. Please note that this method also works for semilandmarks.

***

## Selecting landmarks and rotation axes
You will need to select different number of landmarks and the associated rotation axes depending on whether you would like to perform a [simple.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/Simple-rotation) OR a [double.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/double.rotation())

![Fig.1](https://github.com/marta-vidalgarcia/ShapeRotator/blob/master/Fig.1.png)


For [simple.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/Simple-rotation) each structure needs to have three selected landmarks: landmarks A, B, C for data_1 and landmarks D, E, F for data_2.
For [double.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/double.rotation()) we will need an extra landmark (landmarks A, B, C, D for data_1 and landmarks E, F, G, H for data_2).



![Application of a translation -translate()- and the 3D rigid rotation method simple.rotation() in a simple-point articulation (e.g., humerus and radioulna) for three different “specimens,” by rotating articulated structures to a standardized position relative to each other. Application of the translation -translate()- and the 3D rigid rotation method double.rotation() in a double-point articulation for three different “specimens” (e.g., skull and mandibles).](https://github.com/marta-vidalgarcia/ShapeRotator/blob/master/Fig.%202_AB.png)



***

## Translating
During this step, each structure will be translated to the point of origin so that  ̃p0 =(0,0,0); thus, the distance from the coordinates of landmark A (Ax, Ay, Az) is substracted from all the landmarks in all specimens, for example (Nx − Ax, Ny – Ay, Nz – Az) for landmark N. This translation is made with the function _translate_().


_Translation for a single-point articulated structure:_
![Translate_1](https://github.com/marta-vidalgarcia/ShapeRotator/blob/master/Fig_translate_simple.png)

For the first dataset:

`data.1_t <- translate (T = data_1, landmark = landmark_A)`


For the second dataset:

`data.2_t <- translate (T = data_2, landmark = landmark_D)` for the _simple.rotation()_

_Translation for a double-point articulated structure:_
![Fig_2_translate](https://github.com/marta-vidalgarcia/ShapeRotator/blob/master/Fig_translate_double.png)

For the first dataset:

`data.1_t <- translate (T = data_1, landmark = landmark_A)`



For the second dataset:


`data.2_t <- translate (T=data_2, landmark = landmark_E)` for the _double.rotation()_


Please note that the default is to set the origin point to, but this can be changed to another origin point. For example, to the point c(1, 3, 5):

`data.1 _ t <- translate (T=data _ 1, landmark=landmarkA, origin = c(1,3,5))`

`data.2 _ t <- translate (T=data _ 2, landmark=landmarkD, origin = c(1,3,5))`


***

## Rotating
Please choose how to proceed: [simple.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/simple.rotation()) OR [double.rotation()](https://github.com/marta-vidalgarcia/ShapeRotator/wiki/double.rotation())