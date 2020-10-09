# A Multi-Agent Path Planning Algorithm Based on Velocity Obstacles
Welcome! <br> This project targets the problem statement:
"In Multi-agent systems, agents are often assign a particular target locations and while reaching for their goal locations, they should be able to plan a collision-free path" and this multi-agent path planning algorithm(Based_on_VO) is an attempt to implement 'Velocity Obstacles' or 'VO', which is a reactive approach, without the information of other agents' velocity or position in order to avoid collisions with other robots in the run time.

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
The algorithm has been tested on 4, 8 and 16 robots in a plain environment(without any static obstacles). <br>
The robots were aligned in a circle formation and their task was to swap the position with the robot on the opposite side of the circle to ensure maximum interaction among the agents.<br>
The robots were 5 meters apart from the swapping robots.

#### 4 Robots:
The robots successfully swapped the positions with avg. time of ~2mins in Gazebo Simulation.

#### 8 Robots:
The robots successfully swapped the positions with avg. time of ~7mins in Gazebo Simulation.

#### 16 Robots:
The robots successfully swapped the positions with avg. time of ~20mins in Gazebo Simulation.

### Benchmark Implementation
The algorithm failed the benchmark because of the congested environment and static obstacles. The robots keep on colliding with static obstacles and get stuck there.

### Remarks
- With this algorithm, there is no need for information about the fellow robots’ position
or velocity. The robots are making decisions only on the basis of the laser scanner.<br>
- This technique can work on static and dynamic obstacles, provided that they are close to the size of the agent itself and the 
environment is not congested with static obstacles(especially the larger obstacles like a wall or U-shaped obstacles).<br>
- Not good with static obstacles or dense environments, especially with bigger obstacles like; walls, u-shaped 
obstacles. The robot can get stuck.
- Time complexity issue because of turtlebot3(Burger), as it is a non-holonomic robot. and the rotation time to achieve the desired heading is not being considered.
- It cannot guarantee that the path followed by the robots to the goal will be an optimal path.
- Considered all agents to be spherical and of the same size. may not work well with systems of different robot models.
- Addition of global/higher level planner along with this reactive planner is needed. And reactive planner 
should only be invoked when there is a threat of dynamic obstacles as this algorithm is not good with static obstacles and does not garantee the optimal path.
- Use of holonomic robots can decrease the time complexity issues.

### References
1. Fiorini, P.; Shiller, Z. (July 1998). "Motion planning in dynamic environments using velocity obstacles". The International Journal of Robotics Research. <br>
2. http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter19_RVO_and_ORCA_How_They_Really_Work.pdf
3. http://www.cs.unc.edu/~geom/RVO/icra2008.pdf
4. https://core.ac.uk/download/pdf/199217296.pdf