# 客户端事件与回发

先按意图选入口，不要从历史 API 反推写法。

| 意图 | 推荐入口 | 服务端接收 |
|------|----------|------------|
| 只在浏览器执行 | 页面具名函数 + `ClickHandler` / `click-handler` | 无 |
| 控件的标准服务端事件 | `OnClick`、`OnSelectedIndexChanged`、`OnRowCommand` 等 | 对应控件事件方法 |
| 有状态页面的业务动作或自定义数据 | `F.customEvent(name, payload)`（Pro、Core RazorForms、Java） | `Page_CustomEvent`，Core RazorForms 和 Java 还可按名称映射 |
| 需要非 AJAX、loading、命名表单字段或完成回调 | `F.doPostBack({ ... })` | `Page_CustomEvent` 或指定 MVC/RazorPages 地址 |

Core v16.1.1 已停用 `ControlBase.GetPostBackEventReference` 的四个重载：源码调用报告编译错误，旧程序集调用抛出带迁移说明的 `NotSupportedException`。标准事件使用控件事件声明，RazorForms 页面脚本的新业务操作使用 `F.customEvent`；保留的本页公开 OnPost 可用 `F.doPostBack('@Url.Handler("Save")', 'SimpleForm1')` 调用，仍进入 RF 完整流程。MVC/RazorPages 手工 UI 请求继续使用带明确 `url` 的 `F.doPostBack`。

## Core 三种模式的共同 JSON 与独立接口

Core RazorForms、MVC、RazorPages 共用 FineUIPageConfig 首屏 JSON 和 updates/commands 响应。MVC/RazorPages 使用无状态子集，保留 Action/OnPost、模型绑定及 URL 编码表单或 multipart，不上传 Core RazorForms 的控件状态或事件身份字段，不执行模板重跑和 Page_Load。

项目全局开启 Core RazorForms 后，可在页面模型类或共同基类上添加可继承的 `[NoRazorForms]`，让特定页面改用原生 RazorPages 模式；不生成 PageManager 每页模式 setter。普通独立上传、下载、JSON 接口不要求标记。Core 请求不发送 __FPROTOCOL，浏览器资源与服务器随同一产品包发布，不新增独立协议版本或签名模式凭据。

MVC/RazorPages 的手工 UI 请求使用有明确 url 的 `F.doPostBack`；不能使用 Core RazorForms 的事件目标入口。独立业务 JSON 或文本接口直接使用原生 `fetch`，已加载完整 jQuery 的页面也可使用 `jQuery.ajax`（见[脚本版本对照](client-resources.md)），`F.doPostBack` 只处理 FineUI 控件回发，不按 JSON 外形猜测 UI 通道。Core RazorForms 的控件交互必须经过本页完整的后台处理流程，不能调用另一个 MVC/RazorPages UI 接口再用其 UIHelper.Result 修改本页控件；这种 F.doPostBack 原生 UI 调用会在发送前报错。独立业务数据、上传和下载不进入 UI 响应读取器，也不附加本页的 Core RazorForms 控件状态。

Core v16.1.1 的本页公开 OnPost 是上述完整 RF 流程的兼容入口，手写回发不必在某个控件上重复声明相同 URL。普通 RF 方法名事件仍按本轮声明调用，不因页面 URL 带 `handler` 而执行 OnPost。旧请求若返回合法业务 JSON，可由 `complete`、`success` 或全局成功钩子返回 `false` 接管；回调收到原文，未接管时才完整校验并应用 UI。具体代码、匿名流式控件与严格 CSP 边界见[旧事件兼容](razorforms-compatibility.md)。

严格内容安全策略（Content Security Policy，CSP）下，事件 Parameter 优先使用 `Parameter.FromFunction`、`FromEventArgument`、`FromData`。FromEventArgument 的第二参数为原始回调的从零下标，例如 `Parameter.FromEventArgument("nodeId", 1)` 读取第二个实参；不再接受字符串形参名称，旧调用须修改并重新编译。具名提供函数在真正发送前求值一次；确认或发送前检查取消时不调用。即时 UIHelper setter 保留调用顺序，属性更新与命令不重复。

## 查看后台累计修改

