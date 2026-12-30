# qiqi-skills

企企 Agent 技能仓：面向公司不同角色（售前、实施、客服、客户成功、客开）的 Agent Skill 集合。

目前收录四个技能：**产品怎么定义**查 `qiqi-product-knowledge`（知识库检索路由，全员适用），
**某个租户的实际数据是什么**查 `qiqi-graphql`（77hub GraphQL 只读取数，按需单装）；
交付类技能 `qiqi-delivery-docs`（需求文档 / 解决方案的生成与校验）与智元平台开发技能
`qiqi-zhianyuan-dev`（Form / List / VPage / JSF 脚本开发与排查）面向交付与客开按需安装。

> 本仓旧名 `qiqi-product-knowledge-skills`，改名后 GitHub 会自动 301 重定向到 `qiqi-skills`，旧链接可继续用。

## 仓与技能的分工

本仓只是一处，运行时 CLI 与旧技能来源在别处，装之前先看清楚该找谁：

| 来源 | 地址 | 放什么 | 谁用 |
| --- | --- | --- | --- |
| **本仓 `qiqi-skills`** | `bug-yuan/qiqi-skills`（公开） | 产品知识检索、GraphQL 取数、交付文档生成与校验、智元平台脚本开发与排查 | 按下表按需安装 |
| **`qw` CLI** | npm `@77hub/weave`（外部命令，不在本仓） | 运行态数据验收（`qw data`）、配置读取与变更交付（`qw find` / `read` / `test` / `change` 等） | 需要按工作区绑定租户取数、核验或改配置的人 |
| `cli-skills` | gitee `qiqihub/cli-skills` | `qiqi-cli`、`qiqi-business-foundations`、`qiqi-cli-installation` | 仍需旧 `qiqi` 兼容场景的人；本仓技能的运行时主入口已改为 `qw` |

> 原 `qiqi-dev-skills` 客开仓的 `qiqi-delivery-docs`、`qiqi-zhianyuan-dev` 已并入本仓，不再从旧仓单独安装。
> 那三个 `qiqi-*` 命令类技能**不在本仓**，不要在本仓里找，也不要用本仓的安装命令装。技能正文中保留的 `qiqi` CLI 字样仅用于历史实测溯源；运行时取数与配置核验走 `qw`，`qiqi-business-foundations` 仍作业务语义参考。

## 仓内四个技能

| 技能 | 回答什么问题 | 依赖 | 是否建议默认装 |
| --- | --- | --- | --- |
| `qiqi-product-knowledge` | 「产品**怎么定义**」——功能、单据、字段、枚举、业务规则、预算与报表口径、审批流、权限、模块归属、某版本新增/变更/下线、**能不能做**；以及「实施**怎么落地**」——实施顺序与前置依赖、期初录入、两种做法选哪个、行业内业务链怎么串、别人怎么落地的案例 | 乐享（`lexiang`）MCP | ✅ 建议所有人都装 |
| `qiqi-graphql` | 「**某租户实际数据是什么**」——跨用户名/组织/对象自由查询、排查数据、验证字段值、取自定义对象 | 公司 VPN + 自填 `env.local.json` | ⚠️ 只在确实需要直接取数时装 |
| `qiqi-delivery-docs` | 「**交付两份文档怎么生成与校验**」——需求文档 / 解决方案的编排顺序、编号承接、覆盖状态、流程与需求对齐，只产本地 `.md` | 模板内置于技能；产品定义走 `qiqi-product-knowledge`、API 契约走 `qiqi-zhianyuan-dev`、租户事实走 `qw` CLI 实测 | ⚠️ 交付文档编写者按需装 |
| `qiqi-zhianyuan-dev` | 「**智元平台脚本怎么写、为什么不生效**」——Form / List / VPage / `qiqi.builder` 前端脚本与 JSF 后端脚本、挂载点与入口点、A 级文档冲突、常见陷阱、聚合/分组查询 | 官方文档切片内置于技能；产品定义走 `qiqi-product-knowledge`、租户事实走 `qw` CLI 实测、`restapi` 端点以乐享 `[PL-311]` 为准 | ⚠️ 客开 / 智元平台开发者按需装 |

## 安装

