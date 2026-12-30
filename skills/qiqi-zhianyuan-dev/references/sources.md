<!-- provenance: verbatim slice of 智元平台开发说明文档.md [10741-10829] sha256:29af0b94f972 -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：§11.1 末尾的《浏览器Gql查询》来源行、§11.5「聚合查询的来源与校正记录」。新增段不属上述源文档行区间。 -->

# 文档目录与来源、证据溯源（§11）

> **原始出处**：`智元平台开发说明文档.md` 第 10741–10829 行（全文共 10829 行）。
> **内容取自上述来源，已作脱敏改写**（客户名称、租户 ID、租户实测的自定义字段/脚本名与记录 ID 均替换为占位或通用名；契约与证据等级未改）。引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 11. 文档目录与来源

### 11.1 在线文档来源

| 文档 | URL | 本文件章节 |
| --- | --- | --- |
| 前端脚本概述 | `http://front.openapi.77hub.com/client/docs/summary/intro` | §5.1 |
| 快速入门 | `http://front.openapi.77hub.com/client/docs/summary/started` | §5.2 |
| Form API 说明 | `http://front.openapi.77hub.com/client/docs/Form API/intro` | §5 |
| List API 说明 | `http://front.openapi.77hub.com/client/docs/List API/intro` | §6 |
| VPage API 说明 | `http://front.openapi.77hub.com/client/docs/VPage API/intro` | §9 |
| Global API | `http://front.openapi.77hub.com/client/docs/summary/Global API/qiqi.dayjs` | §7 |
| 后端 JSF 函数开发说明 | `https://openapi.77hub.com/doc-v2/docs/jsf-dev` | §8 |
| Backend SDK | `https://openapi.77hub.com/doc-v2/docs/jsf/backend-sdk` | §8.6 |
| qiqi.http | `https://openapi.77hub.com/doc-v2/docs/jsf/http` | §8.7 |
| qiqi.util（后端） | `https://openapi.77hub.com/doc-v2/docs/jsf/util` | §8.7 |
| qiqi.dayjs 与 qiqi.math（后端） | `https://openapi.77hub.com/doc-v2/docs/jsf/date-math` | §8.7 |
| 更新日志 | `http://front.openapi.77hub.com/client/docs/summary/change-log` | — |
| **后端脚本 `import` 导入引用**（**客开内部**飞书文档） | `https://my.feishu.cn/wiki/YmJHwNbEwisJt2kjIVUcG7uZnSh` | §2.11.1 / §8.5.1 / §8.9·7.4 |
| **浏览器Gql查询**（**客开内部**飞书文档，含 `AggregateQueryList` 分组语法） | `https://my.feishu.cn/wiki/wikcnoFmM8e9wsqmDQJkMTZHxKc` | §8.6.1 |

> 📌 **关于该飞书 wiki 链接**：标题为**《后端脚本import引用（11月班车上线）》**，2025-11-04 修订，属**企企客开内部文档**（该 wiki 空间为「企企智元平台案例」）。**需飞书登录**，自动化抓取会被重定向到 `accounts.feishu.cn` 登录页；本文档的相关内容依据**用户提供的该文档截图**录入。
>
> ⚠️ **重要认知**：**企企官方在线文档并非记载了全部功能**。部分能力只在客开人员内部文档中说明（本 `import` 引用即为一例；另有若干未声明的 `restapi` 同属此类，后续补充）。因此判断「某能力是否存在」时，**不能仅以在线文档检索无结果为否**。

**抓取范围**：前端文档站 **124** 个页面 + 后端 OpenAPI 文档站 **36** 个页面，共 **160** 个页面。

### 11.2 知识库来源（产品侧）

| 内容 | 位置 |
| --- | --- |
| 智元平台、外部集成与企企CLI（基线） | `[PL-000] 平台与公共 · 模块导览` |
| 智元平台（低代码扩展）迭代新增能力 | `[PL-205]`～`[PL-304]`（迭代新增条目） |
| 智元 AI PaaS / AI 应用助手 / AI 录单 / 单据预审 | `[CHG-2025-08] 2025-08 期变更`、`[PL-218]`～`[PL-234]` |
| 智元平台迭代变更记录 | `[CHG-OVERVIEW]` 及各期次页 |
| 下线与不兼容变更 | `[CHG-DEPRECATED]` |
| 一键搬家迁移限制 | `[PL-112] 一键搬家` |

**时效**：迭代内容截至 **2026-09-14**。基线（帮助文档 00–07）与迭代说明（08–11）冲突时，**取发布日期较晚者**。

