# 家常菜谱

支持菜名和食材关键词搜索的静态菜谱站。首页是 `index.html`，菜谱页面在 `recipes/`，配图和 PDF 在 `assets/`。

## 新增菜谱

1. 在 `recipes/` 新建 HTML，复用现有菜谱的结构和相对链接。
2. 把配图和可选 PDF 放到 `assets/`。
3. 在首页 `.catalog` 中复制一张菜谱卡片，更新链接、图片、文案和 `data-keywords`。搜索可匹配多个以空格或顿号隔开的关键词。

站点可直接由 GitHub Pages 从 `main` 分支的根目录部署，无需安装依赖或执行构建。
