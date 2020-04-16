# Collvoid Algorithm for Multi-robot path planning and collision avoidance
Welcome to the multi-robots path planning with Collvoid Algorithm!

<!-- TOC START min:1 max:5 link:true asterisk:false update:true -->
- [Collvoid Algorithm for Multi-robot path planning and collision avoidance](#collvoid-algorithm-for-multi-robot-path-planning-and-collision-avoidance)
  - [Introduction](#introduction)
  - [Theoretical Principles](#theoretical-principles)
  - [Implementation](#implementation)
    - [Nodes and Topics](#nodes-and-topics)
  - [Settings/Params](#settingsparams)
  - [Execution](#execution)
  - [Foreign Movement](#foreign-movement)
  - [Benchmark Results](#benchmark-results)

  - [Settings](#settings)

- [Benchmark Results](#evaluation)
<!-- TOC END -->

## Introduction
...

## Theoretical Principles
...

## Implementation
The following Figure illustrates the node graph for two robots
(captured in RQT). Note that this graph was reduced to the benchmark
essential nodes and topics. (Here, the turtlebot model (tb3) is used.)

![alt text](res/imgs/graphs/node_graph.png "node_graph")

### Nodes and Topics
...

## Settings/Params
...

! Waypoint Threshold
end_procedure: `ìdle`



## Execution

First, make sure you are in the benchmark package.
The benchmark can be executed via:
```
bash ./scripts/benchmark.sh
```
The framework can be closed by typing:
```
bash ./scripts/kill.sh
```
This process can be highly accelerated by creating system keyboard shortcuts like:
```
gnome-terminal -- bash <FULL_PATH>/benchmark.sh
gnome-terminal -- bash <FULL_PATH>/kill.sh
```

## Foreign Movement
The benchmark is by definition intended to be used by foreign movement controllers, like
an MAPF algorithm based movement. This can be easily achieved by disabling the `DEFAULT_MOVEMENT`
flag in the [benchmark script](./scripts/benchmark.sh). If this flag is set to `False`, the entire
movement controller, used by default, will be disabled and a foreign node can handle all movement related
tasks freely. Note, that this also comprises the `start` [end procedure](#end-procedure) handling.

## Benchmark Results
* [TB3 World](doc/TB3_WORLD.md)
* [Maze World](doc/MAZE_WORLD.md)
* [Warehouse 1 World](doc/WAREHOUSE_1_WORLD.md)
* [Warehouse 2 World](doc/WAREHOUSE_2_WORLD.md)