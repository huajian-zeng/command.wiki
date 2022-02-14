relative page:
http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29
http://wiki.ros.org/cn/ROS/Tutorials/WritingPublisherSubscriber%28python%29

# Prerequisite
- Before run the `.py` file, please make sure `CMakeLists.txt` of your package have this part and include your `.py` file:  
  **example of scripts/talker.py**

```
catkin_install_python(PROGRAMS scripts/talker.py
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)
``` 
- After adding a `.py` file, use `chmod +x [filename]` to give execute permission

# Code
- Either publisher, subscriber or service_server (client don't), we need use `rospy.init_node("string") declare our node


## Service
- Define `.srv`, declare request and response
- Compile service file to generate `.py` or `.cpp` source code -- see [beginner 1](https://github.com/Jianjian-18/Jianjian-18.github.io/wiki/ROS-Beginner-Level---1) **msg & srv** part] or directly [here](http://wiki.ros.org/cn/ROS/Tutorials/CreatingMsgAndSrv)


# rosbag

## rosbag method
- `rosbag record` 记录打包

  - `rosbag record -a` 打包所有的topic到一个`.bag`文件中
  - `rosbag recode -O subset [topic1] [topic2]...` 将数据记录到`subset.bag`文件中，且只记录指定的topics

- `rosbag info [bagfile]` 查看bag存了什么types和topics
- `rosbag play [bagfile]` 回放

## read information from bag  
http://wiki.ros.org/cn/ROS/Tutorials/reading%20msgs%20from%20a%20bag%20file
- use this [ros_readbagfile.py](https://github.com/ElectricRCAircraftGuy/eRCaGuy_dotfiles/blob/master/useful_scripts/ros_readbagfile.py) then `ros_readbagfile <mybagfile.bag> [topic1] [topic2] [topic3] [...]`

# `roswtf` 随时运行错误检查

***

# rosdep
- `rosdep install [package]`  
注: 在noetic版本中rosdep找不到
- `rosdep install --from-paths src --ignore-src -r -y` 在catkin workspace 使用这条命令安装所有缺少的dependences

# roslaunch+ 
- 将来使用roslaunch一个`.launch`文件使得在不同的平台上可复用  
  注释: 比较复杂，如需要则参考[这里](http://wiki.ros.org/cn/ROS/Tutorials/Roslaunch%20tips%20for%20larger%20projects)

# rospy

## parameters
- `rospy.get_param(param_name)`
- `rospy.get_param(param_name)`