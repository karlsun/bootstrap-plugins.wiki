## bsModal

举例：

```javascript
$("htmlContent").bsModal({
    onHide:function(){
        $(this).bsModal("destroy");
    }
    buttons:[
         {
             text:"关闭",
             onClick:function(){
                 $(this).bsModal("hide");
             }
         },
         {
             text:"确认",
             className: "btn-primary",
             onClick:function(){
                  // do action
                  // ...

                  $(this).bsModal("hide");
             }
         }
    ]
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| title | string   | 模态窗title，默认值：“bsModal” |
| width | Number | 模态窗宽度设置,默认值：400 |
| buttons | Array | 自定义按钮。举例：{text:"ok", className:"btn-primary", onClick:function(){}} 默认值：[] |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | -------- |
| show | - | - | 显示模态窗 |
| hide | - | - | 隐藏模态窗 |
| button | [ButtonName] | json/jQuery Object | 获取modal的buttons，ButtonName是 options中buttons的text。如果有参数传递则返回相应Button的jQueryObject,，否则返回所有按钮(json) |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | -------- |
| onHide | - | 但弹出框隐藏时触发 |