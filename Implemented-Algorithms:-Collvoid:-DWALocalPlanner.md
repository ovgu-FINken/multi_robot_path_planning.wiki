Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Implementation](#implementation)
  - [Parameters](#parameters)
  - [Introspection into move_base](#introspection-into-move_base)
<!-- TOC END -->


## Implementation
  ### Parameters
  All parameters used can be found in `collvoid-melodic/collvoid_turtlebot/params/`.
  
  The **move_base parameters** are based on the ones provided in the [turtlebot3_navigation package](https://github.com/ROBOTIS-GIT/turtlebot3/tree/master/turtlebot3_navigation/param), some values are modified, though.
  For costmap parameters of each layer please refer to the according links in [this](https://answers.ros.org/question/279148/costmap-parameters-navigation-stack/) forum entry. 
  Some of the params local and global costmap have in common, others are defined separately.\
  A special collvoid parameter used in DWA planner:
  * *collvoid_scale* -- float(0-24): The weight for the collvoid part of the cost function
  
  For **collvoid_scoring_function** and **me_publisher** have the following params in common: 
  * *global_frame_id* -- string (tf frame): name of tf frame that is root
  * *max_dist_vo* -- float: scaling collvoid_scoring_function
  * *trunc_time* -- float (0-100): how much the HRVO gets truncated
  * *use_truncation* -- boolean: truncate HRVO, else not
  * *use_polygon_footprint* -- boolean: use footprint, else radius

  For the **me_publisher** further params are set:
  * holo_robot -- boolean: robot is holonomic, else is non-holonomic
  * controlled -- boolean me_publisher is controlled by position_share_controller node, else not
  * eps -- float: localization error (epsilon)
  * publish_me_frequency -- float: how often the information about each robot is published

  ### Introspection into move_base 
  The DWA planner samples trajectories. 
  Those trajectories are scored based on a set of weighted cost functions each focussing on a certain criteria (e.g. if the trajectory leads into obstacles).
  In case the results are not negative, they are summed up and the trajectory with the best score (lowest cost) is chosen for the local plan. Else, the trajectory is discarded.
  
  In order to combine the DWA local planner with the collvoid approach, an additional cost function was introduced (*collvoid_scoring_function*) implementing the VO calculation and selection of velocity.
  Each cost function has a prepare and a scoring part. In the preparation of collvoid_scoring_function the VOs are calculated based on the retrieved information on all neighbors. 
  In the scoring part, the trajectory is simplified down to one velocity vector that, at last, is checked to see if it lies in a VO and how far it is placed from the preferred velocity.
  The resulting collvoid_costs are weighted, i.e. multiplied by the collvoid_scale, and added up together with the remaining costs to the total sum of this trajectory.


  <img src="https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/collvoid_res/Screenshot from 2020-04-18 22-41-23.png" width="500"/>
  <img src="https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/collvoid_res/Screenshot from 2020-04-18 22-41-53.png" width="500"/>