Core RazorForms/Java 可执行 `F('DatePicker1').getDirtyKeys()` 查看后台改过、需要跨回发保留的属性。普通响应的 `updates[].props` 会自动记脏，不需要另附一份 `_dirtyKeys`；首屏的后台赋值才通过控件 `_dirtyKeys` 提供初始清单。日期范围的起止属性最终更新 `value`；下一轮提交以浏览器当前输入为准，不拿影子中的旧日期覆盖用户修改。

## 1. 客户端点击：具名函数 + ClickHandler

函数名采用 `on<语义>Click`，首参固定为 `event`。属性里只写裸函数名，不写调用表达式或内联脚本。

```javascript
function onShowWindowClick(event) {
    F.ui.Window1.show();
}
```

```aspx
<%-- Pro（站点已设置 EnableImplicitPostBack="false"） --%>
<f:Button ID="btnShow" runat="server" Text="显示窗体" ClickHandler="onShowWindowClick" />
```

```html
<!-- Core RazorForms / RazorPages -->
<f:Button ID="btnShow" Text="显示窗体" ClickHandler="onShowWindowClick"></f:Button>

<!-- FineUI.Java -->
<f:button id="btnShow" text="显示窗体" click-handler="onShowWindowClick"></f:button>
```

```csharp
// Core MVC
@(F.Button().ID("btnShow").Text("显示窗体").ClickHandler("onShowWindowClick"))
```

F.js 直接传函数对象：

```javascript
F.create({ type: 'Button', text: '显示窗体', handler: onShowWindowClick });
```

规则：

- 新代码不使用 `OnClientClick` / `on-client-click`；FineUI.Java 不提供该旧入口，Core/Pro 仅为存量项目兼容。
- 不写 `ClickHandler="doSomething();"`，也不把脚本串写进 `<f:Listener Handler>`；一律写具名函数。
- 一个控件只有一个 click 回调时优先 `ClickHandler`，不要同时再声明 click Listener。
- `Button`、`Tool`、菜单项、`LinkButton`、`HyperLink` 和 `TreeNode` 均支持 `ClickHandler`。`TreeNode` 回调签名是 `(event, nodeId)`，其余通常是 `(event)`。
- `HyperLink` 有真实地址；回调返回 `false` 才阻止导航。`LinkButton` 使用 `href="#"` 占位，由框架同步阻止默认导航；自定义操作链接也要在处理器开头调用 `event.preventDefault()`，否则会改写 hash。
- 要取消后续确认框、默认导航或服务端回发，必须显式 `return false`；普通 `return` / `undefined` 表示继续。

## 2. 标准服务端事件

声明服务端事件即可表达“点击后回发”：

```aspx
<%-- Pro --%>
<f:Button ID="btnSave" runat="server" Text="保存" OnClick="btnSave_Click" />
```

```html
<!-- Core RazorForms -->
<f:Button ID="btnSave" Text="保存" OnClick="btnSave_Click"></f:Button>

<!-- Core RazorPages -->
<f:Button ID="btnSave" Text="保存" OnClick="@Url.Handler(&quot;btnSave_Click&quot;)"></f:Button>

<!-- FineUI.Java -->
<f:button id="btnSave" text="保存" on-click="btnSave_Click"></f:button>
```

```csharp
// Core MVC
@(F.Button().Text("保存").OnClick(Url.Action("btnSave_Click")))
```

后台处理器的签名不能只凭 ASP.NET Core 推断，必须先区分 RazorForms 与 RazorPages：

| 模式 | 后台处理器 | 是否返回 `UIHelper.Result()` |
|------|------------|------------------------------|
| Pro WebForms 按钮点击 | `protected void btnSave_Click(object sender, EventArgs e)` | 否 |
| Core RazorForms 按钮点击 | `protected void btnSave_Click(object sender, EventArgs e)` 或 `protected async Task btnSave_ClickAsync(object sender, EventArgs e)` | 否 |
| Core MVC | `[HttpPost] public IActionResult btnSave_Click()` | 是 |
| Core RazorPages | `public IActionResult OnPostBtnSave_Click()` | 是 |
| FineUI.Java | `public void btnSave_Click(Object sender, EventArgs e)` | 否 |

**RazorForms 采用 WebForms 风格的有状态控件事件。**先核查项目的全局模式与页面继承链上的 `[NoRazorForms]`。编译时生成字段的项目无需在页面旁保存 `.designer.cs`，不能凭文件缺失判定为 RazorPages。详见[设计时字段的自动生成](razorforms-fields.md)。采用 Core RazorForms 模式的页面中，`<f:Button OnClick="btnSave_Click">` 使用上表的同步或异步事件签名，不返回 `IActionResult`。表格分页、排序、行命令等事件仍须使用各自的专用 `EventArgs`，不能一律套用普通 `EventArgs`。

