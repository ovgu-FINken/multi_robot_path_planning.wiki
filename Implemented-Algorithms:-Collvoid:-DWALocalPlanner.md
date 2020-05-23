Welcome to multi-robot path planning and collision avoidance with the Collvoid algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Implementation](#implementation)
  - [Integration with ROS nav stack](#integration-with-ros-nav-stack)
  - [Changes to the Original](#changes-to-the-original)
  - [Packages](#packages)
  - [Parameters](#parameters)
  - [Nodes and ...](#nodes-and)
    - [... Namespaces](#namespaces)
    - [... Transformations](#transformations)
    - [... Topics](#topics)
  - [Introspection into move_base](#introspection-into-movebase)
<!-- TOC END -->


## Implementation
  ### Integration with ROS [nav stack](https://wiki.ros.org/navigation)
  Since the Collvoid algorithm is designed to avoid collisions with other robots, its major issue is the lack of handling static and temporary obstacles of the environment.
  That is why, it is integrated into the ROS [move_base](https://wiki.ros.org/move_base).
  Here, the following planners were used:
  * *local planner*: [collvoid adapted DWA planner] () - [Original DWA](https://wiki.ros.org/dwa_local_planner) augmented with collvoid scoring function ,
  * *global planner*: [Navfn](https://wiki.ros.org/navfn).

  By integrating it into the nav stack, the map representation is already incorporated ([costmap_2d](https://wiki.ros.org/costmap_2d)). 
  An image of the world serves as the basis of the static layer, whereas the obstacle layer is created by using laser scanner information.
  This includes static as well as dynamic obstacles.

  Localization is done via [AMCL](https://wiki.ros.org/amcl).

  Select one of the planners for further details on the implementation:
  * [DWALocalPlanner](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms:-Collvoid:-DWALocalPlanner)
  * [CollvoidLocalPlanner](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/Implemented-Algorithms:-Collvoid:-CollvoidLocalPlanner)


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

  In the original code, there were two planner plugins implemented. The one augmenting the DWALocalPlanner and one self-written planner called CollvoidLocalPlanner. 
  The main difference is: The DWA planner samples *several* velocities and scores them afterwards based on predefined criteria, while the CollvoidLocalPlanner directly calculates *one* velocity only (based on the spatial information of the neighbors).

  ### Packages
  ***Note**: As mentioned before, the original ROS package was used for different publications in research which is why the code includes different algorithms and further experimental parts (e.g. for human tracking). Thus, there is still some legacy code left that could not be cleaned entirely. The following sections help understanding what is important for this very project.*

  * **collvoid_amcl**: is the original amcl package modified such that weighted particle clouds are published (for the purpose of calculating the robots' footprint)
  * **collvoid_benchmark**: contains the *goal_controller* linking the benchmark with the collvoid program
  * *collvoid_controller*: contains the *position_share_controller* publishing to the stationary_robots topic and clearing_scan topic  
  * **collvoid_dwa_local_planner**: is the original dwa planner package modified such that collvoid costs are considered, too (see collvoid_scoring_function)
  * **collvoid_local_planner**: contains the algorithms for VO calculation and the *collvoid_scoring_function* determining the collvoid_costs
  * **collvoid_msgs**: contains special message formats, e.g. PoseTwistWithCovariance for inter-robot data exchange
  * **collvoid_srvs**: declares special services called getMe, getNeighbors (and getObstacles) to get the position, speed etc. of the robot itself and all neighbors
  * **collvoid_turtlebot**: contains all script, param, and launch files 
  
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


  ### Nodes and ...
  #### ... Namespaces
  For a multi-robot scenarios, it is necessary to have common and individual nodes, topics and tf-frames. 
  To create individual nodes, namespaces are used. 
  Here, *one namespace* belongs to *one robot* using the naming convention of "tb3_x/..." where x = 0,1,2,... .

  #### ... Transformations
  - *initial_pose_publisher*: publishes tf-frames and transformation belonging to one robot ("tb3_x/base_footprint" etc.)
  - *gazebo*: publishes transformation between robot's footprint ("tb3_x/base_footprint") and the odometry frame ("tb3_x/odom") 
  - *amcl*: publishes transformation between common frame "map" (without namespace) and "tb3_x/odom"

  --> [tf-tree for 4 robots](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/collvoid_res/frames.png)

  #### ... Topics
  Common nodes:
  - **map_server**: publishes the map of the world, the robots are moving in 
  - when running the benchmark, **goal_controller**: transforms received waypoints (message type: Point) into goals (message type: PoseStamped) and sends them to the move_base (via service API), initializes end_procedure \
  *(corresponds to the movement_controller in the benchmark when enabling the default_movement)*
  
  Every robot has the same nodes and topics:
  - **amcl**: for localizing the robot within the map based on odometry data (which is published by gazebo)
  - **me_publisher**: publishes footprint, position and velocity information to common topic "/position_share", and provides service "getMe"
  - **position_share_controller**: subscribes to "/position_share" and provides service "getNeighbors"
  - **move_base**: calculates and publishes the resulting velocity (translation, rotation) to topic "/tb3_x/cmd_vel" (which is subscribed by gazebo), *further details below*

  --> [nodegraph for 4 robots](https://github.com/ovgu-FINken/multi_robot_path_planning/wiki/collvoid_res/rosgraph.png)


  ### Introspection into move_base 
  The DWA planner samples trajectories. 
  Those trajectories are scored based on a set of weighted cost functions each focussing on a certain criteria (e.g. if the trajectory leads into obstacles).
  In case the results are not negative, they are summed up and the trajectory with the best score (lowest cost) is chosen for the local plan. Else, the trajectory is discarded.
  
  In order to combine the DWA local planner with the collvoid approach, an additional cost function was introduced (collvoid_scoring_function) implementing the VO calculation and selection of velocity.
  Each cost function has a prepare and a scoring part. In the preparation of collvoid_scoring_function the VOs are calculated based on the retrieved information on all neighbors. 
  In the scoring part, the trajectory is simplified down to one velocity vector that, at last, is checked to see if it lies in a VO.
  The resulting collvoid_costs are weighted, i.e. multiplied by the collvoid_scale, and added up together with the remaining costs to the total sum of this trajectory.

  Unanswered question: How is the optimal velocity considered in the dwa approach???

  [[/collvoid_res/Screenshot from 2020-04-18 22-41-23.png]]

  [[/collvoid_res/Screenshot from 2020-04-18 22-41-53.png]]
