# 接口模拟与测试平台 V3

本地运行的接口联调平台，用来模拟 SAP 与 WMS / MES 之间的接口收发、字段映射、回传和单据流水。服务端只用 Node 内置模块，数据放本地 SQLite，不依赖外网。

## 快速开始

需要 Node.js 24.13 或更高版本。

Windows 下双击 `01-Demo.cmd`，浏览器打开 <http://127.0.0.1:4311>，账号 `LC`。第一次启动会让你设置密码（10 位以上，输两遍）。

详细的图文操作见 [操作手册](操作手册.md)。

| 文件 / 命令 | 用途 |
| --- | --- |
| `01-Demo.cmd` | 前台运行演示库（带三张演示单） |
| `00-Start-Background-Demo.cmd` | 后台运行演示库 |
| `03-Show-Demo-Password.cmd` | 查看后台模式生成的密码 |
| `04-Stop-Background-Demo.cmd` | 停止后台演示 |
| `02-Workbench.cmd` | 启动另一套空的练习库 |
| `node server/main.ts --demo` | 命令行启动演示库 |

## 功能

- **工作台**：待办、最近测试、快捷入口
- **接口管理**：接口字段、版本、发布
- **场景管理 / 模拟管理**：回传场景、映射试跑
- **业务单据**：查看、领取、修正、重新回传
- **接口测试 / 测试管理**：单次和批量请求，隔离试跑
- **监控中心**：调用记录、批次链路
- **系统管理**：账号、连接配置、审计

顶栏可以切换日间主题和中英文。

## 真实 SAP 外发（可选）

默认走本地桩（`LOCAL_STUB`），不会请求 SAP。需要真实外发时，启动前设置这些环境变量：

| 变量 | 说明 |
| --- | --- |
| `WB_SAP_OUTBOUND=1` | 打开真实外发 |
| `WB_SAP_URL` | SAP REST 地址（必填） |
| `WB_SAP_USER` / `WB_SAP_PASSWORD` | Basic 认证账号密码，也可用 `WB_SAP_USER_FILE` / `WB_SAP_PASSWORD_FILE` |
| `WB_SAP_ALLOWED_HOST` | 可选，限制 `WB_SAP_URL` 的主机名 |
| `WB_SAP_HEAD_NAME` | 报文头 NAME，默认 `MM010` |
| `WB_SAP_TIMEOUT_MS` | 超时毫秒数，默认 15000 |

入站接口默认关闭，需要时用 `WB_INBOUND_KEY_FILE` 提供 Bearer token。

## 目录

| 目录 | 内容 |
| --- | --- |
| `server/` | 后端（`node:http` + `node:sqlite`） |
| `shared/` | 前后端共享的类型与十进制计算 |
| `web/` | 前端源码（React 19 + TypeScript） |
| `dist/` | 构建产物，已包含，可直接运行 |
| `scripts/` | 构建、冒烟、浏览器测试等脚本 |
| `tests/` | 自动测试（147 条） |
| `docs/` | 文档、截图和手册配图 |
| `data/` | 运行数据，不进 git |

## 开发

```bash
npm install
npm run check   # 类型检查
npm test        # 运行测试
npm run build   # 重新构建 dist
```

## 说明

- 默认只做本地模拟，不向外部发请求；仓库里的数据都是合成数据。
- 业务失败或结果未知的批次会冻结，不自动重发，等人工核实。
- 第三方库的许可见 `licenses/`。
