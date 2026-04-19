# 项目主页构建

1. 在项目代码下
```
git checkout --orphan gh-pages
git rm -rf .
echo "Hello xxx Project Page" > index.html
git add .
git commit -m "Init project page"
git push origin gh-pages
```
```
点 Settings
左侧点 Pages
在 Build and deployment 中选择：
Source: Deploy from a branch
Branch: gh-pages
Folder: /（root）
```

# 检查cpu状态（批处理能力）
- `nproc` 核心数量
- `lscpu` cpu详情
- `cat /proc/loadavg` 查看平均负载。E.g. 4.78 5.17 4.57 2/3981 3012885 = 平均负载（前三列）正在运行进程数
只要平均负载小于核心数量即可

# Claude Code Workflow

[Claude Code: Best practices for agentic coding](https://www.anthropic.com/engineering/claude-code-best-practices)
[My Claude Code Workflow And Personal Tips](https://thegroundtruth.substack.com/p/my-claude-code-workflow-and-personal-tips)

0. **构建 docs/ROADMAP.md & tasks/**

这是和claude唯一交互的窗口,把需求解读后放入ROADMAP，在tasks中构建具体的子任务md

把这几句加入`ROADMAP.md`
```bash
See @docs/ROADMAP.md for current status and next steps.
Task-based development workflow with numbered tasks in `/tasks` directory.
For each point of tasks, you should add test and stop waiting for approval.
ultrathink before you start.
```
1. **Ask Claude to read relevant files, images, or URLs**

```bash
# general pointers or specific filenames
read the file that <target functionality> 
read <target file>
use subagents to verify details
```

2. **Ask Claude to make a plan for how to approach a specific problem**.

```bash
think / think hard / think harder / ultrathink
make a plan for how to approach <target problem>
create a document or a GitHub issue with its plan for potential reset to this spot
```

3. **Ask Claude to implement its solution in code**.

```bash
implement code. explicitly verify the reasonableness of its solution as it implements pieces of the solution.
```

4. **Ask Claude to commit the result and create a pull request**.
```bash
update any READMEs or changelogs with an explanation of what it just did.
```

# 好的commit习惯
| 类型       | 说明                                       | 示例                                     |
|------------|--------------------------------------------|------------------------------------------|
| `feat`     | 引入新功能                                 | `feat: add 6D rotation conversion`       |
| `fix`      | 修复 bug                                   | `fix: correct gradient clipping issue`   |
| `refactor` | 重构代码（不影响功能逻辑）                 | `refactor: simplify loss computation`    |
| `perf`     | 性能优化                                   | `perf: improve data loader speed`        |
| `style`    | 代码格式更改（不影响功能，例如空格、缩进） | `style: format code with black`          |
| `docs`     | 仅修改文档                                 | `docs: update usage section in README`   |
| `test`     | 添加或修改测试代码                         | `test: add unit test for rotation utils` |
| `chore`    | 杂项任务（构建过程、辅助工具等）           | `chore: update .gitignore rules`         |
| `build`    | 构建系统或依赖更改                         | `build: modify setup.py for pip install` |
| `ci`       | CI 配置或脚本更改                          | `ci: fix GitHub Actions Python version`  |
| `revert`   | 回退先前的提交                             | `revert: undo faulty matrix refactor`    |

# Slurm的使用

- [这里](https://github.com/zenghjian/slurm-tutorial)

- 查看完整任务名
`squeue -u zehu --format="%.18i %.30j %.8u %.2t %.10M %.6D %R"`
# Conda 安装

Anaconda:
```
wget https://repo.anaconda.com/archive/Anaconda3-2022.05-Linux-x86_64.sh // 下载包
bash Anaconda3-2022.05-Linux-x86_64.sh // 一路yes
// stable version
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
bash Anaconda3-2020.11-Linux-x86_64.sh
```
Miniconda:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh 
bash Miniconda3-latest-Linux-x86_64.sh
```
- `source ~/.bashrc` 一次source激活base环境
- `conda update -n base -c defaults conda` 升级conda
- `conda create -n your_env_name python=3.9` 创建虚拟环境，指定python等级 e.g. python为3.9
- `conda activate your_env_name ` 激活环境
- `conda deactivate your_env_name` 退出环境
- `conda remove -n your_env_name(虚拟环境名称) --all` 删除环境

## 环境内操作

```text
#查看安装了哪些包
conda list
 
#安装包
conda install package_name(包名)
conda install scrapy==1.3 # 安装指定版本的包
conda install -n 环境名 包名 # 在conda指定的某个环境中安装包
 
#查看当前存在哪些虚拟环境
conda env list 
#或 
conda info -e
#或
conda info --envs
 
#检查更新当前conda
conda update conda
 
#更新anaconda
conda update anaconda
 
#更新所有库
conda update --all
 
#更新python
conda update python

#取消自动启动base
conda config --set auto_activate_base false
```
# Cuda
# 检查cuda有效性
```bash
python -c "import sys, torch; 
print(f'Python: {sys.version.split()[0]}'); 
print(f'PyTorch: {torch.__version__}'); 
print(f'CUDA available: {torch.cuda.is_available()}'); 
print(f'CUDA version: {torch.version.cuda}'); 
print(f'Device count: {torch.cuda.device_count()}'); 
if torch.cuda.is_available():
    for i in range(torch.cuda.device_count()):
        p = torch.cuda.get_device_properties(i)
        print(f'Device {i}: {p.name}, Memory: {p.total_memory/1024**3:.2f} GB, Compute Capability: {p.major}.{p.minor}')"

```

# 5060TI及5090 安装

## 驱动安装
- [参考](https://www.bilibili.com/video/BV1x4VdzJEE1/?spm_id_from=333.1007.top_right_bar_window_history.content.click&vd_source=d66a0b3c5f7ea243d8840c88f2a6cbb3)
```bash
sudo ubuntu-drivers list --gpgpu
sudo apt install nvidia-driver-570-server-open
```
## 以conda为例，安装cuda和pytorch
```bash
conda install -c nvidia cuda=12.8 # 安装nvcc等必要东西 
pip3 install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128 # 安装适配torch 
  
```

# 3060
## 安装 [link](https://developer.nvidia.com/cuda-11.2.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=WSLUbuntu&target_version=20&target_type=runfilelocal)；3060不支持Cuda 11.2 以下版本，但11.6也不行
```
wget https://developer.download.nvidia.com/compute/cuda/11.2.0/local_installers/cuda_11.2.0_460.27.04_linux.run
sudo sh cuda_11.2.0_460.27.04_linux.run
```

## 针对RTX 3060 出错的有效解决办法: sm_86 is not compatible with the current PyTorch 

[有用的链接](https://discuss.pytorch.org/t/nvidia-geforce-rtx-3090-with-cuda-capability-sm-86-is-not-compatible-with-the-current-pytorch-installation/141940/17)  
- 原因: conda环境中安装的torch附带的cuda版本不对
- 测试: 
```python
python
import torch
torch.version.cuda
torch.cuda.get_arch_list()
```

- 解决办法:
 1. 如果使用`poetry`: 保证`pyproject.toml`里没有`torch`
 2. 清理torch： `pip uninstall torch`, 使用`pip list | grep torch` 和 `conda list | grep torch` 检查
 3. 使用wheel安装torch: `pip3 install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu113`
 4. 验证:
```python
python
import torch
torch.tensor([1.0, 2.0]).cuda()
# tensor([1., 2.], device='cuda:0')
```
# WSL

## In Powershell

- `wsl --list --verbose` 查看所有正在运行的WSL发行版
- `wsl --shutdown` 强制关闭WSL发行版
- `wsl --set-version <WSL名称> <版本号>` 切换WSL1 或者 2, e.g. `wsl --set-version Ubuntu-18.04 2`
- `wsl -t <WSL名称>` 退出WSL

## WSL控制工具: Lxrunoffline

- 操作见[链接](https://p3terx.com/archives/manage-wsl-with-lxrunoffline.html)
- 移除WSL: [链接](https://chatgpt.com/share/682088b0-e064-8009-842a-5f1a968a3bd0)

## 访问WSL的文件

- Windows下 打开我的电脑: `\\wsl$`

## 删除因从windows复制产生的`.Identifier`
- `find . -name "*:Zone.Identifier" -type f -delete`

# Windows Terminal

- `alt + shift + +` 左右分窗
- `ctrl + shift + w` 取消分窗
# linux

- `xmodmap -e "pointer = 1 25 3 4 5 6 7 2"` 关闭鼠标中键粘贴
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

# 下载及解压

- `wget -c <url>` 下载目标，-c表示如果终端可以恢复下载
- `tree -L 1` 查看目录结构  
- `tar -zxvf filename.tar.gz` 解压 tar.gz 文件
- `tar -czvf filename.tar.gz file1 file2 ...` 压缩 tar.gz 文件
- `tar -jxvf filename.tar.bz2` 解压 tar.bz2 文件
- `tar -xvf filename.tar` 解压 tar 文件


# 搜索 find

- `find / -name 'interfaces'`: 查找所有名为 interfaces的文件

# 查看空间 df & dh

- `df -h` 查看磁盘的剩余空间和每个根路径的分区大小
- `du -sh` 返回当前目录的大小
- `du -sh /home/huajianzeng/project/* | sort -h` 列出大目录
- `find /home/huajianzeng/project -type f -size +500M` 查找占据大空间的文件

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
# ls

- `ls -l | grep "^-" | wc -l` 检查当前路径下文件数目
- `find . -type f | wc -l` 包含子文件夹的文件数目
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
- `git checkout -- file` 取消所有文件的修改

## git stash
- `git stash save <message>`: 存储当前更新，message是可选的备注
- `git stash list`: 查看存储的更新
- `git stash apply[--index] [<stash>]`: 恢复最近的更新，但是不删除stash内容
    - `git stash apply stash@{$num}`
- `git stash pop [--index] [<stash>]`: 恢复最近的更新，并删除stash内容
    - `git stash pop stash@{$num}`
- `git stash drop [<stash>]`: 删除stash内容
    - `git stash drop stash@{$num}`
- `git stash clear`: 删除所有stash内容

## git reset

- `git log`: 查看最近版本，使用 q + enter退出
- `git reset --hard commit_id`: 回滚
- `git reset --hard HEAD^`: 回滚上个版本，同理 `HEAD^^` 是回滚上两个版本
- `git push origin`: 提交到远程分支

## git fetch/git merge 获取远程的更新

- `git remote add <shortname> <links of remote repository>`: 自己fork的远程仓库是origin。这一步是为了获得真正原始的仓库
e.g. `git remote add upstream https://github.com/ignc-research/arena2D.git`
- `git fetch <shortname>`e.g. `git fetch upsteam`: 获取远程仓库的branch  
将会看到
```
From git://github.com/octocat/Spoon-Knife.git
 * [new branch]      gh-pages   -> upstream/gh-pages
 * [new branch]      master     -> upstream/main
```
- `git merge upstream/main`： 将当前本地分支与远程仓库分支合并。对merge而言，是当前本地分支 **获取** 远程分支的内容
- `git pull upstream/main`: 如果知道目标分支，以上的`fetch`和`merge`操作等于`pull`

## git 获取 SHA 号

- `git rev-parse --short HEAD` 获取当前commit的SHA号
## interaction with remote branch
[Useful links](https://blog.csdn.net/astonishqft/article/details/83029490)

- `git branch -a`: 查看所有的远程分支
- `git checkout -b <本地分支名> <origin/远程分支名>`: 将远程分支拉取到本地
- `git branch -vv`: 查看本地分支以及追踪的远程分支
- `git push -u <远程主机名> <本地分支名>:<远程分支名>`: 将本地分支推送到远程分支  
example: `git push -u origin dev:integration`

## Create new remote branch
### Create from remote
`git checkout -b <new branch> origin/<new branch>` 

### Create from local
```
git checkout -b <new branch>  // 创建并切换到新分支
git push origin <new branch>:<new branch> //推送新分支到远程，远程没有的分支会自动创建
```

## git ssh

1. **检查是否已存在 SSH 密钥对**:
    ```bash
    ls -al ~/.ssh
    ```
    如果您看到 `id_rsa.pub` 和 `id_rsa` 这样的文件，则表示您已有一个 SSH 密钥对。

2. **生成新的 SSH 密钥对**:
    如果您还没有 SSH 密钥对或想要创建一个新的，运行：
    ```bash
    ssh-keygen -t rsa -b 4096 -C "zenghuajian97@gmail.com"
    ```
    按提示操作。当系统询问您保存密钥的位置时，可以按 Enter 使用默认位置，或指定其他位置。

3. **确保 ssh-agent 正在运行**:
    ```bash
    eval "$(ssh-agent -s)"
    ```

4. **添加私钥到 ssh-agent**:
    ```bash
    ssh-add ~/.ssh/id_rsa
    ```

5. **复制公钥内容**:
    可以使用以下命令将内容复制到剪贴板（需要有 `xclip`，如果没有可以使用 `apt-get install xclip` 安装）：
    ```bash
    xclip -sel clip < ~/.ssh/id_rsa.pub
    ```

    或者你可以手动打开并复制内容：
    ```bash
    cat ~/.ssh/id_rsa.pub
    ```

6. **将 SSH 公钥添加到 GitHub**:

    - 打开 GitHub 并登录到您的帐户。
    - 在页面右上角，点击您的头像，然后选择 “Settings”（设置）。
    - 在左侧边栏，点击 “SSH and GPG keys”（SSH 和 GPG 密钥）。
    - 点击右上角的 “New SSH key”（新建 SSH 密钥）按钮。
    - 在 “Title”（标题）字段中，为新密钥输入一个描述性名称。
    - 在 “Key”（密钥）字段中，粘贴复制的公钥内容。
    - 点击 “Add SSH key”（添加 SSH 密钥）按钮。

7. **测试连接**:
    ```bash
    ssh -T git@github.com
    ```
    如果看到 "You've successfully authenticated..." 或类似的消息，那么表示您已成功设置 SSH。

## git commit
- 使用`git config --global core.editor "code --wait"`设置在vscode中打开commit页面, `ctrl+S`保存
- `git commit`
- `git commit -m "message"` 简短备注
- `git commit --amend` 修改
# tmux
[Links](https://www.ruanyifeng.com/blog/2019/10/tmux.html)
- `tmux`: 打开tmux窗口
- `tmux new -s <session-name>`: 新建会话
- `tmux detach`: 退出但是后台仍在运行
- `tmux ls`: 查看已有会话
- `tmux attach -t <session-name>`: 重新接入已存在的会话

## 使用`ctrl + b` 在会话内进行tmux操作

- `ctrl + b + d` 等于 `tmux detach`: 分离会话(注意是先按ctrl+b, 松开后再按d)
- `Ctrl + b + %` 划分左右网格
- `Ctrl + b + "` 划分上下网格
- `Ctrl + b + 方向键` 切换网格
- `Ctrl + b + x` 关闭当前网格
- `Ctrl + b + z` 最大化当前网格，再用一次会变回原来的网格
- `Ctrl + b + :` 进入命令行模式 + `set -g mouse on` 设置滚轮

# rm
## rm  test.txt 
rm：是否删除 一般文件 "test.txt"? y  
## rm  homework  
rm: 无法删除目录"homework": 是一个目录  
## rm  -r  homework  
rm：是否删除 目录 "homework"? y 

# tee

- `something | tee <logpath>` 将命令行输出写入指定位置

# ssh

- ssh 访问: `ssh -Y -p <Port> username@hostname`
- ssh 远程文件传本地(在本地上): `scp -P <Port> username@hostname:/path/to/remote/file /path/to/local/file`
- ssh 远程文件夹传本地(在本地上): `scp -P <Port> -r username@hostname:/path/to/remote/file /path/to/local/file`
- ssh 本地文件到远程(在本地上): `scp -P <Port> -r /path/to/local/file username@hostname:/path/to/remote/file`
- ssh 本地文件到远程(macOS): `rsync -avz /path/to/local/file username@hostname:/path/to/remote/file`
- use `-v` to debug 
- ssh 端口转发: `ssh -N -f -L localhost:6006:localhost:8008 huajian.zeng@10.3.14.20` 第一个是本地的端口，第二个是server的端口，最后是server的ip
- `ssh-copy-id <server name>` 将公钥复制到服务器上以避免输密码 
- ssh 远程可视化(linux - linux): `ssh -X user@server_name`
# watch

- 监控窗口例如 `nvidia-smi`: `watch -n 0.1 nvidia-smi`

# tensorboard

- 打开tensorboard，指定logdir & port: `tensorboard --logdir=runs --port=6006`
- 在tensorboard中可视化多个日志文件: `tensorboard --logdir_spec=name1:path_to_logs1,name2:path_to_logs2,...`

# ncdu
- `ncdu`: 文件管理系统，查看存储空间，使用 `d` 快速清理空间

# linux matlab
- Ubuntu 本地 matlab + vscode 教学 ([Links](https://muzing.top/posts/52276c1/))
- Ubuntu 中分辨率过小问题
```
s = settings;s.matlab.desktop.DisplayScaleFactor;
s.matlab.desktop.DisplayScaleFactor.PersonalValue = 1.7
```
- `matlab -nodesktop -nosplash -r <matlabfile>`: 在linux中运行matlab脚本


# Ubuntu Files system configuration

- `sudo fdisk -l`: 查看磁盘分区
- `df -h`: 查看磁盘使用情况
- `lsblk`: 查看磁盘挂载情况
- `sudo blkid`: 查看磁盘UUID
- `sudo mount /dev/sdb1 /mnt`: 挂载磁盘
- `sudo umount /mnt`: 卸载磁盘
- `sudo vim /etc/fstab`: 配置开机自动挂载

- 使用APP查看:
    - `sudo gparted`: 图形化查看磁盘分区 ([Links](https://blog.csdn.net/thy0000/article/details/122882955))

# Bluetooth keyboard
```bash
bluetoothctl
devices # copy devices IP

pair <IP>
```


# PDB

- 基本使用: `pdb.set_trace()`  
n (next) —— 执行下一行代码  
s (step) —— 进入函数内部  
c (continue) —— 继续执行到下一个断点  
q (quit) —— 退出调试器  
p 变量名 —— 打印变量值  
locals() / globals() —— 查看局部/全局变量  

- 打印shape  
`pp {k: v.shape for k, v in locals().items() if hasattr(v, "shape")}`

- 打印字典内的shape
`{k: v.shape if hasattr(v, 'shape') else type(v) for k, v in batch.items()}`
# gdown: 从google drive下载文件

- `pip install gdown`

- 下载文件: `gdown <file_id>`

- 下载文件夹: `gdown --folder --id <folder_id>`


# venv

- 创建环境: `python -m venv <env_name>`
- 激活环境: `source <env_name>/bin/activate`

# newgrp

- 获得admin权限后更新 `newgrp sudo`

# xset
- 远程连接（例如anydesk）关闭显示器 `xset dpms force off`


# AWS s3

- `aws configure                      # 或设置 AWS_* 环境变量`
- `mkdir -p ~/mnt/`
- `mount-s3 mbzuai-chicago/huajianzeng ~/mnt/`
## 卸载
- `umount ~/mnt/my-bucket`

- example
`mount-s3 chicago-mbzuai ~/mnt \
  --read-write \
  --user-id 1013 --group-id 1013 \
  --allow-other`
