# Research Agent 🤖

智能研究助手 - 自动化信息搜集与分析

## 🎯 项目目标

构建一个智能化的研究 Agent，能够：
- 自动搜集互联网信息
- 整理和分析数据
- 生成结构化报告

## 🏗️ 开发分工

| 环境 | Agent | 模型 | 职责 |
|------|-------|------|------|
| 本地 Mac | CodeX | GPT 5.4 | 主力开发 |
| 云端 Ubuntu | Claude Code | bailian/MiniMax-M2.5 | 辅助开发 |

## 🌿 分支策略

```
main          - 生产分支 (保护)
develop       - 开发主分支
feature/*     - 功能分支
hotfix/*      - 紧急修复
release/*     - 发布分支
```

## 🚀 快速开始

```bash
# 克隆项目
git clone git@github.com:Lyndall24/research-agent.git
cd research-agent

# 开发流程
git checkout develop
git checkout -b feature/your-feature
# ... 开发 ...
git push origin feature/your-feature
```

## 📁 项目结构

```
research-agent/
├── src/           # 源代码
├── tests/         # 测试
├── docs/          # 文档
├── scripts/       # 脚本
└── config/        # 配置
```

## 📝 License

MIT
