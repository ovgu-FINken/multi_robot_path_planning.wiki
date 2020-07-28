Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Implementation](#implementation)
  - [Parameters](#parameters)
  - [Introspection into move_base](#introspection-into-move_base)
<!-- TOC END -->


## Implementation
  ### Parameters
  All parameters used can be found in `collvoid-melodic/collvoid_turtlebot/params_collvoid_planner` and `collvoid-melodic/collvoid_local_planner/cfg`.
  
  The **move_base parameters** are based on the ones provided in the [turtlebot3_navigation package](https://github.com/ROBOTIS-GIT/turtlebot3/tree/master/turtlebot3_navigation/param), some values are modified, though.
  For costmap parameters of each layer please refer to the according links in [this](https://answers.ros.org/question/279148/costmap-parameters-navigation-stack/) forum entry. 
  Some of the params local and global costmap have in common, others are defined separately.

  Additional params for **CollvoidLocalPlanner** (For description see [config file](https://github.com/ovgu-FINken/multi_robot_path_planning/tree/collvoid/collvoid-melodic/collvoid_local_planner/cfg)):
  * *use_obstacles* -- boolean
  * *use_dwa_scoring* -- boolean
  * *time_to_holo* -- float
  * *min_error_holo* -- float
  * *max_error_holo* -- float
  * *left_pref* -- float
  * *type_vo* --integer (HRVO = 0, RVO = 1, VO = 2)
  * *orca* -- boolean: uses orca if true, else VO
  * *clearpath* -- boolean: uses clearpath if true, else sampling
  * *num_samples*  -- int: number of samples
  * *new_sampling*  -- boolean
  * *use_truncation*  -- boolean: by how much the VOs get truncated

  For the **me_publisher** further params are set:
  * *global_frame_id* -- string (tf frame): name of tf frame that is root
  * *max_dist_vo* -- float: scaling collvoid_scoring_function
  * *trunc_time* -- float (0-100): how much the HRVO gets truncated
  * *use_truncation* -- boolean: truncate HRVO, else not
  * *use_polygon_footprint* -- boolean: use footprint, else radius
  * *holo_robot* -- boolean: robot is holonomic, else is non-holonomic
  * *controlled* -- boolean me_publisher is controlled by position_share_controller node, else not
  * *eps* -- float: localization error (epsilon)
  * *publish_me_frequency* -- float: how often the information about each robot is published


  ### Introspection into move_base 
  Since the Collvoid algorithm is based on VOs and, thus, designed to avoid collisions with other robots, its major issue is the *lack of handling static and temporary obstacles* of the environment. 
  So, the **CollvoidLocalPlanner** first calculates the optimal velocities with a rank using ClearPath algorithm. 
  Then, the Monte Carlo sampling creates further velocities close to the optimal ones. If the sample falls within any VO, it is discarded. Subsequently, all of them get evaluated by their distances from the preferred velocity. Additionally, they are scored similarly to the DWALocalPlanner to also incorporate static obstacles.
