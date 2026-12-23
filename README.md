# SVN管家（svnsteward）

Subversion 版本管理面板 · 飞牛 fnOS 应用

一套部署在飞牛 NAS 上的 SVN 托管与管理服务：自带 svnserve（svn://）与 Apache mod_dav_svn（http://）双协议、Web 管理界面、账户权限体系、备份恢复、钉钉通知、MCP（AI 模型接入）。纯 Python 标准库后端 + 原生 HTML/CSS/JS 前端，无第三方运行时依赖。

---

## 功能特性

**仓库管理**
- 创建仓库（可初始化 trunk / branches / tags 目录）
- 扫描导入旧仓库：支持安全热拷贝（源目录不动）与原地接管两种模式，批量后台导入（可关弹窗，完成钉钉通知）
- 改名（svnadmin setuuid 保持历史）、回收站删除 / 恢复 / 彻底删除、启用停用
- 仓库一览：按名称 / 最新提交排序、名称与状态筛选、单行刷新（版本 / 大小 / 最新提交）
- 全局统计：仓库总占用、备份总占用

**账户与权限**
- SVN 账户（passdb + htpasswd 双协议同口令）、用户组
- 读写授权按「用户 / 用户组 × 根目录 / 子目录」精确控制，即改即生效
- 共享密钥写入授权文件头，杜绝误删

**文件与历史**
- 文件浏览（SVN 接口读，不碰仓库文件系统）、文本 / 图片预览、版本差异对比
- 提交历史：作者下拉 + 关键词筛选、游标分页、365 天活跃热力图、版本文件清单

**备份恢复**
- svnadmin dump 备份、指定仓库手动备份、定时备份（可选全部仓库 / 指定仓库、保留份数）
- 完整性校验（svnadmin verify）、备份文件筛选
- 回收站恢复 / 彻底删除

**提交规则与通知**
- 说明长度 / 正则、文件大小、禁传后缀、锁定文件规则（pre-commit 钩子强制）
- Webhook 钩子（post-commit）
- 钉钉机器人推送（加签）：提交 / 建库 / 导入 / 删除 / 备份

**服务与运维**
- svnserve（svn://）与 Apache mod_dav_svn（http://）独立开关、端口、对外地址配置
- 运行日志在线查看（应用 / svnserve / DAV 错误日志）与下载
- 一键环境检查、飞牛网关免端口接入（Unix socket + base-path）
- MCP 服务（独立 TCP 端口 + 令牌）：AI 助手可查询与管理仓库

**界面**
- 响应式布局，窄屏表格自动转卡片
- 排序 / 筛选偏好本机记忆（localStorage）

---

## 安装

**要求**：飞牛 fnOS（aarch64 或 x86_64），Python 3.11+（fnOS 自带）。

1. 下载 `svnsteward-x.y.z.fpk`
2. fnOS「系统设置 → 应用中心 → 手动安装」，选择 fpk，按向导填端口（默认 svn:// 3690、http:// 8830）与数据目录
3. 安装完成启动后，通过飞牛网关地址访问 Web 管理界面（如 `http://<NAS>/app/svnsteward/`）

安装包**内置双架构 SVN 运行库**（aarch64 与 x86_64），全新机器无需 `apt install subversion` 即开箱即用；若系统已装 subversion 则优先使用系统版本。

> 注意：SVN 端口（默认 3690）与 fnsvn 等应用冲突时，第二个启动的服务会失败——在设置中换端口即可并存。

---

## 快速开始

