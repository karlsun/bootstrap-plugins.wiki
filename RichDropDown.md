## bsRichDropDown

举例：

```javascript
$("#inputElement").bsRichDropDown({
        width: 220,
        data:["a", "b", "c"],
        itemFormat:function(data){
            return "Item: " + data;
        },
        resultFormat:function(data){
            return "Result: " + data;
        }
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | --------|
| data | Array   | 数据源 |
| width | Number | 面板宽度 |
| itemFormat | Function | 格式化显示可选项 |
| resultFormat | Function | 格式化选中项结果值 |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | --------|
| onSearch | q, callback | 查询时触发，q为关键字，通过调用callback(data)向组件传入搜索的结果。如果不捕获此事件，则组件会根据输入的关键字过滤当前传入的数据源并显示。 |
