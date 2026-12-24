# FineUI.Pro 复选框列迁移专题

适用于 ASP.NET WebForms 项目从旧版升级到 v16.4.2 或更高版本。`FineUI.Pro.CheckBoxField` 已标记废弃，仍可运行，不推荐用于新代码。先确认类型的命名空间，排除 ASP.NET 自带的同名列、行选择框和其他产品中的 `RenderCheckField`。

## 先确定何时保存

旧列按行的位置回传可点击列的勾选值，后台可以调用 `GetCheckedState(i)`。新列把值保存在浏览器的行数据里。**只换列名会漏掉原来随按钮回发的值。** 先找列声明、动态建列、`FindColumn`、`GetCheckedState`、`SetCheckedState` 以及处理旧命令的分支，逐列选择下面一种方式。

| 原来的需求 | 迁移方式 |
| --- | --- |
| 只展示是否在校 | 显式设 `RenderAsStaticField="true"` |
| 点保存时读取多行 | 普通表格在保存前收集行 ID 和布尔值，一次提交 |
| 每次勾选都触发 `RowCommand` | 普通表格监听 `checkfieldchange`，一次只提交一行 |
| 复选框和其他可编辑列一起保存 | 启用单元格编辑，沿用保存按钮的 `OnClick`，读取 `GetModifiedData()` |

旧列默认只读，新列默认可点击。原来依赖 `TrueStrings` 将 `Y` 或「是」识别为真时，先按业务规则把数据源转换为布尔值。对空值单独决定含义，避免把未知状态当成已取消勾选。

## 替换列和定位记录

假设现有 WebForms 页面已经有 `PageManager` 和 `Grid1`，设置了 `DataIDField="Id"`。学生张萍萍的 ID 是 `"101"`，列 ID 为 `AtSchool`，同名数据字段是布尔值。只读列在 `Columns` 中这样替换。

```aspx
<%-- 迁移前，旧列默认只读。 --%>
<f:CheckBoxField DataField="AtSchool" HeaderText="是否在校" />

<%-- 迁移后，显式保留只读展示。 --%>
<f:RenderCheckField ColumnID="AtSchool" DataField="AtSchool"
    HeaderText="是否在校" RenderAsStaticField="true" />
```

迁移后只保留第二段声明。下文需要点击时，将新列的 `RenderAsStaticField` 改为 `false`。`DataField` 决定初始绑定，`ColumnID` 用来读写单元格。多列绑定同一字段时要给每列不同的 ID。

- 旧代码 `field.GetCheckedState(0)` 读取第一行。新代码在 ASPX 脚本中用 `F('<%= Grid1.ClientID %>').getCellValue('101', 'AtSchool')` 按行 ID 取值。数字 `101` 会被当作位置。
- 旧代码 `field.SetCheckedState(0, true)` 改为后台调用 `Grid1.UpdateCellValue("101", new JObject { { "AtSchool", true } })`。这会更新页面。要让重新查询后仍显示该值，业务代码还需更新数据源。
- 浏览器中调用 `grid.updateCellValue('101', 'AtSchool', true, true)` 会勾选该格，末尾的 `true` 表示不记录用户修改，也不会模拟用户点击。

## 普通表格在保存时提交

以不分页的学生表为例。去掉保存按钮原有的后台 `OnClick`，用下面的脚本发起一次自定义回发。脚本放在 ASPX 中，让服务器输出实际的 `ClientID`。

```aspx
<f:Button ID="btnSave" runat="server" Text="保存" ClickHandler="onSaveClick" />
<script>
    function onSaveClick(event) {
        const grid = F('<%= Grid1.ClientID %>');
        const rows = [];
        grid.forEachPageRow(row => {
            rows.push({ id: row.id, atSchool: row.values.AtSchool });
        });
        F.customEvent('SaveAtSchool', { rows });
        return false;
    }
</script>
```

取消张萍萍的勾选再保存，`rows` 中必须有 `{ "id": "101", "atSchool": false }`。只发送勾选项会遗漏取消操作。只保存本页选中行时，先用 `const selectedIds = new Set(grid.getSelectedRows())` 记录选中 ID，在循环内检查 `selectedIds.has(row.id)`，只添加选中的记录。

**分页和过滤会影响本次保存的范围。** `forEachPageRow` 包括本页过滤结果中的折叠后代，其他页和被过滤掉的行不会提交。若允许用户跨页修改后统一保存，应在每次变化时按行 ID 暂存最新布尔值，最后提交修改清单，或采用下面的逐次保存方案。未提交的记录保持原值。

### 后台读取本次提交

把下面的分支合并到已有的 `Page_CustomEvent`。示例使用 `Newtonsoft.Json.Linq`。`SaveAtSchoolBatch` 代表项目自己的保存方法，需按当前用户检查每个学生的修改权限、记录是否仍有效以及重复 ID，再统一写入。旧的 `RowCommand` 或 `btnSave_Click` 上若有权限检查，也要迁到新入口。已有自定义事件的页面应保留其他事件分支，避免直接用示例方法覆盖原方法。

