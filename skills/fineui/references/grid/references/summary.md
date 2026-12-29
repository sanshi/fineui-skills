# Grid 合计行（Summary Row）

合计行可放在表格底部或顶部。浏览器按已加载的数据计算，后台可提供当前页或全部记录的合计。

> 这里是"整表页脚合计"。**分组内的小计**是另一套 `RowGroup*` 属性，见 [row-group.md](row-group.md)。

## 概念 → 各写法属性名对照

| 概念 | F.js | Pro (WebForms) | Core-MVC (Fluent) | Core-TagHelper | Java（Thymeleaf 方言） |
|------|------|----------------|-------------------|----------------|------------------------|
| 开启合计 | `summary: true` | `EnableSummary="true"` | `.EnableSummary(true)` | `EnableSummary="true"` | `enable-summary="true"` |
| 位置 | `summaryPosition:'bottom'` | `SummaryPosition="Bottom"` | `.SummaryPosition(SummaryPosition.Bottom)` | `SummaryPosition="Bottom"` | `summary-position="Bottom"` |
| 列合计类型 | 列 `summaryType:'sum'` | `SummaryType="Sum"` | `.SummaryType(SummaryType.Sum)` | `SummaryType="Sum"` | 列 `summary-type="Sum"` |
| 合计格式参数 | 列 `summaryTypeArgument:'N2'` | `SummaryTypeArgument="N2"` | `.SummaryTypeArgument("N2")` | `SummaryTypeArgument="N2"` | 列 `summary-type-argument="N2"` |
| 标签文本单元格 | 列 `summaryText:'合计：'` | `SummaryText="合计："` | `.SummaryText("合计：")` | `SummaryText="合计："` | 列 `summary-text="合计："` |
| 自定义渲染 | 列 `summaryRenderer: fn` | `SummaryRendererFunction="fn名"` | `.SummaryRendererFunction("fn名")` | `SummaryRendererFunction="fn名"` | 列 `summary-renderer-function="fn名"` |
| 服务端合计（1 行） | 服务端数据 | `Grid1.SummaryData = JObject` | `.SummaryData(ViewBag...)` | `SummaryData="@ViewBag..."` | `Grid1.setSummaryData(Map)` |
| 服务端合计（多行） | 服务端数据 | `Grid1.SummaryDataArray = JArray` | `.SummaryDataArray(ViewBag...)` | `ViewBag...` | `Grid1.setSummaryDataArray(List<Map>)` |
| 多行合计行数 | `summaryRowCount: 2` | `SummaryRowCount="2"` | `.SummaryRowCount(2)` | `SummaryRowCount="2"` | `summary-row-count="2"` |

`SummaryPosition` 取值：`Flow`（随行滚动）/ `Top`（浮动顶部）/ `Bottom`（浮动底部）。

---

## 1. 客户端合计（前端按已加载行算）

启用 `EnableSummary`，给列指定 `SummaryType`，不传后台合计数据。支持 `Sum`、`Min`、`Max`、`Count`、`Avg`，JS 使用小写名称。

```javascript
// F.js
{ type: 'Grid', summary: true, summaryPosition: 'bottom',
  columns: [
      { text: '所学专业', field: 'Major', summaryText: '合计：' },
      { text: '学费', field: 'Fee', fieldType: 'int', summaryType: 'sum' },
      { text: '学杂费', field: 'ExtraFee', fieldType: 'int', summaryType: 'sum' }
  ] }
```
```aspx
<%-- Pro / Core-TagHelper --%>
<f:Grid ... EnableSummary="true" SummaryPosition="Bottom">
    <Columns>
        <f:RenderField ColumnID="Major" DataField="Major" HeaderText="所学专业" SummaryText="合计：" />
        <f:RenderField ColumnID="Fee" DataField="Fee" FieldType="Int" HeaderText="学费" SummaryType="Sum" />
        <f:RenderField ColumnID="ExtraFee" DataField="ExtraFee" FieldType="Int" HeaderText="学杂费" SummaryType="Sum" />
    </Columns>
</f:Grid>
```
```csharp
// Core-MVC（Fluent）—— 平均 + 格式化保留 2 位
F.RenderField().HeaderText("学费").DataField("Fee").FieldType(FieldType.Float).SummaryType(SummaryType.Avg).SummaryTypeArgument("N2")
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：不给合计数据即客户端算 -->
<f:grid ... enable-summary="true" summary-position="Bottom">
    <f:columns>
        <f:render-field header-text="所学专业" data-field="Major" column-id="Major" summary-text="合计："></f:render-field>
        <f:render-field header-text="学费" data-field="Fee" summary-type="Sum"></f:render-field>
        <f:render-field header-text="学杂费" data-field="ExtraFee" summary-type="Sum"></f:render-field>
    </f:columns>
</f:grid>
```

