# DropDownList 自动补全与网址数据源

v16.3.0 起，本地候选可做邮箱补全、查询词提示和多选标签。**企业版 `DataUrl`** 适合按需取数、远程搜索、翻页或按 ID 回显。已有少量数据时优先用本地项。只想显示树或表格的弹出面板见 [DropDownBox](advanced-fields.md)。

## 用自由输入替换现有选择

v16.4.2 起，Core 的 `DropDownList` 和 `DropDownBox` 使用 `ReplaceSelectionWithUserInput("研发, 华东")`，Java 使用 `replaceSelectionWithUserInput("研发, 华东")`。控件需允许编辑，下拉列表还要关闭 `ForceSelection`。普通模式清除旧选中值，标签多选模式只创建一个「研发, 华东」标签。需要清空时用 `ClearSelection()` / `clearSelection()`。

Java 用 `isUserInput()` 判断是否含手工输入的文字。重新加载候选项时，用户输入的文字和标签会保留。维护旧的 JavaBeans 写入逻辑时见[迁移检查](../../upgrade/references/v16.4.2.md)。

## 输入、选择和显示分别读取

- `input(event, text)` 发生在用户键入、粘贴或删除时。`text` 是正在输入的内容，多选标签模式下也能读到当前查询词。`changeEventDelay` 默认 300 毫秒，不推迟 `input` 事件本身。
- `EnableEdit`（JS `editable`）允许手工输入，`ForceSelection`（JS `forceSelection`）默认要求从候选项中选取。允许自由文本时设 `forceSelection: false`，多选标签可配 `multiSelect: true, multiSelectMode: 'tags'`。查询词、自由输入和业务 ID 应分别处理。
- 下拉项内容用 `ItemRendererFunction` 或 JS `itemRenderer(item)`，返回经过编码的 HTML。输入框、标签和过滤仍使用原始 `text`。多行显示可以用下例，`attrs` 只是候选附加数据，保存时以后台按 ID 查询的记录为准。

```js
function renderCustomer(item) {
    const name = F.htmlEncode(item.text);
    const city = F.htmlEncode(item.attrs?.city || '');
    return '<strong>' + name + '</strong><br>' + city;
}
```

## 远程搜索示例

以下同一接口返回 `Id`、`Name`、`Enabled` 和可选的 `attrs`。地址替换为应用内的实际数据入口。Core 标签示例可用于 RazorForms 或 RazorPages，Pro 同一控件补 `runat="server"`。

```html
<f:DropDownList ID="ddlCustomer" Label="客户" DataUrl="/customers/search"
    DataTextField="Name" DataValueField="Id" DataEnableSelectField="Enabled"
    EnableEdit="true" AutoSelectFirstItem="false" DatabasePaging="true"
    PageSize="50" MinQueryLength="2" ItemRendererFunction="renderCustomer">
</f:DropDownList>
```

Java 对应 `<f:drop-down-list>`，配置 `data-url`、`data-text-field`、`data-value-field`、`data-enable-select-field`、`enable-edit`、`database-paging`、`page-size`、`min-query-length` 和 `item-renderer-function`。Core MVC 在 `F.DropDownList()` 上使用 `.DataUrl("/customers/search").DataTextField("Name").DataValueField("Id").EnableEdit(true).DatabasePaging(true).PageSize(50).MinQueryLength(2)`。

同一接口的 F.js 配置如下。页面初始化后，提供 `<div id="customer"></div>` 和上面的 `renderCustomer`。静态演示可以在浏览器用本地数组模拟下述请求与响应。

```js
F.ready(function () {
    F.create({
        type: 'DropDownList',
        id: 'ddlCustomer',
        renderTo: '#customer',
        fieldLabel: '客户',
        editable: true,
        dataUrl: '/customers/search',
        remoteDataFields: { text: 'Name', value: 'Id', enabled: 'Enabled' },
        databasePaging: true,
        pageSize: 50,
        minQueryLength: 2,
        itemRenderer: renderCustomer
    });
});
```

## 接口约定

这是独立 JSON 数据请求。`DataMethod` 默认 `GET`，`POST` 使用表单编码，按宿主配置处理防伪令牌。接口不接收控件树，不能把普通页面回发的 UI 响应当候选数据。远程模式不自动选第一项，不使用分组或模拟树。

| 请求 | 响应 |
| --- | --- |
| 不分页，`query=海光` | 数组或 `{"data":[...]}` |
| `DatabasePaging=true`，`query=海光&pageIndex=0&pageSize=50` | `recordCount` 是本次查询总条数，`data` 是当前页，页号从 0 开始 |
| 回显已有 ID，`selectedValues` 为 JSON 数组字符串 `["C308","C105"]` | 按 ID 和权限查找，返回 `{"data":[...]}`。不受最少查询字符数限制，不能只查候选第一页 |

分页响应示例。字段大小写必须和映射一致，值非空且同一响应内唯一。远程 `display`、`textRaw` 不用于显示 HTML。

```json
{
    "recordCount": 1,
    "data": [
        { "Id": "C308", "Name": "海光公司", "Enabled": true, "attrs": { "city": "南京" } }
    ]
}
```

## 回发时切换强制选择

Core MVC 和 RazorPages 从 v16.4.0 起可在回发处理方法中调用 `ForceSelection(bool)`。传入 `false` 允许可编辑的下拉列表接收自由输入，传入 `true` 要求后续输入从候选项中选择。单独调用这个方法会保留当前选择。

例如，企业版的客户下拉列表 `ddlCustomer` 已选中编号 `C00308`。切换到分公司时，先恢复强制选择，再设置远程地址。若新来源也包含该编号，输入框会显示新来源返回的客户名称。

```csharp
var customer = UIHelper.DropDownList("ddlCustomer");
customer.ForceSelection(true);
customer.DataUrl(Url.Content("~/DropDownList/DataUrlData?source=second"));
return UIHelper.Result();
```

RazorForms 直接设置 `ddlCustomer.ForceSelection = true;` 和 `ddlCustomer.DataUrl`。Java 对应 `ddlCustomer.setForceSelection(true)` 和 `ddlCustomer.setDataUrl(url)`。

## 换源和故障排查

1. 默认不分页，`PageSize` 默认 50 且须为正数，`MinQueryLength` 默认 0。上例输入“海”不查询，输入“海光”后应只发起一次候选查询。快速连续输入时，迟到响应不应替换新结果。
2. 候选页和已选项分开。跨页选择后再换关键词，核对已选标签仍在，回发时读取 `SelectedValueArray` 或 Java `getSelectedValueArray()`。清空选择用 [ClearSelection](clear-selection.md)。失败后重试应仍取失败的页。
3. `EnableQueryCache`（JS `enableQueryCache`）默认关闭。启用后可复用相同条件和页号的成功响应。修改查询配置、换源或主动重载会清缓存。切换上级区域时，明确处理旧的选择并检查新范围，按需使用 `setDataUrl(url)` 或 `loadDataUrl(url)`。
4. 服务端社区版沿用本地候选。若使用 v16.4.0 分包，脚本首次动态配置远程地址前登记 `ClientModule.DropDownListDataUrl`，与 Grid 远程模块分开。见[客户端资源](../../foundation/references/client-resources.md)。
