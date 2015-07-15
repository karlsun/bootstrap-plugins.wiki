## bsTimeLine

举例：

```javascript
$("#demo").bsTimeLine({
        zoom : 60 * 1000 * 60 * 24,
        startTime: Date.parse("2014-03-10 14:20:00"),
        endTime: Date.parse("2014-03-10 16:20:00"),
        onChange:function(values){
            console.log(values);
        }
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| zoom | Number| 时间轴初始化后显示的时间区间，实际效果会受startTime及endTime影响，默认值：24 * 60 * 60 * 1000 |
| spanWidth | Number | 定义时间刻度间的宽度,默认值：130 |
| lastTime | Number | 可选的结束时间 |
| startTime | Number | 选择的起始时间，默认值：(new Date()).getTime() - 24 * 60 * 60 * 1000 |
| maxZoom | Number | 最大可选择的时间区间，默认值：10 * 365 * 24 * 60 * 60 * 1000 |
| endTime | Number | 选择的结束时间，默认值：(new Date()).getTime() |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | -------- |
| getTimeRange | - | Array | 获取当前选择的时间区间 |
| setTimeRange | Array | - | 设置当前选择的时间区间 |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | -------- |
| onChange | timeRange:Array | 改变选择的时间区间时触发 |