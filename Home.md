# Multi-Robot Path Planning
Welcome to the wiki of the multi-robot path planning (MRPP) project!

## Objective
Although there are numerous theoretical approaches for the multi-agent pathfinding (MAPF) problem, there are only few implemented and tested on robots. 
The purpose of this project is to bridge this gap through researching, implementing, and evaluating different algorithms that allow multi-*robot* path planning and collision avoidance. 

## General Conditions
As a first milestone, the execution and evaluation is simulated only. In future work, some of the developed programs are supposed to be executed on real robots.
Additionally to the motion planning algorithm, the topology for information processing as well as communication can be chosen freely. The localization is done using the "adaptive Monte Carlo localization" (AMCL) approach by means of odometry.

## Strategy
The first step was to conduct a thorough research on existing multi-agent and multi-robot algorithms as well as possible map representations. The results were systematized and summarized in [research results](#Research-Results) section.

During that time, every member decided on an algorithm which mainly determined the further course of actions, since we developed our code separately. Though, in regular meetings we ensured an exchange of knowledge and provided support whenever possible. 

Basically, we came up with two different approaches in terms of coding: 
- migrating and enhancing an existing ROS package including ROS move base, 
- starting from scratch (without ROS move base) using existing packages if applicable.

A big hurdle for all of us was the lacking knowledge about ROS and its components. That is why we want to provide some help for the future teams (see [Helpful links for ROS](#ROS-Helpful)).

## Results
* [Research Results](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Research-Results)
* [Implemented Algorithms](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms)

## Miscellaneous
* [Helpful links for ROS](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/ROS-Helpful)