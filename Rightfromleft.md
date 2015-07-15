## bsRightFromLeft

举例：

```javascript
$("#demo").bsRightFromLeft({
        leftData:[
            {
                label:"ggng.rzpk141.disk_total",
                value:"ggng.rzpk141.disk_total"
            },
            {
                label:"ggng.rzpk141.disk_free",
                value:"ggng.rzpk141.disk_free"
            }
        ],
        rightData:[
            {
                label:"ggng.rzpk141.disk_total",
                value:"ggng.rzpk141.disk_total"
            }
        ]
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| leftData | Array | 选择器左侧(源)数据, 举例：[{label:"ggng.rzpk141.disk_total",value:"ggng.rzpk141.disk_total"}]，默认值：[] |
| rightData | Array | 选择器右侧(已选定)数据，同leftData |
| width | Number | 左右两部分各自的宽度设置，默认值：200 |
| height | Number | 选择器高度，默认值：240 |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | -------- |
| setLeftData | Array | - | 向选择器左侧(源)添加数据，数据格式同leftData |
| setRightData | Array | - | 向选择器右侧(已选定)添加数据，数据格式同leftData |
| getLeftData | - | Array | 获取选择器左侧(源)数据 |
| getRightData | - | Array  | 获取选择器右侧(已选定)数据 |
| getLeftSelected | - | Array  | 获取选择器左侧(源)已选择数据 |
| getRightSelected | - | Array | 获取选择器右侧(已选定)已选择数据 |