**Core RazorForms 推荐标签始终省略 `Async`**，如 `OnClick="btnSave_Click"`：框架优先查找 `btnSave_ClickAsync`，没有时才调用 `btnSave_Click`；后台切换同步／异步实现时标签不变。异步事件返回 `Task`，不要使用 `async void`；`Page_LoadAsync`、`Page_CustomEventAsync` 同样等待完成。

兼容说明：优化后的 Core RazorForms 也接受标签中的完整 `Async` 名称，按该名称精确调用并等待返回的 `Task`，不再追加后缀或改名回退；新代码仍优先采用无后缀标签。此规则不适用于 Pro、Java、Core MVC 或 RazorPages。

Core RazorForms 的普通控件回发默认请求当前完整 URL，保留已有查询参数；后台方法优先按本轮服务器明确登记选择，纯动态控件可按下节的严格签名回退，不通过新增 `?handler=...` 选择。首屏和受控回发响应均为 JSON，不需要启用另一种架构。独立上传、下载或自定义 JSON 入口仍使用显式地址；RazorPages 的 `@Url.Handler(...)` 与 MVC action 保留原合同。

普通策略下，旧 `RegisterStartupScript` 与字符串消息回调仍可运行。严格内容安全策略（Content Security Policy，CSP）中，Core RazorForms 使用控件即时方法，MVC/RazorPages 使用 `UIHelper`；共同动作使用 `PageContext.Execute(ClientCommand...)` 或 `PageContext.InvokeFunction("具名函数", ...)`，不要拼接脚本。RazorForms 页面模型有同名属性，在后台代码中须写 `FineUI.Core.PageContext.InvokeFunction(...)` 等完整类名。可信 Razor 内联脚本可自动获得本次请求 nonce；nonce 不允许 `eval`，也不会自动授权 `RawHtml` 数据中的脚本。回调收到的是原始 JSON 文本；超时登录等拦截逻辑应解析 `commands` 中的 `page.redirect`，不能搜索旧 JS 片段。

简单确认优先声明 `ConfirmText` / `ConfirmTarget`，不要手写 `F.confirm`：

```aspx
<f:Button ID="btnDelete" runat="server" Text="删除"
    ConfirmText="确定删除？" ConfirmTarget="Top" OnClick="btnDelete_Click" />
```

### Core RazorForms 与 Java：纯动态事件不必每轮重新登记

v16.1.1 中，纯动态控件仍在首次加载时绑定原方法名，不增加特性或命名前缀。例如 Core `/Form/FormDynamic` 的模板只有 FormRow1，后台保留：

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        LoadData();
    }
}

private void LoadData()
{
    ddlGender = new DropDownList { ID = "ddlGender", AutoSelectFirstItem = false };
    ddlGender.Items.Add("男", "0");
    ddlGender.Items.Add("女", "1");
    ddlGender.Events.Add(new Event("change", "ddlGender_SelectedIndexChanged"));
    FormRow1.Items.Add(ddlGender);
}

