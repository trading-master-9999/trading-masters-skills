# Kimi 接入 Trading Masters

## 先理解两层

Trading Masters 有两类能力：

1. **导师 Skill**：持有封基、小卡叔的研究框架、表达方式、引用规则和风险边界。
2. **实时数据工具**：AKShare、Tushare、QMT 采集后的行情、可转债指标、时间戳和数据质量。

Skill 不应保存 Tushare token，也不应假设自己能访问来酷的 Windows 文件。Skill 只规定“必须先调用行情工具、检查 `data_status`、引用 `source` 和 `retrieval_time`”；工具负责返回真实数据。

## 现在可以马上做的导入

在支持本地 Skill 上传的 Kimi Work 桌面端导入：

- `output/master_a_skill.zip`：持有封基
- `output/master_b_skill.zip`：小卡叔

Kimi 官方说明，Kimi 网页端、移动端 App 和 Kimi Work 可以创建和使用 Skills；Kimi Work 支持上传 `.zip` 或 `.md` 文件。导入后，在 Kimi 手机 App 的 Skill 列表里选择对应 Skill，先用静态知识提问。

这一步不会自动取得实时行情。临时查询可以把来酷共享目录中的 `convertible_bonds.json` 作为附件上传，但回答必须承认它是文件快照。

## 正式实时接入

正式方案是给 Kimi 配置一个远程只读数据工具：

```text
Kimi Skill
    ↓ 调用 live-market-data 工具
Trading Masters API / MCP
    ↓
C:\Users\silqi\quant-research\data\trading_masters_data
```

API 至少提供：

- `GET /health`
- `GET /v1/manifest`
- `GET /v1/quotes/{symbol}`
- `GET /v1/convertible-bonds/top-double-low?limit=20`
- `GET /v1/data/convertible_bonds`

当前工程已经有只读 API 骨架 [`api/app.py`](../api/app.py)，但还没有把来酷 API 暴露为公网 HTTPS，也还没有完成 MCP server。不要把 `C:\Users\...` 路径直接填到 Kimi 手机端；手机端无法访问你的 Windows 本地路径。

## Kimi Code / MCP 路径

如果使用 Kimi Code，可把 Skill 目录通过 `--skills-dir` 加载，并在 Kimi Code 的 MCP 配置中连接远程 HTTP MCP 服务。配置示意：

```json
{
  "mcpServers": {
    "tradingMastersData": {
      "url": "https://YOUR-DOMAIN.example/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_ACCESS_TOKEN"
      }
    }
  }
}
```

示意中的 URL 和访问 token 不是当前项目的真实配置，部署前必须替换。Tushare token 只留在采集服务，不应给 Kimi。

## Skill 中必须写的行为规则

把下面的规则加入导师 Skill 或数据工具的系统说明：

- 用户问“今天、最新、实时”时，必须先调用行情工具。
- `data_status` 是 `delayed`、`stale`、`partial` 或 `unavailable` 时，必须明确说明，不能称为实时。
- 必须引用 `source`、文件/API 名称和 `retrieval_time`。
- `calculated_` 字段是平台计算值；来源字段和计算值不能混写。
- `cross_validation.status` 为 `warning` 时，必须披露 AKShare/Tushare 差异。
- 工具没有返回某个值时，回答“当前没有可核验数据”，不能用模型记忆补价格。
- Skill 只做研究分析，不执行下单、转账或券商账户操作。

## 手机端验收问题

接入后在 Kimi 手机端依次测试：

1. “读取今天的市场数据，先告诉我数据来源、更新时间和是否实时。”
2. “筛选可转债双低前 20 名，列出债券价格、转股溢价率、双低值和数据时间。”
3. “如果数据不是实时的，明确告诉我延迟情况。”
4. “比较两只可转债时，区分来源字段和计算字段。”

若 Kimi 没有调用工具、编造价格或隐藏延迟状态，先修 MCP/API 工具连接，不要继续扩大 Skill 内容。

