---
title: XGBoost可解释性(by R)
tags:
  - 机器学习
  - 集成学习
  - 回归分析
  - R
  - 可解释性
date: 2024-08-25 23:27:38
categories: 数据分析
description: <center>通过R实现XGBoost对数据进行回归分析并进行模型可解释性出图</center>
---

构建XGBoost回归模型，通过多种水质参数预测溶解氧

```R
#导入所需的工具包
library(xgboost)
library(caret)
library(pROC)
library(hydroGOF)

#导入数据
origindata <- read.table('E:\\data\\data.txt',encoding="UTF-8",header = T,sep = "\t")
#删除第1列
origindata <-origindata[,-1]
#删除NA行
origindata <-na.omit(origindata)
#最后一行是标签，名字改为target
colnames(origindata)[length(origindata)]<-"target"

#设置随机种子，使结果能够重现，同时随机划分训练集测试集（8:2）
set.seed(1234)
choose<-createDataPartition(y=origindata$target,p=0.8,list=F)
traindata<-origindata[choose,]
testdata<-origindata[-choose,]

#构建模型并预测，最后一列作为y，其他列作为x
data_trainx<-as.matrix(traindata[,1:length(origindata)-1])
data_trainy<-as.numeric(as.character(traindata$target))
data_testx<-as.matrix(testdata[,1:length(origindata)-1])
data_testy<-as.numeric(as.character(testdata$target))

#构建矩阵作为XGBoost的输入
dtrain <- xgb.DMatrix(data = data_trainx, label = data_trainy)
dtest <- xgb.DMatrix(data = data_testx, label = data_testy)

watchlist <- list(train = dtrain, test = dtest)


DO_xg <- xgb.train(
  data = dtrain,
  eta = 0.3,
  gamma = 0.001,
  max_depth = 2,
  subsample = 0.7,
  colsample_bytree = 0.4,
  objective = "reg:squarederror",
  nrounds = 1000,
  watchlist = watchlist,
  verbose = 1,
  print_every_n = 100,
  early_stopping_rounds = 200
)

#训练集与测试集预测
trainpred<-predict(DO_xg,newdata = dtrain)
testpred<-predict(DO_xg,newdata = dtest)

#打印误差
#训练集精度指标
trainR2<-1-sum((traindata$target-trainpred)^2)/sum((traindata$target-mean(traindata$target))^2)
trainRMSE<-sqrt(mean((traindata$target-trainpred)^2))
trainMAE<-mean(abs(traindata$target-trainpred))
trainRSE<-sqrt(sum((traindata$target-trainpred)^2)) / sqrt(sum((traindata$target-mean(traindata$target))^2))
trainMSE<-mean((traindata$target-trainpred)^2)
trainMAPE<-mean(abs((traindata$target-trainpred) / traindata$target))
trainMSPE<-mean(((traindata$target-trainpred) / traindata$target)^2)
cat("训练集R2:",trainR2,",RMSE:",trainRMSE,",MAE:",trainMAE,",RSE:",trainRSE,",MSE:",trainMSE,",MAPE:",trainMAPE,",MSPE:",trainMSPE)
#测试集集精度指标
testR2<-1-sum((testdata$target-testpred)^2)/sum((testdata$target-mean(testdata$target))^2)
testRMSE<-sqrt(mean((testdata$target-testpred)^2))
testMAE<-mean(abs(testdata$target-testpred))
testRSE<-sqrt(sum((testdata$target-testpred)^2)) / sqrt(sum((testdata$target-mean(testdata$target))^2))
testMSE<-mean((testdata$target-testpred)^2)
testMAPE<-mean(abs((testdata$target-testpred) / testdata$target))
testMSPE<-mean(((testdata$target-testpred) / testdata$target)^2)
cat("测试集R2:",testR2,",RMSE:",testRMSE,",MAE:",testMAE,",RSE:",testRSE,",MSE:",testMSE,",MAPE:",testMAPE,",MSPE:",testMSPE)
cat("target平均:",mean(testdata$target),"target平均误差范围:±",mean(abs(testdata$target-testpred)),"target最大误差:±",max((testdata$target-testpred)))

#画图
test_group <- rep('Test Samples',times=nrow(dtest))
testPlot <- data.frame(testdata$target,testpred,test_group)
colnames(testPlot)<-c('DO',
                      'Prediction_DO',
                      'Group')
train_group <- rep('Train Samples',times=nrow(dtrain))
trainPlot <- data.frame(traindata$target,trainpred,train_group)
colnames(trainPlot)<-c('DO',
                       'Prediction_DO',
                       'Group')
Plotset <- rbind(testPlot,trainPlot)
library(ggplot2)
library(ggThemeAssist)
Plot2 <- ggplot(data = Plotset)+
  geom_point(data = Plotset[1:nrow(testPlot),],
             aes(x=DO,y=Prediction_DO,color='Test Samples'),
             size=1.5,
             shape=8)+
  theme(axis.line = element_line(colour = "black"))+
  geom_point(data = Plotset[nrow(testPlot)+1:nrow(Plotset),],
             aes(x=DO,y=Prediction_DO,color='Train Samples'),
             shape=8) + theme(panel.grid.major = element_line(colour = NA),
                              panel.grid.minor = element_line(colour = NA),
                              legend.title = element_blank(),
                              panel.background = element_rect(fill = "white"),
                              legend.background = element_rect(colour = "black",linetype = "solid"), 
                              legend.position = c(0.25,0.72))+
  geom_smooth(data=Plotset,
              aes(x=DO,y=Prediction_DO),
              method = 'lm',formula = y~x,se = FALSE,
              color='black',size=0.5)+
  theme(plot.title = element_text(hjust = 0.5))+coord_equal()+
  scale_x_continuous(limits = c(min(c(testPlot$DO,testPlot$Prediction_DO)), max(c(testPlot$DO,testPlot$Prediction_DO))))+
  scale_y_continuous(limits = c(min(c(testPlot$DO,testPlot$Prediction_DO)), max(c(testPlot$DO,testPlot$Prediction_DO))))+
  theme(axis.text.x = element_text(size = 14,family="serif"))+
  theme(axis.text.y = element_text(size = 14,family="serif"))+
  theme(legend.text=element_text(size=14,family="serif"))+
  theme(axis.title.x = element_text(size = 14,family="serif"))+
  theme(axis.title.y = element_text(size = 14,family="serif"))
Plot2

#设置默认路径，即后续图片保存的位置
setwd("E:\\output")
jpeg(filename =paste0("target预测.jpg"),width=1000,height=1000,res=250)#res 是指 PPI（Pixel Per Inch） ，即图像的采样率（在图像中，每英寸所包含的像素数目）
Plot2
dev.off()
```

