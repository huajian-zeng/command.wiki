# source
- `source filename`  

  使当前shell读入路径为filepath的shell文件并依次执行文件中的所有语句，通常用于重新执行刚修改的初始化文件
- `source ~/.bashrc`  
  
  `~/` 进入当前用户的主目录  
  `.bashrc` 进入bashrc文件 (.为隐藏文件)
  --> 使得当前shell写入bashrc文件
# echo
- `echo "string" >> ~/.bashrc`  

- `echo "string"`: 在屏幕上显示字符串  
- `echo "string" >` : 将字符串添加到指定文件(覆盖原文件)/或创建文件(如果不存在)
- `echo "string" >>`: 将字符串添加到指定文件

# export 
- `export ROS_PACKAGE_PATH=/home/user/ros/ros-pkg:/another/path`: 定义环境变量, 并用`=`赋值
# Other
- `pwd` Print Working Director

# touch 
- `touch [filename]` 新建文件

# cd
- `cd -` 显示当前路径