从 v16.4.3 起，10、空、20、0 的记录数是 4，平均值是 10。空白、布尔值、`"12件"` 和 `"1,200"` 跳过，完整数字字符串可参与计算。全空时合计为 0，最小值、最大值、平均值留空。需要按所有行分摊时显式补零或自定义计算。[查看空值示例](https://fineui.com/core/demo/#/Grid/SummaryEmptyValues)

---

## 2. 服务端合计

服务端计算好每列的合计值，赋给 `SummaryData`（单行 `JObject`）或 `SummaryDataArray`（多行 `JArray`）。

```csharp
// Pro / RazorForms —— 单行合计（JObject，key = 列的 DataField）
JObject summary = new JObject();
summary.Add("Fee", feeTotal.ToString("F2"));
summary.Add("ExtraFee", extraFeeTotal.ToString("F2"));
Grid1.SummaryData = summary;
```
```csharp
// Core-MVC / RazorPages —— 通过 ViewBag 传入，View 里 .SummaryData(ViewBag.Grid1SummaryData)
// Controller: ViewBag.Grid1SummaryData = GetSummaryData(GetDataTable2());
```
```java
// FineUI.Java —— 单行合计：Map（key = 列的 data-field），Page_Load 里设一次即“全部合计”
Map<String, Object> summary = new LinkedHashMap<>();
summary.put("Fee", String.format("%.2f", feeTotal));
summary.put("ExtraFee", String.format("%.2f", extraFeeTotal));
Grid1.setSummaryData(summary);
```

**当前页合计 vs 全部合计**：
- **全部合计**：对全量数据算一次（不随翻页变）。
- **当前页合计**：在翻页处理器里**按当前页数据重算** `SummaryData`。

```csharp
// Core-MVC —— 当前页合计：翻页时重算
public IActionResult Grid1_PageIndexChanged(string[] Grid1_fields, int Grid1_pageIndex) {
    var grid1 = UIHelper.Grid("Grid1");
    grid1.RecordCount(DataSourceUtil.GetTotalCount());
    var dataSource = DataSourceUtil.GetPagedDataTable(Grid1_pageIndex, 5);
    grid1.DataSource(dataSource, Grid1_fields);
    grid1.SummaryData(GetSummaryData(dataSource));   // 用当前页数据重算
    return UIHelper.Result();
}
```
```java
// FineUI.Java —— 当前页合计：翻页 void 处理器里按当前页数据重算 SummaryData
public void Grid1_PageIndexChanged(Object sender, GridPageEventArgs e) {
    Grid1.setRecordCount(DataSourceUtil.count());
    List<Map<String, Object>> pageData = DataSourceUtil.paged(Grid1.getPageIndex(), Grid1.getPageSize());
    Grid1.setDataSource(pageData);
    Grid1.setSummaryData(getSummaryData(pageData));   // 用当前页数据重算
    Grid1.dataBind();
}
```

---

## 3. 多行合计 + 自定义渲染

多行合计可设置 `SummaryRowCount="3"`，通过 `SummaryRendererFunction` 分行返回结果。回调接收 `(summaryRowIndex, cellValue, params)`。调用 `calcSummaryValue` 时传列 ID、合计类型和可选的格式。

从 v16.4.3 起，改写后的返回值按 HTML 输出。拼接业务文字时先编码，例如 `return '合计：' + F.htmlEncode(cellValue ?? '')`。无回调、未返回值或返回原值时按列的 `EncodeText` 处理。

```javascript
// F.js —— 3 行分别显示 最小/最大/平均
{ type: 'Grid', summary: true, summaryPosition: 'bottom', summaryRowCount: 3,
  columns: [{ text: '学费', field: 'Xuefei', fieldType: 'int', summaryRenderer: xuefeiSummaryRenderer }] }

function xuefeiSummaryRenderer(summaryRowIndex) {
    var grid1 = this;
    if (summaryRowIndex === 0) {
        return grid1.calcSummaryValue('Xuefei', 'min');
    }
    if (summaryRowIndex === 1) {
        return grid1.calcSummaryValue('Xuefei', 'max');
    }
    return grid1.calcSummaryValue('Xuefei', 'avg', 'N2');
}
```
```csharp
// Core-MVC —— 多行 + 服务端多行数据
@(F.Grid().EnableSummary(true).SummaryPosition(SummaryPosition.Bottom).SummaryRowCount(2)
    .Columns(F.RenderField().HeaderText("学费").DataField("Fee").SummaryRendererFunction("feeSummaryRenderer"))
    .SummaryDataArray(ViewBag.Grid1SummaryDataArray))
```
```csharp
// Pro —— 多行服务端数据（JArray，每行一个 JObject）
JArray summaryArray = new JArray();
summaryArray.Add(CalcSummaryRow(currentPageTable, "当前页合计："));
summaryArray.Add(CalcSummaryRow(DataSourceUtil.GetDataTable2(), "全部合计："));
Grid1.SummaryDataArray = summaryArray;
```
```java
// FineUI.Java —— 多行服务端数据（List<Map>，每行一个 Map；配 summary-row-count 或按 List 大小）
List<Map<String, Object>> array = new ArrayList<>();
array.add(calcSummaryRow(pagedRows, "当前页合计："));   // 第一行：当前页合计（翻页处理器里重算）
array.add(calcSummaryRow(allRows, "全部合计："));        // 第二行：全部合计
Grid1.setSummaryDataArray(array);
// 列上自定义渲染：summary-renderer-function="fn名"，函数签名 (summaryRowIndex, cellValue, params) 同 F.js
```

> 合计行的多行样式（不同行不同底色）靠 CSS 行选择器 `.f-grid-row-summary:first-child` / `:nth-child(2)` 与单元格 `params.cellCls`。

---

## 关键约束

1. **客户端 vs 服务端**：设了列 `SummaryType` 且不给合计数据 = 客户端算；给 `SummaryData`/`SummaryDataArray`（Java `setSummaryData(Map)`/`setSummaryDataArray(List<Map>)`）= 服务端算。**Java 合计数据是 `Map`/`List<Map>`，不是 JObject/JArray。**
2. **保留零值**。用 `value ?? ''` 显示结果。用 `value || ''` 会把 0 也变成空白。
3. **当前页合计要在翻页处理器重算** `SummaryData`；全部合计算一次即可。
4. **浮动位置** `SummaryPosition`：`Top`/`Bottom` 浮动固定，`Flow` 随行滚动。
5. **整表合计 ≠ 分组小计**：分组内小计是 `RowGroupSummary*`（[row-group.md](row-group.md)）。

## See also

- [data-loading.md](data-loading.md)：分页（当前页合计要配合翻页事件）
- [row-group.md](row-group.md)：分组内小计
