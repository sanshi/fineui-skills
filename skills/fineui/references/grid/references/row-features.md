# Grid 行相关功能（扩展列 / 窗口列 / 行命令 / 行事件 / 行样式 / 行高）

围绕"行"的一组能力。**保真重点：C# 事件参数类型按栈不同**（同一个行事件，Pro 与 RazorForms 的 `EventArgs` 类名不一样），别照抄错。

## 概念 → 各写法属性名对照

| 概念 | F.js | Pro (WebForms) | Core-MVC / TagHelper | Java（Thymeleaf 方言） |
|------|------|----------------|----------------------|------------------------|
| 行扩展列 | Grid `rowExpander: { field, renderer }` | 本技能不提供 Pro 专属旧列写法 | `RenderField` + `RenderAsRowExpander="true"` + `RendererFunction` | `<f:render-field render-as-row-expander="true" renderer-function="fn">` |
| 展开全部扩展列 | `grid.expandRowExpanders()` | `ExpandAllRowExpanders="true"` | 同 Pro 属性 | `expand-all-row-expanders="true"` |
| 弹窗列 | 列 `renderer` + `F.ui.Window1.show(...)` | `RenderField.Commands` | `RendererFunction` + `F.ui.Window1.show`；Core RazorForms 使用 `<f:Command WindowID=...>` | `<f:command window-id="Window1" window-iframe-url-format-string=…>`（同 RazorForms） |
| 行命令列 | 列 `commands` | `RenderField.Commands` | MVC 用 `.Commands(...)`，标签用 `<f:Command CommandName>` | `<f:commands><f:command command-name=…>` |
| 行单击/双击/选中事件 | listener `rowclick`/`rowdblclick`/`rowselect` | `EnableRowClickEvent`+`OnRowClick` 等 | 客户端 listener + 回发；Core RazorForms 使用服务端事件 `OnRowClick` | `on-row-click` / `on-row-double-click` 服务端事件 |
| 整行样式 | `rowRenderer` / `rowDataBound` | 服务端 `OnRowDataBound` → `e.RowCssClass` | 客户端 `RowRendererFunction` / `RowDataBoundFunction` | 客户端 `row-renderer-function` / `row-data-bound-function`；服务端 `on-row-data-bound` |
| 固定行高 / 行高行数 | `fixedRowHeight` / `rowHeightLines` | `FixedRowHeight` / `RowHeightLines` | `.FixedRowHeight()` / `.RowHeightLines()` | `fixed-row-height` / `row-height-lines` |

---

## 1. 行扩展列（RowExpander，点击展开一块自定义内容）

```javascript
// F.js —— Grid 级 rowExpander，renderer 返回 HTML
rowExpander: {
    field: 'Desc',
    renderer: function (value, params) {
        const name = F.htmlEncode(params.rowData.values.Name ?? '');
        const description = F.htmlEncode(value ?? '');
        return '<p>姓名：' + name + '</p><p>简介：' + description + '</p>';
    }
}
// 展开/收起全部：grid.expandRowExpanders() / grid.collapseRowExpanders()
```
```csharp
// Core-MVC / TagHelper —— RenderField + 客户端渲染函数
F.RenderField().RenderAsRowExpander(true).RendererFunction("renderExpander")   // MVC
// TagHelper: <f:RenderField RenderAsRowExpander="true" RendererFunction="renderExpander" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）—— render-as-row-expander + renderer-function（函数体同 F.js） -->
<f:render-field data-field="Desc" render-as-row-expander="true" renderer-function="renderExpander"></f:render-field>
<!-- 展开全部：<f:grid expand-all-row-expanders="true">；客户端 F.ui.Grid1.rowExpander.toggleVisible() -->
```

> 本节只给出 F.js、Core、Java 共有的客户端渲染思路，不把 Pro 专属旧列作为新代码模板。**行扩展列与单元格合并互斥**（见 [advanced.md](advanced.md)）。

