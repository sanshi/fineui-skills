# Grid 高级功能（列锁定 / 拖拽排序 / 单元格合并 / 大数据）

列锁定、拖拽排序、合并与大数据按各自的创建开关启用。v16.2.0 企业版普通 Grid 支持行拖拽；持久化列或行顺序由业务处理。

## 概念 → 各写法属性名对照

| 概念 | F.js | Pro (WebForms) | Core-MVC (Fluent) | Core-TagHelper | Java（Thymeleaf 方言） |
|------|------|----------------|-------------------|----------------|------------------------|
| 启用列锁定 | `columnLocking: true` | `AllowColumnLocking="true"` | `.AllowColumnLocking(true)` | `AllowColumnLocking="true"` | `allow-column-locking="true"` |
| 允许锁到右侧 | `columnLockingRight: true` | `ColumnLockingRight="true"` | `.ColumnLockingRight(true)` | `ColumnLockingRight="true"` | `column-locking-right="true"` |
| 列可锁 / 初始锁 | 列 `lockable` / `locked` | `EnableLock` / `Locked` | `.EnableLock().Locked()` | `EnableLock` / `Locked` | `enable-lock` / `locked` |
| 列锁到右侧 | 列 `lockedPosition:'right'` | `LockedPosition="Right"` | `.LockedPosition(LockedPosition.Right)` | `LockedPosition="Right"` | `locked-position="Right"` |
| 启用列拖拽 | `columnMoving: true` | `EnableColumnMove="true"` | `.EnableColumnMove(true)` | `EnableColumnMove="true"` | `enable-column-move="true"` |
| 启用行拖拽（v16.2.0 企业版） | `rowMoving: true` | `EnableRowMove="true"` | `.EnableRowMove(true)` | `EnableRowMove="true"` | `enable-row-move="true"` |
| 启用大数据 | `bigData: true` | `EnableBigData="true"` | `.EnableBigData(true)` | `EnableBigData="true"` | `enable-big-data="true"` |

---

## 1. 列锁定（Column Locking）

Grid 级开 `AllowColumnLocking`（**不是 `EnableLock`**），列级用 `EnableLock`（可锁）+ `Locked`（初始锁）。右侧锁定需 Grid `ColumnLockingRight="true"` + 列 `LockedPosition="Right"`。

```javascript
// F.js —— 左锁两列 + 一列锁右侧
{ type: 'Grid', columnLocking: true, columnLockingRight: true,
  columns: [
      { text: '姓名', field: 'Name', lockable: true, locked: true },
      { text: '入学年份', field: 'EntranceYear', lockable: true, locked: true, lockedPosition: 'right' }
  ] }
```
```aspx
<%-- Pro / Core-TagHelper --%>
<f:Grid ... AllowColumnLocking="true" ColumnLockingRight="true">
    <Columns>
        <f:RenderField DataField="Name" HeaderText="姓名" EnableLock="true" Locked="true" />
        <f:RenderField DataField="EntranceYear" HeaderText="入学年份" EnableLock="true" Locked="true" LockedPosition="Right" />
    </Columns>
</f:Grid>
```
```csharp
// Core-MVC（Fluent）
@(F.Grid().AllowColumnLocking(true).ColumnLockingRight(true)
    .Columns(F.RenderField().HeaderText("姓名").DataField("Name").EnableLock(true).Locked(true)) ...)
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:grid ... allow-column-locking="true" column-locking-right="true">
    <f:columns>
        <f:render-field data-field="Name" header-text="姓名" enable-lock="true" locked="true"></f:render-field>
        <f:render-field data-field="EntranceYear" header-text="入学年份" enable-lock="true" locked="true" locked-position="Right"></f:render-field>
    </f:columns>
</f:grid>
```

> 列锁定可与**行展开、多表头、合计行**共存，无需额外属性——同时配置即可。

---

自 v16.4.0 起，未开启锁列时调用 `lockColumn` 或 `unlockColumn` 会保留已有配置，且不触发事件。初始位置在列上配置 `locked`、`lockedPosition`。

## 2. 列拖拽排序（Column Move）

v16.4.0 企业版可在已有列移动和列菜单上开启 `EnableHeaderMenuMove`（JS `columnMenuMove`，Java `enable-header-menu-move`），菜单向左或向右移动一列。移动范围限同组和同一锁定区域，仍触发 `columnmove`。

Grid 开 `EnableColumnMove="true"`（F.js `columnMoving: true`）。列顺序变化触发客户端 `columnmove` 事件，**没有内置服务端事件**——要持久化顺序得自定义回发。

```javascript
// Pro、Core RazorForms 和 Java 的平面列示例。只提交列 ID，后台须校验权限和顺序。
function onGrid1ColumnMove(event, targetColumnId, sourceColumnId, operation) {
    const columnIds = this.columns.map(column => column.columnId);
    F.customEvent('Grid1_ColumnMove', { columnIds: columnIds });
}
```
```aspx
<%-- Pro / Core-TagHelper —— 监听 columnmove --%>
<f:Grid ... EnableColumnMove="true">
    <Listeners><f:Listener Event="columnmove" Handler="onGrid1ColumnMove" /></Listeners>
</f:Grid>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）—— 监听 columnmove（handler 的 JS 体同 F.js，不重复贴）-->
<f:grid ... enable-column-move="true">
    <f:listeners><f:listener event="columnmove" handler="onGrid1ColumnMove" /></f:listeners>
</f:grid>
```

