---
name: qiqi-zhianyuan-dev
description: 在企企智元平台（低代码扩展平台）上编写前端脚本（Form / List / VPage / qiqi.builder）与后端脚本（JSF）、直接通过 qw 发布脚本到租户，或排查脚本不生效/报错/行为不符时使用。提供能力选型决策树、脚本挂载点与入口点、API 契约查询路由、官方文档自相矛盾（A 级冲突）清单、常见陷阱、脚本写法尺度（避免过度封装与过度配置）与交付前检查清单。需要写 GraphQL 聚合/分组查询（AggregateQueryList、aggr(expr, isGroup)、havingStr）时也查本技能 §8.6.1。产品定义走 qiqi-product-knowledge，租户事实走 qw CLI 实测（配置定义 qw find/read，运行态数据 qw data）。
---

# 智元平台脚本开发与排查

面向**智元平台开发者**：写前端/后端脚本、排查脚本问题。

## 权威边界（先读）

本技能是**导航层**，正文在 `references/`：**9 份**为《智元平台开发说明文档》的**逐字切片**，**1 份**（`restapi-endpoints.md`）为手写件、只收 `restapi` 的请求载荷与自查顺序（端点清单以乐享 `[PL-311]` 为准）。三条边界：

1. **产品定义**（有哪些数据项类型、预置规则、某能力哪年上线）→ 走 `qiqi-product-knowledge`（乐享「企企产品知识库」）。不要在 API 契约里找产品定义。
2. **当前租户事实**（是否开通智元、有没有「开发者」角色、**某脚本到底怎么写的**、编译产物长什么样）→ 走 `qw` **实测**：配置定义与脚本正文用 `qw find` / `qw read`，运行态数据用 `qw data`；配置写入才用 `qw change`（`apply` 前必须取得用户确认）。**`qw 0.1.5` 已实测可用 `script.upsert` + `lifecycle: PUBLISH` 直接新建并发布 JSF / 表单脚本**，完整变更包与验证步骤见 `notes.md` §2.7。本文档不作保证，任何切片都不构成租户事实，历史实测也不构成 `qw` 复测结论。
3. **API 契约**（函数名、参数、返回值、入口点）→ `references/`。但**当 §10 列出文档矛盾时，一律以实测为准**。

> ⚠️ **在线文档查不到 ≠ 不存在。** 企企官方在线文档并非记载全部功能；部分能力只在客开内部资料中说明（如 `@backend/` 引用公共后端脚本、未声明的后端函数 `unapprove`、若干未声明的 `restapi`）。见 `references/sources.md` §11.4 与 `references/risk-control.md` §10.2 B17/B18。**`restapi` 的端点清单与 `appName` 见乐享 `[PL-311]`；请求载荷见 `references/restapi-endpoints.md`。**

## 三条铁律

1. **先配置，后脚本。** 第一选择永远是「数据项 + 业务规则 + 自定义规则」。脚本是兜底手段，官方表述为「当数据项及预置规则、自定义规则仍无法满足需求时」才使用。**绝大多数需求不需要脚本。**
2. **不发布即不生效。** 前端脚本改完不点「发布」等于没写。这是最高频踩坑点。经 `qw` 交付时在变更里写 `lifecycle: PUBLISH` 才算发布（见 `notes.md` §2.7）；`SAVE_DRAFT` 只是草稿。
3. **脚本里引用的是 API 名称，不是显示名。** 选项值用 `API名称.选项值编码`（如单据状态已生效 `BillStatus.effective`）。

## 按任务路由

