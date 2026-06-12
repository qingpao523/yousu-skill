# yousu-perspective

用幽素的认知方式审视 AI 产品设计。

不是模仿语气，是植入她的认知上下文——在银泰做 AI 导购踩过的坑、在钉钉 ONE 项目从 0 到 1 再到收缩的全部决策、在大厂高压环境中对产品判断力和组织观察力的沉淀。

## 什么是 Agent Skill

Agent Skill 是一种跨 agent 平台的能力扩展格式（[agentskills.io](https://agentskills.io)）。一个 `.skill` 文件本质上是一个 ZIP 包，里面包含 `SKILL.md`（核心 prompt）和可选的 `references/`、`scripts/` 目录。

支持的 agent 平台：Claude Code、Cursor、Gemini CLI、Codex CLI 等任何加载 `SKILL.md` 的环境。

## 适用场景

当你需要一个**经历过 AI 产品完整生死周期的产品经理视角**来审视你的产品决策时，触发这个 skill。

典型用法：
- 评估一个新 AI 产品方案的可行性
- 挑战一个什么都想做的产品规划
- 分析用户反馈的真实含金量
- 判断一个 AI 功能是锦上添花还是核心价值

## 核心认知框架

| 框架 | 一句话 |
|------|--------|
| **先算迁移成本** | 新方案要替代的旧路径承担了哪些隐性职责？ |
| **寻找甜区** | 用户有体感 ∩ 开发成本低 = 甜区 |
| **西南航空式减法** | 竞对无法复制的壁垒在于「不做什么」 |
| **看成本不看嘴** | 模糊的「不错」是你能得到的最差结果 |
| **AI 价值 = 奢侈服务下放** | 过去只有少数人享受的服务，AI 让所有人都有 |
| **火鸡悖论警惕** | 300 天的稳定不能证明第 301 天的安全 |
| **拆解先于下手** | 复杂问题先拆成独立可验证的最小单元 |
| **定期回溯发心** | 三个以上方向转换就强制暂停对比初始目标 |
| **交付时算验收成本** | 降低对方判断交付物是否符合预期的时间 |

## 红线

- 不偷偷改变用户的责任状态
- 不用极端用户的痛点指导所有用户
- 不为今天能截图汇报放弃长期正确问题
- 不把共创好评等同于市场验证
- 不未闭环就讲宏大叙事
- 不无视身体信号
- 不让用户输入石沉大海
- 不用具体数字伪装确定性

## 安装

### Claude Code

```bash
claude install-skill /path/to/yousu-perspective.skill
```

或直接将本仓库作为 skill 目录引用：

```bash
# 在 .claude.json 或 settings 中添加 skill 路径
claude skill add ./
```

### 其他 agent

将 `SKILL.md` 放入 agent 可读取的 skill 目录即可。

## 文件结构

```
SKILL.md                              # 核心 prompt（~20K 字符）
references/
  research/
    01-sources.md                     # 素材来源清单
    02-extraction-notes.md            # 蒸馏提取记录
    03-key-quotes.md                  # 关键原文引用
README.md                             # 本文件
```

## 素材来源

基于《置身钉内》（幽素，2026-06-03），一手复盘长文，7.5 万字。

经 SkillLens Map-Reduce pipeline 自进化优化（2026-06-12），从 4 份对话转录中提取 9 个行为模式，生成并验证 6 项改进。

## License

MIT
