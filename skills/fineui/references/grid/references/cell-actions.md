# Grid 行选择、格选择和批量操作

v16.4.0 起，**行选择**决定批量操作处理哪些记录，**当前格**标记起点，**选区**用于处理一个或多个矩形。行选择和单格选择可独立使用，框选、行头、统计、剪贴板、填充和单元格菜单属于企业版能力。旧项目先看[选择开关迁移](../../upgrade/references/v16.4.md)。

## 用任务决定开关

| 任务 | Pro / Core | F.js | Java 标签 |
| --- | --- | --- | --- |
| 勾选业务行 | `EnableRowSelection`、`EnableCheckBoxSelect` | `enableRowSelection`、`checkboxSelect` | `enable-row-selection`、`enable-check-box-select` |
| 仅通过复选框选行 | `CheckBoxSelectOnly` | `checkboxSelectOnly` | `check-box-select-only` |
| 选中单元格 | `EnableCellSelection` | `enableCellSelection` | `enable-cell-selection` |
| 选择方式 | `CellSelectionMode` | `cellSelectionMode` | `cell-selection-mode` |
| 固定行号和宽度 | `EnableRowHeader`、`RowHeaderWidth` | `rowHeader`、`rowHeaderWidth` | `enable-row-header`、`row-header-width` |
| 底部数量和统计 | `ShowSelectionMessage`、`EnableCellRangeStatistics` | `showSelectionMessage`、`cellRangeStatistics` | `show-selection-message`、`enable-cell-range-statistics` |

默认允许选行。未指定格开关和模式且没有旧设置时，单元格编辑表格选单格，只读表格不选格。模式默认 `Single`。`Range` 只保留一个矩形，`Multiple` 可按 Ctrl（macOS 用 ⌘）追加或扣除。模式使用 JS 小写值，服务端用枚举名。显式模式会开启格选择，明确的 `false` 优先。需要区分点击列和选中格时读[行事件](row-features.md)。

## 可运行的行格并用示例

在已初始化的纯 JS 页面放置 `<div id="orders"></div>`，使用全量包或依次加载 `shared`、`grid` 和 `grid.cellselection`。勾选一行，再点金额列头空白，应保留 1 条记录，选中 3 格，2 个数值合计 240、平均 120。

```js
F.ready(function () {
    F.create({
        type: 'Grid',
        id: 'Grid1',
        renderTo: '#orders',
        idField: 'Id',
        enableRowSelection: true,
        checkboxSelect: true,
        checkboxSelectOnly: true,
        enableCellSelection: true,
        cellSelectionMode: 'multiple',
        rowHeader: true,
        showSelectionMessage: true,
        cellRangeStatistics: true,
        cellCopy: true,
        columns: [
            { field: 'Id', columnId: 'Code', text: '订单号' },
            { field: 'Amount', columnId: 'Amount', text: '金额', fieldType: 'double' }
        ],
        data: [
            { Id: '00105', Amount: 0 },
            { Id: '00118', Amount: 240 },
            { Id: '00120', Amount: null }
        ]
    });
});
```

- 可按 Shift 扩选，方向键和 Tab 在允许的格间移动。编辑器内沿用编辑导航。行头默认关闭，开启后固定在左边，可与 `RowNumberField` 并存，不占业务列。拖动行号选多行，点左上角选本页可见业务列及本页数据。点击列名仍按菜单和排序规则处理。
- 列头空白、列菜单、左上角及表头高亮可分别由 `EnableColumnHeaderCellSelection`、`EnableHeaderMenuCellSelection`、`EnableWholePageCellSelection`、`HighlightCellSelectionHeaders` 控制。对应 JS 是 `columnHeaderCellSelection`、`columnMenuCellSelection`、`wholePageCellSelection`、`highlightCellSelectionHeaders`。未配置时按模式决定，左上角还需要行头。`Multiple` 可从列菜单追加整列。
- `selectionMessageRenderer(selectedRowCount, selection)` 的第二参有 `showRowCount`、`cellCount`、`numericCount`、`sum`、`average`。统计取数值列的原值，零计入，空值和文本跳过。无数值时合计 0、平均 `null`。默认显示最多两位小数，回调取得未舍入值。

## 读取选区

客户端监听 `cellrangechange(event, ranges)` 或调用 `grid.getSelectedCellRanges()`。例如从第二行金额向上框选到第一行订单号，起选格仍是第二行金额，矩形成员按画面顺序排列。

```json
[
    { "rowIds": ["00105", "00118"], "columnIds": ["Code", "Amount"] }
]
```

| 模式 | 创建、提交和读取 |
| --- | --- |
| Pro / Core RazorForms | Grid 设 `DataIDField="Id" EnableCellSelection="true" CellSelectionMode="Range"`，为业务列指定 `ColumnID`。后台按钮事件中读 `Grid1.SelectedCell`、`Grid1.SelectedCellRanges`。每块使用 `RowIDs`、`ColumnIDs`。 |
| Core MVC | `.EnableCellSelection(true).CellSelectionMode(CellSelectionMode.Range)`，按钮 `.OnClick(Url.Action("btnReadSelection_Click"), "Grid1")`，Action 接收 `GridCellRange[] Grid1_selectedCellRanges, string[] Grid1_selectedCell`。 |
| Core RazorPages | 标签设置同上，按钮用 `OnClick="@Url.Handler("btnReadSelection_Click")" OnClickFields="Grid1"`，`OnPostBtnReadSelection_Click` 接收同名参数。 |
| Java | `data-id-field="Id" enable-cell-selection="true" cell-selection-mode="Range"`。读 `Grid1.getSelectedCell()`、`Grid1.getSelectedCellRanges()`。每块使用 `getRowIds()`、`getColumnIds()`，注意此处的大小写。 |