protected void ddlGender_SelectedIndexChanged(object sender, EventArgs e)
{
    ShowNotify("选择的性别：" + ddlGender.Text);
}
```

动态字段 ddlGender 仍需手工声明。首次 LoadData 的其它输入、校验和布局保留，只删除回发时重新添加事件的分支。Java 同样保留首次 `ddl.setOnSelectedIndexChanged("ddlGender_SelectedIndexChanged")` 和原处理方法，不必在 Page_Load 的 else 分支重新绑定。

| 回退规则 | Core RazorForms | FineUI.Java |
| --- | --- | --- |
| 参数 | 第一个严格为 object；第二个为 EventArgs 或能接收实际事件的派生类 | 第一个严格为 Object；第二个为本端 EventArgs 或兼容派生类 |
| 返回 | void、Task 或 Task 派生类型；不用 async void、ValueTask | void、Future 或 Future 派生类型，包含 CompletableFuture |
| 方法名 | 无 Async 后缀时优先 XxxAsync；已带 Async 时精确查找 | 精确查原名称，不自动尝试 Async 后缀 |

回退仅用于已经恢复、但本轮模板没有声明且服务器没有明确登记该事件的动态控件。模板和 Page_Load 的明确登记始终优先；模板控件本轮没有该事件时，不能借回退重新启用。主动 Remove/Clear 或 Java 空方法名解绑也优先，旧候选不能复活它。未知控件、未知事件、重载歧义、static、泛型或错误签名均不能作为回退入口。

Page_Init、Page_Load、Page_CustomEvent 及其 Async 同组不参与回退，Java 还排除旧 Page_Get；框架方法、本轮模板引用的事件和数据绑定回调也排除。条件模板本轮缺席时，只按当前成功取得的模板结果判断，不提供历史来源证明。

**符合这些规则的业务方法成为可请求的事件入口。** 不再登记不是禁止调用的方法；处理器仍须校验当前用户、业务记录和操作权限。客户端候选只供查找，不是授权凭据，不把后台事件映射放进状态。此规则适用于两端首屏创建并恢复的动态控件；Core 回发新建控件也沿用同一规则，不扩大到 Pro 或原生 MVC/RazorPages。

## 3. FineUI.Pro 的两个兼容开关

FineUI.Pro 为老项目保留两个默认值为 `true` 的兼容开关。官方示例、空项目和新应用推荐统一设为 `false`：

```xml
<FineUI.Pro EnableImplicitPostBack="false"
           EnableImplicitChangeEvents="false"
           AllowDangerousRawTag="false"
           AllowDangerousScriptTag="false" />
```

### EnableImplicitPostBack=false

- 未显式设置控件自身回发属性时，只有声明对应服务端事件才自动回发。
- 纯客户端按钮只写 `ClickHandler`，不用重复写 `EnablePostBack="false"`。
- `OnClick` 等服务端事件会自动推导回发，不用重复写 `EnablePostBack="true"`。
- 显式 `EnablePostBack`、`EnableTrigger1PostBack`、`EnableTrigger2PostBack` 始终优先。
- 作用于 `Button`、`MenuButton`、`Tool`、`LinkButton`、`TriggerBox` 和 `TwinTriggerBox` 两个触发器；不影响变化事件的 `AutoPostBack` 或 Grid 自身功能。

### EnableImplicitChangeEvents=false

- 未显式设置 `AutoPostBack` 时，声明 `TextChanged`、`SelectedIndexChanged`、`CheckedChanged` 等服务端变化事件即可自动回发。
- 其他控件发起回发时仍同步字段当前值，但不会因值与旧状态不同而连带触发该字段的变化事件。
- 显式 `AutoPostBack="true"` / `"false"` 始终优先。
- 涉及文本与选择字段、复选框、单选框、列表、`MenuCheckBox`、`FileUpload`、`Accordion` 和 `TabStrip`。`HtmlEditor.TextChanged` 只收口连带触发，不自动推导回发。

因此推荐模式下写：

```aspx
<f:DropDownList ID="ddlSchool" runat="server"
    OnSelectedIndexChanged="ddlSchool_SelectedIndexChanged" />
```

不再为了触发已声明事件而重复添加 `AutoPostBack="true"`。

## 4. 页面级自定义回发：F.customEvent + Page_CustomEvent

客户端产生了控件标准事件无法表达的业务动作，或要传对象/数组时，使用：

```javascript
function onDeleteSelectedClick(event) {
    var grid = F.ui.Grid1;
    if (!grid.hasSelection()) {
        F.alert('请先选择要删除的用户');
        return;
    }

    var rowIds = grid.getSelectedRows();
    F.confirm({
        message: F.rawHtml('确定删除选中的 <strong>' + rowIds.length + '</strong> 个用户？'),
        target: '_top',
        ok: function () {
            F.customEvent('DeleteSelectedUsers', { rowIds: rowIds });
        }
    });
}
```

C#（Pro / Core RazorForms）：

```csharp
protected void Page_CustomEvent(object sender, CustomEventArgs e)
{
    if (e.EventName == "DeleteSelectedUsers")
    {
        JArray rowIds = e.EventArgumentsAsJObject.Value<JArray>("rowIds");
        // 按 rowIds 执行业务操作
    }
}
```

Java：

```java
public void Page_CustomEvent(Object sender, CustomEventArgs e) {
    if ("DeleteSelectedUsers".equals(e.getEventName())) {
        // 官方 Boot 4.1 示例用静态工具 Json（内部使用宿主自带的 Jackson 3）解析 JSON 参数
        JsonNode payload = Json.parse(e.getArgument());
        JsonNode rowIds = payload.path("rowIds");
        // 按 rowIds 执行业务操作
    }
}
```

FineUI.Java 不要求业务应用使用特定的 Jackson 主版本：Spring Boot 3.5 应用使用自带的 **Jackson 2**（`com.fasterxml.jackson.databind`），Spring Boot 4.1 应用使用自带的 **Jackson 3**（`tools.jackson.databind`）；FineUI.Java 库内部所需的 Jackson 2 会随库传递。上例对应运行在 Boot 4.1 的官方示例：自建静态工具类 `Json`，提供 `Json.parse(String)`、`Json.parse(String, TypeReference<T>)`、`Json.encode(Object)`，内部使用 `JsonMapper.builder().build()`。Jackson 3 自带 `java.time` 类型支持；两个主版本的注解仍使用 `com.fasterxml.jackson.annotation` 包。

多参数使用 JSON 对象，批量标识使用数组；不要自己用 `$`、`,`、`#` 拼接后再拆分。业务页面不要直接调用 `__doPostBack`，也不要在 `Page_Load` 中读取原始 `__EVENTARGUMENT` 分派业务。