**服务端保存和恢复列顺序**

1. Pro、Core RazorForms、Java 在 `Page_CustomEvent` 中匹配 `Grid1_ColumnMove`。上例发送 `{"columnIds":["Amount","OrderNo"]}`，只包含平面表格的列 ID。Pro 和 Core RazorForms 从 `e.EventArgumentsAsJObject["columnIds"]` 取数组。Java 用 `e.getEventName()` 判断名称，将 `e.getArgument()` 的完整 JSON 按对象解析后读取 `columnIds`。
2. 以当前用户有权使用的列为准。若只允许 `OrderNo` 和 `Amount` 两列整体换序，接受两个不同 ID 组成的完整排列，拒绝未知列、重复列、缺列及非字符串值。存在分组或锁列时还要校验移动范围。保存时按用户和表格区分配置。官方示例的 `Session.SetObject` 和 `session()` 由示例项目提供，业务项目可直接使用自己的存储方式。
3. 重新打开页面，在表格列就绪后按保存顺序从 0 编号。Core RazorForms 和 Pro 通过 `Grid1.FindColumn(columnId)` 找到列后设置 `ColumnOrder`，Java 用 `Grid1.findColumn(columnId)` 和 `setColumnOrder(order)`。先按当前权限和列定义复核，配置过期时恢复默认顺序。上例应先显示金额，再显示订单号。
4. 如果还要恢复列宽和显隐，另监听 `columnresize`、`columnhide`、`columnshow`，把提交格式和后台解析同时改为带 ID、宽度和显隐的对象数组。

> 只允许同组内移动：Core 设置 `EnableColumnMove="true" EnableSameGroupColumnMove="true"`；Java 设置 `enable-column-move="true" enable-same-group-column-move="true"`。表头有分组时，限制按直接父分组判断。

---

## 3. 行拖拽排序（Row Move）

Pro/Core/Java 企业版普通 Grid 从 v16.2.0 起在创建时开启 `EnableRowMove=true`，F.js 对应 `rowMoving: true`，Java 为 `enable-row-move="true"` 或 `setEnableRowMove(true)`。默认关闭，已有实例不支持动态切换开关。用户拖动最左侧独立手柄列，落点以主题色横线显示。

`rowmove` 在浏览器完成重排后触发，签名如下。此时 `this.data` 已是新的行顺序，事件本身不自动保存数据库。

```javascript
function onRowMove(event, sourceRowId, targetRowId, position) {
    const rowIds = this.data.map(row => row.id);
    console.log('当前顺序', rowIds);
}
```

Pro、Core RazorForms 和 Java 可在保存按钮中调用 `F.customEvent('Grid1_RowSort', { rowIds: rowIds })`，由 `Page_CustomEvent` 校验行 ID、权限及完整性后保存。纯 JS 页面通过自己的业务请求或本地存储保存顺序。Core MVC/RazorPages 用明确的业务事件地址提交；不要直接照搬这些模式不具备的页面级自定义事件。若希望用户确认后保存，可让监听器只显示顺序，由“保存”按钮提交。

内存分页限当前页。存在有效列排序、启用过滤、整行编辑、行扩展、行分组、卡片、大数据、延迟渲染或数据库分页时会暂停拖拽。v16.2.0 和 v16.3.x 的单元格编辑、树表格同样暂停拖拽。

### v16.4.0 企业版的编辑和树表格拖动

- 单元格编辑表格按下手柄先完成当前输入，校验失败时继续编辑。拖动只改变顺序，保存时将[字段修改](editing.md)与按主键排列的行顺序一起提交，成功后再接受修改。
- 树表格默认只允许同级排序。开启 `AllowRowReparent`（JS `allowRowReparent`，Java `allow-row-reparent`）后可移动整棵子树。目标边缘表示 `before/after`，目录中央 `append` 表示追加为子项。已加载的折叠目录可直接追加，未加载的目录先展开加载。
- 树表格 `beforerowmove(event, sourceId, targetId, position, oldParentId, newParentId)` 在预览和松手时都可能执行，返回 `false` 拒绝，不在此处写库。完成后的 `rowmove` 同样提供六个参数，根层父 ID 为 `null`。普通平面表格仍使用前四参。保存时校验归属、可写范围、重复节点和父子循环，保留折叠分支中的后代。

