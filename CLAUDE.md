# CLAUDE.md — Binbim-Blog

## 项目概述

个人极简长文博客，React 18 + Vite + TypeScript + Tailwind CSS + Motion。文章数据硬编码在 TypeScript 文件中，无 CMS、无 Markdown 构建管线、无后端。部署目标：GitHub Pages 自定义域名 `blog.binbim.top`。

**作者**：Binbim（GitHub: [BB0813](https://github.com/BB0813)）
**身份**：柳州城市职业学院，计算机网络工程专业，2026 年入学。籍贯广西贵港。

## 技术栈

- React 18 + TypeScript
- Vite（`base: '/'`，自定义域名 `blog.binbim.top`）
- Tailwind CSS 3（手动实现 `.prose-custom` 排版，不依赖 `@tailwindcss/typography` 插件）
- Motion（入场动画）
- React Router 7（两条路由：`/` 和 `/post/:slug`）
- 路径别名：`@/*` → `src/*`

## 核心文件

| 文件 | 作用 |
|---|---|
| `src/data/posts.ts` | **文章数据层**：所有文章的 `Post[]` 数组 + `getAllPosts()` / `getPostBySlug()` |
| `src/pages/Home.tsx` | 首页：文章列表（按日期降序） |
| `src/pages/Post.tsx` | 文章详情：按 slug 查找，`dangerouslySetInnerHTML` 渲染 |
| `src/App.tsx` | 路由配置 |
| `src/index.css` | 排版系统：`.prose-custom`、`--accent`（绿色 `#00ff88`）、滚动条 |

## 开发命令

```bash
npm run dev          # 开发服务器
npm run build        # 生产构建
npm run test         # lint + type-check + format:check
npm run type-check   # tsc --noEmit
npm run lint         # eslint
npm run format       # prettier
```

## 新增文章流程

1. 打开 `src/data/posts.ts`
2. 在 `posts` 数组中追加一个 `Post` 对象（放在数组前部，列表按日期自动排序）
3. `slug` 用小写短横线，发布后不改（改 slug = 改 URL）
4. `content` 使用 HTML（`<h2>` / `<<h3>` / `<p>` / `<strong>` / `<code>` / `<a>`），以吃到 `.prose-custom` 样式
5. `npm run dev` → 打开 `/post/你的-slug` 检查
6. `npm run build` 后推送到 GitHub

**不需要改路由表，不需要新建页面文件。**

## 文章列表

| slug | 标题 | 分类 |
|---|---|---|
| `homepage-rebuild-2026` | 把个人主页做成作品档案：Binbim Home 的一次重写 | 个人站重构 |
| `third-merged-pr` | 从重复补丁到依赖重构：aeon 第三枚 Merged PR 的完整链路 | 开源复盘 |
| `anniversary` | 三年孤旅：从 0 到 33 枚 Merged PRs，我的 GitHub 演进全史 | 深度复盘 |
| `pr-clone-contract` | Issue → Review → Merge：aeon #3541 与 #3638 全链路复盘 | 开源复盘 |
| `homelab-nas` | A8-6600K 上的 FnOS：我的家庭 NAS 实装与未完成的备份课 | 硬件/Homelab |
| `why-network-engineering` | 平行志愿里的网络工程：2026，我在柳州城职的真实开局 | 求学/成长 |
| `blog-rebuild` | Binbim-Blog 骨架说明：如何用 posts.ts 发布长文 | 技术教程 |

## 项目约定

- **缩进**：Tab（坚定的 Tab 派）
- **Commit 格式**：`feat:` / `fix:` / `style:` / `chore:` 前缀，描述变动动因
- **安全**：不将任何密码、内网 IP、VPS 地址、凭据写入博客文章
- **文风**：长文深度，可写具体型号/仓库/命令，配置敏感处收敛

## 安全提醒

用户曾在对话中贴出 `192.168.1.122` / root / 密码——**禁止写入博客或公开任何凭据**。完整公网端口映射表也不应出现在文章中（防变成攻击清单）。
