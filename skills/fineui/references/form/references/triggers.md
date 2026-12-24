# 输入框清空与具名触发按钮

v16.4.0 起，FineUI 负责内置清空图标的创建、显隐和清空操作，页面负责手工声明的业务按钮。升级旧项目时，先看[单、双触发器的迁移步骤](../../upgrade/references/triggerbox-clear.md)。

## 按业务动作选择控件

| 需要的操作 | 推荐写法 |
| --- | --- |
| 只清空普通文本 | `TextBox` 开启 `AutoShowClearIcon`，无需再画一个 × |
| 搜索和清空 | 优先用 `TriggerBox` 配置一个放大镜，清空图标由 FineUI 独立显示 |
| 新增、查看、校验等多个独立操作 | 优先使用下文的 `Triggers`，按业务含义命名按钮 |
| 已有两个手工按钮，依赖编号、显隐或默认动作 | 可以继续用 `TwinTriggerBox`。保留两套事件，先核对页面是否还开启了自动清空 |

Core RazorForms 的列表查询可以让放大镜和 × 共用一次查询逻辑。Pro 在控件上补 `runat="server"`。

```html
<f:TriggerBox ID="tbxSearchMessage" EmptyText="在名称中搜索"
    TriggerIcon="Search" AutoShowClearIcon="true"
    OnTriggerClick="tbxSearchMessage_Search"
    OnClearIconClick="tbxSearchMessage_Search" />
```

Java 对应的标签如下。

```html
<f:trigger-box id="tbxSearchMessage" empty-text="在名称中搜索"
    trigger-icon="Search" auto-show-clear-icon="true"
    on-trigger-click="tbxSearchMessage_Search"
    on-clear-icon-click="tbxSearchMessage_Search"></f:trigger-box>
```

点击放大镜或按回车时，查询方法读到当前关键词。点击 × 时，先清空再回发，查询方法读到空字符串。只需在浏览器中清空时，省略清空事件。若还监听了 `change`，避免重复发起同一次查询。

## 清空与输入

- `TextBox`、`TextArea`、普通输入模式的 `NumberBox` 默认不显示独立清空按钮。Core、Pro 可设 `AutoShowClearIcon="true"`，Java 用 `auto-show-clear-icon="true"`，F.js 用 `clearIcon: true`。非空时可清除，数字 `0` 也能清空，增减按钮仍可用。评分、进度、文件上传和隐藏字段不使用该入口。
- `TriggerBox` 和 `TwinTriggerBox` 的自动清空不占用 `TriggerIcon`、`Trigger1Icon`、`Trigger2Icon` 或 `Triggers`。手工指定 `Clear` 只设置图标，点击时执行对应的业务事件。若同时开启自动清空，有文字时可能出现两个 ×。
- `isTriggerVisible(1)` 读取第一个业务按钮的实际显隐。内置 × 点击时触发 `cleariconclick`，不触发业务按钮的点击事件。下拉、日期和时间选择器使用各自的内置清空行为。
- 需要实时字数或查询词时，从 v16.3.0 起可监听 `input(event, text)`。清空后另核对必填校验、空值及后台收到的数据。

## 在按钮之间显示字数或计数

