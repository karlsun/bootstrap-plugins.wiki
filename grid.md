## bsGrid

举例：

```javascript
$("#element").bsGrid({
    data:[
       {
         code:"bcode_001",
         desc:"bsGrid demo"
       }
    ]
    columns:[
        {
            title:"编码",
            field:"code"
        },
        {
            title:"说明",
            field:"desc"
        }
    ]
});
```

* 可传参数

| 参数 | 类型 | 说明 |
| -------- | -------- | --------|
| title | string   | 设置title后会以Bootstrap的panel样式显示，默认值：null |
| columns | json | 列设置,举例： {title:"列名",field:"fieldName",sortable:false,visible:true,width:400}，title、field必填。 默认值：[] |
| data | Array | 表格数据,如不设置此项，只会显示表头。也可在初始化后调用load方法加载数据，默认值：[] |
| paging | boolean | 是否分页,默认值：false |
| pageNo | Number | 当前页，只在paging为true时生效，默认值：1 |
| pageSize | Number | 每页大小，只在paging为true时生效，默认值：10 |
| dataCount | Number | 数据总数，用于分页，只在paging为true时生效，默认值：0 |
| multi | boolean | 多选，true-多选 | false-单选，默认值：false |
| hasCheckBox | boolean | 是否在表格第一列显示checkbox控件。当multi为true时，会显示全选的checkbox，默认值：false |
| sorting | boolean | 全局的可否排序控制，默认值：false |
| pagingByOther | boolean | 为true时分页控件只触发事件，不做其他处理，默认值：false |
| statusField | string | 行状态设置对应的数据源字段，默认值：null |
| statusColor | json | 行状态预设的颜色值。举例: {enabled:"green",disabled:"#d3d3d3"} 默认值：{} |
| emptyTemplate | string | 无数据时显示的内容，默认显示“No Data Exists” |

* 方法

| 方法名 | 参数 | 返回 | 说明 |
| -------- | -------- | -------- | --------|
| getSelected | - | array | 获取当前选中的行数据 |
| getSelectedRowIndex | - | array | 获取当前选中行的index |
| getSelectRow | - | jqueryArray | 获取当前选中行的dom对象数组，返回为jquery对象数组 |
| setSelected | Number | void | 根据rowIndex设置选中行 |
| setPageSize | Number | void | 设置每页大小 |
| load | json | void | 加载数据，举例：{data:[],dataCount:0,pageNo:1} |

* 事件

| 事件 | 参数 | 说明 |
| -------- | -------- | --------|
| onChangeVisible | column, columns | 当自定义显示列发生改变时触发 |
| onSelect | row, data | 当行选中时触发 |
| onUnSelect | row, data | 当行由选中状态转变为未选中时触发 |
| onPaging | pageNo | 跳转页面时触发 |
| onSort | field, order, column | 当排序时触发 |
| onMouseRightUp |  data, row | 当在表格tbody区域点击右键时触发 |
