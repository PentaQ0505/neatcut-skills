# neatcut-skills

`neatcut-skills` 为 macOS 原生录屏口播与剪辑桌面软件 **Neatcut** 的官方 Agent 技能包，遵循 MIT 开源许可证与 `skillProtocolVersion: "1.0.0"` 协议规范。

通过将 `neatcut-skills` 接入 Claude Desktop、Claude Code、Codex / ChatGPT、Cursor、Kimi Code、Antigravity 与 Windsurf，外部 AI 编程助手可调用 Neatcut 本机受控 MCP 服务（`stdio` 桥接进程 `Neatcut --mcp` 或本地回环端点 `http://127.0.0.1:47920/mcp`），驱动从 Git 变更提炼演示提纲、隐身提词器同步导引录制、口播气口精剪、源空间隐私打码到多平台成片导出的标准化工作流。

---

## 1. 环境前提

| 项目 | 要求与路径 |
| :--- | :--- |
| 操作系统 | macOS 14.0（Sonoma）及以上版本（推荐 Apple Silicon） |
| 桌面宿主程序 | 已安装 Neatcut 桌面客户端（默认路径 `/Applications/Neatcut.app`，最低版本 `1.0.0`） |
| 技能协议版本 | `skillProtocolVersion: "1.0.0"` |
| 本地鉴权凭据 | Neatcut 启动本地 MCP 服务时自动生成 `~/Library/Application Support/Neatcut/mcp.token`（POSIX 权限 `0600`） |
| 开源许可证 | MIT License（详见 [`LICENSE`](./LICENSE)） |

---

## 2. 仓库目录结构

```text
neatcut-skills/
├── LICENSE                                  # MIT 开源许可证
├── README.md                                # 安装接入指南、技能说明与协议手册
├── package.json                             # @neatcut/skills 包清单与协议版本声明
├── .claude-plugin/
│   └── plugin.json                          # Claude 插件清单
├── .codex-plugin/
│   └── plugin.json                          # Codex 插件清单
├── templates/
│   ├── BRANDKIT.example.md                  # 工程级品牌视觉、画布字体与事实边界模板
│   └── DEMO.example.md                      # 演示视频分镜结构与节奏脚本模板
└── skills/
    ├── neatcut-core/SKILL.md                # 核心协议基线、有理数时基、乐观锁与安全红线
    ├── neatcut-pr-to-demo/SKILL.md          # Git Diff / PR 转产品发布演示视频
    ├── neatcut-talking-head/SKILL.md        # 技术口播去静音精剪、术语校准与包装
    ├── neatcut-privacy-audit/SKILL.md       # 空间指针联动、视觉 OCR 扫描与源空间隐私打码
    ├── neatcut-social-cutdowns/SKILL.md     # 9:16 竖屏、1:1 方屏及高清 README 动图衍生
    └── neatcut-remake/SKILL.md              # 参考样片节奏拆解与 Keep/Replace 结构迁移
```

---

## 3. 安装与接入方式

完成完整接入需包含两项配置：① 注册 Neatcut 本地 MCP 服务；② 将 `skills/neatcut-*` 安装至目标 AI 客户端的技能目录。提供以下四种接入方式：

### 3.1 方式一：Neatcut 桌面客户端图形界面一键接入（推荐）

1. 启动 `/Applications/Neatcut.app`。
2. 按快捷键 `⌘,` 打开设置窗口，切换至外部 AI 客户端管理页。
3. 点击一键连接按钮（或针对单个已检测到的客户端点击连接）。Neatcut 会自动开启本地回环 MCP 监听，生成客户端专属启动桥脚本 `~/Library/Application Support/Neatcut/Agents/<client>/neatcut-mcp`，并将全部 6 个技能目录同步至对应客户端的全局技能目录（修改现有配置文件前自动生成 `.before-neatcut` 备份文件）。

### 3.2 方式二：Neatcut 命令行一键接入

