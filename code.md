# AI 合同风险审查 Agent (MVP) 开发规格说明书

## 1. 项目概述
开发一个面向中小企业及律所的 AI 合同风险初筛工具。产品以“极度保护乙方利益”为核心视角，利用大模型长上下文能力，秒级提取合同中的风险条款并提供修改建议。

## 2. 核心技术栈 (强制约束)
- **IDE**: Trae
- **后端**: Python 3.10+ / FastAPI / Uvicorn
- **Agent 框架**: LangGraph / langchain-core
- **大模型**: DeepSeek API (`deepseek-chat`, 128K 上下文), 通过 `langchain-openai` 的 `ChatOpenAI` 接入, `base_url` 设为 `https://api.deepseek.com`
- **前端**: Vue 3 (Composition API) / Vite / TailwindCSS
- **HTTP 客户端**: Axios

## 3. MVP 功能边界 (红线)
- **必须做**: 
  - 纯文本合同输入与审查
  - 本地 TXT 知识库按合同类型动态加载注入 Prompt
  - 风险点结构化提取（原条款、原因、建议）
  - 前端合同原文风险精准高亮
  - 右侧风险卡片与左侧原文的联动滚动与视觉反馈
- **绝不碰**: 
  - RAG (向量数据库 / Embedding 检索)
  - PDF / Word 文件解析与排版还原
  - 用户登录注册与鉴权系统
  - 在线支付系统

## 4. 核心架构：LangGraph 状态机设计
采用串行状态图执行审查逻辑。

### 4.1 状态定义
需定义一个包含以下字段的 State 字典：
- `contract_text`: 用户输入的合同纯文本
- `contract_type`: 识别出的合同类型（如：租赁、劳动、通用）
- `knowledge_content`: 从本地读取的对应领域法律知识文本
- `risk_list`: 结构化的风险列表（包含 risk_text, reason, suggestion）

### 4.2 节点职责
1. **`classify_contract`**: 调用 LLM，快速判断输入合同属于哪种类型，要求 LLM 仅输出类型关键词。
2. **`load_knowledge`**: 纯 Python 逻辑，不调用 LLM。根据上一步输出的 `contract_type`，去 `knowledge_base/` 目录下读取对应的 TXT 文件内容（如无匹配则读取 `general.txt`），赋值给 `knowledge_content`。
3. **`analyze_risks`**: 核心 Prompt 节点。将 `contract_text` 与 `knowledge_content` 拼接后发送给 LLM，强制要求 LLM 严格按 JSON 数组格式输出风险点，严禁输出 Markdown 标记或其他废话。

### 4.3 边缘路由
`START` -> `classify_contract` -> `load_knowledge` -> `analyze_risks` -> `END`

## 5. 知识库方案 (本地 TXT 注入)
- 在后端根目录创建 `knowledge_base/` 文件夹。
- 预置文本文件：`general.txt` (通用避坑指南), `labor.txt` (劳动法相关), `rent.txt` (租赁相关) 等。
- 内容以纯文本法律常识和审查红线为主。
- 加载逻辑需具备容错性：如果找不到对应类型的文件，默认加载 `general.txt`。

## 6. 目录结构规范
