---
title: 根据shp批量提取Sentinel-2的L2A数据(by jupyter)
tags:
  - 多光谱
  - 卫星遥感
  - 数据处理
  - jupyter
description: <center>采用Copernicus Browser下载sentinel-2的L2A(地表反射率)产品，并根据面shp批量提取波段值</center>
date: 2025-01-27 23:15:33
categories: 卫星遥感

---



## 前言

Copernicus Browser网址： [Copernicus Browser](https://browser.dataspace.copernicus.eu/?zoom=5&lat=50.14773&lng=20.78613&demSource3D="MAPZEN"&cloudCoverage=30&dateMode=SINGLE)

绘制感兴趣区域后筛选有效数据后下载（下载限宽，每次只能同时下载四张影像）

下载后数据情况如下，波段数据保存在GRANULE\L1C_T49QGF_A032919_20211011T031043\IMG_DATA

![](/images/根据shp批量提取Sentinal-2的L2A数据-by-jupyter/数据情况.jpg)



## 代码

这里是更多的正文内容。

## 备注

这里是备注内容。  