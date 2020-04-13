# Software Rendering

In this document we are going to explore the algorithms and optimizations that were used to implement the software rendering in [softgfx](https://github.com/mokiat/softgfx).

![preview](https://raw.githubusercontent.com/mokiat/softgfx/master/preview.png)

We are going to cover only the most important aspects and will not go through the source code line by line. Basic programming and math knowledge is expected from the reader. With that foundation and the provided information in this document, it should be possible for the reader to fill any gaps by digging through the source code and experimenting with it.

In fact, this was the way how I learned most of it. However, I am hoping that with this tutorial I am able to add more detailed explanation on how some of the equations were derived and why certain approaches were taken - something that I had a hard time figuring out back in the day when I did my research and implementation attempts.

## Chapters

The tutorial is divided into a number of chapters that concentrate on specific aspects of the 3D software renderer:

1. **[Drawing Pixels](Drawing-Pixels.md)**
1. **[Perspective and Spaces](Perspective-and-Spaces.md)**
1. **[Horizontal and Vertical Scanning](Horizontal-and-Vertical-Scanning.md)**
1. **[Binary Space Partitioning](Binary-Space-Partitioning.md)**
1. **[Level Design](Level-Design.md)**
1. **[Drawing Walls](Drawing-Walls.md)**
1. **[Drawing Floors and Ceilings](Drawing-Floors-and-Ceilings.md)**
1. **[Fixed-point Optimization](Fixed-point-Optimization.md)**
1. **[Fake Looking Up and Down](Fake-Looking-Up-and-Down.md)**
1. **[Depth Shading](Depth-Shading.md)**

I strongly advise that chapters are read in the order they are presented, as each chapter builds upon the previous ones.

Hopefully, by the end you will have gained a better understanding of the complexity involved in implementing a software renderer and an appreciation for what software enginners had to come up with back in the day to create those 3D games that set the foundation for the hardware-accelerated 3D computer graphics of today.
