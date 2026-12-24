# 表格和树的快速过滤与查找

以下功能从 v16.4.2 起提供。先根据页面需求确定输入后是隐藏其他记录，还是只移动到下一处匹配文字。

| 任务 | 表格（含树表格） | 独立的树 | 版次 |
| --- | --- | --- | --- |
| 只保留匹配记录和上级路径 | `GridQuickFilterBox` | `TreeQuickFilterBox` | 社区版、企业版 |
| 保留现有记录，逐处高亮定位 | `GridFindBox` | `TreeFindBox` | 企业版 |
| 查询数据库中尚未下载的记录 | 提交查询条件，后台重新分页 | 后台返回节点和上级路径 | 按项目原有查询方式实现 |

按列指定多个过滤条件时另看[表头过滤](filter.md)。快速过滤和查找在浏览器中完成，输入关键词本身不发起查询，也不会触发懒加载。

## 快速过滤

把输入框放在目标控件自己的工具栏中。它沿父容器找到最近的表格或树，表格也可以使用分页栏的 `PageItems`。例如在 Core RazorForms 的 `Grid1` 内加入以下声明。

```html
<Toolbars>
    <f:Toolbar Position="Top">
        <Items>
            <f:GridQuickFilterBox ID="GridQuickFilterBox1" />
        </Items>
    </f:Toolbar>
</Toolbars>
```

- Core RazorPages 使用相同标签，MVC 在工具栏的 `Items` 中加入 `F.GridQuickFilterBox().ID("GridQuickFilterBox1")`。Pro 服务端控件补 `runat="server"`。Java 用 `<f:grid-quick-filter-box id="GridQuickFilterBox1"></f:grid-quick-filter-box>`，纯 JS 用 `{ type: 'GridQuickFilterBox' }`。
- 树控件将类型换成 `TreeQuickFilterBox`，Java 标签用 `f:tree-quick-filter-box`。默认宽度为 220 像素，横向盒式布局中可用 `BoxFlex="1"` 占用剩余宽度。
- 输入停止 300 毫秒后生效。设 `ChangeEventDelay="0"` 可立即过滤，中文输入法选字完成后才处理。点击 × 或按 Esc 清空，调用 `focus(true)` 会选中框内文字。
- 树匹配节点标题，表格匹配可见业务列显示的文字，跳过行号、操作按钮和复选框。树和树表格会临时展开匹配路径，清空后恢复原有展开状态。自定义匹配函数只判断当前项是否匹配。

例如在树上设 `QuickFilterFunction="matchRegion"`，下面的函数允许输入 `USTC` 找到编号为 `ustc` 的学校。表格的同名属性接收 `(keyword, row)`，用 `row.values.Major` 读取专业列。

```js
function matchRegion(keyword, node) {
    const value = keyword.toLowerCase();
    return node.text.toLowerCase().includes(value)
        || String(node.id).toLowerCase().includes(value);
}
```

关键词属于表格或树。页面已有外部输入框时，将文字传给 `grid.setQuickFilterText(text)`，用 `grid.getQuickFilterText()` 读取已生效的条件，用 `grid.clearQuickFilter()` 清空。树上调用同名方法。Pro、Core RazorForms 后台用 `Grid1.QuickFilterText`，Java 用 `getQuickFilterText()` / `setQuickFilterText(text)`。Core MVC、RazorPages 要在回发时显式提交客户端读到的关键词。等待时间尚未结束时，后台可能读到上一次已生效的条件。

**内存分页先过滤全部已加载记录，再回到结果第一页。数据库分页只过滤当前页，保留原页码和总数。** 在[数据库分页的本页过滤](https://fineui.com/core/demo/#/GridQuickFilter/DatabasePaging)中输入「化学」，第一页没有匹配，下一页仍能打开。后台加载第二页后，框内继续保留「化学」，此时只显示陈飞和赵晓东。清空后仍停在第二页。

## 本页查找和节点查找（企业版）

常驻框放在同样的位置，表格用 `GridFindBox`，树用 `TreeFindBox`。Java 标签为 `f:grid-find-box` 和 `f:tree-find-box`。正文获得焦点后按 Ctrl+F 或 ⌘F，可进入可用的常驻框。只配置浮动条时仍使用浏览器的查找快捷键。

也可在标题栏按钮的点击函数中调用 `F('Grid1').showFindBox(F('toolFind'))`，让浮动条紧挨按钮展开。省略定位控件时显示在表格右上方。Pro 使用实际客户端 ID。按住左侧手柄拖动，点击关闭图标或调用 `hideFindBox()` 结束查找。树的调用方式相同。

查找只处理当前展开的内容，滚动后才看得到的记录也参与。匹配按出现次数计算，按 Enter 到下一处，按 Shift+Enter 回上一处。查找保留行选择、节点勾选和过滤条件。多个入口共享同一控件的查找词和位置。翻页或过滤后重新计数。可对照[表格本页查找](https://fineui.com/core/demo/#/GridFind/Toolbar)和[在过滤结果中查找节点](https://fineui.com/core/demo/#/TreeFind/Filter)。

## 脚本入口与资源

声明相应输入框时自动加载模块。创建时已设置非空的 `QuickFilterText` 或 `QuickFilterFunction` 也会加载快速过滤脚本。仅通过脚本调用时，在首屏登记对应模块。例如仅从标题栏打开表格查找条，Core RazorForms 在 `Page_Init` 用 `PageManager.Instance.RequireModules(ClientModule.GridFind)`，Pro 用 `PageManager1.RequireModules(ClientModule.GridFind)`，Java 用 `getPageManager().requireModules(ClientModule.GridFind)`。按实际功能替换模块名，见[客户端资源](../../foundation/references/client-resources.md)。

Pro 旧表格若提示复选框列冲突，按[迁移专题](../../upgrade/references/pro-checkbox-field.md)检查可交互的旧列。统计过滤结果时使用 `forEachPageRow`，避免遗漏折叠子行，详见[树表格](tree-grid.md)。
