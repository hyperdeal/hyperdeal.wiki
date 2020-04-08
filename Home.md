## hyper.deal

<img align="right" width="324" height="120" src="./logo.png">

`hyper.deal` is an efficient, matrix-free finite-element library for solving 
partial differential equations in two to six dimensions with high-order 
discontinuous Galerkin methods. It builds upon the low-dimensional 
finite-element library [deal.II](https://www.dealii.org/) to create low-dimensional 
meshes and to operate on them individually. We combine these meshes via a tensor 
product on the fly and provide new special-purpose highly optimized matrix-free 
functions.

The library `hyper.deal` is freely available under the [LGPL 3.0 license](LICENSE.MD).

## Logo

The logo of `hyper.deal` shows a 4D hypercube - the shape of the used finite element as well as of the most basic computational domain and partition. In the center of the hypercube, two `deal.II` logos are shown, symbolizing that the high-dimensional triangulations are created by a tensor product of two `deal.II` triangulations.

## Authors

The principal developers are (in alphabetical order):

- [Katharina Kormann](https://www-m16.ma.tum.de/Allgemeines/KatharinaKormann) ([@kkormann](https://github.com/kkormann)), Max Planck Institute for Plasma Physics and Technical University of Munich, DE 
- [Martin Kronbichler](https://www.lnm.mw.tum.de/staff/martin-kronbichler/) ([@kronbichler](https://github.com/kronbichler)), Technical University of Munich, DE
- [Peter Munch](https://www.lnm.mw.tum.de/staff/peter-muench/) ([@peterrum](https://github.com/peterrum)), Technical University of Munich and Helmholtz-Zentrum Geesthacht, DE

The contributors are (in alphabetical order):

- Irene Garnelo Abellanas ([@irene-garnelo](https://github.com/irene-garnelo)), Technical University of Munich and Max Planck Institute for Plasma
Physics, DE
- [Daniel Paukner](https://www.lnm.mw.tum.de/staff/daniel-paukner/) ([@DanielPaukner](https://github.com/DanielPaukner)), Technical University of Munich and Helmholtz-Zentrum Geesthacht, DE