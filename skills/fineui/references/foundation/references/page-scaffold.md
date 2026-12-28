# 页面骨架（Page Scaffold）—— 从零搭一个 FineUI 页面

一个最小可运行页面在各写法里的结构。**先看关键差异，再看代码。**

## 关键点（务必先知道）

1. **PageManager 是必备控件，但放置位置不同**：
   - **Pro（WebForms）**：`<f:PageManager>` 写在 **aspx 页面内**（`<form runat="server">` 里）。
   - **Core 三模式**：PageManager **不写在业务页**，而是统一放在**共享布局 `_Layout.cshtml`** 里的 `@F.PageManager`。Core 也提供 `<f:PageManager>` 标签，但普通业务页沿用共享布局，不重复声明。
   - **Java（Spring Boot）**：不写 PageManager 控件；共享母版 `shared/layout.html` 用 `<f:styles>`/`<f:scripts>` 输出 CSS/JS，页面级/按用户配置由实现 `FineUIPageManagerInitializer` bean 完成（渲染前回调）。
2. **CSS/JS 引入**：Core 在 `_Layout.cshtml` 里用 `@F.RenderCss()` / `@F.RenderScript()`（Pro 由 PageManager 自动注入）；**Java 由母版里的 `<f:styles>`（head）/ `<f:scripts>`（body 末）输出**。
3. **启用标签**：Core 需 `_ViewImports.cshtml` 里 `@addTagHelper *, FineUI.Core` + `@using FineUI.Core`；**Java 在页面根标签声明方言命名空间 `<html xmlns:f="http://fineui.com/java">`，并用 `layout:decorate="~{shared/layout}"` 装饰母版**。

---

## Core 混合项目中的原生页面

全局开启 RazorForms 时，某个 FineUI 页面明确需要完全绕开 RazorForms 状态与生命周期，在模型类或共同基类上添加可继承的 `[NoRazorForms]`：

```csharp
[NoRazorForms]
public class StudentEditModel : PageBase
{
    public void OnGet()
    {
        // 加载首屏资料。
    }

    public IActionResult OnPostSave(string name)
    {
        UIHelper.Label("labResult").Text(name);
        return UIHelper.Result();
    }
}
```

不要生成 `PageManager.Instance.EnableRazorForms=false`、旧名或标签/流式模式设置，它们已废弃，设置时明确报迁移错误。全局 `EnableRazorForms` 配置仍保留。普通独立上传、下载、JSON 接口不要求标记，请求不携带 Core RazorForms 专属字段时，会自然进入原生 Handler。

三种 Core 模式共用首屏和响应 JSON；只有 Core RazorForms 使用模板重跑、控件内 `_dirtyKeys` 和 `__FSTATE`。原生 POST 不执行 OnGet、Page_Load 或模板重跑，也不保持后台控件状态。CSP 策略独立于模式，原生页面可以使用严格策略。

v16.1.1 起，仅为了保留本页 Url.Handler/OnPost/Parameter 不必添加该标记；旧事件可与后台控件事件共用 RazorForms 管线。见 [旧事件兼容](razorforms-compatibility.md)。

## 1) F.js —— 纯前端

以下 v16.4.0 示例使用 `FineUI.js` 全量包，页面无需额外加载 jQuery。假定 HTML 与 `FineUI.js`、`FineUI.css` 同级。若需要内置 jQuery，改用 `FineUI_jquery.js`。外部提供 jQuery 或维护旧版页面时见[脚本版本对照](client-resources.md)。

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <link href="FineUI.css" rel="stylesheet" />
    <link href="themes/pure_black/theme.css" rel="stylesheet" />
</head>
<body>
    <div id="wrap1"></div>

    <script src="FineUI.js"></script>
    <script src="lang/zh_CN.js"></script>
    <script>
        F.init({ theme: 'pure_black', language: 'zh_CN' });   // 可选：主题/语言
        F.ready(function () {
            F.create({
                type: 'Button', text: '点击弹出对话框', renderTo: '#wrap1',
                handler: function () {
                    F.alert({ message: '你好 FineUI' });
                }
            });
        });
    </script>