从 v16.4.2 起，在 Core 输入框的 `Triggers` 中加入 `<f:Trigger Name="Count" Type="Label" Text="0 字" />` 即可显示纯文字。输入事件中调用 `this.getTrigger('Count').setText(Array.from(this.getValue() || '').length + ' 字')` 更新计数。该项只显示文字，不能作为默认点击操作。见[文本框多触发器示例](https://fineui.com/core/demo/#/Form/TextBoxTriggers)。

Core 和 Java 可在回发时更换 `TriggerBox` 的 `TriggerIconUrl`。Java 的 `getTriggerIconType()` 返回内置图标枚举，`getConfiguredTriggerCls()` 返回自定义类名。`TwinTriggerBox` 两个按钮的内置图标和图片在创建时分别设置。

## v16.4.1 的默认触发操作

只有一个具名按钮、没有原业务图标时，`TriggerBox` 自动选它作为默认操作。只有一个「新增」按钮但只允许点击时，在按钮上写 `IsDefault="false"`。Java 标签用 `is-default`，纯 JS 用 `isDefault`。多个具名按钮最多指定一个默认项。原业务图标与具名项并存时，显式 `true` 优先，否则沿用原操作。

下面的 Core RazorForms 字段在输入商品编号后按回车执行查询，点击信息图标才执行详情。两个处理方法从 `tbxProduct.Text` 读取编号。Pro 给宿主控件加 `runat="server"`。

```html
<f:TriggerBox ID="tbxProduct" Label="商品编号">
    <Triggers>
        <f:Trigger Name="Search" IconFont="_Search" ToolTip="查询"
            IsDefault="true" OnClick="tbxProduct_Search_Click" />
        <f:Trigger Name="Details" IconFont="_Info" ToolTip="详情"
            OnClick="tbxProduct_Details_Click" />
    </Triggers>
</f:TriggerBox>
```

`EnableBlurAction` 和 `EnableClickAction` 分别控制修改后离开输入框和点击输入区是否也执行默认操作。回车有 `NextClickControl` 或 `NextFocusControl` 时先处理显式目标。默认操作被隐藏或禁用时不改选其他按钮。详见[升级检查](../../upgrade/references/v16.4.1.md)。

普通数字框的 JS 配置 `showSpinButtons` 默认开启。用 `numberBox.setShowSpinButtons(false)` 隐藏两侧，再传 `true` 恢复各自原来的可见状态。它与自动清空按钮独立。

## 多个业务操作

`TextBox`、`TextArea`、`NumberBox`、`TriggerBox`、`TwinTriggerBox`、`DatePicker`、`TimePicker`、`DropDownList`、`DropDownBox` 都可以在创建时追加按钮。下面的 Core RazorForms 输入框左侧放校验按钮，右侧放明细按钮。Pro 在宿主输入框加 `runat="server"`。

```html
<f:TextBox ID="tbxBill" Label="申请单号" AutoShowClearIcon="true">
    <Triggers>
        <f:Trigger Name="Verify" Position="Left" IconFont="Check" ToolTip="校验单号"
            ClickHandler="onCheckBillClick" OnClick="tbxBill_Verify_Click"></f:Trigger>
        <f:Trigger Name="Details" IconFont="List" ToolTip="查看明细"
            ClickHandler="onCheckBillClick" OnClick="tbxBill_Details_Click"></f:Trigger>
    </Triggers>
</f:TextBox>
```

将具名函数放在页面的脚本区。点击回调以 `on` 开头，首参写为 `event`。需要区分按钮时，用第二个参数 `trigger` 读取按钮名称。留空点击不回发，输入单号后只触发对应按钮的事件。

```js
function onCheckBillClick(event, trigger) {
    if (!this.getValue().trim()) {
        F.alert('请填写申请单号');
        return false;
    }
    return true;
}
```

- Core RazorForms 和 Pro 后台分别实现 `protected void tbxBill_Verify_Click(object sender, TriggerClickEventArgs e)` 和 `tbxBill_Details_Click`。从 `tbxBill.Text` 读单号，从 `e.TriggerName` 读名称。Java 使用 `<f:triggers>` 中的 `<f:trigger name="Verify" icon-font="Check" tool-tip="校验单号" click-handler="onCheckBillClick" on-click="tbxBill_Verify_Click">` 配对标签，后台为 `public void tbxBill_Verify_Click(Object sender, TriggerClickEventArgs e)`，读取 `tbxBill.getText()`、`e.getTriggerName()`。后台仍需检查访问权限。
- MVC 给宿主配置 `.Name("tbxBill")`，使用 `.Triggers(F.Trigger().Name("Verify").IconFont(IconFont.Check).ClickHandler("onCheckBillClick").OnClick(Url.Action("tbxBill_Verify_Click")).OnClickFields("tbxBill"))`。RazorPages 在对应触发按钮使用 `OnClick="@Url.Handler("tbxBill_Verify_Click")" OnClickFields="tbxBill"`，由 `OnPostTbxBill_Verify_Click` 接收。
- 纯 JS 将下例中的 `billField` 放入表单的 `items` 数组。将具名函数直接赋给 `handler`，函数中的 `this` 指向输入框，`trigger.name` 是当前按钮名。留空时提示输入，填入 `A105` 后点击校验按钮显示“已填写申请单号”。示例只检查非空。

```js
function onBillClick(event, trigger) {
    if (!this.getValue().trim()) {
        F.alert('请填写申请单号');
        return false;
    }
    F.alert('已填写申请单号');
}

const billField = {
    type: 'TextBox',
    fieldLabel: '申请单号',
    clearIcon: true,
    triggers: [{
        name: 'Verify',
        position: 'left',
        iconFont: 'f-iconfont-check',
        tooltip: '校验单号',
        handler: onBillClick
    }]
};
```

## 名称和运行时控制

`Name` 以英文字母开头，后续可用字母、数字或下划线，忽略大小写判重。避开 `clear`、`spin`、`picker`、`trigger1`、`trigger2` 等保留名。`Icon`、`IconFont`、`IconUrl` 三选一，位置默认右侧。`ToolTip` 提供可访问名称，缺省使用名称。窄容器会将放不下的项收进“更多操作”。

C# 使用 `tbxBill.Triggers["Verify"]`，Java 使用 `tbxBill.getTrigger("Verify")`。客户端先取得实际宿主控件 `field`，再按声明大小写调用 `field.getTrigger('Verify')`。名称不存在时返回 `null`。句柄可调用 `show()`、`hide()`、`setVisible(false)`、`setEnabled(false)`、`setIconFont(...)` 和 `setToolTip(...)`。控件销毁并重建后须重新取得句柄。