在终端直接执行以下命令，即可检测本机已安装的 AI 客户端并批量完成 MCP 注册与技能安装：

```bash
# 查看本机 7 款 AI 客户端的检测与连接状态
/Applications/Neatcut.app/Contents/MacOS/Neatcut agent status

# 一键连接本机所有已安装的 AI 客户端并同步全部 6 项技能
/Applications/Neatcut.app/Contents/MacOS/Neatcut agent connect --all

# 为本机所有支持配置文件的客户端预先写入 MCP 配置与技能（含尚未安装主程序的客户端）
/Applications/Neatcut.app/Contents/MacOS/Neatcut agent connect --all --force

# 一键断开所有已连接客户端并清理 neatcut MCP 配置项与技能目录
/Applications/Neatcut.app/Contents/MacOS/Neatcut agent disconnect --all
```

### 3.3 方式三：通过 `npx skills` 从独立仓库安装技能包

仅需从本独立仓库拉取或更新 `SKILL.md` 技能文件时，可执行：

```bash
npx skills add PentaQ0505/neatcut-skills
```

若目标客户端尚未注册 Neatcut MCP 服务，请配合 3.2 节命令或 3.4 节手动配置完成 MCP 接入。

### 3.4 方式四：手动克隆仓库并配置各客户端

1. 克隆本仓库至本地：

```bash
git clone https://github.com/PentaQ0505/neatcut-skills.git
cd neatcut-skills
```

2. 按下表将 `skills/neatcut-*` 复制至目标客户端的技能目录，并在对应配置文件中注册 `neatcut` MCP 服务：

| 客户端 | 配置文件路径 | 技能安装目录 | 接入方式 |
| :--- | :--- | :--- | :--- |
| Claude Desktop | `~/Library/Application Support/Neatcut/Agents/Neatcut.mcpb` | 随 `.mcpb` 扩展引导加载 | 双击签名桌面扩展包安装 |
| Codex / ChatGPT | `~/.codex/config.toml` | `~/.codex/skills/` | TOML `stdio` 启动项 + 技能目录复制 |
| Claude Code | `~/.claude.json` | `~/.claude/skills/` | `claude mcp add` 或 JSON `mcpServers` + 技能目录复制 |
| Cursor | `~/.cursor/mcp.json` | `~/.cursor/skills/` | JSON `mcpServers` + 技能目录复制 |
| Kimi Code | `~/.kimi/mcp.json` | `~/.kimi/skills/` | JSON `mcpServers` + 技能目录复制 |
| Antigravity | `~/.gemini/antigravity/mcp_config.json` | `~/.agents/skills/` | JSON `mcpServers` + 技能目录复制 |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | `~/.codeium/windsurf/skills/` | JSON `mcpServers` + 技能目录复制 |

#### JSON 客户端配置示例（Cursor / Claude Code / Kimi Code / Antigravity / Windsurf）

在对应客户端的 JSON 配置文件中合并以下 `mcpServers.neatcut` 节点，并复制技能目录：

```json
{
  "mcpServers": {
    "neatcut": {
      "command": "/Applications/Neatcut.app/Contents/MacOS/Neatcut",
      "args": ["--mcp"]
    }
  }
}
```

```bash
# 以 Cursor 为例复制 6 项技能包（其他客户端替换为上表对应技能安装目录）
mkdir -p ~/.cursor/skills
cp -R skills/neatcut-* ~/.cursor/skills/
```

Claude Code 也可直接通过官方 CLI 注册用户级 MCP 服务并复制技能：

```bash
claude mcp add --scope user neatcut /Applications/Neatcut.app/Contents/MacOS/Neatcut -- --mcp
mkdir -p ~/.claude/skills
cp -R skills/neatcut-* ~/.claude/skills/
```

#### Codex（`~/.codex/config.toml`）配置示例

```toml
[mcp_servers.neatcut]
command = "/Applications/Neatcut.app/Contents/MacOS/Neatcut"
args = ["--mcp"]
```

