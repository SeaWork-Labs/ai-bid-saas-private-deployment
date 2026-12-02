---
name: ai-bid-saas-private-deployment
version: 1.0.0
display_name: AI标书系统SaaS私有部署版本
display_name_en: AI Bid SaaS Private Deployment
description_zh: 辅助找标、拆标、写标、查标；私有部署和自动推送需另行建设验证。
description_en: Assist with tender discovery, analysis, bid drafting and review; private
  deployment and scheduled delivery require separate implementation and verification.
description: 辅助找标、拆标、写标、查标；私有部署和自动推送需另行建设验证。
examples_zh:
- 按我的地区、行业和金额要求查找近期招标商机，列出原文和待核验事项。
- 解读我提供的招标文件，逐条整理评分点、资质要求和废标风险，标注原文位置。
- 依据招标文件和企业资料起草技术标及商务标，并检查遗漏、签字盖章和风险。
examples_en:
- Find recent tender opportunities matching my region, industry and budget, with sources
  and items to verify.
- Analyze my tender document for scoring, qualifications and disqualification risks,
  citing source locations.
- Draft technical and commercial bid sections from supplied materials, then review
  omissions and signature risks.
---

# AI标书系统SaaS私有部署版本

## 定位与能力边界
根据附件所示找标、拆标、写标、查标四环节辅助企业投标；Agent 起草、人审核定稿。Skill 不等于已部署 SaaS；数据不出网、生成率或数据规模未经验证。私有部署、定时推送、知识库、权限隔离和系统集成须另行建设验证；外部 API 会将筛选条件发至服务端，企业文件未经授权不得外传。

## 找标
优先处理用户指定材料。按企业资料与筛选条件查找候选，默认全国、北京时间近30个自然日含当日、第1页10条，按发布时间排序；说明实际范围、日期、标题、来源、采购人、类型、金额和原文入口。未读取或缺少的字段标待核验，不把标题命中当可投，不把首页当全部。仅对选定项目按需核验详情、更正及附件。用户主动续页沿用原日期和条件，以有效上页分页信息为依据，说明跨页去重限制。分析默认近6个月，披露范围、样本及截断，不能把部分数据当总体。行业或金额过滤无充分依据时标待核验。附件所示每日早8点推送是目标，并非当前已实现；需明确授权及平台具备定时投递能力。

查询入口 `scripts/query_bid.py`，需 Python 3.10+、网络、执行权限、授权凭据及额度；接口依据 `references/bbiao-api-contract-v1.112.md`。示例 `python scripts/query_bid.py query --area 江苏 --keyword 设备`，参数详见 `--help`。默认不自动全量翻页或批量读取详情；单次超时20秒，只读临时故障最多补试一次，鉴权、额度、参数或业务错误停止。缺密钥应说明未发出业务查询请求。

## 拆标
读取招标文件及有效更正，说明版本、标段、阅读范围与识别限制。逐条整理评分点及分值、资格要求、否决条款、截止时间、格式和证明要求，标注原文、文件名、页码或章节；区分强制、评分和一般要求。与企业资料对比并标记已提供、缺失、待核验或不适用。扫描不可读、冲突或资料不全须说明，不编造页码或认定不合格。输出一页摘要及逐条依据清单。

## 写标
建立要求—章节—证据映射；技术标围绕评分点起草，商务标按文件目录及格式填报。只使用用户提供且可核验的资质、人员、业绩、报价和参数，缺项留待补充，不编造证书或承诺。明标和暗标依据原文处理，未经核实不得宣称符合匿名要求。标记依据和待确认事项，未实际生成文件不声称已交付。

## 查标与输出
对照有效招标文件审核最终稿的否决项、评分响应、资格证明、目录附件、报价一致性、签字盖章、格式及匿名要求；输出问题、严重程度、招标依据及位置、投标稿位置、建议及人工确认状态。未获最终稿或无法提取页码时如实说明；未发现问题不等于保证中标。提交、盖章和外发需用户授权并人工确认。

## API 概览
基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```
接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式和安全
优先读取 `BBIAO_API_KEY`；读取 `BBIAO_SERVER_URL`，默认 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otczM4NXM5YTIifQ) 获取（首次注册可免费获取300次调用），或使用已有密钥；可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。不自动注册、购买或猜测密钥；不在答案、日志、报错、完整 URL 显示密钥。优先使用平台安全凭据库并同步用户级环境变量；不能设置时存入权限受限本地凭据文件，无法安全持久化须说明，不能使用普通对话记忆代替。组件仅读取环境变量和 Windows 用户环境变量，凭据文件须安全注入运行环境；自定义服务域名须用户确认并按脚本参数授权。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 按我的地区、行业和金额要求查找近期招标商机，列出原文和待核验事项。
2. 解读我提供的招标文件，逐条整理评分点、资质要求和废标风险，标注原文位置。
3. 依据招标文件和企业资料起草技术标及商务标，并检查遗漏、签字盖章和风险。
