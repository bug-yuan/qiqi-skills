# 使用说明：三方分工与实测路径

本文件是 `SKILL.md` 的补充说明，**不常驻**。当需要判断「这件事该查哪里」或「怎么拿到租户真实事实」时读本文件。

---

## 一、三方分工（避免两处知识打架）

智元平台脚本开发涉及三类问题，**分别由三个不同的权威源回答**。混淆它们是排查走偏的主因。

| 问题类型 | 权威源 | 载体 | 典型问法 |
| --- | --- | --- | --- |
| **API 契约**：函数名、参数、返回值、入口点、示例 | **本技能** `references/` | 《智元平台开发说明文档》§5–§9 逐字切片 | 「`formOnLoad` 的 ctx 上有哪些方法？」「`qiqi.util.sum` 怎么调？」 |
| **开发方法论**：该不该写脚本、前端还是后端、常见坑 | **本技能** `SKILL.md` | §0 铁律 + §4 决策树 + §10 风险控制 | 「这个需求要写脚本吗？」「为什么不生效？」 |
| **产品定义**：有哪些数据项类型、预置规则、某能力哪年上线 | **`qiqi-product-knowledge`**（乐享 v2） | `[PL-*]` 等条目，带 `entry_id` | 「智元平台支持哪些字段类型？」「自定义页面哪期上线？」 |
| **当前租户事实**：是否开通智元、有没有开发者角色、**某脚本实际怎么写的**、编译产物 | **`qw` CLI** 实测 | 配置定义 `qw find` / `qw read`、运行态数据 `qw data`；历史实测对象见 §2.1 + 脚本编辑器调试态 | 「这个租户支持 `@backend/` 吗？」「我的脚本编译后变成什么？」 |

### 为什么产品定义不复制进本技能

乐享 v2 是**产品定义的唯一权威源**，且其收录边界（`[GOV-01]`）明确排除单体分发件与 API 契约。把 §1–§3 的产品侧内容复制进本技能会造成**双源漂移**：产品迭代后乐享更新、技能副本过期，agent 可能读到旧值。

本技能因此只收录**乐享不收、而开发者又必须高频使用**的部分：API 契约（§5–§9）与开发方法论（§0/§4/§10）。

> `references/platform-config.md`（§1–§3）是**例外**：它保留在技能内是为了让「对象/数据项/规则 → 脚本挂载点」这条线索连续可读。**但产品定义的最终依据仍是乐享**；两者冲突时以乐享为准。

### 冲突裁决顺序

```
实测（qw CLI；历史证据为 qiqi / 编辑器调试态）
  > 客开内部文档 🔒
  > 在线文档 + 知识库（取发布日期较晚者）
```

当 §10.1 列出 A 级冲突时，**不存在「文档说 A 所以用 A」的选项** —— 必须上环境实测。

---

## 二、实测路径

文档回答不了的问题（尤其是「这个租户行为如何」），走实测。智元平台文档 §11.4 记录的既有证据就是这么拿到的。

### 2.0 `qw` 入口与工作区绑定（先做）

新写的租户事实核验统一走 `qw` CLI；**业务命令没有单条 `--profile`**，租户由项目工作区 `weave.json` 绑定：

```powershell
qw workspace status                          # 先看当前目录的租户绑定、匹配身份与 .weave/ 缓存
qw workspace init <目录> --profile <身份引用> # 仅未绑定且按团队规范初始化时执行；--profile 只属于 workspace init
qw workspace sync                            # 已绑定时刷新 .weave/ 元数据、指南与索引
qw auth list                                 # 查看本机保存的身份及绑定租户
```

- **只读核验**：配置定义与脚本正文用 `qw find` / `qw read`（例：`qw find jsf <脚本名> --format json` → `qw read jsf:<脚本名> --view detail --format json`）；运行态数据用 `qw data query list ...`；无落库验证 JSF / 视图 / 规则 / 表达式用 `qw test`。
- **配置变更**：`qw change schema` 离线查变更模型，`qw change plan` 做只读预检并生成计划，`qw change apply` 才提交；**`apply` 前必须取得用户确认**，常规排查只读。脚本的新建与发布已实测可直接走 `qw change`，见 §2.7。
- 本章的命令已按 `qw` 写法迁移；标注 2026-10 至 2026-11 的历史结论是当时 `qiqi` / 编辑器实测，保留原工具名与日期，不把它们写成已由 `qw` 复测的结论。