| 你的任务                                                                                                              | 读哪里                                                      |
| ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| 不确定该配置还是该写脚本 / 该写前端还是后端                                                                                           | `SKILL.md` §决策树、§前后端选型（下方）                               |
| 表单前端脚本：默认值、联动、动态过滤、提交前校验                                                                                          | `references/form-api.md`                                 |
| 列表前端脚本：工具栏按钮、行按钮、批量动作                                                                                             | `references/list-api.md` ＋ `references/global-api.md`    |
| 后端脚本：生效后联动、弃审拦截、调外部接口、发邮件                                                                                         | `references/jsf-backend.md`                              |
| **把脚本直接新建 / 更新并发布到租户**（`qw script.upsert`、`lifecycle: PUBLISH`、公共/对象级 JSF、表单脚本）                                            | `notes.md` §2.7                                          |
| **要按维度分组统计**（`AggregateQueryList` / `group by` / `having`，后端 `graphql()` 或列表 `PageContext.graphql()`）                    | `references/jsf-backend.md` §8.6.1                       |
| **脚本里要调内部 REST 接口**（生单映射、批量提交/弃审/删除/新增/修改、定时任务、到账通知）                                                                    | 先查 `[PL-311]` 拿端点清单与红线 → 再读 `references/restapi-endpoints.md` §1 载荷 |
| 自定义页面 / 动态表单弹窗                                                                                                    | `references/vpage-builder.md`                            |
| 全局工具：`qiqi.ui` / `qiqi.util` / `qiqi.dayjs` / `qiqi.math` / `qiqi.format` / `qiqi.sdk` / `qiqi.http` / `qiqi.jsf` | `references/global-api.md`                               |
| 平台配置模型（对象/数据项/规则/生单/脚本挂载点/迭代）                                                                                     | `references/platform-config.md`                          |
| **脚本怎么组织**：函数要不要抽、常量要不要集中配置                                                                    | `SKILL.md` §脚本写法尺度（下方）                                  |
| **写码前必查**：函数名、参数名、签名是否官方自相矛盾                                                                                      | `SKILL.md` §A 级冲突速查 → `references/risk-control.md` §10.1 |
| **排查**：脚本不生效、报错、行为不符                                                                                              | `SKILL.md` §排查路径 → 对应 API 切片 → §10.2 缺口                  |
| 交付前逐项核对                                                                                                           | `references/risk-control.md` §10.4                       |
| 引用出处、证据等级、原始来源 URL                                                                                                | `references/sources.md`                                  |

## 能力选型决策树（先走完再动手）

```
需求到达
│
├─ 1. 需要新的业务对象（单据/档案）？→ 自定义对象（配置数据项/模板/列表方案/单据类型）
│       └─ 需要更灵活页面布局/多表单/树形子表/表格行按钮 → 自定义页面（vpage-builder）
│
├─ 2. 只是给已有对象加字段？→ 对象与字段 → 新建自定义项
│       └─ 需「每次显示/查询按公式取最新值」→ 动态字段类型
│
├─ 3. 一个字段的值影响另一个字段？→ 自定义规则·字段动作（只读/隐藏/清空/重新赋值）
│       └─ 字段动作表达不了 → 前端脚本 fieldOnChanged
│
├─ 4. 录入值必须在某范围内？→ 自定义规则·取值范围（集合或查询）
│       ├─ 按另一数据项的值动态约束 → 条件约束集合（2025-09-15）
│       └─ 需写 SQL 表达式 → 自定义表达式（2025-07-14）
│
├─ 5. 字段不能重复？→ 自定义规则·唯一性检查（支持字段组合；警告/错误）
│
├─ 6. 保存时必须满足某约束？→ 自定义规则·约束条件（创建后/更新后/删除前/有效性检查）
│
├─ 7. 下游数据要回写上游？→ 自定义规则·回写（仅上游自定义数据项可回写）
│
├─ 8. 上下游单据之间生单？→ 生单映射（分单/多来源/冲突策略/自动生单/批量生单）
│
├─ 9. 字段可选范围/参照显示要过滤？→ 参照定义·过滤条件（仅自定义参照方案可设）
│       └─ 运行时才确定的动态条件 → 前端脚本 + Query Data / addFilter
│
├─ 10. 列表要加按钮/批量动作/行按钮？→ 先看「工具栏与行按钮支持定义显示、排序、样式」（纯配置）
│        └─ 需要自定义逻辑 → List API 前端脚本
│
├─ 11. 单据生效/弃审后要联动、要调外部系统、要发邮件？→ JSF 后端脚本
│        └─ 同一段逻辑要在多处复用 → 抽「公共后端脚本」+ import x from '@backend/<脚本名>'
│
├─ 12. 弹窗让用户填表单/选数据？→ qiqi.builder 动态表单
│
└─ 13. 以上都覆盖不了 → 前端 + 后端脚本组合
```

