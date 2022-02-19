

[articale links](https://ieeexplore.ieee.org/document/9143579)

## The main problem(s) that the authors are addressing - 要解决的主要问题

- 证明在5G cellular network中，使用新功能例如NWDAF + ML 数据分析方法可以提高5G网络的性能

- 使用NWDAF 进行 prediction,证明NWDAF在5G网络中的必要性

```
- major problems:
1. Network Load Performance Prediction  网络负载性能预测 -- 使用时间序列分析  -- linear regression, LSTM, and RNN models

2. Anomaly Detection 异常检测  -- 基于状态的基于树的模型进行分类 -- state-of-the-art tree-based gradient boosting technique, XGBoost, and logistic regression models
```

## Any relevant background concepts to understand the context - 背景概念

- 5G将是一个范式改变，4G网络中存在的一些网络功能被5G所取代了，其中NWDAF(Network data analytics function)就是5G提供的数据分析函数.  
NWDAF可以根据NF consumer的需求使用任何ML/AI models.

- the need for ultra-reliable and low latency communication (URLLC) and unprecedented data traffic that increases exponentially need in celluar networks use AL/ML models.




## The solution approach and technologies used - 解决的方法和技术

 ```linear regression, long short term memory(LSTM), and recursive neural network (RNN) models  ```  

线性回归，长短期记忆，RNN  

这是为了 Network Load Performance Prediction  网络负载性能预测

- using the anomalies integrated into the 5G data set, we perform classification on the current status of a network cell in order to detect the existing anomalies by using logistic regression and a widely used tree-based ML algorithm, named extreme gradient boosting (XGBoost)  
利用数据集中的异常进行分类， 使用逻辑回归，基于树的ML算法（XGBoost)检测异常  

```Logistic regression; tree-based gradient boosting technique; XGBoost```

这是为了 Anomaly Detection 异常检测

- 主要是监督学习方法(Supervised ML) - labeled data are crucial 

## The system model and dataset(s) used for the experiments - 实验中使用的系统模型和数据集

### workflow of system  
- SBA (Service-based architecture)
![1.png](https://s2.loli.net/2022/02/02/vFgXlLWefnEu2rS.png)  

### network topology & traffic conditions
- We use a fixed cellular topology, which consists of a fixed set of RRU (Remote radio unit) cells, a fixed set of subscriber categories, and a fixed set of personal equipment (i.e., device) types.
- 有5个RRU组成的拓扑，每个RRU里有三个等级的订阅类别，每个订阅类别中有五种不同的用户设备，物联网设备，车辆，手机，SmartWatch和平板电脑。
![2.png](https://s2.loli.net/2022/02/02/Cj7kRgezqO2M1sT.png)
- 根据24小时的时间划分不同时间段的Handover ratio(切换率) 和 traffic(流量)， 目的是通过设置这些参数尽可能地模拟真实的网络使用情况  
aim to achieve a real-like user traffic 

### dataset

- labeled data
- 从3GPP consortium中选择一些 fields作为数据集的字段 generate our synthetic data set based on 3GPP 


## The main results/outcomes of the paper - 主要结果

- neural network models outperform the linear regression model for the correct prediction of the network load. 
神经网络模型优于线性回归模型，以便正确预测网络负载。

- tree-based XGBoost outperforms logistic regression while classifying the anomalies in the network. 
在对网络中的异常进行分类时，基于树的XGBoost优于逻辑回归

- NWDAF can be used for practical usage with popular & common ML models.

### main contributions
- We generate a cell-based synthetic data set for 5G networks using the fields defined by the 5G standard documents.
- We introduce ML approaches, which are compatible with the NWDAF system, for different 5G cellular network topologies.
While one of the subsystems estimates the load performance in the network, the other classifies network status to predict whether there is an anomaly in the network.
- We present simulation results of the proposed system with a fixed topology and compare the merits of different ML approaches for 5G network data analytics. 

我们使用由5G标准文档定义的字段生成用于5G网络的单元基合成数据。

我们介绍了与NWDAF系统兼容的ML方法，用于不同的5G蜂窝网络拓扑。

虽然其中一个子系统估计网络中的负载性能，但是另一个对网络状态进行分类以预测网络中是否存在异常。

我们提出了具有固定拓扑的建议系统的仿真结果，并比较了5G网络数据分析的不同ML方法的优点。