# 小学教学 Agent

> **版本**: v1.0  
> **日期**: 2026-04-28  
> **目标**: 基于 OpenClaw 框架的智能小学教学 Agent

---

## 项目简介

本项目是基于 OpenClaw 框架实现的轻量级小学教学 Agent，覆盖语文、数学、英语三学科，具备知识点追踪、错题收纳、个性化出题等核心能力。

## 核心特性

- **轻量级**: 基于文件系统，无需数据库
- **易部署**: 基于 OpenClaw Agent + Skills 架构
- **个性化**: 针对每个学生的知识掌握状态提供定制化教学
- **可追溯**: 完整的学习记录和错题分析

## 项目结构

```
primary-school-tutor/
├── README.md                    # 项目说明
├── agent.md                     # 完整设计方案
├── openclaw-implementation.md   # OpenClaw 实施方案
├── skills/                       # Skills 目录
│   ├── chinese-tutor/
│   │   └── SKILL.md
│   ├── math-tutor/
│   │   └── SKILL.md
│   ├── english-tutor/
│   │   └── SKILL.md
│   ├── knowledge-tracker/
│   │   └── SKILL.md
│   ├── mistake-collector/
│   │   └── SKILL.md
│   ├── question-generator/
│   │   └── SKILL.md
│   └── progress-analyzer/
│       └── SKILL.md
├── templates/                    # 数据模板
│   ├── profile.json
│   └── knowledge_state.json
└── .gitignore                    # 排除学生数据
```

## 快速开始

### 1. 安装 OpenClaw

参考 [OpenClaw 官方文档](https://docs.openclaw.ai) 安装和配置。

### 2. 安装 Skills

```bash
# 安装学科导师 Skills
openclaw skill add chinese-tutor
openclaw skill add math-tutor
openclaw skill add english-tutor

# 安装功能 Skills
openclaw skill add knowledge-tracker
openclaw skill add mistake-collector
openclaw skill add question-generator
openclaw skill add progress-analyzer
```

### 3. 配置学生数据

复制模板文件到 `students/{student_id}/` 目录：

```bash
cp templates/profile.json students/stu_001/
cp templates/knowledge_state.json students/stu_001/
```

### 4. 启动教学

通过飞书/微信/命令行与 lesson-planner Agent 交互，开始教学。

## 技术栈

- **框架**: OpenClaw
- **语言**: Python / Markdown
- **存储**: 文件系统 (JSON + Markdown)
- **AI 模型**: Moonshot / Claude / GPT-4
- **部署**: 本地 / 服务器

## 核心算法

### 简化版 BKT (贝叶斯知识追踪)

```python
def update_mastery(current_mastery, correct, p_learn=0.15, p_guess=0.2, p_slip=0.1):
    if correct:
        posterior = (current_mastery * (1 - p_slip)) / \
                   (current_mastery * (1 - p_slip) + (1 - current_mastery) * p_guess)
    else:
        posterior = (current_mastery * p_slip) / \
                   (current_mastery * p_slip + (1 - current_mastery) * (1 - p_guess))
    
    new_mastery = posterior + (1 - posterior) * p_learn
    return min(1.0, new_mastery)
```

## 贡献指南

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

---

*基于 [agent.md](agent.md) 设计方案实现，适配 OpenClaw 框架。*
