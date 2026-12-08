# 掌柜问数交付与学习记录

本记录按对话交付顺序追加，日期与时间采用北京时间（UTC+8）。

## 2026-12-08

### 01 · 在 Ubuntu 上部署掌柜问数

- **需求**：参考课件里的前后端源码，在现有 Ubuntu 工具链上跑通本地学习环境。
- **本地交付**：Vue 前端与 FastAPI 后端分别放入 `frontend/` 和 `backend/`。后端用 uv 根据锁文件创建 `backend/.venv`（Python 3.12）。使用 Docker Compose 启动 MySQL、Elasticsearch（含 IK）、Qdrant 和本地 BGE 向量服务。`local.sh` 提供启停和状态查询。
- **验证**：问数页面和后端接口可访问。MySQL 导入 115 条教学订单，字段全文索引和两组向量集合已建立。用模拟模型响应跑通真实检索与 SQL 查询，“华北地区销售总额”得到 41,099.50。
- **学习要点**：虚拟环境管理 Python 依赖，Docker Compose 管理数据库和检索服务。知识库构建把教学元数据写入 MySQL、Elasticsearch 和 Qdrant，供后端问数时检索。
- **待验证**：实际 DeepSeek 调用需要配置自己的 API Key。完成配置并重启后端后，可用上述示例验证完整链路。

### 02 · 排查 VS Code 找不到 Python 解释器命令

- **现象**：命令面板搜不到 `Python: Select Interpreter`。
- **排查与本地交付**：微软 Python 扩展已安装，当前工作区处于受限模式，解释器命令因此隐藏。为项目添加 `.vscode/settings.json`，将默认环境和搜索路径指向 `backend/.venv`。已验证该解释器能加载 FastAPI。
- **学习要点**：先区分命令本身缺失和解释器列表缺项。工作区信任影响扩展可用性，解释器搜索路径影响环境发现。

### 03 · 理解 VS Code、Conda 和运行中的 uv 环境

- **问题**：VS Code 切换到 Conda 环境，会影响已经运行的后端吗？
- **结论**：`local.sh` 通过 `backend/.venv/bin/python` 启动后端。VS Code 选中的解释器用于由编辑器发起的 Python 运行和调试。可以在终端用 `python -c 'import sys; print(sys.executable)'` 检查该终端实际调用的解释器。
- **学习要点**：编辑器选择、终端解析的 `python` 和运行中进程的解释器是三个可分别检查的状态。开发时选中项目虚拟环境，便于复现后端行为。

### 04 · 建立 GitHub 交付留痕

- **需求**：按时间记录项目对话的交付结果和学习过程，后续每轮对话继续追加。
- **交付**：建立这份时间线和仓库根目录的 `AGENTS.md` 交付约定。本次 GitHub 发布范围为交付记录和项目约定。