</body>
</html>
```

`F.create` 工厂：`type`（组件类型）+ `renderTo`（挂载点）+ `id` + `items`（子组件）。全屏 Region 布局：

```javascript
F.create({
    type: 'Panel', renderTo: document.body, isViewPort: true, layout: 'region',
    items: [
        { type: 'Panel', region: 'top',    title: 'Top',    split: true },
        { type: 'Panel', region: 'left',   title: 'Left',   width: 200, split: true },
        { type: 'Panel', region: 'center', title: 'Center' }
    ]
});
```

---

## 2) Pro —— WebForms（三件套：aspx + aspx.cs + aspx.designer.cs）

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Hello.aspx.cs" Inherits="Xxx.Hello" %>
<!DOCTYPE html>
<html>
<head runat="server"><title></title></head>
<body>
    <form id="form1" runat="server">
        <f:PageManager ID="PageManager1" runat="server" />   <%-- ← 必备，页面内 --%>
        <f:Button ID="btnHello" runat="server" Text="点击弹出对话框" OnClick="btnHello_Click" />
    </form>
</body>
</html>
```
```csharp
// Hello.aspx.cs
public partial class Hello : PageBase {
    protected void Page_Load(object sender, EventArgs e) { }
    protected void btnHello_Click(object sender, EventArgs e) {
        Alert.Show("你好 FineUI.Pro！", MessageBoxKind.Warning);
    }
}
// Hello.aspx.designer.cs（自动生成）：protected global::FineUI.Pro.PageManager PageManager1; protected global::FineUI.Pro.Button btnHello;
```
全屏布局：`<f:PageManager AutoSizePanelID="Panel1" />` + `<f:Panel Layout="Region"><Items><f:Panel RegionPosition="Top" .../></Items></f:Panel>`。

新项目在 `Web.config` 的 `<FineUI.Pro>` 节点采用推荐模式：

```xml
<FineUI.Pro EnableImplicitPostBack="false"
           EnableImplicitChangeEvents="false"
           AllowDangerousRawTag="false"
           AllowDangerousScriptTag="false" />
```

这样声明服务端事件即可自动回发，纯客户端控件只写 `ClickHandler`；完整规则见 [events-postback.md](events-postback.md)。

---

## 3) Core-MVC —— Fluent API（Index.cshtml + Controller）

业务页（**无 PageManager**）：

```cshtml
@{ ViewBag.Title = "Hello"; var F = Html.F(); }

@section body {
    @(F.Button().ID("btnHello").Text("点击弹出对话框").OnClick(Url.Action("btnHello_Click")))
}
```
```csharp
// HelloController.cs
[Area("Basic")]
public class HelloController : BaseController {
    public IActionResult Index() => View();

    [HttpPost, ValidateAntiForgeryToken]
    public IActionResult btnHello_Click() {
        Alert.Show("你好 FineUI！", MessageBoxKind.Warning);
        return UIHelper.Result();
    }
}
```

**共享布局**（PageManager 在此，三模式通用结构）`Views/Shared/_Layout.cshtml`：

```cshtml
@{ var F = Html.F(); }
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    @F.RenderCss()              @* 引 FineUI 样式 *@
</head>
<body>
    @Html.AntiForgeryToken()
    @F.PageManager             @* ← 必备控件，统一在布局里 *@
    @RenderSection("body", true)
    @F.RenderScript()          @* 引 FineUI 脚本 *@
</body>
</html>
```

Core 新项目的 `appsettings.json` 同时关闭两类危险兼容入口：

```json
"FineUI": {
    "AllowDangerousRawTag": false,
    "AllowDangerousScriptTag": false
}
```

服务注册只调用一次 `services.AddFineUI(Configuration)`。它会登记 FineUI 模型绑定器，并在 `EnableRazorForms=true` 时自动加入 RazorForms 所需过滤器；不要再在 `AddRazorPages(...)` 中手工添加 `RazorFormsFilter`，该配置已经多余。FineUI.Core v16.0 的最低运行环境是 .NET 8；NuGet 对 `Microsoft.AspNetCore.Mvc.NewtonsoftJson` 仅要求 8.0.31 或更高版本，不设上限。宿主应显式引用与自身 ASP.NET Core 主版本一致的适配包。

