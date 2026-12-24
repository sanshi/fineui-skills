# 表单字段（Fields）

各字段类型的写法与读值。F.js 用 camelCase（`fieldLabel`/`required`），C# 用 PascalCase（`Label`/`Required`），**FineUI.Java 用 kebab-case（`label`/`required`），属性「值」仍保持 PascalCase**（`text-mode="Password"`、`display-type="Switch"`）。

## 共同属性

v16.4.2 起，Java 可用 `isEnabled()` / `setEnabled(boolean)` 和 `isHidden()` / `setHidden(boolean)` 读写控件状态。新建组件时若希望隐藏后保留位置，调用 `setHideMode(HideMode.Visibility)`。`NumberBox` 可用 `setNoWheel(true)` 禁止滚轮改值，`Label` 可用 `setAutoScroll(true)` 让超出高度的文字可以滚动查看。

| 概念 | F.js | C#（Pro / Core） | FineUI.Java（Thymeleaf 方言） |
|------|------|------------------|------------------------------|
| 字段标签 | `fieldLabel` | `Label` | `label` |
| 隐藏标签 | `hideLabel: true` | `ShowLabel="false"` | `show-label="false"` |
| 必填 | `required: true` | `Required="true"` | `required="true"` |
| 红星 | `redStar: true` | `ShowRedStar="true"` | `show-red-star="true"` |
| 初始值/文本 | `value` | `Text`（输入类）/ `SelectedValue`（列表类）/ `SelectedDate`（日期） | `text` / `value` / `selected-value` |
| 占位提示 | `emptyText` | `EmptyText` | `empty-text` |
| 宽度 | `width` | `Width` | `width` |

> **FineUI.Java 页面类**：`@FineUIPage("form/xxx")` + `extends FineUIPageBase`；控件字段手动声明（类名与控件同名时用全限定名 `com.fineui.java.core.controls.TextBox tbx;` 消歧）；事件处理器 `public void xxx_Click(Object sender, EventArgs e)`（返回 `void`，无需 return）。客户端 F.js API（`F.ui.xxx.getValue()` 等）四栈完全相同。

---

## TextBox / TextArea

密码框：F.js `inputType: 'password'`；C# `TextMode="Password"`。TextArea 自动增高：`AutoGrowHeight`。

Core 与 Java 的 `TextBox` 可以同时设置 `TextMode` 和 `InputType`：`TextMode=Password` 是预设，非空的 `InputType="email"` 优先决定实际输入类型；清空 `InputType` 后重新使用 `TextMode`。Java 的 `getTextMode()`、`getInputType()` 分别返回原来设置的值，不能用后者读取由前者生成的显示类型。Java 布局宽高、最小宽高和绝对坐标的 getter 返回可空 `Integer`，未设置为 `null`，明确设置为零才是 `0`。

```javascript
// F.js
{ type: 'TextBox', id: 'tbxName', fieldLabel: '用户名', required: true, emptyText: '请输入' }
{ type: 'TextArea', id: 'taDesc', fieldLabel: '描述', autoGrowHeight: true }
```
```aspx
<%-- Pro --%>
<f:TextBox runat="server" ID="tbxName" Label="用户名" Required="true" ShowRedStar="true" EmptyText="请输入" />
<f:TextBox runat="server" ID="tbxPwd" Label="密码" TextMode="Password" Required="true" />
<f:TextArea runat="server" ID="taDesc" Label="描述" AutoGrowHeight="true" AutoGrowHeightMin="100" AutoGrowHeightMax="600" />
```
```csharp
// Core-MVC（Fluent）
F.TextBox().ID("tbxName").Label("用户名").Required(true).ShowRedStar(true).EmptyText("请输入"),
F.TextBox().ID("tbxPwd").Label("密码").TextMode(TextMode.Password).Required(true)
```
```html
<!-- Core-TagHelper -->
<f:TextBox ID="tbxName" Label="用户名" Required="true" ShowRedStar="true" EmptyText="请输入"></f:TextBox>
<f:TextBox ID="tbxPwd" Label="密码" TextMode="Password" Required="true"></f:TextBox>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:text-box id="tbxName" label="用户名" required="true" show-red-star="true" empty-text="请输入"></f:text-box>
<f:text-box id="tbxPwd" label="密码" text-mode="Password" required="true" show-red-star="true"></f:text-box>
<f:text-area id="taDesc" label="描述" auto-grow-height="true" auto-grow-height-min="100" auto-grow-height-max="600"></f:text-area>
```