### 11.3 中间产物

抽取期的中间产物（原始页面 HTML、纯文本抽取、四份 API 分册草稿）**不随本仓分发** —— 它们只是把在线文档搬进本技能的过程文件。需要核对原文时，直接查 §11.2 表中的在线文档 URL。

### 11.4 客开内部文档与租户实测来源（本次补充）

§2.11.1、§8.5.1、§8.9 的 7.4 节的内容有**三类来源**：

| 来源 | 性质 | 提供的内容 |
| --- | --- | --- |
| **客开内部飞书文档**《后端脚本import引用（11月班车上线）》（2025-11-04 修订） | 官方客开口径 | 语法 `@backend/脚本名称`、`const result = xxx();`、**行末必须加分号**、适用场景（预算控制查预算数/执行数） |
| **2026-10-10 历史 `qiqi` CLI 只读查询（租户 A）** | 租户运行时事实（**编辑器态**） | 真实脚本正文与挂载配置 |
| **脚本编辑器「调试」运行态（测试租户 `TestJsfD`）** | 租户运行时事实（**编译态**） | 编译产物原文：单 `params` 注入、`@backend` 按名内联、多条 import 生效、`TestJsfA/B/C` 三种写法的编译结果、`unapprove` 的存在 |

**租户 A 证据（2026-10-10，tenant `<TENANT_ID>`）**：

| 证据 | 查询对象 | 结论 |
| --- | --- | --- |
| 脚本定义与正文 | `JsfDefinition`（共 49 条） | 其中 `ReimburseSubjectSync`、`CorporateReimburseSubjectSync` 的 `content` 正文含 `import subjectSyncFunc from '@backend/SubjectSync'`；被引用的 `SubjectSync` 的 `content` 以 `return async function syncSubjectMapping(...)` 开头。**三者 `content` 中分号计数均为 0**（与飞书文档「行末必须加分号」的要求存在反差，详见 §8.5.1） |
| 场景枚举 | `JsfDefinition.jsfScenarioTypeId` | 4 个取值：`workflow`（工作流触发）/ `schedule`（定时调度）/ `frontend`（前端调用）/ `preDo`（预审规则） |
| 类型枚举 | `JsfDefinition.jsfTypeId` | 2 个取值：`front`（前端函数）/ `backend`（后端函数） |
| 挂载注册 | `JsfProcessRegister`（共 38 条） | `ReimburseSubjectSync` → 业务对象 `Reimburse`、触发时机 `ProcVarInjectTime.AS`（提交后）、出错处理 `JsfErrorHandling.rollback`；`CorporateReimburseSubjectSync` → `CorporateReimburse`，其余相同 |
| 发布状态 | `JsfDefinition.isRelease` | 上述三个脚本均为 `true`（已发布） |

**测试租户证据（脚本编辑器调试态，`TestJsfD`）**：

| 证据 | 观察点 | 结论 |
| --- | --- | --- |
| 编辑态源码 | 第 1–3 行 | **连续三条** `import … from '@backend/TestJsfA/B/C'`，证明**可一次 import 多个**且**别名可自取** |
| **被引用脚本源内容**（用户提供） | `TestJsfA` / `TestJsfB` / `TestJsfC` | 分别为 `return 222` / `function calc (i) { return i++ }` / `return function calc(i) { return i++ }` —— **构成「值 / 无 return / 函数」三种形态的对照** |
| 编译产物 | 包装函数 | `return async function makeBackGeneratFun(params)` —— 平台以**单个 `params` 对象**注入上下文与 SDK（与官方模板签名不同，§14.2） |
| 编译产物 | 内联结果 | `testJsfA` = `function(){"use strict"; return 222}`；`testJsfB` = `function(){"use strict"; function calc (i) { return i++ }}`（**声明保留但无 `return`**）；`testJsfC` = `function calc(i) { return i++ }` —— `@backend/X` 是**编译期按名内联**，非运行时模块加载；**「有 `return` 才可用」** |
| 编译产物 | 解构列表 | 含 **`unapprove`**，而官方仅文档化 9 个 Backend SDK 函数 → **未声明的第 10 个函数**（§14.4、§10.2 B18） |
| 编译产物 | `return 222` 无分号 | **仍通过编译** → ASI 生效，「行末必须加分号」的确切触发条件仍未解释（§10.2 B19） |
| **被引用脚本源内容**（用户提供） | `TestJsfA`/`B`/`C` 三份源码 | **`return 222` ✅、`function calc(i){...}`（无 return）❌、`return function calc(i){...}` ✅** —— 确立「**有 `return` 才可用**」的边界（§8.5.1 对照表） |