---

## 2. 弹出窗体列（点击行内链接开 iframe 窗口）

机制各栈差别大：**Pro 与 RazorForms 新代码都用 `<f:Command WindowID=...>`**；**F.js / MVC / RazorPages 手写 `renderer` + `F.ui.Window1.show(url, title)`**。

```aspx
<%-- Pro —— RenderField.Commands 声明式绑定 iframe 地址与标题 --%>
<f:RenderField ColumnID="Actions" HeaderText="操作">
    <Commands>
        <f:Command CommandName="Edit" Text="编辑" WindowID="Window1"
            WindowIFrameUrlFields="Id,Name" WindowIFrameUrlFormatString="grid_iframe_window.aspx?id={0}&amp;name={1}"
            WindowTitleFields="Name" WindowTitleFormatString="编辑 - {0}" />
    </Commands>
</f:RenderField>
<f:Window ID="Window1" runat="server" EnableIFrame="true" IsModal="true" CloseAction="HidePostBack" />
```
```html
<!-- Core-RazorForms —— 命令列 + Window 绑定 -->
<f:RenderField HeaderText="操作">
    <Commands>
        <f:Command CommandName="Edit" Text="编辑" WindowID="Window1"
            WindowIFrameUrlFormatString="~/Grid/IFrameWindow?id={0}&name={1}" _WindowIFrameUrlFields="Id,Name"
            WindowTitleFormatString="编辑 - {0}" _WindowTitleFields="Name" />
    </Commands>
</f:RenderField>
```
纯 JS 用 `idField: 'Id'` 指定行主键，在操作列设置 `renderer: renderEditLink`。Core MVC 和 RazorPages 可设置 `DataIDField` 和列的 `RendererFunction`。下例使用 `Grid1` 和启用了 iframe 的 `Window1`，编辑页地址按项目调整。纯 JS 若用 `F.ready` 创建表格，先注册创建控件的回调，再注册下方的点击委托。两个回调按注册顺序执行，提前绑定时会找不到表格。

```javascript
function renderEditLink() {
    return '<a href="#" class="edit-record">编辑</a>';
}

F.ready(function () {
    const grid = F('Grid1');

    // 分页或重绑会替换行节点。在表格上只注册一次，点击时再取当前行。
    grid.el.on('click', 'a.edit-record', function (event) {
        event.preventDefault();
        const row = grid.getRowData(this.closest('.f-grid-row'));
        if (row) {
            const url = 'edit.html?id=' + encodeURIComponent(row.id);
            F('Window1').show(url, '编辑');
        }
    });
});
```

例如点击编号 `00105` 的“编辑”，窗体应打开 `edit.html?id=00105`。服务端编辑页需要重新检查该记录的访问权限，纯 JS 演示使用静态页和本地数据。

```html
<!-- FineUI.Java（Thymeleaf 方言）—— 同 RazorForms：命令列 + Window 绑定（url 字段以逗号列出，无下划线前缀） -->
<f:render-field header-text="窗口列">
    <f:commands>
        <f:command command-name="Action1" text="编辑" css-class="mywindowfield" window-id="Window1"
            window-iframe-url-format-string="/grid/iframe-window?id={0}&amp;name={1}" window-iframe-url-fields="Id,Name"
            window-title-format-string="编辑 - {0}" window-title-fields="Name"></f:command>
    </f:commands>
</f:render-field>
<f:window id="Window1" title="编辑" hidden="true" enable-iframe="true" close-action="HidePostBack" on-close="Window1_Close"
          target="Top" is-modal="true" width="850" height="500"></f:window>
```

**双击行打开**：Pro `EnableRowDoubleClickEvent="true" OnRowDoubleClick="Grid1_RowDoubleClick"` →