---

## 4) Core-RazorForms —— TagHelper 与 partial 页面模型

```cshtml
@page
@model Xxx.HelloModel
@{ ViewBag.Title = "Hello"; }

@section body {
    <f:Button ID="btnHello" Text="点击弹出对话框" OnClick="btnHello_Click"></f:Button>
}
```
```csharp
// Hello.cshtml.cs
public partial class HelloModel : PageBase
{
    protected void btnHello_Click(object sender, EventArgs e)
    {
        Alert.Show("你好 FineUI！", MessageBoxKind.Warning);
    }
}
```

启用编译时自动生成后，在 `Hello.cshtml` 中新增按钮并保存，**编译一次 Web 项目**，就能在 `Hello.cshtml.cs` 中看到 `btnHello` 字段。生成的字段声明默认只存在于内存中，磁盘上不会生成 `Hello.cshtml.designer.cs`。无需手写同名字段。仍使用 BAT 的项目沿用原流程，详见[设计时字段的自动生成](razorforms-fields.md)。

PageManager 的输出仍在 `Pages/Shared/_Layout.cshtml`（`@F.PageManager` + `@F.RenderCss()`/`@F.RenderScript()`，结构与 MVC 版一致）。配置赋值统一放在后台：应用基类的 `OnPageHandlerExecuting` 在首屏和控件回发时调用 `AppPageManagerInitializer.Initialize(PageManager.Instance, Request)`；RazorForms 单页在 `Page_Init` 使用 `PageManager.Instance` 属性赋值（MVC 用返回视图的 Action，原生 RazorPages 用 `OnGet`）。不要将 Cookie 初始化再放回布局，避免覆盖已经确定的单页配置。

---

## 5) Core-RazorPages —— TagHelper（两件套：cshtml + cshtml.cs，无 designer）

```cshtml
@page
@model Xxx.HelloModel
@{ ViewBag.Title = "Hello"; }

@section body {
    <f:Button ID="btnHello" Text="点击弹出对话框" OnClick="@Url.Handler(&quot;btnHello_Click&quot;)"></f:Button>
}
```
```csharp
// Hello.cshtml.cs（普通 PageModel，无 designer）
public class HelloModel : PageBase {
    public void OnGet() { }
    public IActionResult OnPostBtnHello_Click() {
        Alert.Show("你好 FineUI！", MessageBoxKind.Warning);
        return UIHelper.Result();
    }
}
```
PageManager 同样在 `Pages/Shared/_Layout.cshtml`。

---

## 6) FineUI.Java —— Spring Boot + Thymeleaf 方言（两件套：`.html` + 页面类 `.java`，无 designer）

业务页 `templates/basic/hello.html`（**无 PageManager**，标签/属性全 kebab-case）：

```html
<!DOCTYPE html>
<html xmlns:f="http://fineui.com/java" layout:decorate="~{shared/layout}">
<head><title>FineUI.Java · Hello</title></head>
<body>
    <th:block layout:fragment="body">
        <f:button id="btnHello" text="点击弹出对话框" on-click="btnHello_Click"></f:button>
    </th:block>
    <!-- 页面专属脚本放这里（须在 f:scripts 之后） -->
    <th:block layout:fragment="script"></th:block>
</body>
</html>
```
```java
// HelloPage.java —— @FineUIPage 路由 + extends FineUIPageBase；控件字段手动声明（同名 = 标签 id）
package com.fineui.java.examples.basic;

import com.fineui.java.core.*;
import com.fineui.java.core.controls.Button;

@FineUIPage("basic/hello")
public class HelloPage extends FineUIPageBase {

    Button btnHello;   // 与标签 id="btnHello" 同名，框架自动绑定

    public void Page_Load(Object sender, EventArgs e) { }

    public void btnHello_Click(Object sender, EventArgs e) {   // 返回 void，无需 UIHelper.Result()
        Alert.show("你好 FineUI.Java！", MessageBoxKind.Warning);
    }
}
```