[行拖拽与保存示例](https://fineui.com/core/demo/#/GridMove/RowSort)

---

## 4. 单元格合并（Merge）

**合并全是客户端 Grid 方法，在 `dataload` 监听器里调用；没有服务端合并属性。** 各栈方法名与参数一致，只是监听器接线语法不同。通常配 `EnableColumnLines="true"` 显竖线。

| 方法 | 作用 |
|------|------|
| `mergeCells([{ rowId, columnId, rowspan, colspan }])` | 手动指定单元格合并，可跨行(`rowspan`)**且跨列**(`colspan`) |
| `mergeColumns(['Major','Group','LogTime'])` | 对每列把上下相邻、值相同的单元格**纵向**合并 |
| `mergeColumns([...], { depends: true })` | 后列合并依赖前列是否已合并 |

```javascript
// F.js —— dataload 里调用（Pro/Core 用 <Listeners><f:Listener Event="dataload" .../>）
listeners: {
    dataload: function (event) {
        this.mergeCells([
            { rowId: 'R1', columnId: 'EntranceYear', rowspan: 3 },
            { rowId: 'R9', columnId: 'Group1', rowspan: 4, colspan: 2 }   // 跨行且跨列
        ]);
        // 或按列纵向合并相同值：this.mergeColumns(['Major', 'Group', 'LogTime']);
    }
}
```

```html
<!-- FineUI.Java（Thymeleaf 方言）：dataload 监听 + 客户端方法（JS 与 F.js 完全相同，不重复贴） -->
<f:grid id="Grid1" ... enable-column-lines="true">
    <f:columns> ... </f:columns>
    <f:listeners><f:listener event="dataload" handler="onGridDataLoad"></f:listener></f:listeners>
</f:grid>
<!-- script 槽：function onGridDataLoad(event){ this.mergeCells([...]); }（或 this.mergeColumns(['Major','Group']);） -->
```

> **`mergeCells`（手动、可跨列）≠ `mergeColumns`（自动、按列纵向）**。**单元格合并与行扩展列不能同时用**（行扩展时每行是独立 `<table>`）。Core 有独立 `GridMerge` 示例区；Java 对应 `grid-merge/` 目录（`cells.html` / `columns.html`），合并均为客户端方法，无服务端属性。

---

## 5. 大数据表格（Big Data，虚拟化）

海量行虚拟渲染。开 `EnableBigData="true"` + `FixedRowHeight="true"`（固定行高是前提）+ 通常隐藏分页栏 `PagingToolbarVisible="false"`，可开行提示 `EnableBigDataRowTip="true"`。**各栈（含 Java）都有大数据示例，不是 Pro 专属。**

```javascript
// F.js —— 万级数据
{ type: 'Grid', bigData: true, pagingToolbarVisible: false, bigDataRowTip: true,
  columns: [ ... ], idField: 'Id', dataUrl: './data_bigdata_1000.txt' }
// 大数据 + 分页：再加 paging: true, pageSize: 120
```
```aspx
<%-- Pro / Core-TagHelper --%>
<f:Grid ID="Grid1" runat="server" Height="500px" EnableBigData="true" FixedRowHeight="true"
        EnableBigDataRowTip="true" PagingToolbarVisible="false"> <Columns> ... </Columns> </f:Grid>
```
```csharp
// Core-MVC（Fluent）
@(F.Grid().EnableBigData(true).FixedRowHeight(true).EnableBigDataRowTip(true).PagingToolbarVisible(false) ...)
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：网址数据源用 data-url；大数据 + 分页再加 allow-paging + page-size -->
<f:grid id="Grid1" height="500" data-url="/grid-big-data/big-data-url-data?total=10000&amp;type=simple"
        enable-big-data="true" fixed-row-height="true" enable-big-data-row-tip="true" paging-toolbar-visible="false">
    <f:columns> ... </f:columns>
</f:grid>
```

固定行高并给表格明确的可视高度。大数据按视口加载行元素，`EnableDelayRender`（JS `delayRender`）分批渲染已加载的行。前者生效时会关闭后者。需要等待延迟渲染补齐再读行元素时调用 `grid.waitForDelayRender(callback)`，普通表格立即执行回调。大数据模式中离屏行可能没有 DOM，按 ID 和行数据处理。

---

## 关键约束

1. **Grid 级 vs 列级锁定名字不同**：Grid `AllowColumnLocking`（Java `allow-column-locking`）；列 `EnableLock`+`Locked`（Java `enable-lock`+`locked`）。别互换。
2. **区分手柄和按钮**。拖动用 `EnableRowMove` 和 `rowmove`，按钮移动用 `moveRowUp/moveRowDown`。列拖动监听 `columnmove(event, targetColumnId, sourceColumnId, operation)`。Core MVC 和 RazorPages 分别用明确的 Action 和 Handler 保存，纯 JS 由业务自行保存。
3. **合并是客户端方法**：`mergeCells`（手动跨行列）/ `mergeColumns`（自动纵向），在 `dataload` 里调，无服务端属性；与行扩展列互斥。
4. **大数据前提是固定行高**。涉及编辑或填充时，以目标版支持的组合和离屏行实测为准。

## See also

- [columns.md](columns.md)：列锁定基础属性；[header.md](header.md)：多表头（同组列拖拽）
- [row-features.md](row-features.md)：行扩展列（与合并互斥）、行高
- [row-group.md](row-group.md) / [tree-grid.md](tree-grid.md)：大数据不支持的两类
