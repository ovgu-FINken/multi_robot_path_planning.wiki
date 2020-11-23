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

Instead of using an algorithm for pathplanning and setting goals on the way or overwriting the global or local plan this approach tries to use those plans. By knowing the plans from the other robots and inserting it into the costmap by visualisation through increased costs for crossing their paths the robot in question should use its own standard pathplanning or a different approach for pathplanning and just use the additional information for improvements in (short term) pathplanning and collision avoidance before it is necessary to react fast as the robots are already close to each other.

## Validation

This approach might depend heavily on the robots environments and the relation of the width of area manipulation and the most narrow parts of the map in which the robots move. As some paths could be entirely blocked by one robot's path possibly leading to alternative (much) longer routes. Therefore it is necessary to validate the approach in much more environments, situations and parameters and alternating the influence on the costmap by iterating through the tests. As an additional parameter to be able to react to such circumstances "max number of future steps" is introduced as the mapping of the robot's path's reach into the feature (or how much of the path is actually increasing the costmap).

## Background

<details>
<summary>Costmap</summary>

Costmaps are a visualisation of the robot's environment. The information for the costmap can be either known (static information), but also through scans by sensors and other means. In the following there is a visualisation taken from the [costmap_2d package](https://wiki.ros.org/costmap_2d/#Overview) about the structure of the costmap. Red are obstacles, blue is the inflation of those. The red polygon is the robot's footprint. 

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/footprint.png)

The basic costmap consists of the static layer, the obstacle (2D) or voxel (3D) layer and the inflation layer. In this approach an additional "path layer" or "navigation path layer" should be injected to visualise the paths of other robots.

</details>
<details>
<summary>Global vs. local costmap</summary>

In the following image you can see the turtlebot3.world. This world is used in the benchmark an in the image you can see the nine pillars in the center as "lethal" obstacles with a costmap value of 255 surrounded by inflated areas.

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/turtlebot3_world_global_view.png)

You can also differ the costmap by global and local costmap. The global costmap stores information about the whole known area. The local costmap on the other side uses a "rolling window" moving with the robot's centre through the world. An example of a rolling window in contrast to the image before can be seen here:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/rolling_window.png)

You can see that the robot inside the bounds of the local map is increasing the costmap. The robots outside these bounds are just visualised in RVIZ, but not seen in the local costmap of the observed robot.
</details>