### 2.1 只读查询脚本定义与挂载

配置定义优先用 `qw find` / `qw read`；以下对象与字段是历史 `qiqi` 只读查询已证实可用的运行态元数据（来源：§11.4，租户 A 2026-10-10；末两行为 2026-11-26 生产租户补充）。用 `qw data query list` 前先在目标版本/租户确认该对象可查；历史结论不自动等于 `qw` 已复测：

| 对象 | 用途 | 实测已见 |
| --- | --- | --- |
| `JsfDefinition` | **后端脚本**定义与正文 | 49 条；`content` 含 `import ... from '@backend/...'` |
| `JsfDefinition.jsfScenarioTypeId` | 场景枚举 | `workflow`（工作流触发）/ `schedule`（定时调度）/ `frontend`（前端调用）/ `preDo`（预审规则） |
| `JsfDefinition.jsfTypeId` | 类型枚举 | `front`（前端函数）/ `backend`（后端函数） |
| `JsfDefinition.isRelease` | 发布状态 | `true` = 已发布 |
| `JsfProcessRegister` | 挂载注册 | 38 条；含业务对象、触发时机（如 `ProcVarInjectTime.AS` 提交后）、出错处理（如 `JsfErrorHandling.rollback`） |
| `BusinessRuleScriptlet` | **前端脚本（表单/列表）正文** | 📌 见 §2.1.1 |
| `BusinessRuleScriptlet.isRelease` | 前端脚本发布状态 | `true` = 已发布；`false` = 存了但**不生效** |

**排查用法**：脚本"不生效"时，先查 `isRelease` 是否为 `true`，再查 `JsfProcessRegister` 挂载是否存在、触发时机是否正确 —— 这比翻文档快且确定。

#### 2.1.1 前端脚本存在 `BusinessRuleScriptlet`（程序段定义）📌

> **2026-11-26 生产租户实测。** 这条是「前端脚本到底存在哪张表」的答案 —— 不知道会逐个猜表名，白烧几十次调用。

**先纠正一个高频误判**：`JsfDefinition` 只有**后端**脚本。若某租户里 `JsfDefinition` 全为 `jsfTypeId=JsfType.backend`，**不代表「没有前端脚本」**，前端脚本在另一张表。

| 项 | 值 |
| --- | --- |
| 承载对象 | `BusinessRuleScriptlet`（界面名「程序段定义」） |
| 正文 | `bodyContent`（与 `JsfDefinition.content` 不同名字段） |
| 归属对象 | `objectType`（可直接 `--where objectType eq <ObjectType>` 过滤） |
| 发布状态 | `isRelease` |
| 加载时机 | `injectionTimeId`，实测值为枚举全名 `ScriptInjectionTime.addOrEdit`（新增或编辑）；另有查看态等取值 |
| 规则类型 | `typeId`，前端脚本为 `RuleType.scriptlet` |
| 作用域/层次 | `scopeId` 实测 `RuleScope.allForms`；`layerId` 实测 `RuleLayer.entity`（表单） |
| 是否客开自带 | `isSystem`、`isInitData` —— **两者皆 `false` = 租户客开写入，不是插件预置数据**（判断「能不能直接改」用这一组） |

```powershell
# ① 列某对象的前端脚本（先看清单与发布状态，不要先拉正文）
qw data query list BusinessRuleScriptlet `
  --fields id,name,isRelease,injectionTimeId,scopeId,layerId `
  --where objectType eq <ObjectType> --format json

# ② 取正文（bodyContent 通常上千字符，必然落 large-output 文件，按返回的 path 读）
qw data query list BusinessRuleScriptlet `
  --fields id,name,bodyContent --where objectType eq <ObjectType> --format json
