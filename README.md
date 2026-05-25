# 法律咨询聊天机器人 

## 项目简介

本项目是基于大模型 + RAG 的智能法律咨询聊天机器人，为大模型应用开发课程实训项目。采用前后端分离架构，整合 FastAPI 后端、MySQL 数据库、本地 RAG 向量检索、在线大模型 API、Web 前端交互界面，面向普通用户提供劳动纠纷、婚姻家庭、借贷、交通事故、侵权责任等高频法律场景免费智能法律咨询，具备多轮对话、上下文记忆、法律知识库检索、模型切换、性能测试等完整能力。

## 技术栈

### 后端

- 开发框架：FastAPI
- 大模型支持：智谱 GLM-4-Flash、通义千问、本地 Qwen2.5
- RAG 检索：LangChain + Chroma 向量库 + Ollama 嵌入模型
- 数据库：MySQL
- 数据处理：Python、正则表达式、Jieba 分词、CSV 结构化处理
- 测试工具：多线程压力测试、Matplotlib 性能可视化

### 前端

- 基础技术：HTML + CSS + JavaScript
- 功能：法律分类选择、聊天窗口、模型切换、历史对话展示、热门问题推荐

## 核心功能

1. **法律文本数据处理**：原始法律文本清洗、去噪、去重、格式标准化
2. **文本结构化**：意图分类、法律实体识别、关键词自动提取
3. **大模型合规问答**：专业 Prompt 工程约束，仅依据中国现行法律作答，不误导、不代写文书、不预测判决
4. **本地 RAG 检索增强**：构建法律向量知识库，检索相关法条降低大模型幻觉，提升回答专业性
5. **多轮上下文对话**：基于 MySQL 存储对话日志，按用户 ID + 咨询分类记忆历史对话，支持指代理解
6. **前后端交互**：FastAPI 提供 RESTful 接口，前后端 JSON 数据通信，支持在线模型 / 本地模型一键切换
7. **系统性能测试**：多线程并发压力测试、响应时间统计、性能图表可视化

## 项目架构

整体采用四层架构设计：

- 数据层：法律文本读取、清洗、结构化、向量化入库
- 服务层：意图识别、大模型调用、RAG 检索、Prompt 管理、接口服务
- 存储层：MySQL 对话日志存储 + Chroma 本地向量库存储
- 应用层：Web 前端可视化聊天交互界面

## 系统框架图

<img width="1515" height="694" alt="7357cecc234848468af5b7ec45fe7cec" src="https://github.com/user-attachments/assets/69b27ecd-17d8-463f-80e5-7ab9f8639b9c" />


## 运行环境与依赖

### 环境

- Python 3.8+
- MySQL 5.7 / 8.0
- Ollama（本地模型部署，可选）

### 安装依赖

```
pip install fastapi uvicorn pymysql langchain chromadb jieba matplotlib requests
```

## 启动方式

1. 数据库准备

   - 创建 MySQL 数据库，导入chat_logs对话日志表结构

2. 向量库初始化

   - 运行数据预处理脚本，自动生成结构化法律数据并构建本地 Chroma 向量库

3. 启动后端服务

   ```
   uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
   ```

4. 启动前端

   - 直接打开index.html网页，即可进行法律咨询对话

## 项目截图

<img width="1920" height="1017" alt="图片1" src="https://github.com/user-attachments/assets/5fec5fa3-dab7-4c7f-8146-25167440f022" />


<img width="1920" height="959" alt="lQLPKHjaf7xz0c3NA7_NB4CwMBoq-Mgcu1cJ1foesAe2AA_1920_959" src="https://github.com/user-attachments/assets/9f1b7c1a-5a37-4bfa-bb5c-71ca341e695f" />



## 项目亮点

- 支持在线大模型 + 本地 RAG 双模式切换，断网也可基础咨询
- 严格法律 Prompt 约束，回答合规、专业、通俗易懂
- 完整前后端分离工程化实现，接口规范、可扩展性强
- 自带压力测试与性能分析，可直观查看系统并发与响应能力
- 适配多类高频法律场景，可直接落地轻量化普惠法律服务

## 不足与后续优化

1. 扩充法律数据集，纳入地方性法规、行业专属法律案例
2. 替换更高精度嵌入模型，采用混合检索提升 RAG 召回效果
3. 增加对话摘要压缩，优化长多轮对话上下文遗忘问题
4. 新增敏感词过滤、AI 输出内容审核模块，提升安全合规性
5. 接入请求队列与缓存，优化高并发下响应延迟问题
