<div align="center">
  <img src="./app_icon.png" alt="The One 应用图标" width="96" />

  <h1>The Zeroth Docs</h1>

  <p>
    <strong>The One Desktop 的公开双语文档仓库。</strong>
  </p>

  <p>
    <a href="./README.md">English</a>
    |
    <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://the-zeroth.com">官网</a>
    |
    <a href="https://github.com/the-zeroth/the-zeroth-docs/releases">发布记录</a>
  </p>
</div>

---

## 仓库作用

这个仓库用于维护 The Zeroth 官网使用的 The One Desktop 公开双语文档。

这里存放的是面向用户的文档内容、发布记录、截图和演示视频资源，不存放产品源码、私有基础设施、内部实现细节、密钥或部署专用配置。

## 文档结构

正式文档位于 `content/docs/zh` 和 `content/docs/en`。两种语言使用相同 slug，站点可以基于同一路由结构做语言切换。

```text
content/docs
+-- zh/                              中文文档
|   +-- meta.json                    侧栏：分几节、页面按什么顺序
|   +-- index.mdx                    欢迎
|   +-- start/                       快速入门、模型与价格、Linux 服务器、遇到问题时
|   |   `-- release-notes/           每条版本线一页
|   +-- the-one-app/                 使用 The One
|   |   +-- main-assistant.mdx …     主助手、事项、等你、工作组、全景、触发器、
|   |   |                            随身通道、浏览器、周报、行动记录
|   |   +-- your-own-group.mdx       一步一步做一支自己的工作组
|   |   +-- evolution.mdx            夜间复盘和实验室
|   |   +-- official-groups/         每个官方工作组一页
|   |   +-- capabilities/            模型、角色、技能与提示词、MCP、插件、模板、
|   |   |                            添加和分享工作组、总图、空间、记忆
|   |   `-- settings/                设置、模型连接、所有运行
|   `-- multi-agent-architecture/    背后的想法
|       +-- single-agent/            一个 Agent 怎样工作
|       +-- evolution/               什么时候值得多一个 Agent
|       +-- a-genetic-engineering/   一支团队怎样被完整写下来
|       `-- prolifera-engineering/   团队怎样在工作中长出来
`-- en/                              English documentation, same slugs
```

侧栏按读者要做的事来排，不按文件夹：每种语言根目录的 `meta.json` 用路径列出页面。没有被任何 `meta.json` 列出的页面，照原来的网址还能打开，但不出现在侧栏、站点地图和 `llms.txt` 里；0.5 以前的发布记录就是这样留着的。页面搬家或并进别的页面时，要把旧网址加进官网的重定向。

## 草稿与资源

- `docs_md`：本地新文档草稿来源。该目录已被 Git 忽略。
- `resources`：早期 0.1.0 的演示视频，留作参考，没有页面引用。
- `public/docs-assets/images`：文档页面使用的截图资源。
- `public/docs-assets/videos`：文档页面使用的演示视频资源。

## 编辑方式

文档页面直接在 `content/docs/en` 与 `content/docs/zh` 中编写，两种语言需要一起更新。当前版本的截图放在 `public/docs-assets/images/<版本>/<语言>/`，用对应语言的界面截取。官网会从本仓库同步 `content/docs` 与 `public/docs-assets`。

曾用于从 `docs_md` 生成首版页面的 `scripts/migrate_docs_md.py` 已移除：它会先删除 `content/docs` 再重新生成，且早已与已发布的页面不一致。如有需要，可以在 Git 历史中找到它。

## 维护原则

- 中英文文档必须保持相同 slug，避免语言切换时路由漂移。
- 面向用户的表达放进 `content/docs`，原始草稿放进本地 `docs_md`。
- 截图和视频必须走 `public/docs-assets`，不要在页面里引用本地草稿路径。
- 不要在这个仓库提交产品源码、密钥、内部架构细节或部署专用配置。

## 内容边界

The One 是一款桌面应用：主助手接下每一个请求，交给在用户自己电脑上运行的 AI 智能体工作组去做。

这个仓库只负责公开文档表达。真正的桌面端实现、后端服务、账号系统、模型调用实现和内部编排逻辑都不在这里。
