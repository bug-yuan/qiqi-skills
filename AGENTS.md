# AGENTS.md

面向在本仓工作的编码 Agent。人类读者的安装说明见 [README.md](README.md)。

## 仓库定位

企企 Agent 技能仓，**public + 内部使用许可**。只放检索规范、脚本、模板与文档；**不放**知识库正文、客户交付资料、源文档原件或任何凭据。

四个技能，边界不可混用：

| 技能 | 回答什么 | 依赖 |
| --- | --- | --- |
| `qiqi-product-knowledge` | 产品**怎么定义**（功能 / 字段 / 枚举 / 规则 / 审批流 / 版本变更 / 能力边界）＋ 实施**怎么落地**（顺序 / 期初 / 选型 / 行业方案 / 案例） | 乐享 MCP（`lexiang`），两库：产品库 `21c22764…` + 方法论库 `60aefbb7…` |
| `qiqi-graphql` | **某租户的实际数据是什么** | 公司 VPN + 自建 `env.local.json` |
| `qiqi-delivery-docs` | 交付两份文档**怎么生成与校验**（需求文档 / 解决方案的编排顺序、编号承接、覆盖状态、流程与需求对齐，只产本地 `.md`） | 模板与检查清单内置于技能；产品定义走 `qiqi-product-knowledge`、API 契约走 `qiqi-zhianyuan-dev`、租户事实走 `qw` CLI 实测 |
| `qiqi-zhianyuan-dev` | **智元平台脚本怎么写与排查**（Form / List / VPage / `qiqi.builder` 前端脚本、JSF 后端脚本、挂载点与入口点、A 级文档冲突、聚合/分组查询） | 官方文档切片内置于技能；产品定义走 `qiqi-product-knowledge`、租户事实走 `qw` CLI 实测、`restapi` 端点以乐享 `[PL-311]` 为准 |

产品定义 ≠ API 契约 ≠ 租户事实；GraphQL 结果 ≠ 用户可见数据（该接口无鉴权、不走数据权限）。写任何结论前先读 [README.md](README.md) 的「事实边界」一节。

冲突裁决：**实测 > 客开内部文档 🔒 > 在线文档 + 知识库（取发布日期较晚者）**。`qiqi-zhianyuan-dev/references/risk-control.md` §10.1 的 A 级文档矛盾不得凭常识二选一，必须实测或保留两种写法并标注。原 `qiqi-dev-skills` 的两个技能已并入本仓，唯一编辑入口仍是本仓 `skills/`。

**乐享双库分工（本仓内不可混放）**：

| 库 | 只收 | 判据 |
| --- | --- | --- |
| 企企产品知识库 `21c227640aab4f95b55e8daa580fd5e6` | 功能、字段、枚举取值、公式、业务规则、能力边界（`[MECH-M9]`）、版本变更 | 换客户也不变；不这么做系统报错/数据错 |
| 企企实施方法论库 `60aefbb7b7a04281890644cd51c98769` | 编排顺序、期初要点、方案选型、行业业务链、实施案例 | 不这么做只是费事、易漏、有取舍 |

方法论库每条**必须回链**产品库，禁止复制产品事实；两库冲突以产品库为准。

## 唯一编辑入口

只改本仓的 `skills/<技能名>/`。`~/.agents/skills/` 下是 `npx skills add` **复制**出来的产物：改那里不会回流仓库，且下次安装即被覆盖。

要让改动生效必须重装：

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s <技能名> -y
```

## 目录约定

- `skills/<技能名>/SKILL.md`：唯一入口，frontmatter 必含 `name`、`description`。`description` 是 Agent 判断「何时该用」的唯一依据，必须写触发场景，不是功能摘要。
- `skills/<技能名>/references/*.md`：按主题拆分。SKILL.md 只放索引与硬规则，正文下沉到 references，避免入口文件膨胀。
- `skills/qiqi-zhianyuan-dev/notes.md`：按需补充说明（三方分工、实测路径、已知限制）；`references/` 下 9 份《智元平台开发说明文档》逐字切片 + 1 份手写件 `restapi-endpoints.md`，均可直接编辑；改完按需同步头部 `sha256` 与 `slices.manifest`（仅追溯）。不引入生成器、校验脚本或源文档原件。
- `skills/qiqi-delivery-docs/templates/`：交付文档模板与检查清单的唯一来源。不要把模板复制到工作区或仓内其他目录，造成双源漂移；改完按 `references/check-rules.md` 自查编号承接。
- `skills/<技能名>/scripts/`：可执行脚本。必须**零内置环境**——解析顺序固定为「显式参数 → 环境变量 → 本地 json → 报错提示」；路径基于 `$PSScriptRoot` / `import.meta.url`，不得写绝对路径或用户名。
- `env.local.json` 永不入库；示例只能叫 `env.example.json`，`tid` 必须是 `<TENANT_ID>` 这类占位符。
- **运行时 CLI 名称**：新写的运行态取数与配置核验统一指向 `qw`（运行态 `qw data`；配置定义 `qw find` / `qw read`；无落库验证 `qw test`；配置写入 `qw change`，`apply` 前必须取得用户确认）。历史 `qiqi` / `qiqi query` 实测证据保留原工具名与日期，不得改写成 `qw` 结论；改用 `qw` 重测后才更新结论。`qiqi.*` 与 `@qiqi/*` 是智元平台脚本注入的全局对象/模块路径，不是 CLI，禁止替换。
- **qw 租户身份**：`qw` 的业务命令没有单条 `--profile`，靠工作区 `weave.json` 绑定租户；执行前先看 `qw workspace status`，未绑定时按团队规范在目标项目用 `qw workspace init` 初始化，不要把 `qiqi` 的 `--profile` 用法复制给 `qw`。

## 脱敏红线（提交前必查）

禁止进仓：真实 Tenant-Id（15 位）、客户名称、真实单据编号或记录 ID、内网 IP（`10.x`、`172.16-31.x`、`192.168.x`）、个人目录与用户名、token / cookie / 私钥。

**刻意保留**：集群域名 `graphql.<区域>-<序号>.77hub.com` —— 使用者要靠它定位集群；但域名解析出的 `10.x` 私网 IP 一律不写。

自查：

```bash
git diff --cached | grep -nE '10\.[0-9]+\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.'
git grep -nE '\b[0-9a-fA-F]{15}\b' -- skills   # 15 位 TID 形态
```

## 结论标注纪律

- 实测结论带日期（如 `2026-11-04 实测`），主体写「某生产租户」，不写具名客户。
- **单机 / 单版本结论不得写成通用事实**：VPN 网卡名、某工具名在某版本 MCP 上是否存在、某传输通道的 TLS 行为，都要写成「随环境或版本变化，先自测」；工具名两套并列，并要求先 `search_tools` 确认。
- 不臆测字段名；不把「查不到」写成「不存在」。

## 改动后的同步清单

修改已有技能：按上节自查 → 提交推送 → 重装覆盖本地副本。

新增技能还要同步四处：

1. `README.md`「仓内四个技能」表
2. `README.md` 安装命令（必须带 `-s <技能名>`）
3. `README.md` 目录结构
4. 本文件「仓库定位」表

## 不要做

- 不改 `LICENSE`，不引入开源许可或第三方许可声明。
- 不把乐享知识库正文整段复制进仓库（只放检索路由、条目 ID 与引用格式）。
- 不写省略 `-s` 或省略 `-a universal` 的安装示例（会污染用户家目录，见 README「三个必须知道的坑」）。