```

- 若输出是 `77hub.large-output` 信封，`path` 指向完整 JSON，`rows[].bodyContent` 即脚本源码（输出形状以本机 `qw` 实际为准）。
- `name` 是脚本在界面上显示的名字（中文，如「获得选项可用值」），**不是**函数名。
- 一次 `--where objectType eq <对象>` 就能把该对象全部前端脚本 + 发布状态拿到，**不要按表名逐个试**（`Script`/`FeScript`/`ClientApiScript`/`JavascriptDefinition`/`UiScript`/`ScriptDefinition` 均为空）。

### 2.2 脚本编辑器「调试」态（权重最高的证据）

在脚本编辑器点「调试」运行，**可直接看到平台编译产物**。这能回答源码看不出的问题：

- 后端脚本被包装为 `return async function makeBackGeneratFun(params)` —— **以单个 `params` 对象注入**上下文与 SDK，与官方模板签名（`function ${funcName}(userContext, objectType, objectId, variables)`）**不同**。
- `import x from '@backend/X'` 是**编译期按名内联**（`@backend` 内容被搬进引用方函数体），**不是运行时模块加载**。
- 解构列表中出现 `unapprove` —— **官方 Backend SDK 只文档化 9 个函数，不含它**。签名/参数/返回值/语义全部未知，**不得按名称臆测为「弃审」**。
- 无分号的 `return 222` **仍通过编译**（ASI 生效）→ 「行末必须加分号」的**确切触发条件未明**；稳妥做法是一律加分号。

### 2.3 被引用脚本的「有 `return` 才可用」边界（三种形态对照）

实测（测试租户 `TestJsfA/B/C`）：

| 被引用脚本源内容 | 编译后内联形态 | 引用方调用结果 |
| --- | --- | --- |
| `return 222` | `const a = function() { "use strict"; return 222 };` | `a()` → `222` ✅ |
| `function calc (i) { return i++ }`（**无 `return`**） | `const b = function() { "use strict"; function calc (i) { return i++ } };` ⚠️ 声明原样保留，但外层**没有 `return`** | `b()` → `undefined` ❌（编译/发布**静默通过**） |
| `return function calc(i) { return i++ }` | `const c = function calc(i) { return i++ };` | `c(5)` → `5` ✅（别名**即**该函数） |

> ⚠️ **失效原因不是「产物被清空」**：实测中 `function calc (i) { return i++ }` **原样保留在产物里**，只是没有被 `return` 出去。这是最难排查的一类问题 —— 编译能过、发布能过、运行时静默不生效。

### 2.4 一手原始文档

抓取期的原始页面 HTML（前端文档站 + 后端 OpenAPI）与纯文本抽取件**不随本仓分发**。当 §10.1 的 A 级冲突需要核对**原文**时，按 `references/sources.md` §11.2 的在线文档 URL 直接查原页，比在切片里推断可靠。

---

### 2.5 自定义项的「两个名字」与 `JsonObject`（图片）字段 📌

写任何涉及自定义项的后端脚本前读本节。这两条都是**字段清单类接口的盲区**，不知道就会漏字段、写错键名。

#### 2.5.1 每个自定义项有两个可用名字，读写都认

| 名字 | 取自 `ObjectField` 的 | 形态 | 示例 |
| --- | --- | --- | --- |
| `name`（长名） | `name` | 前缀 + 记录段 + 平台后缀 | `csFieldA<记录段>`、`csFieldB<记录段>` |
| `apiName`（短别名） | `apiName` | 人工起的前缀 | `csFieldA`、`csFieldB` |

**graphql 查询、级联查询（`a.b.c`）、`update` 更新，两种名字都可用，可混用，且 graphql 返回键跟随请求名（不归一）。** 证据（2026-11-04 实测）：

| 通道 | 请求 `csFieldC` | 请求 `csFieldC<记录段>` | 结论 |
| --- | --- | --- | --- |
| **graphql（直连只读接口）** | 返回键 `csFieldC` ✅ | 返回键 `csFieldC<记录段>` ✅ | **不归一，请求什么返回什么** |
| **历史 `qiqi` CLI `query list --fields`（2026-11-04）** | 请求成功，但 rows 里是长名键 | 返回长名键 | **当时 CLI 解析层归一并成长名；`qw` 是否复现须重测** |

graphql 侧逐条验证过（2026-11-04，租户 D）：标量、枚举（`Gender.female`）、引用（`csRefField{ id name }` 级联）、`JsonObject` 图片（`{ images:[…], masterIndex }`）**四类字段、长短名各查一次，返回键均与请求名一致**。

| 已发布脚本 | 读（graphql） | 写（`update`） | 结果 |
| --- | --- | --- | --- |
| `脚本A` | 全用**短别名**（`csFieldD`、`csFieldE`…） | 同一批字段全用**长名**（`csFieldD<记录段>`…） | 已发布，49 次调用 |
| `脚本B` | — | 直接用**短别名** `{ id: …, csFieldB: curId }` | 已发布，最近 4 次调用**全部 `success`** |
| `脚本C` | — | 短别名 `{ id: …, csSubTableItems: […] }` | 已发布，2525 次调用 |

> 因此**不要断言「只能用长名」或「只能用短别名」**。两种写法都合法，**推荐统一用短别名**（可读性好、与 `apiName` 一致）；`update` 用短别名有 `脚本B`/`脚本C` 两个已发布脚本的成功先例。
>
> ⚠️ **历史实测的坑在 `qiqi` CLI 解析层，不在 graphql（2026-11-04）**：`qiqi query list --fields '["csFieldC"]'` 请求成功，但 **rows 里的键是长名** `csFieldC<记录段>`，没有 `csFieldC`；当时按短名取会**静默拿到 `undefined`**。迁移后用 `qw data query list` 核对前，先打印实际返回键名；不要在未复测时把该行为当成 `qw` 结论。
>
> - **写后端/前端脚本时不必加双名兜底**：脚本里的 `graphql()` 走的就是不归一的那一层。加一层 `readField(row, 短名, 长名)` 只是零成本防御，不是必需。
> - **用 `qw` 取数或核对时**先确认实际返回键名，别照抄请求名去取值；若目标版本仍归一成长名，就按长名取。
>
> 📌 实测补充（2026-11-04，租户 D）：`apiName` 以 `cs` 开头的字段共 3891 条，`isCustomizedField` **全部为 `true`**（非自定义 0 条）→ 本租户内「`cs` 开头的 `apiName` ＝ 自定义项短别名」成立。**不构成产品保证**，换租户仍以 `ObjectField` 为准，不要靠前缀推断。

**怎么自己复核这条结论**（推荐，几分钟）：用 `qiqi-graphql` 技能直连只读接口，对同一字段用长短名各查一次，比对返回键：

```powershell
$q = '{ PublicContact(firstResult:0, maxResult:2){ id csFieldC csFieldC<记录段> } }'
$body = @{ query = $q } | ConvertTo-Json -Compress
Invoke-WebRequest -Uri 'http://<集群域名>/graphql' -Method Post -ContentType 'application/json' `
  -Headers @{ 'Tenant-Id' = '<TID>' } -Body ([System.Text.Encoding]::UTF8.GetBytes($body)) -UseBasicParsing
```