1. **建仓库**：「仓库」→「＋ 新建仓库」（建议勾选初始化 trunk/branches/tags）
2. **建账户**：「账户」→「新建账户」，按需建组
3. **授权**：仓库详情 →「权限」→ 添加用户/组、选根目录或子目录、读/写
4. **分发地址**：概览页复制 `svn://<host>:3690/<仓库>` 或 `http://<host>:8830/svn/<仓库>` 发给成员
5. **客户端**：Windows 推荐 [TortoiseSVN（小乌龟）](https://tortoisesvn.net/downloads.html)；macOS 用命令行或 Cornerstone

**备份建议**：「备份」→ 启用定时备份（可指定仓库范围与保留份数）；重要变更后可对单仓「立即备份」。删除仓库进回收站可恢复。

**AI 接入（MCP）**：「物联网」→ 启用 MCP 服务 → 「一键复制给 AI」把配置贴给 WorkBuddy / Claude 等助手，即可查询与管理仓库。

---

## 开发与构建

```
fnsvn/
├── svnsteward/            # 应用源码
│   ├── server.py          # HTTP API + 静态页 + svnserve/DAV 托管
│   ├── svn.py             # Subversion 命令封装
│   ├── store.py           # 状态存储（state.json）与 passwd/authz 派生
│   ├── dav.py             # Apache mod_dav_svn 托管
│   ├── hooks.py           # pre-commit / post-commit 钩子与钉钉
│   ├── mcp.py             # MCP（AI 模型接入）
│   ├── notify.py          # 钉钉机器人（加签）
│   └── static/            # 前端（index.html / style.css / app.js）
└── fpk-build/             # 打包
    ├── build_fpk.py       # 生成 fpk（staging + zlib 压缩 + 签名）
    ├── service-settings.py# 应用配置注入（数据路径/端口/Unix socket）
    ├── run.py             # 启动入口
    ├── fetch_x86_runtime.py  # 生成内置 x86_64 SVN 运行库（Debian 源）
    └── manifest / config / ui / cmd / ICON*.PNG
```

**构建 fpk**：

```bash
cd fpk-build
python build_fpk.py        # 产出 dist/svnsteward-<ver>.fpk（已签名）
```

内置运行库：
- `fpk-build/runtime/`：aarch64（随包分发，不入库）
- `fpk-build/runtime-x86_64/`：x86_64，可用 `python fetch_x86_runtime.py` 从 Debian bookworm 源重新生成（自动解包依赖并补 SONAME）

**本地调试**：`python -m svnsteward.server --web-only --data <目录>` 只起 Web（不起 svnserve/DAV）。

**接口摘要**（详见源码 `server.py` dispatch）：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/health` | 服务与 svnserve/DAV 状态 |
| GET | `/api/overview` | 概览统计（仓库/账户/空间） |
| GET/POST | `/api/repositories` | 仓库列表 / 新建 |
| POST | `/api/repositories/import[/start]` | 扫描导入（同步 / 后台批量） |
| GET/DELETE | `/api/repositories/<name>` | 仓库信息 / 删除（回收站） |
| GET | `/api/repositories/<name>/log` | 提交历史（limit/before/search） |
| POST | `/api/repositories/<name>/backup` | 生成 dump 备份 |
| GET | `/api/backups` | 备份列表（保留手动/定时备份见 settings） |
| GET/PUT | `/api/settings` | 端口 / 对外地址 / 定时备份配置 |
| GET | `/api/logs/<key>` | 运行日志（tail / download） |
| POST | `/mcp` | MCP JSON-RPC（Authorization: Bearer <token>） |

---

## 常见问题

**启动报「未找到 Subversion 工具」**  
旧包只内置 aarch64 运行库。x86 机器请用内置双架构运行库的新包，或 `apt install -y subversion`。

**svnserve 端口启动失败**  
多为端口被占（如 fnsvn 同用 3690）或运行库缺 SONAME。错误信息会带 svnserve 日志尾部；在设置中换端口可与其它服务并存。

**网页打不开 / 网关地址**  
确认应用已启动（日志页 / `api/health`）；经飞牛网关访问为免登录（由网关会话保护），直连端口访问依赖网关或内网。

**备份文件在哪**  
数据目录 `backups/` 下的 `*.svndump`，可直接用 `svnadmin load` 恢复到任何 SVN 环境。

---

## 相关链接

- Windows 客户端：[TortoiseSVN 下载](https://tortoisesvn.net/downloads.html)
- 交流 QQ 群「fnsvn」：256422729
- 问题反馈：请提交 GitHub Issues

## License

本项目源码供学习与内部使用；分发的 fpk 内置运行库取自 Debian 官方包（含 LGPL/GPL 等许可证组件），详见各包版权信息。
