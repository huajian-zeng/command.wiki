# Prerequisites
Standard ROS setup. The link can be found [here](http://wiki.ros.org/noetic/Installation/Ubuntu) (currently we use ros-noetic)

# Building
1. Create a catkin workspace:
```
$ mkdir -p ~/ARENA2d_ws/src
$ cd ~/ARENA2d_ws/
```
2. Clone this repository in the src-folder of your catkin workspace and checkout the branch `arena-ros`.  
 
   Compile the code and add the workspace to the ROS environment with:
```
$ cd ~/ARENA2d_ws/src
$ git clone ... # this repository
$ cd arena2D
$ git checkout arena-ros 

you will see this:

Branch 'arena-ros' set up to track remote branch 'arena-ros' from 'origin'.
Switched to a new branch 'arena-ros'

$ cd ~/ARENA2d_ws
$ catkin_make -DUSE_ROS=ON
$ source devel/setup.bash
```

**TODO: -DUSE_ROS=ON whether outdated?**

3. Make sure rl_ros_agentsis included in the PYTHONPATH. Append following command to your `.bashrc`:
```
export PYTHONPATH= ${path_to_this_package} /rl_ros_agents: ${PYTHONPATH}
```