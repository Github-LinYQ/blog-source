---
title: 一维水动力模型(by MIKE 11)
tags:
  - 机理模型
  - MIKE
  - 教程
description: <center>MIKE 11一维水动力模拟</center>
date: 2024-09-13 17:39:20
categories: MIKE
---

## 知识储备

### 文件释义

- 河网文件（.nwk11）、断面文件（.xns11）、时间序列文件（.dfs0）、边界文件（.bnd11）、参数文件（.HD11）、模拟文件（.sim11）、降雨径流文件（.rr11）

- 在模拟文件（.sim11）导入制作完成的其他模型文件后进行模型建模
- MIKE11、MIKE21等存在操作手册，想进一步了解MIKE软件操作手册可联系博主

## 各文件生成方法

### 河网文件（.nwk11）

- 新建河网文件（.nwk11）

- 在ArcGIS中确定左下点和右上点坐标和投影坐标系

- 导入shp文件:layer，add，新建，改成shp和路径

	![](/images/一维水动力模型-by-MIKE-11/nwk11.png)

- 创建中心点：Network ，Generate branches from shape file，generate points and branch，river name attribute 选择 shape 文件内合适的属性列；Topo ID 同样选择 shape 文件内合适的属性列

- view，tabular view，branches，改名，branch name和Topo ID要和设置的txt文件保持一致（后续再改）

- 连接河道：Network，Auto Connect Branches

- 备注：
	- 倒转河道操作（上游改下游）：view，tabular view，branches，flow diection改为negative

### 断面文件（.xns11）

- 新建断面文件（.xns11）

- 导入构建好的断面文件：file，import，import rawdata&recompute，里面river name和topo id要和河网文件（nwk11）保持一致

	![](/images/一维水动力模型-by-MIKE-11/xns11.png)

- 备注：

	- 断面文件生成需用文件转换插件，进一步了解可联系博主（MIKE11断面整理.exe）

### 时间序列文件（.dfs0）

- 新建文件， Blank Timeseries空白时间序列，改名字，开始时间，时间步长，创建上下游数据的时间序列（流量discharge，水位water level）

	![img](/images/一维水动力模型-by-MIKE-11/dfs0.png)

- 在excel中复制粘贴对应的时间序列
- ![](/images/一维水动力模型-by-MIKE-11/dfs1.png)

### 边界文件（.bnd11）

- 新建边界文件（.bnd11）

- 一般上下游是流通的，是开边界，支流是汇入的，是点源，设置对应的边界类型、数据类型、河流名称（branch name与之前河网文件（.nwk11）和断面文件（.xns11）一致）、以及支流所在的断面位置chainage（在河网文件（.nwk11）查找，取整）

	![](/images/一维水动力模型-by-MIKE-11/bnd11.png)

- 时间序列与之前创建的时间序列对应
- ![](/images/一维水动力模型-by-MIKE-11/bnd11-2.png)

### 参数文件（.hd11）

- 主要修改糙率bed resist.，resistance formula改为n，全局设置global values自己调，也可以一个一个断面调local values
- ![](/images/一维水动力模型-by-MIKE-11/hd11.png)

### 模拟文件（.sim11）

- models为默认hydrodynamic

- input导入之前弄好的文件

- simulation为模拟输出的时间步长（可以比输入的时间序列精细，输入1h模拟输出的时间步长可以为1min），开始结束时间与时间序列一致

- result为保存文件的路径和保存的时间步长（可以比输入的时间序列精细，输入1h模拟输出的时间步长可以为30min）

- start，mike 11 classic开始

## 结果查看

- mike11输出文件为.res11，采用mike view查看

- select gridpoint查看选中断面的过程线，select profile查看整个河道的情况（可以播放动画），draw corresponding TS 查看选中断面的情况（可以播放动画）

	![](/images/一维水动力模型-by-MIKE-11/result1.png)

	![](/images/一维水动力模型-by-MIKE-11/result2.png)

	![](/images/一维水动力模型-by-MIKE-11/result3.png)