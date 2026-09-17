# md-editor

基于 [Vditor](https://github.com/Vanessa219/vditor) 的独立 Markdown 编辑器网站（PWA），
多标签壳层基于 [Dockview](https://github.com/mathuo/dockview)。

## 功能

- **多标签编辑**：Dockview 标签壳层，`Ctrl+T` 新建 / `Ctrl+W` 关闭 / `Ctrl+Tab` 切换；标签栏最右侧的 **`+`** 一键新建、**中键点击标签直接关闭**、带未保存修改的标签关闭前会二次确认；标签布局与文档草稿持久化到 IndexedDB
- **离线可用（PWA）**：可安装到桌面；Service Worker 预缓存全部运行时资源，离线时仍可打开并继续编辑
- **命令面板 / 斜杠菜单 / 悬浮格式栏**：`Ctrl+K` 命令面板，`/` 斜杠菜单，选中文本时显示悬浮格式栏
- **查找替换**：`Ctrl+F` 查找，`Ctrl+H` 查找并替换
- **本地优先存储**：草稿保存到 IndexedDB；支持 File System Access（`showSaveFilePicker`）直接另存为本地文件
- **导出**：复制为 HTML、打印为 PDF、Web Share API 分享当前文档
- **i18n**：zh-CN / en-US / es-ES / hi-IN / ar-AR 五种语言，阿拉伯语自动启用 RTL 布局
- **空状态模板**：新文档为空时显示"开始写作"引导卡，可一键插入 README / 会议记录 / 待办清单模板
- **状态栏**：shell 底部统一显示文档数、当前标签字数/词数、保存状态、语言与快捷键提示
- **可访问性**：全键盘操作，按 `?` 查看快捷键面板，配套 aria-label 与状态提示
- **格式开关**：加粗 / 斜体 / 删除线 / 行内代码可**再次点击取消**；叠加不同格式（先斜体后粗体）时光标位置正确
- **工具栏布局**：顶栏 `工具栏` 按钮打开布局编辑器——拖动按钮到任意一行、增删行、把按钮拖到「未放置」即隐藏；**每行独立横向滚动**；布局为全局设置并持久化到 `localStorage`，默认 = 全部按钮单行横滑
- **移动端适配**：`100dvh` + `safe-area-inset`、单行可横滑工具栏、触控目标 ≥44px（详见[移动端](#移动端)）
- 默认 IR（即时渲染）模式，内置大纲、三种模式切换、深色/浅色/跟随系统主题
- 图片在浏览器内压缩后嵌入；`vendor/` 全部自托管并锁定版本，不依赖外部 CDN

## 快捷键

| 快捷键 | 功能 |
| -------- | ------ |
| `Ctrl+S` | 保存 |
| `Ctrl+O` | 打开 Markdown 文件 |
| `Ctrl+K` | 命令面板 |
| `Ctrl+F` / `Ctrl+H` | 查找 / 查找替换 |
| `Ctrl+T` / `Ctrl+W` / `Ctrl+Tab` | 新标签 / 关闭标签 / 切换标签 |
| 中键点击标签 | 直接关闭该标签 |
| 标签栏 `+` | 新建标签 |
| `?` | 快捷键帮助面板 |

## 移动端

- **顶栏**：`新建标签` / `文档库` / `更多`（`更多` 打开命令面板）。窄屏下隐藏品牌名，控件保持单行不换行。
- **工具栏**：默认**单行横向滚动**；行数与每行内容可在顶栏 `工具栏` 里自定义（每行独立横滑，可增删行、可把按钮移出隐藏）。通用 markdown 图标（加粗/标题/列表/引用/代码/链接…）保持纯图标；非通用按钮（打开/另存为/预览/大纲/全屏/专注/图片/图表/导出/DevTools…）显示短文案，因为 tooltip 仅悬停可见，且 vendor CSS 在 ≤520px 会直接关闭 tooltip。
- **子菜单**（表情 / 标题 / 图表 / 导出 / 编辑模式 / 代码主题）以 `position: fixed` 浮层展开，不重排工具栏、不被横向滚动容器裁剪。
- **触屏**：`@media (pointer: coarse)` 下触控目标 ≥44px，并禁用 Dockview 标签拖拽（避免误触分屏）。
- **动态视口**：`100dvh` + `env(safe-area-inset-*)`，`viewport-fit=cover`，避免 iOS 地址栏/刘海遮挡。

## 文档

| 文档 | 状态 | 说明 |
| ------ | ------ | ------ |
| [README.md](README.md) | 现行 | 功能、快捷键、移动端、验证与部署 |
| [VENDOR_UPDATE.md](VENDOR_UPDATE.md) | 现行 | `vendor/`（Vditor / Dockview）升级流程 |
| [DEPLOY_PLAN.md](DEPLOY_PLAN.md) | 历史方案 | 站点部署与域名方案调研 |
| `MODERNIZATION_PLAN.md` | 本地工作文档（`.gitignore`，不随仓库发布） | 现代化改造计划、完成情况与后续变更 |
| `TAB_SHELL_RESEARCH.md` | 本地工作文档（`.gitignore`，不随仓库发布） | 多标签套壳方案对比（最终选 Dockview） |

## 本地验证

```bash
python test.py            # 全量校验：文件、HTML 引用、JS/CSS、i18n、PWA、ESM 语法
python test.py --serve    # 启动本地开发服务器（默认 :8777）
```

## CI

GitHub Actions（`.github/workflows/ci.yml`）在每次 push / pull request 时运行 `python test.py`，
并对全部运行时 JS 文件（含 ESM 入口 `js/shell.js`）执行 `node --check` 语法检查。

## 部署

部署到 Cloudflare Pages 或任意静态服务器，入口文件 `index.html`。
`vendor/` 的升级流程见 [VENDOR_UPDATE.md](VENDOR_UPDATE.md)。

`vendor/vditor/` 是固定版本的完整运行时（包括代码高亮、公式和图表资源），不能只复制
`index.min.js`，否则相关功能仍会在运行时请求外部资源。

### Cloudflare Pages 注意：clean-URL 与缓存

- Pages 会把 `vditor-shell.html` **308 重定向**到 clean-URL `/vditor-shell`。多标签壳层中的
  iframe 一律使用 `/vditor-shell`（不要在链接里写 `.html`），否则 SW 控制下的导航可能报
  `ERR_FAILED`。
- 本地 `python test.py --serve` 已内置"无扩展名 → `.html`"回退，行为与生产一致。
- `/js/*`、`/css/*` 使用 `stale-while-revalidate`，部署后边缘缓存可能短暂服务旧版本；
  如遇旧资源，可在 Cloudflare 面板 **Purge Cache** 一次，或等待 SW 更新（`sw.js` 的
  `VER` 变化会触发重新预缓存）。

## License

MIT
