# 表单校验（Validation）

分三层：**字段级校验**（在字段上）、**整表校验**（在提交按钮上）、**服务端标记无效**（后台）。

## 常驻填写说明与错误位置

v16.2.0 的 `HelperText` 是字段下方常驻的纯文本说明，默认空字符串；后台更新或清空说明时保留当前输入及已选文件。`MessageTarget.Under` 把校验错误放在字段下方，说明与错误可同时显示，默认错误位置仍为 `Side`。

```html
<!-- Core；Pro 增加 runat="server"。 -->
<f:TextBox ID="tbxEmail" Label="联系邮箱" Required="true"
    HelperText="用于接收审批结果，请填写常用邮箱。" MessageTarget="Under" />
```

Java 对应 `helper-text`、`message-target="Under"`，后台为 `setHelperText(...)`；F.js 对应 `helperText`、`msgTarget: 'under'`。说明内容按文字显示，不能把 HTML 当作排版入口。Core MVC/RazorPages 的复选列表从本版起也可通过 AjaxHelper 的 `Required(bool)` 更新页面必填规则。

[字段帮助示例](https://fineui.com/core/demo/#/Form/FieldHelperText)

## 一、字段级校验

### 必填

```javascript
{ type: 'TextBox', fieldLabel: '用户名', required: true, redStar: true }   // F.js
```
```aspx
<f:TextBox runat="server" Label="用户名" Required="true" ShowRedStar="true" />   <%-- Pro / Core-TagHelper 同 --%>
```
```csharp
F.TextBox().Label("用户名").Required(true).ShowRedStar(true)                      // Core-MVC
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:text-box label="用户名" required="true" show-red-star="true"></f:text-box>
```

### 正则（邮箱等）

C# 用 `RegexPattern` + `RegexMessage`（内置 `EMAIL` 等，或自定义正则）；FineUI.Java 用 `regex-pattern` + `regex-message`。

```aspx
<%-- Pro / Core-TagHelper --%>
<f:TextBox runat="server" Label="邮箱" RegexPattern="EMAIL" RegexMessage="请输入有效的邮箱地址" />
```
```csharp
// Core-MVC（Fluent）
F.TextBox().Label("邮箱").RegexPattern(RegexPattern.EMAIL).RegexMessage("请输入有效的邮箱地址")
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:text-box label="邮箱" regex-pattern="EMAIL" regex-message="请输入有效的邮箱地址！"></f:text-box>
```

### 比较校验（与另一字段比较）

`CompareControl`（对比目标）+ `CompareOperator`（`GreaterThan`/`Equal`/…）+ `CompareMessage`。

```javascript
// F.js
{ type: 'DatePicker', id: 'dp2', fieldLabel: '结束日期', required: true,
  compareControl: 'dp1', compareOperator: '>', compareMessage: '结束日期应大于开始日期！' }
```
```aspx
<%-- Pro / Core-TagHelper --%>
<f:DatePicker runat="server" ID="dp2" Label="结束日期" CompareControl="dp1"
    CompareOperator="GreaterThan" CompareMessage="结束日期应大于开始日期" />
```
```csharp
// Core-MVC（Fluent）
F.DatePicker().ID("dp2").Label("结束日期").CompareControl("dp1")
    .CompareOperator(Operator.GreaterThan).CompareMessage("结束日期应大于开始日期")
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：compare-operator 值保持 PascalCase -->
<f:date-picker id="dp2" label="结束日期" compare-control="dp1"
    compare-operator="GreaterThan" compare-message="结束日期应该大于开始日期"></f:date-picker>
```

### 自定义校验（JS 函数，返回 true 或错误字符串）

```javascript
// F.js —— 字段的 validator 函数
{ type: 'TextBox', id: 'textbox2', fieldLabel: '文本框 2（等于文本框 1）', required: true,
  validator: function () {
      return this.getValue() == F.ui.textbox1.getValue() ? true : '文本框 2 应等于文本框 1！';
  } }
```
```aspx
<%-- Pro / Core-TagHelper —— ValidatorFunction 指向页面内 JS 函数 --%>
<f:TextBox runat="server" ID="tbxPwd" Label="密码" ValidatorFunction="passwordValidator" />
```
```javascript
// 页面内 JS（C# 三模式通用），this 指向字段，返回 true 或错误字符串
function passwordValidator() {
    return (this.getValue() || '').trim().length === 6 ? true : '密码必须为 6 个字符！';
}
```
```csharp
// Core-MVC（Fluent）
F.TextBox().ID("tbxPwd").Label("密码").ValidatorFunction("passwordValidator")
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：validator-function 指向页面脚本槽里的 JS 函数（函数体与上文 passwordValidator 完全相同，不重复贴）-->
<f:text-box id="tbxPwd" label="密码" text-mode="Password" validator-function="passwordValidator"></f:text-box>
<!-- 函数放页面脚本槽（须在 f:scripts 之后）：
<th:block layout:fragment="script"><script> /* function passwordValidator() { ... } —— 同 F.js */ </script></th:block> -->
```

## 二、整表校验（提交按钮触发，客户端）

在**提交按钮**上声明要校验的表单；校验通过才继续。多表单逗号分隔。

```javascript
// F.js —— validateForm
{ type: 'Button', text: '提交', validateForm: 'form1', handler: function () { showNotify('通过'); } }
```
```aspx
<%-- Pro --%>
<f:Button runat="server" Text="提交" ValidateForms="Form1" ValidateTarget="Top" OnClick="btnSubmit_Click" />
<f:Button runat="server" Text="提交两个表单" ValidateForms="Form1,Form2" OnClick="btnSubmitAll_Click" />
```
```csharp
// Core-MVC（Fluent）
F.Button().Text("提交").ValidateForms("Form1").OnClick(Url.Action("btnSubmit_Click"), "Form1")
```
```html
<!-- Core-RazorForms（TagHelper）：_ValidateForms 下划线便捷形式（ValidateForms 是 string[]）-->
<f:Button Text="提交" _ValidateForms="Form1" OnClick="btnSubmit_Click"></f:Button>
<!-- Core-RazorPages -->
<f:Button Text="提交" _ValidateForms="Form1" OnClick="@Url.Handler(&quot;btnSubmit_Click&quot;)" OnClickFields="Form1"></f:Button>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：validate-forms 直接写、逗号分隔多表单——不需要 Core 的下划线便捷形式 -->
<f:button text="提交" validate-forms="Form1" validate-target="Top" on-click="btnSubmit_Click"></f:button>
<f:button text="提交两个表单" validate-forms="Form1,Form2" on-click="btnSubmitAll_Click"></f:button>
```

## 三、服务端标记字段无效（后台业务校验）

客户端校验通过后，后台还可根据业务把某字段标记为无效（如“用户名已被占用”）。

```csharp
// Pro / Core-RazorForms —— 控件字段
protected void btnRegister_Click(object sender, EventArgs e) {
    if (tbxUserName.Text == "admin")
        tbxUserName.MarkInvalid(String.Format("{0} 是保留字，请另选！", tbxUserName.Text));
}
```
```csharp
// Core-MVC / RazorPages —— UIHelper
public IActionResult btnRegister_Click(string userName) {           // MVC；RazorPages 为 OnPostBtnRegister_Click
    if (userName == "admin")
        UIHelper.TextBox("tbxUserName").MarkInvalid(userName + " 是保留字，请另选！");
    return UIHelper.Result();
}
```
```java
// FineUI.Java 页面类 —— 控件字段的 markInvalid（void 处理器，无需 return）
public void btnRegister_Click(Object sender, EventArgs e) {
    if ("admin".equals(tbxUserName.getValue())) {
        tbxUserName.markInvalid(tbxUserName.getValue() + " 是保留字，请另外选择！");
    } else {
        Notify notify = new Notify();
        notify.setMessage("用户名：" + tbxUserName.getValue());
        notify.show();
    }
}
```
```javascript
// F.js —— 客户端 markInvalid
F.ui.tbxUserName.markInvalid('用户名已被占用！');
```

> Pro 还可弹框并聚焦：`Alert.Show(msg, "", tbxUserName.GetFocusReference(true, 200));`

### v16.3.0 起，Core RazorForms 在字段上显示模型错误

适用于使用 `[BindProperty]` 的 Core RazorForms 页面。假定 `SimpleForm1` 的输入框通过 `For="Input.CustomerCode"`、`For="Input.CreditLimit"` 绑定模型，按钮明确提交该表单。应用已有的业务校验可向同一份 `ModelState` 添加错误。

```csharp
protected void btnCheck_Click(object sender, EventArgs e)
{
    if (Input.CreditLimit < 0)
    {
        ModelState.AddModelError("Input.CreditLimit", "授信额度不能为负数。");
    }

    // 每次提交都登记。修正额度后，旧的额度提示会清除，仍有问题的客户编号继续提示。
    SimpleForm1.ApplyModelErrors(ModelState, nameof(Input));
    if (!ModelState.IsValid)
    {
        return;
    }

    labResult.Text = "验证通过";
}
```

`ApplyModelErrors` 是 `FineUI.Core` 的 `FormBase` 扩展方法，限回发业务阶段调用，如 `Page_Load`、控件事件或本页 OnPost。仅登记显示范围，不重新验证、不修改模型状态、不执行保存。前缀必填，`""` 表示整份模型。未使用 `For` 的字段可传第三参 `new Dictionary<string, Field> { ["Input.CustomerCode"] = tbxCustomerCode }`，按完整模型键映射到同一表单的字段。

响应前按最终模型状态刷新，范围内手工 `MarkInvalid` 的旧提示也可能被覆盖。无法定位、隐藏、禁用或不在当前可见页签的字段错误仍汇总弹窗，不自动展开或切页。若需要保留既有弹窗方式，维持原提交逻辑即可。用两个同时无效的字段测试，再逐项修复，核对错误提示的出现与清除。

## 四、重置表单

```javascript
function onResetClick(event) {
    F.ui.SimpleForm1.reset();
}
```
```aspx
<%-- Pro：页面脚本需用渲染后的 ClientID；站点已设置 EnableImplicitPostBack="false" --%>
<f:Button ID="btnReset" runat="server" Text="重置" ClickHandler="onResetClick" />
<script>
    var SimpleForm1ClientID = '<%= SimpleForm1.ClientID %>';
    function onResetClick(event) { F(SimpleForm1ClientID).reset(); }
</script>
```
```html
<!-- Core RazorForms / RazorPages -->
<f:Button ID="btnReset" Text="重置" ClickHandler="onResetClick"></f:Button>

<!-- FineUI.Java -->
<f:button id="btnReset" text="重置" click-handler="onResetClick"></f:button>
```

Core-MVC 对应 `.ClickHandler("onResetClick")`。要重置多个表单，在同一个具名函数中依次调用 `.reset()`；不要把多条语句直接塞进属性。

## See also

- [fields.md](fields.md)：字段类型与读值
- [form-layout.md](form-layout.md)：容器与布局
