# Ticker

## framerate
帧频，framerate == 1000/interval

```javascript
createjs.Ticker.framerate = 10
```

## interval
指示每次ticks的间隔时间（毫秒）。默认值为50（20 fps）。请注意，根据CPU负载的不同，ticks之间的实际时间可能会超过指定的时间。如果使用RAF计时模式，则忽略此属性。