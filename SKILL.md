---
name: git-repo-report
description: 自动分析 Git 仓库并生成美化推荐报告（飞书友好）。当用户说"分析这个仓库"、"做个推荐报告"、"仓库报告"、"git 报告"、"分析仓库"时触发。输入一个 Git 仓库 URL，自动克隆、分析用途、生成 HTML 排版报告，可直接发飞书。
agent_created: true
---

# Git Repo Report — 仓库自动分析推荐报告

输入一个 Git 仓库 URL，自动完成克隆→分析→生成美化 HTML 报告，报告结构为：标题 / 链接 / 内容 / 推荐，可直接截图或复制内容发飞书。

## 触发条件

- 用户提供 Git 仓库 URL 并要求分析/推荐/出报告
- 关键词："分析仓库"、"推荐报告"、"仓库报告"、"git 报告"、"做个推荐"

## 工作流程

### Step 1：克隆仓库

```bash
cd /tmp && rm -rf "$(basename URL .git)" 2>/dev/null
git clone --depth 1 <URL> 2>&1
```

- 始终用 `--depth 1` 浅克隆，节省时间
- 克隆到 `/tmp` 下，避免污染工作区

### Step 2：深度分析

按优先级读取以下文件，提取仓库信息：

| 优先级 | 文件 | 提取内容 |
|--------|------|----------|
| 1 | `README.md` | 项目简介、功能列表、安装/使用方法、限制说明 |
| 2 | `SKILL.md` | Skill 定义、触发条件、工作流描述 |
| 3 | `package.json` / `pyproject.toml` / `Cargo.toml` | 依赖、版本、脚本命令 |
| 4 | 目录结构 | 文件组织、模块划分 |
| 5 | 关键源码文件 | 核心逻辑、API 接口、配置项 |
| 6 | `agents/*.yaml` | Agent 集成方式 |
| 7 | `.gitignore` | 项目类型判断辅助 |
| 8 | `git log` | 最后更新时间、提交频率 |

**分析输出必须包含：**

- **用途判断**：这个仓库是干什么的？一句话概括
- **核心功能**：3-8 个功能点
- **技术栈**：语言/框架/依赖
- **使用方法**：安装 + 运行的具体命令
- **输出物**：运行后产出什么
- **限制/注意**：使用约束
- **适合人群**：谁该用这个
- **推荐评分**：1-10 分 + 理由

### Step 3：生成 HTML 报告

使用模板 `templates/report.html`，替换以下占位变量：

| 变量 | 说明 |
|------|------|
| `{{TITLE}}` | 项目名称 |
| `{{SUBTITLE}}` | 一句话概括 |
| `{{TAG_LABEL}}` | 分类标签（如"开源工具 · 内容采集"） |
| `{{REPO_URL}}` | 仓库链接 |
| `{{REPO_URL_DISPLAY}}` | 显示用短链接 |
| `{{WHAT_IS_IT}}` | 这是什么？2-3 句描述 |
| `{{HIGHLIGHTS}}` | 4 个亮点卡片的 HTML |
| `{{PLATFORMS}}` | 支持平台/技术标签的 HTML（如有） |
| `{{HOW_TO_USE}}` | 使用步骤 + 代码块 |
| `{{OUTPUT_DESC}}` | 输出物描述 |
| `{{LIMITS}}` | 限制说明列表 |
| `{{RECOMMEND_WHO}}` | 适合谁用 |
| `{{RECOMMEND_HIGHLIGHT}}` | 核心亮点 |
| `{{RECOMMEND_SCENE}}` | 推荐场景 |
| `{{SCORE}}` | 评分（如 "9/10"） |
| `{{DATE}}` | 报告日期 |

**模板文件路径**：`~/.workbuddy/skills/git-repo-report/templates/report.html`

如果模板文件不存在，使用内联模板生成（见下方"内联 HTML 模板"章节）。

### Step 4：交付

1. 将 HTML 报告保存到工作区：`<workspace>/report-<repo-name>.html`
2. 用 `preview_url` 展示效果
3. 用 `deliver_attachments` 交付文件
4. 清理 `/tmp` 下的克隆目录

## 报告结构规范

报告必须包含以下 4 个板块，严格按顺序：

```
标题：项目名称 + 一句话概括
链接：仓库 URL
内容：是什么 → 支持什么 → 怎么用 → 输出什么 → 注意事项
推荐：适合谁 → 核心亮点 → 推荐场景 → 评分
```

## 样式规范

- **配色**：深蓝渐变 Banner（#1a1a2e → #0f3460）+ 白底正文
- **排版**：卡片式布局，最大宽度 680px，圆角 12-16px
- **代码块**：深色背景（#1e1e2e），语法高亮用颜色区分
- **限制区**：浅红底（#fef2f2），警示感
- **推荐区**：暖黄渐变底（#fef9ef → #fff5e6），推荐感
- **平台标签**：浅蓝底（#f0f4ff）+ 蓝字（#3b5998）
- **响应式**：移动端自动单列

## 内联 HTML 模板

