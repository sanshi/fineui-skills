# 设计时字段的自动生成

适用于 Core RazorForms。处理后台找不到 `Grid1`、设计文件重复、构建服务器缺字段，或用户希望从 BAT 迁移时，先查当前 Web 项目的配置。**升级 FineUI.Core 和迁移设计文件是两个独立操作。** 普通页面修改应沿用现有方式，避免擅自切换开关或删除文件。

## 设计时字段有什么用？

页面标签中的固定 ID 对应页面模型的同名控件字段。例如 `<f:Grid ID="Grid1">` 对应 `protected FineUI.Core.Grid Grid1;`，后台可直接给 `Grid1.DataSource` 赋值。字段声明与业务代码合并到同一个 `partial` 类中，避免再手写同名字段。

## 编译时自动生成（推荐）

新项目推荐在编译时生成设计时字段。C# 编译器运行 FineUI.Core 的 Roslyn 源生成器，生成的字段声明与后台代码一起编译。**生成的 C# 源代码默认只存在于编译器的内存中，不会在磁盘上生成设计时文件。** 在 Visual Studio 的「依赖项 → 分析器」中能查看 `.designer.g.cs`，不代表磁盘上有这个文件。

老项目可以继续用 BAT 在页面旁生成 `*.cshtml.designer.cs`。先按下列步骤判断当前项目采用的方式。

1. 检查应用的 `EnableRazorForms`、页面模型和基类上的 `[NoRazorForms]`，确认页面模式。在启用编译时自动生成的项目中，模型直接声明或从基类继承该特性时，使用原生请求流程，并跳过字段生成。即使有固定 ID 也无需为此添加 `partial`。不能根据 `.designer.cs` 是否存在来区分 RazorForms 和原生 Razor Pages。
2. 核对实际引用的 FineUI.Core 版本和来源。框架默认关闭 `FineUIRazorFormsGenerateDesigner`，新版官方 RazorForms 的 Examples、EmptyProject、QuickStart 和两套 AppBox 已在项目中显式开启。不要假定所有版本都包含生成器。
3. 查 Web 项目的 `.csproj`、`Directory.Build.props` 和 `Directory.Build.targets`，留意按配置和目标框架设置的条件。对于可信项目，可用支持 `-getProperty` 的 MSBuild 查看实际值。将下面的项目名换成本项目的文件名。

```powershell
dotnet msbuild MyApp.csproj -getProperty:FineUIRazorFormsGenerateDesigner
```

| 项目情况 | 应该怎么做 |
| --- | --- |
| 开关为 `true` 且已加载配套构建文件 | 新增控件后，保存 `.cshtml` 并编译一次 Web 项目，才能在后台代码中看到新增的控件字段。可在项目目录执行 `dotnet build`，无需运行 BAT 或手写同名字段。 |
| 关闭或未设置，已有 `*.cshtml.designer.cs` 或生成脚本 | 先按原流程检查并更新设计文件。仅在用户明确要求迁移时切换。 |
| 开关为 `true`，同时有旧文件参与编译 | 先找出重复声明的页面模型，核对手写成员、`Compile` 项及旧的构建任务。不要按扩展名批量删除。 |
| 没有工具或字段来源不明 | 先核对页面是否真的有可生成字段、项目是否引入共享配置、当前包是否支持源生成器。不要创建空设计文件。 |

本流程只适用于 Core RazorForms。Pro 的 WebForms 设计文件仍按项目原方式维护，Java 在页面类中声明字段。不要给 MVC、普通 Razor Pages 或其他产品套用此开关。

## 如何启用自动生成？

在 Web 项目 `.csproj` 的 `Project` 下设置开关，按项目现有引用方式选择一条路径。

```xml
<PropertyGroup>
  <FineUIRazorFormsGenerateDesigner>true</FineUIRazorFormsGenerateDesigner>
</PropertyGroup>
```

- **社区 NuGet 或企业本地 NuGet**。用 `PackageReference` 直接引用支持生成器的包，保留 `build` 资产并还原。无需另加生成器引用。
- **企业版直接引用 DLL**。保留 `FineUI.Core.dll`，从同一企业包取得 `RazorForms/FineUI.Core.RazorForms.SourceGenerator.dll` 和 `RazorForms/FineUI.Core.RazorForms.targets`。若复制到 Web 项目的 `Libs/RazorForms` 目录，在开关之后、`Project` 下添加下面的导入。生成器由编译器加载，不作为普通运行库引用。
- **本地项目引用**。只引用 `FineUI.Core.csproj` 不够。沿用配套的 `Directory.Build.targets`，检查 `FineUIUseLocalSource`、`FineUILocalProject` 和生成器工程路径 `FineUILocalGeneratorProject`。不要混用包、企业 DLL 和源码的构建配置。

