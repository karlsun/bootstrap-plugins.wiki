## bsContextMenu

举例：

```javascript
var callback = function(target,element){
    $(target).html('<span style="color:#61fdff">' +$(element).html() +'</span> menu is clicked, Target id: '+ $(target).attr('id'));
};
var menu = {};
menu['back'] = {icon:'fa fa-arrow-left',text:'Back',click:callback};
menu['forward'] = {icon:'icon-arrow-right',text:'Forward',click:callback};
menu['view'] = {text:'View',click:callback};
menu['sortby'] = {text:'Sort by',click:callback,
    children:{
        name:{text:'Name',click:callback},
        size:{text:'Size',click:callback},
        itemtype:{text:'Item type',click:callback},
        datemodified:{text:'Date modified',click:callback},
        s1:'---',
        Ascending:{text:'Ascending',click:callback},
        Descending:{text:'Descending',click:callback},
        s2:'---',
        More:{text:'More',click:callback,
            children:{
                other1:{text:'Other 1',click:callback},
                other2:{text:'Other 2',click:callback},
                other3:{text:'Other 3',click:callback},
                sx:'---',
                other4:{text:'Other 4',click:callback}
            }
        }
    }
};
menu.refresh = {icon:'icon-refresh',text:'Refresh',click:callback};
$("htmlContent").bsContextMenu({menus:menu,onShow:function(){
        return true;}});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | -------- |
| menus| Array| 右键显示的菜单列表，举例： menu['back'] = {icon:'fa fa-arrow-left',text:'Back',click:function(){}} ,调用右键函数时参数传menus:menu 必填项 |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | -------- |
| onShow | - |return true显示右键菜单，return false不显示右键菜单 |
