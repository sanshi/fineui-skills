# FineUI 基础分类（Foundation）

搭建任何 FineUI 页面的通用基础。**先用本分类判定“哪种写法”、搭好页面骨架、掌握可信 HTML；再进具体组件分类（如 `表格`）。**

## 术语：4 部署栈（Core 含 3 种开发模式）

| 部署栈 | 开发模式 | 前台写法 |
|--------|---------|---------|
| **F.js** | —（纯 JavaScript） | `F.create({ type:'Xxx', ... })` |
| **Pro** | WebForms | `<f:Xxx runat="server">` |
| **Core** | **MVC**（经典 MVC） | **Fluent API** `Html.F().Xxx()...` |
| **Core** | **RazorForms**（Core 推荐） | **TagHelper** `<f:Xxx>`（PascalCase） |
| **Core** | **RazorPages** | **TagHelper** `<f:Xxx>`（PascalCase） |
| **Java** | Spring Boot | **Thymeleaf 方言标签** `<f:xxx>`（kebab-case） |

> `Fluent API` / `TagHelper` 是**前台写法**、不是模式名；Core 模式说 MVC / RazorForms / RazorPages。RazorForms 与 RazorPages 共用 TagHelper 标签，但数据初始化/事件不同。
> Java 与 Core RazorForms 都支持有状态标签和后台事件。四栈共用 F.js 控件，资源加载、客户端 ID 和回发入口仍要按项目确认。详见[开发模式](references/stacks.md)。

## 何时使用（When to Use）

- 判定一个 FineUI 项目属于哪种写法，避免生成错端代码
- 从零搭一个页面（页面骨架、PageManager、Region/ViewPort 布局）
- 用 `F.create` / Fluent / TagHelper 创建组件
- 让文本按 HTML 原样输出（可信 HTML / RawHtml）
- 理解属性命名、全局配置项

## 开始前（Before You Start）—— 先判定写法

先确认项目模式与准确产品版本，再查对应的在线资料和同模式示例。读取顺序见 [在线资料](references/agent-tools.md)；官网不可访问时继续使用本分类与项目中的证据，不推测已经核对过的 API。

> 判定线索：纯前端 `.html` + `F.create` → **F.js**；`.aspx` + `<f:Xxx runat="server">` → **Pro**；`Controllers/` + `Views/*/Index.cshtml` 用 `Html.F()` → **Core-MVC**；`Pages/*.cshtml` + `<f:Xxx>` 标签 → **Core-RazorForms** 或 **Core-RazorPages**，以全局 EnableRazorForms 和服务器类上的可继承 `[NoRazorForms]` 为准。启用[源生成器](references/razorforms-fields.md)的 RazorForms 页面即使有控件字段，也可以没有 `.cshtml.designer.cs`，不能据此判断模式；`.html` 里 `<html xmlns:f="http://fineui.com/java">` + `<f:xxx>` 小写标签、`pom.xml`/`mvnw` + 页面类带 `@FineUIPage` → **Java（Spring Boot）**。

混合项目全局开启 Core RazorForms 时，需要原生 RazorPages 行为的页面使用可继承的 `[NoRazorForms]` 类标记，不生成 PageManager 每页模式 setter。独立上传、下载和 JSON 接口无需标记；三种 Core 共用 UI JSON，但原生模式不使用 Core RazorForms 的控件状态恢复和模板重跑。具体骨架与请求边界见下方 page-scaffold、events-postback。

## 各写法速览（创建一个组件）

```javascript
// F.js
F.create({ type: 'Panel', renderTo: '#wrap', id: 'Panel1', title: '面板', bodyPadding: 10 });
```
```aspx
<%-- Pro（WebForms）--%>
<f:Panel ID="Panel1" runat="server" Title="面板" BodyPadding="10px"></f:Panel>
```
```csharp
// Core-MVC（Fluent API）
@(Html.F().Panel().ID("Panel1").Title("面板").BodyPadding(10))
```
```html
<!-- Core-TagHelper（RazorForms / RazorPages 相同）-->
<f:Panel ID="Panel1" Title="面板" BodyPadding="10"></f:Panel>
```
```html
<!-- FineUI.Java（Thymeleaf 方言：标签 + 属性全 kebab-case）-->
<f:panel id="Panel1" title="面板" body-padding="10"></f:panel>
```

## 参考文档（Documentation Reference Files）

| 文件 | 何时读 |
|------|--------|
| [references/stacks.md](references/stacks.md) | 各写法差异总表、判定线索、命名约定、全局配置 |
| [客户端资源](references/client-resources.md) | 区分 v16.2、v16.3 和 v16.4 的文件名与 jQuery 依赖，动态创建、分包、语言包 |
| [references/page-scaffold.md](references/page-scaffold.md) | 最小页面骨架、PageManager 位置、Region/ViewPort 布局、共享 `_Layout` |
| [references/events-postback.md](references/events-postback.md) | `ClickHandler`、服务端事件、Core RazorForms 同步／异步事件命名、`F.customEvent` 按名称映射、后台事件授权、Pro 两个兼容开关与 Grid 行命令 |
| [references/razorforms-fields.md](references/razorforms-fields.md) | Core RazorForms 字段生成、NuGet 和 DLL 配置、BAT 兼容与迁移 |
| [references/razorforms-compatibility.md](references/razorforms-compatibility.md) | Core v16.1.1 本页旧事件、对象绑定兜底和 UIHelper 边界 |
| [references/rawhtml.md](references/rawhtml.md) | 可信 HTML：`F.rawHtml` / `XxxRawHtml` / `new RawHtml(...)` |

