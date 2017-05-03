### Form表单布局
Form表单使用flex布局，父级div添加form class,每行添加row class，input与label裹在一个group中。具体代码如下所示：
`<div class="modal-body form">
                <div class="row">
                    <div class="group">
                        <label>名称</label>
                        <div class="input-wrap">
                            <input type="text" class="input" id="wishName" />
                        </div>
                    </div>
                    <div class="group">
                        <label>价格</label>
                        <div class="input-wrap">
                            <input type="number" class="input" id="wishPrice" />
                        </div>
                    </div>
                </div>
                <div class="row">
                    <div class="group">
                        <label>用途</label>
                        <div class="input-wrap" style="flex:9">
                            <textarea class="input" id="wishPurpose" ></textarea>
                        </div>
                    </div>
                </div>
                <div class="row">
                    <div class="group">
                        <label>需求度</label>
                        <div class="input-wrap"  style="flex:9">
                            <div id="raty"></div>
                        </div>
                    </div>
                </div>
            </div>`


### iconfont字体

在页面中引入以下文件：

>  <script src="~/Frontend/assets/icon/iconfont.js"></script>

在页面加入如下css样式：

```
<style>
    .icon {
        width: 1em; height: 1em;
        vertical-align: -0.15em;
        fill: currentColor;
        overflow: hidden;
        font-size:16px;
    }
</style>
```

在使用iconfont的地方写如下代码：

```
//icon-close为字体对应的class
<svg class="icon" aria-hidden="true">
    <use xlink:href="#icon-close"></use>
</svg>
```

### 表格布局

表格采用统一布局。生成表格的流程分为以下几步

```
搭好table框架，thead、tfoot以及需要动态渲染的tbody模板。
创建相应table类继承自Table,重写addRow,removeRow等函数及相关自定义方法。
实例化table类并传入以下参数
constructor(props) {
    this.pageInfo = {
        isPaging: props.isPaging || false,
        pageSize: props.rows || 8,
        pageIndex: 1
    };     
    this.url = props.url;
    this.callback = props.callback || function () { };
    this.queryInfo = null;
    this.data = null;
    this.lineHeight = 42;
    this.count =0;
    this.init();
}
绑定表格数据的增删改按钮
表格查询事件调用table的query方法
table.query({
    Name: name
});
```