返回里会同时出现 `csFieldC` 与 `csFieldC<记录段>` 两个键，**各自带值、互不归一** —— 这就是 graphql 层的定论。

#### 2.5.2 `JsonObject`（图片）字段不在任何字段清单里

**历史现象（`qiqi`，2026-11-04 实测）**：`describe fields <ObjectType>` 与 `query list --fields` 都**不返回** `type=JsonObject` 的字段。只查前者写脚本 → 直接漏字段，且**没有任何报错**。改用 `qw` 后，`qw data describe fields` 是否已补齐这类字段仍需按目标版本/对象实测；完整配置字段以 `qw find` / `qw read field:<ObjectType>/*` 为准。

**历史案例（`qiqi` 实测，2026-11-04，租户 D）**：某单据的「图片甲」「图片乙」两个图片字段，在 `describe fields` 返回的 119 个字段里**完全不存在**；同样也不在 `query list` 清单里。只有查元数据表才看得到：

```powershell
qw data query list ObjectField `
  --fields name,apiName,title,type,bizType,isEditable `
  --where objectType eq <ObjectType> --format json
# 只筛图片：再加 --where bizType eq img（配置定义优先 qw read field:<ObjectType>/*）
```

结果：`name=csFieldA<记录段>`、**`apiName=csFieldA`**、`type=JsonObject`、`bizType=img`。

**写码口径**：

