# 可信 HTML（RawHtml）—— 让文本按 HTML 原样输出

## 为什么需要它（RawHtml 安全模型）

v15.2 起，FineUI 控件的文本类属性（按钮/标签/菜单项文本、面板标题、列头、提示、消息框等）**默认一律 HTML 转义**。要让某段文本按 HTML **原样输出**（不转义），必须由开发者**显式声明其为“可信 HTML”**。

`RawHtml` 只表达开发者选择的显示方式，不检查或清洗内容。Core RazorForms/Java 的 Raw 布尔标记可跨回发保留，也能被客户端修改；后台不能根据标记认定内容安全。拼接用户输入前仍须编码，确需接收用户 HTML 时应按业务规则清洗。

> **书写偏好（强约定）：优先用「单一便捷属性」声明可信 HTML**，命名规律是「属性名 + `RawHtml`」（`Text`→`TextRawHtml`、`Title`→`TitleRawHtml`、`ToolTip`→`ToolTipRawHtml`、`HeaderText`→`HeaderTextRawHtml`、消息 `Message`→`MessageRawHtml` …）。**不要**手写「值 + 独立布尔标记」两个属性。

## 各写法用法对照

以“菜单项/标签文本”与“消息框”为例。

### F.js —— `F.rawHtml('<...>')`

```javascript
{ type: 'MenuItem', text: F.rawHtml('<span class="hot">新</span> 报表') }
{ type: 'Tab', title: F.rawHtml('<span class="highlight">标签二</span>') }
{ type: 'Button', tooltip: F.rawHtml('第一行<br>第二行') }

// 消息 / 通知
showNotify(F.rawHtml('已选择：<b>' + F.htmlEncode(name) + '</b>'));
var errorText = errors.map(function (message) {
    return F.htmlEncode(message);
}).join('<br/>');
F.alert({ message: F.rawHtml(errorText), title: '错误', messageIcon: 'error' });
```

### Pro（WebForms，aspx）—— 声明式 `XxxRawHtml="..."` / 后置 `new RawHtml(...)`

```aspx
<f:MenuHyperLink runat="server" TextRawHtml="<span class='hot'>新</span> 报表" NavigateUrl="..." />
<f:Tab runat="server" TitleRawHtml="<span class='highlight'>标签二</span>" />
<f:Button runat="server" Text="LeftStart" ToolTipRawHtml="第一行<br>第二行" ToolTipType="Qtip" />
```
```csharp
// 后置代码
node.TextRawHtml = new RawHtml("<span class=\"highlight\">{0}</span>", HttpUtility.HtmlEncode(node.Text));
ShowNotify(new RawHtml("已选择：" + sb.ToString()));   // 消息框
```

### Core-MVC（Fluent API）—— `.XxxRawHtml(new RawHtml(...))`

```csharp
F.MenuHyperLink().TextRawHtml(new RawHtml("<span class='hot'>新</span> 报表"))
F.Tab().TitleRawHtml(new RawHtml("<span class='highlight'>标签二</span>"))
@(F.Button().Text("LeftStart").ToolTipRawHtml(new RawHtml("第一行<br>第二行")))

// Controller / 后置
ShowNotify(new RawHtml("已选择：" + sb.ToString()), MessageBoxIcon.None);
```

### Core-RazorForms / RazorPages（TagHelper）—— 下划线便捷 `_XxxRawHtml="..."`

```html
@* 字符串便捷形式（推荐）：直接写 HTML 字符串 *@
<f:MenuHyperLink _TextRawHtml="<span class='hot'>新</span> 报表" NavigateUrl="..." />
<f:TreeNode _TextRawHtml="<span class='nodetitle'>驻马店市</span>，位于……" NodeID="zmd" />
<f:RenderField _HeaderTextRawHtml="姓名<br>（换行）" DataField="Name" />

@* 含 Razor 变量时用表达式形式 *@
<f:RenderField _HeaderTextRawHtml="@("入学年份<i class=\"f-icon custom-filter\"></i>")" DataField="EntranceYear" />
<f:CheckBox _SwitchOnTextRawHtml="@ViewBag.OnText" _SwitchOffTextRawHtml="@ViewBag.OffText" />
```
```csharp
// 后置代码（.cshtml.cs）——与 Fluent/Pro 相同，用 new RawHtml(...)
ShowNotify(new RawHtml("已选择：" + sb.ToString()), MessageBoxIcon.None);
notify.MessageRawHtml = new RawHtml("<div class=\"box\">...</div>");
CheckBox5.SwitchOnTextRawHtml = new RawHtml("<i class=\"f-icon check\"></i>");
```