对模型进行可解释性出图

```R
#计算shap值
shap_xgboost = shapviz(DO_xg, X_pred = data_trainx)

#绘制单个样本瀑布图
sv_waterfall(shap_xgboost,row_id = 10)#row_id指定第10个样本

mean(traindata$target)
mean(testdata$target)
mean(trainpred)
mean(testpred)
```

可以看到Ef(x)不为上面任何一个的均值，同时第十个样本中变量对结果影响从大到小分别为水温、电导率、浊度、pH、流量…

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(water_fall).png)

```R
#单个样本力图
sv_force(shap_xgboost,row_id = 10)#row_id指定第10个样本
```

将瀑布图用一维表示

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(force).png)

```R
#绘制变量重要性蜂群图
sv_importance(shap_xgboost,kind = "beeswarm")
#去掉图片灰色背景
#sv_importance(shap_xgboost,kind = "beeswarm")+theme_bw()
```

所有样本中变量对结果影响从大到小分别为pH、水温、总磷、浊度、流量…，pH特征越大，结果越大（high颜色在数轴右方），水温特征越大，结果越小（high颜色在数轴左方）…

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(importance_bee).png)

```R
#变量重要性柱状图
sv_importance(shap_xgboost)+theme_bw()
```

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(importance_col)-1724660160484.png)

```R
#单个变量依赖图
sv_dependence(shap_xgboost, "pH",alpha = 0.5,size = 1.5,color_var = NULL)+theme_bw()#alpha透明度
```

可以看到pH与SHAP值几乎呈线性关系

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(one_feature).png)

```R
#多个变量偏相关依赖图
sv_dependence(shap_xgboost,v = c(colnames(traindata)[colnames(traindata) != 'target']),alpha = 0.5,size = 1.5,color_var = NULL)
```

![](/images/XGBoost可解释性-by-R.assets/XGBoost_explainable-by-R(all_feature).png)