v16.3.0 起，用 `input(event, text)` 立即获取键入、粘贴或删除后的文字，配合多选标签时见[正在编辑的查询词](dropdown-data.md)。v16.4.0 增加 [TextBox、TextArea 和 NumberBox 的清空与具名按钮](triggers.md)。

## NumberBox

`MaxValue`/`MinValue`/`NoDecimal`/`NoNegative`/`DecimalPrecision`/`Increment`。
千分位 `Commas`；前后缀 `NumberPrefix`/`NumberSuffix`；显示模式 `DisplayType`（`default`/`progress`/`rate`）。

```javascript
// F.js
{ type: 'NumberBox', fieldLabel: '0-9 整数', maxValue: 9, minValue: 0, noDecimal: true, noNegative: true, required: true }
// 千分位 + 前缀：
{ type: 'NumberBox', fieldLabel: '金额', value: 12345.67, commas: true, numberPrefix: '￥', decimalPrecision: 2 }
// 评分模式：
{ type: 'NumberBox', fieldLabel: '评分', value: 3.5, displayType: 'rate', rateAllowHalf: true, rateCount: 5 }
```
```aspx
<%-- Pro --%>
<f:NumberBox runat="server" Label="0-9 整数" MaxValue="9" MinValue="0" NoDecimal="true" NoNegative="true" Required="true" />
<f:NumberBox runat="server" Label="两位小数" MaxValue="1" MinValue="0" DecimalPrecision="2" Increment="0.01" />
<f:NumberBox runat="server" Label="金额" Commas="true" NumberPrefix="￥" DecimalPrecision="2" />
```
```csharp
// Core-MVC（Fluent）
F.NumberBox().Label("0-9 整数").MaxValue(9).MinValue(0).NoDecimal(true).NoNegative(true).Required(true)
F.NumberBox().Label("金额").Commas(true).NumberPrefix("￥").DecimalPrecision(2)
```
```html
<!-- Core-TagHelper -->
<f:NumberBox Label="0-9 整数" MaxValue="9" MinValue="0" NoDecimal="true" NoNegative="true" Required="true" />
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：千分位是 enable-commas（不是 commas）；评分模式 display-type="Rate" -->
<f:number-box label="0-9 整数" max-value="9" min-value="0" no-decimal="true" no-negative="true" required="true"></f:number-box>
<f:number-box label="金额" value="3000000" enable-commas="true" number-prefix="￥" decimal-precision="2"></f:number-box>
<f:number-box id="NumberBox2" display-type="Rate" value="3.5" rate-allow-half="true" rate-count="5"></f:number-box>
```

## DatePicker

`DateFormatString`（显示格式）；比较校验见 [validation.md](validation.md)。

```javascript
// F.js
{ type: 'DatePicker', id: 'dp1', fieldLabel: '开始日期', required: true, value: '2015-06-02' }
```
```aspx
<%-- Pro --%>
<f:DatePicker runat="server" ID="dp1" Label="开始日期" Required="true" DateFormatString="yyyy-MM-dd" EmptyText="请选择" />
```
```csharp
// Core-MVC（Fluent）
F.DatePicker().ID("dp1").Label("开始日期").Required(true).DateFormatString("yyyy-MM-dd").SelectedDate(DateTime.Now)
```
```html
<!-- Core-TagHelper -->
<f:DatePicker ID="dp1" Label="开始日期" Required="true" DateFormatString="yyyy-MM-dd"></f:DatePicker>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）-->
<f:date-picker id="dp1" label="开始日期" required="true" show-red-star="true" date-format-string="yyyy-MM-dd" empty-text="请选择"></f:date-picker>
```