```csharp
// Pro —— 注意 GridRowClickEventArgs
protected void Grid1_RowDoubleClick(object sender, GridRowClickEventArgs e)
{
    // DataKeyNames="Id,Name" 的第一项为主键，显示名由编辑页按主键查询。
    object[] keys = Grid1.DataKeys[e.RowIndex];
    string id = System.Web.HttpUtility.UrlEncode(Convert.ToString(keys[0]));
    string url = "grid_iframe_window.aspx?id=" + id;
    PageContext.RegisterStartupScript(Window1.GetShowReference(url, "编辑"));
}
// RazorForms 同名事件但参数是 GridRowEventArgs：Grid1_RowDoubleClick(object sender, GridRowEventArgs e)
```
```java
// Java 表格配置 data-key-names="Id,Name" 和 on-row-double-click="Grid1_RowDoubleClick"。
// 需要导入 java.util.List、java.net.URLEncoder 和 java.nio.charset.StandardCharsets。
public void Grid1_RowDoubleClick(Object sender, GridRowEventArgs e) {
    int index = e.getRowIndex();
    List<Object[]> keys = Grid1.getDataKeys();
    if (index < 0 || index >= keys.size()) {
        return;
    }

    String id = URLEncoder.encode(String.valueOf(keys.get(index)[0]), StandardCharsets.UTF_8);
    Window1.show("/grid/iframe-window?id=" + id, "编辑");
}
```

---

## 3. 行内命令按钮（RowCommand）

### 在正文旁放置操作

从 v16.4.3 起，普通表格和树表格都能在 `RenderField` 上设置 `CommandDisplayType`。默认 `Default` 常显。`Hover` 只在当前格悬停、聚焦或菜单打开时显示，触屏仍可点。Java 标签写 `command-display-type="Hover"`，JS 写 `commandDisplayType: 'hover'`。声明字段或列渲染函数时正文保留，命令居右。纯操作列请省去这两项设置。

以下为 Core RazorForms 中已有表格的列。点加号只展开菜单，选「添加备注」才触发 `rowcommand`，可按行 ID 和命令名处理。

```html
<f:RenderField ColumnID="Name" DataField="Name" HeaderText="品名"
    Width="260" CommandDisplayType="Hover">
    <Commands>
        <f:Command IconFont="Plus" ToolTip="添加">
            <Menu>
                <f:Command CommandName="addRemark" Text="添加备注" />
                <f:Command CommandName="markReview" Text="添加复核标记" />
            </Menu>
        </f:Command>
    </Commands>
</f:RenderField>
```

