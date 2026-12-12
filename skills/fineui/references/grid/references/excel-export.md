# 原生 Excel 下载

仅适用于 **FineUI.Core 三种模式和 FineUI.Java 企业版**。v16.3.0 引入原生导出，下例使用 **v16.3.1 起**的列集合。v16.3.0 已有业务参见[导出列迁移](../../upgrade/references/v16.3.md)。Pro 的 HTML 附件和纯 JS 复制到 Excel 是不同任务。

## 先确定导出范围

1. 让下载按钮发起独立文件请求。例如表单 POST，按宿主要求带防伪令牌。下载端返回文件或错误响应。普通 FineUI 控件回发期望 UI 响应，不能直接把工作簿写入该回发。
2. 在服务端重做身份、数据范围及字段权限检查。复用页面最后一次实际查询条件和稳定排序。当前页应用同样的分页，全部结果去掉分页，行命令只携带行 ID 并重新查询。未保存的编辑不会自动进入数据库查询。
3. 只把允许导出的列定义放入候选集合。浏览器可传按最终顺序排列的叶列 ID，标题、值选择器、数字格式、分组和脱敏均由服务器提供。固定列直接使用 `Create/create`。
4. 按需安装引擎并为**本次调用**指定 `Engine`。可同时安装同平台的两种引擎。例中版本对应这批产品支持的依赖，换版本时核对目标包。

| 平台 | 依赖 | 选择值 |
| --- | --- | --- |
| Core | NuGet `MiniExcel` 1.44.0 或 1.47.0 | `ExcelEngine.MiniExcel`，单层表头 |
| Core | NuGet `ClosedXML` 0.104.2 或 0.105.1 | `ExcelEngine.ClosedXml`，可合并分组表头 |
| Java | Maven `org.apache.poi:poi-ooxml:6.0.0` | `ExcelEngine.POI` |
| Java | Maven `org.dhatim:fastexcel:0.20.2` | `ExcelEngine.FASTEXCEL` |

## Core 下载处理方法内

引用 `FineUI.Core.Exporting`。以下代码放在返回 `Task<IActionResult>` 的异步 Action 或下载 Handler 中。`rows` 是已授权的 `Order` 序列，`OrderNo` 为字符串，`Amount` 为金额。用 `[FromForm] string[] columnIds` 接收用户选择。

```csharp
var allowed = new[]
{
    ExcelColumn<Order>.Text("OrderNo", "订单号", row => row.OrderNo),
    ExcelColumn<Order>.Number("Amount", "金额", row => row.Amount, "#,##0.00")
};

if (!ExcelExportColumns<Order>.TrySelect(allowed, columnIds, out var columns, out var error))
{
    return BadRequest(error);
}

var options = new ExcelExportOptions
{
    Engine = ExcelEngine.MiniExcel,
    FileName = "订单.xlsx"
};
return await ExcelExporter.ExportAsync(rows, columns, options, HttpContext.RequestAborted);
```

固定导出两列时，把整个 `if` 换成 `var columns = ExcelExportColumns<Order>.Create(allowed);`。按用户选择时提交 `Amount`、`OrderNo` 应得到金额在前的工作簿。

## Java 下载处理方法内

使用 `com.fineui.java.exporting` 下的类、`java.util.List` 和 `HttpServletResponse response`。在可处理 `IOException` 的独立下载方法内，`rows` 是相同业务模型的授权结果，`columnIds` 为提交的 `List<String>`。在写响应前处理非法列名。

```java
List<ExcelColumn<Order>> allowed = List.of(
        ExcelColumn.text("OrderNo", "订单号", Order::getOrderNo),
        ExcelColumn.number("Amount", "金额", Order::getAmount, "#,##0.00"));

ExcelExportColumns<Order> columns;
try {
    columns = ExcelExportColumns.select(allowed, columnIds);
} catch (IllegalArgumentException exception) {
    response.sendError(400, "请选择有效的导出列");
    return;
}

var options = ExcelExportOptions.builder()
        .engine(ExcelEngine.POI)
        .fileName("订单.xlsx")
        .build();
ExcelExporter.export(rows, columns, options, response);
```

固定列使用 `var columns = ExcelExportColumns.create(allowed);` 替换列选择和异常处理这一段。两端都拒绝空选择、重复、未知或无权访问的列 ID，ID 区分大小写。

## 下载结果和排查

- 订单号 `00123` 用文本，金额、日期、布尔用原生类型。显示格式与值分开。分组标题按列定义的 `GroupPath` 组织，图片由服务器提供。验证时用电子表格打开，确认金额可以求和、编号不丢零、隐藏敏感列无法通过手写 ID 导出。
- 默认生成一张工作表，限制为 50,000 数据行、256 个叶列、完成文件 20 MiB，超时预算 60 秒。超限时优先缩小查询范围，同时核对服务器临时目录可写。不要把错误响应另存为工作簿。
- 社区版即使能引用公开类型，调用仍会返回 403。Core 未指定引擎检查 400，缺包或版本不受支持检查 503。对照同版“导出 Excel”中的查询、列选择、多级表头和图片示例。
