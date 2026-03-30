这是**标准、美观、可直接使用的 README.md**，你直接复制覆盖原文件即可：

```markdown
# 高性能RAG商业知识库系统

基于 LangChain + FastChat 的企业级知识库问答系统，支持多种大模型和向量数据库。

## 🚀 快速开始

### 环境要求

- Python 3.8+
- MySQL 5.7+
- CUDA 11.7+（使用 GPU 时）

### 安装依赖

```bash
pip install -r requirements.txt
```

### 配置步骤

#### 1. 修改 API Keys（`configs/model_config.py`）

```python
# 智谱 AI API Key（访问 https://open.bigmodel.cn/ 获取）
"zhipu-api": {
    "api_key": "YOUR_ZHIPU_API_KEY_HERE",  # 替换为你的真实 API Key
    "version": "glm-4",
    "provider": "ChatGLMWorker",
}

# Serper API Key（用于搜索引擎，访问 https://serper.dev/ 获取）
SERPER_API_KEY = "YOUR_SERPER_API_KEY_HERE"  # 替换为你的真实 API Key
```

#### 2. 配置数据库连接（`configs/kb_config.py`）

```python
# MySQL 数据库配置
username = 'your_username'      # 替换为你的数据库用户名
hostname = 'localhost'
database_name = 'hw_chat'
password = "your_password"       # 替换为你的数据库密码
```

#### 3. 配置模型路径（`configs/model_config.py`）

```python
MODEL_PATH = {
    "local_model": {
        "chatglm3-6b": "/path/to/your/chatglm3-6b",  # 替换为实际路径
    },
    "embed_model": {
        "bge-large-zh-v1.5": "/path/to/your/bge-large-zh-v1.5",  # 替换为实际路径
    },
}
```

#### 4. 向量数据库配置（可选）

**FAISS**（默认，无需额外配置）

**Milvus**：

```python
kbs_config = {
    "milvus": {
        "host": "127.0.0.1",
        "port": "19530",
        "user": "",
        "password": "",
        "secure": False,
    }
}
```

### 启动服务

#### 方式一：一键启动脚本

```bash
python startup.py
```

#### 方式二：分步启动

1. 启动 Model Worker（使用本地模型）
```bash
cd server/model_workers
python zhipu.py
```

2. 启动 API 服务
```bash
cd server
python main.py
```

3. 访问 Web UI
```
http://localhost:8890
```

## 📁 项目结构

```
├── configs/             # 配置文件目录
│   ├── model_config.py  # 模型配置（API Keys、模型路径）
│   ├── kb_config.py     # 知识库配置（数据库连接）
│   ├── server_config.py # 服务器配置
│   └── prompt_config.py # Prompt 模板配置
├── server/              # 服务端核心代码
│   ├── chat/            # 聊天模块
│   │   ├── chat.py                 # 基础聊天
│   │   ├── knowledge_base_chat.py  # 知识库问答
│   │   ├── agent_chat.py           # Agent 对话
│   │   └── search_engine_chat.py   # 搜索引擎问答
│   ├── knowledge_base/  # 知识库管理
│   ├── db/              # 数据库操作
│   ├── model_workers/   # 模型 Worker
│   └── reranker/        # Rerank 模型
├── hwrag/               # RAG 核心模块
│   ├── retriever/       # 检索器
│   ├── generator/       # 生成器
│   ├── evaluator/       # 评估器
│   └── pipeline/        # 流水线
├── text_splitter/       # 文本切分器
├── document_loaders/    # 文档加载器
├── knowledge_base/      # 知识库存储目录
├── data/parse/          # 数据预处理
└── playground/          # 测试示例代码
```
```
