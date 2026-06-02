# git-repo-report

自动分析 Git 仓库并生成美化推荐报告的 WorkBuddy Skill。

输入一个 Git 仓库 URL，自动完成**克隆 → 深度分析 → 生成 HTML 报告**，报告可直接截图或复制发飞书。

## 效果预览

报告采用卡片式布局，深蓝渐变 Banner + 白底正文 + 暖黄推荐区，包含：

- **标题区**：项目名 + 一句话概括
- **链接区**：仓库 URL
- **内容区**：是什么 → 支持什么 → 怎么用 → 输出什么 → 注意事项
- **推荐区**：适合谁 → 核心亮点 → 推荐场景 → 评分

## 快速安装

```bash
# 1. 克隆到 WorkBuddy Skills 目录
git clone https://github.com/GiaoTime/git-repo-report-Skill.git ~/.workbuddy/skills/git-repo-report

# 2. 验证安装
ls ~/.workbuddy/skills/git-repo-report/SKILL.md
```

安装后在 WorkBuddy 中说"分析这个仓库"或"做个推荐报告"即可触发。

## 使用方式

给 WorkBuddy 一个 Git 仓库 URL，加上触发词：

```
分析这个仓库 https://github.com/user/repo
```

```
给 https://github.com/user/repo 做个推荐报告
```

```
仓库报告 https://github.com/user/repo
```

## 工作流程

```
Git URL → 浅克隆(--depth 1) → 8级优先级深度分析 → 填充HTML模板 → 预览+交付
```

### 分析优先级

| 优先级 | 读取文件 | 提取内容 |
|--------|----------|----------|
| 1 | README.md | 项目简介、功能、用法、限制 |
| 2 | SKILL.md | Skill 定义、工作流 |
| 3 | package.json / pyproject.toml / Cargo.toml | 依赖、版本、脚本 |
| 4 | 目录结构 | 文件组织、模块划分 |
| 5 | 关键源码 | 核心逻辑、API、配置 |
| 6 | agents/*.yaml | Agent 集成方式 |
| 7 | .gitignore | 项目类型辅助判断 |
| 8 | git log | 更新时间、提交频率 |

### 报告结构

报告严格按 4 个板块输出：

```
标题：项目名称 + 一句话概括
链接：仓库 URL
内容：是什么 → 支持什么 → 怎么用 → 输出什么 → 注意事项
推荐：适合谁 → 核心亮点 → 推荐场景 → 评分
```

## 文件结构

```
git-repo-report/
├── SKILL.md                  # Skill 定义文件（工作流 + 样式规范 + 内联模板）
└── templates/
    └── report.html           # HTML 报告模板（独立文件，可自定义修改）
```

### 自定义模板

编辑 `templates/report.html` 修改报告样式。模板使用 `{{VARIABLE}}` 占位符：

| 变量 | 说明 |
|------|------|
| `{{TITLE}}` | 项目名称 |
| `{{SUBTITLE}}` | 一句话概括 |
| `{{TAG_LABEL}}` | 分类标签 |
| `{{REPO_URL}}` | 仓库链接 |
| `{{REPO_URL_DISPLAY}}` | 显示用短链接 |
| `{{WHAT_IS_IT}}` | 项目描述 |
| `{{HIGHLIGHTS}}` | 亮点卡片 HTML |
| `{{PLATFORMS}}` | 平台/技术标签 HTML |
| `{{HOW_TO_USE}}` | 使用步骤 + 代码块 |
| `{{OUTPUT_DESC}}` | 输出物描述 |
| `{{LIMITS}}` | 限制说明 |
| `{{RECOMMEND_WHO}}` | 适合人群 |
| `{{RECOMMEND_HIGHLIGHT}}` | 核心亮点 |
| `{{RECOMMEND_SCENE}}` | 推荐场景 |
| `{{SCORE}}` | 评分 |
| `{{DATE}}` | 报告日期 |

即使 `templates/report.html` 被删除，Skill 仍可通过 SKILL.md 中的内联模板正常工作。

## 样式规范

- **Banner**：深蓝渐变（#1a1a2e → #0f3460）
- **正文**：白底，卡片式布局，最大宽度 680px
- **代码块**：深色背景（#1e1e2e），语法高亮
- **限制区**：浅红底（#fef2f2），警示感
- **推荐区**：暖黄渐变底（#fef9ef → #fff5e6）
- **平台标签**：浅蓝底（#f0f4ff）
- **响应式**：移动端自动单列

## 触发词

- 分析仓库 / 分析这个仓库
- 推荐报告 / 做个推荐报告
- 仓库报告 / git 报告

## 注意事项

- 只能分析公开可访问的 Git 仓库
- 始终使用浅克隆（`--depth 1`），不会拉取完整历史
- 临时文件存放在 `/tmp`，分析完成后自动清理
- 飞书建议截图发送或复制结构化文本，HTML 直接粘贴支持有限

## License

MIT
