# Source
总是先 `source /opt/ros/noetic/setup.bash`

# ROS Filesystem
## rospack
### find
- `rospack find [package_name]` 查找package位置

### depends
- `rospack depends1 beginner_tutorials` 查找beginner_tutorials的一级依赖
- `rospack depends beginner_tutorials` 查找beginner_tutorials的所有依赖(包括间接依赖)
## roscd 
- `roscd [locationname[/subdir]]` cd到指定位置
- `roscd log` 查看日志

## rosls
- `rosls [locationname[/subdir]]` 直接软件包位置ls

# Catkin
## 创建catkin软件包 
`catkin_create_pkg <package_name> [depend1] [depend2] [depend3]`
## 构建catkin工作区并使配置生效
```
cd ~/catkin_ws
catkin_make
. ~/catkin_ws/devel/setup.bash # 每次构建都需要source一下`setup.bash`
```

# ROS Node
考虑 ***Publish-Subscribe Model***, Node是整个操作流程中的一个节点  

## roscore 
- `roscore` - 开始ros的第一步
## rosnode 
- `rosnode list` - 查找节点列表  
  产生`/rosout`，用于收集和记录节点的调试输出，所以它总是在运行的
- `rosnode info /rosout` 查看节点详细信息
- `rosnode cleanup` 清理节点列表
## rosrun
- `rosrun [package_name] [node_name]` 运行给定的软件包中的节点
- `rosrun turtlesim turtlesim_node __name:=my_turtle` 可重命名