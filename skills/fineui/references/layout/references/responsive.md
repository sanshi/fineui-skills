# 按容器宽度排版和切换表格卡片

v16.3.0 起，字段最小宽度固定、列数随空间变化用 `AutoColumn`。需要在特定断点指定不同占比用 `Block`。只想在窄表格中切成卡片，直接配置 Grid 的 `ResponsiveCardWidth`。

## AutoColumn

在已初始化的纯 JS 页面放置 `<div id="profile"></div>`。改变父容器宽度，姓名和电话能并排时同排，备注始终独占一行。

```js
F.ready(function () {
    F.create({
        type: 'Panel',
        renderTo: '#profile',
        isFluid: true,
        layout: {
            type: 'autocolumn',
            minColumnWidth: 280,
            maxColumns: 3,
            space: 20
        },
        responsiveLabelTopWidth: 500,
        items: [
            { type: 'TextBox', fieldLabel: '姓名' },
            { type: 'TextBox', fieldLabel: '电话' },
            { type: 'TextArea', fieldLabel: '备注', autoColumnSpanAll: true }
        ]
    });
});
```

按容器正文可用宽度计算，至少一列。以上配置中两列至少需要 `280 × 2 + 20 = 580` 像素，三列需要 880 像素。边框和内边距会占空间。默认最小列宽 280，最大列数不限，间距 0。子项按声明顺序排列，剩余空间不足则整体换行。

| 位置 | Pro / Core | Java 标签 | F.js |
| --- | --- | --- | --- |
| 容器 | `Layout="AutoColumn"` | `layout="AutoColumn"` | `layout.type = 'autocolumn'` |
| 容器 | `AutoColumnConfigMinColumnWidth`、`AutoColumnConfigMaxColumns`、`AutoColumnConfigSpace` | `auto-column-config-min-column-width`、`auto-column-config-max-columns`、`auto-column-config-space` | `layout.minColumnWidth`、`layout.maxColumns`、`layout.space` |
| 直接子项 | `AutoColumnSpan` | `auto-column-span` | `autoColumnSpan`，默认 1，最多占当前列数 |
| 直接子项 | `AutoColumnSpanAll` | `auto-column-span-all` | `autoColumnSpanAll`，另起一行跨全部列，不与大于 1 的固定跨度并用 |
| 直接子项 | `AutoColumnBreakAfter` | `auto-column-break-after` | `autoColumnBreakAfter`，该项后换行，隐藏项不占位 |
| 容器 | `ResponsiveLabelTopWidth` | `responsive-label-top-width` | `responsiveLabelTopWidth`，按正文宽度临时置顶标签 |

Core MVC 可写 `.Layout(LayoutType.AutoColumn).AutoColumnConfigMinColumnWidth(280).AutoColumnConfigMaxColumns(3).AutoColumnConfigSpace(20)`。布局参数在创建时设定。跨度和阈值为正整数，间距允许 0。跨列、跨全部列及后换行只配置在直接子项，`FormRow` 内部仍按其自身规则布局。

## 保留 Block 和表格各自的判断

- `BlockConfigResponsiveTo="Container"`（Java `block-config-responsive-to="Container"`，JS `layout: { type: 'block', responsiveTo: 'container' }`）按当前正文宽度选择 768、992、1200 像素断点。默认 `Viewport` 仍按视口。子项沿用 `Block/BlockSM/BlockMD/BlockLG`，与自动列的跨度配置分开。
- 两种布局可在容器上设置 `ResponsiveLabelTopWidth="500"`。正文小于 500 像素时，直接子字段的左右标签临时置顶，等于或大于时还原。嵌套容器自行配置，输入值和原标签设置保留。
- `ResponsiveCardWidth="640"`（Java `responsive-card-width="640"`，JS `responsiveCardWidth: 640`）测量 Grid 自身含边框的宽度，小于 640 切卡片，等于或大于恢复普通表格。初始隐藏时显示后再判断。外层两列变一列时表格可能得到更多空间。检查原有数据、选择与行 ID。
- 创建时未配置新阈值才沿用已废弃的 `ResponsiveCardSize`。显式清空新阈值会停用自动切换。旧断点迁移及边界测试见 [v16.3.x 升级](../../upgrade/references/v16.3.md)。
