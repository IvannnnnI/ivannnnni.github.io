# 倪锦园个人学术主页（第一版）

这是一个无需后端、可直接部署到 GitHub Pages 的静态学术主页。页面采用中英文切换、响应式布局，包含个人简介、教育经历、研究方向、论文、科研项目、荣誉与知识产权、产业实践、学术服务和学术主页链接等板块。

## 文件结构

- `index.html`：网站首页内容
- `assets/styles.css`：页面样式与响应式布局
- `assets/site.js`：中英文切换、论文筛选和移动端导航
- `assets/favicon.svg`：网站图标
- `robots.txt`：搜索引擎抓取规则
- `404.html`：未找到页面

## 发布方式（GitHub Pages）

1. 将本项目中的所有文件和 `assets` 文件夹上传到仓库根目录。
2. 打开仓库 Settings → Pages，选择从 `main` 分支的根目录部署（Deploy from a branch / `main` / `/(root)`）。
3. 等待 GitHub Pages 完成部署，先用 `https://ivannnnni.github.io` 检查网站。
4. 在 Settings → Pages → Custom domain 中填写 `jinyuanni.cn` 并保存，再按阿里云 DNS 控制台的指引配置记录。
5. DNS 生效后，在 GitHub Pages 设置中启用 Enforce HTTPS。

## 上线前建议核对

- 确认7篇代表性论文的作者顺序、DOI、Early Access 状态和卷期信息。
- Google Scholar、DBLP、ORCID、ResearchGate 链接目前留待补充，避免链接到错误的同名作者。
- 头像目前为原创图形化示意，不是真人照片；可在确认后替换。
- 联系邮箱和其他联系方式暂未公开，可在确认后添加。
- 如需公开论文 PDF，请先确认版权及期刊自存档政策。

## 维护

后续更新论文、项目、新闻或个人链接时，修改对应 HTML 内容即可。也可以把需要更新的文字或资料交给维护者处理。