服务端用 `GridCommand.Menu` 的 `Items`，Java 标签在 `<f:command>` 内用 `<f:menu>` 包含子命令，JS 用 `menu.items`。可以嵌套。同列的可执行命令名必须唯一，菜单入口不再声明业务动作。[试用悬停菜单](https://fineui.com/core/demo/#/Grid/RowCommandHoverMenu)

### 按行禁用或隐藏

为顶层编辑命令指定 `ConfiguratorFunction="configureEdit"`，Java 写 `configurator-function="configureEdit"`，JS 写 `configurator: configureEdit`。例如表格已有列 ID `EntranceYear`，以下写法只禁用 2008 年入学记录的编辑按钮。

```js
function configureEdit(params) {
    if (Number(params.rowData.values.EntranceYear) === 2008) {
        return { disabled: true, tooltip: '此行不允许编辑' };
    }
}
```

同步返回普通对象，未返回的属性沿用声明。`hidden: true` 隐藏入口。不能借此恢复已禁用或隐藏的命令，也不能替换业务命令、参数、确认信息和事件。菜单入口可配置，子项沿用静态声明。后台仍须校验权限。

需要改链接结构时再用命令的 `RendererFunction`。配置函数先执行，渲染函数收到默认链接 HTML。用 `F.createElementFromHtml(html)` 从可信内容取首个根元素，无元素时返回 `null`。业务文字用 `textContent` 写入，临时节点的事件不会随 HTML 保留。[按行禁用示例](https://fineui.com/core/demo/#/Grid/RowCommandDisableConfig)

### 处理命令事件

Pro、Core RazorForms 和 Java 的行命令参数统一写作 `GridCommandEventArgs`。Core 从 v16.4.1 起提供该类型，已有签名仍可使用。维护 v16.4.0 或更早的 Core 项目时请保留原签名。新旧类型的继承关系和精确类型判断见 [v16.4.1 升级指南](../../upgrade/references/v16.4.1.md)。

行里放“编辑/删除”等按钮，各端共用 `RenderField.Commands` 的客户端命令配置。**Pro/RazorForms/Java 可登记后台命令事件；MVC/RazorPages 通过具名 `rowcommand` 监听器调用明确的 Action/Handler，保持原生参数绑定。**

Core MVC 的列声明示例：

```csharp
F.RenderField().HeaderText("操作").Commands(new GridCommand
{
    CommandName = "Delete",
    Text = "删除",
    ConfirmText = "确定删除？",
    ConfirmTarget = Target.Top
})
```

RazorPages 使用与 RazorForms 相同的 `<Commands>` 标签；监听器与确认提示由共同客户端运行时处理，原生 POST 不恢复控件树或重跑视图。

```aspx
<%-- Pro —— RenderField.Commands + OnRowCommand（Command 只属于 RenderField） --%>
<f:Grid ... OnRowCommand="Grid1_RowCommand">
    <Columns>
        <f:RenderField ColumnID="Actions" HeaderText="操作">
            <Commands>
                <f:Command CommandName="Action1" Text="编辑" />
                <f:Command CommandName="Action3" IconFont="_Close" ConfirmText="确定要删除本行？" ConfirmTarget="Top" />
            </Commands>
        </f:RenderField>
    </Columns>
</f:Grid>
```
```csharp
// Pro —— GridCommandEventArgs（读 e.CommandName / e.RowIndex / e.ColumnIndex）
protected void Grid1_RowCommand(object sender, GridCommandEventArgs e) {
    if (e.CommandName == "Action1" || e.CommandName == "Action3") {
        object[] keys = Grid1.DataKeys[e.RowIndex];
        ShowNotify($"第 {e.RowIndex + 1} 行，命令 {e.CommandName}，ID {keys[0]}");
    }
}
```
```html
<!-- Core-RazorForms —— <Commands> 声明式命令（一列可多个 <f:Command>）+ 服务端 OnRowCommand -->
<f:Grid ... OnRowCommand="Grid1_RowCommand">
    <Columns>
        <f:RenderField HeaderText="操作">
            <Commands>
                <f:Command CommandName="Action1" Text="编辑" />
                <f:Command CommandName="Action3" IconFont="_Close" ConfirmText="确定删除？" ConfirmTarget="Top" />
            </Commands>
        </f:RenderField>
    </Columns>
</f:Grid>
```
```csharp
// Core RazorForms 和 Pro 都从行命令参数读取操作名称和行序号。
protected void Grid1_RowCommand(object sender, GridCommandEventArgs e) {
    ShowNotify($"命令 {e.CommandName}，第 {e.RowIndex + 1} 行");
}
```
```csharp
// Core-MVC —— 客户端渲染按钮 + F.doPostBack 回发自定义参数（非 OnRowCommand）
[HttpPost, ValidateAntiForgeryToken]
public IActionResult Grid1_RowCommand(string rowId, string rowText, int rowIndex, int columnIndex) {
    ShowNotify($"第 {rowIndex + 1} 行，ID {rowId}");
    return UIHelper.Result();
}
// RazorPages: public IActionResult OnPostGrid1_RowCommand(string rowId, string rowText, int rowIndex, int columnIndex)
```

```html
<!-- FineUI.Java（Thymeleaf 方言）—— <f:commands> 声明式命令；服务端事件用 on-row-command -->
<f:grid ... data-key-names="Id,Name" on-row-command="Grid1_RowCommand">
    <f:columns>
        <f:render-field header-text="">
            <f:commands>
                <f:command command-name="Action1" text="编辑"></f:command>
                <f:command command-name="Action3" icon-font="Remove" confirm-text="确定删除？" confirm-target="Top"></f:command>
            </f:commands>
        </f:render-field>
    </f:columns>
</f:grid>
```
```java
// Java 使用相同的行命令参数类型，通过方法读取命令名称和行序号。
public void Grid1_RowCommand(Object sender, GridCommandEventArgs e) {
    Object[] keys = Grid1.getDataKeys().get(e.getRowIndex());
    Notify notify = new Notify();
    notify.setMessage(String.format("第 %d 行，命令 %s，ID %s", e.getRowIndex() + 1, e.getCommandName(), keys[0]));
    notify.show();
    // e.getColumnIndex() 是点击时从零开始的当前可见叶子列位置；隐藏或拖动列后会变化。
}
```
> 纯客户端命令（不回发）：`<f:grid>` 上 `<f:listeners><f:listener event="rowcommand" handler="onGrid1RowCommand">`，JS 签名与 F.js 相同：`function onGrid1RowCommand(event, rowId, rowIndex, columnId, commandName, commandArgument)`。

从 v16.4.1 起，Core RazorForms 和 Java 还可给单个命令指定 `OnClick` / `on-click`。它与表格的 `RowCommand` 共用同一个 `GridCommandEventArgs` 实例。统一事件先执行，若已处理当前操作，设置 `e.Handled = true` 或 `e.setHandled(true)` 即可跳过专用方法。Pro 使用表格的 `RowCommand`。

Core RazorForms 与 Java 的普通无字段行命令列不用为回发设置 `ColumnID` / `column-id`。服务端按本次声明核对命令。判断操作使用 `CommandName`，需要稳定识别业务列时才显式命名并读取 `ColumnID`。两端的 `ColumnIndex` 都是当前可见叶子列从零开始的位置，隐藏列与分组标题不计入，显示的选择列和行扩展列计入，拖动或隐藏后会变化。Pro 的 `ColumnIndex` 取服务器配置中的列序号。

客户端 `rowcommand` listener 签名：`function onGrid1RowCommand(event, rowId, rowIndex, columnId, commandName, commandArgument)`。有服务端 `OnRowCommand` 时，监听器显式返回 `false` 可阻止后续回发。

---

## 4. 行事件（单击 / 双击 / 选中）

v16.4.0 起，`rowclick`、`rowdblclick`、`rowselect` 和 `rowdeselect` 都可读第四参 `columnId`。Pro 和 Core RazorForms 使用事件的 `e.ColumnID`，Java 使用 `e.getColumnID()`。程序选行可能没有列 ID。可直接判断本次点击，不依赖是否启用格选择。

```js
function onGrid1RowClick(event, rowId, rowIndex, columnId) {
    if (columnId === 'Amount') {
        showAmountDetails(rowId);
    }
}
```

兼容 v16.3.x 时，行事件没有第四个参数 `columnId`。只需判断用户是否点击金额列时，给列设置 `ColumnID="Amount"`，普通平面表格可在客户端 `rowclick` 中检查实际点击目标。两个同名函数按目标版本二选一，`showAmountDetails` 是页面提供的业务函数。

```js
function onGrid1RowClick(event, rowId) {
    const amountCell = this.getCellEl(rowId, 'Amount')[0];
    if (amountCell && event.target instanceof Node && amountCell.contains(event.target)) {
        showAmountDetails(rowId);
    }
}
```

若需要将该动作提交后台，可改用明确的行命令，或在适用模式使用一次自定义回发，避免再为同一操作开启后台行单击。`SelectedCell` 只用于读取选择状态。

**C# 事件参数类型按栈不同（重点）：**

```csharp
// Pro —— 启用属性 + 三种不同 EventArgs
// 标签：EnableRowClickEvent="true" OnRowClick="Grid1_RowClick"
protected void Grid1_RowClick(object sender, GridRowClickEventArgs e)   { object[] k = Grid1.DataKeys[e.RowIndex]; }
protected void Grid1_RowSelect(object sender, GridRowSelectEventArgs e) { }   // EnableRowSelectEvent
protected void Grid1_RowDeselect(object sender, GridRowSelectEventArgs e) { } // EnableRowDeselectEvent
```
```csharp
// Core-RazorForms —— 服务端属性 OnRowClick，统一用 GridRowEventArgs
protected void Grid1_RowClick(object sender, GridRowEventArgs e)  { object[] k = Grid1.DataKeys[e.RowIndex]; }
protected void Grid1_RowSelect(object sender, GridRowEventArgs e) { }
```
```csharp
// Core-MVC —— 客户端 .Listener("rowclick","onGrid1RowClick") + F.doPostBack 回发
[HttpPost, ValidateAntiForgeryToken]
public IActionResult Grid1_RowClick(string rowId, string rowText, int rowIndex, string columnText) { return UIHelper.Result(); }
public IActionResult Grid1_RowSelect(string rowId, string rowText, int rowIndex, string columnText, bool isDeselect) { return UIHelper.Result(); }
// RazorPages: OnPostGrid1_RowClick(string rowId, string rowText, int rowIndex, string columnText)
```
```java
// FineUI.Java —— 服务端属性 on-row-click（需 data-key-names），参数 GridRowEventArgs（同 RazorForms）
// 标签：<f:grid data-key-names="Id,Name" on-row-click="Grid1_RowClick">（双击 on-row-double-click，选中 on-row-select）
public void Grid1_RowClick(Object sender, GridRowEventArgs e) {
    int rowIndex = e.getRowIndex();
    Object[] keys = Grid1.getDataKeys().get(rowIndex);
    String columnId = e.getColumnID();   // v16.4.0 起可读本次点击列，旧版请移除此行及下方列信息。
    Notify notify = new Notify();
    notify.setMessage("单击第 " + (rowIndex + 1) + " 行，ID：" + keys[0] + "，列：" + columnId);
    notify.show();
}
```

---

## 5. 行与单元格样式

**整行样式**——F.js/Core 客户端；Pro/RazorForms 亦可服务端：

```javascript
// F.js / Core（RowRendererFunction / RowDataBoundFunction 指向的 JS）
rowRenderer: function (params) {
    if (params.rowData.values.EntranceYear === 2008) {
        params.rowCls = 'color1';
    }
},
rowDataBound: function (rowData) {
    if (rowData.values.EntranceYear === 2008) {
        rowData.cls = 'color1';
    }
}
```
```csharp
// Pro —— 服务端 OnRowDataBound，GridRowEventArgs
protected void Grid1_RowDataBound(object sender, GridRowEventArgs e) {
    var row = e.DataItem as DataRowView;
    if ((int)row["EntranceYear"] == 2008) e.RowCssClass = "color1";       // 整行样式
    e.SetCellCssClass("cGender", "color1");                              // 单元格样式
    // e.RowAttributes["data-color"] = "color1"; e.SetCellAttribute("cGender","data-color","x");
}
// RazorForms 服务端同名事件，但参数是 GridRowDataBoundEventArgs（不是 GridRowEventArgs）：
//   protected void Grid1_RowDataBound(object sender, GridRowDataBoundEventArgs e) { e.RowCssClass = "color1"; }
```
```java
// FineUI.Java —— 服务端 on-row-data-bound，参数 GridRowDataBoundEventArgs（同 RazorForms）
// 标签：<f:grid on-row-data-bound="Grid1_RowDataBound">
public void Grid1_RowDataBound(Object sender, GridRowDataBoundEventArgs e) {
    int year = ((Number) e.getFieldValue("EntranceYear")).intValue();   // 读本行字段值
    if (year == 2008) e.setRowCssClass("color1");                        // 整行样式
    // 客户端方式（同 F.js）：row-renderer-function / row-data-bound-function 设 params.rowCls / rowData.cls
}
```

**单元格样式**（客户端）：在列 `renderer` 内 `params.cellCls = 'special'` / `params.cellAttrs['data-color'] = 'x'`。纯 CSS 命中：`.f-grid-cell-<字段/ColumnID>`。

> MVC/RazorPages 的行样式示例是**客户端** `RowDataBoundFunction`；服务端 `OnRowDataBound` 行样式只有 Pro 与 RazorForms 演示。

---

## 6. 行密度与行高

**行密度**（无静态属性，用 Tool + MenuCheckBox + `setRowDensity`）：

```javascript
// 密度菜单项 click（各栈一致）；取值 small / normal / large / xlarge
function onRowDensityChange(event) {
    F.ui.Grid1.setRowDensity(this.el.attr('data-tag'));
}
```

**固定行高 / 多行行高**：

```javascript
// F.js
{ type: 'Grid', fixedRowHeight: true, rowHeightLines: 3, ... }
```
```aspx
<%-- Pro / Core-TagHelper --%>
<f:Grid ... FixedRowHeight="true" RowHeightLines="3"> ... </f:Grid>
```
```csharp
// Core-MVC（Fluent）
@(F.Grid().FixedRowHeight(true).RowHeightLines(3) ...)
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:grid ... fixed-row-height="true" row-height-lines="3"> ... </f:grid>
```

> 行密度菜单项 click 里 `F.ui.Grid1.setRowDensity(...)`（`small`/`normal`/`large`/`xlarge`）与 F.js 完全相同。
> Pro 另有像素级行高属性（`RowHeight` / `RowHeightCompact` / `RowHeightSmall` / `RowHeightLarge` / `RowHeightLargeSpace`），Core/F.js 示例未用。

---

## 关键约束

1. **行命令统一使用 `GridCommandEventArgs`**。行单击和选择事件在 Pro 分别用 `GridRowClickEventArgs`、`GridRowSelectEventArgs`，Core RazorForms 与 Java 均用 `GridRowEventArgs`。行数据绑定在 Pro 用 `GridRowEventArgs`，Core RazorForms 与 Java 用 `GridRowDataBoundEventArgs`。
2. **行命令的后台入口**：各端共用 `RenderField.Commands` 的客户端配置，`Command` 只属于 `RenderField`。Pro / RazorForms / **Java** 可登记后台命令事件；MVC/RazorPages 使用具名监听器调用明确的 Action/Handler，不恢复 Core RazorForms 的控件状态。
3. **命令弹窗配置**：Pro、Core 三种模式及 **Java** 都可使用列命令的 Window 配置；MVC 使用 `GridCommand` 的 Window 属性，RazorPages/RazorForms 使用 `<f:Command WindowID=…>`，Java 使用 `<f:command window-id=…>`。纯 JS 或需要自定义展示时仍可用具名 `renderer` 配合 `F.ui.Window1.show`。
4. **行扩展列与单元格合并互斥**（见 [advanced.md](advanced.md)）。
5. **行样式服务端事件仅 Pro / RazorForms / Java**（`on-row-data-bound` → `GridRowDataBoundEventArgs`）；MVC/RazorPages 用客户端 `RowDataBoundFunction`。

## See also

- [selection.md](selection.md)：行选择（`rowselect` 与选中读取）
- [columns.md](columns.md)：列渲染 `RendererFunction`（弹窗列/命令列/单元格样式都基于它）
- [advanced.md](advanced.md)：单元格合并（与行扩展互斥）、大数据（固定行高）
- `窗口`：弹窗列用到的 Window 组件
