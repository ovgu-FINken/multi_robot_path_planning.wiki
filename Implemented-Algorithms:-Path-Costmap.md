Welcome to multi-robot path planning with adapted costmaps based on path plans of the other robots!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Introduction](#introduction)
- [Validation](#validation)
- [Background](#background)
- [Implementation](#implementation)
  - [Parameters](#parameters)
  - [Introspection into the layer](#introspection-into-the-layer)
- [Benchmark Results](#benchmark-results)
<!-- TOC END -->

## Introduction

## Validation

## Background

## Implementation
  ### Parameters
  All parameters used can be found in `robot_path_costmap/robot_path_costmap/cfg/`. They can be edited on runtime through dynamic-reconfigure (see [here](http://wiki.ros.org/dynamic_reconfigure) for the wiki).

*enabled* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- Whether to apply this layer or not. <br>
*filter_strength* &nbsp;-- Defines how much of the calculated kernel value is added to the costmap. Kernel values are smaller than 1 (normalized by the sum of all kernel elements <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;resulting that the sum of all elements is 1) and are multiplied by *filter_strength* representing a scaled gauss kernel. <br>
*filter_size*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- Defines the size of the kernel. The resolution is 0.050000 meters / pixel. Therefore 4 pixels are needed for robot itself. The size should be an odd number <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;and at least 9 (default) as a buffer. Minimum might be decreased with more experience about the behaviour. <br>
*gauss_sigma*&nbsp;&nbsp;&nbsp;&nbsp;-- Defines sigma of the gauss kernel. <br>
*gauss_s* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- Defines 'var' of's' of the gauss kernel formula (s=var*sigma^2). <br>

Not implemented: <br>
*side_inflation*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- Whether to apply the side inflation or not. This increases the costmap on the other robot's left side of the costmap additionally to encourage the robot <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to pass on the other side. <br>
*inflation_strength* &nbsp;-- See *filter_strength*. This parameter works accordingly for the *side_inflation*.


 ### Introspection into the layer

## Benchmark Results