### FineUI.Java（Thymeleaf 方言）—— 单属性便捷 `xxx-raw-html="..."`（直接写 HTML，无下划线前缀）

```html
<!-- markup 里直接写 HTML 字符串（不像 Core 需要下划线前缀） -->
<f:tree-node text-raw-html="<span class='nodetitle'>驻马店市</span>，位于……" node-id="zmd" />
<f:render-field header-text-raw-html="入学年份<i class='f-icon custom-filter'></i>" data-field="EntranceYear" />
<f:grid empty-text-raw-html="<div class='grid-empty-text'>没有数据</div>"></f:grid>
```
```java
// 页面类（.java）——用 new RawHtml(...)，setter 形式；支持 %s/%d 格式化参数（同 C#）
import com.fineui.java.core.RawHtml;
import com.fineui.java.core.Notify;

labResult.setTextRawHtml(new RawHtml("<span class=\"highlight\">%s</span>",
        org.springframework.web.util.HtmlUtils.htmlEscape(node.getText())));
CheckBox5.setSwitchOnTextRawHtml(new RawHtml("<i class=\"f-icon f-iconfont f-iconfont-check\"></i>"));
Notify notify = new Notify();
notify.setMessageRawHtml(new RawHtml("已选择：<b>%s</b>",
        org.springframework.web.util.HtmlUtils.htmlEscape(name)));
notify.show();
```

## 概念 → 各写法对照

| | F.js | Pro (aspx) | Core-MVC (Fluent) | Core-TagHelper (标签) | Java (Thymeleaf) |
|--|------|-----------|-------------------|------------------------|------------------|
| 声明可信 HTML | `F.rawHtml('...')` | `XxxRawHtml="..."` | `.XxxRawHtml(new RawHtml("..."))` | `_XxxRawHtml="..."` 或 `XxxRawHtml="@(new RawHtml("..."))"` | `xxx-raw-html="..."`（直接写 HTML） |
| 后置代码赋值 | — | `x.XxxRawHtml = new RawHtml(...)` | `x.XxxRawHtml = new RawHtml(...)` | `x.XxxRawHtml = new RawHtml(...)` | `x.setXxxRawHtml(new RawHtml(...))` |
| 消息框 | `showNotify(F.rawHtml(...))` / `F.alert({message: F.rawHtml(...)})` | `ShowNotify(new RawHtml(...))` | `ShowNotify(new RawHtml(...))` | `ShowNotify(new RawHtml(...))` | `notify.setMessageRawHtml(new RawHtml(...)); notify.show()`；示例基类可用 `showNotify(new RawHtml(...))` |

## v16.1.0 的清空与普通文本

仅 Core/Java：`TextRawHtml = null` / `setTextRawHtml(null)` 会同时清空文字和关闭 `TextRaw`；`new RawHtml(null)` 则表示明确按 HTML 显示空内容。只想关闭 HTML 显示而保留文字时设置 `TextRaw=false`；从已开启 Raw 的文字切回普通文本时，应先关闭标记，再设置文字，Label 同时保持 `EncodeText=true`。仅设置 `Text` 不会自动关闭原标记。标题、提示及其他 RawHtml 便捷入口同样处理。Pro 继续按本身版本的实现核对，不套用这项 Core/Java 变化。

### Core MVC / RazorPages 的 UIHelper 即时更新

自 v16.1.0 起，以下规则适用于 Core MVC/RazorPages 的 UIHelper，不套用到控件创建的流式方法、标签、Core RazorForms 控件属性、Pro、Java 或 F.js setter。支持 Raw 的文字方法使用可选可空布尔参数，例如 `UIHelper.Label("labResult").Text(text, textRaw: false)`；省略或 null 保留浏览器当前 Raw，false/true 才同时修改。`TextRaw(false)` 等方法只改变已有内容的显示方式，`TextRawHtml(new RawHtml(html))` 等方法同时设置两项，传 null 清空并撤销 Raw。标题、提示、确认文字、开关文字及表格提示和表头遵循相同规则。false 不强制开启 EncodeText；Label 要显示字面 HTML 时仍须保持 EncodeText=true。