## 脚本挂载点（入口点总表）

| 挂载点                     | 类型             | 入口函数                                                                                                                                                                                                               |
| ----------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 对象配置 → 前端脚本 → **表单**    | Form API       | `thisApp.formOnLoad`、`formOnInit`、`fieldOnChanged`、`subGridOnChanged`、`subGridRowOnInit`、`subGridRowBeforeCopy`、`subGridRowBeforeDelete`、`formBeforeSave` / `onBeforeSave`（同一入口点，见 A13）、`onSave`、`sourceBeforeAppend`、`sourceBillTypeOnSelected` |
| 对象配置 → 前端脚本 → **列表**    | List API       | `thisApp.listOnTableLoaded`、`listOnTableDataChanged`、`listOnSelectedRowsChanged`                                                                                                                                   |
| 对象配置 → 前端脚本 → **AI 录单** | Form API 扩展    | `thisApp.onAIEntryRecognized`、`onAIEntryFormFilled`                                                                                                                                                                |
| 对象配置 → **后端脚本**         | JSF            | `function ${funcName}(userContext, objectType, objectId, variables)` ⚠️ **官方模板签名**；编译态实测包装为 `return async function makeBackGeneratFun(params)`，以单 `params` 注入并解构，见 `references/jsf-backend.md` §8.5.1 / §14.2      |
| **公共后端脚本**              | JSF            | 租户范围全局可用；**可被其他后端脚本 `import x from '@backend/<名称>'` 引用**                                                                                                                                                           |
| **自定义页面**               | VPage API      | `pageOnInit`、`pageOnActive`、`pageOnDeActive`                                                                                                                                                                       |
| **动态表单/弹窗**             | `qiqi.builder` | `qiqi.builder.createFormDialogBuilder(...)` ⚠️ 入口名有三种写法                                                                                                                                                            |

> ⚠️ **能力边界**：**自定义档案没有后端脚本**。若需求落在自定义档案上且必须走后端，需重新设计为自定义单据。

## 前端脚本 vs 后端脚本

| 维度     | 前端（Form / List / VPage）          | 后端（JSF）                                                     |
| ------ | -------------------------------- | ----------------------------------------------------------- |
| 语言     | JavaScript（ES7 编写，发布为 ES5）       | JavaScript（ES 2017），**只写函数体**                               |
| 执行位置   | 浏览器（用户端）                         | 服务端                                                         |
| 典型用途   | 界面联动、默认值、动态过滤、交互提示、按钮            | 数据联查/增删改、跨对象联动、外部接口、邮件、批处理                                  |
| 数据访问   | `entityQuery`（表单模型内查询）           | Backend SDK（`query`/`create`/`update`/`remove`/`graphql` 等） |
| 能否拦截保存 | 能（`ctx.getEventArgs().cancel()`） | 能（返回 `{status:'error', message}` 阻断）                        |
| 权限/安全  | 用户浏览器执行，**不可信**                  | 服务端执行，**可作为校验边界**                                           |
| 触发场景   | 表单生命周期事件                         | **流程调用**（生效后/弃审后等）⚠️ 亦见定时/前端触发线索                            |

> 🔬 **安全原则**：凡是**不能被绕过**的业务约束，必须放在**后端脚本**或**自定义规则的后端校验**（唯一性检查／约束条件／有效性检查）里，不能只靠前端脚本。

## 脚本写法尺度：不过度封装、不过度配置

平台脚本是**交付物**，不是通用库：它只跑在一种对象、一个运行时机上，多数逻辑一生只执行一次。默认**平铺写、就地写**，抽函数和开开关都要有理由。

### 1 封装尺度

