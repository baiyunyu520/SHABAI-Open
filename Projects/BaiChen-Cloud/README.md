# ☁️ 白城云 · 静态网站托管系统

<p align="center">
  <img src="https://img.shields.io/badge/Project-BAICHEN%20CLOUD-2563EB?style=for-the-badge" alt="BAICHEN CLOUD">
  <img src="https://img.shields.io/badge/Type-Static%20HTML%20Hosting-0EA5E9?style=for-the-badge" alt="Static HTML Hosting">
  <img src="https://img.shields.io/badge/Status-Prototype-F59E0B?style=for-the-badge" alt="Prototype">
  <img src="https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge" alt="MIT License">
</p>

<p align="center">
  <strong>让 HTML 页面拥有独立入口，让静态网站管理变得简单。</strong>
</p>

**白城云（BAICHEN CLOUD）** 是一个轻量级静态网页托管原型。它尝试用一套统一入口、一个 JSON 控制文件和独立的网站目录，管理多个 HTML 页面，并通过查询参数访问指定站点。

它不是传统意义上的动态云盘，也不是带有用户注册、在线上传和数据库的完整 SaaS 托管平台。当前版本重点验证的是：**静态文件如何组织、如何被统一入口识别，以及如何通过配置控制站点展示状态。**

---

## ✨ 核心能力

| 能力 | 说明 |
|---|---|
| 🧭 统一访问入口 | 访问首页即可查看配置中的站点列表 |
| 🗂️ 独立站点目录 | 每个站点放在 `users/<站点ID>/` 下，互不混放 |
| 🎚️ 配置控制启停 | 通过 `control.json` 中的 `enabled` 控制入口是否展示/加载 |
| 🔗 独立站点链接 | 使用 `?site=<站点ID>` 打开指定页面 |
| 🧾 版本标记 | 使用 `revision` 字段记录站点配置版本 |
| 📦 轻量部署 | 可部署到支持静态文件的托管平台，例如 Vercel |

## 🧠 工作原理

白城云采用简单、可读的配置驱动结构：

```text
访客浏览器
    │
    ▼
index.html 统一入口
    │
    ├── 读取 control.json
    │       │
    │       └── 查询站点 ID、启用状态、入口路径
    │
    └── 根据 ?site=xxx 加载对应 HTML
            │
            └── users/<站点ID>/index.html
```

### 访问流程

1. 浏览器访问托管首页。
2. `index.html` 请求 `control.json`，读取站点配置。
3. 如果 URL 中包含 `?site=demo`，程序查找对应站点。
4. 程序检查站点是否存在、是否启用，以及入口路径是否符合允许的目录规则。
5. 获取站点 HTML，并在带有 sandbox 限制的 iframe 中展示。

### 站点控制配置示例

```json
{
  "version": 1,
  "name": "白城云 HTML 托管",
  "description": "由 JSON 配置管理静态站点",
  "sites": {
    "demo": {
      "name": "演示站点",
      "enabled": true,
      "entry": "users/demo/index.html",
      "revision": 1
    }
  }
}
```

字段说明：

- `name`：站点展示名称。
- `enabled`：是否允许统一入口加载该站点。
- `entry`：站点 HTML 入口文件路径。
- `revision`：站点配置版本标记，可用于人工追踪更新。

---

## 📁 项目结构

```text
BaiChen-Cloud/
├── README.md
├── index.html
├── control.json
└── users/
    └── demo/
        └── index.html
```

| 文件/目录 | 用途 |
|---|---|
| `index.html` | 统一入口、站点列表与页面加载逻辑 |
| `control.json` | 站点名称、启停状态、入口路径和版本配置 |
| `users/` | 各个静态站点的独立文件目录 |
| `users/demo/index.html` | 可直接体验的示例站点 |

---

## 🚀 部署与运行

### 方式一：部署到 Vercel

