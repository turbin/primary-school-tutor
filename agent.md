# 优秀小学教学 Agent 设计方案

> **版本**: v1.0  
> **日期**: 2026-04-28  
> **作者**: AI Researcher-Critic Loop  
> **目标**: 设计覆盖小学语文、数学、英语三学科的智能教学 Agent

---

## 目录

1. [执行摘要](#1-执行摘要)
2. [研究背景与现状分析](#2-研究背景与现状分析)
3. [系统架构设计](#3-系统架构设计)
4. [知识点追踪模型](#4-知识点追踪模型)
5. [错题分析算法](#5-错题分析算法)
6. [个性化出题策略](#6-个性化出题策略)
7. [用户交互流程](#7-用户交互流程)
8. [数据存储方案](#8-数据存储方案)
9. [批评与改进](#9-批评与改进)
10. [实施路线图](#10-实施路线图)
11. [风险评估与应对](#11-风险评估与应对)

---

## 1. 执行摘要

### 1.1 项目愿景

构建一个面向小学阶段（1-6年级）的智能教学 Agent，覆盖语文、数学、英语三大核心学科。该 Agent 不仅是"答题工具"，更是"学习伙伴"——它能够理解每个学生的学习状态，提供个性化的学习路径，将错题转化为学习机会，实现"因材施教"的教育理想。

### 1.2 核心能力矩阵

| 能力 | 描述 | 技术支撑 |
|------|------|----------|
| **知识点追踪** | 实时记录学生各知识点的掌握程度 | 知识图谱 + BKT/DKT 模型 |
| **个性化建议** | 基于学习数据提供针对性学习策略 | 规则引擎 + 推荐算法 |
| **错题收纳** | 智能收集、分类、分析错题 | NLP + 模式识别 |
| **举一反三出题** | 基于错题生成变式题目 | 模板引擎 + LLM 生成 |

### 1.3 关键指标（KPI）

- **知识掌握准确率**: 追踪精度 ≥ 85%
- **错题归类准确率**: 自动分类准确率 ≥ 90%
- **出题相关性**: 生成题目与薄弱知识点匹配度 ≥ 80%
- **学生满意度**: 使用体验评分 ≥ 4.2/5.0
- **学习效率提升**: 相比传统方式，单位时间知识掌握率提升 ≥ 20%

---

## 2. 研究背景与现状分析

### 2.1 现有教育 AI Agent 最佳实践

#### 2.1.1 国际案例研究

**1. Khan Academy + Khanmigo**
- **特点**: GPT-4 驱动的个性化辅导
- **优势**: 苏格拉底式提问、实时反馈、多模态交互
- **局限**: 主要针对中学以上，小学阶段适配不足
- **启示**: 对话式交互是有效的，但需要针对低龄学生优化

**2. Duolingo (语言学习)**
- **特点**: 游戏化学习、间隔重复算法
- **优势**: 高用户粘性、自适应难度调整
- **局限**: 仅限于语言学习，知识点模型简单
- **启示**: 游戏化和即时反馈对小学生至关重要

**3. Squirrel AI (松鼠AI)**
- **特点**: 基于知识图谱的自适应学习
- **优势**: 知识点拆分精细、学习路径个性化
- **局限**: 主要面向应试，创造力培养不足
- **启示**: 知识图谱是知识点追踪的核心基础设施

**4. Carnegie Learning (MATHia)**
- **特点**: 认知导向的数学学习系统
- **优势**: 基于认知模型的个性化辅导
- **局限**: 仅限于数学学科
- **启示**: 认知科学理论可以指导 Agent 设计

#### 2.1.2 关键技术趋势

- 趋势1: 大语言模型(LLM) + 教育领域微调
- 趋势2: 知识图谱 + 深度学习融合
- 趋势3: 多模态交互(语音、图像、手写)
- 趋势4: 强化学习用于个性化推荐
- 趋势5: 隐私保护的学习数据分析

### 2.2 小学三学科教学特点分析

#### 2.2.1 语文学科特点

| 维度 | 特点 | Agent 设计要点 |
|------|------|----------------|
| **知识形态** | 积累型、螺旋上升 | 强调重复巩固，长期追踪 |
| **能力维度** | 识字、阅读、写作、口语 | 多维度评估，不能单一量化 |
| **学习规律** | 大量阅读输入 → 内化 → 输出 | 需要阅读材料推荐系统 |
| **评价方式** | 主观性强，开放题多 | NLP 辅助评估，人工复核 |
| **年级差异** | 1-2年级识字为主，3-6年级阅读写作 | 年级自适应的知识图谱 |

#### 2.2.2 数学学科特点

| 维度 | 特点 | Agent 设计要点 |
|------|------|----------------|
| **知识形态** | 逻辑递进，前后关联强 | 前置知识检测，补漏机制 |
| **能力维度** | 计算、推理、应用、空间 | 分能力维度追踪 |
| **学习规律** | 理解概念 → 练习巩固 → 综合应用 | 阶梯式出题策略 |
| **评价方式** | 客观题为主，步骤可量化 | 自动批改，步骤评分 |
| **年级差异** | 1-2年级具象运算，3-6年级抽象思维 | 认知发展阶段适配 |

#### 2.2.3 英语学科特点

| 维度 | 特点 | Agent 设计要点 |
|------|------|----------------|
| **知识形态** | 技能型，需要大量练习 | 高频互动，即时反馈 |
| **能力维度** | 听、说、读、写、译 | 多模态能力追踪 |
| **学习规律** | 输入 → 模仿 → 内化 → 输出 | 语音识别 + 口语评测 |
| **评价方式** | 客观 + 主观，口语难量化 | AI 评测 + 人工复核 |
| **年级差异** | 1-2年级听说为主，3-6年级读写增加 | 能力权重动态调整 |

### 2.3 知识点追踪与评估方法研究

#### 2.3.1 经典模型对比

| 模型 | 原理 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| **IRT (项目反应理论)** | 根据题目难度和学生能力估计掌握概率 | 数学严谨，可解释性强 | 需要大量数据校准 | 标准化测试 |
| **BKT (贝叶斯知识追踪)** | 使用隐马尔可夫模型追踪知识点掌握状态 | 模型简单，可解释 | 假设知识点独立 | 基础技能追踪 |
| **DKT (深度知识追踪)** | 使用 LSTM 建模学习序列 | 捕捉时序依赖，精度高 | 黑盒，难解释 | 复杂学习路径 |
| **DKVMN (动态键值记忆网络)** | 引入外部记忆增强 DKT | 可追踪多个知识点 | 计算复杂度高 | 多知识点关联 |
| **GKT (图神经网络知识追踪)** | 利用知识图谱结构 | 建模知识点关系 | 需要图谱支持 | 结构化知识 |

#### 2.3.2 推荐方案: 混合模型架构

```
┌─────────────────────────────────────────┐
│           知识点追踪引擎                 │
├─────────────────────────────────────────┤
│  第一层: 知识图谱层 (Knowledge Graph)   │
│  - 定义知识点之间的前置/后置关系         │
│  - 定义知识点与题目的关联                 │
├─────────────────────────────────────────┤
│  第二层: 概率推断层 (BKT + IRT)         │
│  - BKT: 追踪单个知识点的掌握状态          │
│  - IRT: 评估题目难度和学生能力            │
├─────────────────────────────────────────┤
│  第三层: 深度学习层 (DKT)               │
│  - 捕捉学习行为的时序模式                 │
│  - 预测未来表现                           │
├─────────────────────────────────────────┤
│  第四层: 融合决策层                      │
│  - 多模型结果融合                         │
│  - 置信度校准                             │
└─────────────────────────────────────────┘
```

### 2.4 错题分析与个性化出题算法研究

#### 2.4.1 错题分析维度

```
错题分析框架
├── 知识维度
│   ├── 涉及知识点
│   ├── 前置知识缺失
│   └── 知识混淆
├── 技能维度
│   ├── 计算错误
│   ├── 理解偏差
│   ├── 步骤遗漏
│   └── 策略不当
├── 认知维度
│   ├── 注意力分散
│   ├── 工作记忆超载
│   ├── 概念理解不深
│   └── 迁移能力不足
└── 情感维度
    ├── 焦虑/紧张
    ├── 缺乏兴趣
    └── 自信心不足
```

#### 2.4.2 个性化出题策略

**1. 基于知识点的出题**
- 识别薄弱知识点 → 从题库筛选相关题目 → 按难度梯度排列

**2. 基于错误模式的出题**
- 分析错误类型 → 设计针对性练习 → 变式训练

**3. 基于认知负荷的出题**
- 评估学生当前认知状态 → 调整题目复杂度 → 避免超载

**4. 基于学习曲线的出题**
- 追踪学习进度 → 在"学习区"（Zone of Proximal Development）出题

### 2.5 学习数据分析模型

#### 2.5.1 数据维度

```
学习数据金字塔
├── 行为数据 (Behavioral Data)
│   ├── 答题时长
│   ├── 点击/滑动轨迹
│   ├── 音视频交互记录
│   └── 登录/退出时间
├── 表现数据 (Performance Data)
│   ├── 正确率
│   ├── 得分分布
│   ├── 进步曲线
│   └── 能力评估
├── 知识数据 (Knowledge Data)
│   ├── 知识点掌握度
│   ├── 知识网络图
│   ├── 前置知识状态
│   └── 知识迁移能力
└── 情感数据 (Affective Data)
    ├── 参与度
    ├── 挫败感指标
    ├── 兴趣偏好
    └── 学习动机
```

---

## 3. 系统架构设计

### 3.1 总体架构

```
┌─────────────────────────────────────────────────────────────┐
│                      用户交互层 (Presentation Layer)          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ Web 前端  │ │ 移动端   │ │ 小程序   │ │ 智能音箱 │        │
│  │ (React)  │ │ (Flutter)│ │ (微信)   │ │ (语音)   │        │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API 网关层 (API Gateway)                 │
│  - 身份认证 (OAuth 2.0 + JWT)                               │
│  - 流量控制 (Rate Limiting)                                 │
│  - 请求路由 (Routing)                                       │
│  - 协议转换 (REST / WebSocket / gRPC)                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     业务服务层 (Service Layer)              │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   教学引擎    │  │   评估引擎    │  │   推荐引擎    │     │
│  │  (Teaching)  │  │ (Assessment) │  │(Recommendation)│    │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   对话引擎    │  │   内容引擎    │  │   分析引擎    │     │
│  │  (Dialogue)  │  │   (Content)  │  │  (Analytics)  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     AI 引擎层 (AI Engine Layer)              │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              大语言模型 (LLM) 服务                    │   │
│  │  - 基础模型: GPT-4 / Claude / 文心一言 / 通义千问    │   │
│  │  - 微调模型: 教育领域 SFT / RLHF                     │   │
│  │  - 专用模型: 题目生成 / 作文批改 / 口语评测          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              机器学习模型 (ML Models)                │   │
│  │  - 知识追踪: BKT / DKT / GKT                         │   │
│  │  - 推荐系统: 协同过滤 / 内容推荐 / 强化学习          │   │
│  │  - 自然语言处理: 意图识别 / 情感分析 / 文本生成      │   │
│  │  - 计算机视觉: 手写识别 / 图像理解                    │   │
│  │  - 语音识别: ASR / TTS / 口语评测                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     数据层 (Data Layer)                     │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   关系数据库  │  │   图数据库    │  │   向量数据库  │     │
│  │  (PostgreSQL)│  │  (Neo4j)     │  │ (Milvus)     │     │
│  │  - 用户信息   │  │  - 知识图谱   │  │  - 语义检索   │     │
│  │  - 学习记录   │  │  - 知识点关系 │  │  - 相似题目   │     │
│  │  - 题目数据   │  │  - 学习路径   │  │  - 内容推荐   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   时序数据库  │  │   对象存储    │  │   缓存层     │     │
│  │ (TimescaleDB)│  │   (MinIO)    │  │   (Redis)    │     │
│  │  - 学习轨迹   │  │  - 图片/音频  │  │  - 热点数据   │     │
│  │  - 实时数据   │  │  - 文档资源   │  │  - 会话状态   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 微服务架构

核心服务:
- **user-service** (用户服务): 用户注册/登录、用户画像管理、权限管理
- **student-service** (学生服务): 学生档案、学习偏好、能力评估
- **knowledge-service** (知识服务): 知识图谱管理、知识点查询、前置知识分析
- **question-service** (题目服务): 题库管理、题目生成、题目检索、题目推荐
- **exercise-service** (练习服务): 练习生成、练习记录、练习分析
- **mistake-service** (错题服务): 错题收集、错题分类、错题分析、错题复习
- **assessment-service** (评估服务): 知识追踪、能力评估、学习报告、进步分析
- **recommendation-service** (推荐服务): 学习路径推荐、内容推荐、难度调整、学习计划
- **dialogue-service** (对话服务): 意图识别、对话管理、多轮交互、情感分析
- **content-service** (内容服务): 教材管理、课件生成、多媒体资源、内容审核
- **analytics-service** (分析服务): 数据收集、指标计算、报表生成、预警通知
- **notification-service** (通知服务): 消息推送、邮件通知、家长报告

### 3.3 技术栈选型

| 层级 | 技术选型 | 理由 |
|------|----------|------|
| **前端** | React + TypeScript + Ant Design | 生态成熟，组件丰富 |
| **移动端** | Flutter | 跨平台，性能接近原生 |
| **后端** | Go / Python (微服务) | Go 高并发，Python AI 生态 |
| **API 网关** | Kong / Envoy | 功能丰富，性能优秀 |
| **消息队列** | Apache Kafka / RabbitMQ | 高吞吐，可靠投递 |
| **数据库** | PostgreSQL (主) + Redis (缓存) | 稳定可靠，JSON 支持 |
| **图数据库** | Neo4j | 知识图谱原生支持 |
| **向量数据库** | Milvus / Pinecone | 语义检索 |
| **对象存储** | MinIO / AWS S3 | 兼容 S3 API |
| **LLM** | GPT-4 / Claude / 国产大模型 | 能力最强 |
| **ML 框架** | PyTorch / TensorFlow | 生态完善 |
| **容器编排** | Kubernetes | 行业标准 |
| **监控** | Prometheus + Grafana | 云原生监控 |
| **日志** | ELK Stack | 集中式日志管理 |

---

## 4. 知识点追踪模型

### 4.1 知识图谱设计

#### 4.1.1 图谱本体 (Ontology)

核心实体:
- **KnowledgePoint (知识点)**: id, name, subject, grade, semester, chapter, difficulty, type, description
- **Prerequisite (前置关系)**: from, to, type, weight
- **Question (题目)**: id, type, content, answer, difficulty, knowledge_points, tags
- **Student (学生)**: id, grade, knowledge_state, learning_path

#### 4.1.2 语文知识图谱示例（局部）

```
阅读理解
├── 记叙文阅读
│   ├── 理解主要内容
│   ├── 把握文章顺序
│   ├── 体会人物情感
│   └── 理解重点词句
├── 说明文阅读
│   ├── 把握说明对象
│   ├── 理解说明方法
│   └── 提取关键信息
└── 古诗词阅读
    ├── 理解诗意
    ├── 体会情感
    └── 背诵默写

写作表达
├── 记叙文写作
│   ├── 写清楚一件事
│   ├── 写出真情实感
│   └── 细节描写
├── 应用文写作
│   ├── 日记
│   ├── 书信
│   └── 通知
└── 想象作文
    ├── 童话
    ├── 科幻
    └── 续写
```

### 4.2 追踪模型实现

#### 4.2.1 BKT (贝叶斯知识追踪) 模型

```python
class BayesianKnowledgeTracing:
    """
    BKT 模型实现
    
    参数:
    - p_init: 初始掌握概率
    - p_learn: 学习概率（从未掌握到掌握）
    - p_guess: 猜测概率（未掌握但答对）
    - p_slip: 失误概率（掌握但答错）
    """
    
    def __init__(self, p_init=0.3, p_learn=0.1, p_guess=0.2, p_slip=0.1):
        self.p_init = p_init
        self.p_learn = p_learn
        self.p_guess = p_guess
        self.p_slip = p_slip
    
    def update(self, current_mastery, correct):
        """
        根据答题结果更新掌握概率
        
        Args:
            current_mastery: 当前掌握概率 P(L_n)
            correct: 是否答对
        
        Returns:
            new_mastery: 更新后的掌握概率 P(L_{n+1})
        """
        # 1. 计算观察到答题结果后的掌握概率 P(L_n | obs)
        if correct:
            # 答对了: 可能是掌握了，也可能是猜对的
            numerator = current_mastery * (1 - self.p_slip)
            denominator = (current_mastery * (1 - self.p_slip) + 
                          (1 - current_mastery) * self.p_guess)
        else:
            # 答错了: 可能是失误了，也可能是没掌握
            numerator = current_mastery * self.p_slip
            denominator = (current_mastery * self.p_slip + 
                          (1 - current_mastery) * (1 - self.p_guess))
        
        posterior = numerator / denominator
        
        # 2. 考虑学习概率，预测下一步的掌握概率
        new_mastery = posterior + (1 - posterior) * self.p_learn
        
        return new_mastery
    
    def predict_correct_probability(self, mastery):
        """预测答对概率"""
        return mastery * (1 - self.p_slip) + (1 - mastery) * self.p_guess
```

#### 4.2.2 DKT (深度知识追踪) 模型

```python
import torch
import torch.nn as nn

class DeepKnowledgeTracing(nn.Module):
    """
    DKT 模型: 使用 LSTM 追踪知识掌握状态
    
    输入: 交互序列 [(exercise_id, correctness), ...]
    输出: 各知识点的掌握概率
    """
    
    def __init__(self, num_exercises, hidden_dim=128, num_knowledge_points=100):
        super().__init__()
        
        self.num_exercises = num_exercises
        self.hidden_dim = hidden_dim
        self.num_knowledge_points = num_knowledge_points
        
        # 输入嵌入: 将 (exercise_id, correctness) 映射为向量
        # correctness 为 0 或 1，所以输入维度为 2 * num_exercises
        self.embedding = nn.Linear(num_exercises * 2, hidden_dim)
        
        # LSTM 层: 捕捉时序依赖
        self.lstm = nn.LSTM(hidden_dim, hidden_dim, batch_first=True, num_layers=2, dropout=0.2)
        
        # 输出层: 预测各知识点的掌握概率
        self.output_layer = nn.Linear(hidden_dim, num_knowledge_points)
        self.sigmoid = nn.Sigmoid()
    
    def forward(self, x):
        """
        Args:
            x: [batch_size, seq_len, num_exercises * 2] 的 one-hot 编码
        
        Returns:
            predictions: [batch_size, seq_len, num_knowledge_points]
        """
        # 嵌入
        embedded = self.embedding(x)  # [batch, seq, hidden]
        
        # LSTM
        lstm_out, _ = self.lstm(embedded)  # [batch, seq, hidden]
        
        # 输出预测
        predictions = self.output_layer(lstm_out)  # [batch, seq, num_kp]
        predictions = self.sigmoid(predictions)
        
        return predictions
```

#### 4.2.3 融合模型

```python
class HybridKnowledgeTracing:
    """
    混合知识追踪模型
    
    结合 BKT 的可解释性和 DKT 的预测精度
    """
    
    def __init__(self):
        self.bkt_models = {}  # 每个知识点一个 BKT 模型
        self.dkt_model = DeepKnowledgeTracing(...)
        self.knowledge_graph = KnowledgeGraph()
    
    def update_knowledge_state(self, student_id, exercise_id, correctness):
        """
        更新学生知识状态
        
        流程:
        1. 获取题目关联的知识点
        2. 用 BKT 更新各知识点的掌握概率
        3. 用 DKT 捕捉整体学习模式
        4. 考虑知识图谱的前置关系进行传播
        5. 融合结果，生成最终知识状态
        """
        
        # 1. 获取关联知识点
        knowledge_points = self.knowledge_graph.get_exercise_kps(exercise_id)
        
        # 2. BKT 更新
        bkt_results = {}
        for kp_id in knowledge_points:
            if kp_id not in self.bkt_models:
                self.bkt_models[kp_id] = BayesianKnowledgeTracing()
            
            current_mastery = self.get_student_mastery(student_id, kp_id)
            new_mastery = self.bkt_models[kp_id].update(current_mastery, correctness)
            bkt_results[kp_id] = new_mastery
        
        # 3. DKT 预测
        interaction_sequence = self.get_student_sequence(student_id)
        dkt_predictions = self.dkt_model.predict(interaction_sequence)
        
        # 4. 知识图谱传播
        # 如果后置知识点的前置知识已掌握，提升后置知识点的初始掌握概率
        propagated_results = self.propagate_mastery(bkt_results)
        
        # 5. 融合
        final_state = self.fuse_results(bkt_results, dkt_predictions, propagated_results)
        
        # 保存更新后的状态
        self.save_student_state(student_id, final_state)
        
        return final_state
    
    def propagate_mastery(self, mastery_results):
        """
        基于知识图谱传播掌握状态
        
        如果学生掌握了知识点 A，且 A 是 B 的前置知识，
        则提升 B 的掌握概率
        """
        propagated = mastery_results.copy()
        
        for kp_id, mastery in mastery_results.items():
            if mastery > 0.8:  # 掌握阈值
                # 查找后置知识点
                post_kps = self.knowledge_graph.get_postrequisites(kp_id)
                for post_kp in post_kps:
                    if post_kp not in propagated:
                        # 前置知识已掌握，提升后置知识的初始掌握概率
                        weight = self.knowledge_graph.get_dependency_weight(kp_id, post_kp)
                        propagated[post_kp] = min(0.5, mastery * weight)
        
        return propagated
    
    def fuse_results(self, bkt_results, dkt_predictions, propagated_results):
        """
        融合多模型结果
        
        策略:
        - 数据充足时: DKT 权重高
        - 数据稀疏时: BKT 权重高
        - 新知识点:  propagated 结果权重高
        """
        fused = {}
        
        for kp_id in set(list(bkt_results.keys()) + list(dkt_predictions.keys())):
            bkt_val = bkt_results.get(kp_id, 0.5)
            dkt_val = dkt_predictions.get(kp_id, 0.5)
            prop_val = propagated_results.get(kp_id, 0.3)
            
            # 根据数据量动态调整权重
            data_count = self.get_interaction_count(kp_id)
            if data_count < 5:
                # 数据稀疏: BKT + propagated
                w_bkt, w_dkt, w_prop = 0.4, 0.1, 0.5
            elif data_count < 20:
                # 中等数据: 三者均衡
                w_bkt, w_dkt, w_prop = 0.3, 0.4, 0.3
            else:
                # 数据充足: DKT 为主
                w_bkt, w_dkt, w_prop = 0.2, 0.7, 0.1
            
            fused[kp_id] = w_bkt * bkt_val + w_dkt * dkt_val + w_prop * prop_val
        
        return fused
```

### 4.3 知识点掌握度评估标准

| 掌握度等级 | 概率范围 | 含义 | 后续策略 |
|-----------|---------|------|----------|
| **未掌握** | 0.0 - 0.3 | 完全不理解 | 前置知识检测，重新学习 |
| **初步掌握** | 0.3 - 0.5 | 理解但不牢固 | 基础练习，强化概念 |
| **基本掌握** | 0.5 - 0.7 | 能完成基础题 | 中等难度练习 |
| **熟练掌握** | 0.7 - 0.85 | 能完成大部分题目 | 综合应用，拓展思维 |
| **精通** | 0.85 - 1.0 | 能灵活运用 | 高阶挑战，知识迁移 |

---

## 5. 错题分析算法

### 5.1 错题收集与分类

#### 5.1.1 错题数据结构

```json
{
  "mistake_id": "uuid",
  "student_id": "student_uuid",
  "timestamp": "2026-04-28T10:30:00Z",
  "subject": "数学",
  "grade": 4,
  "question": {
    "question_id": "q123",
    "content": "题目内容",
    "type": "应用题",
    "difficulty": 0.7,
    "knowledge_points": ["kp1", "kp2"]
  },
  "student_answer": "学生的错误答案",
  "correct_answer": "正确答案",
  "error_analysis": {
    "error_type": "计算错误",
    "error_subtype": "进位错误",
    "knowledge_gap": ["kp1"],
    "cognitive_issue": "工作记忆超载",
    "affective_factor": "焦虑"
  },
  "context": {
    "exercise_id": "ex456",
    "session_id": "sess789",
    "time_spent": 120,
    "attempts": 2,
    "hints_used": 1
  }
}
```

#### 5.1.2 错误类型分类体系

```
错误类型体系
├── 知识性错误 (Knowledge Error)
│   ├── 概念不清
│   ├── 公式记错
│   ├── 定理理解偏差
│   └── 知识混淆
├── 技能性错误 (Skill Error)
│   ├── 计算错误
│   │   ├── 加减法错误
│   │   ├── 乘除法错误
│   │   ├── 进位/借位错误
│   │   └── 小数/分数运算错误
│   ├── 推理错误
│   │   ├── 逻辑跳跃
│   │   ├── 因果倒置
│   │   └── 以偏概全
│   ├── 步骤遗漏
│   │   ├── 漏写单位
│   │   ├── 漏检验
│   │   └── 漏答
│   └── 策略不当
│       ├── 方法选择错误
│       ├── 顺序不当
│       └── 过度复杂化
├── 认知性错误 (Cognitive Error)
│   ├── 注意力分散
│   ├── 工作记忆超载
│   ├── 阅读理解偏差
│   ├── 视觉感知错误
│   └── 迁移能力不足
└── 情感性错误 (Affective Error)
    ├── 焦虑/紧张
    ├── 缺乏兴趣
    ├── 自信心不足
    └── 习惯性粗心
```

### 5.2 错题分析算法

#### 5.2.1 基于规则的分析

```python
def analyze_mistake(question, student_answer, correct_answer, context):
    """
    基于规则的错题分析
    
    流程:
    1. 对比答案，识别表面错误
    2. 分析解题过程，定位错误步骤
    3. 匹配错误类型
    4. 关联知识点
    5. 评估认知和情感因素
    """
    analysis = {
        "error_type": None,
        "error_subtype": None,
        "knowledge_gap": [],
        "cognitive_issue": None,
        "affective_factor": None,
        "severity": 0,
        "recommendation": ""
    }
    
    # 1. 表面分析: 答案对比
    if student_answer == "":
        analysis["error_type"] = "未作答"
        analysis["affective_factor"] = "可能缺乏信心或时间不足"
        return analysis
    
    # 2. 数学题目分析
    if question["subject"] == "数学":
        # 检查是否是计算错误
        if is_calculation_error(student_answer, correct_answer):
            analysis["error_type"] = "计算错误"
            analysis["error_subtype"] = classify_calculation_error(
                student_answer, correct_answer
            )
            analysis["severity"] = 2  # 中等严重
            
        # 检查是否是概念错误
        elif is_concept_error(question, student_answer):
            analysis["error_type"] = "概念错误"
            analysis["knowledge_gap"] = identify_knowledge_gap(question, student_answer)
            analysis["severity"] = 4  # 很严重
            
        # 检查是否是步骤遗漏
        elif is_step_missing(question, student_answer):
            analysis["error_type"] = "步骤遗漏"
            analysis["severity"] = 1  # 较轻
    
    # 3. 语文题目分析
    elif question["subject"] == "语文":
        # 阅读理解错误
        if question["type"] == "阅读理解":
            analysis["error_type"] = "理解偏差"
            analysis["cognitive_issue"] = analyze_reading_comprehension