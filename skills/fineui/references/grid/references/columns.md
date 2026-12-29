# Grid 列配置（Columns）

各写法并列，概念相同、属性名不同；每段为最小代码。

> 列定义属于**前台写法**：**Core-RazorForms 与 Core-RazorPages 的列标签完全一致**（都是 TagHelper），故本文合称 **Core-TagHelper**。两者的差异在数据初始化/事件（见[行选择与回发](selection.md)和[表格分类](../overview.md)），与列定义无关。**Java 的常用列标签使用 kebab-case**（`<f:render-field>` / `<f:row-number-field>` / `<f:render-check-field>`），具体属性以同版 Java 声明为准，文末单列 Java 写法。

## 列类型一览

| 用途 | F.js `columnType` | Pro / Core-TagHelper 标签 | Core-MVC (Fluent API) | Java（Thymeleaf 方言） |
|------|-------------------|---------------------------|------------------------|------------------------|
| 普通渲染列（默认） | `'renderfield'`（默认，可省） | `<f:RenderField>` | `F.RenderField()` | `<f:render-field>` |
| 行号列 | `'rownumberfield'` | `<f:RowNumberField>` | `F.RowNumberField()` | `<f:row-number-field>` |
| 布尔展示列 | `'checkboxfield'` | `<f:RenderCheckField>` | `F.RenderCheckField()` | `<f:render-check-field>` |
| 行展开列 | `'rowexpanderfield'` | Core：`<f:RenderField RenderAsRowExpander="true">` | Core：`F.RenderField().RenderAsRowExpander(true)` | `<f:render-field render-as-row-expander="true">`（见 [row-features.md](row-features.md)） |

本技能只推荐 Pro、Core、Java 能共同表达的列和特性。FineUI.Pro 历史示例中的专属服务端渲染列不作为新代码模板。

---

## 基础列（标题 / 字段 / 宽度）

列宽三选一：`width`（固定）、`flex`/`ExpandUnusedSpace`（占满剩余）、`minWidth`（最小宽）。

### F.js

```javascript
columns: [
    { columnType: 'rownumberfield' },
    { text: '姓名', field: 'Name', width: 120 },
    { text: '性别', field: 'Gender', align: 'center' },
    { text: '所学专业', field: 'Major', flex: 1, minWidth: 150 }
]
```

### Pro（WebForms，aspx）

```aspx
<Columns>
    <f:RowNumberField />
    <f:RenderField ColumnID="Name" DataField="Name" HeaderText="姓名" Width="120px" />
    <f:RenderField ColumnID="Gender" DataField="Gender" HeaderText="性别" TextAlign="Center" />
    <f:RenderField ColumnID="Major" DataField="Major" HeaderText="所学专业" ExpandUnusedSpace="true" MinWidth="150px" />
</Columns>
```

### Core-MVC（Fluent API）

```csharp
.Columns(
    F.RowNumberField(),
    F.RenderField().HeaderText("姓名").DataField("Name").Width(120),
    F.RenderField().HeaderText("性别").DataField("Gender").TextAlign(TextAlign.Center),
    F.RenderField().HeaderText("所学专业").DataField("Major").ExpandUnusedSpace(true).MinWidth(150)
)
```

### Core-TagHelper（RazorForms / RazorPages，列写法相同）

```html
<Columns>
    <f:RowNumberField />
    <f:RenderField HeaderText="姓名" DataField="Name" Width="120" />
    <f:RenderField HeaderText="性别" DataField="Gender" TextAlign="Center" />
    <f:RenderField HeaderText="所学专业" DataField="Major" ExpandUnusedSpace="true" MinWidth="150" />
</Columns>
```

### FineUI.Java（Thymeleaf 方言）

```html
<!-- FineUI.Java（Thymeleaf 方言）：标签/属性 kebab-case，宽度值不带 px -->
<f:columns>
    <f:row-number-field></f:row-number-field>
    <f:render-field header-text="姓名" data-field="Name" width="120"></f:render-field>
    <f:render-field header-text="性别" data-field="Gender" text-align="Center"></f:render-field>
    <f:render-field header-text="所学专业" data-field="Major" expand-unused-space="true" min-width="150"></f:render-field>
</f:columns>
```

---

## 格式化列：日期与数字

C# 三模式用**内置渲染器** `Renderer` + `RendererArgument`（日期 `yyyy-MM-dd`；数字 `N2` 千分位两位小数、`P1` 百分比、`D10` 十进制整数），并配 `FieldType`。F.js 用 `fieldType` + `fieldFormat`（内部走 `F.format.dateRenderer` / `numberRenderer`）。

### F.js

