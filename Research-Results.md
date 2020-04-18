## Multi-agent pathfinding (MAPF)


#### Perfect Introduction to MAPF
* [Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks](https://arxiv.org/abs/1906.08291)
* [AI Buzzwords Explained: Multi-Agent Path Finding (MAPF)](https://sigai.acm.org/static/aimatters/3-3/AIMatters-3-3-05-Ma.pdf)
* [Multi-Agent Path Finding – An Overview](https://link.springer.com/chapter/10.1007%2F978-3-030-33274-7_6)

#### First address for a *thorough* research 
* [MAPF.info](http://mapf.info/index.php/Main/Publications)

#### Mindmap on Centralised algorithms
[[/images/MAPF-algorithms.png]]

*source: [Multi-Agent Path Finding – An Overview, by Roni Stern, 14 October 2019](https://link.springer.com/chapter/10.1007%2F978-3-030-33274-7_6)*

#### Mindmap on Decentralized algorithms
* [Mindmap](https://github.com/ovgu-FINken/multi_robot_path_planning/files/4050775/MAPF_Decentralized.pdf)
* [Additions](https://github.com/ovgu-FINken/multi_robot_path_planning/files/4050777/Summary_Distributed_Algorithms.pdf)

#### Neural Network Approach:
* [Graph Neural Networks for Decentralized Multi-Robot Path Planning](https://arxiv.org/abs/1912.06095)

#### Auction-Based Approach:
* [SPARCAS: A Decentralized, Truthful Multi-Agent Collision-free Path Finding Mechanism](https://arxiv.org/abs/1909.08290v1)


## Multi-*robot* pathfinding 
The biggest difference between multi-agent and multi-robot pathfinding is the neglection or rather consideration of the following real-world issues:
- Kinematic constraints (like differential drive)
- Continuity of time
- Continuity of space
- Localisation error 
- Execution error (robustness)

### Paper
The following papers address one or more of these issues:
- [Generalizations of Multi-Agent Path Finding to Real-World Scenarios](https://arxiv.org/abs/1702.05515)

#### Robustness:
* [Multi-Agent Path Finding with Delay Probabilities](https://arxiv.org/abs/1612.05309)
* [Probabilistic Robust Multi-Agent Path Finding](http://idm-lab.org/bib/abstracts/papers/icaps20b.pdf)

#### Considering kinematic constraints:
* [Multi-Agent Path Finding with Kinematic Constraints for Robotic Mobile Fulfillment Systems](https://arxiv.org/pdf/1706.09347.pdf)
* [Summary: Multi-Agent Path Finding with Kinematic Constraints (MAPF-POST)](https://www.ijcai.org/proceedings/2017/0684.pdf)
* [Lifelong Path Planning with Kinematic Constraints for Multi-Agent Pickup and Delivery](https://arxiv.org/abs/1812.06355)

#### MAPF with real robots:
* http://svancara.net/files/iberamia2018.pdf
 
#### Using Highways:
* [Bounded Suboptimal Multi-AgentPath Finding Using Highways](https://www.ijcai.org/Proceedings/16/Papers/563.pdf)

### ROS packages
- [multi_robot_collision_avoidance](http://wiki.ros.org/multi_robot_collision_avoidance) --> used in [Collvoid (melodic distro)](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms:-Collvoid)
- [tuw_multi_robot](https://wiki.ros.org/tuw_multi_robot)

## Methods of Map Representation
* [Voronoi_Graph_ROS.pdf](https://github.com/ovgu-FINken/multi_robot_path_planning/files/4050788/Voronoi_Graph_ROS.pdf)
* [Capturing_connectivity_Cfree_graph.pdf](https://github.com/ovgu-FINken/multi_robot_path_planning/files/4050789/Capturing_connectivity_Cfree_graph.pdf)


## Benchmark Papers
* [Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks](https://arxiv.org/abs/1906.08291)
* [Benchmarks for Grid-Based Pathfinding](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.592.5918&rep=rep1&type=pdf)