## 相关分类（Related Skills）

- `表格`：数据表格（最复杂组件，各写法完整对照（含 Java））
- `表单` / `数据列表` / `树` / `窗口` / `容器` / `布局` / `按钮` / `主题设置`：各组件与主题
- `版本升级`：版本升级（识别破坏性变更）

## 约束与规则（Constraints & Rules）

1. **先确认运行模式**：F.js 属性使用 camelCase，C# 三模式使用 PascalCase，Java 标签和属性使用 kebab-case。Core RazorForms 推荐标签与后台控件事件；从 v16.1.1 起也兼容既有流式声明与本页 OnPost，不能仅凭声明风格判断模式。
2. **PageManager 位置**：Pro 写在 aspx 页面内（`<f:PageManager>`）；**Core 三模式统一放在共享 `_Layout.cshtml` 的 `@F.PageManager`**；**Java 放在共享 `shared/layout.html`（`<f:styles>`/`<f:scripts>` 槽）+ 可选实现 `FineUIPageManagerInitializer` bean 做页面级配置**。三者业务页都不写 PageManager。
3. **文本默认 HTML 编码（v15.2）**：要原样输出 HTML 必须声明可信 HTML（`F.rawHtml` / `XxxRawHtml` / `new RawHtml(...)`），来自用户输入/数据库的内容不要声明。详见 [references/rawhtml.md](references/rawhtml.md)。
4. **绝不编造 API**：不确定的属性/方法去查官网公开 API 与同模式官方示例。不同写法名称不同，别硬套（如 Grid 列 F.js `text`/`field` ↔ C# `HeaderText`/`DataField` ↔ Java `header-text`/`data-field`）。
5. **各栈启用标签**：Core 启用 TagHelper 需 `_ViewImports.cshtml` 的 `@addTagHelper *, FineUI.Core`，CSS/JS 用 `@F.RenderCss()` / `@F.RenderScript()`；**Java 页面根标签声明方言命名空间 `<html xmlns:f="http://fineui.com/java">`，CSS/JS 由母版里的 `<f:styles>` / `<f:scripts>` 输出**。
6. **按事件入口选择签名**：Pro 与 Core RazorForms 推荐同步控件事件返回 void，按钮使用 `(object sender, EventArgs e)`，表格等事件使用对应专用 EventArgs；Java 使用自身事件类型。Core RazorForms v16.1.1 的本页旧 OnPost 可以返回 IActionResult/UIHelper.Result()，与普通 RF 事件共存；UIHelper 即时更新不保证同步后台控件属性或持久恢复。Core RazorForms 控件字段合并到 `partial` 页面模型，按项目配置选择源生成器或旧工具。详见 [旧事件兼容](references/razorforms-compatibility.md)。
7. **客户端动作只写具名函数**：Pro/Core 用 `ClickHandler="onXxxClick"`，Java 用 `click-handler="onXxxClick"`，函数首参为 `event`。不要在新代码中使用 `OnClientClick` / `on-client-click` 或把脚本塞进 Handler；详见 [references/events-postback.md](references/events-postback.md)。
8. **Core RazorForms 事件名默认省略 `Async`**：标签推荐写 `OnClick="btnSave_Click"`，后台可用同步的 `void btnSave_Click(...)` 或异步的 `async Task btnSave_ClickAsync(...)`，切换实现时标签不变；两者并存时优先异步方法，异步事件不要使用 `async void`。完整 `Async` 名称只作兼容说明，详见 [references/events-postback.md](references/events-postback.md)；此命名规则不套用到 Pro、Java 或 Core 的其他模式。
9. **RazorForms 与 Java 的页面入口**：首屏和 FineUI 控件回发都执行 `Page_Init`，Core 异步查询可用 `Task Page_InitAsync`；控件绑定后执行 `Page_Load`。原生 RazorPages 仍用 `OnGet`，MVC 仍用 Action。Core 三模式与 Java 的 FineUI 首屏和 UI 回发都使用 JSON；官方 Core 示例项目显式启用严格 CSP，类库本身默认不开启。

## v16.1.0 常用默认值与边界

表格默认每页 20 行、双击进入编辑，TimePicker 默认间隔 15 分钟，基础主题为 `pure_black`；需要其他行为时明确配置。`Tab`、`AccordionPane` 内容区固定无圆角；Core/Java 的 `Accordion`、`Form`、`SimpleForm`、`Grid`、`RegionPanel`、`TabStrip`、`Tree` 不直接承载 iframe，需要 iframe 时使用支持的 Panel、Window 等容器。未设置的可继承属性和明确的 `0`、空串要区分；Java 的可空 getter 读取后先判空。

普通内容区的相邻按钮除最后一个外使用 `marginr`，保留已有类名；工具栏、按钮组和已有布局间距的不重复添加。升级现有项目时读取[版本升级](../upgrade/overview.md)，按实际模式处理生命周期、空值和类型变化。

## 官方资源（Official Resources）

- 在线 API：JS https://fineui.com/js/api/ · Pro https://fineui.com/pro/api/ · Core https://fineui.com/core/api/
- 官网与示例：https://www.fineui.com/
- **FineUI.Java** 的标签属性使用 kebab-case。先查同版 Java 示例或 API，再核对后台方法、事件参数及适用版次。