## DropDownList

普通列表按下面的本地项写法创建。[自动补全与远程下拉](dropdown-data.md)介绍候选内容、网址请求、服务器分页、回显和换源。CheckBoxList、RadioButtonList 也支持 [ItemRendererFunction](../../datalist/references/items-data.md)。

选项用 `ListItem`（Value 不能为空字符串）；`AutoSelectFirstItem`；也可 `DataSource` 绑定。

```javascript
// F.js —— data 二维数组 [[值,文本], ...]
{ type: 'DropDownList', id: 'ddl1', fieldLabel: '审批人', required: true, data: [['0', '老大甲'], ['1', '老大乙']] }
```
```aspx
<%-- Pro --%>
<f:DropDownList runat="server" ID="ddl1" Label="审批人" Required="true" EmptyText="请选择" AutoSelectFirstItem="false">
    <f:ListItem Text="老大甲" Value="0" />
    <f:ListItem Text="不可选" Value="2" EnableSelect="false" />
</f:DropDownList>
```
```csharp
// Core-MVC（Fluent）
F.DropDownList().ID("ddl1").Label("审批人").Required(true).AutoSelectFirstItem(false)
    .Items(F.ListItem().Text("老大甲").Value("0"), F.ListItem().Text("老大乙").Value("1"))
```
```html
<!-- Core-TagHelper -->
<f:DropDownList ID="ddl1" Label="审批人" Required="true">
    <f:ListItem Text="老大甲" Value="0" />
</f:DropDownList>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：列表项 <f:list-item>，可直接为子元素，也可包在 <f:items> 里 -->
<f:drop-down-list id="ddl1" label="审批人" required="true" show-red-star="true" auto-select-first-item="false">
    <f:list-item text="老大甲" value="0"></f:list-item>
    <f:list-item text="不可选" value="2" enable-select="false"></f:list-item>
</f:drop-down-list>
```
```java
// FineUI.Java 页面类：读值 getSelectedValue() / getText()，回填 setSelectedValue(...)
ddl1.setSelectedValue("0");
String val = ddl1.getSelectedValue();   // 选中值；ddl1.getText() = 选中文本
```

## CheckBox

`Text`=旁边文字，`Checked`=初始选中；开关样式 `DisplayType="Switch"`。

```javascript
// F.js
{ type: 'CheckBox', id: 'cb1', inputLabel: '复选框', checked: true }
```
```aspx
<%-- Pro --%>
<f:CheckBox runat="server" ID="cb1" Label="复选框" Text="复选框" Checked="true" />
<f:CheckBox runat="server" ID="cb2" Label="开关" Text="开关" DisplayType="Switch" />
```
```csharp
// Core-MVC（Fluent）
F.CheckBox().ID("cb1").ShowLabel(false).Text("复选框").Checked(true)
```
```html
<!-- Core-TagHelper -->
<f:CheckBox ID="cb1" ShowLabel="false" Text="复选框" Checked="true"></f:CheckBox>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：开关样式 display-type="Switch"；选中改变事件 on-checked-changed -->
<f:check-box id="cb1" show-label="false" text="复选框" checked="true"></f:check-box>
<f:check-box id="cb2" show-label="false" text="开关" display-type="Switch" on-checked-changed="cb2_CheckedChanged"></f:check-box>
```
```java
// FineUI.Java 页面类：读 isChecked()，写 setChecked(...)
cb1.setChecked(!cb1.isChecked());
boolean on = cb1.isChecked();
```

## RadioButtonList

选项用 `RadioItem`；多列 `ColumnNumber`、竖排 `ColumnVertical`；可 `DataSource` 绑定。

