---
name: mistake-collector
description: >
  收集、分类、分析学生错题。当学生答错题目时自动调用，
  记录错题并分析错误原因。
type: utility
---

# 错题收纳器

## 核心功能
- 记录错题到 mistakes/{subject}.json
- 分析错误类型
- 关联知识点
- 生成复习计划

## 数据结构
```json
{
  "mistake_id": "m_001",
  "timestamp": "2026-04-28T10:30:00Z",
  "subject": "math",
  "question": "3.5 × 2.4 = ?",
  "student_answer": "8.4",
  "correct_answer": "8.40",
  "error_type": "计算错误",
  "error_subtype": "小数位数错误",
  "knowledge_point": "小数乘法",
  "review_count": 0,
  "next_review": "2026-04-29"
}
```

## 错误类型分类
- 知识性错误: 概念不清、公式记错
- 技能性错误: 计算错误、步骤遗漏
- 认知性错误: 注意力分散、理解偏差
- 情感性错误: 焦虑、粗心
