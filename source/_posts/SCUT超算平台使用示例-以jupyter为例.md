---
title: SCUT超算平台使用示例(以jupyter为例)
tags:
  - 机器学习
  - 深度学习
  - 超算
description: <center>SCUT超算平台使用示例(以jupyter为例)</center>
date: 2024-09-28 14:06:38
categories: 教程
---

## 背景知识

详见[**SCUT科学计算公共服务平台**](https://hpc.scut.edu.cn/main.htm)，使用超算平台需有SCUT账号（一般为老师申请）

大部分教程可查阅[**科学计算公共服务平台用户手册**](https://hpc.scut.edu.cn/docs/guide.html)，本章仅讲超算使用示例

遇到技术问题可咨询答疑群263814144（华工算力服务），仅限本校师生

## 新建环境

登录平台与上传文件等操作自行查阅[用户手册](https://hpc.scut.edu.cn/docs/guide.html)（本章上传文件采用WinSCP），根据[软件资源](https://hpc.scut.edu.cn/36560/list.htm)选择合适的集群（本章采用python3.9+torch2.3.0+cuda11.8+cuDNN8.0，故采用集群1）

点击shell-hpckapok1-任意节点，打开终端

![](/images/SCUT超算平台使用示例/终端.jpg)

```
#导入anaconda，后可在终端运行conda指令
module load anaconda
```

依照conda流程新建环境，若环境需安装特定whl，可用WinSCP将whl上传至对应的集群文件管理后安装，路径为/share/home/用户名/whl路径

```
#新建环境
conda create -n env-name python=3.9
#激活环境
source activate env-name
#安装对应pytorch包，查找地址https://pytorch.org/get-started/previous-versions/
conda install pytorch==2.3.0 torchvision==0.18.0 torchaudio==2.3.0 pytorch-cuda=11.8 -c pytorch -c nvidia
#安装特定whl(先上传至集群)
pip install /share/home/用户名/whl路径/whl文件.whl
#查找环境位置
conda env list
```

## 创建应用(jupyter)

点击交互式应用-hpckapok1-创建应用，选择所需应用（本章采用jupyter notebook）

![](/images/SCUT超算平台使用示例/应用.jpg)

![](/images/SCUT超算平台使用示例/jupyter_notebook.jpg)

根据GPU加速与并行计算选择分区与节点数等，conda环境需设置为绝对路径：/share/home/用户名/your/conda/path

![](/images/SCUT超算平台使用示例/创建jupyter.jpg)

提交，等一会儿，点击连接

```python
#GPU加速测试
import torch
print(torch.__version__)
print(torch.version.cuda)
print("gpu", torch.cuda.is_available())
```

## 备注

单卡A800计算性能相较于3080提高50%左右，同时由于可多卡计算，效率提高较为显著

视频教程与相关资源可联系博主

![](/images/SCUT超算平台使用示例/收费标准.jpg)