| # | 情形 | 处置 |
| --- | --- | --- |
| 1 | 只调用 1 次、函数体 ≤10 行 | **内联**，不定义函数 |
| 2 | 只调用 1 次、≥20 行、且是独立业务步骤（读来源／算差异／组装载荷／定行） | **保留**，函数名写业务动作，首行注释一句职责 |
| 3 | 被多处调用 | 封装 |
| 4 | 只换名字、只返回配置值、只做一次赋值或一次 `push` | **禁止定义**，直接写在那句上 |
| 5 | 平台数据形态归一（引用出裸 id 还是 `{id}`、多选 `opts`、枚举取末段编码、时间戳转日期） | 被多处用到的才留小函数，否则就地写 |
| 6 | 10～20 行、单调用、非独立步骤（灰区） | 按整体可读性定，不强制内联；不要在两种形态间反复改 |

**典型反例**（关键是形态，不是名字——同名函数在别的脚本里可能是合理封装，判定一律看函数体）

| 反例 | 一眼可辨的形态 | 为什么不该单独成函数 | 改法 |
| --- | --- | --- | --- |
| `appNameOf` | `const appNameOf = () => CFG.batch.appName;` | 函数体只有一次取值 | 调用处直接写 `CFG.batch.appName` |
| `getContractId` | `const getContractId = () => objectId;` | 同上，纯转发 | 直接用 `objectId` |
| `isSkip` | `const isSkip = (v) => v === SKIP;` | 一次比较 | 就地写 `if (want === SKIP)` |
| `sendBatch` | `const sendBatch = (app, recs) => restapi(app, 'put', url, recs, true);` | 只包一次调用、参数原样透传 | 调用处直写这条 `restapi(...)` |
| `sameValue` | 6 行，全文只 1 处调用，且只在组装载荷的循环里用 | 抽出来只为主流程短一行 | 并入循环内部比较 |
| `toDate` + `toDateStr` | 前者只被后者调用；先转成日期对象、再转回字符串 | 多一层形态往返 | 合成一个函数，中间形态删掉 |

**红线**：跨脚本复用仍走「公共后端脚本 + `import x from '@backend/<脚本名称>'`」（§8.5.1）。本节只约束**单脚本内部**粒度，不得以「少封装」为由复制粘贴跨脚本共用逻辑；**入口点函数名与数量由平台决定**，不得为减少函数而合并入口点（如把 `formOnLoad` 与 `formOnInit` 写成一个）。

### 2 写死还是可配置

平台脚本第一版就该能直接跑。**默认写死，提升为常量要有理由。** 判据只有一条：**这个键，谁会改它、什么时候改？答不出人 → 写死。**

| 情形 | 处置 |
| --- | --- |
| 平台固定契约（取值由平台定死，不会因客户而变） | **写死在调用处**，不做成变量、不做成开关 |
| 客户会在验收后／运营中调整的业务口径 | 提到脚本顶部常量区 |
| 单点使用、且不会变的字面量 | **就地写**，不提升 |

> 是否集中到一个配置对象，由脚本规模决定。不少脚本把它命名为 `CFG`（也有 `OPT`／`CONF`，**命名随脚本，不是平台要求，本技能不强制存在**）：口径多、字段映射成表、批量规模要调时，集中放一处更好读；只有三五个常量的小脚本，就地写常量即可。

**典型反例**

| 反例 | 为什么不该配置 | 改成 |
| --- | --- | --- |
| `editFlag: 'editFlag'`、`flagAdd: 'add'`、`flagUpdate: 'update'` | 明细行动作标记的字段名与取值由平台定死（[PL-306]），没有人会改 | `row.editFlag = 'update'` |
| `batch: { method: 'put', url: '/Xxx/batchUpdate' }` | 路径与方法由端点决定（`batchUpdate`→`put`、`batchAdd`→`post`，见 `references/restapi-endpoints.md` §1.4），且全文只有一个调用点 | 调用处直写 `restapi(appName, 'put', '/<对象>/batchUpdate', records, true)` |
| `dateWriteFormat: 'date'｜'iso'｜'datetime'` 三态开关 | 后端脚本零时区，日期只有一种正确写法（[PL-306]） | 直写 `year + '-01-01'` |
| 「只有一种正确形态」的开关（如引用赋值形态） | 平台只认一种，开关是**伪选择**，反而诱导人选错 | 按实测唯一形态直写 |
| 逻辑只有几十行，却专门造一个二十来个键的配置对象 | 键比逻辑还多，改一次要跨两屏找 | 就地写常量 |

