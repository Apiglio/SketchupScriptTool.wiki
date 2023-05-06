# Cam 模块

**Cam module** is for camera or view operation.

## 简介 Brief Introduction

Cam模块通过修改相机位置和改变视图，进行图像导出或增强软件界面显示。

该模块的使用需要结合SketchUp选择工具和ruby控制台，而不是将代码封装到SketchUp的按键或者菜单中。这是因为作者提倡代码式的快捷键<sup>[[参考此文]](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247484373&idx=1&sn=7793d679186399449b44d848d863f073&chksm=eaf04dfddd87c4eb764123be9ed771fe852027c3e8a6a59194813c2f1a06962215e0c1b06a2b#rd)</sup>，因此为了增益这种快捷键方式而采用这种运行方式。此模块的部分功能曾经写在公众号中，并有一些图片或视频展示，可以参考以下链接：
+ [文本标注的层级显示](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247484933&idx=1&sn=b16415b2d90da3c1e26584a95c9e8ca7&chksm=eaf0482ddd87c13b9c1c059f6d79ca73134f546a387d20de9fdcfef0ac8938c9d2c526f876f4&token=1549202667&lang=zh_CN#rd)
+ [曲线相机轨迹](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247485019&idx=1&sn=39d7da1fc1fb57e2c4b59037e0c1d844&chksm=eaf04873dd87c16560d432ccd13ec4e63a8b84dadf2fe2cb6938e0715d5c257bc553003aaa7c&token=438083665&lang=zh_CN#rd)
+ [画面平移与分幅导出](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247485168&idx=1&sn=b2e036b932a8c30459b012d897fa3a4a&chksm=eaf048d8dd87c1ceb9f8c09601774f67542043abac1b5db597e7a72be376d8bf75919664ccd5&token=1447410203&lang=zh_CN#rd)

## 方法 Methods

### 简易相机工具 simple camera tools

+ Cam#vworld() 缩放至显示所有图元，可以简写为Cam.vw。
+ Cam#vsel() 缩放至显示所有选中的图元，可以简写为Cam.vs。
+ Cam#vactive() 缩放至显示当前路径下的所有图元，可以简写为Cam.va。

### 视图平移工具 Pan module

平行视图的平移与拼接导出，使用案例参考[此文](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247485168&idx=1&sn=b2e036b932a8c30459b012d897fa3a4a&chksm=eaf048d8dd87c1ceb9f8c09601774f67542043abac1b5db597e7a72be376d8bf75919664ccd5&token=1447410203&lang=zh_CN#rd)。
+ Cam::Pan#do_pan(orie,step=1) 向特定方向平移一个或特定长宽的画幅，仅平行投影时可用。参数orie为"l","r","u","d"四个字符，参数step规定平移几个画幅。
+ Cam::Pan#l() 向左平移一个屏幕，仅平行投影时可用。
+ Cam::Pan#r() 向右平移一个屏幕，仅平行投影时可用。
+ Cam::Pan#u() 向上平移一个屏幕，仅平行投影时可用。
+ Cam::Pan#d() 向下平移一个屏幕，仅平行投影时可用。
+ Cam::Pan#pan_export(path,n=3) 将当前视图拆分成n*n个可拼接的子视图，并分别导出到path中，仅平行投影时可用。

### 文本标注层级显示 LabelRanker module

为文本标注图元增加代表主要性的属性，通过视点距离控制其显影性，实现建模窗口的层次标注，使用案例参考[此文](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247484933&idx=1&sn=b16415b2d90da3c1e26584a95c9e8ca7&chksm=eaf0482ddd87c13b9c1c059f6d79ca73134f546a387d20de9fdcfef0ac8938c9d2c526f876f4&token=1549202667&lang=zh_CN#rd)。目前仅支持Sketchup::Text的显隐控制。
+ Cam::LabelRanker#set_rank(text,value) 为图元text设置最大显示距离。
+ Cam::LabelRanker#get_rank(text,value) 返回图元text的最大显示距离。
+ Cam::LabelRanker#start 开始按距离设置显影性。
+ Cam::LabelRanker#stop 停止层级显示，所有隐藏图元重新显示。

## 更新计划 Planning

## 已知的漏洞 Known Bugs
