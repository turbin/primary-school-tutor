---
name: knowledge-tracker
description: >
  追踪学生知识点掌握状态。当学生完成练习、答对/答错题目时自动调用，
  更新知识掌握度。使用简化版 BKT 算法。
type: utility
---

# 知识追踪器

## 核心功能
- 读取/更新 knowledge_state.json
- 计算知识点掌握度 (0.0 - 1.0)
- 识别薄弱知识点
- 推荐学习路径

## 数据结构
```json
{
  "student_id": "stu_001",
  "last_updated": "2026-04-28T10:30:00Z",
  "subjects": {
    "math": {
      "kp_001": {
        "name": "小数乘法",
        "mastery": 0.65,
        "interactions": 12,
        "correct_count": 8,
        "last_practice": "2026-04-28"
      }
    }
  }
}
```

## 简化 BKT 算法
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

## 掌握度等级
- 0.0-0.3: 未掌握 (红色)
- 0.3-0.5: 初步掌握 (橙色)
- 0.5-0.7: 基本掌握 (黄色)
- 0.7-0.85: 熟练掌握 (绿色)
- 0.85-1.0: 精通 (深绿)
