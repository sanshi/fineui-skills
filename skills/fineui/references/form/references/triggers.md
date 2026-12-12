# 输入框清空与具名触发按钮

v16.4.0 起，可用 `AutoShowClearIcon` 显示独立清空入口，用 `Triggers` 在输入框两侧添加具名业务按钮。已有 `TriggerBox` 和 `TwinTriggerBox` 可以保留编号事件，新增业务按钮不占用旧编号。

## 清空与输入

- `TextBox`、`TextArea`、普通输入模式的 `NumberBox` 默认不显示独立清空按钮。Core、Pro 可设 `AutoShowClearIcon="true"`，Java 用 `auto-show-clear-icon="true"`，F.js 用 `clearIcon: true`。非空时可清除，数字 `0` 也能清空，增减按钮仍可用。评分、进度、文件上传和隐藏字段不使用该入口。
- 旧选择器和已配置第一个图标的触发框保留原来的清空逻辑。手工管理第一个图标前先关闭自动清除，用 `isTriggerVisible(1)` 读取实际显隐。只用新集合且未配置旧第一图标的 `TriggerBox` 可以使用独立清空。
- 需要实时字数或查询词时，从 v16.3.0 起可监听 `input(event, text)`。清空后另核对必填校验、空值及后台收到的数据。

## 多个业务操作

`TextBox`、`TextArea`、`NumberBox`、`TriggerBox`、`TwinTriggerBox`、`DatePicker`、`TimePicker`、`DropDownList`、`DropDownBox` 都可以在创建时追加按钮。下面的 Core RazorForms 输入框左侧放校验按钮，右侧放明细按钮。Pro 在宿主输入框加 `runat="server"`。

```html
<f:TextBox ID="tbxBill" Label="申请单号" AutoShowClearIcon="true">
    <Triggers>
        <f:Trigger Name="Verify" Position="Left" IconFont="Check" ToolTip="校验单号"
            ClickHandler="checkBill" OnClick="tbxBill_Verify_Click"></f:Trigger>
        <f:Trigger Name="Details" IconFont="List" ToolTip="查看明细"
            ClickHandler="checkBill" OnClick="tbxBill_Details_Click"></f:Trigger>
    </Triggers>
</f:TextBox>
```

将具名函数放在页面的脚本区。留空点击不回发，输入单号后只触发对应按钮的事件。

```js
function checkBill(event, trigger) {
    if (!this.getValue().trim()) {
        F.alert('请填写申请单号');
        return false;
    }
    return true;
}
```

- Core RazorForms 和 Pro 后台分别实现 `protected void tbxBill_Verify_Click(object sender, TriggerClickEventArgs e)` 和 `tbxBill_Details_Click`。从 `tbxBill.Text` 读单号，从 `e.TriggerName` 读名称。Java 使用 `<f:triggers>` 中的 `<f:trigger name="Verify" icon-font="Check" tool-tip="校验单号" click-handler="checkBill" on-click="tbxBill_Verify_Click">` 配对标签，后台为 `public void tbxBill_Verify_Click(Object sender, TriggerClickEventArgs e)`，读取 `tbxBill.getText()`、`e.getTriggerName()`。后台仍需检查访问权限。
- MVC 给宿主配置 `.Name("tbxBill")`，使用 `.Triggers(F.Trigger().Name("Verify").IconFont(IconFont.Check).ClickHandler("checkBill").OnClick(Url.Action("tbxBill_Verify_Click")).OnClickFields("tbxBill"))`。RazorPages 在对应触发按钮使用 `OnClick="@Url.Handler("tbxBill_Verify_Click")" OnClickFields="tbxBill"`，由 `OnPostTbxBill_Verify_Click` 接收。
- 纯 JS 将下例作为 `TextBox` 的创建配置。`handler(event, trigger)` 的 `this` 指向宿主，`trigger.name` 为当前按钮名。留空时提示输入，填入 `A105` 后点击校验按钮应显示“已填写申请单号”。示例只检查非空。

```js
{
    clearIcon: true,
    triggers: [
        {
            name: 'Verify',
            position: 'left',
            iconFont: 'f-iconfont-check',
            tooltip: '校验单号',
            handler: function (event, trigger) {
                if (checkBill.call(this, event, trigger)) {
                    F.alert('已填写申请单号');
                }
            }
        }
    ]
}
```

## 名称和运行时控制

`Name` 以英文字母开头，后续可用字母、数字或下划线，忽略大小写判重。避开 `clear`、`spin`、`picker`、`trigger1`、`trigger2` 等保留名。`Icon`、`IconFont`、`IconUrl` 三选一，位置默认右侧。`ToolTip` 提供可访问名称，缺省使用名称。窄容器会将放不下的项收进“更多操作”。

C# 使用 `tbxBill.Triggers["Verify"]`，Java 使用 `tbxBill.getTrigger("Verify")`。客户端先取得实际宿主控件 `field`，再按声明大小写调用 `field.getTrigger('Verify')`。名称不存在时返回 `null`。句柄可调用 `show()`、`hide()`、`setVisible(false)`、`setEnabled(false)`、`setIconFont(...)` 和 `setToolTip(...)`。控件销毁并重建后须重新取得句柄。
