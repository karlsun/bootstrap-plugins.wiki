## bsNav

举例：

```javascript
$("nav").bsNav({
        fixed:false,
        logoMenu:{
            text:"Home",
            icon:"fa fa-twitter fa-lg",
            url:"/" 
        },
        menus : [
             {
                 text:"Grid",
                 icon:"fa fa-table fa-lg",
                 children:[
                     {
                         text:"Default",
                         url:"/plugin/grid",
                         icon:"fa fa-table"
                     }
                 ]
             }
        ],
        rightMenus : [
             {
                 text:"Grid",
                 icon:"fa fa-table fa-lg",
                 children:[
                     {
                         text:"Default",
                         url:"/plugin/grid",
                         icon:"fa fa-table"
                     }
                 ]
             }
        ],
        onClick:function(menu){
            if(menu.url){
                location.href = menu.url;
            }
        }
    });
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | --------|
| logoMenu | json | logo菜单，text,icon,children是固定属性名，其它可任意设置。举例：{text:string,icon:string,children:json,... }  在onClick事件中可获取此menu的json obj  |
| menus | Array | 同logoMenu |
| rightMenus | Array | 同logoMenu，显示在右侧 |
| className | string | 导航样式， 默认值："navbar-default" |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | --------|
| onClick | menu | 导航按钮被点击时触发 |