需要 Node.js 22.20+ 与 `npx`。

### 推荐：把这段话发给你的 AI 工具

复制整段，粘给任意有 shell 权限的 AI 工具（Claude Code、Codex、Cursor、OpenCode…）：

```text
请帮我安装企企 Agent 通用技能（注意两条命令都必须带 -s，且不要省略 -a universal）：

第 1 条（产品知识库检索，都要装）：
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-product-knowledge -y

第 2 条（GraphQL 直接取数，按需装）：
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-graphql -y

第 3 条（交付文档生成与校验，交付/客开按需装）：
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-delivery-docs -y

第 4 条（智元平台脚本开发与排查，客开按需装）：
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-zhianyuan-dev -y

装完确认 ~/.agents/skills/ 下对应目录的 SKILL.md 存在，并提醒我重启或刷新会话。
```

### 手动执行

**第 1 条：产品知识库检索（所有人都要）**

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-product-knowledge -y
```

**第 2 条：GraphQL 只读取数（按需）**

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-graphql -y
```

**第 3 条：交付文档生成与校验（交付 / 客开按需）**

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-delivery-docs -y
```

**第 4 条：智元平台脚本开发与排查（客开按需）**

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s qiqi-zhianyuan-dev -y
```

其他写法：

```bash
# 先看看仓里有什么，不安装
npx --yes skills@latest add bug-yuan/qiqi-skills --list

# 只装到当前项目（不带 -g），不写全局
npx --yes skills@latest add bug-yuan/qiqi-skills -a universal -s qiqi-product-knowledge -y
```

### ⚠️ 三个必须知道的坑

1. **⚠️ 不要省略 `-s <技能名>`。** 不带 `-s` 会把仓内**全部**技能一次装上——只想要产品知识的人会被连带装上 `qiqi-graphql` 或开发类技能，然后多出一堆 VPN、Tenant-Id、智元文档相关的困惑。想要哪个就写哪个，多条命令分开执行。
2. **⚠️ 不要省略 `-a universal`。** 不加 `-a` 时 CLI 会按 `--yes` 默认装到**所有**它认识的 Agent，在用户目录下创建几十个 `.xxx` 文件夹。只用 `-a universal` 就只落一个 `.agents`，再由 CLI 链到各 Agent 目录，因此不绑定任何具体工具（codex / claude-code / cursor / cline 都能读到）。
3. **⚠️ `qiqi-graphql` 依赖公司 VPN。** 集群域名解析到 `10.x` 私网地址，只能在 VPN 隧道内访问；**断 VPN 的表现是 TCP 超时 / 请求长时间无响应，而不是报错**，极易误判成「服务挂了」或「租户不对」。相比之下 `qw` CLI 的网关 `cli.77hub.com` 是公网地址，断 VPN 时照常可用——这是两者的硬分界。

装到哪：`-a universal` → `~/.agents/skills/<技能名>/`（Windows 为 `%USERPROFILE%\.agents\skills\`）。这是跨工具通用目录，也是本仓技能的落地位置。

安装完成后需要**重启或刷新 Agent 会话**，技能才会被加载。

### 验证与升级

```bash
# 看已装了什么、来源对不对
npx --yes skills@latest ls -g --json

