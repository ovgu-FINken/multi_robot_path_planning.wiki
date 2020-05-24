Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Implementation](#implementation)
  - [Changes to the Original](#changes-to-the-original)
  - [Parameters](#parameters)
  - [Introspection into move_base](#introspection-into-move_base)
<!-- TOC END -->


## Implementation
  ### Changes to the Original
  The original ROS package [multi_robot_collision_avoidance](http://wiki.ros.org/multi_robot_collision_avoidance) is implemented with the ROS distribution *Indigo*, mainly written in C++.
  In order to use it for this project, the code was **migrated to the ROS distribution *Melodic***. 
  Mainly, this included replacing deprecated methods, packages and libraries (e.g. tf to tf2, amcl and dwa code of melodic distro) as well as adjusting build files.\
  At this point, already some of the original **components were discarded** because they were not necessary for the project's purpose (e.g. experiments), 
  or their features were already covered in another package (e.g. Gazebo simulation instead of Stage, recovery behavior).
  After the code has been successfully compiled, a bunch of adaptions were necessary to run the code eventually (e.g. launch and shell scripts, topic names, parameters, tf-tree).
  
  ***Useful hint**: If `catkin build` doesn't work, use `catkin_make_isolated` instead. When the code successfully compiles that way, delete the "devel" folder and compile again with `catkin build`.*
  
  Moreover, the original **map layers were modified** such that a static layer is created, and laser scanner data is used to add obstacle information in the map. 
  The map layer called "stationary_robots" on the other hand was removed (commented out) because its purpose is not needed in our project's scenario. 
  If you wish to use it, please remove the comment signs in `costmap_common_params.yaml` and add the layer to the recovery behaviors in `move_base_params.yaml`. 
  
  *(More on stationary robots layer: The original purpose was to overcome the detection problem in a multi-robot scenario where all robots have the same hight (homogeneous). 
  Basically, they can only detect the others laser scanner which is significantly smaller than the robot in most cases. 
  That's why, each robot's footprint (determined based on the AMCL point cloud) is written into in the costmap as an obstacle. 
  Assuming such a scenario where robots cannot detect each other, and using VOs for collision avoidance, especially marking robots that are standing still (stationary) is important.
  They don't create a VO which would eventually lead to a collision without the extra map layer.
  Anyways, this is not the case in this project: The laser scanner of the turtlebot3s are insignificantly smaller thant the robots footprint, so that, with the inflation layer, the robot is well represented in the map.
  The determined footprint is still used for calculating the velocity obstacles.)*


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
  TODO 
  The DWA planner samples trajectories. 
  Those trajectories are scored based on a set of weighted cost functions each focussing on a certain criteria (e.g. if the trajectory leads into obstacles).
  In case the results are not negative, they are summed up and the trajectory with the best score (lowest cost) is chosen for the local plan. Else, the trajectory is discarded.
  
  In order to combine the DWA local planner with the collvoid approach, an additional cost function was introduced (collvoid_scoring_function) implementing the VO calculation and selection of velocity.
  Each cost function has a prepare and a scoring part. In the preparation of collvoid_scoring_function the VOs are calculated based on the retrieved information on all neighbors. 
  In the scoring part, the trajectory is simplified down to one velocity vector that, at last, is checked to see if it lies in a VO.
  The resulting collvoid_costs are weighted, i.e. multiplied by the collvoid_scale, and added up together with the remaining costs to the total sum of this trajectory.


  [[/collvoid_res/Screenshot from 2020-04-18 22-41-23.png]]

  [[/collvoid_res/Screenshot from 2020-04-18 22-41-53.png]]
