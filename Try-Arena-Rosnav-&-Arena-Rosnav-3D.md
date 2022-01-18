# Arena-Rosnav (DRL)

- use [StableBaselines3](https://stable-baselines3.readthedocs.io/en/master/index.html) as Deep Reinforcement Learning method  
[Introduction](https://zhuanlan.zhihu.com/p/406517851)

- there are already [Evaluation](https://github.com/ignc-research/arena-rosnav/blob/local_planner_subgoalmode/docs/Evaluations.md) and [Qualitative](https://github.com/ignc-research/arena-rosnav/blob/local_planner_subgoalmode/arena_navigation/arena_local_planner/evaluation/readme.md)


***
# Arena-Rosnav 3D (DRL)

- if I use linux mint, `sudo apt upodate` failed  
[Possible solution](https://codenie.github.io/post/linux-mint-20-an-zhuang-ros-jiao-cheng/)  
- The Agent Training of 2D & 3D are identical.  
- 

***

# Related Article

- [Towards Deployment of Deep-Reinforcement-Learning-Based Obstacle Avoidance into Conventional Autonomous Navigation Systems](https://arxiv.org/abs/2104.03616)

1. 使用 A* 作为全局规划器, DRL作为局部规划器

2. Deep-Reinforcement-Learning-based Local Navigation
- 定义了一个 partially observable Markov decision problem (POMDP)
- 定义了一个 Reward System
- 定义了 Neural Network Architecture and Agent Design ，输入是机器人的扫描

About A*
![1.png](https://s2.loli.net/2022/01/19/cxOykmnNEaVj9sZ.png)

About local search
![2.png](https://s2.loli.net/2022/01/19/q5Z4m8Y9tTe7EaV.png)