Pro 的 `PageManager.CustomEvent` / ASPX `OnCustomEvent` 与 `GetCustomEventReference` 已废弃，只为老项目保留运行兼容。新代码只写页面约定方法 `Page_CustomEvent`。

### v16.4.1 的同名方法和事件权限

Core RazorForms 在 `appsettings.json` 的 `FineUI` 节中设置 `"EnableCustomEventMethodMapping": true`，Java 在 `application.properties` 中设置 `fineui.enable-custom-event-method-mapping=true`。组件库默认关闭，官方示例显式开启。先核对具体页面自身声明的公开或受保护实例方法，确认允许作为操作入口并已检查权限。

例如浏览器调用 `F.customEvent('Page_Preview')` 时，开启映射的页面可以直接用以下方法更新已有的 `labResult`。这里假设没有统一方法拦截该事件。

```csharp
protected void Page_Preview(object sender, CustomEventArgs e)
{
    labResult.Text = "已预览";
}
```

```java
public void Page_Preview(Object sender, CustomEventArgs e) {
    labResult.setText("已预览");
}
```

名称区分大小写。Core 也能映射到 `Page_PreviewAsync`，不要同时声明这两个方法。Java 使用完整方法名。已有 `Page_CustomEvent` 时，统一方法先执行。已处理的分支设置 `e.Handled = true` 或 `e.setHandled(true)`，避免同一操作重复执行。普通 `return` 不会阻止后续调用。

Core 从 `RazorFormsEventAuthorizeAttribute` 派生权限特性，Java 用 `@FineUIEventAuthorize` 关联 `FineUIEventAuthorizer` 实现。`CheckPower` 是项目自定义的权限声明。给每个实际事件入口声明权限，普通业务方法不会自动触发事件授权。框架在执行任何匹配的事件方法前先检查全部权限。`Page_Load` 可能已执行，写入应留在授权后的事件中。

默认拒绝时显示警告。需要自定义响应时，在 `OnAuthorizationFailedAsync` / `onAuthorizationFailed` 中读取实际事件方法并返回[客户端命令](../../window/references/messagebox.md)，不再执行一次。普通业务分支要放弃本次回发的界面更新时，调用 `FineUI.Core.PageContext.AbortPostback(command)` 或 `PageContext.abortPostback(command)` 后立即返回。已完成的数据库操作不会自动回滚。

## 5. F.doPostBack 的适用边界

普通页面级业务优先 `F.customEvent`；需要加载提示、临时禁用和单次回调时，使用 `F.doPostBack(options)`。

| 产品 / 模式 | 请求入口与特有选项 |
|---|---|
| Pro | 当前页面，后台 `Page_CustomEvent`；支持 `enableAjax`，不支持 `url/fields/params` |
| Core RazorForms | 当前完整网址，后台 `Page_CustomEvent`；页面事件省略 `url`，`params` 可补充命名字段 |
| Core MVC / RazorPages | 必须提供 Action / Handler 的 `url`，可用 `fields/params`；不进入 `Page_CustomEvent` |
| Java | 当前页面，后台 `Page_CustomEvent`；不支持 `url/fields/params` |

