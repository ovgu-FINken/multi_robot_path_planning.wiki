Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Theoretical Background](#theoretical-background)
  - [Velocity Obstacles](#velocity-obstacles)
  - [Collvoid // TODO!!](#collvoid--todo)
  - [References](#references)
- [Implementation](#implementation)
  - [Changes to the Original](#changes-to-the-original)
  - [Packages](#packages)
  - [Params](#params)
  - [Nodes and Topics](#nodes-and-topics)
- [Benchmark Results](#benchmark-results)
  - [Settings](#settings)
  - [TB3 World](#tb3-world)
  - [Maze World](#maze-world)
  - [Warehouse 1 World](#warehouse-1-world)
  - [Warehouse 2 World](#warehouse-2-world)
<!-- TOC END -->

## Theoretical Background
  ### Velocity Obstacles
  A velocity obstacle (VO) [`6`] is the set of all velocities of one robot that will result in a collision with a second robot (assuming that the other robot maintains its current velocity). 
  **Velocities outside the VO are collision-free.**
  In the velocity space, VOs can be geometrically represented as cones.
  To identify safe movements in multi-agent scenarios, the VOs of *all* surrounding agents have to be determined - for *each* agent.
  Therefore, the current positions and velocities of the other agents can be either estimated through sensor information or received through in-/direct communication.

  Over time, the original concept of VO has been enhanced for robot-usage:

  * "In  a  multi-mobile  robot  scenario,  robots  can  not  merely be regarded as dynamic obstacles. 
  Each robot is a pro-active agent, taking actions to avoid collisions. [...] Van den Berg et al. [`5`] introduced the **reciprocal  velocity  obstacle** to  address  reciprocity:  for  each pair of robots, one takes half of the responsibility to avoid the other." [`1`]
  * "RVO has since been extended to the **hybrid reciprocal velocity  obstacle** [`4`] to  overcome  ”reciprocal dances” that occur when robots cannot reach  independent agreement on which side to pass each other." [`1`]
  * **Non-holonomic  optimal  reciprocal** collision avoidance (NH-ORCA) builds on these concepts  but adding kinematic and dynamic constraints in the velocity space." [`2`,`3`]
  This is necessary because "differential drive robots with only two motorized wheels are much more common [...] and can  only  accelerate and decelerate within certain dynamic constraints. [`1`]

  ### Collvoid // TODO!!
  In contrast to aforementioned approaches (using global  positioning or assuming perfect sensing), the Collvoid approach uses individual on-board localization and navigation while sharing the position and velocity data in a centralised manner. 
  [...] **CALU** uses **non-holonomic  optimal  reciprocal**  collision  avoidance (NH-ORCA) to  compute  collision  free  velocities  for disc-shaped  robots  with  kinematic  constraints.
  Uncertainty in  localization  is  addressed  by  inflating  the  robot's  radius according to the particle distribution of adaptive monte carlo localization (AMCL).

  Convex outline collision avoidance under localization uncertainty(**COCALU**) as an exten-sion of CALU to address these shortcomings. COCALU usesthe same approach based on decentralized computation, on-board localization and local communication to share relevantshape, position and velocity data between robots. This datais  used  to  build  the  velocity  obstacle  representation  usingHRVOs  for  convex  footprints  in  combination  with  a  closeand error-bounded convex approximation of the localizationdensity distribution. **Instead of NH-ORCA, ClearPath** is employed to efficiently compute new collision-free velocitiesin the closed-loop controller.

  **ClearPath** follows the general idea that the collisionfree  velocity  that  is  closest  to  preferred  velocity  is:  (a)  onthe  intersection  of  two  line  segments  of  any  two  velocityobstacle, or (b) the projection of the preferred velocity ontothe closest leg of each velocity obstacle. All points that arewithin another obstacle are discarded and from the remainingset  the  one  closest  to  the  preferred  velocity  is  selected.
[Clearpath:  Highly  parallel  collision  avoidance  for  multi-agent  simulation]

  ### References
  [`1`] [Collision Avoidance under Bounded Localization Uncertainty](https://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=8F3E9E890F75DB73DDADFED3FAFAA74D?doi=10.1.1.471.5269&rep=rep1&type=pdf)

  [`2`] [Reciprocal n-body Collision Avoidance](http://gamma.cs.unc.edu/ORCA/publications/ORCA.pdf)

  [`3`] [Optimal Reciprocal Collision Avoidance for Multiple Non-Holonomic Robots](https://s3-us-west-1.amazonaws.com/disneyresearch/wp-content/uploads/20140726232515/alonsomora10dars_paper1.pdf)

  [`4`] [The Hybrid Reciprocal Velocity Obstacle](http://gamma.cs.unc.edu/HRVO/HRVO-T-RO.pdf)

  [`5`] [Reciprocal  velocity obstacles  for  real-time  multi-agent  navigation](http://gamma.cs.unc.edu/RVO/icra2008.pdf)

  [`6`] [Motion  Planning in  Dynamic  Environments  using Velocity   Obstacles](https://static.aminer.org/pdf/PDF/000/351/930/motion_planning_in_dynamic_environments_using_the_relative_velocity_paradigm.pdf)

## Implementation
In Collvoid these are shared on a topic. 
...

  ### Changes to the Original
  ### Packages
  ...

  ### Params
  ...

  ### Nodes and Topics
  ...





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