1. Fork 或导入本项目所在仓库。
2. 在 Vercel 中创建项目并连接 GitHub 仓库。
3. 将项目根目录设置为本目录：`Projects/BaiChen-Cloud`。
4. 项目类型选择静态网站/其他静态项目，构建命令留空，输出目录设为当前目录（`.`）。
5. 完成部署后访问分配的域名。

> 如果将整个 SHABAI-Open 仓库导入 Vercel，请务必把 Root Directory 指向 `Projects/BaiChen-Cloud`，不要把知识库根目录误当成网站根目录。

### 方式二：本地预览

静态页面通过 `fetch()` 读取 JSON 配置，建议使用本地 HTTP 服务，而不是直接双击 HTML 文件。

例如安装 Node.js 后，在本目录执行：

```bash
npx serve .
```

然后打开终端提示的本地地址。

## ➕ 如何添加一个站点

假设新站点 ID 为 `hello`：

1. 创建目录 `users/hello/`。
2. 将网站文件放入该目录，确保入口文件为 `index.html`。
3. 在 `control.json` 的 `sites` 对象中添加：

```json
"hello": {
  "name": "我的新网站",
  "enabled": true,
  "entry": "users/hello/index.html",
  "revision": 1
}
```

4. 提交更改并重新部署。
5. 使用 `https://你的域名/?site=hello` 访问。

若要从统一入口关闭站点，将 `enabled` 改为 `false` 即可。重新部署后，入口会拒绝通过站点参数加载它。

---

## 🛡️ 安全边界与当前限制

请在把它用于真实业务前，认真阅读本节。

- **它是静态托管原型。** 当前没有后端账户系统、权限管理、在线上传 API、数据库或租户隔离。
- **关闭入口不等于删除文件或设置访问权限。** 如果访客知道静态文件的原始 URL，仍可能直接访问已部署的文件。
- **不要托管机密内容。** 静态文件会被公开分发，不适合存放密码、令牌、个人资料或内部文件。
- **HTML 本身可能包含主动脚本。** 只托管自己编写或经过审查的网页；不要把不可信用户上传的 HTML 直接发布。
- **iframe sandbox 不是完整安全审计。** 它降低了嵌入页面的部分能力，但不能替代后端隔离、内容安全策略和安全测试。
- **当前新增站点依赖 Git 提交与重新部署。** 它不是访客上传文件后立即生效的在线控制台。
- **不提供服务可用性承诺。** 实际访问速度、稳定性和流量限制取决于部署平台及其套餐。

### 后续可以继续完善的方向

- 🔐 后端身份认证与站点权限模型
- 📤 安全的文件上传、类型检查与大小限制
- 🧰 管理控制台与站点配置 API
- 🧱 更严格的租户隔离和内容安全策略
- 📈 访问日志、用量统计与部署状态监测
- 🔄 自动化部署、回滚与版本管理

以上是后续开发方向，不代表这些功能已经存在于当前版本。

---

## 🧪 当前版本状态

<blockquote>
  **原型版本 / Prototype**

  当前仓库包含统一入口、JSON 站点控制配置和演示站点。它适合学习静态托管的组织方式、配置驱动设计与基础部署流程；不应被描述为已经具备完整用户上传、动态存储或商业级多租户能力的云托管平台。
</blockquote>

## 🤝 参与贡献

欢迎提交 Issue 或 Pull Request：

- 报告可复现的问题；
- 改进文档和部署说明；
- 提交经过验证的功能改进；
- 补充安全性测试和兼容性说明。

请不要在 Issue、提交记录或代码中公开真实账号密码、访问令牌或个人数据。

## 📜 License

本项目采用 [MIT License](./LICENSE)。使用、修改和再分发时请保留版权与许可声明。

---

<p align="center">
  <strong>☁️ BAICHEN CLOUD</strong><br>
  <sub>Small, clear, configurable static-site hosting.</sub><br>
  <sub>SHABAI-Open · Learn · Build · Share</sub>
</p>