当模板文件不可用时，使用以下结构直接生成：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{TITLE}} - 推荐报告</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif; background: #f5f5f5; color: #1a1a1a; line-height: 1.75; padding: 32px 16px; }
  .container { max-width: 680px; margin: 0 auto; background: #fff; border-radius: 16px; overflow: hidden; box-shadow: 0 2px 20px rgba(0,0,0,0.06); }
  .banner { background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%); padding: 40px 32px 32px; color: #fff; position: relative; overflow: hidden; }
  .banner .tag { display: inline-block; background: rgba(255,255,255,0.15); border-radius: 20px; padding: 4px 14px; font-size: 12px; margin-bottom: 16px; }
  .banner h1 { font-size: 28px; font-weight: 700; margin-bottom: 8px; }
  .banner .subtitle { font-size: 15px; opacity: 0.8; }
  .link-bar { background: #f0f4ff; padding: 14px 24px; display: flex; align-items: center; gap: 10px; border-bottom: 1px solid #e0e7ff; }
  .link-bar a { color: #3b5998; font-size: 13px; text-decoration: none; word-break: break-all; font-family: monospace; }
  .content { padding: 28px; }
  .content h2 { font-size: 18px; font-weight: 700; color: #1a1a2e; margin: 28px 0 14px; padding-left: 12px; border-left: 4px solid #0f3460; }
  .content h2:first-child { margin-top: 0; }
  .content p { font-size: 15px; margin-bottom: 12px; color: #333; }
  .highlight-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 16px 0 20px; }
  .highlight-card { background: #fafbff; border: 1px solid #e8ecf4; border-radius: 12px; padding: 16px; text-align: center; }
  .highlight-card .emoji { font-size: 28px; margin-bottom: 8px; }
  .highlight-card .label { font-size: 13px; color: #666; }
  .highlight-card .value { font-size: 15px; font-weight: 600; color: #1a1a2e; margin-top: 4px; }
  .platform-tags { display: flex; flex-wrap: wrap; gap: 8px; margin: 12px 0 18px; }
  .platform-tag { background: #f0f4ff; color: #3b5998; border-radius: 8px; padding: 5px 12px; font-size: 13px; font-weight: 500; }
  .code-block { background: #1e1e2e; color: #cdd6f4; border-radius: 10px; padding: 16px 18px; margin: 12px 0 18px; font-family: monospace; font-size: 13px; line-height: 1.6; overflow-x: auto; white-space: pre; }
  .output-card { background: #f8f9fa; border: 1px solid #e9ecef; border-radius: 10px; padding: 16px 18px; margin: 12px 0 18px; font-size: 13px; }
  .output-card .key { color: #0f3460; font-weight: 600; }
  .limits-box { background: #fef2f2; border: 1px solid #fecaca; border-radius: 10px; padding: 16px 18px; margin: 12px 0 18px; }
  .limits-box h4 { font-size: 14px; color: #991b1b; margin-bottom: 8px; }
  .limits-box ul { padding-left: 18px; }
  .limits-box li { font-size: 13px; color: #7f1d1d; margin-bottom: 4px; }
  .recommend { margin: 24px 28px 28px; background: linear-gradient(135deg, #fef9ef 0%, #fff5e6 100%); border: 1px solid #fde68a; border-radius: 14px; padding: 22px 24px; }
  .recommend h3 { font-size: 16px; font-weight: 700; color: #92400e; margin-bottom: 12px; }
  .recommend p { font-size: 14px; color: #78350f; margin-bottom: 10px; }
  .recommend .score { display: inline-flex; align-items: center; gap: 6px; background: #92400e; color: #fff; border-radius: 20px; padding: 4px 14px; font-size: 14px; font-weight: 700; margin-top: 6px; }
  .footer { text-align: center; padding: 18px; font-size: 12px; color: #999; border-top: 1px solid #f0f0f0; }
  @media (max-width: 480px) { .highlight-grid { grid-template-columns: 1fr; } .banner h1 { font-size: 22px; } }
</style>
</head>
<body>
<div class="container">
  <div class="banner">
    <div class="tag">{{TAG_LABEL}}</div>
    <h1>{{TITLE}}</h1>
    <div class="subtitle">{{SUBTITLE}}</div>
  </div>
  <div class="link-bar">
    <span>🔗</span>
    <a href="{{REPO_URL}}" target="_blank">{{REPO_URL_DISPLAY}}</a>
  </div>
  <div class="content">
    <h2>这是什么？</h2>
    {{WHAT_IS_IT}}
    {{HIGHLIGHTS}}
    {{PLATFORMS}}
    <h2>怎么用？</h2>
    {{HOW_TO_USE}}
    <h2>输出什么？</h2>
    {{OUTPUT_DESC}}
    {{LIMITS}}
  </div>
  <div class="recommend">
    <h3>💡 推荐评价</h3>
    <p><strong>适合谁用：</strong>{{RECOMMEND_WHO}}</p>
    <p><strong>核心亮点：</strong>{{RECOMMEND_HIGHLIGHT}}</p>
    <p><strong>推荐场景：</strong>{{RECOMMEND_SCENE}}</p>
    <div class="score">⭐ 实用指数 {{SCORE}}</div>
  </div>
  <div class="footer">由 AI 自动分析生成 · 数据来源 GitHub · {{DATE}}</div>
</div>
</body>
</html>
```

## 踩坑经验

（以下由 AI 在实际调用中自动积累）

- 深克隆耗时久，始终用 `--depth 1`
- 部分仓库没有 README.md，需降级读取其他入口文件
- 大型 monorepo 可能需要选择性读取子目录的文档
- 飞书对 HTML 直接粘贴支持有限，推荐截图或复制结构化文本内容
