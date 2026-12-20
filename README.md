# 文霜露 · 个人简历网站

基于纯 HTML / CSS / JavaScript 构建的单页个人简历网站，托管于 GitHub Pages。

- 在线访问：<https://wenshaunglu.github.io/>
- 内容来源：`文霜露-深圳大学-简历.pdf`

## 页面结构

| 区块 | 内容 |
| --- | --- |
| Hero | 姓名、身份标签、求职意向、联系方式、头像 |
| 01 教育背景 | 深圳大学（硕士在读）· 重庆大学（交换生）· 重庆交通大学（学士） |
| 02 项目经验 | 大模型微调与 RAG 智能汽车测试用例生成 · ROS 松灵小车路径规划与运动控制 |
| 03 学科竞赛 | 6 项获奖，其中国大学生机器人科技创新交流营暨大赛全国特等奖 |
| 04 技能证书 | 英语能力、编程能力、绘图能力 |
| 联系 | 一键复制邮箱、拨打电话、打印 / 存为 PDF |

## 特性

- **响应式布局**：桌面端双栏 Hero、移动端单栏自适应
- **打印友好**：点击「打印 / 存为 PDF」可按 A4 纸输出紧凑的简历版本
- **零依赖**：不引用任何第三方 CDN、字体或框架，头像以 data URI 形式内联，加载快
- **细节交互**：导航滚动高亮、一键复制邮箱、按钮悬停反馈、`prefers-reduced-motion` 适配

## 本地预览

直接双击打开 `index.html`，或启动一个本地静态服务：

```bash
python -m http.server 8080
# 然后访问 http://localhost:8080
```

## 文件说明

```
index.html      # 页面结构与文案
styles.css      # 样式（含响应式与打印样式）
script.js       # 打印、导航高亮、复制邮箱等交互
assets/avatar.jpg  # 原始头像（index.html 中已以 data URI 内联，便于纯文本方式更新）
```

## 更新与发布

修改 `index.html` / `styles.css` / `script.js` 后提交并推送到 `main` 分支，GitHub Pages 会自动重新部署（通常 1 分钟内生效）。

## 部署说明

本仓库命名为 `Wenshaunglu.github.io`，GitHub Pages 会自动从 `main` 分支根目录发布，访问地址为 <https://wenshaunglu.github.io/>。

---

© 2026 文霜露
