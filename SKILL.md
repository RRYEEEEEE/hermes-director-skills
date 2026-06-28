---
name: hermes-director-skills
description: |
  影视创作全流程技能库 — 35篇来自大师导演/编剧/摄影/动作指导/后期的方法论文档。
  覆盖概念→剧本→前期→拍摄→后期→发行的完整六阶段管线。
  适用于AI短剧、抖音、B站视频创作。
version: 1.0.0
author: Hermes Agent + Nous Research
triggers:
  - "帮我拍" / "短剧" / "AI短剧" / "抖音创作" / "B站视频"
  - "导演技巧" / "编剧" / "怎么写剧本" / "分镜" / "拍摄技巧"
  - "动作设计" / "打斗" / "武术指导" / "枪战"
  - "剪辑" / "调色" / "声音设计" / "后期"
  - "电影" / "影视创作" / "视频制作" / "创作卡住了"
  - "故事结构" / "对话写作" / "角色设计"
  - "灯光" / "摄影" / "构图" / "镜头"
---

# Hermes Director Skills — 影视创作全流程技能库

> 35篇技能文档，覆盖6大领域，从概念到成片。

## 快速导航

| 领域 | 目录 | 篇数 | 何时加载 |
|------|------|------|----------|
| 🎬 导演 | [directing/](directing/) | 6 | 视觉风格、叙事结构问题 |
| ✍️ 编剧 | [screenwriting/](screenwriting/) | 6 | 故事、对话、结构问题 |
| 📷 摄影 | [cinematography/](cinematography/) | 6 | 灯光、构图、调度问题 |
| 🎨 分镜 | [storyboarding/](storyboarding/) | 5 | 画分镜、视觉规划 |
| 🥋 动作 | [action/](action/) | 6 | 打斗编排、武术设计 |
| 🎞️ 后期 | [post-production/](post-production/) | 4 | 剪辑、声音、调色 |

## 工作流状态机

```
CONCEPT → SCRIPT → PREP → SHOOT → POST → DISTRIBUTE
   ↓        ↓       ↓       ↓       ↓
  麦基     菲尔德   分镜    迪金斯   默奇
  考夫曼   戈德曼   动作    调度法   声音
  奉俊昊   索金     QC      镜头册   调色
```

## 触发规则

当用户提出以下需求时，自动加载对应领域的SKILL.md：

- **"帮我拍…" / "新项目"** → 加载本SKILL.md，按工作流引导
- **故事/结构/对话问题** → 先加载 `screenwriting/SKILL.md`
- **画面/灯光/构图问题** → 先加载 `cinematography/SKILL.md`
- **分镜/视觉规划** → 先加载 `storyboarding/SKILL.md`
- **打斗/动作设计** → 先加载 `action/SKILL.md`
- **剪辑/声音/调色** → 先加载 `post-production/SKILL.md`
- **"XX导演怎么做的"** → 直接从对应目录加载具体文档

## 如何使用这个技能库

### Hermes Agent
技能已注册在 `~/.hermes/skills/filmmaking-master/`，会自动触发。

### Codex (OpenAI Codex CLI)
```bash
# 安装到 Codex
codex skills install https://github.com/RRYEEEEEE/hermes-director-skills

# 手动使用
codex skill load hermes-director-skills

# Codex 会在以下场景自动触发：
# "帮我设计这个短剧的分镜"
# "这段对话怎么写更好？"
# "打斗场景怎么拍？"
```

### Claude Code / Cursor
```bash
# Claude Code
claude skills install hermes-director-skills

# Cursor
# 将仓库克隆到 ~/.cursor/skills/ 或项目 .cursor/skills/
```

### 手动
直接阅读对应领域的SKILL.md或具体大师文档。

## 提示词模板

**开始新项目：**
```
我正在做一个AI短剧项目，[题材/平台/目标]。
请按照导演技能库的六阶段工作流，帮我从概念阶段开始。
```

**卡在某个阶段：**
```
我的[对话/打斗/分镜/调色]有问题，请用导演技能库中的相关方法帮我诊断。
```

**快速出片：**
```
帮我快速完成一集1分钟短剧的[分镜/拍摄计划/后期管线]。
使用技能库中的加速模板。
```

## 自适应进化

此技能库是活文档。每次使用后，Agent会记录你的偏好并自动优化：
- 跳过频率高的步骤 → 标记为可选
- 反复卡住的步骤 → 添加更详细指导
- 用户偏好（风格/工具/节奏）→ 固化到技能中