```csharp
protected void Page_CustomEvent(object sender, CustomEventArgs e)
{
    if (e.EventName != "SaveAtSchool")
    {
        return;
    }

    var arguments = e.EventArgumentsAsJObject;
    var rows = arguments == null ? null : arguments["rows"] as JArray;
    if (rows == null || rows.Count == 0)
    {
        Alert.Show("没有可保存的学生记录。", MessageBoxKind.Warning);
        return;
    }

    foreach (var token in rows)
    {
        var row = token as JObject;
        if (row == null || row["id"] == null || row["id"].Type != JTokenType.String ||
            string.IsNullOrEmpty(row.Value<string>("id")) ||
            row["atSchool"] == null || row["atSchool"].Type != JTokenType.Boolean)
        {
            Alert.Show("学生编号或在校状态无效，请重新加载数据。", MessageBoxKind.Error);
            return;
        }
    }

    SaveAtSchoolBatch(rows);
}
```

先校验全部记录，避免前几行已保存才发现后面的值有误。写入失败时保留待处理数据并提示用户。保存成功后再重新绑定或接受修改。

## 普通表格每次勾选立即提交

以前使用 `AutoPostBack`、`CommandName` 和 `Grid1_RowCommand` 的页面，在 `Grid1` 的 `Listeners` 中登记下面的监听器。只替换旧列对应的命令，保留其他行命令。沿用上面的后台分支，无需再点保存。

```aspx
<Listeners>
    <f:Listener Event="checkfieldchange" Handler="onGridCheckFieldChange" />
</Listeners>
```

```js
function onGridCheckFieldChange(event, rowId, columnId, checked) {
    if (columnId !== 'AtSchool') {
        return;
    }
    F.customEvent('SaveAtSchool', {
        rows: [{ id: rowId, atSchool: checked }]
    });
}
```

事件参数 `checked` 已是本次点击后的布尔值。若旧代码根据 `CommandArgument` 决定业务对象，请根据已校验的行 ID 在后台重新查询。一次点击只保留一个写入入口。后台拒绝时，可按保存前的真实值调用 `UpdateCellValue` 恢复勾选。

## 单元格编辑随其他列保存

已有 `AllowCellEditing="true"` 的表格使用可交互的 `RenderCheckField`。保存按钮保留原有 `OnClick`。普通表格的 `checkfieldchange` 监听器在此模式下不负责提交。下面的分支只处理已有学生的修改，放在原来的保存事件中。`SaveAtSchool` 代表项目内已校验权限的保存方法。

```csharp
foreach (JObject change in Grid1.GetModifiedData())
{
    if (change.Value<string>("status") != "modified")
    {
        continue;
    }

    var values = change.Value<JObject>("values");
    if (values != null && values["AtSchool"] != null)
    {
        SaveAtSchool(change.Value<string>("id"), values.Value<bool>("AtSchool"));
    }
}
```

只改姓名时，`values` 中可以没有 `AtSchool`，此时保留旧值。取消勾选时，字段存在且值为 `false`，要保存。沿用原有的新增和删除处理，分别检查 `newadded` 和 `deleted`。未开启单元格编辑时，`GetModifiedData()` 返回空数组。

## 快速过滤和树表格的兼容检查

旧列按位置回传。假设过滤掉第二行，第三行的勾选值就可能对应到第二位学生。为防止错写，只要同一张表还有一列可交互的旧列，配置快速过滤框、匹配函数或非空初始关键词时就会提示并禁用本表的快速过滤框。以后通过脚本或回发设置非空关键词也会被拒绝。单独登记过滤模块不会启用过滤。

树表格默认按需渲染子行。若仍有可交互的旧列，框架会保留折叠子行并提示迁移。把 `RenderChildrenOnDemand` 改成 `false` 不能解除快速过滤限制。静态旧列和整行选择框不受此限制。

1. 同一位学生先勾选再取消，每次保存后重新查询。检查请求含正确的行 ID、布尔值和写入次数。
2. 排序后让该学生移动到另一行，重试后台赋值。再试无权修改、学生已删除、只改姓名，确认其他学生和未提交字段保持原值。
3. 替换全部可交互的旧列后，再试快速过滤、清空、折叠及重新展开。确认过滤可用，名单、合计和勾选状态正确。

对照[完整迁移图文](https://fineui.com/blog/2026/12/20261223_pro_render_check_field/)、[普通表格](https://fineui.com/pro/demo/#/grid/grid_checkboxfield.aspx)、[勾选后立即回发](https://fineui.com/pro/demo/#/grid/grid_checkboxfield_autopostback.aspx)和[单元格编辑](https://fineui.com/pro/demo/#/grideditor/grideditor.aspx)核对行为。官方示例展示读值和回发结果，项目仍需自行保存业务数据。