```javascript
columns: [
    { text: '入学日期', field: 'EntranceDate', fieldType: 'date', fieldFormat: 'yyyy-MM-dd' },
    { text: '工资',     field: 'Salary',       fieldType: 'float', fieldFormat: 'n2' }
]
```

### Pro（WebForms，aspx）

```aspx
<f:RenderField ColumnID="EntranceDate" DataField="EntranceDate" HeaderText="入学日期"
    FieldType="Date" Renderer="Date" RendererArgument="yyyy-MM-dd" Width="150px" />
<f:RenderField ColumnID="Salary" DataField="Salary" HeaderText="工资"
    FieldType="Double" Renderer="Number" RendererArgument="N2" Width="150px" />
```

### Core-MVC（Fluent API）

```csharp
F.RenderField().HeaderText("入学日期").DataField("EntranceDate")
    .FieldType(FieldType.Date).Renderer(Renderer.Date).RendererArgument("yyyy-MM-dd").Width(150),
F.RenderField().HeaderText("工资").DataField("Salary")
    .FieldType(FieldType.Double).Renderer(Renderer.Number).RendererArgument("N2").Width(150)
```

### Core-TagHelper（RazorForms / RazorPages）

```html
<f:RenderField HeaderText="入学日期" DataField="EntranceDate" FieldType="Date" Renderer="Date" RendererArgument="yyyy-MM-dd" Width="150" />
<f:RenderField HeaderText="工资" DataField="Salary" FieldType="Double" Renderer="Number" RendererArgument="N2" Width="150" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：属性名 kebab-case，值 Date/Number/N2/yyyy-MM-dd 保持不变 -->
<f:render-field header-text="入学日期" data-field="EntranceDate" field-type="Date" renderer="Date" renderer-argument="yyyy-MM-dd" width="150"></f:render-field>
<f:render-field header-text="工资" data-field="Salary" field-type="Double" renderer="Number" renderer-argument="N2" width="150"></f:render-field>
```

---

## 自定义渲染

v16.4.3 起，行和卡片渲染函数里的 `params.renderer('Name')` 返回可以直接插入元素内容的 HTML 字符串。不要再套 `F.htmlEncode`。判断是否在校用 `params.rowData.values.AtSchool`，避免把显示字符串 `"false"` 当成真值。详见[渲染与编码迁移](../../upgrade/references/v16.4.3.md)。

需要返回自定义 HTML（如链接、彩色标签）时：**F.js 直接写 `renderer` 内联函数**；**C# 三模式用 `RendererFunction` 指向页面内的 JS 函数名**（函数签名同 F.js 的 `renderer`）。

### F.js（内联函数）

```javascript
{
    text: '状态', field: 'Status', width: 100,
    renderer: function (value, params) {
        var color = value === '在职' ? 'green' : 'gray';
        return '<span style="color:' + color + '">' + F.htmlEncode(value ?? '') + '</span>';
    }
}
```

### C# 三模式（RendererFunction 指向 JS 函数）

```aspx
<%-- Pro（WebForms）--%>
<f:RenderField ColumnID="Status" DataField="Status" HeaderText="状态" RendererFunction="renderStatus" />
```
```csharp
// Core-MVC（Fluent API）
F.RenderField().HeaderText("状态").DataField("Status").RendererFunction("renderStatus")
```
```html
<!-- Core-TagHelper（RazorForms / RazorPages）-->
<f:RenderField HeaderText="状态" DataField="Status" RendererFunction="renderStatus" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：renderer-function 指向页面里同名 JS 函数（函数体与 F.js 完全相同，不重复贴） -->
<f:render-field header-text="状态" data-field="Status" renderer-function="renderStatus"></f:render-field>
```
```html
<!-- 页面内定义 JS（各栈通用，Java 放在 layout:fragment="script" 槽内），签名与 F.js renderer 一致 -->
<script>
    function renderStatus(value, params) {
        var color = value === '在职' ? 'green' : 'gray';
        return '<span style="color:' + color + '">' + F.htmlEncode(value ?? '') + '</span>';
    }
</script>
```

> **安全**：渲染函数返回的字符串会作为 HTML 插入单元格，函数内需自行保证内容可信、对不可信数据做转义（见[可信 HTML](../../foundation/references/rawhtml.md)）。

---

## 布尔展示列（只读复选框）

`RenderCheckField` 默认可点击。只展示「是否在校」时，显式设置 `RenderAsStaticField="true"`。行选择框控制选中哪位学生，数据列保存这位学生是否在校。勾选后取值见[表格选择](selection.md)，维护旧版 WebForms 页面时另见 [Pro 复选框列迁移](../../upgrade/references/pro-checkbox-field.md)。