# 升级：重跑对应的 add 即可（覆盖式）；也可用下面这条等价写法
npx --yes skills@latest update qiqi-product-knowledge -g -y
```

## 使用前置

### `qiqi-product-knowledge`：乐享 MCP

本技能只是检索路由，**不含知识库正文、token 或凭据**（只含 `space_id` / `entry_id` 这类内部定位符）。真正读知识库靠乐享 MCP（`lexiang`）连接：既要在 Agent 里配好该 MCP 并处于 connected 状态，**使用者也必须是以下两个乐享空间的成员**，否则路由表能读到、正文取不到：

| 空间 | 内容 | `space_id` |
| --- | --- | --- |
| 企企产品知识库 | 产品定义（六层，774 条） | `21c227640aab4f95b55e8daa580fd5e6` |
| 企企实施方法论库 | 实施方法论（扁平，14 条） | `60aefbb7b7a04281890644cd51c98769` |

两库都在乐享「上海交付团队」下，**并列互不混放**：产品定义查前者，实施顺序／选型／行业方案／案例查后者。方法论库的内容一律回链产品库，冲突以产品库为准。

### `qiqi-graphql`：`env.local.json` + VPN

脚本不内置任何环境，**必须自建** `skills/qiqi-graphql/scripts/env.local.json`：

```json
{
  "envs": {
    "env-a": { "host": "graphql.<区域>-<序号>.77hub.com", "tid": "<TENANT_ID>" }
  }
}
```

- 仓里**只提交** `env.example.json`（`tid` 是 `<TENANT_ID>` 占位符，`host` 为公开示例集群域名），`env.local.json` 已在 `.gitignore` 中，不会被提交。
- 别名键由你自己定，可以写中文；脚本不内置任何别名。
- 解析优先级：显式参数（`-Server`/`-Tid`、`-h/--host`、`-t/--tid`）→ 环境变量 `QI_GQL_HOST` / `QI_GQL_TID` → `env.local.json` → 全无则报错并提示如何创建。
- 用法见 `skills/qiqi-graphql/SKILL.md`；**本仓不含任何真实租户 ID**，`<TENANT_ID>` 一律由使用者本地填写。

### `qiqi-zhianyuan-dev` / `qiqi-delivery-docs`：前置工具与技能

这两个技能都**不自足**：运行时会把产品定义路由到 `qiqi-product-knowledge`、把租户事实路由到 `qw` CLI 实测。只装本仓而目标机器没有 `qw` 或相关前置技能时，会**路由到不存在的工具/技能**，模型可能悄悄凭常识猜：

| 前置 | 来源 | 为什么需要 |
| --- | --- | --- |
| `qiqi-product-knowledge` | 本仓（见上） | 字段类型、预置规则、某能力哪期上线等**产品定义** |
| `qw` CLI | npm `@77hub/weave`（外部命令，不是技能） | 租户事实（是否开通、字段真实 API 名、脚本实际内容）与配置核验只能**实测**：配置定义用 `qw find` / `qw read`，运行态数据用 `qw data`；改配置才用 `qw change`（需另行确认） |
| `qiqi-business-foundations` | gitee `qiqihub/cli-skills` | 业务口径与事实判断的参考；`qiqi-product-knowledge` 的运行态问题仍可配套参考 |

`qw` 的业务命令没有单条 `--profile`，按工作区 `weave.json` 锁定租户：在目标项目先执行 `qw workspace status`；尚未绑定时，按团队规范在目标目录执行 `qw workspace init <dir> --profile <身份引用>`（`--profile` 是 `workspace init` 的参数，不是每条业务命令的参数）。配置写入前先用 `qw test` / `qw change plan` 验证并取得用户确认，常规只读排查不要执行 `qw change apply`。

`qiqi-delivery-docs` 在判断 API 契约时还会路由到 `qiqi-zhianyuan-dev`；要生成或校验交付文档时，两个技能建议配套安装。`qiqi-zhianyuan-dev` 的官方文档切片、`qiqi-delivery-docs` 的模板与检查清单均已内置，无其他构建依赖。

## 目录结构

根目录另有 `AGENTS.md`（面向 Agent 的维护约定）、`LICENSE`、`.gitignore`。

```
skills/
├── qiqi-product-knowledge/
│   ├── SKILL.md                      # 双库分工、六层结构、强制检索流程、引用格式、事实边界
│   └── references/
│       ├── kb-index.md               # 全量 entry_id 索引（产品库六层 + 方法论库 14 条）
│       ├── query-playbook.md         # 检索式模板、分层策略、坑位、双库判库口径
│       └── routing-map.md            # 业务意图 → 库 → 条目码段 / 落点
├── qiqi-graphql/
│   ├── SKILL.md                      # 适用边界、三条铁律、字段查法、关键约束速查、与 qw CLI 分工
│   ├── references/
│   │   ├── cluster-and-tenant.md     # 集群域名与 Tenant-Id 解析、新增环境
│   │   ├── object-fields.md          # ObjectField 查字段（含图片字段）
│   │   ├── schema-introspection.md   # __type 内省、435/195/191 三通道差异
│   │   ├── arguments.md              # 根字段参数、criteria 运算符、sorts / bindVars
│   │   ├── query-contract.md         # 参数怎么传、返回结构、报错怎么读
│   │   ├── recipes.md                # 常见查询配方（组织树、用户、自定义对象、分页拉全量）
│   │   └── troubleshooting.md        # 「查得到但数据不对」「400」「字段不存在」排查
│   └── scripts/
│       ├── gql.ps1                   # PowerShell 调用脚本（分页、UTF-8、错误分类）
│       ├── gql.mjs                   # Node.js 跨平台调用脚本
│       └── env.example.json          # 配置模板；env.local.json 需自建且不入库
├── qiqi-delivery-docs/
│   ├── SKILL.md                      # 编排层：生成顺序、编号承接、检查点、四条红线
│   ├── templates/                    # 唯一模板来源：需求文档 / 解决方案模板 + 两份交付前检查清单 + README
│   └── references/
│       ├── flowchart.md              # mermaid 写法、画图口径、目检四条、常见翻车
│       └── check-rules.md            # 跨文档校验规则、判定口径、最容易漂移的五处
└── qiqi-zhianyuan-dev/
    ├── SKILL.md                      # 路由 + 三条铁律 + 决策树 + 挂载点 + A 级冲突 + 陷阱
    ├── notes.md                      # 三方分工、实测路径、已知限制
    ├── README.md                     # 技能说明、来源与修订、权威边界
    ├── slices.manifest               # 官方文档切片原始行区间与生成时 sha256（仅追溯）
    └── references/
        ├── methodology.md            # 开发方法论、决策树、25 陷阱
        ├── platform-config.md        # 平台定位、配置模型与迭代时间线
        ├── form-api.md               # Form API（表单前端脚本）
        ├── list-api.md               # List API（列表前端脚本）
        ├── global-api.md             # Global API `qiqi.*`
        ├── jsf-backend.md            # JSF 后端函数（含 @backend/ 引用、§8.6.1 聚合查询）
        ├── vpage-builder.md          # VPage API 与 qiqi.builder
        ├── risk-control.md           # A 级冲突 / 文档缺口 / 交付前检查清单
        ├── sources.md                # 来源、证据等级与原始 URL
        └── restapi-endpoints.md      # 手写件：restapi 请求载荷与自查顺序（端点清单见乐享 [PL-311]）
