# FineUI v16.4.0 触发器输入框的清空图标迁移

适用于从 v16.3.x 及更早版本升级的 `TriggerBox`、`TwinTriggerBox`。先看页面是否开启了自动清空，再看旧图标上有没有业务事件。以下两个例子采用 FineUI.Core RazorForms，保留与清空、搜索有关的配置。其他开发模式的写法见下表。

## 判断哪些页面需要改

旧版可以把第一个触发按钮用作自动清空图标。v16.4.0 由 FineUI 独立创建和管理自动清空图标。手工指定 `Clear` 只决定业务按钮画成 ×，其显隐和点击行为由页面控制。即使两个图标一样，FineUI 也会分别显示。

- 搜索 `AutoShowClearIcon`、`auto-show-clear-icon` 和 `clearIcon`，连同后台赋值、公共模板、动态配置一起看。下面两项迁移针对启用了自动清空的触发器输入框。
- 对照 `TriggerIcon`、`Trigger1Icon`、`Trigger2Icon` 及自定义图标。检查旧的 `OnTriggerClick`、`OnTrigger1Click`、客户端监听和手动显隐代码。按实际用途迁移，勿批量删除所有 `Clear`。
- **没有开启自动清空**的手工双按钮页面可保持原样。旧版 AppBox 用户查询就属于这一类。若要求搜索成功后才出现取消按钮，保留手工控制。
- `TextBox.AutoShowClearIcon`、通用 `Triggers` 集合和 `DropDownList.AutoShowClearIcon` 是本版新功能，无需为这三项迁移旧代码。下拉框、日期选择器等使用自身的清空配置。

## 迁移 TriggerBoxClearIcon

