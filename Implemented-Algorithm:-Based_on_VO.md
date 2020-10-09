# A Multi-Agent Path Planning Algorithm Based on Velocity Obstacles
Welcome! <br> This multi-agent path planning algorithm is based on a reactive approach to avoid collisions with other robots in the run time. This algorithm is an attempt to implement 'Velocity Obstacles' or 'VO' without the information of other agents' velocity or position.

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Multi-Agent Algorithm Based on VO](#A-Multi-Agent-Path-Planning-Algorithm-Based-on-Velocity-Obstacles)
  - [Introduction](#introduction)
  - [Results with Plain Ground without Static Obstacles](#results-with-plain-ground-without-static-obstacles)
  - [Benchmark Implementation](#benchmark-implementation)
  - [Remarks](#remarks)
  - [References](#References)
<!-- TOC END -->

### Introduction
In robotics and motion planning, a velocity obstacle, commonly abbreviated VO, is the set of all velocities of a robot that will result in a collision with another robot at some moment in time, assuming that the other robot maintains its current velocity.[1] If the robot chooses a velocity inside the velocity obstacle then the two robots will eventually collide if it chooses a velocity outside the velocity obstacle, such a collision is guaranteed not to occur.[1] The classical VO algorithm calculates Velocity obstacles by using the information of other robots' position and velocity and predicts the collision. However, in this algorithm, I attempted to calculate the velocity Obstacles by using only laser scanner data. The main idea used in this algorithm is to create a relation between laser scanner's reading and the angles/headings of the robot, hence by knowing the laser scanner value the Velocity Obstacles can be estimated.

### Results with Plain Ground without Static Obstacles
The algorithm has been tested on 4, 8 and 16 robots in a plain enviornment(without any static obstacles). <br>
The robots were aligned in a circle formation and there task was to swap the position with the robot on the opposite side of the circle to ensure maximum interaction among the agents.<br>
The robots were 5 meters apart from the swapping robots.

#### 4 Robots:
The robots successfully swapped the positions with avg. time of ~2mins in Gazebo Simulation.

#### 8 Robots:
The robots successfully swapped the positions with avg. time of ~7mins in Gazebo Simulation.

#### 16 Robots:
The robots successfully swapped the positions with avg. time of ~20mins in Gazebo Simulation.

###Benchmark Implementation


### Remarks

### References
1. Fiorini, P.; Shiller, Z. (July 1998). "Motion planning in dynamic environments using velocity obstacles". The International Journal of Robotics Research. <br>
2. 