以上 AJAX 请求都支持 `disableControl`、五项加载提示和 `complete/success/error`。Pro 设置 `enableAjax:false` 后为整页提交，不执行 AJAX 回调。Core 始终处理控件 JSON；独立业务接口用原生 `fetch` 或 `jQuery.ajax`，自行处理参数、防伪令牌和错误。

`complete` 先于成功或错误回调执行；成功时是 `success → F.beforeAjaxSuccess → 应用响应`，失败时是 `error → F.beforeAjaxError → 默认提示`。严格返回 `false` 停止后续处理，但仍清理加载状态。回调不等待 Promise；`complete/success` 均早于控件更新，需要更新后操作时由后台追加具名函数调用。

下面使用本次加载提示和单次错误回调，适用于 Pro、Core RazorForms、Java：

```javascript
F.doPostBack({
    eventName: 'Save',
    enableAjaxLoading: true,
    ajaxLoadingText: '正在保存...',
    error: function (data, textStatus, xhr) {
        if (xhr.status === 403) {
            F.alert('当前账号无权保存此记录。');
            return false;
        }
    }
});
```

不要把 RazorPages 的 `@Url.Handler(...)` 形态套到 RazorForms、Pro 或 Java；Core RazorForms 的控件交互必须使用本页事件。表单验证在发送前显式调用 `F.validateForm`，客户端点击处理器主动发送业务事件后返回 `false`，避免继续默认动作。

## 6. Grid 行命令

新代码用三栈共有的 `RenderField.Commands`，不要用 Pro 专属旧列或手写行内按钮拼脚本。`Command` 只属于 `RenderField`。

```aspx
<f:Grid ID="Grid1" runat="server" OnRowCommand="Grid1_RowCommand">
    <Columns>
        <f:RenderField ColumnID="Actions" HeaderText="操作">
            <Commands>
                <f:Command CommandName="Edit" IconFont="_Pencil" ToolTip="编辑" />
                <f:Command CommandName="Delete" IconFont="_Close" ToolTip="删除"
                    ConfirmText="确定删除本行？" ConfirmTarget="Top" />
            </Commands>
        </f:RenderField>
    </Columns>
</f:Grid>
```

Core RazorForms 使用相同标签结构，Java 对应 `<f:render-field><f:commands><f:command ...>`。Pro、Core RazorForms 和 Java 的行命令参数都用 `GridCommandEventArgs`。Core 需 v16.4.1 或更高版本，旧项目可保留原有事件签名。配置行主键字段后，Pro 和 Core 用 `e.RowID`、Java 用 `e.getRowID()` 读取主键。

从 v16.4.1 起，Core RazorForms 和 Java 可直接在行命令上指定 `OnClick="Grid1_Delete"` 或 `on-click="Grid1_Delete"`，无需开启自定义回发映射。与 `RowCommand` 同时使用时，两处权限先检查，再执行统一方法，`Handled` 为真则跳过专用方法。参见[行命令示例](../../grid/references/row-features.md)。

客户端附加逻辑监听 Grid 的 `rowcommand`。监听返回 `false` 可阻止随后默认的服务端 RowCommand 回发。

## 7. 普通控件回发参数

Pro、Core RazorForms 与 Java 的普通控件回发参数都以 F.js 客户端事件名开头；无参事件发送 `click`、`change` 等事件名，带参事件发送 `rowcommand$编码JSON对象` 等格式。对象先序列化、再用 `encodeURIComponent` 编码，服务器只按第一个 `$` 分隔并按字段名读取。业务代码不要手工拼接控件回发参数；页面级业务操作使用 `F.customEvent`。

FineUI.Java 普通控件回发不把后台方法名放进 URL；服务端根据本次模板和 `Page_Load` 重建的事件映射分派。回发保留当前页面的查询字符串，因此页面类仍可通过 `getQueryValue()` 读取首次 URL 参数。业务代码不应依赖或自行构造内部控件回发参数。

## Core v16.1.1 旧事件兼容

全局开启 RazorForms 时，本页控件声明中的 Url.Handler/OnPost 和 Parameter 可以保留，并与普通后台控件事件共存；无需为此添加 NoRazorForms。跨页 UI 请求仍不支持混用。UIHelper 是兼容旧页面的即时更新，不保证持久状态同步。具体签名、对象绑定和严格 CSP 写法见 [旧事件兼容](razorforms-compatibility.md)。