仅直接引用企业版 DLL 的示例，路径按项目实际目录调整。

```xml
<Import Project="Libs/RazorForms/FineUI.Core.RazorForms.targets"
        Condition="'$(FineUIRazorFormsGenerateDesigner)' == 'true'" />
```

无需打开 Visual Studio 或启动 Node.js 监听。`RazorCompileOnBuild=false` 仍可生成字段，发布时另行检查视图是否已编译或可在运行时编译。

## 老项目使用 BAT 生成设计时文件

带有 `tools/generate-designers.mjs` 的老项目可先运行 `node tools/generate-designers.mjs --check` 只读检查。需要更新时使用项目原有的 `生成并监听设计时文件.bat`，或执行一次 `node tools/generate-designers.mjs`。先核对手工改动，检查生成差异，再编译。没有可生成字段的页面无需空文件。

## 如何迁移到新的生成方式？

用户要求迁移时，先备份工作并验证原项目能编译。企业包、本地源码、集中管理或共用版本配置的项目，先按原引用方式更新到提供源生成器的版本。停止 BAT、构建前任务和持续集成中的旧生成步骤。保留旧文件和原开关供工具比对。

1. 用 Windows x64 迁移工具选择可信的 Web 项目 `.csproj`。如果已预选项目，先核对路径再点击「检查此项目」。旧版社区包缺少生成器时，可按提示在副本中试用 NuGet.org 最新正式版。确认「升级并迁移」后才会备份并更新单项目的 `FineUIPackageVersion` 或项目中写明的包版本，恢复备份时一起还原。直接引用企业版 DLL 时，按提示选择包含匹配运行库和 `RazorForms` 目录的解压根目录。
2. 核对副本中 Debug、Release 的编译结果及待移动的文件。过期字段、字段类型变化等可通过「查看差异」核对，试编译通过即可继续，无需预先重跑 BAT。设计文件中含额外代码会要求单独确认，先把需要的手写成员移入自行维护的 `partial` 类。差异保存在本次备份中的 `字段差异.txt`。
3. 迁移后重新编译，测试一次实际控件回发，并在干净的构建环境中检查依赖。需要撤销时用「恢复备份」选择 `.csproj` 同级 `FineUI设计时文件备份` 下对应时间目录中的 `迁移清单.dat`，恢复后重新编译并按需重启旧任务。不要提交或发布备份。

参考[设计时字段的自动生成](https://fineui.com/docs/FineUICore_RazorForms/4000_designer_generation_tool/)和[RazorForms 设计时文件迁移工具](https://fineui.com/blog/2026/12/20261222_razorforms_designer_migration/)。

## 常见问题

- 已启用编译时自动生成，刚在页面中添加 `ID="Grid1"`，后台却没有代码提示时，先确认保存页面后是否编译过当前 Web 项目。不要承诺保存后立即刷新提示，也不要因为找不到磁盘上的设计时文件就改用 BAT。
- 需要生成字段的 RazorForms 页面先核对固定 ID 和页面模型。模型应为顶层、非泛型的 `partial class`，确认页面声明了与模型一致的 `@model`。动态 ID、无 ID 和后台动态创建的控件不会自动生成字段。
- 对于原生页面，先检查模型和基类上的 `[NoRazorForms]`。迁移时如果旧代码依赖该页的设计时字段，请先保留旧文件，核对副本编译错误和字段差异。不要为恢复字段而移除特性，否则会改变页面的请求处理流程。
- 按诊断定位。`FUIRF001` 检查模型能否合并，`FUIRF002` 检查同 ID 不同类型，`FUIRF003` 检查旧文件或同名成员，`FUIRF004` 提醒核对 `@model`，`FUIRF005` 检查多个页面共用模型。
- 改名后同步更新后台引用并重新编译。若编译通过但字段为 `null`，先查访问时机。模板执行后才绑定控件实例，通常在 `Page_Load` 或控件事件中使用。
