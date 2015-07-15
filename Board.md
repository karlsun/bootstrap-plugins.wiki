## bsBoard

举例：

```javascript
$("#container").bsBoard({
        maxColumn:3,
        onAppend:function($panel){
              //...
        }
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| maxColumn | Number   | 最大列数。因Bootstrap的布局为12列，所以这里的参数必须能被12整除，默认值：3 |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | -------- |
| add | json | - | 向面板中添加panel，举例：{title:"panelTitle",content:"<div>content</div>",size:1,controls:"refresh,close",icon:"fa fa-user"}，title、content、size为必填  |
| remove | panel | - | 删除panel |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | -------- |
| onAppend | panel | 调用‘add’方法时，将新添加的面板填加至DOM中后触发,panel为当前添加的面板 |