[Core 示例](https://fineui.com/core/demo/#/Form/TriggerBoxClearIcon) · [Java 示例](https://fineui.com/java/demo/#/form/trigger-box-clear-icon)

旧写法同时声明了一个 × 和自动清空。直接升级后，有文字时显示两个 ×。点击内置 × 会清空文字，另一个 × 仍留在输入框中。

```html
<f:TriggerBox ID="TriggerBox1" Text="默认值"
    TriggerIcon="Clear" AutoShowClearIcon="true" />
```

1. 只需要清空文字时，删除 `TriggerIcon="Clear"`，保留 `AutoShowClearIcon="true"`。
2. 若原来的 `OnTriggerClick` 还负责刷新列表等操作，把这些操作移到 `OnClearIconClick`。纯清空无需绑定后台事件。若原图标是放大镜等业务按钮，保留图标及其点击事件。

```html
<f:TriggerBox ID="TriggerBox1" Text="默认值"
    AutoShowClearIcon="true" />
```

验证时，初始值旁应只有一个 ×。点击后文字和 × 一起消失，提交表单读到空值。重新输入后 × 再次出现。

## 迁移 TwinTriggerBoxClearIcon

[Core 示例](https://fineui.com/core/demo/#/Form/TwinTriggerBoxClearIcon) · [Java 示例](https://fineui.com/java/demo/#/form/twin-trigger-box-clear-icon)

旧写法把取消搜索绑定到第一个按钮，第二个按钮执行搜索。直接升级后，内置 × 清空文字时不会调用 `OnTrigger1Click`。另一个 × 仍会执行旧方法，若旧方法依赖框架先清空，关键词就会留在输入框里。

```html
<f:TwinTriggerBox ID="TwinTriggerBox1" EmptyText="搜索用户名"
    Trigger1Icon="Clear" Trigger2Icon="Search" AutoShowClearIcon="true"
    OnTrigger1Click="TwinTriggerBox1_Trigger1Click"
    OnTrigger2Click="TwinTriggerBox1_Trigger2Click" />
```

1. 删除 `Trigger1Icon="Clear"`。把取消搜索从 `OnTrigger1Click` 移到 `OnClearIconClick`。内置 × 已经清空文字，保留取消查询、刷新结果和重置上次搜索词等业务逻辑。
2. 保留 `Trigger2Icon="Search"` 和 `OnTrigger2Click`。第二个按钮仍是第二个，无须给第一个按钮补占位图标。
3. 旧代码中只为清空图标设置的 `ShowTrigger1`、手动清空和显隐脚本可以删除。若重命名了处理函数，同步修改手动删空时调用它的分支。保留原有的 `change` 监听和延迟查询逻辑。

```html
<f:TwinTriggerBox ID="TwinTriggerBox1" EmptyText="搜索用户名"
    Trigger2Icon="Search" AutoShowClearIcon="true"
    OnClearIconClick="TwinTriggerBox1_ClearIconClick"
    OnTrigger2Click="TwinTriggerBox1_Trigger2Click" />
```

在这个示例中，取消时还要把浏览器记录的上一次搜索词改为空字符串，避免一秒后再取消一次。下面两个方法由示例页面提供，实际项目保留自己的取消逻辑。

```csharp
protected void TwinTriggerBox1_ClearIconClick(object sender, EventArgs e)
{
    ShowNotify("取消搜索！");
    UpdateClientJSParameter("");
}
```

### 只剩搜索按钮时可进一步简化

改用 `TriggerBox`，把 `Trigger2Icon` 和 `OnTrigger2Click` 分别改成 `TriggerIcon` 和 `OnTriggerClick`。清空事件保持不变。下面沿用 AppBox 的单触发器命名习惯。

```html
<f:TriggerBox ID="tbxSearchMessage" EmptyText="搜索用户名"
    TriggerIcon="Search" AutoShowClearIcon="true"
    OnTriggerClick="tbxSearchMessage_Search"
    OnClearIconClick="tbxSearchMessage_ClearIconClick" />
```

- 将后台字段改为 `TriggerBox`，按项目方式重新生成设计器文件。将 `ttbSearchMessage` 改为 `tbxSearchMessage` 时，同步后台方法、客户端脚本、提交字段和自动化测试。仅升级时可保留原 ID。
- AppBox 的用户列表点放大镜和点 × 都按当前值重新查询，因此两个事件可共用 `tbxSearchMessage_Search`。手工控制改成自动清空后，× 在输入文字时就显示，清空后应保留启用状态等其他筛选。

## 各开发模式的事件对应关系

| 开发模式 | 清空事件与搜索事件 |
| --- | --- |
| Core RazorForms、Pro | 用 `OnClearIconClick` 绑定后台方法，处理函数接收 `(object sender, EventArgs e)`。Pro 保留 `runat="server"`。单按钮搜索用 `OnTriggerClick`，保留第二按钮时用 `OnTrigger2Click`。 |
| Core MVC | 使用 `.AutoShowClearIcon(true).OnClearIconClick(Url.Action("CancelSearch"))`。保留搜索动作及参数。改成单触发器时将 `.OnTrigger2Click(...)` 改为 `.OnTriggerClick(...)`。 |
| Core RazorPages | 使用 `OnClearIconClick="@Url.Handler("CancelSearch")"`，对应 `OnPostCancelSearch`。改成单触发器时同步修改搜索事件及其 `Fields`、`Parameter1` 等参数属性。 |
| Java | 使用 `auto-show-clear-icon="true"` 和 `on-clear-icon-click`，保留第二按钮时用 `trigger2-icon`、`on-trigger2-click`。换成 `<f:trigger-box>` 后用 `trigger-icon`、`on-trigger-click`，事件方法接收 `(Object sender, EventArgs e)`。 |
| F.js | 单、双触发器都使用 `type: 'TriggerBox'`。保留 `clearIcon: true`，删除仅画 × 的 `triggerCls` 或 `trigger1Cls`，把取消逻辑移到 `listeners.cleariconclick`。保留 `trigger2Cls` 和 `onTrigger2Click`，或改用单按钮的 `triggerCls` 和 `onTriggerClick`。 |

## 验收搜索与清空

输入 `demo`，分别用放大镜和回车搜索，后台应读到 `demo`。点击内置 × 时先清空，再触发 `cleariconclick`，值变化还会触发 `change`。一次点击只应取消一次搜索。对有延迟查询的页面，等过延迟时间再检查请求数，避免重复查询。随后重新搜索同一关键词，再用退格键删空，确认手动删空仍按页面的变化逻辑处理。

[迁移前后的代码和截图](https://fineui.com/blog/2026/12/20261213_triggerbox_clear_upgrade/) · [输入框清空与具名触发按钮](../../form/references/triggers.md) · [v16.4.0 升级指南](v16.4.md)
