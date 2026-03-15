---
title: GPU加速测试
tags:
  - Tensorflow
  - 深度学习
  - 机器学习
  - pytorch
description: <center>测试GPU加速是否可用</center>
date: 2024-09-27 22:54:44
categories: 深度学习
---

## Tensorflow

```python
import tensorflow as tf

print(tf.__version__)
print(tf.test.gpu_device_name())
print(tf.config.experimental.set_visible_devices)
print('GPU:', tf.config.list_physical_devices('GPU'))
print('CPU:', tf.config.list_physical_devices(device_type='CPU'))
print(tf.config.list_physical_devices('GPU'))
print(tf.test.is_gpu_available())
# 输出可用的GPU数量
print("Num GPUs Available: ", len(tf.config.experimental.list_physical_devices('GPU')))
# 查询GPU设备

tf.test.is_gpu_available()
```

## pytorch

```python
import torch
print(torch.__version__)
print(torch.version.cuda)
print("gpu", torch.cuda.is_available())
```