Label、HyperLink、LinkButton 的旧 `encodeTextOnServerSide` 参数已删除。旧 `Text(html, true)` 仍可能编译，但已变为 Raw=true；旧工程必须检查这些调用，不按旧编码含义继续使用。表格列更新按表格 ID 与 ColumnID 定位，例如 `UIHelper.RenderField("Grid1", "Name").HeaderText(text, headerTextRaw: false)`。

同一列帮助类也可调用 `Width(200)` 更新固定列宽。只改 HeaderText/Raw 时保留活动编辑器；修改列宽会刷新表体布局并结束活动编辑，应先保存未提交输入。两者都保留已有行数据及选择。

## 关键约束

1. **优先单属性便捷写法**，不要写「`Text` + `TextRaw` 两个属性」。命名一律 `Xxx` → `XxxRawHtml`。
2. **只对开发者确信可信的 HTML 用它**；来自**用户输入 / 数据库**的内容**不要**声明为 RawHtml，让其保持默认转义。可信内容里若拼接了不可信片段，先 `HttpUtility.HtmlEncode(...)`（C#）再拼。
3. **消息框用 `ShowNotify(new RawHtml(...))`**；`Alert.Show(new RawHtml(...))` 虽存在但示例中不用它。F.js 用 `F.alert({ message: F.rawHtml(...) })` 对象配置形式，**不是** `F.alert(F.rawHtml(...))` 直传。
4. **Core TagHelper 便捷形式**：markup 里直接写 HTML 字符串用 `_XxxRawHtml="..."`（下划线前缀）；含 Razor 变量/表达式用 `_XxxRawHtml="@(...)"` 或 `XxxRawHtml="@(new RawHtml(...))"`。**Java 便捷形式**：`xxx-raw-html="..."`（kebab-case，直接写 HTML 字符串，**无**下划线前缀）；服务端 `x.setXxxRawHtml(new RawHtml(...))`、消息实例 `notify.setMessageRawHtml(new RawHtml(...))`。
5. **（Pro 大坑）`XxxRawHtml`（RawHtml 类型）便捷属性绝不能加 `[Browsable(false)]` 或 `[DesignerSerializationVisibility(Hidden)]`**——否则 aspx 里 `TextRawHtml="..."` 声明式用法会直接抛分析器错误、页面打不开。（这是控件开发者约束；使用者只要按上面写法即可。）
6. **不要生成旧的内联 `<raw>...</raw>`**。Core/Pro/F 只为老项目保留兼容，推荐配置会用 `AllowDangerousRawTag=false` 将其关闭；FineUI.Java 不提供该能力。
7. **关闭脚本文本兼容入口**：新项目同时设置 `AllowDangerousScriptTag=false`，禁止服务端把控件文案中的 `<script>` 片段解释为 JavaScript 表达式。客户端动态 HTML 使用 `F.rawHtml(...)` 明确声明，业务动作使用具名函数与 `ClickHandler`。

## 推荐的严格配置

官方示例、空项目、AppBox 与 QuickStart 采用严格模式；新项目也应保持一致：

```xml
<!-- FineUI.Pro / Web.config -->
<FineUI.Pro AllowDangerousRawTag="false" AllowDangerousScriptTag="false" />
```

```json
// FineUI.Core / appsettings.json
"FineUI": {
    "AllowDangerousRawTag": false,
    "AllowDangerousScriptTag": false
}
```

启用严格模式后先全局搜索 `<raw>` 和控件文案中的 `<script>`，按上文改为 RawHtml 与具名客户端函数。来自用户输入或数据库的内容保持普通字符串并接受默认 HTML 编码。

## See also

- [stacks.md](stacks.md)：各写法总览与命名规律
- `表格` 技能：列头/单元格的可信 HTML（`RendererFunction` 返回的 HTML 需自行保证可信）
