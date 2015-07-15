## bsSelector

举例：

```javascript
//数据源必须要有id
var sources = [
        {
            id:"1",
            name:"管理员",
            type:"role"
        },{
            id:"2",
            name:"运维组",
            type:"role"
        },
        {
            id:"1",
            name:"admin",
            type:"user"
        },
        {
            id:"2",
            name:"张三",
            type:"user"
        },
        {
            id:"3",
            name:"李四",
            type:"user"
        }
];

//静态查询
$("#selector-default").bsSelector({
        sources:sources,
        onExists:function(data){
            alert(data.name + "已存在.");
        }
});
//动态查询
$("#selector-remote").bsSelector({
        onSearch:function(key,callback){
            $.ajax({
                   ....
                   dataType:"json",
                   success:function(result){
                       callback(result);
                   }
            });
        },
        onExists:function(data){
            alert(data.name + "已存在.");
        }
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| width | Number   | 宽度，默认值：300 |
| minHeight | Number   | 最小高度，默认值：200 |
| data | Array | 初始化数据，数据格式同举例中的sources，默认值：null |
| sources | Array | 可选择源数据，当onSearch被传入时，此参数无效，默认值：null |
| cacheEnabled | boolean | 是否缓存查询的结果，默认值：true |
| maxRow | Number | 最大显示结果，在设置sources及没有设置onSearch时有效，默认值：10 |
| minLength | Number | 最小输入长度，大于等于最小输入长度后触发查询，默认值：1 |
| delay| Number | 延迟触发查询，默认值：500 |
| types | json | 定义可选对象的样式、图标、类别名称，默认值：{ user:{className:"label label-success",icon:"fa fa-user",text:"用户"},role:{className:"label label-warning",icon:'fa fa-users",text:"角色"} } |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | -------- |
| add | json | - | 添加数据至已选择区域 |
| getSelected | - | Array | 获取已选择数据 |
| clearSelected | - | - | 清空选择区域内容 |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | -------- |
| onSearch | key:String, callback:function | 查询时触发，如设置此事件，则需要调用callback并传入数据源来显示可选项，格式参考举例中的sources |
| onExists | data | 进行选择数据时，数据已存在在已选择区域时，触发此事件，注：检查存在时，是以 data.type + "." + data.id 作为唯一标识 |
