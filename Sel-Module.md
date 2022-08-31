# Sel 模块

**Sel module** is for quick or complex selection operation.

## 简介 Brief Introduction

Sel模块用于按照一定的条件增减选区内的图元，或者对选区内的图元进行统计或属性修改。

该模块的使用需要结合SketchUp选择工具和ruby控制台，而不是将代码封装到SketchUp的按键或者菜单中。这是因为作者提倡代码式的快捷键<sup>[[参考此文]](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247484373&idx=1&sn=7793d679186399449b44d848d863f073&chksm=eaf04dfddd87c4eb764123be9ed771fe852027c3e8a6a59194813c2f1a06962215e0c1b06a2b#rd)</sup>，因此为了增益这种快捷键方式而采用这种运行方式。此模块的基本介绍在早期曾经写在公众号中，并有一些动图展示，可以参考[此文](https://mp.weixin.qq.com/s?__biz=MzI2ODM0NDEzNQ==&mid=2247484429&idx=1&sn=8a614e39f390dfeee96b598b1a9c648f&chksm=eaf04a25dd87c333f632e4d2087e27abf715a091bd9b6d9a8dffe4ce65c774ed91464087a985#rd)。

## 方法 Methods

### 数据对接 Variables Assign

+ Sel#to_a 返回选区图元，相当于Sketchup::Selection#to_a方法，作为一种便捷的简写。

+ Sel#<< 将数组中的图元归并到选区中。

### 基本迭代器 Basic Iterator

相比于以下直接使用selection的each方法，基本迭代器包括一些更专门性的迭代方法。
```ruby
Sketchup.active_model.selection.each{|ents|...}
```

### 图元统计 Analysis & Reporter



### 表面模块 Surface Module Sel::Surf

### 编辑模块 Edit Module Sel::Edit

## 更新计划 Planning

## 已知的漏洞 Known Bugs