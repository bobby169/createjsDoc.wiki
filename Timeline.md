## [Timeline](https://createjs.com/docs/tweenjs/files/tweenjs_Timeline.js.html#l42)

在createjs中，自己很少用到Timeline，基本只用Tween。复杂动画一般通过Animate CC工具来做。其实Timeline并不复杂，两个核心方法
`addTween`，`removeTween`，`updateDuration ` 和Tween一样都继承自`createjs.AbstractTween`。相当一个TweenManager，对多个Tween进行统一管理。

发现还有一个createjs.TweenGroup。