**开关只留「客户真会做的选择」**，不留「理论上可能的形态」。一个开关如果两个分支里有且只有一个能跑通，它不是配置，是陷阱。

### 3 交付前自查（可数）

- 数一遍「只调用 1 次且函数体 ≤10 行」的函数 → **必须为 0**。
- 数一遍「函数体只有 1 条语句且是 `return <配置值/变量>`」的函数 → **必须为 0**。
- 逐个看脚本顶部的常量／配置键，「谁会改它」答不出来的 → 删。
- 配置里不得出现平台保留名与平台定死的取值（`editFlag`、`id`、`billStatus` 之类）。

> 依据：本节为**协作约定**，非平台契约，无官方出处。判据来自对多份已交付脚本的复盘——一份 750 行左右的后端脚本里，21 个函数中有 8 个只被调用 1 次、其中 3 个是简单包装；配置区里有 6 个键（明细动作标记 3 个、批量端点 2 个、日期格式开关 1 个）属伪配置。

## A 级冲突速查（写码前逐条核对）

以下均为**官方文档内部实际存在的矛盾**，**未经实测不得自行选定一种写法**。完整表述见 `references/risk-control.md` §10.1。

| #   | 冲突                                                                                                           | 稳妥做法                               |
| --- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------- |
| A1  | `qiqi.ui.message` 方法名：`show`/`showWarning`/`showSuccess`/`showError` vs `.warning()`/`.success()`/`.error()` | 两种都试，或改用 `qiqi.ui.dialog.alert` 规避 |
| A2  | `qiqi.ui.dialog.confirm` 参数名：`message` vs `content`                                                          | 🔬 实测                              |
| A3  | `addToolbarButton` 是否存在（List API 文档完全没有）                                                                     | 用 `getToolbar().addButton(opts)`   |
| A4  | `qiqi.builder` 入口函数名：`createFormDialogBuilder` / `createDialogBuilder` / `createDialogFormBuilder`           | 🔬 逐个试；`options` 内容亦未文档化           |
| A5  | `PageInitContext` 取页面上下文：接口无 `getPageContext()` 但 3 个示例在用                                                    | 🔬 实测；另有 `ctx.getCurrentContext()` |
| A6  | `IDetailToolBar.addButton` 签名（单参数返回对象 vs 可变参数返回 void）                                                        | 🔬 实测                              |
| A7  | `sourceBillTypeOnSelected` 命名三套（含旧名 `onSourceBillTypeSelected`）                                              | 🔬 实测                              |
| A8  | `RowActionBar.getButton` 参数个数                                                                                | 🔬 实测                              |
| A9  | `listOnSelectedRowsChanged` 被示例页误写为 `listOnRowSelectedChanged`                                               | 用正式名 `listOnSelectedRowsChanged`   |
| A10 | `Attachment_SetActionDisabled` 参数名 `disabled` vs `value`                                                     | 🔬 实测                              |
| A11 | 「取价控制」类命令参数形态（对象 vs 裸布尔/裸函数）                                                                                 | 🔬 实测                              |
| A12 | `isCombinedMode`（JSF 邮件）：知识库记载 vs 在线 JSF 文档零命中                                                               | 以实际系统为准                            |
| A13 | **表单「保存前」入口点名字**：入口点表写 `formBeforeSave`，`global-api.md` 编译态表并列 `formBeforeSave` / `formOnBeforeSave`，官方示例页一律写 `thisApp.onBeforeSave` | 用 `thisApp.onBeforeSave`（已有发布生效实例）；同一脚本内只保留一种写法 |

## 高频陷阱（Top；1–25 的完整版见 `references/methodology.md` §4.6，26–31 为技能内补充的实测项）

