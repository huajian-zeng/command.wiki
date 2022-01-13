总结自以下链接
- [马尔科夫决策过程](https://zhuanlan.zhihu.com/p/28084904)
- [从马尔可夫决策过程到深度强化学习](https://zhuanlan.zhihu.com/p/357750038)
- [CSDN - 深度学习和强化学习介绍](https://blog.csdn.net/kwame211/article/details/78720004?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-0.pc_relevant_paycolumn_v2&spm=1001.2101.3001.4242.1&utm_relevant_index=3)

Student's Markov Chain 是一个很好的举例

### 基本名词
- 状态 State S
- 行为 Action A
- 收益 Reward R
<sub></sub>

### 马尔可夫性 Markov Property
一个状态 S<sub>t</sub>如果已知下一个行为的所有信息，那么它的下一个状态S<sub>t+1</sub>只取决于上一个状态S<sub>t</sub>和行为A<sub>t</sub>, 而之前的所有信息都可以抛弃

### 目标
总是最大化奖励R

### 政策 Policy (π)
是状态 S 到 行为 A 的一个映射

### 衰减系数 Discount Factor: γ∈ [0, 1]
短期可获得收益对长期收益的权重

### 价值函数 Value Function (V)
定义了一个状态 S 基于当前政策 π 的一个值。
具体公式表示如下：  

![Snipaste_2022-01-13_23-40-05.jpg](https://s2.loli.net/2022/01/14/wcjxQu9EYaZUJ6r.jpg)

### Q Learning
对optimale policy我们可以用 **Q Learning** 实现  
![Snipaste_2022-01-13_23-51-12.jpg](https://s2.loli.net/2022/01/14/DrSfN3tEcqgiU84.jpg)

进而可以结合DL和RL成为Deep Q-Network