```javascript
// F.js
{ text: '是否在校', field: 'AtSchool', columnType: 'checkboxfield' }
```
```aspx
<%-- Pro（WebForms）--%>
<f:RenderCheckField ColumnID="AtSchool" DataField="AtSchool" HeaderText="是否在校" RenderAsStaticField="true" />
```
```csharp
// Core-MVC（Fluent API）
F.RenderCheckField().HeaderText("是否在校").DataField("AtSchool").RenderAsStaticField(true)
```
```html
<!-- Core-TagHelper（RazorForms / RazorPages）-->
<f:RenderCheckField HeaderText="是否在校" DataField="AtSchool" RenderAsStaticField="true" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：render-as-static-field="true" 表示只读展示（不可编辑） -->
<f:render-check-field header-text="是否在校" data-field="AtSchool" render-as-static-field="true"></f:render-check-field>
```

---

## 固定（锁定）列

F.js：`lockable`（允许锁定）+ `locked`（当前锁定）。C# 三模式：`EnableLock` + `Locked`。

```javascript
// F.js
{ text: '姓名', field: 'Name', lockable: true, locked: true }
```
```aspx
<%-- Pro（WebForms）--%>
<f:RenderField ColumnID="Name" DataField="Name" HeaderText="姓名" EnableLock="true" Locked="true" />
```
```csharp
// Core-MVC（Fluent API）
F.RenderField().HeaderText("姓名").DataField("Name").EnableLock(true).Locked(true)
```
```html
<!-- Core-TagHelper（RazorForms / RazorPages）-->
<f:RenderField HeaderText="姓名" DataField="Name" EnableLock="true" Locked="true" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：列锁定需 Grid 上 allow-column-locking="true"（见 advanced.md） -->
<f:render-field header-text="姓名" data-field="Name" enable-lock="true" locked="true"></f:render-field>
```

---

## F.js 列属性速查（`FineUI.GridColumn`）

| 属性 | 类型/可选值 | 说明 | C# 对照 |
|------|------------|------|---------|
| `text` | string | 列标题 | `HeaderText` |
| `field` | string | 数据字段 | `DataField` |
| `columnId` | string | 列标识符 | `ColumnID` |
| `width` / `flex` / `minWidth` / `maxWidth` | number | 列宽 | 同名（Pro 带 `px`） |
| `align` / `headerAlign` | left/right/center | 单元格/表头对齐 | `TextAlign` / `HeaderTextAlign` |
| `fieldType` | string/int/float/double/boolean/date | 字段类型 | `FieldType` |
| `fieldFormat` | string | 格式串（配合 fieldType 自动渲染） | `FieldFormat` |
| `renderer` | function(value, params) | 自定义渲染 | `RendererFunction`（JS 函数名） |
| `sortable` / `sortField` | boolean / string | 排序 | `SortField` |
| `lockable` / `locked` | boolean | 允许/当前锁定 | `EnableLock` / `Locked` |
| `hidden` | boolean | 隐藏（仍加载） | `Hidden` |
| `editable` / `editor` | boolean / Field | 单元格编辑 | 见 [editing.md](editing.md) |
| `columnType` | renderfield/rownumberfield/checkboxfield/rowexpanderfield | 列类型 | 对应列标签 |
| `summaryType` / `summaryRenderer` | sum、min、max、count、avg / fn | 合计行 | 见 [summary.md](summary.md) |
| `sortable` / `sorter` | boolean / fn | 排序 | 见 [sorting.md](sorting.md) |
| `filter` | boolean / object | 表头过滤 | 见 [filter.md](filter.md) |

> **Java 命名**：上表「C# 对照」列的属性名转 kebab-case 即 Java 标签属性名（`HeaderText`→`header-text`、`DataField`→`data-field`、`FieldType`→`field-type`、`RendererFunction`→`renderer-function`、`ExpandUnusedSpace`→`expand-unused-space`…），值（`Int`/`Date`/`N2`…）保持不变。**服务端动态建列**时用 Java Bean：`new RenderField()` + `setHeaderText(...)`/`setDataField(...)`/`setFieldType(FieldType.Int)`/`setRendererFunction(...)`，加进 `Grid1.addColumn(col)`（详见 [header.md](header.md) §7）。

## See also

- [selection.md](selection.md)：整行复选框选择（与布尔展示列不同）
- [header.md](header.md)：表头选项、多表头、动态创建列
- [sorting.md](sorting.md) · [summary.md](summary.md) · [filter.md](filter.md)：列的排序 / 合计 / 过滤
- `表单` 技能：单元格编辑器（`editor`）用到表单字段