**共享母版**（PageManager 相当物在此）`templates/shared/layout.html`：唯一写 `html/head/body` 骨架的地方，`<f:styles>` 在 head 输出 CSS、`<f:scripts>` 在 body 末按当前版本、`fineui.js-library` 和页面所需模块输出脚本、语言包与 `FineUIPageConfig` 非执行 JSON 数据块，由外部运行时读取配置并启动页面：

```html
<!DOCTYPE html>
<html f:lang="true" xmlns:f="http://fineui.com/java">
<head>
    <meta charset="UTF-8" />
    <title layout:title-pattern="$CONTENT_TITLE">FineUI.Java</title>
    <f:styles></f:styles>                          <!-- CSS 输出到 head（先行、无 FOUC） -->
</head>
<body>
    <th:block layout:fragment="body"></th:block>   <!-- 各页 body 片段注入这里 -->
    <f:scripts></f:scripts>                         <!-- JS、语言包和页面 JSON 配置输出到 body 末 -->
    <th:block layout:fragment="script"></th:block> <!-- 页面专属脚本（在 f:scripts 之后） -->
</body>
</html>
```

页面级/按用户配置（主题/语言/显示模式）实现一个 `FineUIPageManagerInitializer` bean，全站默认走 `application.properties` 的 `fineui.*` 键（见 [stacks.md](stacks.md) 命名约定）。

---

## 骨架层面对比

| 维度 | Pro (WebForms) | Core-MVC | Core-RazorForms | Core-RazorPages | Java (Spring Boot) |
|------|----------------|----------|-----------------|-----------------|--------------------|
| 页面语法 | `.aspx` `<f:...>` | `Index.cshtml` Fluent | `.cshtml` TagHelper | `.cshtml` TagHelper | `.html` Thymeleaf `<f:xxx>` |
| 文件件数 | 3（aspx/cs/designer） | 2（cshtml + Controller） | 2（cshtml/cs），旧工具另生成设计文件 | 2（cshtml/cs） | 2（html + 页面类 java） |
| 后置基类·方法 | `PageBase`·`Page_Load` | Controller·`Index()`+`[HttpPost]` | `partial` 模型继承 `PageBase`·`Page_Init`+`Page_Load` | `PageBase`·`OnGet`+`OnPostXxx` | `FineUIPageBase`·`Page_Init`+`Page_Load` |
| 事件绑定 | `OnClick="方法名"` | `Url.Action("...")` | `OnClick="方法名"` | `@Url.Handler("...")` | `on-click="方法名"` |
| 回发结尾 | 无返回（void） | `return UIHelper.Result()` | 无返回（void） | `return UIHelper.Result()` | 无返回（void） |
| **PageManager 位置** | **页面内 `<f:PageManager>`** | 共享 `_Layout` `@F.PageManager` | 共享 `_Layout` `@F.PageManager` | 共享 `_Layout` `@F.PageManager` | 母版 `<f:styles>`/`<f:scripts>` + Initializer bean |

Core RazorForms / RazorPages 官方项目的 `PageBase` 继承 FineUI.Core 的 `FineUIPageBase`；Java 官方项目的 `PageBase` 继承 FineUI.Java 的 `FineUIPageBase`。两端的框架基类都提供回发判断与 URL 查询参数辅助方法：Core 用 `GetQueryIntValue("id")`，Java 用 `getQueryIntValue("id")`，缺失或无效时默认返回 `0`。需要其他回退值时传第二个参数；查出 ID 后仍要检查记录和权限。MVC 控制器不使用这两个页面基类。

> Region 布局各端一致：顶层 `Layout=Region` 的 Panel（Pro 用 `AutoSizePanelID` 撑满、Core/Java 用 `IsViewPort=true` / `is-view-port="true"`），子 Panel 用 `RegionPosition = Top/Left/Center/Right/Bottom`（Java `region-position="Top"`）定位。

## See also

- [stacks.md](stacks.md)：各写法与命名约定
- [rawhtml.md](rawhtml.md)：可信 HTML
- `表格` 技能：在骨架里放一个数据表格
