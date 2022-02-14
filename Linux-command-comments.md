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
- `export PATH="$HOME/bin:$PATH"` 类似地，这句话将`$HOME/bin` 添加到`$PATH`(可执行文件的路径)上去

# other
- `pwd` Print Working Directory

# touch 
- `touch [filename]` 新建文件

# cd
- `cd -` 显示当前路径

# chmod (change mode)
https://www.runoob.com/linux/linux-comm-chmod.html

- `chmod +x [filename]`： 增加文件的executable权限

# terminal
- `ctrl + shift + T` 打开新的子terminal

# mkdir
- `mkdir [path/foldername]`
- `mkdir -p [path/foldername]`: `-p`确保如果没有这个文件夹存在就创建一个

# PATH
- `echo $PATH`: 打印一串路径，代表着如果我运行一个命令，系统会根据PATH查找是否存在可执行文件(文件名作为命令名) 使用

# change PATH(permenent)
```
vim ~/.bashrc
export PATH=$HOME/bin:$PATH ## 1. add in bottom; 2. can be changed with any other path
source ~/.bashrc
```

# Vim
- use `u` to withdraw