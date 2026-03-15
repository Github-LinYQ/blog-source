---
title: 高光谱影像数据提取(by ENVI)
tags:
  - 无人机
  - 高光谱
  - ENVI
description: <center>提取光谱影像数据至txt</center>
date: 2024-09-22 10:56:57
categories: ENVI
---

## 前期准备

高光谱图像，本章用{% post_link 高光谱影像拼接 %}中的高光谱图像结果作为示例

计算机安装ENVI软件

## 数据查看

打开ENVI（本章版本5.3.1），将高光谱数据拖拽至界面中（如需设置RGB波段可设为638、550、470nm）

将图像拉伸选项优化线性改为高斯，如图像仍不清晰可适当调高亮度（习惯为70）、调低对比度（习惯为20）

![](/images/高光谱影像数据提取/图像拉伸.jpg)

此时可先将拉伸完的图像导出视图（全部范围）为TIFF

## 点光谱提取

在工具栏点击光谱曲线图标<img src="/images/高光谱影像数据提取/光谱曲线图标.jpg" style="width: 2em; height: auto; vertical-align: middle; display: inline; margin: 0; padding: 0;"> ，确保当前视图为提取的高光谱图像，点击待测点位即可显示光谱值（一般拼接好后的光谱影像，其ENVI中光谱曲线提取的Y值为光谱反射率×10000）

![](/images/高光谱影像数据提取/点光谱.jpg)

例如，图中表示水体点位的光谱曲线，722nm波段的光谱反射率为5.15%

点击导出-ASCII…导出该点的光谱曲线为txt



<font face=STKaiti>*由于拼接后的高光谱图像已经作了一系列图像处理（图像拼接融合、重采样），因此ENVI导出的水体点光谱曲线与{% post_link X20P相机数据导出 %}中直接用Cubert Utils Touch软件导出的水体点光谱曲线存在偏差，Cubert Utils Touch软件直接对原始图像提取，更符合实际情况且分辨率更高，而后续需通过ENVI对整个水体范围提取光谱曲线，ENVI导出的水体点光谱曲线能保证数据源一致*</font>

## 面光谱提取

在工具栏点击ROI感兴趣区域图标<img src="/images/高光谱影像数据提取/ROI图标.jpg" style="width: 2em; height: auto; vertical-align: middle; display: inline; margin: 0; padding: 0;"> ，确保当前视图为提取的高光谱图像，选择多边形框选区域，框选至最后一点后双击起始点完成

由于框选区域的像素点可能仍较多，可先对图像进行重采样降低分辨率（工具箱-栅格数据管理-数据重采样）再进行ROI框选

![](/images/高光谱影像数据提取/面光谱.jpg)

点击感兴趣区域工具中的文件-导出-导出为csv

## 备注

后续需对整个水体区域的光谱曲线进行模型拟合以及水质反演可参考{% post_link 水体水质反演-by-ArcGIS %}

视频教程与光谱数据可联系博主