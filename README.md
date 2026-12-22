# 多智能体自动调研与报告生成系统

面向技术选型和竞品分析。输入问题与关注维度，系统从网页收集证据，整理成带来源引用的中文报告。

## 使用示例

> 对比 Milvus、Qdrant 和 pgvector 的部署成本、元数据过滤能力与备份恢复方式。假设团队已有 PostgreSQL，请输出对比表，标明每项结论的来源和仍待确认的问题。

打开 Web 页面后，填写调研主题，选择报告类型和资料来源，即可查看实时进度。完成后可以预览、复制或下载报告。

## 工作流程

- **多智能体编排**：LangGraph 主图负责规划、任务分派、报告汇总和整篇核查。章节子图并行调研，每个章节独立生成草稿、审核并按条件返工。
- **证据检索**：将主题拆成子查询，通过 DuckDuckGo 搜索并抓取网页。默认将长正文按约 1,000 字符切分，保留 100 字符重叠，再用 BM25 筛选相关片段。报告附上证据来源。
- **实时交付**：FastAPI 提供 Web 服务，通过 WebSocket 推送进度和报告。Web 页面与默认报告使用简体中文。

## 本地启动

需要 Python 3.12。以下命令在 Windows PowerShell 中从仓库根目录执行。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r multi_agents/requirements.txt
```

在项目根目录创建本地 `.env`，将占位值换成自己的 DeepSeek API Key。

```dotenv
DEEPSEEK_API_KEY=your_key_here
FAST_LLM=deepseek:deepseek-flash
SMART_LLM=deepseek:deepseek-flash
STRATEGIC_LLM=deepseek:deepseek-flash
RETRIEVER=duckduckgo
```

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

访问 [本地 Web 页面](http://127.0.0.1:8000/)。默认使用 DuckDuckGo，无需搜索服务密钥。

## 运行 LangGraph 多智能体流程

修改 [任务配置](multi_agents/task.json) 中的 `query`，再运行以下命令。这个入口用于演示章节并行调研和审核返工。

```powershell
.\.venv\Scripts\python.exe -m multi_agents.main
```

| 目录 | 职责 |
| --- | --- |
| `backend/server/` | Web API、WebSocket 和任务接入 |
| `multi_agents/agents/` | LangGraph 编排、章节研究、审核及汇总 |
| `gpt_researcher/context/` | 文本切分、相关性排序与上下文构建 |
| `frontend/` | 本地 Web 页面与实时报告展示 |

## 许可证与来源

项目采用 [Apache-2.0](LICENSE) 许可证。[上游源码](https://github.com/assafelovic/gpt-researcher)