1. **整块透传，不拆解**。`JsonObject` 的写入值结构**官方零记载**（🕳️；文档只在前端 `FieldType` 表出现 `Image` 组件，后端 `update` 怎么传图片值没有说明）→ 按「从来源读出什么就写什么」处理，不依赖结构定义。
2. **实测结构**（2026-11-04，租户 D，图片字段读出值为）：
   ```json
   { "images": [ { "key": "<租户>/2026/11/<uuid>.png", "name": "屏幕截图….png", "size": 38110,
                   "ordinal": 0, "storage": "StorageLocation.s3", "extension": "png",
                   "uploadTime": 1793760104474, "uploadUserId": "…" } ],
     "masterIndex": 0 }
   ```
   → 多点上传是 `images[]` + `masterIndex` 指向主图；**写入时整块回传即可**，无需构造 key（key 由上传接口产生）。
3. **判空三形态**：`null`、空对象 `{}`、空数组 `[]` 都算空，缺一不可（否则 `{}.id` 取值会抛错或误判非空）。
4. **比对按 JSON 串**，不要取 `id` 比较——同一张图只改了尺寸/顺序，取 `id` 会被误判为「无变化」。
5. **键名与其它字段同口径**：查询、写入都用短别名即可（graphql 不归一）；若某字段报「字段不存在」，换另一种名字重试。
6. **该字段类型的存在性也要查元数据表**：同一次 `ObjectField` 查询里 `bizType` 为 `img` 即图片；`type` 为 `JsonObject` 还可能覆盖其它 JSON 类字段，**不要一律当图片**。

#### 2.5.3 一句话自查

> **写完脚本，把 `FIELD_MAP` 里的每个字段名回查一次 `ObjectField` 元数据表** —— 能确认三件事：字段存在、`name`/`apiName` 对得上、有没有因类型特殊（如 `JsonObject`）而被字段清单接口漏掉。

---

### 2.6 `qw data query list --where` 的写法（📌 引号/空格规则来自历史 `qiqi` 实测）

`qw 0.1.4 --help` 把 `--where` 定义为可重复的参数组 `--where <field> <operator> [values...]`。下表与报错信息来自 **2026-11-26 历史 `qiqi query list` 实测**，迁移后用于理解同类参数组；**首次在 `qw` 上使用含空格/特殊值或复杂组合前，先做一条最小查询验证**。

**`--where` 吃三个独立参数：字段 / 运算符 / 值。** 关键是**不要给整段条件加引号**（加引号会把三段压成一个 token）；**只给「值」加引号是合法的**（值含空格时必须这么做）。

| 写法 | 结果 |
| --- | --- |
| `--where objectType eq <ObjectType>` | ✅ |
| `--where name contains 请假` | ✅ 中文值裸写即可 |
| `--where name eq 请假单` | ✅ |
| `--where name eq "New Showcode \| 新增项目编号"` | ✅ **值含空格时用引号包住值本身**（PowerShell 里仍是一个参数） |
| `--where "objectType eq '<ObjectType>'"` | ❌ `must contain between 2 and 102 tokens`（整串被当成 **1 个** token） |
| `--where "name eq 'NewLeaveCalculation'"` | ❌ 同上 |
| `--where name eq "'请假单'"` | ❌ 值里带引号 → `QUERY_EXECUTION_FAILED`（引号被当作值的一部分） |
| `--where name eq New Showcode \| 新增项目编号`（值裸写且含空格） | ❌ `操作符 eq 需要 1 个值`（空格把值拆成多个 token） |

- **一句话记法**：`--where` 后面**不整体加引号**；**只有值本身需要**（含空格/特殊字符）时才用引号包住值。
- 需要 OR / NOT / 嵌套 / 跨字段组合 → 改用 `--input <path|->` 传结构化 JSON（`qw data query list --help` 的输入根字段为 `fields` / `where` / `orderBy` / `includes` / `offset` / `limit`；下表 JSON 形状为历史 `qiqi` 示例，迁移后先 `--dry-run` 或最小查询核对 `qw` 的 `where` 结构）：

  ```powershell
  '{"fields":["id","name"],"where":{"name":{"contains":"请假"}},"limit":5}' |
    Out-File -Encoding utf8 "$env:TEMP\q.json"
  qw data query list <ObjectType> --input "$env:TEMP\q.json" --format json
  ```

