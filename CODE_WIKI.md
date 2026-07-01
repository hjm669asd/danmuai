# DanmuAI Code Wiki

> 本文档是 DanmuAI 仓库的结构化代码总览，覆盖项目整体架构、模块职责、关键类与函数、依赖关系与运行方式。
> 与 `README.md`、`docs/ARCHITECTURE.md` 互补：README 面向使用，本文档面向「理解代码」。

---

## 目录

1. [项目概述](#1-项目概述)
2. [技术栈与依赖](#2-技术栈与依赖)
3. [整体架构](#3-整体架构)
4. [目录结构](#4-目录结构)
5. [主链路与线程模型](#5-主链路与线程模型)
6. [主要模块职责](#6-主要模块职责)
7. [关键类与函数索引](#7-关键类与函数索引)
8. [Web 控制台与 API](#8-web-控制制台与-api)
9. [配置与持久化](#9-配置与持久化)
10. [打包发布与 CI](#10-打包发布与-ci)
11. [测试体系](#11-测试体系)
12. [运行方式](#12-运行方式)

---

## 1. 项目概述

**DanmuAI** 是一个 Windows 桌面弹幕助手工具：

- 截取所选显示器的**全屏画面**（内存中压缩，默认不落盘）
- 调用**视觉大模型**生成 5 条弹幕
- 以 **Qt 透明置顶浮层**滚动展示
- 默认通过 **温馨 Web 控制台**（pywebview 桌面壳）配置与启停
- Qt 仅负责弹幕 Overlay 与系统托盘

**项目定位**：为直播主播提供轻量、隐私友好的 AI 弹幕助手。截图压缩后发送模型，配置与密钥存于本机 `%APPDATA%/DanmuAI/`。

**核心能力**：

- 弹幕生成：固定识图间隔（`normal_recognition_interval_sec` 默认 5s）+ 每批 5 条；上一请求 in-flight 时跳过本轮
- 多服务商预设：火山方舟（豆包 Responses）、阿里云百炼、智谱、Moonshot、硅基流动、小米 MiMo 等
- 麦克风双轨：可叠加麦克风音频走 Chat Completions `input_audio` 或 Responses `input_audio`
- TTS 读弹幕：MiMo TTS、DashScope Qwen3（含 realtime WebSocket）
- 桌宠子系统：透明窗 + 精灵图动画 + 拖拽惯性 + 5 槽桌宠弹幕模式
- 梗弹幕库：远程 API 拉取 + 本地 SQLite 库 + AI 筛选
- 直播 Overlay：OBS 浏览器源 SSE 推流
- bililive_dm 集成：评论事件桥接 + 主链路推送（仅本地展示）

**License**：GPL-3.0-or-later。

---

## 2. 技术栈与依赖

| 组件 | 用途 |
|------|------|
| **Python 3.12**（推荐） | 主语言，target-version `py312` |
| **PyQt6** | 弹幕 Overlay、系统托盘、桌宠透明窗 |
| **FastAPI + uvicorn** | 本地 Web API（`127.0.0.1:18765`，loopback only） |
| **pywebview** | 桌面壳（Windows WebView2，独立子进程） |
| **httpx[http2]** | HTTP/2 客户端，AI API 请求 |
| **Pillow** | 图像压缩（JPEG quality 默认 85，max_width 默认 1024） |
| **SQLite**（标准库 `sqlite3`） | 配置存储（WAL 模式 + busy_timeout=5000） |
| **cryptography** | API Key 加密（Fernet 对称加密） |
| **keyboard** | 全局快捷键 |
| **python-Levenshtein** | 弹幕去重相似度计算（fallback rapidfuzz） |
| **sounddevice + numpy** | 麦克风 PCM 采集与回放 |
| **velopack** | Windows 安装包/更新框架 |
| **dashscope** | 阿里云 Qwen3 TTS |
| **websockets** | WebSocket 推送 + DashScope realtime TTS |

运行时依赖见 [requirements.txt](requirements.txt)；开发/测试见 [requirements-dev.txt](requirements-dev.txt)。

---

## 3. 整体架构

### 3.1 架构分层

```
┌─────────────────────────────────────────────────────────────────┐
│                  pywebview 桌面壳 (子进程)                      │
│                  webview_shell.py                               │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP / WebSocket (127.0.0.1:18765)
┌────────────────────────────▼────────────────────────────────────┐
│                  FastAPI Web 控制台 (uvicorn 线程)              │
│  web_console.py / web_console_runtime.py / web_console_ws.py    │
│  web_console_session_auth.py (Bearer token 授权)                │
│  web_api/ (扩展路由：persona / danmu-pool / pet / mic / ...)    │
│        ▲ invoke_on_main (信号)         ▼ status_snapshot        │
└────────┼───────────────────────────────────────┬─────────────────┘
         │                                       │
┌────────▼───────────────────────────────────────▼─────────────────┐
│            DanmuApp 状态机 (Qt 主线程, 单例)                     │
│  main.py + main_*_mixin.py (8 个 Mixin 拆分)                    │
│  ├── DanmuEngine (弹幕引擎) ─── DanmuOverlay (Qt 透明浮层)      │
│  ├── AiWorker + QThreadPool (ai_worker_pool)                    │
│  ├── ScreenCapturer + QThreadPool (capture_worker_pool)         │
│  ├── MicService + MicOrchestrator (麦克风双轨)                  │
│  ├── PersonaeManager (人格) + ConfigStore (SQLite)              │
│  ├── TrayManager + HotkeyManager + SingleInstanceGuard          │
│  ├── FloatingPanelEngine + FloatingPanelOverlay (悬浮窗模式)    │
│  ├── PetWindow + PetBarrageController (桌宠)                    │
│  └── LiveOverlayHub (直播 SSE 推流)                             │
└──────────────────────────────────────────────────────────────────┘
                             │
                  app/application/ (Phase 4 状态所有者)
                  RequestScheduler / RequestTimingService /
                  StatsState / RuntimeState / StatusSnapshotBuilder /
                  DiagnosticSnapshotBuilder / GenerationPipelineState
```

### 3.2 Phase 4 边界架构

项目遵循严格的「Phase 4 边界架构」：

- **状态所有者模式**：每个运行时关注点（统计、调度、计时、管线 ID、诊断）由 `app/application/` 下的**单一所有者**类持有；`DanmuApp` 上的对应字段仅作 legacy façade，禁止直接写。
- **Web ↔ Qt 边界**：HTTP/WS 在 uvicorn 线程，所有 Qt 对象变更必须经 `WebConsoleBridge` 信号 `invoke_on_main`（QueuedConnection + `threading.Event` 等待）回到主线程；读取走只读投影（`build_status_snapshot` / `build_diagnostic_snapshot`）。
- **敏感域旁路**：诊断、弹幕库、梗弹幕、读弹幕、桌宠等敏感域**不**走 `PUT /api/config`，而使用专用端点。
- **CI 强制执行**：[scripts/boundary_guard/](scripts/boundary_guard/) 用 19 条正则规则扫描 `git diff`，违反边界即 CI 失败。

---

## 4. 目录结构

```
.
├─ main.py                       # 入口：DanmuApp 状态机 + main()
├─ app/                          # 核心逻辑（AI、配置、弹幕、截图、托盘）
│  ├─ ai_client*.py              # AI 请求层（Qt Worker + HTTP + 双模式路由）
│  ├─ danmu_engine*.py           # 弹幕引擎（多轨道 + 去重 + 数据模型）
│  ├─ danmu_pool.py              # 公式化弹幕库（SQLite + top-up）
│  ├─ reply_parser.py           # AI 回复解析（多格式容错 + 批次归一化）
│  ├─ reply_queue.py            # 线程安全 FIFO 回复缓冲
│  ├─ screenshot_compress.py    # QPixmap→JPEG base64（内存）
│  ├─ image_compress.py / jpeg_resize.py  # PIL 压缩（Web 预览共用）
│  ├─ overlay.py                 # Qt 透明置顶弹幕浮层（60fps 脏矩形重绘）
│  ├─ floating_panel_*.py        # 侧边悬浮窗弹幕模式
│  ├─ live_overlay_hub.py       # 直播 OBS SSE 推流
│  ├─ snipper.py / region_selector.py  # 截图与框选
│  ├─ mic_*.py                  # 麦克风子系统（采集/编码/编排/检测/测试）
│  ├─ tts_*.py / danmu_tts*.py  # TTS 合成与播放
│  ├─ personae.py / persona_*.py # 人格系统（内建/CRUD/契约/版本史）
│  ├─ model_providers.py / model_catalog.py / model_selection.py  # 模型选择
│  ├─ config_store.py / config_defaults.py / config_migrations.py # 配置持久化
│  ├─ web_console*.py            # FastAPI + uvicorn Web 服务器
│  ├─ webview_shell.py           # pywebview 桌面壳（子进程）
│  ├─ tray.py / hotkey.py / single_instance.py  # 系统集成
│  ├─ update_service.py / velopack_*.py  # Velopack 更新
│  ├─ supabase_*.py             # Supabase（公告/反馈/更新元数据）
│  ├─ main_*_mixin.py            # DanmuApp 拆分（8 个 Mixin）
│  ├─ main_helpers.py / main_launch.py / runnable.py / worker_pools.py
│  ├─ application/              # Phase 4 状态所有者（13 个模块）
│  ├─ meme_barrage/             # 梗弹幕子系统（远程 API + 本地库 + AI 筛选）
│  ├─ pet/                      # 桌宠子系统（精灵图 + 拖拽 + 5 槽弹幕）
│  ├─ providers/                # 服务商抽象（adapters/ + capabilities + registry）
│  └─ web_api/                  # 扩展 FastAPI 路由（22 个域模块）
├─ web/static/                  # Web 控制台（SPA: index.html + app.js + 35 modules）
├─ tests/                       # pytest（700+ 用例，含 conftest 与 fakes）
├─ scripts/                     # 工具脚本（含 boundary_guard/ CI 守护）
├─ tools/bililive_dm_plugin_mock/  # .NET 4.6.1 弹幕姬插件 mock
├─ data/                        # 内置资源（人格/桌宠/平台模型目录/语料）
├─ supabase/migrations/         # Supabase SQL 迁移
├─ resources/                   # 图标资源
├─ DanmuAI.spec                 # PyInstaller 打包配置
├─ pyproject.toml / pytest.ini / conftest.py
├─ requirements.txt / requirements-dev.txt
└─ README.md / CONTRIBUTING.md / SECURITY.md / LICENSE
```

---

## 5. 主链路与线程模型

### 5.1 主链路（普通模式）

主链路定义于 [main.py](main.py) 头部注释与 [docs/MAIN_PIPELINE.md](docs/MAIN_PIPELINE.md)：

```
screenshot_timer (QTimer, 主线程)
   └─> _on_normal_capture_tick          # 检查 ai_in_flight 闸门
         └─> _schedule_capture          # 构建 CapturePlan，投递 capture_worker_pool
               └─> CaptureRunnable.run  # capture_worker_pool (单线程)
                     └─> execute_capture(plan)        # QScreen.grabWindow
                           └─> CaptureCoordinator.completed (信号, 主线程)
                                 └─> _on_capture_completed
                                       └─> _trigger_api_call       # 占用视觉 in-flight 槽位
                                             └─> AiRunnable.run   # ai_worker_pool (2 线程)
                                                   ├─ compress_screenshot(pixmap)
                                                   ├─ AiWorker._request  # doubao / openai 双模式
                                                   └─ AiWorker.finished (信号, 主线程)
                                                         └─> _on_ai_reply
                                                               ├─ 释放在途槽位
                                                               ├─ parse_ai_reply_payload + normalize_reply_batch
                                                               └─> _enqueue_reply_batch → AIReplyFIFOBuffer
                                                                     └─> _consume_reply_queue (reply_timer)
                                                                           └─> DanmuEngine.add_text → DanmuOverlay 上屏
```

**关键设计常量**（[app/main_helpers.py](app/main_helpers.py)）：

| 常量 | 值 | 说明 |
|------|----|------|
| `MAX_IN_FLIGHT` | 1 | 视觉 AI 并发槽位硬上限（并发会破坏过期判断与回复顺序） |
| `MAX_MIC_IN_FLIGHT` | 1 | 麦克风 AI 并发槽位 |
| `VISUAL_INFLIGHT_WARN_SEC` | 45.0 | 视觉请求 in-flight 警告阈值 |
| `VISUAL_INFLIGHT_RECOVER_SEC` | 48.0 | 视觉请求 in-flight 强制恢复阈值 |
| `REQUEST_WALL_CLOCK_SEC` | 45.0 | API 请求墙钟超时 |
| `STREAM_FIRST_CONTENT_TIMEOUT_SEC` | 20.0 | SSE 首内容超时 |
| `CAPTURE_FAIL_WARN_THRESHOLD` | 3 | 连续截图失败告警阈值 |

**两个核心 ID**：

- `screenshot_id`：每帧截图递增，用于「更新帧优于在途回复」的 supersede 判定
- `scene_generation`：场景配置指纹版本（`live_topic` / `user_nickname` / `screen_index` / `region_*` 变更时递增；start/stop 重置；截图不推进）

### 5.2 线程模型

| 线程 | 所在模块 | 职责 |
|------|----------|------|
| **Qt 主线程** | `DanmuApp` + Mixin | 所有 Qt 对象变更、信号槽、QTimer |
| **uvicorn 线程**（守护） | `web_console.py` | HTTP/WebSocket 请求处理 |
| **capture_worker_pool** | `worker_pools.py`（max 1） | `QScreen.grabWindow` 隔离抓屏 |
| **ai_worker_pool** | `worker_pools.py`（max 2） | `AiRunnable` 压缩 + AI HTTP |
| **meme_ai_pool** | `worker_pools.py`（max 1） | 梗弹幕 AI 筛选（隔离主视觉路径） |
| **meme_fetch_pool** | `worker_pools.py`（max 1） | 远程梗拉取（quit 须 waitForDone） |
| **pywebview 子进程** | `webview_shell.py` | WebView2 渲染（避免阻塞 Qt 主循环） |
| **daemon 线程** | TTS 播放 / Velopack 下载 / bililive_dm 推送 | 后台 IO |

**跨线程通信规则**：
- HTTP 线程 → 主线程：`WebConsoleBridge` 的 `pyqtSignal`（QueuedConnection）或 `invoke_on_main`（信号 + `threading.Event` 等待，超时抛 `MainThreadInvokeTimeout`）
- 主线程 → uvicorn 线程：`loop.call_soon_threadsafe`（状态推送、SSE/WS 广播）
- Worker pool → 主线程：`QRunnable` 内部 `emit` 信号（`CaptureCoordinator.completed` / `AiWorker.finished`）

---

## 6. 主要模块职责

### 6.1 入口与状态机

#### [main.py](main.py) — 应用入口与 `DanmuApp` 单例状态机
- **职责**：bootstrap / lifecycle / façade。持有截图定时、视觉/麦克风双轨 AI 调度、回复队列消费、场景代际淘汰、失败退避
- **关键类**：`DanmuApp`（继承 8 个 Mixin + `QObject`）
  - 信号：`state_changed(bool)`、`config_changed()`
  - 公开 façade：`build_status_snapshot()`、`apply_web_config_payload(payload)`
  - 关键方法：`_on_normal_capture_tick` / `_trigger_api_call` / `_on_ai_reply` / `_consume_reply_queue` / `_maybe_inject_local_fallback`
- **关键函数**：`main()` — `QApplication` + 单例守卫 + `DanmuApp` 构造 + `app.exec()`

#### `main_*_mixin.py` — `DanmuApp` 按 Phase 拆分的 Mixin

| Mixin | 文件 | 职责 |
|-------|------|------|
| `DanmuAppLaunchMixin` | [main_launch_mixin.py](app/main_launch_mixin.py) | 启动流程、Web 控制台/pywebview 装配 |
| `DanmuAppWebFacadeMixin` | [main_web_facade_mixin.py](app/main_web_facade_mixin.py) | 对 Web 暴露的 façade 方法 |
| `DanmuAppStateMixin` | [main_state_mixin.py](app/main_state_mixin.py) | 运行态字段、初始化 |
| `DanmuAppMicMixin` | [main_mic_mixin.py](app/main_mic_mixin.py) | 麦克风轮询与 AI 回复处理 |
| `DanmuAppDisplayMixin` | [main_display_mixin.py](app/main_display_mixin.py) | 弹幕上屏逻辑 |
| `DanmuAppRequestContextMixin` | [main_request_context_mixin.py](app/main_request_context_mixin.py) | 请求元数据 `_pending_request_meta` 复合键管理 |
| `DanmuAppMemeMixin` | [main_meme_mixin.py](app/main_meme_mixin.py) | 梗弹幕 worker 调度 |
| `DanmuAppLifecycleMixin` | [main_lifecycle_mixin.py](app/main_lifecycle_mixin.py) | start/stop/quit 生命周期 |

#### [main_helpers.py](app/main_helpers.py) — Qt 无关的纯常量与小工具
- 常量：`MAX_IN_FLIGHT`、墙钟/in-flight 超时阈值
- 类：`BatchTracker`（批次锚点 + `next_generation_time`，仅 debug 日志用）
- 函数：`reply_request_id(...)`、`density_right_target(...)`、`queue_capacity(...)`、`log_api_schedule(...)`

#### [main_launch.py](app/main_launch.py) — Pre-`DanmuApp` 启动助手
- `check_deprecated_launch_args()` — 检测 `--qt-ui`/`--legacy-ui` 等废弃参数（exit code 2）
- `web_launch_mode_from_argv()` — 返回 `"browser"` 或 `"webview"`
- `global_exception_hook` / `threading_exception_hook` — 全局异常钩子（脱敏 + 恢复通知）
- `register_unhandled_exception_notifier(notifier)` — 注册 Web 状态栏回调
- `show_startup_notice_if_needed(config, logger)` — 首次启动 `QMessageBox` 提示

#### [runnable.py](app/runnable.py) — `QRunnable` 桥
- `CaptureCoordinator(QObject)` — 主线程信号集线器（`completed` 信号携带 pixmap 回主）
- `CaptureRunnable(QRunnable)` — 在 `capture_worker_pool` 调 `execute_capture(plan)`
- `AiRunnable(QRunnable)` — 在 `ai_worker_pool` 调压缩 + `AiWorker._request`；禁止触碰 `DanmuApp` 状态

#### [worker_pools.py](app/worker_pools.py) — 懒初始化单例 `QThreadPool`
- `ai_worker_pool()`（max 2）/ `capture_worker_pool()`（max 1）/ `meme_ai_pool()`（max 1）/ `meme_fetch_pool()`（max 1）
- 隔离避免 hung 任务饿死主视觉路径

---

### 6.2 AI 请求管线

#### [ai_client.py](app/ai_client.py) — `AiWorker(QObject)`
- **职责**：Qt 信号桥，路由到双 API 模式（豆包 Responses / OpenAI Chat Completions），管理线程安全的 `httpx` 连接池
- **关键点**：每个 worker 线程持有自己的 `httpx.Client`（httpx 非线程安全），lazy 创建，HTTP/2 优先
- **信号**：`finished`、`error`，携带 `(message, persona_id, request_round, screenshot_id, captured_at, scene_generation, input_tokens, output_tokens)`
- **方法**：`_get_http_client()`、`mark_stopping()`/`reset_stopping()`、`resolve_request_credentials()`、`run_mic_audio_probe(...)`、`_request(...)`（双模式路由）、`_request_doubao`/`_request_openai`/`_stream_doubao`/`_stream_openai`、`close()`

#### [ai_client_requests.py](app/ai_client_requests.py) — HTTP 请求构建与流式解析
- **职责**：构造并流式发送两种 API 模式请求；凭证解析（含 persona-bound 模型选择 W-PERSONA-MODEL-BIND-001）；异常重试一次；SSE 流解析
- **强制行为**：所有请求注入 `thinking: {"type": "disabled"}`（除非显式开启）；`reasoning_content` 仅用于诊断，不作为弹幕输出
- **关键函数**：
  - `resolve_request_credentials(config)` / `resolve_request_credentials_for_persona(config, persona_id)` / `resolve_mic_request_credentials(config)`
  - `request_doubao(...)` / `stream_doubao(...)` — 豆包 `/responses`
  - `request_openai(...)` / `stream_openai(...)` — Chat Completions（SSE 行解析、首内容超时、墙钟超时）
  - `reset_worker_http_client(worker)` — 关闭并重建 worker 当前线程客户端

#### [ai_client_support.py](app/ai_client_support.py) — Qt 无关的纯逻辑助手
- 常量：`DEFAULT_MAX_TOKENS=512`、`DANMU_MIN_OUTPUT_TOKENS=512`、`DANMU_MIN_OUTPUT_TOKENS_THINKING=1024`
- 类：`AiProbeResult`（frozen dataclass：signal/message/input_tokens/output_tokens）
- 函数：`is_mimo_endpoint(endpoint)`、`sanitize_provider_error_snippet(message, max_len)`（脱敏 API key/base64/Authorization）、`format_http_status_error`/`format_openai_http_error`、`resolve_danmu_max_output_tokens(configured, use_thinking)`

#### [reply_parser.py](app/reply_parser.py) — AI 回复解析（多格式容错）
- **职责**：将 AI 原始文本解析为弹幕列表；剥离 MiniMax 风格 `reasoning` 标签；JSON 数组/envelope (`comments`/`replies`/`items`/`data`)/纯文本兜底；归一化为固定大小批次并从本地池补足
- **关键函数**：`parse_ai_reply_payload(text)`、`normalize_reply_batch(items, scene_count, filler_count, config)`
- **容错链**：JSON parse → `}{` 段切分 → `_heuristic_comments_from_malformed_json`（栈式解析，BUG-011 修复）→ 纯文本行切分

#### [reply_queue.py](app/reply_queue.py) — 线程安全 FIFO 缓冲
- **职责**：异步 AI 回复（生产者）与主线程消费定时器（消费者）之间的缓冲
- **类 `QueuedReply`**（frozen dataclass）：`persona_id`、`content`、`source`(`ai|fallback|mic`)、`replaceable`、`request_id`、`scene_generation` 等
- **类 `AIReplyFIFOBuffer`**：`push`/`pop`/`peek`/`prepend_batch`（mic/fallback 头插优先）、`drop_replaceable_fallbacks`（AI 回复到达时驱逐 fallback）、`purge_stale_by_generation`（场景代际淘汰，保留 mic）

#### [screenshot_compress.py](app/screenshot_compress.py) / [image_compress.py](app/image_compress.py) / [jpeg_resize.py](app/jpeg_resize.py)
- `compress_screenshot(pixmap, max_width, quality)` — `QPixmap` → `QImage`（RGB888）→ LANCZOS 下采样 → `QImageWriter` → `QBuffer` → base64 data URI
- `compress_image_bytes(data, max_width, quality)` — PIL 版本（Web 预览与运行时共用）
- `resize_rgb_to_jpeg_bytes(pil_image, max_width, quality)` — 共享 PIL resize 原语

---

### 6.3 弹幕引擎

#### [danmu_engine.py](app/danmu_engine.py) — `DanmuEngine(QObject)` 核心滚动引擎
- **职责**：多轨道布局、去重视窗、容量上限（offscreen 淘汰）、lazy 可见性/容量/motion-tick 计数、场景变更加速度曲线
- **不持有**：AI / Web / 调度状态；由 `DanmuApp._consume_reply_queue`（经 `add_text`）和 `DanmuOverlay._tick`（经 `update`）驱动
- **关键方法**：
  - 生命周期：`start`/`stop`、`set_screen_width`/`set_screen_height`、`reload_tracks`（布局变更时保留可见项）
  - 入口：`add_text(...)`（截断 → 去重 → 容量预占 → 选轨 → 注册 → 通知 overlay）、`add_item(item)`
  - 选轨 `_pick_track(item)`：空闲优先 → 反密度加权随机 → 兜底取最右沿 top-3 调 x
  - 容量：`pending_entry_count`、`offscreen_pending_count`、`entry_zone_overloaded`、`_prepare_capacity_for_new_item`、`_evict_furthest_offscreen_pending`
  - 去重：`_is_duplicate`（委托 `danmu_engine_dedup.is_duplicate_in_recent`）、`clear_dedup_window`
  - 运动：`update(speed_factor, dt_sec)` 应用加速度（cubic 升降曲线）+ 每轨左移；`needs_render_tick()`
  - 池集成：`danmu_pool_enabled`、`min_on_screen`、`deficit_below_min`、`needs_refill`、`trigger_acceleration(duration_frames, peak)`
- **模块函数**：`normalize_layout_mode`、`layout_height_ratio`、`clamp_danmu_lines`、`resolve_danmu_pending_entry_cap`、`resolve_danmu_track_retention_cap`、`resolve_danmu_color`（随机/加权）、`resolve_danmu_max_chars`、`normalize_danmu_display_text`、`resolve_danmu_display_text`（截断 + 人格前缀）

#### [danmu_engine_dedup.py](app/danmu_engine_dedup.py) — 去重原语
- **类 `DedupProfileStats`**（dataclass）：去重检查计数器（exact_set_hits/similarity_hits/length_pruned/…）
- **关键函数**：
  - `similarity(a, b)` — Levenshtein ratio（优先 `Levenshtein`，fallback `rapidfuzz`，再 fallback 纯 Python 编辑距离）
  - `is_duplicate_in_recent(content, recent, recent_exact_set, config, threshold_fallback=0.5)` — **级联去重**：O(1) exact-set → exact-window → length-prune（`|Δlen|/max_len > 1-threshold`）→ `similarity > threshold`
  - `dedup_profile_enabled()`（读 `DANMU_DEDUP_PROFILE`）、`snapshot_dedup_profile()`、`get_last_duplicate_observation()`

#### [danmu_engine_models.py](app/danmu_engine_models.py) — 数据模型
- **类 `DanmuItem`**（dataclass）：`content`、`persona`、`color`、`x/y/speed/width`、`batch_id`、`scene_generation` + 多个渲染缓存/可见性私有字段
- **类 `Track`**：`y` 坐标 + `items: list[DanmuItem]` + 密度/边沿缓存；`can_accept(item, screen_width, min_gap)`、`entry_zone_count(...)`、`update(speed_factor, dt_sec, engine)`（左移 + 分离离屏项 + 通知 engine）

#### [danmu_pool.py](app/danmu_pool.py) — 公式化弹幕库
- **职责**：SQLite 公式弹幕库（top-up `min_on_screen` + 检测「公式弹幕」绕过截断）
- **engine-facing 函数**：`pool_enabled`、`effective_min_on_screen`、`sample_danmu_for_config`、`is_formula_danmu_text`（带 WeakKeyDictionary 缓存）、`plan_pool_topup`、`plan_duplicate_loss_topup`、`maybe_pool_topup`
- **store CRUD**：`custom_danmu_count_for_store`、`custom_danmu_list_for_store`、`custom_danmu_insert_many_for_store`、`custom_danmu_random_sample_for_store`、`set_custom_danmu_pool_for_store`（增量 diff 避免 WAL 膨胀）、`migrate_custom_danmu_pool_json(store)`（一次性 JSON→SQLite 迁移）

#### [danmu_pool_overlay.py](app/danmu_pool_overlay.py) — Overlay 安全校验
- 函数 `is_overlay_safe(text, *, max_chars=15, min_chars=2)` — 长度/CJK/重复/URL/block-substring/block-regex/block-char 校验

---

### 6.4 配置与持久化

#### [config_store.py](app/config_store.py) — `ConfigStore`
- **职责**：SQLite 配置存储（WAL + busy_timeout=5000 + cached_statements=256）+ 内存缓存 + Fernet API Key 加密
- **位置**：`%APPDATA%/DanmuAI/config.db`，Fernet 密钥 `.key`（icacls/chmod 收紧权限）
- **安全模型**：缺 `cryptography` 时**敏感写失败关闭**；读取容忍 legacy base64 并自动升级 Fernet；损坏密钥先备份再重生（旧密文不可恢复）
- **关键方法**：
  - 写路径：`set(key, value)` / `set_if_changed` / `set_batch(items)`（commit-then-cache 防半写）
  - Web 保存：`apply_web_save(*, items, api_key, mic_api_key, custom_models)`（原子持久，内联加密 API Key 与自定义模型 apiKey）
  - 锁：`with_write_lock()` / `with_pool_write_lock()`（原子 `executemany+commit`）
  - 类型访问器：`get_int` / `get_float` / `get_json` / `set_json`
  - 密钥访问器：`get_api_key`/`set_api_key`、`get_mic_api_key`/`set_mic_api_key`、`get_tts_api_key`/`set_tts_api_key`
  - 自定义模型：`get_custom_models`/`set_custom_models`（含 `_migrate_custom_model_shape` 形状迁移）
  - 弹幕库 / 梗库 / 字体：`custom_danmu_*`、`meme_barrage_library_*`
  - 一次性迁移标记：`get_flag`/`set_flag`（`system_flags` 表）
  - `_maybe_migrate_legacy_api_to_custom_models()` — 启动期 legacy API → 默认自定义 profile 迁移

#### [config_defaults.py](app/config_defaults.py) — 默认值与模式感知默认
- 常量：`DEFAULT_DANMU_SPEED`、`DEFAULT_FONT_SIZE`、`DEFAULT_DEDUP_THRESHOLD`、`DEFAULT_IMAGE_MAX_WIDTH`、`DEFAULT_LANGUAGE` 等
- 函数：`export_web_config_defaults()`（Web 还原默认源）、`default_normal_reply_count_for_mode(mode)`、`config_value_with_default(config, key)`、`migrate_legacy_image_max_width(config)`（768→1024）、`migrate_legacy_display_mode_to_render_mode(config)`、`resolve_danmu_render_mode(config)`、`seed_config_defaults(config)`

#### [config_migrations.py](app/config_migrations.py) — 轻量 schema 迁移注册
- `register(version, name)` 装饰器、`run_pending(conn)`（按版本顺序执行，幂等，维护 `schema_meta.schema_version`）
- 当前 `MIGRATIONS` 为空（建立基线，零行为回归）

#### [env_config.py](app/env_config.py) — 运行时环境变量注册表
- 类 `EnvVar`（frozen dataclass）
- 注册项：`DANMU_API_SCHEDULE_DEBUG`、`DANMU_MIN_API_INTERVAL_MS`、`DANMU_REPLY_PIPELINE_LOG`、`DANMU_IMAGE_METRICS`、`DANMU_DEDUP_PROFILE`、`DANMU_OVERLAY_PROFILE`、`DANMU_STARTUP_TRACE`、`DANMU_SUPABASE_URL`/`DANMU_SUPABASE_ANON_KEY`、`DANMU_QT_UI`/`DANMU_WEB_CONSOLE`、`DANMU_WEB_LAUNCH`、`DANMU_BILILIVE_DM_PUSH_URL`/`DANMU_BILILIVE_DM_PUSH`
- 函数 `get(name, default=None)`

---

### 6.5 人格系统

| 文件 | 职责 |
|------|------|
| [personae.py](app/personae.py) | 兼容层 re-export + 显示名助手（`persona_display_name`、`persona_display_name_with_config`、`get_persona_custom_label`、`default_user_prompt`） |
| [persona_manager.py](app/persona_manager.py) | `PersonaManager`（`DanmuApp.personae` 实际类型）：内建 + 自定义 + 活跃集 CRUD；`pick_random` 均匀随机；schema 版本迁移（`_ACTIVE_VERSION=11`） |
| [persona_builtin.py](app/persona_builtin.py) | 加载 `data/personae_builtin.json`（lru_cache）；`BUILTIN_PERSONAE` / `BUILTIN_PERSONA_PINNED_FIRST` / `LEGACY_NAME_MAP` / `PERSONA_NAME_KEYS`；`normalize_persona_name` / `validate_persona_name` |
| [persona_contract.py](app/persona_contract.py) | 系统提示契约：强制模型返回 JSON 字符串数组；`get_reply_contract(config)`（语言感知）、`strip_reply_contract(system_pt)`（regex 剥离多种契约变体）、`ensure_reply_contract(system_pt, config)`；追加 `nickname`（W-NICKNAME-001）/ `live_topic`（W-LIVE-TOPIC-001） |
| [persona_version_history.py](app/persona_version_history.py) | `list_versions(templates, name)` — `TemplateManager` 版本审计 façade |

---

### 6.6 模型与服务商

#### [model_providers.py](app/model_providers.py) — 服务商预设与校验
- 14 个 `ProviderSpec`（frozen dataclass）：doubao / dashscope / zai / zhipu / moonshot / siliconflow / mimo / hunyuan / stepfun / baidu_cloud / openrouter / modelscope / custom_openai / custom_doubao
- 关键函数：`get_provider`、`normalize_endpoint(url)`（剥离 `/chat/completions`/`/responses`）、`is_valid_endpoint`、`resolve_api_transport(endpoint, api_mode)`、`resolve_active_model_id(config)`（W-CUSTOMMODEL-SCHEMA-002：`default_model_id` → `modelId` → `model`）、`model_supports_mic_audio(...)`、`mic_audio_supported_for_config(config)`、`validate_model_config(data)`

#### [model_catalog.py](app/model_catalog.py) — 平台模型目录（含定价）
- 11 个平台目录：DOUBAO / DASHSCOPE / SILICONFLOW / MIMO / ZAI / MOONSHOT / HUNYUAN / STEPFUN / BAIDU_CLOUD / OPENROUTER / MODELSCOPE
- 类：`ModelPrice`、`CatalogModel`、`PlatformCatalog`
- 函数：`list_platform_catalogs()`、`get_catalog_for_provider(provider_id)`、`default_catalog_model_id(provider_id)`（MiMo → `mimo-v2.5`）、`catalog_model_supports_mic(model_id)`

#### [model_selection.py](app/model_selection.py) — Web 校验与状态投影
- 函数：`validate_global_model_selection(...)`、`validate_web_config_patch(config, payload)`（保存前校验）、`resolve_model_status(config)`（`/api/status` 只读投影，source=`unknown|custom|catalog|freeform`）

#### `app/providers/` — 服务商抽象层

| 文件 | 职责 |
|------|------|
| [adapters/base.py](app/providers/adapters/base.py) | `ProviderAdapter` Protocol：`build_vision_user_content` / `patch_openai_chat_body` / `patch_probe_body` / `normalize_usage` |
| [adapters/default_openai.py](app/providers/adapters/default_openai.py) | `DefaultOpenAIAdapter`：vision content 顺序 `[text, image]`；`stream_options.include_usage`；`normalize_usage` 处理 dashscope 与标准两种 usage 风格 |
| [adapters/mimo.py](app/providers/adapters/mimo.py) | `MimoOpenAIAdapter(DefaultOpenAIAdapter)`：vision content 顺序 `[image, text]`（与默认相反）；mic audio 作为 `input_audio.data` 内联；强制 `thinking:disabled`；用 `max_completion_tokens` |
| [capabilities.py](app/providers/capabilities.py) | `ProviderCapabilities`（frozen dataclass）：transport / vision / mic_audio / thinking_param / supports_thinking / image_before_text / stream_usage_in_final_chunk / max_tokens_field / usage_token_style；`get_capabilities_for_endpoint(endpoint, api_mode)` 校验 transport 一致性 |
| [registry.py](app/providers/registry.py) | 主机注册表：endpoint → provider_id 推断；`HOST_ENTRIES` 按片段长度降序匹配；`guess_provider_from_endpoint` / `resolve_api_transport` / `provider_extra_headers`（OpenRouter Referer/X-Title）/ `is_minimax_endpoint`（注入 `reasoning_split`） |

---

### 6.7 Overlay 渲染

#### [overlay.py](app/overlay.py) — `DanmuOverlay(QWidget)` 滚动浮层
- **职责**：Qt 透明置顶浮层；60fps 脏矩形重绘；Win32 click-through（`WS_EX_LAYERED|WS_EX_TRANSPARENT`）；右侧淡入 / 左侧淡出分段 alpha；文本预渲染为 `QPixmap`（描边 + 填充）
- **关键点**：引擎驱动位置，本模块只 paint；16ms `PreciseTimer` 动画时运行，空闲停
- **方法**：`_paint_danmu_text(...)`（fast 8 方向描边 vs `QPainterPath.addText`）、`prepare_item_pixmap(item)`、`_item_opacity(item)`（淡入淡出 bucket 缓存）、`_tick()`、`paintEvent`、`apply_display_settings()`、`show_for_screen(screen_index, reload_tracks)`、`reassert_topmost_zorder()`

#### [floating_panel_engine.py](app/floating_panel_engine.py) — `FloatingPanelEngine`
- **职责**：侧边悬浮窗弹幕引擎（W-FP-V3-002，连续向上滚动）；items 从底部进入，越过顶部移除；垂直 min-gap 独立于水平 `DanmuEngine`
- **类**：`FloatingPanelItem`（dataclass）、`FloatingPanelEngine`
- **方法**：`apply_config()`、`set_panel_height`、`is_duplicate`、`can_accept_new_item(item_height)`、`add_text(...)`、`update(dt_sec, now)`、`min_vertical_gap(item_height)`、`relayout_vertical_gaps()`

#### [floating_panel_overlay.py](app/floating_panel_overlay.py) — `FloatingPanelOverlay(QWidget)`
- **职责**：右侧透明置顶窄窗；圆角卡片 + 预渲染 `QPixmap`；`_render_card_pixmap`（fast `drawText` 描边 vs `QPainterPath.addText`）；Win32 click-through；topmost 重申；屏幕对齐

#### [live_overlay_hub.py](app/live_overlay_hub.py) — `LiveOverlayHub`
- **职责**：OBS / 直播伴生 web 弹幕层；SSE 订阅管理与批量广播
- 主线程 `broadcast_batch` → uvicorn 线程通过 `asyncio.Queue` 推送给 SSE 客户端；无订阅者立即返回
- 方法：`broadcast_item(text, *, y, screen_width, screen_height, speed, source)`、`broadcast_batch(items, *, source, batch_id)`、`recent_items()`、`snapshot()`

---

### 6.8 Web 控制台

#### [web_console.py](app/web_console.py) — Web 服务器宿主
- **职责**：FastAPI + uvicorn 在守护线程；从 `web/static` 提供静态页；严格 uvicorn 线程 ↔ Qt 主线程边界；启动生成随机 Bearer token；默认 `127.0.0.1:18765`（loopback only）
- **类**：
  - `WebConsoleBridge(QObject)` — HTTP/WS worker 与 Qt 主线程间唯一写入口；持信号（`start_requested`/`stop_requested`/`toggle_requested`/`save_config_requested`/`region_select_requested`/`region_reset_requested`/`sync_invoke_requested`/`status_refresh_requested`）、log 环形缓冲、WS 消费者队列、`DiagnosticsHub`
  - `WebConsoleServer` — 持 uvicorn 线程、token、host/port、`DiagnosticsHub`、`LiveOverlayHub`、ready/bind-failed 事件、限次自动重启状态（S-006）
- **函数**：`attach_web_console(danmu_app, port)`（500ms `_tick_status` QTimer）、`maybe_restart_web_console(server)`（2/5/10s 退避，max 3 次）、`classify_web_console_startup(server)`（`ready`/`slow`/`failed`）、`try_recover_web_console_for_user_action(...)`、`open_web_console_browser(server, path)`

#### [web_console_runtime.py](app/web_console_runtime.py) — FastAPI/uvicorn 装配
- **类**：`_DanmuWebUvicornServer(uvicorn.Server)`（绑定后回调 `server._on_uvicorn_started()`）
- **函数**：`run_uvicorn_locked(server)` — 注册核心路由（`/api/session`、`/api/status`、`/api/logs/recent`、`/api/config` GET/PUT/POST、`/api/config/defaults`、`/api/personae`、`/api/screens`、`/api/meta`、`/api/providers`、`/api/model-catalog`、`/api/start|stop|toggle`）；挂载 `register_web_routes`、`register_live_overlay_routes`、`register_diagnostics_sse_route`、`register_websocket_routes`

#### [web_console_session_auth.py](app/web_console_session_auth.py) — `/api/session` 授权策略
- 三路径：有效 token → pass；同源 loopback（Origin/Referer 匹配 Host）→ pass；其他 → 401/403
- 函数：`is_loopback_host(host)`、`enforce_session_authorization(*, authorization, origin, referer, host, expected_token)`

#### [web_console_ws.py](app/web_console_ws.py) — WebSocket 端点
- `/ws/status`（状态推送）+ `/ws/logs`（日志推送）；close code 1008 用于 token 失败或连接数上限
- 消费上限：`_WS_MAX_STATUS_CONSUMERS=10`、`_WS_MAX_LOG_CONSUMERS=10`
- 函数：`_authenticate_websocket(websocket, expected_token, timeout_sec)`（首消息 `{"type":"auth","token":...}` + query 兜底）、`register_websocket_routes(app, bridge, token, websocket_route, websocket_disconnect)`

#### [web_console_support.py](app/web_console_support.py) — Web 控制台助手
- 类 `WebStatusSnapshot`（~50 字段 dataclass）
- 函数：`enumerate_screens()`（Qt `QScreen` DPR 缩放）、`export_config(config)`（脱敏 API key）、`extract_config_payload(body)`、`apply_config_patch(danmu_app, payload)`（委托主线程）、`save_config_via_bridge(bridge, payload, *, timeout_sec)`（`save_config_requested` 信号 + `threading.Event` 等待，10s 超时）

#### [web_static_mime.py](app/web_static_mime.py)
- `ensure_web_static_mime_types()` — Windows 注册表可能把 `.js` 映射为 `text/plain`，破坏 `<script type="module">`

#### [webview_shell.py](app/webview_shell.py) — pywebview 桌面壳
- **职责**：pywebview 在子进程运行（Qt 保留主 GUI loop）；握手（created/loaded 信号）、重试/退避、慢启动托盘气泡、浏览器兜底
- **类**：`WebViewShell`（持 `multiprocessing.Process`、ready/nav 队列、握手截止、spawn 尝试、browser-fallback 标记）
- **函数**：`preferred_webview_gui()`（`edgechromium`/`cocoa`/`gtk`）、`wait_for_http_server(base_url, timeout)`、`attach_webview_shell(danmu_app, server, *, initial_path, on_handshake_failed)`、`_fallback_to_system_browser(server, path, reason)`

#### `app/web_api/` — 扩展 FastAPI 路由（22 个域模块）
所有写操作经 `bridge.invoke_on_main` + DanmuApp façade；读取用投影快照。敏感域**旁路** `PUT /api/config`：

| 文件 | 路由 | 说明 |
|------|------|------|
| [routes.py](app/web_api/routes.py) | 总注册器 | 内联 Pydantic 模型 + `register_web_routes` + `register_diagnostics_sse_route`（SSE 间隔 2.5s） |
| [capture_region.py](app/web_api/capture_region.py) | `/api/capture-region/*` | 框选状态机：IDLE/SELECTING/SAVED/CANCELLED/INVALID |
| [console_theme.py](app/web_api/console_theme.py) | `/api/console-theme` | light/dark 偏好 |
| [custom_models.py](app/web_api/custom_models.py) | `/api/custom-models/*` | CRUD + probe；W-CUSTOMMODEL-SCHEMA-002（`model_ids: list[str]` 1:N + `default_model_id` + `max_tokens`） |
| [danmu_pool.py](app/web_api/danmu_pool.py) | `/api/danmu-pool/*` | 公式弹幕库专用 API |
| [danmu_read.py](app/web_api/danmu_read.py) | `/api/danmu-read/*` | TTS 读弹幕专用 API；拒绝 `custom_openai`/`doubao` |
| [font_registry.py](app/web_api/font_registry.py) | `/api/fonts/*` | 字体文件导入/列表/删除（async 上传） |
| [live_overlay.py](app/web_api/live_overlay.py) | `/api/live-overlay/*` | 透明页 + SSE + 测试弹幕 |
| [meme_barrage.py](app/web_api/meme_barrage.py) | `/api/meme-barrage/*` | 标签 5min 缓存 |
| [mic_test.py](app/web_api/mic_test.py) | `/api/mic/{test,devices,test-send}` | 麦克风测试 |
| [persona.py](app/web_api/persona.py) | `/api/personae/*` | 模板 detail / 版本 / save / rollback / create / delete |
| [pet.py](app/web_api/pet.py) | `/api/pet/*` | 桌宠 façade 委托 |
| [preview_compress.py](app/web_api/preview_compress.py) | `/api/preview/compress` | async，max 10MB，max_width 64-4096，quality 1-95 |
| [providers.py](app/web_api/providers.py) | `/api/provider-rules` | 只读服务商规则 |
| [update.py](app/web_api/update.py) | `/api/update/*` | Velopack 更新状态 |
| [announcements_state.py](app/web_api/announcements_state.py) | — | 公告已读状态 JSON |
| [app_update_state.py](app/web_api/app_update_state.py) | — | 更新弹窗已忽略状态 |
| [bililive_dm_bridge.py](app/web_api/bililive_dm_bridge.py) | `POST /api/plugin/bililive-dm/reply` | 评论事件桥接（无 Bearer，仅 loopback） |
| [bililive_dm_push.py](app/web_api/bililive_dm_push.py) | — | DanmuAI → 插件推送契约（`PushRequest` Pydantic） |

---

### 6.9 麦克风子系统

| 文件 | 职责 |
|------|------|
| [mic_service.py](app/mic_service.py) | `MicService` façade（Qt-free）：`sync`/`is_running`/`snapshot_pcm`/`try_snapshot_pcm_ms`（非阻塞 peek）；静态 `is_available`/`list_input_devices`/`input_device_exists` |
| [mic_capture.py](app/mic_capture.py) | `MicCaptureService`：sounddevice `InputStream` + `MicRingBuffer`（默认 12s 容量，内存 only，不落盘）；设备热切换/默认跟随/兜底；`MicInputDeviceInfo`（frozen） |
| [mic_orchestrator.py](app/mic_orchestrator.py) | `MicOrchestrator`：生命周期（基于 engine_running + 模型音频支持）、周期轮询、底噪校准（1.5s 采样）、utterance-end PCM 快照；持 `MicUtteranceDetector`；`poll_ms=600`（`MIC_POLL_MS`） |
| [mic_buffer.py](app/mic_buffer.py) | `MicRingBuffer`：线程安全环形缓冲 |
| [mic_encode.py](app/mic_encode.py) | PCM → WAV data URI 编码 |
| [mic_utterance.py](app/mic_utterance.py) | `MicUtteranceDetector`：能量阈值 + 静默检测 utterance 结束 |
| [mic_prompt.py](app/mic_prompt.py) | 麦克风提示词构建 |
| [mic_test.py](app/mic_test.py) / [mic_test_send.py](app/mic_test_send.py) | 麦克风测试（含发送给 AI 验证） |
| [main_mic_probe.py](app/main_mic_probe.py) | 主线程探测助手 |

---

### 6.10 TTS 读弹幕

| 文件 | 职责 |
|------|------|
| [tts_providers.py](app/tts_providers.py) | TTS 适配器层：`MimoTtsAdapter`（chat/completions audio，base64 WAV in `message.audio.data`）、`QwenTtsHttpAdapter`（DashScope MultiModalConversation.call）、`QwenTtsRealtimeAdapter`（DashScope realtime WebSocket，PCM 24kHz mono 16-bit）；`resolve_tts_config`、`synthesize_tts`、`get_tts_adapter` |
| [tts_catalog.py](app/tts_catalog.py) | TTS 平台/模型/音色目录：`TTS_CATALOG`（MiMo + Qwen3 含 realtime + instruct-realtime）；`list_catalog_for_api`、`voice_ids_for`、`normalize_catalog_voice`（白名单兜底） |
| [danmu_tts.py](app/danmu_tts.py) | 兼容层 re-export（`synthesize_mimo_tts`/`synthesize_tts`/`resolve_tts_config`） |
| [danmu_tts_playback.py](app/danmu_tts_playback.py) | `DanmuTtsPlayback(QObject)`：sounddevice + wave 本地 WAV 互斥播放；`playback_finished` 信号；daemon 线程解码耦；`_append_trailing_pause`（80ms fade + 1s 静音） |
| [tts_audio_utils.py](app/tts_audio_utils.py) | `pcm_to_wav` 等 WAV 工具 |
| [danmu_read_service.py](app/danmu_read_service.py) | `DanmuReadService`：选可见弹幕 → 解析配置 → 合成 → 播放编排 |

---

### 6.11 桌宠子系统（`app/pet/`）

| 文件 | 职责 |
|------|------|
| [pet_window.py](app/pet_window.py) | `PetWindow(QWidget)`：透明窗 + 精灵图动画定时器（16ms）+ 拖拽/惯性物理 + 上下文菜单 + 命令框 + 气泡；Win32 集成（`apply_overlay_exstyles`、`reassert_hwnd_topmost`、`stack_hwnd_above`、DWM 圆角禁用）；常量 `_DRAG_THRESHOLD_PX=4`、`_MOMENTUM_FRICTION=0.88`、`_MOMENTUM_MAX_DURATION_MS=900` |
| [pet_assets.py](app/pet_assets.py) | `PetAssetPack` + PetDex 格式加载（`pet.json` + 8×9 spritesheet）；沙箱化 `%APPDATA%/DanmuAI/pet-packs`；常量 `PET_FRAME_W=192`、`PET_FRAME_H=208`、`PET_MAX_COLS/ROWS=9`；9 种状态 `PETDEX_STATE_SPECS` |
| [pet_animation_mapper.py](app/pet_animation_mapper.py) | `resolve_pet_animation_hint(app, one_shot, one_shot_until, now)`（one-shot 覆盖 1.5s 窗口内）；`VALID_ANIMATIONS=("idle","review","wave","failed","run","jump")` |
| [pet_barrage.py](app/pet_barrage.py) | `PetBarrageController`：5 槽桌宠弹幕（`PET_BARRAGE_COUNT=5`），复用 `PetWindow`；`deliver_batch(texts, persona_id, batch_id, scene_generation, source)` |
| [pet_command_service.py](app/pet_command_service.py) | `PetCommandService`：待注入桌宠命令（最多 1 条 pending，TTL + 剩余 apply 次数）；`consume_for_prompt()` 在视觉请求触发前消费 |
| [pet_prompt.py](app/pet_prompt.py) | `build_pet_command_user_pt` / `append_pet_command_to_system_pt`（注入桌宠命令块到 prompt） |
| [pet_state.py](app/pet_state.py) | `PetSettings` / `PetBarrageSettings` / `PetBarrageSlot`（frozen dataclass），从 ConfigStore 投影 |
| [pet_facade.py](app/pet_facade.py) | DanmuApp façade：`show_pet`/`hide_pet`/`close_pet`、资产对话框导入、命令提交、设置快照；`PET_CONFIG_KEYS`（19 个键） |

---

### 6.12 梗弹幕库（`app/meme_barrage/`）

| 文件 | 职责 |
|------|------|
| [client.py](app/meme_barrage/client.py) | `MemeBarrageApiClient`：httpx 远程 API（`API_BASE="https://hguofichp.cn:10086"`，自定义 auth header `Dpahjdoiaw` + `Origin`）；`page` / `sort_all_barrage` / `dict_list`；`FALLBACK_TAGS`（27 标签） |
| [config.py](app/meme_barrage/config.py) | 读 ConfigStore 公式配置（不走 `PUT /api/config`）；`normalize_meme_barrage_tags`（max 3）、`load_meme_barrage_cursors` / `persist_meme_barrage_cursors` |
| [store.py](app/meme_barrage/store.py) | `MemeBarrageStore`：本地 SQLite 库（表 `meme_barrage_library`，`LIBRARY_MAX_ROWS=10_000`）；`fetch_batch_by_offset` |
| [service.py](app/meme_barrage/service.py) | `MemeBarrageService`：运行时胶水（display FIFO + 集合游标 + 文本过滤）；`enqueue_display` / `pop_display_batch` / `collect_local_batch` / `apply_remote_page` |
| [ai_select.py](app/meme_barrage/ai_select.py) | AI 提示词构建 + 解析：`build_meme_select_system_prompt`（zh/en）、`parse_meme_ai_selection(text, candidates)` |
| [runnable.py](app/meme_barrage/runnable.py) | `MemeFetchRunnable` / `MemeAiSelectRunnable`（QRunnable） |

---

### 6.13 应用层 Phase 4 状态所有者（`app/application/`）

每个模块是某运行时关注点的**单一所有者**，`DanmuApp` 字段为 legacy façade。

| 文件 | 所有者类 | 职责 |
|------|----------|------|
| [stats_state.py](app/application/stats_state.py) | `StatsState` | 会话统计真实所有者（`danmu_count`、`total_input_tokens`、`total_output_tokens`、`start_time`） |
| [runtime_state.py](app/application/runtime_state.py) | `RuntimeState`（frozen） | 不可变运行态视图（~20 字段）投影自 `DanmuApp` |
| [status_snapshot.py](app/application/status_snapshot.py) | `StatusSnapshotBuilder` | 组装 `/api/status` JSON（只读投影，无 AI/队列/ConfigStore 写） |
| [diagnostic_snapshot.py](app/application/diagnostic_snapshot.py) | `DiagnosticSnapshotBuilder` | 组装 `/api/diagnostics` 快照（调度/计时/ID 链，与 `/api/status` 隔离敏感数据） |
| [diagnostics_hub.py](app/application/diagnostics_hub.py) | `DiagnosticsHub` | SSE 订阅管理 + 跨线程 `loop.call_soon_threadsafe` 广播 |
| [request_scheduler.py](app/application/request_scheduler.py) | `RequestScheduler` | 视觉 API 触发限流（`last_api_trigger_at`）；`block_reason` / `can_trigger` / `record_trigger_time` |
| [request_timing_service.py](app/application/request_timing_service.py) | `RequestTimingService` | RTT 采样（复合键 `{round}:{screenshot_id}:{generation}`）；`smart_cooldown_ms`（P90 × 0.9，clamp 1500-30000ms）；`purge_stale`（120s） |
| [generation_pipeline_state.py](app/application/generation_pipeline_state.py) | `GenerationPipelineState`（frozen） | 视觉主链路 ID 链只读投影（`from_app` classmethod） |
| [live_status_projection.py](app/application/live_status_projection.py) | `LiveStatusSnapshot` | 纯只读直播状态投影（无 Qt） |
| [config_service.py](app/application/config_service.py) | `ConfigService` | `PUT /api/config` 唯一入口（白名单 `WEB_CONFIG_KEYS` ~60 键 + 钳制）；`apply_web_config_patch`、`set_default_model_selection`（双写规则）、`scene_version_fingerprint` |
| [danmu_diagnostics.py](app/application/danmu_diagnostics.py) | `DanmuDiagnosticsRecorder` | 未上屏事件记录（粗粒度，无截图/prompt/key）；`KNOWN_REASONS` frozenset |
| [web_runtime_state.py](app/application/web_runtime_state.py) | `WebRuntimeState` | Web 控制台错误栏 + Overlay 布局缓存 |
| [bililive_dm_bridge_service.py](app/application/bililive_dm_bridge_service.py) | — | W-BILILIVE-DM-PLUGIN-BRIDGE-003：旁路主链路（无截图/无 reply_queue/无 Qt 主线程），为 bililive_dm 评论事件生成 AI 回复 |
| [bililive_dm_push_service.py](app/application/bililive_dm_push_service.py) | — | W-BILILIVE-DM-PLUGIN-PUSH-004：旁路推送批次到 bililive_dm 插件（fire-and-forget daemon） |

---

### 6.14 系统集成

| 文件 | 职责 |
|------|------|
| [tray.py](app/tray.py) | `TrayManager`：`QSystemTrayIcon` + 菜单（显示控制台/检查更新/卸载/退出）；`_UpdateCheckBridge` 跨线程信号桥；进度对话框 200ms 轮询；三按钮卸载（保留/删除数据/取消） |
| [hotkey.py](app/hotkey.py) | `HotkeyManager(QObject)`：`keyboard` 库注册全局快捷键；`_ToggleBridge` 信号回主线程；`_normalize_hotkey`（小写 + 去空格） |
| [single_instance.py](app/single_instance.py) | `SingleInstanceGuard`：`QLocalServer`/`QLocalSocket` 单例（server name = sha256(APPDATA) 前缀 `DanmuAI-`）；`SingleInstanceAcquireKind`（`PRIMARY`/`ACTIVATED_EXISTING`/`ACTIVATION_FAILED`）；探测→监听竞态窗口重试 |
| [snipper.py](app/snipper.py) | `ScreenCapturer` + `CapturePlan`：`build_plan()` 主线程几何解析；`execute_capture(plan)` worker 线程像素抓取；窗口→屏幕兜底（cap 3 + 每 20） |
| [region_selector.py](app/region_selector.py) | `RegionSelectorOverlay(QWidget)`：全屏半透明遮罩 + 橡皮筋框选；emit `selection_finished(QRect)`/`selection_cancelled`；`MIN_REGION_SIZE=10` |

---

### 6.15 更新机制

| 文件 | 职责 |
|------|------|
| [update_service.py](app/update_service.py) | `UpdateStatus`（dataclass）+ 线程安全状态机；Velopack `check_for_updates` / `download_updates` / `apply_updates_and_restart`；daemon 线程下载 + `on_progress` |
| [velopack_runtime.py](app/velopack_runtime.py) | `run_startup_apply_if_needed()`：QApplication 前必须运行；注册 `delete_user_data_if_requested` 卸载钩子 |
| [velopack_config.py](app/velopack_config.py) | `UPDATE_FEED_URL = "https://updates.qiaoqiao.buzz/releases/win/stable"` |
| [release_channels.py](app/release_channels.py) | 发布渠道 |
| [version.py](app/version.py) / [version_compare.py](app/version_compare.py) | 版本号与比较 |

---

### 6.16 Supabase 集成

| 文件 | 职责 |
|------|------|
| [supabase_config.py](app/supabase_config.py) | 解析 Supabase URL + anon key：env 优先 → `web/static/supabase-config.js`；`SupabaseCredentials`（frozen）；拒绝 `YOUR_PROJECT` 占位符 |
| [supabase_app_updates.py](app/supabase_app_updates.py) | 读 `app_updates` PostgREST（anon，enabled rows）；300s TTL + 过期兜底；`AppUpdateFetchResult`（cache_state: `fresh`/`cache_hit`/`stale_fallback`/`miss`） |

---

### 6.17 其他横切模块

| 文件 | 职责 |
|------|------|
| [logger.py](app/logger.py) | 日志配置（脱敏） |
| [translations*.py](app/translations.py) | i18n（`tr` 函数，`translations_danmu`/`translations_settings`/`translations_ui` 分域） |
| [templates.py](app/templates.py) | `TemplateManager`（人格模板版本历史） |
| [history_writer.py](app/history_writer.py) | 弹幕文本历史异步写入（SQLite） |
| [lifetime_stats.py](app/lifetime_stats.py) | 持久累计统计 |
| [session_run_log.py](app/session_run_log.py) | 会话运行日志 |
| [live_freshness.py](app/live_freshness.py) | `is_model_slow` / `build_local_fallback_batch`（慢模型本地兜底） |
| [image_metrics.py](app/image_metrics.py) | 压缩路径 debug 指标（`DANMU_IMAGE_METRICS`） |
| [bundle_paths.py](app/bundle_paths.py) | `resource_path(...)` PyInstaller `_MEIPASS` 资源解析 |
| [startup_trace.py](app/startup_trace.py) | `log_startup` / `mark_app_start` 启动追踪（`DANMU_STARTUP_TRACE`） |
| [win32_overlay_zorder.py](app/win32_overlay_zorder.py) | Win32 置顶 zorder 助手 |
| [api_schedule.py](app/api_schedule.py) | `pixels_per_second` / `time_to_anchor_boundary`（批次锚点时间计算） |
| [api_probe.py](app/api_probe.py) | API 探测 |
| [uninstall_service.py](app/uninstall_service.py) | 卸载服务 |
| [doubao_responses_stream.py](app/doubao_responses_stream.py) | 豆包 Responses SSE 流解析 |
| [font_registry.py](app/font_registry.py) | 字体注册表（导入的字体文件 SHA256 索引） |

---

## 7. 关键类与函数索引

### 7.1 核心类速查表

| 类 | 文件 | 角色 |
|----|------|------|
| `DanmuApp` | [main.py](main.py) | 单例状态机（8 Mixin + QObject） |
| `DanmuEngine` | [danmu_engine.py](app/danmu_engine.py) | 滚动弹幕引擎 |
| `DanmuItem` / `Track` | [danmu_engine_models.py](app/danmu_engine_models.py) | 弹幕项与轨道数据模型 |
| `DanmuOverlay` | [overlay.py](app/overlay.py) | Qt 透明置顶滚动浮层 |
| `FloatingPanelEngine` / `FloatingPanelOverlay` | [floating_panel_*.py](app/floating_panel_engine.py) | 侧边悬浮窗弹幕 |
| `AiWorker` | [ai_client.py](app/ai_client.py) | Qt 信号桥 + httpx 连接池 |
| `AiRunnable` / `CaptureRunnable` / `CaptureCoordinator` | [runnable.py](app/runnable.py) | QRunnable 桥 |
| `AIReplyFIFOBuffer` / `QueuedReply` | [reply_queue.py](app/reply_queue.py) | 线程安全回复缓冲 |
| `ConfigStore` | [config_store.py](app/config_store.py) | SQLite + Fernet 配置 |
| `PersonaManager` | [persona_manager.py](app/persona_manager.py) | 人格 CRUD |
| `MicService` / `MicOrchestrator` / `MicCaptureService` | [mic_*.py](app/mic_service.py) | 麦克风子系统 |
| `DanmuTtsPlayback` | [danmu_tts_playback.py](app/danmu_tts_playback.py) | WAV 互斥播放 |
| `PetWindow` / `PetBarrageController` | [pet/*.py](app/pet/pet_window.py) | 桌宠 |
| `MemeBarrageService` | [meme_barrage/service.py](app/meme_barrage/service.py) | 梗弹幕运行时 |
| `LiveOverlayHub` | [live_overlay_hub.py](app/live_overlay_hub.py) | 直播 SSE 推流 |
| `WebConsoleBridge` / `WebConsoleServer` | [web_console.py](app/web_console.py) | Web 服务器宿主 |
| `WebViewShell` | [webview_shell.py](app/webview_shell.py) | pywebview 子进程壳 |
| `TrayManager` / `HotkeyManager` / `SingleInstanceGuard` | [tray.py](app/tray.py) 等 | 系统集成 |
| `UpdateStatus` | [update_service.py](app/update_service.py) | Velopack 更新状态 |
| `StatusSnapshotBuilder` / `DiagnosticSnapshotBuilder` | [app/application/](app/application/status_snapshot.py) | 只读投影 |
| `RequestScheduler` / `RequestTimingService` | [app/application/](app/application/request_scheduler.py) | 调度与计时所有者 |
| `StatsState` / `RuntimeState` | [app/application/](app/application/stats_state.py) | 统计与运行态所有者 |
| `ConfigService` | [app/application/config_service.py](app/application/config_service.py) | `PUT /api/config` 唯一入口 |
| `ProviderAdapter` / `DefaultOpenAIAdapter` / `MimoOpenAIAdapter` | [providers/adapters/](app/providers/adapters/base.py) | 服务商适配器 |
| `ProviderCapabilities` | [providers/capabilities.py](app/providers/capabilities.py) | 服务商能力声明 |

### 7.2 关键函数速查表

| 函数 | 文件 | 用途 |
|------|------|------|
| `main()` | [main.py](main.py) | 入口 |
| `compress_screenshot(pixmap, max_width, quality)` | [screenshot_compress.py](app/screenshot_compress.py) | QPixmap→JPEG base64 data URI |
| `parse_ai_reply_payload(text)` | [reply_parser.py](app/reply_parser.py) | AI 回复多格式解析 |
| `normalize_reply_batch(items, scene_count, filler_count, config)` | [reply_parser.py](app/reply_parser.py) | 批次归一化 + 池补足 |
| `is_duplicate_in_recent(content, recent, recent_exact_set, config)` | [danmu_engine_dedup.py](app/danmu_engine_dedup.py) | 级联去重 |
| `resolve_request_credentials(config)` | [ai_client_requests.py](app/ai_client_requests.py) | 凭证解析 |
| `resolve_api_transport(endpoint, api_mode)` | [providers/registry.py](app/providers/registry.py) | Responses vs Chat Completions |
| `resolve_active_model_id(config)` | [model_providers.py](app/model_providers.py) | W-CUSTOMMODEL-SCHEMA-002 |
| `apply_web_config_patch(app, payload)` | [app/application/config_service.py](app/application/config_service.py) | `PUT /api/config` 唯一入口 |
| `set_default_model_selection(config, model_id)` | [app/application/config_service.py](app/application/config_service.py) | 默认模型双写 |
| `invoke_on_main(...)` | [web_console.py](app/web_console.py) | HTTP→主线程同步调用 |
| `build_status_snapshot()` | [app/application/status_snapshot.py](app/application/status_snapshot.py) | `/api/status` 投影 |
| `enforce_session_authorization(...)` | [web_console_session_auth.py](app/web_console_session_auth.py) | `/api/session` 授权 |
| `resolve_screen_index(config)` | [snipper.py](app/snipper.py) | 多屏索引钳制 |
| `plan_pool_topup(engine, config)` | [danmu_pool.py](app/danmu_pool.py) | 弹幕库补足 |
| `is_overlay_safe(text)` | [danmu_pool_overlay.py](app/danmu_pool_overlay.py) | 公式弹幕安全校验 |
| `synthesize_tts(api_key, text, *, resolved, ...)` | [tts_providers.py](app/tts_providers.py) | TTS 合成 |
| `run_startup_apply_if_needed()` | [velopack_runtime.py](app/velopack_runtime.py) | Velopack 启动钩子 |

---

## 8. Web 控制台与 API

### 8.1 控制台地址与授权

- **地址**：`http://127.0.0.1:18765`（仅本机 loopback）
- **写操作**：需会话 Bearer token（启动生成）；`GET /api/update/channels` 为公开只读
- **授权策略**（[web_console_session_auth.py](app/web_console_session_auth.py)）：有效 token / 同源 loopback / 否则 401-403

### 8.2 主要 API 端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/api/session` | GET | 会话与 token |
| `/api/status` | GET | 运行态投影（`build_status_snapshot`） |
| `/api/logs/recent` | GET | 最近日志（脱敏） |
| `/api/config` | GET/PUT/POST | 配置读取/保存（`PUT` 经 `ConfigService` 白名单） |
| `/api/config/defaults` | GET | 还原默认源 |
| `/api/personae` | GET | 人格列表 |
| `/api/screens` | GET | 屏幕枚举 |
| `/api/meta` / `/api/providers` / `/api/model-catalog` | GET | 元数据/服务商/模型目录 |
| `/api/start` `/api/stop` `/api/toggle` | POST | 启停控制 |
| `/api/diagnostics` | GET | 诊断快照（独立于 status） |
| `/api/diagnostics/events` | GET (SSE) | 诊断 SSE（2.5s 间隔） |
| `/api/custom-models/*` | * | 自定义模型 CRUD + probe |
| `/api/danmu-pool/*` | * | 公式弹幕库 |
| `/api/meme-barrage/*` | * | 梗弹幕 |
| `/api/danmu-read/*` | * | TTS 读弹幕 |
| `/api/pet/*` | * | 桌宠 |
| `/api/mic/{test,devices,test-send}` | * | 麦克风测试 |
| `/api/capture-region/*` | * | 框选 |
| `/api/fonts/*` | * | 字体导入/列表/删除 |
| `/api/preview/compress` | POST | 压缩预览 |
| `/api/provider-rules` | GET | 服务商规则 |
| `/api/update/{channels,status,check,download,restart}` | * | Velopack 更新 |
| `/api/live-overlay/*` | * | 直播 Overlay |
| `/api/plugin/bililive-dm/reply` | POST | bililive_dm 评论桥接（无 Bearer） |
| `/ws/status` `/ws/logs` | WS | 状态/日志推送（首消息 auth） |

### 8.3 Web 前端结构（`web/static/`）

- **`index.html`** — 单页应用外壳：侧栏导航 + 主内容区；内联 SVG sprite（~30 symbols）；内联 Tailwind 配置（cream/warmPink/softPeach/pastelYellow/warmText 调色板 + Nunito 字体）；6 大页面（overview/persona/danmu-pool/pet/settings/guide）；模态框（modelModal/restoreDefaultsModal/deleteModelConfirmModal/errorReportModal/appUpdateModal/rewardModal）
- **`app.js`** — 入口，懒加载 danmu-pool/pet/diagnostics 面板
- **`modules/`（35 个）** — 按功能组织：
  - **transport.js** — API client + realtime transport（`apiFetch`/`refreshSession`/`startRealtimeTransport`）
  - **status.js** — 状态快照应用
  - **settings*.js** — 设置表单（core/capture-region/compress-preview/custom-models/danmu-preview/defaults/fonts/hints/mic-tools/model-catalog/providers/tabs）
  - **app-*.js** — 页面级（danmu-pool/error-reporting/live-overlay-panel/meme-barrage-page/persona-topic-page/pet-page/setup-guide/update-banner）
  - **content-*.js** — 内容页（announcements/feedback/pages/tutorial）
  - **guide-tabs.js / live-settings-tabs.js** — 标签切换
  - **logs.js** — 日志缓冲（WS + HTTP 兜底）
  - **theme.js** — light/dark 主题（localStorage）
  - **diagnostics.js** — 诊断面板（懒加载，SSE）
- **`warm-tokens*.css`** — 设计令牌（基础/组件/暗色/布局/页面）
- **`live-overlay.html` / `live-overlay.js`** — OBS 浏览器源页
- **`supabase-config.js`**（gitignore）+ `supabase-config.example.js` + `supabase-client.js`

---

## 9. 配置与持久化

### 9.1 配置位置

- **配置库**：`%APPDATA%/DanmuAI/config.db`（SQLite WAL）
- **Fernet 密钥**：`%APPDATA%/DanmuAI/.key`（icacls/chmod 收紧；损坏先备份再重生）
- 非 Windows 且无 `APPDATA` 时落在 `./DanmuAI/`

### 9.2 配置关键键（节选）

| 域 | 键 |
|----|----|
| API | `api_endpoint` / `api_key`（Fernet） / `model` / `api_mode` |
| Mic | `mic_mode_enabled` / `mic_window_sec` / `mic_input_device_id` / `mic_use_visual_model` |
| 截图 | `screen_index` / `region_x`/`region_y`/`region_w`/`region_h` / `image_max_width` / `image_quality` |
| 弹幕 | `danmu_speed`（0.5-10） / `danmu_lines` / `danmu_render_mode`（scrolling/floating_panel） / `opacity`（0-100） |
| 节奏 | `normal_recognition_interval_sec` / `normal_reply_count` / `dedup_threshold` |
| 人格 | `persona_active` / `persona_labels` / `persona_model_bindings` |
| 桌宠 | `pet_enabled` / `pet_scale`（0.5-2.0）/ `pet_position` 等 19 键 |
| TTS | `tts_provider` / `tts_endpoint` / `tts_model` / `tts_voice` |

### 9.3 敏感域旁路

以下域**不**经 `PUT /api/config`，使用专用端点：诊断、弹幕库、梗弹幕、读弹幕（TTS）、桌宠、字体、框选、自定义模型。

### 9.4 隐私要点

- 截图**仅在内存中压缩**后发送给 AI，默认不落盘
- 截图不写入日志；API key 错误信息经 `sanitize_provider_error_snippet` 脱敏
- API Key 优先 Fernet 加密；缺 `cryptography` 时 base64 退化并警告
- Web API 仅监听 `127.0.0.1`；写操作需 Bearer token
- 用户首次启动若本地配置不存在，自动创建配置库

---

## 10. 打包发布与 CI

### 10.1 PyInstaller 打包（[DanmuAI.spec](DanmuAI.spec)）

- 仅 PyQt6（EXCLUDES 显式排除 PyQt5/PySide2/PySide6 + 开发工具）
- `datas` 显式列出 `web/static`（**排除 `supabase-config.js`**，含凭据不应打入发布包）+ `data/personae_builtin.json` + `data/pet/default` + `resources/icon.png`
- `hiddenimports` 按分区组织：第三方包 → app 顶层 → `app.application` / `meme_barrage` / `pet` / `providers` / `web_api` 子包；uvicorn 必须 `collect_submodules` + 显式协议自动选择模块
- `console=False`（GUI 应用无控制台）
- 产物：`dist/DanmuAI/DanmuAI.exe`

### 10.2 发布脚本（[scripts/](scripts/)）

- [build_exe.ps1](scripts/build_exe.ps1) — PyInstaller onedir Windows 包
- [velopack_pack.ps1](scripts/velopack_pack.ps1) / [velopack_poc.ps1](scripts/velopack_poc.ps1) — Velopack 打包
- [publish_windows_release.ps1](scripts/publish_windows_release.ps1) — 完整发布管线（Setup/Portable/nupkg/releases.win.json）
- [upload_r2_release.ps1](scripts/upload_r2_release.ps1) — Cloudflare R2 上传（主源）
- [upload_github_release.ps1](scripts/upload_github_release.ps1) — GitHub Releases 镜像
- [sign_windows_release.ps1](scripts/sign_windows_release.ps1) — 代码签名

### 10.3 CI（[.github/workflows/ci.yml](.github/workflows/ci.yml)）

两个 job（`windows-latest`，Python 3.12）：

1. **`test`** — 安装依赖 → `ruff check app main.py tests scripts` → `python -m pytest tests/ -v --tb=short`
2. **`pack-windows`** — 设置 .NET SDK 8.0 + vpk → `build_exe.ps1` → `velopack_pack.ps1` → 校验产物（Setup.exe / full.nupkg / releases.win.json）

### 10.4 Boundary Guard（[scripts/boundary_guard/](scripts/boundary_guard/)）

CI 架构守护工具：扫描 `git diff`，19 条正则规则强制 Phase 4 边界。

- `cli.py` — `main(argv)` 返回 0 PASS / 1 FAIL
- `runner.py` — `run_boundary_guard(repo_root)` 跑 19 个 `check_*`
- `rules/` — 8 个规则模块（web/runtime/request/config/pipeline/diagnostics/status/baseline）
- `reporters.py` — `format_findings(findings)`（纯文本，CI grep 友好）
- 触达主链路 / Web API 时本地运行：`python scripts/boundary_guard.py`

---

## 11. 测试体系

### 11.1 测试组织（[tests/](tests/)）

- `conftest.py`（根）— 把 `TMP`/`TEMP`/`TMPDIR` 重定向到 `.pytest_tmp/`（避免受限账户权限问题）
- `tests/conftest.py` — per-test 子目录（`run-<pid>-<uuid>`）
- `tests/helpers/` + `tests/fakes.py` + `tests/boundary_guard_helpers.py` + `tests/diagnostics_helpers.py` + `tests/web_console_helpers.py`
- `pytest.ini` — `testpaths = tests`、`pythonpath = .`
- 700+ 用例，覆盖：主链路、AI client、回复解析、弹幕引擎、去重、配置、Web 控制台、自定义模型、图像压缩、UI 模式、桌宠、梗弹幕、麦克风、TTS、Overlay、Boundary Guard 规则等

### 11.2 本地测试建议（[CONTRIBUTING.md](CONTRIBUTING.md)）

本地**不要**跑全量 `python -m pytest tests/`（700+ 条，内存高易卡顿），按改动范围**分批** `-q -x`：

```bash
ruff check app main.py tests scripts
# 批次 1
python -m pytest tests/test_reply_parser.py tests/test_p0_main_flow.py tests/test_danmu_engine.py tests/test_config_store.py tests/test_ai_client.py -q -x
# 批次 2 — Web / UI 改动
python -m pytest tests/test_web_console.py tests/test_web_persona_api.py tests/test_web_custom_models.py tests/test_image_compress.py tests/test_ui_mode.py -q -x
# 触达主链路 / Web API 时
python scripts/boundary_guard.py
```

---

## 12. 运行方式

### 12.1 开发运行

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt   # 可选，跑测试/lint
python main.py                         # 默认：pywebview + Web 控制台 + 托盘 + Qt 弹幕 Overlay
python main.py --web-browser           # 用系统浏览器打开控制台
```

**首次启动**：若本地配置不存在，程序自动创建配置库。请在 Web「助手设置」中检查 API Key 等基础项。

### 12.2 关键环境变量

| 环境变量 | 说明 |
|----------|------|
| `DANMU_WEB_LAUNCH=browser` | 强制系统浏览器（等同 `--web-browser`） |
| `DANMU_DEDUP_PROFILE=1` | 弹幕去重统计（`/api/status.dedup_profile` 与 debug 汇总） |
| `DANMU_IMAGE_METRICS=1` | 压缩路径 debug 指标（不落盘 Base64） |
| `DANMU_OVERLAY_PROFILE=1` | Overlay 渲染 profile |
| `DANMU_STARTUP_TRACE=1` | 启动追踪日志 |
| `DANMU_REPLY_PIPELINE_LOG=1` | 回复管线日志 |
| `DANMU_API_SCHEDULE_DEBUG=1` | API 调度 debug 日志 |
| `DANMU_MIN_API_INTERVAL_MS=...` | API 最小间隔覆盖 |
| `DANMU_SUPABASE_URL` / `DANMU_SUPABASE_ANON_KEY` | 覆盖 `supabase-config.js` |
| `DANMU_BILILIVE_DM_PUSH_URL` / `DANMU_BILILIVE_DM_PUSH` | bililive_dm 推送 |

### 12.3 API Key 配置

1. 启动后在 Web 控制台打开 **助手设置**
2. 填写 `API Endpoint` / `API Key` / `Model`；在「服务商预设」中选平台可自动填入默认地址
3. 在「节奏与截图策略」「图像压缩预览」调整参数；多屏时在「显示器」下拉选择目标屏
4. 点击 **保存配置**，再在 **温馨控制台** 点击 **生成弹幕**

**常用预设**：

| 预设 | 默认 Endpoint | 协议 | 模型示例 |
|------|---------------|------|----------|
| 火山方舟 | `https://ark.cn-beijing.volces.com/api/v3` | 豆包 Responses | `doubao-seed-1-6-flash-250828` |
| 阿里云百炼 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | OpenAI 兼容 | `qwen-vl-max` |
| 小米 MiMo | `https://api.xiaomimimo.com/v1` | OpenAI 兼容 | `mimo-v2.5`（MiMo-V2.5） |
| 硅基流动 | `https://api.siliconflow.cn/v1` | OpenAI 兼容 | `Qwen/Qwen3-VL-8B-Instruct` |

完整列表见 [app/model_providers.py](app/model_providers.py)；带价格/徽章的目录见 [app/model_catalog.py](app/model_catalog.py) 与 `GET /api/model-catalog`。

### 12.4 普通用户安装

无需安装 Python 或 Git。从主发布源下载安装包：

- **主下载**：<https://updates.qiaoqiao.buzz/downloads/DanmuAI-Setup.exe>（Setup.exe，支持自定义安装路径）
- **便携版**：<https://updates.qiaoqiao.buzz/downloads/PEPETII.DanmuAI-win-Portable.zip>
- GitHub Releases 为[镜像/备用](https://github.com/PEPETII/danmuai/releases)

**要求**：WebView2 Runtime（Win10/11 多数已预装）；若桌面壳无法打开，可在安装目录用 `DanmuAI.exe --web-browser` 回退系统浏览器。配置与密钥保存在 `%APPDATA%\DanmuAI\`，与程序安装目录分离；更新/卸载默认保留用户数据。当前安装包未代码签名，Windows 可能显示 SmartScreen「未知发布者」。

### 12.5 开发者打包 Windows exe

```powershell
pip install -r requirements.txt -r requirements-dev.txt
.\scripts\publish_windows_release.ps1   # PyInstaller + Velopack
# 开发调试仅构建 onedir：
.\scripts\build_exe.ps1   # → dist\DanmuAI\
```

运行诊断：`%APPDATA%\DanmuAI\startup.log`。

---

## 附录：bililive_dm 插件 Mock（[tools/bililive_dm_plugin_mock/](tools/bililive_dm_plugin_mock/)）

.NET Framework 4.6.1 参考插件（弹幕姬插件），用于测试 bililive_dm 集成。三种能力（**仅本地展示，不进直播间自动发送**）：

1. **MOCK-001** — 插件自检（右键管理 → AddDM 5 条预设测试弹幕）
2. **BRIDGE-002/003** — 插件 → DanmuAI（`POST /api/plugin/bililive-dm/reply`，评论事件驱动 AI 本地展示）
3. **PUSH-004** — DanmuAI → 插件（`POST http://127.0.0.1:18766/api/plugin/danmuai/push/`，主链路结果推到插件侧栏）

**协议**（snake_case JSON）：
- Bridge：`{room_id, user_name, user_id, text}` → `{ok, error, items}`
- Push：`{source, batch_id, items, persona}` → `{ok, error, displayed}`
- Sanitize：去重空、≤60 chars/item、max 5 items

**构建**：`dotnet build sdk/BilibiliDM_PluginFramework.csproj` → `dotnet build src/BililiveDmMockPlugin.csproj`
**安装路径**：`%USERPROFILE%\Documents\弹幕姬\Plugins\`
**自检**：`python tools/bililive_dm_plugin_mock/scripts/repro_push_call.py`

---

## 附录：Supabase 后端（[supabase/](supabase/)）

SQL 迁移（[supabase/migrations/](supabase/migrations/)）：

| 迁移 | 表 / 用途 |
|------|-----------|
| `001_announcements_feedback.sql` | 公告与反馈 |
| `002_error_reports.sql` | 错误上报 |
| `003_app_updates.sql` | 应用更新元数据（`latest_version`/`release_url`） |
| `008_error_reports_user_note.sql` | 错误报告用户备注 |
| `009_tutorial_links.sql` | 教程链接 |
| `010_feedback_context.sql` | 反馈上下文 |

**配置**：复制 `web/static/supabase-config.example.js` → `web/static/supabase-config.js` 并填写项目 URL 与 anon key；打包时随 `web/static` 分发（但 PyInstaller spec 排除该文件避免凭据入包）。发版后须在 Supabase `app_updates` 表维护 `latest_version`/`release_url`。
