# 消息框（Alert / Confirm / Prompt / Notify）

操作失败或权限不足，使用需要主动关闭的 `Alert`。需要用户选择时用 `Confirm`，需要输入文字时用 `Prompt`，保存成功等无需确认的反馈用 `Notify`。

## v16.4.1 的类别和外观

`MessageBoxKind` 可取 `Information`、`Question`、`Warning`、`Error`、`Success`、`None`。Java 导入 `com.fineui.java.core.MessageBoxKind`。F.js 使用小写 `messageKind`，如 `'error'`。控件的确认框使用 `ConfirmKind`（Java 标签 `confirm-kind`），默认警告。普通 `F.confirm` 默认询问。

| 用途 | Core、Pro 项目及页面 | Java 项目 | F.js 初始化 | 单条消息（C# / JS） | 库默认值 |
| --- | --- | --- | --- | --- | --- |
| 按类别配色 | `MessageBoxColored` | `fineui.message-box-colored` | `messageBoxColored` | `Colored` / `colored` | `false` |
| 省去通用标题和分隔线 | `MessageBoxCompact` | `fineui.message-box-compact` | `messageBoxCompact` | `Compact` / `compact` | `false` |
| 显示正文图标 | `MessageBoxShowIcon` | `fineui.message-box-show-icon` | `messageBoxShowIcon` | `ShowMessageIcon` / `showMessageIcon` | `true` |

Java 单条消息用 `setColored`、`setCompact`、`setShowMessageIcon`。单条消息优先，其次看实际显示消息的窗口，再看项目配置。紧凑模式仍显示明确给出的业务标题。隐藏图标可以保留配色，`None` 同时取消内置图标和类别配色。旧项目的 `MessageBoxIcon` 和 `ConfirmIcon` 仍可用，新旧并存时类别优先。参见 [v16.4.1 升级检查](../../upgrade/references/v16.4.1.md)。

## 一、Alert 对话框

### 服务端（Pro / Core 三模式一致）

```csharp
Alert.Show("请先选择一行！", MessageBoxKind.Warning);
Alert.ShowInTop("操作失败，请重新选择记录。", MessageBoxKind.Error);

new Alert
{
    Title = "删除失败",
    Message = "您无权删除订单。",
    MessageBoxKind = MessageBoxKind.Error,
    Compact = true,
    Colored = true
}.Show();
```

Java 也可以指定目标窗口。下面的最后一条提示等用户确认后才关闭活动窗体并向父页回发。

```java
Alert.show("请先选择一行！", MessageBoxKind.Warning);
Alert.showInTop("操作失败，请重新选择记录。", MessageBoxKind.Error);

Alert alert = new Alert();
alert.setMessage("记录已删除，请重新选择。");
alert.setMessageBoxKind(MessageBoxKind.Warning);
alert.setOkCommand(ActiveWindow.hidePostBackCommand("refresh"));
alert.show();
```

### 客户端（F.js，或 C# 页面内 JS）

```javascript
F.alert('简单提示');
F.alert({ message: '出错了', title: '错误', messageKind: 'error' });
top.F.alert('在顶层弹出');                 // iframe 内跨到顶层
```

## 二、Confirm 确认框

### 客户端 F.confirm（推荐，带确认回调）

```javascript
F.confirm({
    message: '确定要删除吗？',
    target: '_top',                       // iframe 内在顶层弹
    ok: function () {
        doDelete();
    }
});
```

### 自定义按钮确认（F.create MessageBox）

```javascript
F.create({
    type: 'MessageBox',
    title: '确认退出', message: '尚未保存，确定退出？',
    buttons: [{ buttonId: 'ok', text: '直接退出' }, { buttonId: 'cancel', text: '不退出' }],
    handler: function (event, buttonId) {
        if (buttonId === 'ok') {
            F.customEvent('Page_ConfirmExit');
        }
    }
});
```

### Pro / Core / Java —— 声明式确认优先

```aspx
<%-- Pro：简单确认直接声明 --%>
<f:Button ID="btnDelete" runat="server" Text="删除"
    ConfirmText="确定删除？" ConfirmTarget="Top" OnClick="btnDelete_Click" />
```

Core RazorForms 使用相同属性名但不写 `runat="server"`；Java 改为 kebab-case：`confirm-text` / `confirm-target` / `on-click`。

如果确认和取消走不同分支，在 `ClickHandler` 指向的具名函数中调用 `F.confirm`。有状态页面可在确认回调中发起一次 `F.customEvent`。该按钮不要再同时绑定后台点击事件。

```javascript
function onArchiveClick(event) {
    F.confirm({
        message: '确定归档选中的记录吗？',
        messageKind: 'question',
        ok: function () {
            F.customEvent('Page_Archive');
        }
    });
}
```