<details>
<summary>Social navigation layers: A similar approach</summary>
There already exists another package, the ["social navigation layers"](https://wiki.ros.org/social_navigation_layers) package which increases the costmap. This package is scanning the environment for moving persons and adding it to the costmap.
The "path_layer" on the other hand is getting information from other robots - therefore communication instead of information extraction through scanning is used. But besides the acquisition of their information the approaches are fairly similar. The passing layer used in this package is a possible extension of the "path layer", too. There it is called "side inflation", but it is not fully integrated yet.
</details>

## Implementation
  ### Parameters
  All parameters used can be found in `robot_path_costmap/robot_path_costmap/cfg/`. They can be edited on runtime through dynamic-reconfigure (see [here](http://wiki.ros.org/dynamic_reconfigure) for the wiki).

* *enabled* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- Whether to apply this layer or not. <br>
* *filter_strength* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- Defines how much of the calculated kernel value is added to the costmap. Kernel values are smaller than 1 (normalized by the sum of all kernel elements resulting that the sum of all elements is 1) and are multiplied by *filter_strength* representing a scaled gauss kernel. <br>
* *filter_size*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- Defines the size of the kernel. The resolution is 0.050000 meters / pixel. Therefore 4 pixels are needed for robot itself. The size should be an odd number and at least 9 (default) as a buffer. Minimum might be decreased with more experience about the behaviour. <br>
* *max_number_of_future_steps* -- Defines how much steps of the path are influencing the costmap. The influence is linearly decreasing.
* *gauss_sigma*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- Defines sigma of the gauss kernel. <br>
* *gauss_s* &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; -- Defines 'var' of's' of the gauss kernel formula (s=var*sigma^2). <br>

Not implemented: <br>
* *side_inflation*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-- Whether to apply the side inflation or not. This increases the costmap on the other robot's left side of the costmap additionally to encourage the robot to pass on the other side. <br>
* *inflation_strength* &nbsp;-- See *filter_strength*. This parameter works accordingly for the *side_inflation*.


 ### Introspection into the layer

When using the path layer the robot subscribes to the global and local plans of the other robots. Each time, a new plan is published, the layer checks if the plan is actually new. If this is the case the costmap gets updated by calling UpdateCosts(). This means, differently from the other layers, that the layer is not manipulated each time the other layers are updated in a high frequency as the plans should not change that often. This saves computational costs; and because of the high frequency of the updates in the other layers, the information of the recently updated path layer is quickly known in the master layer and therefore impacting the path planning efficiently.

When updating the layer, at first the layer resets to zero costs. All currently known paths are then added to the costmap for a fresh start. For each path the list of positions is extracted from the navigation message. The *max_number_of_future_steps* is limiting how much of these values are used further on. They are then converted into the coordination system of the costmap. To sum up costs around each position a gaussian kernel is centered on this position and the results are then added. If *side_inflation* is true, the robot's orientation is used to add a second smaller cost increase on its side to help when directly passing another robot.<sup>1</sup> *filter_strength* is influencing how much the layer is influencing the master layer in total. and *filter_size* needs to be adapted to the callenges of a specific world or environment. With many narrow and long regions in the area a small size is beneficial. Otherwise high costs could prevent most robots from moving while only one at a time is trying to reach its goal. On the other hand this can prevent collisions inside the narrow passages with a robot waiting outside the bottleneck. In a free space larger *filter_sizes* are useful to create a larger buffer zone around the robot's path. In the end especially the *filter_size* needs to tuned finely, but also can end up with improving collision avoidance if it was possible to adapt well to the area's circumstances.

<sup>1</sup> - NOT YET IMPLEMENTED

## Benchmark Results

Turtlebot3 World was run 20 times and Two Rooms were run 21 times with 4 robots. The Two rooms scenario with 8 robots was run only 10 times.

  ### Overview
  
In both worlds the path costmap seems to improve the results from the dwa local planner as it is needing less time in average.

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/comparison.png)

Even with eight robots solo dwa seems to be slower.

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/comparison8.png)

In the following four and eight robots are compared again in the two rooms world with results from dwa and dwa+path costmap.

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/comparison4-8.png)
  

  ### Details
  * For complete log data and data processing, please, refer to the respective [csv and Excel files](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/layer_injection/robot_path_costmap/benchmark_results). csv-files are located in the folders sorted by world (and number of robots), Excel-files are located in the excel-folder. 
  <details>
  <summary> Params </summary>

  #### Params
  * Most important parameter for the benchmark is the maximum velocity = 0.22
  * For complete parameter set see dwa planner's [param files](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/layer_injection/robot_path_costmap/collvoid_turtlebot/params_dwa_planner). For more information, see the [branch](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/collvoid/collvoid-melodic) in which the used algorithm was made.
  * Benchmark-settings, which are shown for each test situation separately in the following, can be looked at [here](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/benchmark/settings/settings.json).
  
  </details>

  <details>
  <summary> TB3 World </summary>

  ### TB3 World
  #### Benchmark Settings
  `({
  "model_name": "turtlebot3", 
  "model_type": "burger",
  "namespace": "tb3_",
  "number_of_robots": 5,
  "formation": "dense_block",
  "distance": 0.3,
  "position": [1.5, 0.5, 0.5],
  "orientation": [0.0, 0.0, 0.0],
  "world": "turtlebot3.world",
  "wp_threshold": 0.2,
  "wp_map": "tb3_edge",
  "rounds": 1,
  "end_procedure": "idle",
  "include_start_time": false
  })`

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/tb3_path_costmap_5.png)

  </details>

  <details>
  <summary> Two-Rooms World (4 robots) </summary>

  ### 2-Room World: 4 robots
  #### Benchmark Settings
  `({
  "model_name": "turtlebot3", 
  "model_type": "burger",
  "namespace": "tb3_",
  "number_of_robots": 4,
  "formation": "two_rooms",
  "distance": 0.3,
  "position": [1.5, 0.5, 0.5],
  "orientation": [0.0, 0.0, 0.0],
  "world": "tworooms.world",
  "wp_threshold": 0.2,
  "wp_map": "two_rooms",
  "rounds": 1,
  "end_procedure": "despawn",
  "include_start_time": false
  })`

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/tworooms_path_costmap_4.png)


  </details>

  <details>
  <summary> Two-Rooms World (8 robots) </summary>

  ### 2-Room World: 8 robots
  #### Benchmark Settings
  `({
  "model_name": "turtlebot3", 
  "model_type": "burger",
  "namespace": "tb3_",
  "number_of_robots": 8,
  "formation": "two_rooms",
  "distance": 0.3,
  "position": [1.5, 0.5, 0.5],
  "orientation": [0.0, 0.0, 0.0],
  "world": "tworooms.world",
  "wp_threshold": 0.2,
  "wp_map": "two_rooms",
  "rounds": 1,
  "end_procedure": "despawn",
  "include_start_time": false
  })`

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/diagrams/tworooms_path_costmap_8.png)

  </details>

  <details>
  <summary>Conclusion</summary>

  When you're looking closer into the results and compare it to the dwa local planner, two patterns strike the eye across all test situations. Firstly, the time to get to the first waypoint is higher by 50 to 80%. Secondly, afterwards the robots are reaching the other waypoints much quicker.

