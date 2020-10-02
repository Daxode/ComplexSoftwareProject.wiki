# Complex Software Project
This is Blobtory, a game about controlling blobs 
to restore wasted planets through automation.

## Table of Contents
* <img src="https://github.com/Daxode/ComplexSoftwareProject/blob/master/daxodelogo.png" width=12 height=12/> [Home](https://github.com/Daxode/ComplexSoftwareProject/wiki/Home) 
* [Installation](https://github.com/Daxode/ComplexSoftwareProject/wiki/Installation)
* [Window Creation](https://github.com/Daxode/ComplexSoftwareProject/wiki/Window-Creation)
  * [Render Pipelines and Panda3D](https://github.com/Daxode/ComplexSoftwareProject/wiki/Window-Creation%3A-Render-Pipelines-and-Panda3D)
  * [Instancing](https://github.com/Daxode/ComplexSoftwareProject/wiki/Window-Creation%3A-Instancing)
* [Planet Former](https://github.com/Daxode/ComplexSoftwareProject/wiki/Planet-Former)
  * [Cube Marching](https://github.com/Daxode/ComplexSoftwareProject/wiki/Planet-Former%3A-Cube-Marching)
  * [Noise Field](https://github.com/Daxode/ComplexSoftwareProject/wiki/Planet-Former%3A-Noise-Field)
* [Shaders](https://github.com/Daxode/ComplexSoftwareProject/wiki/Shaders)
  * [Vertex](https://github.com/Daxode/ComplexSoftwareProject/wiki/Shaders%3A-Vertex)
  * [Fragment](https://github.com/Daxode/ComplexSoftwareProject/wiki/Shaders%3A-Fragment)
  * [Compute](https://github.com/Daxode/ComplexSoftwareProject/wiki/Shaders%3A-Compute)
* [Performance Considerations](https://github.com/Daxode/ComplexSoftwareProject/wiki/Performance-Considerations)
  * [Collision Generation](https://github.com/Daxode/ComplexSoftwareProject/wiki/Performance-Considerations%3A-Collision-Generation)
  * [Octa-trees](https://github.com/Daxode/ComplexSoftwareProject/wiki/Performance-Considerations%3A-Octa\-trees)
  * [Near field updating](https://github.com/Daxode/ComplexSoftwareProject/wiki/Performance-Considerations%3A-Near-field-updating)
  * [CPU vs GPU](https://github.com/Daxode/ComplexSoftwareProject/wiki/Performance-Considerations%3A-CPU-vs-GPU)


***

## Cube march samples
<table>
  <tr>
    <td>Before interpolation and planets</td>
    <td>Interpolation but early planet gen.. without noise as to test compute craters generation</td>
   </tr> 
   <tr>
      <td><p align="center"><img src="https://github.com/Daxode/ComplexSoftwareProject/blob/master/5b8cfb6746418105cc9b91f4c1fc8151.gif" alt="alt text" height="350"> </p></td>
      <td><p align="center"><img src="https://github.com/Daxode/ComplexSoftwareProject/blob/master/c2893ef6f0903c874dac8e6c1319b855.gif" alt="alt text" height="350"> </p></td>
  </tr>
</table>

***

## Overview of Topics
Well this is just the current overview, who knows if ill actually get around to explaining it xP
### UML overview.. Well kinda haha.. Would recommend going to the sub ones
![](https://github.com/Daxode/ComplexSoftwareProject/blob/master/docs/Diagrams/UML/OverviewMaster.svg)
### Explaination Sheet
![](https://github.com/Daxode/ComplexSoftwareProject/blob/master/docs/Diagrams/Explain%20sheet%20transparent.png)