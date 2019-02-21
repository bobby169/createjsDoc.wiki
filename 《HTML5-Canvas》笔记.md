## [《HTML5 Canvas 2nd Edition 》](https://resources.oreilly.com/examples/0636920026266/)

## 一、Canvas状态

在Canvas环境中绘制时，可以利用所谓的绘制堆栈状态。每个状态随时存储Canvas上下文数据。
1.变换矩阵信息。如旋转或平移，使用context.rotate()和context.setTransform()
2.当前剪贴区域。context.clip()

什么不属于状态

当前路径和当前位图受Canvas环境控制，不属于保存的状态。这个重要的功能允许在画布上对单个对象进行绘画和制作动画。2.7节将
初始化Canvas状态，以将变换应用到当前建立和绘制的形状，同时保持画布其他部份不变。

保存（推送）当前状态到堆栈，调用context.save()

调出存储的堆栈恢复画布，使用context.restore()

Canvas环境只能有一个当前路径，当调用context.save()方法时，不会将它储存为当前绘图状态的一部份。

调用beginPath()开始一个路径，closePath()结束一个路径。

## 二、清除了画布
1、context.clearRect();
2、简单填充
使用一个新的背景色简单填充整个画布，这样就可以清除当前内容，如：
context.fillSyle = "000000";
context.fillRect(0,0,canvas.width,canvas.height);

3、重置画布宽高，当前画布内容会移除
var w = canvas.width;
var h = canvas.height;
canvas.width = w;
canvas.height = h;

## 三、检查一个点是否在当前路径
使用isPointInPath()，可以方便的检测一个点是否在当前路径中,好像有兼容性问题