| #  | 陷阱                                                                                                                          |
| -- | --------------------------------------------------------------------------------------------------------------------------- |
| 1  | **写完脚本没点「发布」** → 完全不生效                                                                                                      |
| 2  | **运行时机选错** → 编辑态生效但新增态不生效，或反之                                                                                               |
| 3  | **用了字段显示名而非 API 名称**                                                                                                        |
| 4  | **以为前端脚本能做安全校验** → 可被绕过                                                                                                     |
| 5  | **在自定义档案上找后端脚本** → 不存在                                                                                                      |
| 22 | **被引用的公共后端脚本没有 `return`**（只写 `function calc(i){...}`）→ 编译/发布**静默通过**，引用方得 `undefined`；忽略返回值则**静默不生效**，取属性则抛 **`TypeError`** |
| 23 | **`@backend/` 后面写「函数标题」或「记录 ID」而非「脚本名称」** → 无依据                                                                             |
| 24 | **用了 `@backend/` 引用但行末没加分号** → 官方要求「引用后对代码格式要求更校验」                                                                          |
| 25 | **直接对明细（子表）对象做 `create`/`update`/`remove` 或 `batchAdd`/`batchUpdate`/`batchDo`** → 平台不允许，且绕过主表统计口径致主子表数据不一致。必须「`update` 主对象 ＋ 子表行 `editFlag`（`add`/`update`/`delete`）」，见 §8.4 禁令 |
| 26 | **只查字段清单就写码 → 漏掉 `JsonObject`（图片）字段**：图片/JSON 类字段**不出现在任何字段清单接口里**，必须另查元数据表，见下节 |
| 27 | **自定义项有 `name`（长名）与 `apiName`（短别名）两个名字**，写码时不确认用哪个 → 见下节；两个都可用，**推荐统一用短别名**。⚠️ **`describe fields` 不给 `apiName`** —— 它返回的键是 `fieldName`（= 长名）+ `title`/`type`/`format`，拿短别名必须查 `ObjectField`；反过来说 `describe fields` 里搜不到某个名字不代表字段不存在 |
| 28 | **把 `restapi` 的素材样例当成官方契约**：`appName`/`url` 清单官方**从未给出**，8 个已知端点里 5 个在官方文档**零命中**；且样例里混着**租户特定 ID**（`billTypeId`/`taskDefId`/`jsfDefinitionId`）与**占位符**（`[appName]`/`[ObjectType]`），照抄即失败 → 清单见 `[PL-311]`、载荷见 `references/restapi-endpoints.md` |
| 29 | **异步 `restapi` 当成同步用**：`asyncBatchDo`、`asyncGenArrivalNotice` 类调用**没有**官方进度回查说明；不判 `status`、不等结果就继续下一步 → 见 `[PL-311]`「异步接口的结果回查」+ `references/restapi-endpoints.md` §2 |
| 30 | **`AggregateQueryList` 照普通查询的习惯用**：① 分组列忘写 `isGroup: true` → 报错（系统/自定义对象两种报错形态完全不同）；② **不写 `maxResult` 会返回全部分组**（实测一次返回 97790 组），不是默认约 10 条 → 见 §8.6.1 |
| 31 | **过度封装／过度配置**：为只调用 1 次的小逻辑定义函数（`appNameOf`／`sendBatch`），或把平台固定契约搬进配置（`editFlag` 的 `add`/`update`、把 `batchUpdate` 配成可改的方法与路径） → 见 §脚本写法尺度 |

### 自定义项的「两个名字」与 `JsonObject` 字段（📌 租户实测，务必先读）

**每个自定义项都有两个可用名字，且读、写都认，两者可混用；推荐统一用短别名：**

| 名字 | 取自 | 示例（图片字段） | 示例（引用字段） |
| --- | --- | --- | --- |
| `name`（长名） | `ObjectField.name`，含平台追加的记录段后缀 | `csFieldA<记录段>` | `csFieldB<记录段>` |
| `apiName`（短别名） | `ObjectField.apiName` | `csFieldA` | `csFieldB` |

