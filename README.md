# Achoban Blog

这是我的个人博客项目，基于静态博客框架构建。你可以在这里记录学习、生活、技术笔记等内容。

## 功能特色

- 支持 Markdown 文章书写
- 分类与标签
- 响应式主题，适配手机/电脑
- 支持代码高亮
- 支持评论系统（可选）
- 自动部署到 GitHub Pages

## 快速开始

1. 克隆项目
   ```bash
   git clone https://github.com/achoban/achoban_blog.git
   cd achoban_blog
   ```

2. 安装依赖（以 Hexo 为例）
   ```bash
   npm install
   ```

3. 本地预览
   ```bash
   npm run dev
   # 或 hexo s
   ```

4. 编写文章
   在 `source/_posts/` 目录下新增 Markdown 文件，格式如下：

   ```markdown
   ---
   title: 新文章标题
   date: 2025-08-14
   tags: [标签1, 标签2]
   categories: 分类
   ---
   正文内容...
   ```

5. 部署博客
   ```bash
   npm run deploy
   # 或 hexo d
   ```

## 结构说明

```
.
├── source/         # 文章与页面内容
├── themes/         # 博客主题
├── _config.yml     # 配置文件
├── package.json    # 依赖及脚本
└── ...
```

## 常用命令

- 新建文章：`hexo new "文章标题"`
- 清除缓存：`hexo clean`
- 本地预览：`hexo s`
- 部署上线：`hexo d`

## 相关链接

- [Hexo 官方文档](https://hexo.io/zh-cn/docs/)
- [GitHub Pages 教程](https://pages.github.com/)
- [主题市场](https://hexo.io/themes/)

---

如需自定义功能或遇到问题，欢迎提 issue！