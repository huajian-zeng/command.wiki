
# linux
- `ctrl + L` 打开地址栏

## 修改sudo不需要密码
- `sudo visudo` 打开编辑 `/etc/sudoers`
- 在末尾添加，username为当前用户名 `username     ALL=(ALL) NOPASSWD:ALL`
- `sudo apt-get update` 测试

## 设置VM共享文件夹
- 先在Virtualbox中设置Share文件夹 Share
- 再在虚拟机中设置挂载
```
$ mkdir share_dir // 新建share_dir 文件夹
$ ls -ld share_dir // 确认成功
$ sudo mount -t vboxsf [folder A] [folder B] // 将本机的文件夹A 挂载到虚拟机的文件夹B上, 这里A是Share, B是share_dir
$ echo "It's a test" > share_dir/test.txt // test 
```


![Share2.jpg](https://s2.loli.net/2022/06/05/qEUyVpAB3Zc51sf.jpg)
# source
- `source filename`  

  使当前shell读入路径为filepath的shell文件并依次执行文件中的所有语句，通常用于重新执行刚修改的初始化文件
- `source ~/.bashrc`  
  
  `~/` 进入当前用户的主目录  
  `.bashrc` 进入bashrc文件 (.为隐藏文件)
  --> 使得当前shell写入bashrc文件  

- 修改bash `vim ~/.bashrc`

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
- `mkdir -p [path/foldername]`: `-p` 可以递归创建子文件夹

# PATH
- `echo $PATH`: 打印一串路径，代表着如果我运行一个命令，系统会根据PATH查找是否存在可执行文件(文件名作为命令名) 使用

# change PATH(permenent)
```
vim ~/.bashrc
export PATH=$HOME/bin:$PATH ## 1. add in bottom; 2. can be changed with any other path
source ~/.bashrc
```

# vim
- use `u` to withdraw

# command
- use `ctrl + shift + T` 打开新的子terminal 

# git

## git branch
- `git branch`: 列出本地存在的分支，并且在当前分支的前面用"*"标记
- `git branch branchName`: 创建新分支
- `git branch -d branchName`: 删除分支，如果未merge，那么会失败; 用`git branch -D dev`强制删除
- `git branch -r`: 查看远程版本库分支列表
- `git branch -a`: 查看所有分支列表，包括本地和远程
- `git branch -m oldName newName`: 重命名分支


## git checkout
- `git checkout branchName`: 切换到目标分支 e.g. `git checkout master`
- `git checkout -b branchName`: 创建新分支且切换到这个分支，等于`git branch branchName + git checkout branchName`
- `git checkout fileName`: 放弃单个文件的修改
- `git checkout .`: 放弃当前目录的修改

## git clone
- `git clone --depth=1 address`: 只clone最近一次commit的一个分支

# tmux
- `tmux`: 打开tmux窗口
- `tmux new -s <session-name>`: 新建会话
- `tmux detach`: 退出但是后台仍在运行
- `tmux ls`: 查看已有会话
- `tmux attach -t <session-name>`: 重新接入已存在的会话

## 使用`ctrl + b` 在会话内进行tmux操作
- `ctrl + b + d` 等于 `tmux detach`: 分离会话