```aspx
<%-- Pro --%>
<f:RadioButtonList runat="server" ID="rbl1" Label="性别" ColumnNumber="3" Required="true">
    <f:RadioItem Text="男" Value="1" />
    <f:RadioItem Text="女" Value="0" />
</f:RadioButtonList>
```
```csharp
// Core-MVC（Fluent）—— 静态项 或 数据源绑定
F.RadioButtonList().ID("rbl1").Label("性别").Items(F.RadioItem().Text("男").Value("1"), F.RadioItem().Text("女").Value("0")),
F.RadioButtonList().ID("rbl2").DataTextField("Name").DataValueField("Id").DataSource(ViewBag.Rbl2DataSource).SelectedValue(ViewBag.Rbl2Value)
```
```html
<!-- Core-TagHelper -->
<f:RadioButtonList ID="rbl1" Label="性别" ColumnNumber="3">
    <f:RadioItem Text="男" Value="1" />
    <f:RadioItem Text="女" Value="0" />
</f:RadioButtonList>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：竖排 column-vertical="true"；选中改变事件 on-selected-index-changed -->
<f:radio-button-list id="rbl1" label="性别" column-number="3">
    <f:radio-item text="男" value="1"></f:radio-item>
    <f:radio-item text="女" value="0"></f:radio-item>
</f:radio-button-list>
```
```java
// 回填「男」后，getSelectedValue() 返回选项值 "1"。
rbl1.setSelectedValue("1");
String sex = rbl1.getSelectedValue();
```

## CheckBoxList（复选框列表，多选）

多个互不互斥的复选框；`ColumnNumber` 控制列数；`DisplayType="Switch"` 开关样式；可 `DataSource` 绑定。读值：`SelectedValueArray`（字符串数组）。

```javascript
// F.js —— data 二维数组 [[值,文本], ...]；value 为预选值数组
{ type: 'CheckBoxList', id: 'cbl1', fieldLabel: '兴趣', columnNumber: 3,
  data: [['music', '音乐'], ['sport', '运动'], ['read', '阅读']], value: ['music', 'read'] }
```
```aspx
<%-- Pro --%>
<f:CheckBoxList runat="server" ID="cbl1" Label="兴趣" ColumnNumber="3" Required="true">
    <f:CheckItem Text="音乐" Value="music" />
    <f:CheckItem Text="运动" Value="sport" />
    <f:CheckItem Text="阅读" Value="read" />
</f:CheckBoxList>
```
```csharp
// Core-MVC（Fluent）
F.CheckBoxList().ID("cbl1").Label("兴趣").ColumnNumber(3)
    .Items(F.CheckItem().Text("音乐").Value("music"), F.CheckItem().Text("运动").Value("sport"))
```
```html
<!-- Core-TagHelper -->
<f:CheckBoxList ID="cbl1" Label="兴趣" ColumnNumber="3">
    <f:CheckItem Text="音乐" Value="music" />
    <f:CheckItem Text="运动" Value="sport" />
</f:CheckBoxList>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：项用 <f:check-item>，预选 selected="true" -->
<f:check-box-list id="cbl1" label="兴趣" column-number="3">
    <f:check-item text="音乐" value="music" selected="true"></f:check-item>
    <f:check-item text="运动" value="sport"></f:check-item>
</f:check-box-list>
```
```csharp
// 读取选中值（Pro / RazorForms）
string[] selected = cbl1.SelectedValueArray;   // 如 ["music", "read"]
```
```java
// v16.4.2 起，首次加载时可在已有的「音乐」和「运动」之后添加「阅读」。
cbl1.getItems().add("阅读", "read");
cbl1.setSelectedValueArray(new String[] { "music", "read" });

// 选中「音乐」和「阅读」后，读取的值为 ["music", "read"]。
String[] selected = cbl1.getSelectedValueArray();
```