```

## 事实边界（重要）

- **知识库只给产品定义与实施建议**：`qiqi-product-knowledge` 回答「产品怎么设计的」与「实施上怎么做」，**不证明**当前租户已启用该能力、有权限使用或有数据。租户事实一律以 `qw` CLI 实测为准（运行态 `qw data`；配置定义 `qw find` / `qw read`）。
- **两库不得混用**：产品定义（含能力边界）只认「企企产品知识库」；编排顺序、选型取舍、行业链路、案例只认「企企实施方法论库」。两库冲突**以产品库为准**，实施方法论库不能当产品事实引用。
- **三处权威源不得混写**：产品定义归 `qiqi-product-knowledge`；API 契约（函数名、参数、返回值、入口点）、开发方法论与交付文档模板归 `qiqi-zhianyuan-dev` / `qiqi-delivery-docs`；当前租户事实归 `qw` 实测（配置只读取 `qw find` / `qw read` / `qw test`，运行态取数走 `qw data`）。`qw find` / `qw read` 读到的对象、字段与脚本是**当前绑定租户的配置事实**，不是通用产品定义。冲突裁决：**实测 > 客开内部文档 🔒 > 在线文档 + 知识库（取发布日期较晚者）**。`qiqi-zhianyuan-dev/references/risk-control.md` §10.1 列出的 A 级文档矛盾**不得凭常识二选一**，必须实测或保留两种写法并标注。
- **文档切片存在时效**：`qiqi-zhianyuan-dev/references/` 是《智元平台开发说明文档》的逐字切片（抓取时点约 2026-10-10 前后）加 1 份手写件；官方未记载的能力、文档自相矛盾处与 🔬 待实测项，按技能内证据等级标注使用。
- **GraphQL 结果不等于用户可见数据**：`qiqi-graphql` 走的接口无鉴权、不走数据权限，结果可能比该用户在有权限的 CLI 里看到的多。涉及权限口径的结论必须回到 `qw data` 复核；历史 `qiqi` 对照只作溯源，不替代当前租户实测。
- **检索无果 ≠ 能力不存在**：部分能力只在客开内部文档记载，判定存在性时须作为第三类来源考虑。
- 产品库知识库内容覆盖至 **2026-09-14**；帮助文档与迭代说明冲突时取发布日期较晚者。**实施方法论库内容基线为 2022–2023**，参数名与能力口径都可能已变，引用时须标注。
- 本仓只放**检索规范、脚本、模板与文档**，不放知识库正文，也不放客户交付资料或源文档原件。

## 脱敏与安全

- 本仓是 **public**，已完成脱敏：**不含客户名称、真实 Tenant-Id、内网 IP、真实单据编号/记录 ID、客户自定义对象/字段的真实 API 名**。
- 刻意保留的是**集群域名清单**（`graphql.<区域>-<序号>.77hub.com`）——使用者要靠它定位集群；这些域名解析出的 `10.x` 私网 IP 一律不写。
- `qiqi-zhianyuan-dev/references/` 的官方逐字切片保留官方示例名与官方在线文档域名（`front.openapi.77hub.com` / `openapi.77hub.com`）；新增的 📌 实测段落已脱敏，内部飞书 wiki 链接需登录、仅作来源标注。官方文档切片之外的实测补充不得写入任何租户特定 ID、客户名或脚本/字段原文。
- 环境凭据（`env.local.json` 里的 `host` + `tid`）由使用者本地填写，**不入库**；示例一律用 `env-a`、`<TENANT_ID>` 这类占位符。
- ⚠️ GraphQL 接口**只读、无鉴权，`Tenant-Id` 即唯一凭据**。请勿把真实 TID 提交进仓库、贴到 Issue 或发给外部。
- GraphQL 传输为明文 HTTP，**不是安全通道**，不要在上面传敏感内容。
- 提交前自查：`git diff` 里不应出现任何真实客户名、真实 TID、`10.x` 真实地址。

## 维护

**本仓是唯一编辑入口**：改动直接在 `skills/<技能名>/` 里改 → 提交推送 → 再跑一次对应的安装命令覆盖本地 `~/.agents/skills/`。

- 安装是**复制**而非软链：改仓库后不会自动生效，**必须重新执行 `add`** 覆盖。
- 不要反向改：本地安装目录是 `npx ... add` 复制出来的产物，改了会在下次安装时被仓库内容覆盖，而且改完不推送，别人装到的仍是旧版。
- 新增技能时：放进 `skills/<技能名>/`，并在本 README 的「仓内四个技能」表、安装命令、目录结构三处同步补上（安装命令记得带 `-s <技能名>`），同时更新 `AGENTS.md` 的仓库定位表。
- `qiqi-delivery-docs`：模板与检查清单就是技能文件，**唯一副本在 `skills/qiqi-delivery-docs/templates/`**，不要在工作区重建模板目录；两份交付文档的编号承接写完后按 `references/check-rules.md` 自查。
- `qiqi-zhianyuan-dev`：`references/` 下 9 份官方文档逐字切片 + 1 份手写件 `restapi-endpoints.md` 都可直接编辑；发现契约过期先按 `references/sources.md` §11.2 核对在线原页，改完按需同步该文件头部 `sha256` 与 `slices.manifest`（仅作追溯）。`restapi` 的端点清单、`appName` 与红线以乐享 `[PL-311]` 为唯一权威源，本仓只保留请求载荷与自查顺序。本仓不含生成器、校验脚本或源文档原件，无需构建步骤。

## License

**内部使用许可（Internal Use Only）**，不是开源项目。条款见 [LICENSE](LICENSE)。

本仓在 GitHub 上公开可见，**只是为了免去同事安装时的授权麻烦**；可见性不等于授权：

- ✅ 公司内部同事可以安装、使用、阅读、修改，并在内部流转
- ❌ 不得对外发布、上传到其他公共平台、或提供给公司以外的第三方
- ❌ 不适用任何开源许可（含 MIT），不授予开源许可下的权利