各块按选取顺序返回，互不重叠。矩形格数为行数乘列数。最多 16 块，单块行、列各不超过 1,000 项，所有行列标识合计最多 2,000 项，合计不超过 10,000 格。超限保留上一次有效选择。`Single`、关闭格选择或服务端社区版均无矩形集合。提交的是位置标识，涉及金额或权限的操作按授权记录重新计算。

## 复制、剪切、粘贴和填充

在创建表格时按需开启，以下操作开关默认均关闭。写入还要开启 `AllowCellEditing`（JS `cellEditing`）并配置列编辑器。仅复制需要 `grid.cellselection`，无需编辑器。剪切、粘贴和填充在选区及 `grid.celleditor` 之后再加载 `grid.cellselection.edit`。即使没有开启粘贴，向下填充和拖动填充柄也需要这个包。服务端登记和纯 JS 引用示例见[客户端资源](../../foundation/references/client-resources.md)。

| 服务端 / JS | 前提和结果 |
| --- | --- |
| `EnableCellCopy` / `cellCopy` | 只读也可复制。用户点击按钮时调用 `await grid.copySelectedCells(true)` 带叶列标题，传 `'group'` 带分组表头。返回 `false` 时不能提示成功。多块按顺序向下拼接，列 ID 和顺序相同才共用标题。 |
| `EnableCellCut` / `cellCut` | 只处理单块。源格都可清空且剪贴板写入成功才一起清空，失败保留原值。 |
| `EnableCellPaste` / `cellPaste` | 单格起点或一个矩形接受纯文本。`grid.pasteCells('00123\t12\n00124\t8')` 表示两行两列。多块同时选中时不支持剪切或粘贴。 |
| `EnableCellFillDown` / `cellFillDown` | 单个矩形至少两行，从正文右键菜单将第一行各列的原值填入下方，需要开启菜单。 |
| `EnableCellFillHandle` / `cellFillHandle` | 拖动填充柄向四个方向循环填入原选区的值，不自动推测编号数列。 |

粘贴时用制表符分列，换行分行，含分隔符的值用双引号包裹。短行缺列保留原值，显式空字段尝试清空。单格起点向右下展开，超过本页会截断并提示。已有矩形时，各方向能整除就重复填入，否则只写左上相交部分。只读或禁止编辑的格占位跳过；遇合并格、转换失败或校验错误，整批不写入。JS 列可设置 `clipboardText(value, context)` 和 `clipboardParser(text, context)`，`context` 含 `rowId/columnId/rowValue`。解析器返回 `undefined` 会拒绝整批，转换后的值仍须经过编辑器校验。

一次填充或粘贴实际改动多个单元格时，只触发一次 `afteredit`。例如同时粘贴两行的数量和单价，回调的 `params.rowId` 只代表最后改动的一格。遍历 `params.changes ?? [params]`，按 `columnId` 筛出数量和单价，用 `Set` 收集 `rowId` 后逐行读取最新值。同步回填金额时用 `F.noEvent` 包住 `updateCellValue` 调用，避免再次进入编辑回调。见[批量编辑后更新关联单元格](https://fineui.com/core/demo/#/GridClipboard/BatchEditUpdateCells)。

`undoCellPaste()`、`redoCellPaste()` 按批次撤销或重做剪切、粘贴和填充。单次及累计历史各限 10,000 格。操作只修改表格，数据库保存按[编辑数据](editing.md)单独处理，成功后再接受修改。测试时混入一个非法数值，确认前面的合法格也没有被提前保存。

## 右键菜单和操作提示

v16.4.3 起，企业版编辑器的右键菜单与整格菜单分开。可编辑的文字选区支持剪切、复制、粘贴和全选，评分等控件仅提供完成和取消。右击另一格时先校验当前编辑，失败则保留输入。菜单打开时按一次 Esc 只收起菜单，再按才取消编辑。

`ShowCellContextMenu`（`showCellContextMenu`）默认开启，有可用命令才显示。仅启用行选择也可通过 `CellContextMenuItemsFunction`（`cellContextMenuItems`）增加业务项。使用 `context.rowId`、`context.columnId` 定位**右击的格**，保留内置项时复制 `context.defaultItems` 再追加。已有 `beforerowcontextmenu` 返回 `false` 时优先接管。

`CellActionMessageRendererFunction`（`cellActionMessageRenderer`）可读取 `operation`、`reason`、`severity`、`text`，定位错误看 `rowId/columnId`，超界提示看 `writtenCellCount/clippedCellCount`。返回字符串显示自定义普通文字，`undefined` 保留默认提示，`false` 表示页面接管提示。
