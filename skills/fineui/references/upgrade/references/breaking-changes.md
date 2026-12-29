# FineUI 破坏性变更清单（v10+）

按大版本从新到旧列出**面向使用者的破坏性变更**及迁移办法。**只覆盖 v10 及以上**；v9 及以下不在范围内。

> **完整逐条以官方在线发布历史为准**：https://fineui.com/versions/ （在其中搜索“不兼容”）。本清单是高影响项的精炼；升级跨越多个大版本时，把区间内每个版本的“不兼容”条目都过一遍。

## v16.4.3

- 表格的客户端平均值忽略空白，零仍参与。列同时设置字段或列渲染函数和命令时会显示正文。
- 行和卡片里的 `params.renderer` 返回 HTML，判断和计算取原值。表尾合计回调改写内容时，请给拼入的业务文字编码。
- Core 和 Java 检查同一控件内重复的树节点和行 ID。标题栏工具默认参与 Tab 导航。
- AppBox 升级旧库前需备份并停机。脚本路径、各端搜索词和复测数据见 [v16.4.3 升级指南](v16.4.3.md)。

## v16.4.2

- 树表格收起后默认移除子行元素。统计本页记录改用 `forEachPageRow`，模板输入值按行 ID 保存并恢复。仍依赖原有元素的页面参见[旧模板如何临时保留子行](v16.4.2.md#旧模板如何临时保留子行)。
- 旧遍历回调在子层返回 `false` 也会停止整次遍历。只想跳过当前项时用不带返回值的 `return`。
- Java 检查样式和布局属性的空字符串判断，以及 `DropDownBox.userInput` 的 JavaBeans 写入。旧方法、替代写法和复测步骤见 [v16.4.2 升级指南](v16.4.2.md)。
- Pro 的 `CheckBoxField` 已废弃，不推荐用于新代码。可交互旧列会阻止快速过滤，改用 `RenderCheckField` 前须确认提交时机。见[复选框列迁移专题](pro-checkbox-field.md)。

## v16.4.1

- `TriggerBox` 仅有一个具名按钮且无原业务图标时，它会自动响应回车和已开启的失焦、输入区点击动作。只许点击时显式设 `IsDefault="false"`。单、双触发器的显式回车目标优先于默认操作。
- 输入框内置按钮改用原生 `button`，去掉选择器对 `i` 标签的限制。选择器的清空按钮可能在初始化后才创建。
- 检查 C# 消息框重载的 `0` 和 `default`、Core 行命令的精确类型比较，以及合并新版 Core、Java AppBox 后 `ShowNotify` / `showNotify` 的类别参数。详见 [v16.4.1 升级指南](v16.4.1.md)。

## v16.4.0

**触发器输入框的自动清空独立显示。** 同时设置手工 `Clear` 和自动清空会出现两个 ×。保留内置清空时删除多余的图标，把原来负责取消搜索的处理移到 `OnClearIconClick`。未开启自动清空的手工双按钮仍有效。见[单、双触发器迁移步骤](triggerbox-clear.md)。
优先核对 `ShowSelectedRow=false` 导致无法勾选和选择丢失、格选择默认值、C# 可空属性及 Java 旧 getter。手工资源核对 `FineUI_nojq.js` 改名、`FineUI.js` 不再附带 jQuery、自定义语言包及动态创建所需分包。见 [v16.4.0 按场景迁移](v16.4.md)。

## v16.3.0、v16.3.1

v16.3.0 起展示型 DataList 的点击也会触发 `itemclick`，与 DOM 代理重复时可能打开两次详情。`ResponsiveCardSize` 仍按视口判断，新属性度量表格本身。v16.3.1 弃用旧 Excel 导出列类型。见 [v16.3.x 兼容与导出](v16.3.md)。

## v16.2.0

默认 HtmlEditor 改为内置 Editor.Default，核心资源移除 jQuery UI；Core RazorForms/Java 已有列 ID 的变更会报错，Java 选择列表绑定 null 会清空。具体搜索项、保留旧编辑器的方法及新功能边界见 [v16.2.0 升级检查](v16.2.md)。

## v16.1.2

核对数字舍入、自动清除触发按钮、两参后台事件、F.beforePostBack 移除、隐藏属性手工回传和精度边界。见 [跨过 v16.1.2](v16.2.md#跨过-v1612-时一并核对)。

## v16.1.1 兼容补充

Core RazorForms 已恢复本页旧 Url.Handler/OnPost/Parameter 的兼容，手写 `F.doPostBack` 也可调用本页公开 OnPost；编码网址及固定结构的匿名流式控件可保持原写法，自动 ID 不作为业务接口。Core 旧 Listener 调用语句在普通策略下按函数体兼容，严格 CSP 仍用具名函数。合法业务 JSON 可由成功回调返回 `false` 接管，未接管时仍按完整 UI 响应校验。下方旧版本的迁移记录不再表示这些写法在当前版被禁止。Core RazorForms/Java 的纯动态方法名事件保留首次绑定，可按严格签名回退；模板、明确登记和主动解绑仍优先，符合签名的方法须按可请求入口校验业务权限。Core 的旧 OnGet 动态字段数组及本页 OnPost 也可保留。UIHelper 仍只保证即时更新。详情见 [旧事件兼容](../../foundation/references/razorforms-compatibility.md)和[事件与回发](../../foundation/references/events-postback.md)。

Core 升级到 v16.1.1 时，还须处理两项接口不兼容：`ControlBase.GetPostBackEventReference` 的全部重载已停用，源码调用会编译失败，旧程序集调用会抛出异常；`Parameter.FromEventArgument` 的第二参数由形参名称改为从零开始的数字下标，须修改调用并重新编译宿主及预编译视图。具体替代入口和改前、改后示例见 [v16.1 升级检查](v16.1.md)。这两项变更仅适用于 Core；Pro 的 `GetPostBackEventReference` 保持原行为。

Pro 的 `Grid.PageSizeOptions` 从 v16.1.1 起也改为 `int[]`，与 Core 对齐。后台字符串数组须改为整数数组，并重新编译依赖旧 getter/setter 签名的程序集及预编译网站。ASPX 逗号写法保留，非法选项改为立即报错，`null` 或空数组使用默认值；具体改前、改后代码见 [v16.1 升级检查](v16.1.md)。

v16.1.1 另新增 Core RazorForms / Java 的普通表格回发修改能力。Core RazorForms 普通表格推荐直接修改属性和列集合，旧 `ConfigColumns` 只作为迁移识别项，不再推荐使用；接口保留兼容，见[动态表格升级检查](v16.1.md#dynamic-grid-upgrade)。不要将其误报为接口移除，也不要将复杂编辑表格批量改成普通换列。

## v16.1.0（2026-10-28）

完整操作见 [v16.1 升级检查](v16.1.md)，覆盖以下影响：

- Core 三种模式统一 JSON；Core RazorForms 每轮处理模板，初始化数据按 Page_Init/Page_Load 用途迁移，单页模式改用 `[NoRazorForms]`。
- 严格 CSP 的脚本、动态参数和窗体回调改用结构化动作及具名函数；服务器与浏览器资源同时升级并刷新旧页面。
- Java 首屏 Page_Load 时机改变；选择、查询和页面动作采用新名称，数组及可空类型按新签名读取，已移除的消息脚本入口更换为 show/Command。
- FormRow 按钮直接按列宽布局，窄按钮用 `100% auto`；分页选项、事件参数、列定位及默认值按新版检查。
- 单选 null 与空字符串、日期格式精度、RawHtml 清空和 Raw 显示标记均有明确边界；不能依赖旧值或把显示标记当作内容审查结果。

## v16.0.1

- 三端检查 `F.beforeAjaxSuccess`、`F.beforeAjaxError` 及单次 `complete/success/error` 回调。参数统一成 `(data, textStatus, xhr)`，原始正文从 `xhr.responseText` 读取。`complete` 在应用响应前运行，返回 `false` 会阻止后续回调、默认提示和界面更新。v16.0.1 的 Core、Pro 成功数据为业务响应脚本，Java 为 JSON 文本；Core 从 v16.1.0 起改用 JSON。
- 文件上传沿用普通回发的成功、失败及完成处理，选择的文件保留。需清空时在业务成功后调用 `Reset()` 或客户端 `reset()`，验证失败后可重试。单次加载配置优先于控件和页面默认值。
- Pro 使用 Newtonsoft.Json 13.0.4 或更高版本，核对 `Web.config` 的 `bindingRedirect` 指向实际程序集版本。Core RazorForms 无控件字段的页面可以没有 `.cshtml.designer.cs`，不应补空的手写文件。
- 日期列的 `renderer` 只影响显示，保存和比较按 `fieldFormat`。需要保留时间的字段显式设置如 `yyyy-MM-dd HH:mm:ss`，编辑后核对回传值。

## v16.0.0（2026-09-30）

### 先恢复编译与资源加载

- Core 和 Pro 的程序集与公共命名空间统一为 `FineUI.Core`、`FineUI.Pro`。一起核对项目引用、`using`、配置节中的完整类型名、视图导入及生成的设计时字段。Core 的 `_ViewImports.cshtml` 使用 `@using FineUI.Core` 和 `@addTagHelper *, FineUI.Core`。Pro 在 `Web.config` 的 `system.web/pages/controls` 下登记 `<add assembly="FineUI.Pro" namespace="FineUI.Pro" tagPrefix="f" />`，保留项目自己的标签前缀。重编宿主和引用旧程序集的类库，实际打开一张带控件的页面。
- 搜索写死的 `res.axd`、资源改写规则、CDN 缓存键和 Java 模板中的 `/F/`。Core、Pro 资源不再接收旧 `t` 参数，Java 内嵌资源改到 `/FineUI/`。改用框架生成的地址，在子目录和 iframe 中核对返回的脚本、样式及内容类型。业务的 `/res/` 目录保持原路径。
- 授权文件前缀也改为带点产品名，如 `FineUI.Core.lic.dev.config`。旧前缀仍可读取，两份并存时优先新文件，更新部署脚本时核对实际生效的那一份。

### 核对会改变业务结果的操作

- **回车查询**。`NextFocusControl="btnSearch"` 现在只移动焦点。需要执行查询时改为 `NextClickControl="btnSearch"`，Java 用 `next-click-control="btnSearch"`，F.js 用 `enterClickControl: 'btnSearch'`。已有键盘监听时检查按一次回车只发一次查询。
- **列定位**。Pro 省略 `ColumnID` 时优先使用 `DataField`。依赖旧自动列名或同一字段展示两次的表格应显式命名。将分组、隐藏和可见列一起查重，检查保存的列顺序、过滤条件及脚本能否按新 ID 找到原列。Java 严格检查重复，Core、Pro 及 F.js 可按需开启 `GridStrictColumnIDValidation` 或 `gridStrictColumnIdValidation`。
- **行定位**。Core、Pro 将 `SelectedRowIndex`、`SelectedRowIndexArray` 逐步迁至 `SelectedRowID`、`SelectedRowIDArray`。先配置唯一且稳定的 `DataIDField`，读取数据键用 `GetSelectedDataKeys()`。排序后选中同一笔订单，确认后台仍收到同一主键。只要求刷新后选中第一行时，先核对依赖版本是否支持 [按当前位置选行](../../grid/references/selection.md#按当前位置选行)。旧属性的读写都保持过时。行事件的 `RowIndex` 仍可用于定位当次操作。
- **程序改值**。`updateCellValue` 只有启用单元格编辑才触发 `afteredit`。普通表格改用 `datachange`，点击普通业务复选框也不会产生编辑修改记录，需要保存时显式提交。相同值重复写入不触发这两个事件，`forceUpdate` 不能用来静默处理或清除修改。分别测试改值一次、再次写入同值、保存后重查。
- **旧事件**。Core 和 Pro 的 `TreeNode.OnClientClick` 迁到 `ClickHandler`，`OnClientBlur`、`OnClientTriggerClick` 等改为对应事件的具名 Listener。其它控件保留的旧点击回调仍须按下列顺序核对。

### 处理点击、回发与兼容入口

- **[Core/Pro] 客户端点击统一到具名函数 + `ClickHandler`**。新代码不再使用 `OnClientClick`，也不把脚本串塞进 Handler；Java 只提供 `click-handler`。
  - 回调首参统一为 `event`；要中断确认框、导航或回发必须显式 `return false`。
  - Core/Pro 的执行顺序调整为“表单验证 → beforeclick → 兼容 OnClientClick → click（含 ClickHandler）→ 确认框与回发”，迁移含返回值的菜单项和校验按钮时需回归行为。
- **[Pro] 新增 `EnableImplicitPostBack` 与 `EnableImplicitChangeEvents`**。类库默认均为 `true` 保持老项目行为；新项目推荐都设为 `false`。
  - 动作控件：声明 `OnClick` 等服务端事件即自动回发；纯客户端按钮只写 `ClickHandler`，不再逐个写 `EnablePostBack="false"`。
  - 变化控件：声明 `SelectedIndexChanged`、`TextChanged`、`CheckedChanged` 等即自动回发，不再重复写 `AutoPostBack="true"`；其他控件回发不会连带触发当前字段的变化事件。
  - 显式 `EnablePostBack` / `AutoPostBack` 始终优先。
- **[Pro/Core-RazorForms/Java] 页面级自定义回发统一为 `F.customEvent` + `Page_CustomEvent`**。对象/数组直接作为 JSON 参数；不要再手写 `__doPostBack` 拼接字符串。
  - [Pro] `PageManager.CustomEvent`（ASPX `OnCustomEvent`）与 `GetCustomEventReference` 已废弃，仅保留运行兼容。
- **[Pro/Core-RazorForms/Java] 普通控件回发参数改为以 F.js 客户端事件名开头**。Pro 不兼容空默认参数、旧 `Command` / `Page` / `ClearIcon` 标识和手写旧控件 target；若业务代码直接构造 `__doPostBack`，改为标准控件事件或 `F.customEvent`。
- **[Pro] Grid 新代码用 `RenderField.Commands`**；`Command` 只属于 `RenderField`。`LinkButtonField` / `WindowField` 仅保留兼容，不推荐用于新代码。
- **[Core/Pro] 新项目设置 `AllowDangerousRawTag=false` 与 `AllowDangerousScriptTag=false`**。把 `<raw>` 改为 RawHtml，把控件文案中的脚本移到页面具名函数。
- **[Core] 最低运行环境提高到 .NET 8**；NuGet 对 `Microsoft.AspNetCore.Mvc.NewtonsoftJson` 仅要求 8.0.31 或更高版本，不设上限。仍在 .NET 6/7 的项目必须先升级；较高版本的宿主应显式引用与自身 ASP.NET Core 主版本一致的适配包。
- **[Pro] 开启 `EnableFStateValidation` 的项目必须显式配置非 `AutoGenerate` 的 `<machineKey validationKey="...">`**；Web 农场节点使用同一密钥。
- **[Pro] 单元格编辑改为 `GetModifiedData()`**；`GetModifiedDict` / `GetDeletedList` / `GetNewAddedList` 已废弃。重绑前读取原始 JSON，按每条记录的 `id` 和 `status` 区分 `modified`、`newadded`、`deleted`。例如把金额从 100 清空得到 `""`，应按字段可空性转换成数据库空值或提示必填，避免直接转成数字或误存为零。
- **[Core] 从 v16.0.0 起，`AddFineUI` 自动登记 `JArray`/`JObject` 模型绑定器，并在启用 RazorForms 时登记页面过滤器**。升级时检索 `Startup.cs`、`Program.cs` 及宿主的 MVC 配置扩展，删除框架过滤器 `RazorFormsFilter`（旧名 `WebFormsFilter`）的手工登记和多余的 `JsonModelBinderProvider` 登记。保留 `AddFineUI`、宿主的 MVC/Razor Pages 注册。原有的 `.AddNewtonsoftJson()` 可保留，是否需要取决于 [MVC 接口的 JSON 处理](v16.4.3.md)。例如 v16.1.1 中保留 `options.Filters.Add<RazorFormsFilter>()` 或 `AddService<RazorFormsFilter>()` 会使同一次回发重复恢复状态并返回 400。详见[启动配置迁移](v16.1.md#core-razorforms-startup)。
- **[Core-RazorForms] 事件方法按完整名称兼容调用并等待 `Task`**。标签省略 `Async` 仍是推荐写法，保留异步优先，后台可切换 `void` 同步方法或 `async Task` 异步方法；显式写 `SaveAsync` 时不再优先找 `SaveAsyncAsync`，依赖旧行为的页面应明确填写实际需要调用的完整方法名。普通控件事件方法缺失会报错，`async void`、空任务及未支持返回类型须改为有效的 `void` 或 `Task`。
- **[Core-RazorForms，旧版本迁移记录；v16.1.1 已恢复本页 Parameter 兼容] 点击时给后台带额外数据曾建议不再用 `OnClickParameter1..N`**，推荐改为自定义回发（`ClickHandler` + `F.customEvent`）；需要落进 `[BindProperty]` 命名表单字段时用 `F.doPostBack({ eventName, params })`。MVC 与 RazorPages 不受影响，继续使用 `OnClickParameter`。
- **[Core] 配置项 `ExcludedURLs`（不使用 FineUI 中间件的网址列表）已废弃**，不再需要配置；已有配置继续生效，无需修改。
- **[JS] 不再支持 IE**；移除 `F.isIE8()` / `F.isIE89()` / `F.isIE9()` / `F.isIE()`。

点击与回发的完整写法见[事件与回发](../../foundation/references/events-postback.md)。

---

## 贯穿主线：HTML 编码安全（v10 → v16）

FineUI 从 v10 起逐步把“控件文本默认按 HTML 编码、可信 HTML 需显式声明”落地。**跨过这几个版本升级时，这是最可能让页面显示异常（HTML 变成纯文本）的一类变更**：

| 版本 | 变更 | 迁移 |
|------|------|------|
| **v10.0** | 新增全局 `EncodeText`（默认 `true`）：面板标题、表格列、消息框、树、按钮、菜单等**所有控件文本默认 HTML 编码**。当时引入 `<raw>…</raw>`。 | 升到当前版本时不要再采用历史 `<raw>`，直接迁移为 RawHtml 声明。 |
| **v15.0** | 表格**单元格提示**也默认 HTML 编码（`EncodeText=true`）；`EncodeText=false` 时自动移除 `<script>`。 | 提示里的可信 HTML 同样需声明。 |
| **v15.2** | **菜单项文本改为默认 HTML 编码**（MenuItem/MenuButton/MenuHyperLink/MenuText/MenuCheckBox）；用 **RawHtml 声明式**（`F.rawHtml`/`XxxRawHtml`/`new RawHtml`）**取代 `<raw>`**；新增全局开关 `AllowDangerousRawTag`。 | 见下方 v15.2 条目；旧 `<raw>` 改为 RawHtml 写法（见 `基础` 的 rawhtml.md）。 |
| **v16.0** | 新增 `AllowDangerousScriptTag`，并在官方项目中关闭 `<raw>` 与文案内 `<script>` 两类兼容入口。 | 设置两个开关为 `false`；可信 HTML 用 RawHtml，客户端逻辑移到具名函数并用 `ClickHandler` 引用。 |

---

## v15.2.0（2026-09-20）

- **菜单项文本默认 HTML 编码**（不兼容）。升级后菜单项里写的 HTML（`<div>`/`<i>`/`<img>` 等）会被当纯文本显示。
  - 迁移（仅对开发者确信可信的 HTML；用户输入/数据库内容不要声明）：
    - **F.js**：`text: '<i>..</i>'` → `text: F.rawHtml('<i>..</i>')`
    - **Pro**：`Text="<i>..</i>"` → `TextRawHtml="<i>..</i>"`；后置 `x.Text=".."` → `x.TextRawHtml = new RawHtml("..")`
    - **Core-MVC**：`.Text("<i>..</i>")` → `.TextRawHtml(new RawHtml("<i>..</i>"))`
    - **Core-RazorForms/RazorPages**：`Text="<i>..</i>"` → `_TextRawHtml="<i>..</i>"`（或 `TextRawHtml="@(new RawHtml(".."))"`）
  - 详见[可信 HTML](../../foundation/references/rawhtml.md)。

## v15.0.0（2026-06-28）

- **表格单元格提示默认 HTML 编码**（`EncodeText=true`）；`EncodeText=false` 时自动移除 `<script>`。提示里的可信 HTML 需声明。
- **主题系统从 SCSS 预编译改为 CSS 变量（CSS Variables）**。**影响自定义主题**：不再需要 Sass；自定义主题改为在 `res/themes/` 下复制 `theme.config` 改颜色，用 `generate-theme` 生成。用内置主题者无需改动。
- **（内部，无需迁移）** 组件层迁移到 ESM、ES2022 class 替代 John Resig Class.js——**官方明确“不影响对外 API”**。使用者代码无需为此改动。

## v13.1.0（2026-02-28）

- **[Core] 表格列 `FieldFormat` 改名为 `DateParseString`**（不兼容）。用于 `FieldType=Date` 且数据为字符串时的日期解析。
  - 迁移：Core 端把日期列的 `FieldFormat="..."` 改为 `DateParseString="..."`。F.js 的 `fieldFormat` 保留原名，日期显示另查 `renderer`。用带时分秒的字符串检查解析、编辑及回传，避免只比较显示文字。

## v13.0.1（2025-10-15）

- 可编辑且不强制选择的下拉列表，输入内容匹配候选时按选中项处理。清空选择且没有手工文字时 `IsUserInput` 为 `false`。分别测试选中已有值、输入新值和清空，保存时先区分无值、已有 ID 和自由文字。
- 直接操作表单 DOM 的脚本检查 `bodyEl` 和 `inputEl`。复选框、多选标签的正文与输入节点可能不同，需要监听输入时使用实际输入节点。

## v12.2.2（2025-09-18）

- 工具栏和按钮分组沿用面板的 DOM。自定义样式如 `.f-toolbar-body > .f-btn` 改为 `.f-toolbar .f-panel-body > .f-btn`。检查按钮间距、徽标和嵌套面板是否误用同一规则。

## v12.2.0（2025-08-11）

- Pro 的列 `Attributes` 只影响表头。原来靠列属性给数据格设置样式或标识时，在行绑定中设置 `CellAttributes`。该版的 `ColumnAttributesAffectCellAttributes` 可供旧项目过渡。检查表头和正文各自的属性。

## v12.0.0（2025-03-14）

- **自定义 CSS 选择器变更**：`.f-grid-row .f-grid-cell-inner` → `.f-grid-row .f-grid-cell-text`（不兼容）。检查项目里针对表格单元格的自定义样式并改名。
- **表格行高定义不再包含单元格内边距**（不兼容）。若之前依赖固定行高像素值，需重新核对。
- 行扩展内容从当前行移到相邻节点。旧 `rowEl.find('.f-grid-rowexpander-details .f-grid-tpl')` 在该版改为 `rowEl.next().find('.f-grid-tpl')`。跳到更高版本时按目标版重新检查 DOM，点击嵌套内容不应依赖父行自动选中。

## v11.6 和 v11.4

- **v11.6 [Core] 标签属性 `ValidateForms`、`DataDisplayFields` 类型由 `string` 改为 `string[]`**（不兼容）。按数组传值。
- **v11.4 容器 HBox 布局未设高度时**，`BoxConfigAlign` 默认 `Stretch`，未设高度的子项会被拉伸填充容器高度（不兼容）。检查依赖旧行为的布局。

## v11.2（2024-05-28）

- **`Active` 与 `Activate` 区分**（`Active` 作形容词）（不兼容）：`TabStrip.GetActiveTabReference` → `GetActivateTabReference`，客户端 `activeTab` → `activateTab`；`Tab.GetActiveReference` → `GetActivateReference`，客户端 `active` → `activate`。属性如 `ActiveTabIndex`/`ActivePanelIndex` 保持形容词形式。
- **窗体关闭参数名 `closeArgument` → `Window1_closeArgument`**（不兼容）。
  - Core 回发：`OnPostWindow1_Close(string[] Grid1_fields, string Window1_closeArgument)`；JS `close: function(event, closeArgument){}` 从事件参数取。
- **FineUI.Pro 表格事件 `PageIndexChange` → `PageIndexChanged`**（改名）。
- **`DropDownList.Text` 语义变化**：现在任何情况下都表示输入框显示文本（之前仅用户输入时有效）。多选取文本可直接用 `.Text`；判断是否用户输入用 `IsUserInput`。

## v10.0.0（2024-03-20）—— 安全基石

- **新增全局配置项 `EncodeText`（默认 `true`）**（不兼容）：所有控件文本属性渲染前 HTML 编码（面板标题、表格列、消息框正文、树节点、按钮、菜单等）。
  - 例外（不编码）：ListItem 的 `Display`、表格列渲染函数、Mvc/Core 面板的 `Content` 扩展方法。
  - 当前迁移：想输出可信 HTML 的地方直接使用 RawHtml 声明式（见主线表），不要新增历史 `<raw>`。
  - 作用域：`Web.config`/`appsettings.json`（站点）、`PageManager`（页面）、`Grid`（表格）、`GridColumn`（列）分级可设 `EncodeText`。

---

## 使用提示

- **同一大版本内升级**时，也要检查跨过的每个小版本和补丁版本。
- **跨多个大版本**时（如 v10 → v16）：按主线表处理 HTML 编码，再把区间每个版本的“不兼容”条目过一遍（以 https://fineui.com/versions/ 为准）。
- 大量“不兼容”条目是**某一端专属**（标注 `[JS]`/`[Pro]`/`[Core]`）——只关心你项目所用的写法。