> ⚠️ **边界**：**租户 A 部分**是**单一租户、单一时点**的事实，**不能**推断其他租户是否同样支持 `@backend/`。迁移到新租户时应在该租户先做最小验证（见 §8.5.1 落地建议）。
> ⚠️ **跨租户对照的口径修正**：本次对**租户 B**（62 条 JSF）、**租户 C**（68 条）的只读查询中**未出现** `import` 公共后端脚本的写法；但**测试租户虽同样未在已发布脚本中使用**，其**调试态**已证明该写法**在此租户可用**（`TestJsfD` 三条 import 全部编译成功）。
> 📌 **「其它租户没这么写」≠「其它租户不支持」**：该能力自 **2025-11** 班车上线，存量租户未使用属正常。判断是否可用应以**目标租户实测**为准。

### 11.5 聚合查询（§8.6.1）的来源与校正记录

| 来源 | 性质 | 提供的内容 |
| --- | --- | --- |
| **客开内部飞书文档《浏览器Gql查询》**（2026-10-20 修订，`node_token` `wikcnoFmM8e9wsqmDQJkMTZHxKc`，所在 wiki 空间「企企智元平台案例」） | 官方客开口径（🔒） | `AggregateQueryList` 根字段、`aggr(expr, isGroup)` 分组写法、级联分组 `a.b.c`、`Entities` / `LayerEntityFields` / `bindVars` 等用法 |
| **2026-11-18 租户 B 只读实测**（`graphql` 直连，集群 `<集群域名>`） | 租户运行时事实（📌） | `havingStr` 的存在与基本运算符、**不传 `maxResult` 返回全部分组**（实测 97790 组）、`firstResult` 分页、`isGroup` 缺省的两种报错形态、分组键 NULL 单独成组、`isDeleted` 口径、`count(distinct)`、别名不支持中文、BigDecimal 零值 `0E-8`、`entity not found` / `invalid field` 报错形态 |
| **2026-11-18 历史 `qiqi query list` / CSV 全量对照** | 租户运行时事实（📌） | 元组 `(a,b) in (select ...)` 遇 NULL 静默漏行（194 → 加 `coalesce` 后 196 行），与子查询被注入 `is_deleted = false` 的行为 |

**对该源文档的三处校正**（§8.6.1 已按实测改写）：

| # | 原文 | 问题 | 处理 |
| --- | --- | --- | --- |
| 1 | 「Gql查询排序sorts使用」示例把 `sorts` 写进了 `criteriaStr` 字符串内部 | 原样执行报 `Invalid Syntax`（📌 实测） | 改为 `sorts` 作为根字段的独立参数 |
| 2 | 两个 group by 示例均不写 `maxResult` | **不写 `maxResult` 返回全部分组**（实测 97790 组一次全返），照抄会拖垮生产查询 | 单列「分页」小节并标 ⚠️ |
| 3 | 示例混用客户真实对象/字段与租户特定 ID（`jsfDefinition` 名、`AsyncTask` ID、若干 `cs*` 字段） | 换租户即失效（📌 在租户 B 实测：脚本名与任务 ID 均查不到）；且属客户资料，不宜入技能 | 示例改用系统对象（`Project` / `Voucher` / `AccountingBook`）与 `<对象名>` 占位 |

> ⚠️ **边界**：上表实测均为**单一租户、单一时点**的事实。`maxResult` 硬上限、`havingStr` 运算符全集、聚合是否走数据权限，**均未验证**（§10.2 B20）。换租户前应先按 §8.6.1 的最小样例复核一次。

**产品知识库侧重合点**：乐享 `[PL-306] 后端脚本客开实践参考（API 速查）`（entry_id `1c8585d6166f4d80a07b9b2fdad6673b`）的「graphql 与聚合」条原本只有一句「`AggregateQueryList` 聚合查询（分组汇总）」。2026-11-19 已在其后补一行指针（指向本节所列 wiki，并标注该文 `sorts` 示例有误），并在该条「来源文档」节补入该 wiki 链接；记录见 `[GOV-05]` C-040。**按一事实一落点，乐享只留指针，写法正文仍以 §8.6.1 为准。**

---

*本文档由乐享知识库「企企产品知识库」与官方在线开发文档（front.openapi.77hub.com / openapi.77hub.com）交叉整理而成。产品能力以知识库为准，API 契约以官方在线文档为准；两者冲突或文档缺失处已在 §10 明确标注。租户实测内容（§11.4）仅代表该租户在查询时点的状态。*