- **graphql 查询、级联查询（`a.b.c`）、`update` 更新，两种名字都可用，且 graphql 返回键跟随请求名（不归一）。** 实测佐证：`脚本B`（4 次 success）与 `脚本C`（2525 次）的 `update()` 载荷用**短别名**作键；`脚本A` 用短别名读、长名写。2026-11-04 用 GraphQL 只读接口对同一字段长短名各查一次，返回键与请求名一致（标量／枚举／引用级联／`JsonObject` 四类均验证）。
- ⚠️ **历史实测（`qiqi`，2026-11-04）：归一行为只在 `qiqi query list` 的解析层**：请求 `--fields '["csFieldC"]'` 成功，但 rows 里的键是长名 `csFieldC<记录段>`。用历史 `qiqi` CLI 核对时按短名取值会静默拿到 `undefined`。**改用 `qw data query list` 后要在目标版本先打印返回值确认键名，不能把该历史行为直接当 `qw` 结论**；写脚本（走 graphql）不受 CLI 解析层影响。
- ⚠️ **历史 `qiqi` 的 `describe fields` / `query list` 字段清单曾漏 `JsonObject` 图片字段（2026-11-04 实测）**；`qw data describe fields` 是否已补齐同样随版本/对象而变，先自测。完整配置字段以 `qw find` / `qw read field:<ObjectType>/*` 为准，运行态元数据表可用 `qw data query list ObjectField` 复核：

```powershell
qw data query list ObjectField `
  --fields name,apiName,title,type,bizType `
  --where objectType eq <ObjectType> --format json   # --where 为独立参数组，详见 notes.md §2.6
# 只看图片字段：--where bizType eq img
```

- 图片字段的**写入值结构官方零记载**（🕳️ 文档缺口）→ **整块透传，不拆解**：读出什么写什么；判空按 `null`／空对象／空数组三形态；比对按 JSON 串而非取 `id`（同 id 不同尺寸会被误判为无变化）。实测读出结构为 `{ images:[{ key,name,size,ordinal,storage,extension,uploadTime,uploadUserId }], masterIndex }`。
- 详见 `notes.md` §2.5。**要自己复核长短名结论**：用 `qiqi-graphql` 直连只读接口，对同一字段长短名各查一次比对返回键。

### 公共后端脚本 `import` 四条自查（`references/jsf-backend.md` §8.5.1）

- 被引用脚本**必须有 `return`**（返回值或函数都可；**缺 `return` 才致命**）。
- 引用写法 `import xxx from '@backend/脚本名称'`；**可一次引用多个**，**别名可自取**。
- 引用是**编译期按名内联**，不是运行时模块加载 → **被引用脚本改动后需重新发布引用方**。
- **首次在新租户使用前，先用最小样例验证该租户支持**（该能力 2025-11 班车上线，存量租户未使用属正常）。

## 排查路径（症状 → 落点）