从 v16.4.2 起，Java 的下拉、复选和单选列表都可用 `getItems().add(text, value)`。下拉和单选列表用 `getSelectedItem()` 读取对应项，下拉和复选列表用 `getSelectedItemArray()` 读取多项。需要取消选择时用 `clearSelection()`，仅执行 `getItems().clear()` 会保留选中值。旧接口的参数顺序和越界处理见 [v16.4.2 升级检查](../../upgrade/references/v16.4.2.md)。

## TimePicker（时间选择）

v16.4.2 起，Core RazorForms 和 Java 可以在回发时调整 `MinTime` 与 `MaxTime`。Java 使用 `setMinTime(LocalDateTime)`、`setMaxTime(LocalDateTime)`。将某一侧设为 `null` 后，原先配置的 `MinTimeText` 或 `MaxTimeText` 会重新生效。

`Increment` 指定相邻两个候选时间相隔的分钟数。以下示例将预约时间限制在 09:00 到 18:00，每隔一小时提供一个选项。Pro 和 Core 使用 `MinTimeText`、`MaxTimeText`，Java 标签使用 `min-time-text`、`max-time-text`，F.js 使用 `minValue`、`maxValue`。

```javascript
// F.js
{ type: 'TimePicker', id: 'tp1', fieldLabel: '预约时间', minValue: '09:00', maxValue: '18:00', increment: 60 }
```
```aspx
<%-- Pro --%>
<f:TimePicker runat="server" ID="tp1" Label="预约时间"
    MinTimeText="09:00" MaxTimeText="18:00" Increment="60" />
```
```csharp
// Core-MVC（Fluent）
F.TimePicker().ID("tp1").Label("预约时间")
    .MinTimeText("09:00").MaxTimeText("18:00").Increment(60)
```
```html
<!-- Core-TagHelper -->
<f:TimePicker ID="tp1" Label="预约时间"
    MinTimeText="09:00" MaxTimeText="18:00" Increment="60"></f:TimePicker>
```
```html
<!-- FineUI.Java -->
<f:time-picker id="tp1" label="预约时间" increment="60"
    min-time-text="09:00" max-time-text="18:00"></f:time-picker>
```

```java
// FineUI.Java：设置时只保留小时和分钟；读取时日期取服务器当天。
tp1.setSelectedDate(java.time.LocalDateTime.of(2026, 10, 20, 9, 0));
java.time.LocalDateTime selectedTime = tp1.getSelectedDate();
String timeFormat = tp1.getTimeFormatString(); // 固定为 "HH:mm"
```

时间文本为 `"09:00"` 时可读出当天 09:00。`"9:00"` 或 `"24:00"` 格式不符时返回 `null`。清空时调用 `setSelectedDate(null)`。

## Label（只读文本标签）

展示只读文本，常用于显示计算结果或回显。`setValue()` 动态更新；可信 HTML 用 `F.rawHtml(...)` / `new RawHtml(...)`。

```javascript
// F.js
{ type: 'Label', id: 'labResult', fieldLabel: '结果', value: '初始文本' }
// 动态更新：F.ui.labResult.setValue('新文本');
```
```aspx
<%-- Pro --%>
<f:Label runat="server" ID="labResult" Label="结果" Text="初始文本" />
```
```csharp
// Core-MVC（Fluent）
F.Label().ID("labResult").Label("结果").Text("初始文本")
// MVC/RazorPages 更新文字时保留当前 Raw；传 textRaw:false 才明确撤销标记。
UIHelper.Label("labResult").Text("新文本");
UIHelper.Label("labResult").Text("普通内容", textRaw: false);
```
```html
<!-- Core-TagHelper -->
<f:Label ID="labResult" Label="结果" Text="初始文本"></f:Label>
```
```csharp
// Pro / RazorForms 服务端更新
labResult.Text = "新文本";
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：普通文本用 text；可信 HTML 用 text-raw-html -->
<f:label id="labResult" label="结果" text="初始文本"></f:label>
<f:label id="labHtml" text-raw-html="<span style='color:red'>红字</span>"></f:label>
```
```java
// FineUI.Java 页面类：服务端更新 setText(...)
labResult.setText("新文本");
```

