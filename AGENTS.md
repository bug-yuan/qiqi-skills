# AGENTS.md

面向在本仓工作的编码 Agent。人类读者的安装说明见 [README.md](README.md)。

## 仓库定位

企企 Agent 技能通用仓，**public + 内部使用许可**。只放检索规范、脚本与文档；**不放**知识库正文、客户交付资料、任何凭据。

两个技能，边界不可混用：

| 技能 | 回答什么 | 依赖 |
| --- | --- | --- |
| `qiqi-product-knowledge` | 产品**怎么定义**（功能 / 字段 / 枚举 / 规则 / 审批流 / 版本变更） | 乐享 MCP（`lexiang`） |
| `qiqi-graphql` | **某租户的实际数据是什么** | 公司 VPN + 自建 `env.local.json` |

产品定义 ≠ 租户事实；GraphQL 结果 ≠ 用户可见数据（该接口无鉴权、不走数据权限）。写任何结论前先读 [README.md](README.md) 的「事实边界」一节。

## 唯一编辑入口

只改本仓的 `skills/<技能名>/`。`~/.agents/skills/` 下是 `npx skills add` **复制**出来的产物：改那里不会回流仓库，且下次安装即被覆盖。

要让改动生效必须重装：

```bash
npx --yes skills@latest add bug-yuan/qiqi-skills -g -a universal -s <技能名> -y
```

## 目录约定

- `skills/<技能名>/SKILL.md`：唯一入口，frontmatter 必含 `name`、`description`。`description` 是 Agent 判断「何时该用」的唯一依据，必须写触发场景，不是功能摘要。
- `skills/<技能名>/references/*.md`：按主题拆分。SKILL.md 只放索引与硬规则，正文下沉到 references，避免入口文件膨胀。
- `skills/<技能名>/scripts/`：可执行脚本。必须**零内置环境**——解析顺序固定为「显式参数 → 环境变量 → 本地 json → 报错提示」；路径基于 `$PSScriptRoot` / `import.meta.url`，不得写绝对路径或用户名。
- `env.local.json` 永不入库；示例只能叫 `env.example.json`，`tid` 必须是 `<TENANT_ID>` 这类占位符。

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

1. `README.md`「仓内两个技能」表
2. `README.md` 安装命令（必须带 `-s <技能名>`）
3. `README.md` 目录结构
4. 本文件「仓库定位」表

## 不要做

- 不改 `LICENSE`，不引入开源许可或第三方许可声明。
- 不把乐享知识库正文整段复制进仓库（只放检索路由、条目 ID 与引用格式）。
- 不写省略 `-s` 或省略 `-a universal` 的安装示例（会污染用户家目录，见 README「三个必须知道的坑」）。