后台可由 `Page_CustomEvent` 按事件名处理。Core RazorForms 和 Java 开启按名称映射后也可由 `Page_Archive` 处理。检查权限和记录后再写入，避免在两个方法中重复归档。详见[事件与回发](../../foundation/references/events-postback.md)。

## 三、Prompt 输入框

Core 可用 `Prompt.Show(...)`，Java 可用 `Prompt.show(...)`；需要接收输入值时，Java 创建 `Prompt` 实例，设置页面脚本中已定义的全局函数名，确定回调的首参是输入值：

```java
Prompt prompt = new Prompt();
prompt.setMessage("请输入名称");
prompt.setOkFunction("onPromptAccepted");
prompt.show();
```

回调参数是函数名，不传 `onPromptAccepted()` 或任意脚本串。需不同的输入类型、默认值、必填或多行输入时，继续设置实例属性。

## 四、Notify 通知框（自动消失）

简单通知可直接调用静态方法。C# 和 Java 的第三个参数可指定目标窗口，不传时使用当前窗口。项目里的 `ShowNotify` / `showNotify` 通常是页面基类封装的方法，复制前先确认项目提供了对应重载。

```csharp
Notify.Show("已保存", MessageBoxKind.Success);
```

```java
Notify.show("已保存", MessageBoxKind.Success, Target.Top);
```

单独调整停留时间时创建实例。客户端对应使用 `F.notify`。

```csharp
new Notify
{
    Message = "已保存",
    MessageBoxKind = MessageBoxKind.Success,
    DisplayMilliseconds = 3000,
    Target = Target.Top
}.Show();
```

```javascript
F.notify({
    message: '已保存',
    messageKind: 'success',
    target: '_top',
    displayMilliseconds: 3000
});
```

## Core 与 Java 的延后命令

在 v16.4.1 中，`ClientCommand.Alert`、`Confirm`、`Prompt`、`Notify` 只创建命令。Java 对应 `alert`、`confirm`、`prompt`、`notify`。可以传入配置好的消息对象，或传入正文、类别、标题。指定窗口时把目标放在标题前面。

例如在后台事件中先创建成功通知，交给提示框的确认回调。用户点击「确定」后才看到通知，不要再把同一条通知交给 `PageContext.Execute`。下面使用 Core RazorForms 的完整类名，避免与页面模型的同名属性冲突。

```csharp
var next = ClientCommand.Notify("已完成核对", MessageBoxKind.Success);
var alert = new Alert
{
    Message = "已核对 3 条记录。",
    OkCommand = next
};
FineUI.Core.PageContext.Execute(ClientCommand.Alert(alert));
```

```java
ClientCommand next = ClientCommand.notify("已完成核对", MessageBoxKind.Success);
Alert alert = new Alert();
alert.setMessage("已核对 3 条记录。");
alert.setOkCommand(next);
PageContext.execute(ClientCommand.alert(alert));
```

`Confirm` 和 `Prompt` 还可配置 `CancelCommand`，`Notify` 可配置 `HideCommand`。Java 对应 `setCancelCommand` 和 `setHideCommand`。要读取用户刚输入的值，使用 `Prompt` 的具名函数回调。Java 的 `ClientCommand.redirect`、`refresh`、`invokeFunction` 和 `invokeParentFunction` 也只创建命令。

## 关键约束

1. **iframe 内的消息要跨到顶层**：Alert 用 `Alert.ShowInTop(...)`（C#）/ `Alert.showInTop(...)`（Java）或 `top.F.alert(...)`；Confirm 可用同名类级入口，Notify 实例设 `Target.Top`。否则消息只显示在小 iframe 框里。
2. **消息内容含 HTML**：默认转义。要输出可信 HTML 用 `ShowNotify(new RawHtml("..."))`（C#）/ `setMessageRawHtml(new RawHtml("..."))`（Java 实例）或 `F.rawHtml(...)`（JS）——见 `基础` 的 rawhtml.md。**用户输入不要声明为可信**。
3. **确认框的“确认后动作”**：普通服务端按钮优先声明 `ConfirmText` / `confirm-text`；需要自定义分支时，用页面具名 `ClickHandler` 调 `F.confirm`，在 `ok` / `cancel` 回调里调用 `F.customEvent(...)`，后台按所用模式选择统一入口或同名方法。`F.doPostBack(options)` 只留给非 AJAX、loading、命名表单字段或完成回调等完整选项场景。

## 相关资料

- [window.md](window.md)：Window 弹窗
- `基础` 的 rawhtml.md：消息里的可信 HTML
