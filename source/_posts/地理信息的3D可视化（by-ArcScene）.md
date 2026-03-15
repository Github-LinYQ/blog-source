---
title: 地理信息的3D可视化（by ArcScene）
tags:
  - ArcGIS
  - 教程
description: <center>采用ArcScene实现地形建筑的3D可视化</center>
date: 2025-06-29 19:25:25
categories: ArcGIS
---

## 前言

数据准备：遥感影像(.tif)、DEM数据(.tif)、建筑物(.shp)、水系(.shp)、道路(.shp)数据

## 正文

将数据（roads.shp，buildings.shp，river.shp, ortho.tif，dem.tif, water.shp）添加到当前场景中，关闭图层[dem.tif]显示

![](/images/地理信息的3D可视化（by-ArcScene）/导入数据.png)

设置遥感影像图层属性ortho.tif，在[Base Heights]选项页中，将高度设置为：[Floating on a custom surface]，并选择当前场景中的tif数据图层：[dem.tif]，在[Z单位转换]中设定高程的放大系数为 [2]，高程将被放大2倍

![](/images/地理信息的3D可视化（by-ArcScene）/设置DEM.png)

对图层buildings.shp进一步设置 ，[拉伸]选项和[符号]选项。通过设置拉伸表达式为[HEIGHT*2]，建筑的高度将根据属性字段[HEIGHT]的数据确定

![](/images/地理信息的3D可视化（by-ArcScene）/building1.png)

通过设置[Symbology]选项，为每不同的建筑赋不同的颜色；完成后的效果如图：可以点击[工具栏]上的查询按钮，查询每个建筑物的属性。

![](/images/地理信息的3D可视化（by-ArcScene）/building2.png)

在工具栏显示区点右键，打开[3D分析]、[动画]、[工具] 这三个工具栏；点击[动画]工具栏中的[动画控制]按钮，打开[动画控制]工具栏，点击[动画控制]中的[录制]按钮，在[工具]中选择[飞行]工具；然后在地图显示区中沿任意路线进行飞行（时间建议不要超过30s），然后点击鼠标右键直至停止飞行；点击[动画控制]工具中的停止按钮，停止录像, 点击播放按钮，播放所录的动画。

![](/images/地理信息的3D可视化（by-ArcScene）/movie.png)

此外，还可在Animation选项的Animation Manager中增减路径点