The first phenomenon can be explained by various problems of the robots to get started. One is "'tb3_x/odom' passed to lookupTransform argument target frame does not exist." 'tb3_x/odom' with x as another robot's id is the topic corresponsing to the coordinate system centered in the center of the map. It is used to transform the positions of the path plan of one robot to the coordinate system of the robot calculating its costmap at that moment. All robots have roughly (based on their scans' quality) the same position and orientation for this coordinate system to enable transformation calculations. This warning is preventing the robot from moving resulting in waiting time. At some point the robot is finally getting in most cases the target frame and then starts moving.

This was especially a problem with eight robots as a missing target frame is influencing seven out of eight robots (except the robot whose frame is missing) and a higher probability of occurence as there are eight robots and not just four which have a certain chance of causing this situation.

Additionally many paths could not be used due to transformation errors. This could be seen during the tests exemplarily for the 'tb3_2/odom' to 'map' transformations which were catched with x and y being -100. When the transformation failed then it failed for all transformations of one path. This and the aforementioned problem are seen here:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/problems1.png)

Working position calculations looked like this:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/steps_transformed.png)

Another occuring problem is the high percentage of robots who don't even reach the first waypoint by aborting before and "Could not get me" warning messages from the dwa local planner. This happens after all recovery methods couldn't get the robot a valid plan. The dense block starting formation is causing this as the costmap in the surrounding of the robot is increased a lot due to the other robots tries to plan their path. Generally the robots had big problems when coming to close and needed a lot of time to move on again freely.

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/Aborting.png)

In about 10% of all test runs the test had to be interrupted as the goal controller didn't start properly:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/send_goal_crash.PNG)

In very rare cases the costmap somehow rotated slightly:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/map_rotation.png)

A increase on the costmap by the path can be seen here:

![](https://github.com/ovgu-FINken/multi_robot_path_planning/blob/layer_injection/robot_path_costmap/benchmark_results/wiki_images/path.png)

Some hard coded fragments (robots' names and namespaces, number of robots limited to 8) has to be replaced in the future to react more dynamically to these values. Additionally, the side inflation which might help in close contact situations, is not fully implemented yet.
  </details>
