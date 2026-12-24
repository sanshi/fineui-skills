# 客户端资源、jQuery 与动态创建

先确认页面是纯 JS 手工引用，还是由服务端生成资源。检查最终 HTML 和浏览器实际请求。全量脚本、分包、语言包和插件资源使用同一批次；框架已生成引用的页面不要再引一份全量 JS。

## 按目标版本选择全量脚本

| 目标 | 不加载 jQuery | 页面自行提供 jQuery | 希望包内带 jQuery |
| --- | --- | --- | --- |
| **v16.4.0** | `FineUI.js` | 先加载 jQuery，再引 `FineUI.js` | `FineUI_jquery.js` |
| v16.3.0 / v16.3.1 | `FineUI_nojq.js` | 先加载 jQuery，再引 `FineUI_nojq.js` | `FineUI.js` |
| v16.2.0 | 不支持 | 先加载 jQuery，再引 `FineUI_nojq.js` | `FineUI.js` |

全量样式使用 `FineUI.css`。jQuery UI 自 v16.2.0 起需由使用它的页面单独提供。v16.3.x 起不依赖 jQuery 的页面可使用 `el.find(...)`、`inputEl.on(...)` 和 `el[0]`；`$.ajax`、`$.fn` 插件和 jQuery 集合动画仍需完整库。可通过 `window.jQuery?.fn?.jquery` 查看库版本，不能仅凭全局 `$` 存在就认定已加载 jQuery。不可在控件已经初始化后再切换底层集合。旧页面迁移时见 [v16.4.0 脚本改名和分包排查](../../upgrade/references/v16.4.md)。

v16.4.0 中，Pro、Core 和 Java 按控件需要加载分包。三端的 `JSLibrary` 默认值均为 `All`，由框架加载 jQuery。设为 `NoJQ` 后框架省去这份依赖，纯 JS 全量脚本的改名不改变服务端配置。配置位置和旧页面的依赖检查见 [v16.3.x 升级](../../upgrade/references/v16.3.md)。

## 服务端声明和业务脚本分开处理

Pro、Core、Java 按首屏声明和本次回发的实际需要补齐模块。后台创建控件、把本地下拉切换到远程地址时通常无需手工引用。若业务脚本先于页面上任何声明创建控件，服务端无法根据脚本推断依赖，应在输出该页或该次响应前登记。登记只准备资源，仍需配置控件本身。

例如业务脚本将在 `F.ready` 里创建使用日期编辑器的表格。Core、Pro 在页面生成前调用下列方法。

```csharp
PageManager.Instance.RequireModules(ClientModule.GridCellEditor, ClientModule.Calendar);
```

Java 在页面类中调用对应方法。

```java
getPageManager().requireModules(ClientModule.GridCellEditor, ClientModule.Calendar);
```

以上两种写法都会带入基础 Grid。企业版页面中，如果表格由业务脚本创建，按脚本需要的能力登记模块。服务端直接声明的 Grid 会根据配置自动加载。

- 只用单格高亮时登记 `ClientModule.Grid`。需要框选、复制、选区统计或自定义正文菜单时，登记 `ClientModule.GridCellSelection`。
- 需要单元格编辑和复制时，同时登记 `ClientModule.GridCellEditor` 和 `ClientModule.GridCellSelection`，无需选区编辑包。
- 需要剪切、粘贴或填充时，Pro、Core 调用 `PageManager.Instance.RequireModules(ClientModule.GridCellSelectionEdit);`，Java 调用 `getPageManager().requireModules(ClientModule.GridCellSelectionEdit);`。一次登记就会带入基础表格、选区和编辑器。单格粘贴也使用此模块。

社区版不支持这两个选区模块。开发环境与发布环境都要验证，尤其是页面之前从未创建过 Grid 的场景。

| 需要的能力 | `ClientModule` 枚举成员 | 纯 JS 分包名 |
| --- | --- | --- |
| Grid、分页栏 | `Grid` | `grid` |
| 日期选择、日历 | `Calendar` | `form.calendar` |
| 数据列表、文件上传 | `DataList`、`FileUpload` | `datalist`、`form.fileupload` |
| 单元格或整行编辑 | `GridCellEditor` | `grid.celleditor` |
| 锁列、行扩展、延迟渲染 | `GridColumnLock`、`GridRowExpander`、`GridDelayRender` | `grid.columnlock`、`grid.rowexpander`、`grid.delayrender` |
| 远程下拉候选（企业版） | `DropDownListDataUrl` | `form.dropdownlist.dataurl` |
| 表格、树快速过滤（v16.4.2 起） | `GridQuickFilter`、`TreeQuickFilter` | `grid.quickfilter`、`tree.quickfilter` |
| 表格本页查找、树节点查找（v16.4.2 起，企业版） | `GridFind`、`TreeFind` | `grid.find`、`tree.find` |
| Grid 网址数据源、表头过滤（企业版） | `GridDataUrl`、`GridFilter` | `grid.dataurl`、`grid.filter` |
| 选区、统计、复制、单元格菜单（企业版） | `GridCellSelection` | `grid.cellselection` |
| 剪切、粘贴、填充、整批撤销和重做（企业版） | `GridCellSelectionEdit` | `grid.cellselection.edit` |
| 行移动、列移动（企业版） | `GridRowMove`、`GridColumnMove` | `grid.rowmove`、`grid.columnmove` |
| 行分组、大数据（企业版） | `GridRowGroup`、`GridBigData` | `grid.rowgroup`、`grid.bigdata` |

## 纯 JS 手工分包

在交付目录的 `FineUI/` 下，普通可编辑表格最小引用如下。实际路径随静态站点调整。使用外置 jQuery 时在 `shared` 脚本之前加载。使用全量包时跳过这组分包。

```html
<link rel="stylesheet" href="parts/FineUI.part.shared.css" />
<link rel="stylesheet" href="parts/FineUI.part.grid.css" />
<script src="parts/FineUI.part.shared.js"></script>
<script src="parts/FineUI.part.grid.js"></script>
<script src="parts/FineUI.part.grid.celleditor.js"></script>
```

- `grid.*` 扩展共用 `grid` 样式。只读框选和复制在基础表格后引用 `parts/FineUI.part.grid.cellselection.js`，可省去编辑器。
- 剪切、粘贴和填充可在上面可编辑表格的引用之后依次添加 `parts/FineUI.part.grid.cellselection.js`、`parts/FineUI.part.grid.cellselection.edit.js`。手工引用时，浏览器不会自动补齐依赖。
- 日期编辑器另加 `parts/FineUI.part.form.calendar.css` 和 `parts/FineUI.part.form.calendar.js`。DataList、上传及远程下拉复用基础样式。所有依赖应在创建控件前就绪。
- [Chart](../../chart/overview.md) 和 [HtmlEditor](../../form/references/html-editor.md) 保留各自的专用资源。核对 CSS 引用的图片、字体及自定义主题路径。

## 自定义语言包

在 `shared` 或全量运行时之后、创建相应控件之前执行。即使分页栏随后才加载，以下登记仍适用。

```js
F.lang('PagingToolbar', {
    nextText: '下一页'
});
```

将直接写入 `F.DropDownList.remoteMessages` 的代码改为 `F.lang('DropDownList', { remoteMessages: messages })`，`messages` 是现有翻译对象。测试时先打开只有按钮的页面，再触发首次创建分页表格的回发，核对分页文字、样式和控制台错误。
