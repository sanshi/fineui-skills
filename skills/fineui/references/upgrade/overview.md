# FineUI 版本升级

本指南覆盖 v10 至 v16.4.3 的主要迁移。先确定项目的源版本、目标版本、部署栈、开发模式及版次，再按顺序检查源版本之后、目标版本及以前的各次变更。官网文档对应当前版本，维护历史项目时以同版包、示例和[发布历史](https://fineui.com/versions/)为准。

## 选择升级路径

| 跨过的版本 | 首先检查 |
| --- | --- |
| v10 至 v15.2 | [历史不兼容项](references/breaking-changes.md)中的 HTML 编码、事件改名、日期转换、布局和主题 |
| v16.0.0、v16.0.1 | [运行环境及回发](references/breaking-changes.md)，[Core 启动配置](references/v16.1.md#core-razorforms-startup)，Pro 隐式回发、程序集和上传行为 |
| v16.1.0、v16.1.1 | [模式与 API 迁移](references/v16.1.md)，JSON、CSP、生命周期、参数下标、分页数组及清空选择 |
| v16.1.2、v16.2.0 | [签名、精度与编辑器](references/v16.2.md)，隐藏属性、行分组、列 ID、旧插件、iframe 和数据键 |
| v16.3.0、v16.3.1 | [jQuery 可选、列表事件、响应式布局和导出](references/v16.3.md)。只从 v16.3.0 升到 v16.3.1 时先核对 Excel 列集合 |
| v16.4.0 | [脚本改名、分包、行选择和格选择](references/v16.4.md)，另见[单、双触发器的清空图标迁移](references/triggerbox-clear.md) |
| v16.4.1 | [默认触发操作、消息类别和后台事件](references/v16.4.1.md)，包括 AppBox 通知方法的签名变化 |
| v16.4.2 | [树表格、遍历回调与 Java 属性](references/v16.4.2.md)，另见 [Pro 复选框列迁移专题](references/pro-checkbox-field.md) |
| v16.4.3 | [合计、渲染编码、行命令、重复 ID 和工具导航](references/v16.4.3.md)，升级 AppBox 另查旧库脚本 |

**升级到 v16.4.3 时如何选读**

- 从 v16.4.2 升级，直接检查 [v16.4.3](references/v16.4.3.md)。从更早版本升级，按以下顺序检查到 v16.4.2，最后核对 v16.4.3。
- 从 v16.4.1 升级，先检查 [v16.4.2](references/v16.4.2.md)。Pro 项目搜到 `CheckBoxField` 时，先按[迁移专题](references/pro-checkbox-field.md)判断是否需要调整提交方式。旧列仍可使用，不推荐用于新代码。
- 从 v16.4.0 升级，依次检查 [v16.4.1](references/v16.4.1.md) 和 [v16.4.2](references/v16.4.2.md)。从更早版本升级，先按以下路径核对到 v16.4.0，再检查这两个补丁版本。
- 搜索框或触发器输入框开启了自动清空时，先区分仅清空文字和清空后还要取消搜索两种情况。按 [TriggerBoxClearIcon 与 TwinTriggerBoxClearIcon](references/triggerbox-clear.md) 核对旧图标、事件和回发次数。
- 从 v16.3.1 升级，直接看 [v16.4.0 升级指南](references/v16.4.md)。使用 v16.3.0 的项目还要检查 [Excel 导出列迁移](references/v16.3.md)。
- 从 v16.2.0 升级，先检查 [v16.3.x](references/v16.3.md) 的列表事件、卡片阈值和导出，再按 [v16.4.0](references/v16.4.md) 的文件名和配置更新资源。无需安装中间版本。
- 从 v16.1.1 升级，先检查 [v16.1.2 和 v16.2.0](references/v16.2.md) 的变更，再按上一条继续。

Java 首发为 v16.0，历史 C# 变化不套到 Java。涉及 v9 及以前或超出指南范围的版本时，另查对应发布记录。

## 第一步，确认实际用到的版本

| 项目 | 取证位置 | 常见遗漏 |
| --- | --- | --- |
| 纯 JS | 网络面板实际脚本、`F.version`、静态资源目录和构建清单 | CDN、母版或 iframe 仍引用旧文件。相同文件名在不同版本中内容可能不同 |
| Pro | `packages.config`、项目引用、部署的 `bin`、`Web.config`、母版及预编译网站 | 直接引用旧 DLL、程序集重定向、旧的设计时字段 |
| Core | `.csproj`、`Directory.Packages.props`、锁文件、实际还原的程序包与启动配置 | 页面混用 MVC、RazorPages 和 RazorForms。不要只凭标签或 `OnPost` 判定模式 |
| Java | `pom.xml`、父 POM 或 Gradle 配置、解析后的依赖树和运行的 JAR | 版本由父工程管理，模板与运行库未同步 |

优先查项目自身的构建命令。可用 `dotnet list package --include-transitive`、`mvnw.cmd dependency:tree -Dincludes=com.fineui:fineui-java` 等只读清单辅助判断。企业客户沿用实际取得的完整版本和私有源，保留授权配置；不要用社区包代替企业包来消除还原错误。技能的 `metadata.version` 不能证明项目版本或某个补丁 API 已可用。

## 第二步，按影响安排修改

1. 在同版可运行页面记录基线，保留依赖清单、发布物和资源映射。对保存富文本、导出、批量修改等操作使用可恢复的测试数据。记录当前权限、请求次数、主键、字段和值。
2. 对每处命中列出文件、控件或方法、变化版本、业务结果和替代写法。分清编译或运行阻断、可能静默改变结果的行为、仍兼容的废弃项、可选新增功能。没有用到特性的页面无需为新功能改写。
3. 用户只要审查时交付定位和方案。已要求升级时，按项目已有依赖管理方式修改，保持业务鉴权、数据绑定和持久化方式。意图不明且会改变业务结果时先提出具体选择。
4. 同步程序集、脚本、样式、语言包及编辑器和图表独立资源。Core 使用 `AddFineUI` 时排除重复过滤器。保留有明确用途的[本页旧事件](../foundation/references/razorforms-compatibility.md)。遇到编码或 CSP 问题先检查输出上下文及具名函数，避免全局关闭保护。

## 第三步，验证和回退

- **构建**。Core 重编公共库、宿主和 Razor 视图，按项目需要使用 `dotnet build -p:RazorCompileOnBuild=true`，Core RazorForms 先查[设计时字段的自动生成](../foundation/references/razorforms-fields.md)。已开启源生成器时直接编译，仍用 BAT 时按原流程更新设计文件。`RazorCompileOnBuild` 与字段生成开关彼此独立，升级包不会自动迁移。Pro 用 Visual Studio MSBuild，另验证 ASPX 页面编译。Java 用项目的 Maven Wrapper 或 Gradle 重新构建。纯 JS 检查生产资源入口。
- **页面**。分别验证首屏、第二次连续回发、弹窗子页、验证失败后再提交、翻页重绑和窄容器。看请求与控制台，确认一次操作仅执行预期次数。HTTP 200 还需核对内容和页面实际变化。
- **数据**。对同一份测试记录比对保存前后、重新查询及下载结果。重点检查空值与零、精度、日期、行 ID、HTML 内容和隐藏属性。未验证项明确列出原因，不能将静态检查当成业务验证。
- **回退**。新版本出现异常时保留复现步骤及脱敏日志，同步回退应用、依赖与静态资源，刷新已打开页签。保存请求结果不明确时先查询实际写入记录，避免自动重放。部署回退不会自动撤销业务数据变化。