| 症状                     | 先查                                                  | 再查                                                               |
| ---------------------- | --------------------------------------------------- | ---------------------------------------------------------------- |
| 脚本完全不生效                | ① 是否已「发布」 ② 运行时机是否匹配（新增/编辑/查看）                      | 挂载点是否正确（§入口点总表）                                                  |
| 新增态有效、编辑态无效（或反之）       | 运行时机设置                                              | `references/form-api.md` 入口点语义                                   |
| 编译通过但运行结果不对 / 拿不到值     | 是否 `@backend/` 被引用脚本缺 `return`                      | `references/jsf-backend.md` §8.5.1 三种形态对照                        |
| 报 `TypeError`（对返回值取属性） | 同上，被引用脚本返回 `undefined`                              | §8.5.1                                                           |
| 前端脚本改动后无反应             | **不发布不生效**                                          | 调试开关 `window.__debug_jsf__`                                      |
| 后端脚本看不到输出              | `console`/日志会收集到返回值的 `logs` 字段                      | `references/jsf-backend.md` 返回值契约                                |
| 字段只读/隐藏设置无效            | 用**属性赋值**（`field.disabled = true`），不是 `setReadOnly` | `references/form-api.md` 节点模型                                    |
| 关联字段赋值不生效              | 用 `selectUnique` / `selectOne`                      | 同上                                                               |
| API 存在但行为与文档不符         | **§A 级冲突**是否命中                                      | `references/risk-control.md` §10.1                               |
| 文档里查不到这个 API           | 可能是 §10.2 B 级缺口，或公开文档外能力                            | `references/risk-control.md` §10.2；`references/sources.md` §11.4 |
| **`restapi` 调不通 / 不知道该填什么 `appName`、`url`** | 乐享 `[PL-311]` 端点清单（`appName` 未标注者须实测） | `references/restapi-endpoints.md` §2 自查顺序：`isRelease` → 挂载 → `appName` → 权限/白名单 → 参数形态 |
| **`restapi` 返回 `status:'success'` 但取不到数据** | ⚠️ 返回层级有文档冲突（`data[0]` vs `data.data[0]`） | `references/restapi-endpoints.md` §1.1 + `[PL-311]`「生单映射的返回层级」；先打日志再判 |
| **字段清单里少了某个字段**（尤其图片） | 查 `ObjectField` 元数据表（`describe fields` 漏 `JsonObject`，见 §高频陷阱 26） | `notes.md` §2.5 |
| 想确认真实编译产物 / 实际上下文注入    | **必须实测**：`qw` 只读核验（配置 `qw find` / `qw read`，运行态 `qw data`）+ 脚本编辑器「调试」态 | 见 `notes.md` §实测路径                                               |
| **聚合/分组查询报错或结果对不上** | ① 分组列是否都带 `isGroup: true` ② 是否漏写 `maxResult`（会返回全部分组） | `references/jsf-backend.md` §8.6.1；NULL 成组 vs 元组漏行见该节「分组键为 NULL」 |

## 引用规范

从本技能取用任何契约时，**必须带上证据等级标注**，否则会把「文档矛盾」当成「确定答案」：

| 标注        | 含义             | 写代码时                     |
| --------- | -------------- | ------------------------ |
| （无标注）     | 有明确出处          | 可直接采用                    |
| ⚠️ 文档矛盾   | 官方文档内部自相矛盾     | **必须实测**，见 §A 级冲突        |
| 🕳️ 文档缺口  | 官方未说明          | **禁止臆造**                 |
| 🔬 待实测    | 需到实际环境确认       | 上环境验证                    |
| 📌 租户实测   | 来自具体租户只读查询/调试态 | **不构成产品定义**，换租户须重核       |
| 🔒 客开内部文档 | 客开内部资料         | 官方口径，可信度高于实测；**但仍非公开文档** |

引用格式示例：

```
《智元平台开发说明文档》§8.5.1（references/jsf-backend.md）
—— 被引用脚本必须有 return，否则编译静默通过、运行时 undefined
```

产品定义引用走 `qiqi-product-knowledge` 的 `[条目码] 名称 + 乐享 entry_id` 格式。

## 维护

`references/` 下**两类文件，来源不同**：

| 文件 | 来源 |
| --- | --- |
| `methodology` / `platform-config` / `form-api` / `list-api` / `global-api` / `jsf-backend` / `vpage-builder` / `risk-control` / `sources`（9 份） | 抽取自《智元平台开发说明文档》（10,829 行）的逐字快照；头部记录原始行区间与生成时 sha256 |
| `restapi-endpoints.md`（1 份） | **手写件**，只收 `restapi` 请求载荷与自查顺序（素材件 `企企restapi.xlsx` + §8.7 签名）；**端点清单以乐享 `[PL-311]` 为准** |

**10 份都可直接编辑**：本仓不含生成器、校验脚本或源文档，`npx skills add` 装到的就是最终内容。
发现条目与在线文档不符时，按 `references/sources.md` §11.2 的 URL 核对原页后直接修订，并按需同步该文件头部
`sha256` 与 `slices.manifest`（两者仅作追溯，不构成编辑约束）。

源文档《智元平台开发说明文档》与抓取素材**不在本仓内**，也不随技能分发。