- `--input` 不得与逐项查询参数混用，`<ObjectType>` 仍是位置参数（以 `qw data query list --help` 为准）。
- 字段不存在时，历史 `qiqi` 会报 `QUERY_DSL_FIELD_UNAVAILABLE`（`path` 指出第几个字段）；`qw` 的报错以实际版本为准。关系字段（`a.b.title`）多数不可查 → 先用 `qw data describe fields`、`qw read field:<ObjectType>/*` 或 GraphQL `ObjectField` 确认字段名再过滤。

### 2.7 用 `qw` 直接新建并发布脚本（📌 2026-12-23～28 实测）

**结论：`qw change` 可以直接把脚本新建并发布到租户，不需要再去 Web 端点「发布」。** `qw 0.1.5` 在测试租户实测通过；发布用变更包里的 `lifecycle: PUBLISH`，`qw change plan` 会显示 `[PUBLISH]`，`qw change apply` 后的自动核验为「已发布生效」/「已发布并绑定生效」。

| 脚本类型 | 已实测的变更写法 | 实测结果 |
| --- | --- | --- |
| 后端 JSF（公共） | `op: script.upsert`、`kind: JSF`、`lifecycle: PUBLISH`，**省略 `objectTypes`** | `released: true`；`qw test jsf:<脚本名>` 实际调用返回正确结果；`qw 0.1.5` 会在 Web「公共后端脚本」列表可见 |
| 后端 JSF（对象级） | 同上，写 `objectTypes: ["<ObjectType>"]`；流程触发可用 `scenarioType: JsfScenarioType.workflow`、`frontEndCallable: false` | `released: true`；写入对应的 `JsfDefinitionObjectType(objectType="<ObjectType>")`；Web 对象「后端脚本」列表可见 |
| 前端表单脚本 | `kind: FORM_SCRIPT`、`owner: <ObjectType>`、`lifecycle: PUBLISH`、`injectionTime: ScriptInjectionTime.addOrEdit`、`scope: RuleScope.allForms` | 自动核验「前端脚本已发布并绑定生效」；Web 对象「前端脚本 → 表单」列表可见 |
| 前端列表脚本 | 共用 `script.upsert`，本次**未实测** | 不写成已支持；以 `qw change schema script.upsert:LIST_SCRIPT --example` 与目标租户 `plan` 为准 |

#### 最小变更包（公共后端 JSF）

```text
changes/<变更包>/
├─ changeset.yaml
└─ scripts/
   └─ MyBackendScript.js
```

```yaml
summary: 新建并发布公共 JSF 示例
operations:
  - op: script.upsert
    kind: JSF
    name: MyBackendScript
    title: 示例公共后端脚本
    description: 仅用于说明 qw 直接发布脚本的最小变更包
    lifecycle: PUBLISH
    scenarioType: JsfScenarioType.frontend
    frontEndCallable: true
    ordinal: 0
    sourceFile: ./scripts/MyBackendScript.js
```

```js
return async function MyBackendScript(input) {
  return { ok: true, echo: input === undefined ? null : input };
};
```

- 对象级 JSF：在上面的操作中追加 `objectTypes: ["<ObjectType>"]`；若为工作流触发，改 `scenarioType: JsfScenarioType.workflow`、`frontEndCallable: false`。
- 表单脚本使用单独的操作，已实测字段为：`op: script.upsert`、`kind: FORM_SCRIPT`、`owner: <ObjectType>`、`name`、`title`、`lifecycle: PUBLISH`、`injectionTime: ScriptInjectionTime.addOrEdit`、`scope: RuleScope.allForms`、`sourceFile`。以 `qw change schema script.upsert:FORM_SCRIPT --example` 核对当前版本完整必填项。
- **源码必须以 `return async function ...` 开头**。实测把 `//` 注释写在 `return` 之前时，`qw test` 会把文件求值成 `[function]` 而不执行；把注释放进函数体内即可。
- `qw 0.1.5` 预检会对含数字等不符合 Web 函数名规则的 JSF 名称给 `JSF_NAME_WEB_INCOMPATIBLE` 警告；实测用纯英文字母命名后 `diagnostics: []`。新建 JSF 统一用纯英文字母名称。

#### 操作与验证顺序

