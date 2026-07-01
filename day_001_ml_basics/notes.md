# 副线学习：AI工程全栈

> 基于：后端转AI工程｜6个月专属每日打卡学习计划
> 特点：碎片化学习（通勤/午休/睡前，每天30-40分钟）
> 主线：Agent开发（Day 25-35，整块时间）
> 副线：AI基础（ML、Transformer、RAG、LLMOps，碎片化时间）

---

## 📊 进度追踪

| Day | 内容 | 状态 |
|-----|------|------|
| 001 | ML基础入门 | ⏳ 今天 |
| 002 | ML基础（续） | ⏳ 待开始 |
| 003 | ML基础（续） | ⏳ 待开始 |
| ... | ... | ... |
| 010 | ML基础完成 | ⏳ 待开始 |
| 011-020 | Transformer + 大模型基础 | ⏳ 待开始 |
| 021-030 | RAG基础 + 首个Demo | ⏳ 待开始 |
| 031-050 | LangChain + LangGraph | ⏳ 待开始 |
| 051-070 | LoRA微调 | ⏳ 待开始 |
| 071-090 | 分布式RAG平台 | ⏳ 待开始 |
| 091-110 | vLLM部署 | ⏳ 待开始 |
| 111-135 | K8s + LLMOps | ⏳ 待开始 |

---

## 📅 学习安排

### 碎片化时间（每天30-40分钟）

| 时间段 | 内容 | 时长 |
|--------|------|------|
| 通勤 | Google ML Crash Course | 15min |
| 午休 | Machine Learning Yearning | 10min |
| 睡前 | 复习 + 笔记 | 5min |

### 周末加练（2-3小时）

| 内容 | 时长 |
|------|------|
| LangChain Academy教程 | 1h |
| HuggingFace Blog | 30min |
| Reddit r/MachineLearning | 30min |

---

## 第一阶段：AI基础打底（Day 1-30）

### Day 1-10：机器学习基础认知

**每日固定任务**：
1. 视频（40min）：Google ML Crash Course 官方章节精讲
2. 文字（30min）：《Machine Learning Yearning》相关章节
3. 实操（40min）：Python基础、Pandas数据处理

**学习重点**：
- Day 1-5：线性模型、损失函数、梯度下降核心结论（跳过推导）
- Day 6-10：分类任务、基础神经网络、过拟合解决方案

**相关链接**：
- Google ML Crash Course: https://developers.google.com/machine-learning/crash-course
- Machine Learning Yearning: https://book.mln.ai/

### Day 11-20：大模型底层 + Transformer核心

**每日固定任务**：
1. 视频（50min）：吴恩达LLM专项短课
2. 专栏（30min）：Distill.pub Transformer可视化图解教程
3. 论文浅读（20min）：《Attention Is All You Need》
4. 实操（30min）：Hugging Face Transformers基础API调用

**相关链接**：
- 吴恩达LLM课程: https://www.deeplearning.ai/
- Distill.pub: https://distill.pub/
- HuggingFace: https://huggingface.co/

### Day 21-30：RAG基础 + 首个Demo项目

**每日固定任务**：
1. 视频（40min）：DeepLearning.AI RAG专题实战课
2. 文档（30min）：OpenAI Cookbook
3. 论文浅读（20min）：RAG原始论文
4. 项目实操（60min）：搭建单机简易RAG系统

**相关链接**：
- DeepLearning.AI: https://www.deeplearning.ai/
- OpenAI Cookbook: https://cookbook.openai.com/

---

## 第二阶段：LLM核心开发（Day 31-90）

### Day 31-50：LangChain + LangGraph智能体开发

**每日固定任务**：
1. 视频（40min）：斯坦福CS224n应用章节
2. 文字（40min）：LangChain Academy、LangGraph官方教程
3. 实战（60min）：Function Call工具调用、多步骤智能体

**相关链接**：
- LangChain Academy: https://academy.langchain.com/
- LangGraph: https://langchain-ai.github.io/langgraph/

### Day 51-70：LoRA轻量化微调工程化

**每日固定任务**：
1. 视频（40min）：HuggingFace YouTube官方LoRA实操教程
2. 文档（30min）：Transformers、PEFT官方微调文档
3. 论文浅读（20min）：LoRA原文
4. 实操（60min）：单卡完成开源小模型轻量化微调

**相关链接**：
- HuggingFace: https://huggingface.co/
- PEFT: https://huggingface.co/docs/peft

### Day 71-90：分布式企业级RAG平台开发

**每日固定任务**：
1. 专栏（30min）：Hugging Face Blog 向量库分片方案
2. 调研（20min）：Milvus分布式部署文档
3. 开发（70min）：搭建Java+Python混合微服务架构

**项目架构**：
- Java端：用户权限、文件上传、接口限流、日志统计
- Python端：文本解析、Embedding生成、向量入库、LLM问答
- 中间件：Redis缓存、Milvus向量存储、Docker Compose部署

---

## 第三阶段：LLMOps部署（Day 91-135）

### Day 91-110：vLLM高性能推理服务开发

**每日固定任务**：
1. 视频（40min）：vLLM官方部署与调优教程
2. 文档（30min）：vLLM、TGI推理框架参数调优
3. 论文浅读（20min）：PagedAttention论文
4. 实操（60min）：搭建统一LLM网关

### Day 111-135：容器化部署 + K8s弹性扩容 + AI监控

**每日固定任务**：
1. 专栏（30min）：Towards Data Science LLMOps CI/CD
2. 实操（70min）：模型Docker镜像打包、K8s部署
3. 碎片化学习：Two Minute Papers 前沿论文速读

---

## 通用每日打卡模板

```
日期：
今日学习模块：
1. 视频学习时长：___ 学习内容：
2. 文字/文档阅读时长：___ 学习内容：
3. 论文阅读：仅看架构/工程实现 ✅ / 跳过 ❌
4. 代码实操时长：___ 完成功能：
5. 遗留待解决问题：
```

---

## 后端转型专属避坑准则

1. **拒绝无效内卷**：线性代数、概率论、梯度数学推导全部跳过，只记工程可用结论
2. **精准定位赛道**：不做基础模型预训练、不冲顶会科研论文，专注AI工程落地
3. **打造差异化优势**：所有项目必须融入Java后端架构、微服务、运维部署能力
4. **求职精准投递**：只投LLM应用、AI平台后端、LLMOps、知识库研发岗位

---

## 💡 学习原则

1. **不要贪多**：每天只学1-2个概念
2. **不要深究**：跳过数学推导，只记结论
3. **碎片化**：通勤、午休、睡前都可以学
4. **记录**：简单记录学到的概念，不用写长文
