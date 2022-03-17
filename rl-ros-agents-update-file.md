# Prerequisites
   - Standard ROS setup. The link can be found [here](http://wiki.ros.org/noetic/Installation/Ubuntu) (currently we use ubuntu 20.04 and ros-noetic).
   - Python3 and dependencies. its recommended to use conda to install necessary packages listed in the `envoronment.yml`.  
    ```
    $ conda env create -f environment.yml
    ```  
  (about how to install conda: [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html))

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



3. Make sure rl_ros_agents and further dependences is included in the PYTHONPATH.
    ```
    $ vim ~/.bashrc
    $ export PYTHONPATH=~/ARENA2d_ws/src/arena2D/rl-ros-agents:${PYTHONPATH} # copy this in the bottom, then use wq! to quit
    $ source ~/.bashrc
    ```
    You can check if your pythonpath is correct by using `echo $PYTHONPATH`.
# Training

1. open a terminal and run the simulator:  
    ```
    $ cd ~/ARENA2d_ws
    $ source devel/setup.bash
    $ roslaunch arena2d arena_sim_video_off.launch
    OR
    $ roslaunch arena2d arena_sim_video_on.launch 
    ```
    Turning the Video on or off have no significant difference in the training speed.

2. open a new terminal and run the training script:
    ```
    $ cd ~/ARENA2d_ws
    $ source devel/setup.bash
    $ cd ~/ARENA2d_ws/src/arena2D/rl-ros-agents
    $ conda activate arena2d
    $ python scripts/training/train_a3c.py
    ```

3. open a new termial and visualize robot position & laserscan:
    ```
    $ cd ~/ARENA2d_ws
    $ source devel/setup.bash
    $ cd ~/ARENA2d_ws/src/arena2D/rl-ros-agents
    $ python scripts/rviz_visualize_helper.py
    ```

4. open the rviz and start it with a config file
    ```
    $ rviz -d launch/rviz_arena_config.rviz
    ```