```powershell
qw --version
qw workspace status

# 1) 本地无落库沙盒自测（args-file 可选；按脚本实际入参准备 JSON）
qw test ./changes/<变更包>/scripts/MyBackendScript.js --scenario frontend --args-file <args.json> --format json

# 2) 只读预检：要求 valid: true，actionSummary 含 [PUBLISH]，核对 diagnostics
qw change plan ./changes/<变更包> --format json

# 3) 向用户展示计划并取得明确确认后，才正式提交（真实写租户配置）
qw change apply ./changes/<变更包> --format json

# 4) 回读与线上调用验收
qw read jsf:<脚本名> --view summary --format json
qw test jsf:<脚本名> --args-file <args.json> --format json
```

- **更新已有脚本**：先 `qw read jsf:<脚本名> --view editable --out changes/<变更包>` 拉回当前 YAML 与源码，或 `qw change extract jsf:<脚本名> --out changes/<变更包>`；改完仍走 `plan` → 确认 → `apply`。不要凭旧导出直接覆盖。
- **公共 JSF 的版本差异**：`qw 0.1.4` 新建公共 JSF 会漏写 `JsfDefinitionObjectType(objectType="")`，脚本虽已发布可调用但不在 Web「公共后端脚本」列表显示；`qw 0.1.5` 修复了**新写入路径**，省略 `objectTypes` 即可正确写入并可见。`0.1.5` 不会回填旧版本创建的历史记录，旧脚本需重新创建或由平台补数据。公共 JSF 交付前确认 `qw --version` 为 `0.1.5` 或更高。
- **写入边界**：`qw change apply` 会真实写租户，`apply` 前必须取得用户确认；测试脚本验证后及时通过 Web 删除或停用清理，不要把测试记录留在生产。脚本的变更算子为 `script.upsert`（未提供 `script.delete`）。

---

## 三、本技能的已知限制

1. **内容时效**：切片来自源文档，源文档的在线文档抓取时点为 **2026-10-10 前后**；产品侧内容覆盖至 2026-09-14。若某 API 在更晚版本变更，本技能不会反映。
2. **§10.2 B 级缺口无法通过本技能消除**：这些是官方文档本身未说明的内容（如 `where.criteria` 结构被截断、`RowNode.editFlag` 枚举不全）。**禁止臆造**，只能实测或向客开确认。
3. **`unapprove` 仍是空白**：语义未知（§10.2 B18）。**未声明的 `restapi` 已补录**：乐享 `[PL-311]` 自 2026-11-04 起收录端点与 `appName`，此后持续增补（另有 `task/ForceDeleteTask`、`ResourcePlan`、`Currency/rates`、`ProjectTask start`/`finish` 等本技能未展开的端点）。**条数与清单以 `[PL-311]` 当前页为准，本文件不写死**；本技能只保留请求载荷与自查顺序（`references/restapi-endpoints.md`）。
4. **示例代码本身可能有错**：§10.3 C4 记录了多处示例自身语法错误（缺逗号、未声明变量、`wdith` 拼写、非法枚举值等）。复制示例前先按 §A 级冲突核对。
5. **聚合查询（group by）只有租户实测口径**：`AggregateQueryList` / `havingStr` / `isGroup` 官方零记载（§10.2 B20），§8.6.1 的内容来自客开内部 wiki 校正 + 单一租户实测（2026-11-18）。**`maxResult` 硬上限、`havingStr` 运算符全集、聚合是否走数据权限未验证**；换租户前先按 §8.6.1 的最小样例复核。
6. **直接发布路径的实测范围**：§2.7 的结论来自 `qw 0.1.5` 测试租户（2026-12-23～28），已验证公共/对象级 JSF 与前端表单脚本；**列表脚本、VPage 脚本、工作流挂载注册等未逐一实测**。`qw` 能力随版本演进，操作前以 `qw --version`、`qw change schema` 和目标租户 `plan` 为准。

---

## 四、维护

`references/` 下 10 份文件都是**仓内静态文件，可直接编辑** —— 本仓不含任何生成器或校验脚本，安装方也不需要构建。

- 发现内容过期或与在线文档不符：按 `references/sources.md` §11.2 核对原页后**直接改对应切片**，改完按需更新该文件头部 `sha256` 与 `slices.manifest` 的记录。
- 各切片原本对应的《智元平台开发说明文档》行区间见 `slices.manifest`，仅供追溯来源，不构成编辑约束。
- 源文档与抓取素材**不在本仓内**，也不会随技能分发。
