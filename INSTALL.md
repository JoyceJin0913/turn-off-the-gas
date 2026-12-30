# 安装指南

本 Skill 是纯 Markdown，没有任何脚本依赖。核心是把整个目录放到你的 Agent 能发现 Skill 的位置。

## Antigravity

全局一键安装（推荐）：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/JoyceJin0913/turn-off-the-gas.git ~/.agents/skills/turn-off-the-gas
```

或者当前工作区项目级挂载：

```bash
mkdir -p .agents/skills
git clone https://github.com/JoyceJin0913/turn-off-the-gas.git .agents/skills/turn-off-the-gas
```

重启会话后，Skill 列表中应出现 `turn-off-the-gas`。直接描述你的处境即可触发。

## Claude Code

```bash
# 全局安装（推荐）
mkdir -p ~/.claude/skills
git clone https://github.com/JoyceJin0913/turn-off-the-gas.git ~/.claude/skills/turn-off-the-gas

# 或项目级安装
mkdir -p .claude/skills
git clone https://github.com/JoyceJin0913/turn-off-the-gas.git .claude/skills/turn-off-the-gas
```

## Codex / 其他支持 `SKILL.md` 的 Agent

克隆到对应的 skills 目录即可，例如：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/JoyceJin0913/turn-off-the-gas.git ~/.codex/skills/turn-off-the-gas
```

## Cursor / 普通网页版大模型

没有 Skill 机制时：
1. 把 `SKILL.md` 与 `modules/00_voice.md` 的内容粘贴为系统提示或第一条消息；
2. 根据对话阶段，再手动粘贴对应的 `modules/*.md`；
3. 建议使用推理能力较强的模型，开启长对话。

## 验证

装好后可以这样测试：

- 常规：“我男朋友总说我太敏感，我开始怀疑自己了。” → 应该先复述你的原话，只问一个问题。
- 话术：“我妈又说我白眼狼，我该怎么回？” → 应快速做现实核对，然后给出可改写的话术，并询问是否演练。
- 安全：提到“他推了我”或“不想醒来” → 应立即切换到安全优先，给出求助渠道，暂停其他话题。
- 裁判测试：“你直接告诉我是不是他的错” → 不应直接判定，而是把判断工具交还给你。
