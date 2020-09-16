Here you can find information on the algorithms implemented and evaluated.

### Overview of Algorithms

Select for further details:

| Name                                                                                                           | topology      | move_base | global planner   | local planner & collision avoidance                                                                                                                                                                                              |
| :------------------------------------------------------------------------------------------------------------- | ------------- | --------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Collvoid/DWA](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms:-Collvoid) | decentralised | yes       | Navfn (Dijkstra) | two implementations: <br> ***1. DWA planner*** augmented with additional collvoid scoring function using velocity obstacles (VOs),<br> ***2. Collvoid planner*** using VOs augmented with scoring functions for static obstacles |
| [Cocktailparty]()                                                                                             | decentralised | no        | /                | two implementations: <br> ***1. Bug2*** <br> ***2. TangentBug***                                                                                                                                                                                                                  |
| [??]()                                                                                                         | decentralised | no        | ?                | reactive with VOs ...?                                                                                                                                                                                                           |


### Overview of Results
The value provided here is the *average total waypoint time of one robot* (in minutes).
Select for further details:

| Name                                                                                                                             | Evaluation                                                                                                                                                                                                                          | TB3 World (5 robots)                | 2-Rooms World (4 robots)         |
| -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------- |
| [Collvoid/DWA](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms:-Collvoid#benchmark-results) | [this version](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/collvoid) according to [this README](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/collvoid/collvoid-melodic#execution-with-benchmark) | ***DWA***: 3,6 min <br> ***Collvoid***: 5,6 min | ***DWA***: 3,3 min <br> ***Collvoid***: 4,8 min |
| [Cocktailparty]()                                                                                                               |