```bash
mkdir -p ~/.codex/skills
cp -R skills/neatcut-* ~/.codex/skills/
```

#### 本地 Streamable HTTP 直连说明（进阶调试）

当 Neatcut 桌面端开启外部 Agent 服务后，本机回环地址 `http://127.0.0.1:47920/mcp` 同步接收符合 MCP Streamable HTTP 规范的 JSON-RPC 请求。所有 HTTP 请求须携带本机 Bearer 令牌，且禁止携带浏览器 `Origin` 或 `Sec-Fetch-*` 请求头：

```bash
TOKEN=$(cat "$HOME/Library/Application Support/Neatcut/mcp.token")
curl -sS -X POST "http://127.0.0.1:47920/mcp" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## 4. 六项核心技能详解与调用示例

全部 6 项技能均以 `neatcut-core` 为底层协议基线，在接入完成的 AI 客户端对话框中直接输入自然语言需求即可自动匹配对应技能执行。

| 技能名称 | 路径 | 适用场景 | 核心执行机制 |
| :--- | :--- | :--- | :--- |
| `neatcut-core` | [`skills/neatcut-core/SKILL.md`](./skills/neatcut-core/SKILL.md) | 所有 Neatcut MCP 读写事务的底层协议基线 | 强制执行 `RationalTime(value, scale=60000)` 整数有理数时间轴、乐观锁 `expectedRevision`、500 容量 `idempotencyKey` 幂等队列、人工锁定项跳过（`skippedLockedItems`）与单轮内联质量报告（`inlineQualityReport`） |
| `neatcut-pr-to-demo` | [`skills/neatcut-pr-to-demo/SKILL.md`](./skills/neatcut-pr-to-demo/SKILL.md) | 从代码提交或 PR 生成并录制产品功能演示视频 | 读取当前仓库 `git diff` 与 `.neatcut/BRANDKIT.md`，生成分步讲解词，调用 `capture_prepare_session` 预置隐身提词器与同步导引配音，录制结束后自动施加点击弹簧缩放、标注卡片、质量门禁检查与成片导出 |
| `neatcut-talking-head` | [`skills/neatcut-talking-head/SKILL.md`](./skills/neatcut-talking-head/SKILL.md) | 技术口播粗剪、气口保留、字幕术语校准与声学包装 | 基于 `tightFast` / `naturalLecture` / `relaxedPacing` 三档呼吸节奏裁剪静音段并保留自然句尾气口，修正技术专有名词字幕，避开右下角出镜形象布置标注卡，配置人声降噪与 `-14 dB` 背景配乐自动闪避 |
| `neatcut-privacy-audit` | [`skills/neatcut-privacy-audit/SKILL.md`](./skills/neatcut-privacy-audit/SKILL.md) | 录屏成片导出前的敏感凭证扫描与源空间无死角打码 | 结合用户在 Neatcut 画布框选的 `@region(t, x, y, w, h)` 空间指针、`media_inspect` 脱敏胶片条及本机 Vision `ocrBlocks` 坐标文本块，定位密钥、邮箱、私有域名与内网 IP，在完整暴露时段烘焙缩放前源空间归一化遮罩 |
| `neatcut-social-cutdowns` | [`skills/neatcut-social-cutdowns/SKILL.md`](./skills/neatcut-social-cutdowns/SKILL.md) | 从 `16:9` 主工程衍生多平台比例成片与文档动图 | 自动派生 `9:16` 竖屏短视频（顶部标题区 + 底部 `16%` 平台交互安全区字幕抬升）、`1:1` 方屏信息流短片，以及供 GitHub README 与 PR 描述使用的 `gif_high_palette` 自适应调色板高帧率 GIF |
| `neatcut-remake` | [`skills/neatcut-remake/SKILL.md`](./skills/neatcut-remake/SKILL.md) | 拆解高水准参考样片节奏并迁移至自有产品演示工程 | 分析参考视频的开场钩子时长、镜头推进频次与章节转场密度，生成包含 `Keep`（保留节奏骨架）与 `Replace`（替换自有功能画面与真实解说词）的 `.neatcut/DEMO.md` 脚本并落地到当前 Neatcut 工程 |

### 典型提示词调用示例

在 Claude Code、Cursor、Codex 或 Antigravity 中可直接输入以下指令触发对应技能工作流：

1. **Git 变更转产品发布演示（`neatcut-pr-to-demo`）**
   > 读取当前分支相对于 `main` 的 `git diff` 和 `.neatcut/BRANDKIT.md`，使用 `neatcut-pr-to-demo` 技能准备一场 45 秒的新功能发布演示录制会话，启用无浏览器地址栏的本地 Web 舞台窗口和中文离线导引配音，待我录制完成后自动补齐点击缩放并通过质量检查导出 `1080p60` MP4。
2. **技术口播精剪与字幕校准（`neatcut-talking-head`）**
   > 使用 `neatcut-talking-head` 技能对当前 Neatcut 打开的口播工程执行自然教学节奏（`naturalLecture`）去静音粗剪，把字幕里识别错误的 SwiftUI、ScreenCaptureKit 和 Ed25519 术语修正，并避开右下角虚拟形象添加章节重点标注卡。
3. **全片隐私审查与源空间打码（`neatcut-privacy-audit`）**
   > 运行 `neatcut-privacy-audit` 技能检查当前 Neatcut 工程，读取我在画布上框选的 `@region` 指针以及全片 OCR 文本块，将所有 `.env` 密钥、测试邮箱和内网地址在完整出现时间段内添加像素化隐私打码，并复核打码后画面确认零泄露。
4. **多平台短视频与 README 动图衍生（`neatcut-social-cutdowns`）**
   > 基于当前 Neatcut 主时间线运行 `neatcut-social-cutdowns` 技能，分别导出一条字幕避开底部 `16%` 安全区的 `9:16` 竖屏成片，以及一张前 12 秒核心操作的高清 `gif_high_palette` 动图用于更新仓库 `README.md`。
5. **参考样片节奏复刻（`neatcut-remake`）**
   > 使用 `neatcut-remake` 技能拆解本地参考样片的镜头缩放节奏和章节时长配比，输出 `.neatcut/DEMO.md` 结构脚本，并将这套时间节奏应用到当前 Neatcut 工程的新版本演示素材上。

---

## 5. 受控 MCP 工具矩阵与事务状态码

### 5.1 12 项受控 MCP 工具清单

Neatcut 通过内部统一命令总线 `CoreCommandBus` 暴露以下 12 项受控 MCP 工具，所有经由 MCP 执行的修改均自动聚合为单步原生撤销栈记录（用户在 Neatcut 界面按一次 `⌘Z` 即可完整回退整批 Agent 操作）：

| 工具名称 | 分类 | 输入参数与职责 |
| :--- | :--- | :--- |
| `project_get_state` | 状态读取 | 返回当前工程 `revision`、时间线轨道、切片、缩放段、隐私遮罩、字幕词级时间戳、音频配置及人工锁定项列表 |
| `workspace_get_pointers` | 空间指针 | 读取用户在 Neatcut 界面选中的时间区间 `@range(start..end)`、切片引用 `@clip(id)` 与画布框选区域 `@region(t, x, y, w, h)` |
| `media_inspect` | 媒体审阅 | 按给定时间范围抽取经 `TimelineCompositor` 烘焙隐私遮罩后的脱敏胶片条（`1 fps`），并附带本机 Vision 框架识别的归一化 `ocrBlocks` 文本框坐标与音频包络统计 |
| `edit_propose_batch` | 变更预演 | 在不落盘修改工程的前提下校验批量编辑动作合法性，返回预计剪除时长占比、人工锁定跳过项（`skippedLockedItems`）及变更摘要 |
| `edit_apply_batch` | 事务提交 | 携带 `expectedRevision` 与 `idempotencyKey` 原子提交批量编辑命令，并在响应体内联返回剪口边界前后 `80ms` 音频 RMS 能量自检结果（`inlineQualityReport`） |
| `edit_revert` | 版本回滚 | 将工程精确回退至指定的历史修订版本 `targetRevision` |
| `capture_list_targets` | 采集枚举 | 列出当前 macOS 会话可供录制的屏幕、独立应用窗口与音频输入设备标识 |
| `capture_prepare_session` | 录制预置 | 配置录制目标（或启动无浏览器标签栏的 `CleanWebStageWindow` 本地网页舞台）、隐身悬浮提词器文稿、录中同步导引 TTS 配音及虚拟出镜模式 |
| `capture_control` | 录制控制 | 驱动录制会话的启动、分步推进、暂停与停止，采集期间目标窗口外围强制渲染不可被录入的红色自动化边框 |
| `narration_manage` | 配音与字幕 | 执行本机离线语音转写对齐、系统离线神经语音合成、已配置的云端 TTS 试听及解说轨时间轴对齐 |
| `quality_check` | 质量门禁 | 导出前全面核查音画同步、响度峰值、字幕越界、出镜形象遮挡、未打码敏感文本残留与剪口截字风险 |
| `export_job` | 成片导出 | 触发同源 Metal `TimelineCompositor` 渲染管线，在工程专属 `<project>/exports/` 沙箱目录内输出 MP4、MOV 或自适应调色板 GIF |

### 5.2 标准事务闭环与状态码处理规范

Agent 调用写操作工具时遵循“读取状态 → 预演校验 → 原子提交 → 门禁核查 → 导出成片”五步闭环，并按以下规则处理服务端状态码：

| 状态码 / 字段 | 触发条件 | 客户端处理策略 |
| :--- | :--- | :--- |
| `200` + `inlineQualityReport` | `edit_apply_batch` 成功提交 | 检查内联报告中的 `clippedSpeechBoundaries`；若存在剪口截断人声告警，直接基于最新 `revision` 微调对应切片入出点（放宽 `120ms ~ 180ms` 气口），免除额外往返轮次 |
| `202`（熔断待确认） | 单批次剪除总时长超过原片有效时长的 `40%` | 事务挂起并交由 Neatcut 桌面端向用户展示差异确认面板；Agent 停止自动重试并等待用户确认指令 |
| `409`（乐观锁版本冲突） | 用户在 Neatcut 界面执行了手动编辑，导致 `expectedRevision` 过期 | 立即调用 `project_get_state` 重新拉取最新工程快照与最新 `revision`，禁止基于旧快照强行覆盖用户手工修改 |
| `403`（硬件或安全红线拦截） | 请求尝试开启 `avatarMode: "real_camera"`、越权写出 `<project>/exports/` 外部路径或触发用户 `⌘⇧Esc` 紧急接管 | 立即终止违规参数调用；涉及出镜设置时仅允许使用 `virtual_2d`、`waveform_badge` 或 `hidden` |
| `skippedLockedItems` | 批量操作命中用户在界面手动加锁（`lockedByHuman == true`）的片段、字幕或镜头段 | 保持人工锁定项原状不动，仅对未锁定条目完成修改并在回复中如实列出跳过项 ID |

---

## 6. 工程级品牌与脚本模板（`.neatcut/`）

在业务代码仓库根目录创建 `.neatcut/` 文件夹并放入以下两份配置文件，可使团队每次发版录制均自动沿用统一的画布包装规范与产品事实边界：

```bash
mkdir -p .neatcut
cp templates/BRANDKIT.example.md .neatcut/BRANDKIT.md
cp templates/DEMO.example.md .neatcut/DEMO.md
```

- **`.neatcut/BRANDKIT.md`**（参考 [`templates/BRANDKIT.example.md`](./templates/BRANDKIT.example.md)）：定义产品名称、画布背景色预设、窗口圆角与阴影参数、`SIL OFL 1.1` 可商用画布字体组合（`Instrument Serif` / `Geist` / `JetBrains Mono` / `Source Han Sans SC`）、默认虚拟形象与离线语音速率，以及解说词允许引用的已验证产品事实清单与必打码敏感规则。
- **`.neatcut/DEMO.md`**（参考 [`templates/DEMO.example.md`](./templates/DEMO.example.md)）：记录单次演示视频的目标时长、导出规格、`Keep / Replace` 镜头节奏蓝图与分章节导引配音台词。

---

## 7. 安全、隐私与商用合规机制

1. **物理摄像头硬件零唤醒与原始轨封印**：MCP 与自动化会话在协议层硬性拒绝 `real_camera` 模式（返回 `403`），非真人出镜模式全程零物理摄像头设备实例化（摄像头硬件指示灯保持熄灭）。当本地工程从真人出镜切换至虚拟形象时，原真人视频轨立即标记为 `sealedHidden`，在 `media_inspect`、缩略图抽帧与导出管线中彻底屏蔽。
2. **缩放前源空间确定性打码**：所有 `SourceRedactionRegion` 遮罩均在摄像机推进缩放之前烘焙于未缩放源画面 `[0, 1]` 归一化坐标系；无论后续镜头如何放大平移，预览、MCP 抽帧审阅与最终导出均共用同一 Metal `TimelineCompositor` 确保遮罩无偏移、无泄露。
3. **隐身提词器与系统内录防串音**：录制期间悬浮提词面板强制启用 `sharingType = .none` 与 `canBecomeKey = false`，既不出现在录屏画面中也不抢占被演示窗口的键盘焦点；系统音频内录强制启用 `excludesCurrentProcessAudio = true`，将 Neatcut 播放的同步导引配音与录制落盘的系统音轨物理隔离。
4. **人工 `< 50ms` 紧急接管（`⌘⇧Esc`）**：任何由 Agent 驱动的录制会话均在被录窗口外围显示不可被采集的红色提示边框；用户按下全局快捷键 `⌘⇧Esc` 可在 `50ms` 内立即吊销自动化会话控制权，同时完整保留已落盘的 `fMP4` 录制分片。
5. **本机回环鉴权与商用字体合规**：HTTP 接口仅绑定 `127.0.0.1` 回环网卡，校验单用户 `0600` Bearer 令牌并拦截网页跨站请求，导出文件严格限制在 `<project>/exports/` 目录内；画布渲染文字统一限定使用 `SIL OFL 1.1` 可商用授权字体。

---

## 8. 常见问题排查

| 现象 | 排查与解决步骤 |
| :--- | :--- |
| AI 客户端提示找不到 `neatcut` MCP 工具 | 1. 执行 `/Applications/Neatcut.app/Contents/MacOS/Neatcut agent status` 检查目标客户端状态是否为 `connected`；<br>2. 确认 Neatcut 桌面客户端处于运行状态且已在 `设置 (⌘,)` 中开启外部 Agent 连接开关；<br>3. 重启目标 AI 客户端以重新加载 MCP 进程。 |
| 调用工具返回 `401 Unauthorized` | 检查当前用户目录下 `~/Library/Application Support/Neatcut/mcp.token` 是否存在且权限为 `0600`；重新执行 `Neatcut agent connect --all` 刷新启动桥脚本。 |
| `export_job` 提示导出路径被拒绝（`403`） | MCP 导出沙箱仅允许写入当前工程包或工程目录下的 `exports/` 子目录，移除指向桌面或任意系统目录的越界路径参数即可正常导出。 |
| 技能更新后客户端仍按旧提示词执行 | 重新执行 `/Applications/Neatcut.app/Contents/MacOS/Neatcut agent connect --all` 或 `cp -R skills/neatcut-* <客户端技能目录>/` 覆盖旧版 `SKILL.md`，随后开启新会话。 |

---

## 9. 开源许可

本仓库全部技能规范、插件清单与模板文件均基于 [MIT License](./LICENSE) 开源发布。
