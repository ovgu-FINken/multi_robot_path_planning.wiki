Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Introduction](#introduction)
- [Theoretical Background](#theoretical-background)
  - [Velocity Obstacles](#velocity-obstacles)
  - [Collvoid](#collvoid)
    - [Naming](#naming)
    - [Approach](#approach)
  - [References](#references)
- [Implementation](#implementation)
  - [Integration with ROS nav stack](#integration-with-ros-nav-stack)
  - [Changes to the Original](#changes-to-the-original)
  - [Packages](#packages)
  - [Params](#params)
  - [Nodes and Topics (rqt)](#nodes-and-topics-rqt)
  - [Introspection (RViz)](#introspection-rviz)
- [Benchmark Results](#benchmark-results)
  - [Settings](#settings)
  - [TB3 World](#tb3-world)
  - [Maze World](#maze-world)
  - [Warehouse 1 World](#warehouse-1-world)
  - [Warehouse 2 World](#warehouse-2-world)
<!-- TOC END -->

## Introduction
During the research, also the multi_robot_collision_avoidance ROS packages has been found (see [Research Results](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Research-Results)).
Since this package was developed based on ROS Indigo distribution, it had to be migrated to Melodic and afterwards, adapted to the project's needs.

The core of Collvoid is the utilization of so called velocity obstacles. 
That is why the following sections will first give a short overview of theoretical-background, while the remainder is explaining the actual code.
Lastly, the evaluation results of the benchmark executed with Collvoid are listed.


## Theoretical Background

  ### Velocity Obstacles
  A velocity obstacle (VO) [`6`] is the set of all velocities of one robot that will result in a collision with a second robot (assuming that the other robot maintains its current velocity). 
  **Velocities outside the VO are collision-free.**
  In velocity space, VOs are geometrically represented as cones.

  To identify safe movements in multi-agent scenarios, the VOs of *all* surrounding agents have to be determined - for *each* agent.
  However, "[i]n  a  multi-mobile  robot  scenario,  robots  can  not  merely be regarded as dynamic obstacles. 
  Each robot is a **pro-active agent**, taking actions to avoid collisions. [...] Van den Berg et al. [`5`] introduced the **reciprocal  velocity  obstacle** to  address  reciprocity:  for  each pair of robots, one takes half of the responsibility to avoid the other. 
  RVO has since been extended to the **hybrid reciprocal velocity  obstacle** [`4`] to  overcome  ”reciprocal dances” that occur when robots cannot reach  independent agreement on which side to pass each other." [`1`]

  Nevertheless, the velocity obstacle is the representation only.
  The collision free velocities have to be computed by an algorithm.
  Therefore, the optimal reciprocal collision avoidance (**ORCA**, [`2`]) was developed. 
  Its objective is to find the collision-free velocity that is closest to preferred, i.e. current, velocity.  
  Based on that, the *Non-holonomic*  optimal  reciprocal collision avoidance (**NH-ORCA**, [`3`]) allows adding kinematic and dynamic constraints.
  This is necessary because "differential drive robots with only two motorized wheels are much more common [...] and can  only  accelerate and decelerate within certain dynamic constraints." [`1`]

  ### Collvoid 
  #### Naming
  The ROS package implements the algorithm described in [this](http://www.willowgarage.com/sites/default/files/2012%20IROS%20Collision%20avoidance%20under%20bounded%20localization%20uncertainty.pdf) paper
  referred to as COCALU (Convex outline collision avoidance under localization uncertainty) [1].
  This is because the code initially was the outcome of the Master thesis of Daniel Claes where the algorithm was called Collvoid (*coll*ision a*void*ance).
  With each paper published a new name was introduced in order to distinguish the algorithms (CALU, COCALU etc.).
  However in the code, the namespace "Collvoid" was maintained which is the reason for the same naming for this project.

  #### Approach
  In contrast to other approaches using global  positioning (e.g. overhead  tracking  camera) or assuming perfect sensing,
  the Collvoid program combines the velocity obstacle approach with individual on-board localization (AMCL) and navigation.
  It is based on:

  * decentralized independent computation of actions,
  * on-board localization, and
  * local inter-robot communication to share information  about  shape (footprint), position and velocity.

  With this data the velocity  obstacle  representation  is build, namely HRVOs.
  In order to approximate the real robot's footprint the shape of the particle cloud created by AMCL is used 
  (instead  of  simplifying it to a circumscribed circle that is inflated depending on the localization uncertainty). 
  For further details on how it is determined, please refer to the paper.

  To compute new collision-free velocities, instead of NH-ORCA (see section [Velocity Obstacles](#velocity-obstacles)), another algorithm called **ClearPath** [`7`] is employed.
  Here, the velocity chosen is either "on the intersection of two line segments of any two velocity obstacle, 
  or the projection of the preferred velocity onto the closest leg of each velocity obstacle. 
  [`1`]

  ### References
* [`1`] [Collision Avoidance under Bounded Localization Uncertainty](http://www.willowgarage.com/sites/default/files/2012%20IROS%20Collision%20avoidance%20under%20bounded%20localization%20uncertainty.pdf)
* [`2`] [Reciprocal n-body Collision Avoidance](http://gamma.cs.unc.edu/ORCA/publications/ORCA.pdf)
* [`3`] [Optimal Reciprocal Collision Avoidance for Multiple Non-Holonomic Robots](https://s3-us-west-1.amazonaws.com/disneyresearch/wp-content/uploads/20140726232515/alonsomora10dars_paper1.pdf)
* [`4`] [The Hybrid Reciprocal Velocity Obstacle](http://gamma.cs.unc.edu/HRVO/HRVO-T-RO.pdf)
* [`5`] [Reciprocal  velocity obstacles  for  real-time  multi-agent navigation](http://gamma.cs.unc.edu/RVO/icra2008.pdf)
* [`6`] [Motion  Planning in  Dynamic  Environments using Velocity Obstacles](https://static.aminer.org/pdf/PDF/000/351/930/motion_planning_in_dynamic_environments_using_the_relative_velocity_paradigm.pdf)
* [`7`] [Clearpath: Highly Parallel Collision Avoidance for Multi-Agent Simulation](http://gamma.cs.unc.edu/CA/ClearPath.pdf)

## Implementation
  ### Integration with ROS [nav stack](https://wiki.ros.org/navigation)
  Since the Collvoid algorithm is designed to avoid collisions with other robots, its major issue is the lack of handling static and temporary obstacles of the environment.
  That is why, it is integrated into the ROS [move_base](https://wiki.ros.org/move_base). Here, the following plugins are used:
  * *local planner*: Dynamic Window Approach ([DWA](https://wiki.ros.org/dwa_local_planner)),
  * *global planner*: [Navfn](https://wiki.ros.org/navfn).

  By integrating it into the nav stack, the map representation is already incorporated ([costmap_2d](https://wiki.ros.org/costmap_2d)). 
  An image of the world serves as the basis of the static layer, whereas the obstacle layer is created by using laser scanner information.
  This includes static as well as dynamic obstacles.

  Localization is done via [AMCL](https://wiki.ros.org/amcl).


  ### Changes to the Original
  - Migration to melodic
  - no stationary robots
  - packages deleted like wiggle recovery or experimental stuff
  - static layer
  - changes of topic names
  - Gazebo instead of Stage

  This is because the ROS package started as an outcome of the Master thesis of Daniel Claes but was developed further with each paper. 
  Thus, there is still some legacy code left.    plus some experimental parts (e.g. for human tracking).

  ### Packages
  ...
  
  ### Params
  ...

  ### Nodes and Topics (rqt)
  ...

  ### Introspection (RViz)

  [[/collvoid_res/Screenshot from 2020-04-18 22-41-23.png]]

  [[/collvoid_res/Screenshot from 2020-04-18 22-41-53.png]]



## Benchmark Results
  ### Settings
  * Waypoint Threshold
  * end_procedure: `ìdle`

  ### TB3 World
  ...

  ### Maze World
  ...

  ### Warehouse 1 World
  ...

  ### Warehouse 2 World
  ...