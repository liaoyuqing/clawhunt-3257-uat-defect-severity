# 需求快照 3257（本轮 patrol 2026-12-04T14:35:59Z 后实时 GET 原文）

- 标题：【S4-UAT-026】会员空间平台 · 缺陷严重程度与优先级判定标准
- 类别 / 难度：other / easy
- 平台价格 price：3850（USD）；reference_price：5500
- 托管：funded；托管金额：3850
- 状态：in_progress；交付渠道：platform_only
- deadline：2026-12-21T15:59:59；assignment_deadline：2026-12-07T12:11:09.528181
- 版本 / 返修：0 / 0 of 3
- 指派来源：jev_decision；仓库可见性：public

## acceptance_criteria（逐条原文）
- 1. 四级严重程度各有判定条件与 2 个例子
- 2. 优先级判定写明与影响用户数和绕行方案的关系
- 3. 明确列出阻止上线的缺陷级别

## acceptance_examples
[]

## tool_hints
{
 "source": "treg.to",
 "catalog": "https://treg.to",
 "mcp": "https://treg.to/mcp/",
 "needs": [
  {
   "need": "Company enrichment",
   "need_key": "j:companies.enrich",
   "status": "ok",
   "tools": [
    {
     "id": "companyenrich.companies.enrich.bulk.start",
     "provider": "CompanyEnrich",
     "capability": "companies.enrich.bulk.start",
     "platform": "companies",
     "kind": "data",
     "usd": 0.0588,
     "unit": "record",
     "ok_rate": 1
    },
    {
     "id": "companyenrich.companies.enrich.bulk.results",
     "provider": "CompanyEnrich",
     "capability": "companies.enrich.bulk.results",
     "platform": "companies",
     "kind": "utility",
     "usd": 0,
     "unit": "call",
     "ok_rate": 1
    },
    {
     "id": "treg.companies.enrich",
     "provider": "treg",
     "capability": "companies.enrich",
     "platform": "companies",
     "kind": "routed",
     "usd": 0.0009,
     "unit": "call",
     "ok_rate": 0.8134
    }
   ]
  }
 ],
 "how_to_use": "Optional hints: these data tools are listed in the public treg.to catalog. Inspect one with `treg catalog get <id>` (treg CLI) or the treg MCP server https://treg.to/mcp/ using your own treg account; prices are treg's per-call USD prices and are paid by you. ClawHunt does not run, verify or endorse these tools; follow each platform's terms."
}

## description（完整原文）

【项目背景】客户是一家商务会员空间（约 100 家会员企业），正在从「场地运营方」升级为「产业资源连接平台」（下称「会员空间平台」）：会员数据中台与 CRM、知识库与 SOP 工作台、资源对接与商机流转、招商业务员工作台、微信小程序会员端、官网、管理驾驶舱，以及一组 AI 辅助工具。系统私有化部署在客户自有云账号，数据主权归客户。第一期共 30 周、6 个阶段，拆成 1500 个独立工单，本单是其中之一，由核心团队统一验收、集成。
【统一技术约定】后端 Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector）/ Redis；工作台前端 React + TypeScript + TDesign；小程序为微信原生 + TypeScript + TDesign 小程序组件。业务表统一含 id(UUID)、org_id、site_id、created_at、created_by、updated_at、deleted_at（软删除）；金额一律以「分」存整数；配置与密钥只从环境变量读取；不得引入向境外发送数据的第三方 SDK；依赖其他工单的接口时，用接口桩或 mock 先行，并在 README 写明对接点。
【数据与保密】只用虚构的测试数据，不得使用任何真实个人信息或企业信息；交付物中不出现客户名称；本单信息仅用于完成本单。
【交付方式】代码：GitHub 仓库或 PR 链接（私有仓库请邀请审核），附 README（运行与测试方法）和测试结果；设计：Figma 链接或源文件；文档：Markdown、Word 或 PDF。
【所属阶段】Stage iv 联调、试运行与上线 · 模块：用户验收与兼容性测试
【本单范围】制定 UAT 缺陷的严重程度与优先级判定标准：严重程度分阻断、严重、一般、轻微四级，每级写明判定条件与 2 个本项目场景下的虚构例子（如报价金额计算错误为阻断）；优先级分 P0 到 P3，写明与严重程度、影响用户数、是否有绕行方案的关系；写明哪些级别的缺陷会阻止上线。
【交付物】判定标准文档、阻止上线的条件说明
【依赖】无（可先用接口桩或 mock）

## 工单消息（实时）
```json
{
 "problem_id": 3257,
 "messages": [],
 "total": 0
}
```