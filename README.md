# Training PPT Generator — Claude Code Skill

生财有术培训PPT生成器。上传培训逐字稿，自动生成深色科技风HTML幻灯片。

## 效果预览

已用此skill生成的PPT：
- [领队&志愿者培训PPT](https://xuexuelaila.github.io/volunteer-training-ppt/)
- [教练培训PPT](https://xuexuelaila.github.io/coach-training-ppt/)
- [开船仪式PPT](https://xuexuelaila.github.io/opening-ceremony-site/)

## 安装

将 `skill.md` 放入你的 Claude Code skills 目录：

```bash
# 方法一：直接克隆到skills目录
cd ~/.claude/skills/
git clone https://github.com/xuexuelaila/training-ppt-skill.git

# 方法二：手动复制
mkdir -p ~/.claude/skills/training-ppt-skill/
cp skill.md ~/.claude/skills/training-ppt-skill/
```

## 使用方法

1. 打开 Claude Code
2. 上传或粘贴你的培训逐字稿
3. 说"帮我做培训PPT"或"把这个逐字稿做成幻灯片"
4. Claude会先输出slide大纲让你确认
5. 确认后自动生成HTML文件并打开预览

## 输入

- 培训逐字稿（.txt 或 .md 文件，或直接粘贴文本）
- 无格式要求，口语化的培训内容即可

## 输出

- 单文件HTML幻灯片（无外部依赖）
- 深色科技风设计，11种内置组件
- 支持键盘翻页、触屏滑动、点击导航
- 可直接浏览器打开，也可部署到GitHub Pages

## 设计特点

- 深蓝黑底 + 青蓝/金色双强调色
- 毛玻璃卡片 + 多层光晕背景
- fadeUp/fadeLeft/scaleIn等入场动画
- 底部导航栏 + 进度条 + 页码指示器

## 内置组件

| 组件 | 用途 |
|------|------|
| cards | N列卡片网格（议程/角色/功能） |
| items | 编号/圆点列表（规则/要点） |
| highlight-box | 高亮引用框（金句/核心观点） |
| two-col | 双栏对比布局 |
| flow | 流程步骤图 |
| calendar | 月历日程 |
| event-strip | 时间事件条 |
| feature-grid | 编号特征卡片 |
| staircase | 阶梯递进图 |
| panel | 强调面板（金色/红色） |
| tag | 章节标签 |