## Hidden（隐藏字段）

不可见的表单字段，用于在客户端记录状态、传递参数。`setValue()`/`getValue()` 读写。

```javascript
// F.js
{ type: 'Hidden', id: 'hfUserId', value: '12345' }
// 读写：F.ui.hfUserId.getValue(); F.ui.hfUserId.setValue('67890');
```
```aspx
<%-- Pro --%>
<f:Hidden runat="server" ID="hfUserId" Value="12345" />
```
```csharp
// Core-MVC（Fluent）
F.Hidden().ID("hfUserId").Value("12345")
// 服务端读写（Pro/RazorForms）：hfUserId.Value = "67890"; string v = hfUserId.Value;
```
```html
<!-- Core-TagHelper -->
<f:Hidden ID="hfUserId" Value="12345"></f:Hidden>
```
```html
<!-- FineUI.Java（Thymeleaf 方言）：控件名 hidden-field -->
<f:hidden-field id="hfUserId"></f:hidden-field>
```
```java
// FineUI.Java 页面类：服务端读写用 getText()/setText()；客户端仍是 F.ui.hfUserId.getValue()/setValue()
hfUserId.setText("67890");
String v = hfUserId.getText();
```

Hidden 属于表单字段集合：表单的 `reset()` / `clearDirty()` 会带上它，但它不参与校验（`validate()` 恒为 true）和 `isDirty` 脏判断。

---

## 读取字段值（各写法不同）

### F.js（客户端）

```javascript
F.ui.tbxName.getValue();      // 输入类
F.ui.ddl1.getValue();         // 下拉列表选中值
F.ui.form1.reset();           // 重置整表
```

### Pro / Core-RazorForms —— 直接用控件字段

```csharp
string name = tbxName.Text;                 // TextBox/TextArea
string v    = ddl1.SelectedValue;           // DropDownList 值；ddl1.Text = 选中文本
DateTime? d = dp1.SelectedDate;             // DatePicker（可空）
string sex  = rbl1.SelectedValue;           // RadioButtonList
ddl1.SelectedValue = "1";                   // 回填
```

### Core-MVC / RazorPages —— 回发参数 或 UIHelper

```csharp
// 回发参数：按钮 .OnClick(url, Parameter.FromFunction("name", "getNameValue"))
public IActionResult btnSubmit_Click(string name) { ... }          // MVC
public IActionResult OnPostBtnSubmit_Click(string name) { ... }    // RazorPages

// 或用 UIHelper 读/写控件
var tbx = UIHelper.TextBox("tbxName");
UIHelper.Label("labResult").Text("用户名：" + name);
```

对应页面脚本区声明参数提供函数：

```javascript
function getNameValue() {
    return F.ui.tbxName.getValue();
}
```

### FineUI.Java —— 控件字段的 getter/setter（同 Core-RazorForms 思路，方法化）

```java
// FineUI.Java 页面类：直接用手动声明的控件字段读写
String name = tbxName.getValue();                    // TextBox/TextArea
String v    = ddl1.getSelectedValue();               // DropDownList 值；ddl1.getText() = 选中文本
boolean on  = cb1.isChecked();                       // CheckBox
String sex  = rbl1.getSelectedValue();               // RadioButtonList
String[] cs = cbl1.getSelectedValueArray();           // CheckBoxList 多选值
ddl1.setSelectedValue("1");                          // 回填
labResult.setText("用户名：" + name);                 // 更新只读标签
```

> DatePicker 的选中日期 getter 请以 `datepicker/DatePicker.java` 等示例为准（读值以 `getValue()`/`getText()` 系为主）。

## See also

- [validation.md](validation.md)：字段/整表校验、服务端 MarkInvalid
- [form-layout.md](form-layout.md)：容器与多列布局
