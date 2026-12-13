# 把这个文件直接发给你的 AI，一键全新部署 / 无损升级「发条桌面版 v2.3.0」

> **给同事看的 10 秒用法（新装 / 旧版换新通用）**：
> 1. 收到 **`发条桌面版-2.3.0-团队绿色版.zip`**（或从公开下载页 https://github.com/wyu41790-png/fatiao-desktop-releases/releases/latest 下载最新绿色包）后，解压到一个固定目录（或直接把压缩包和下面那段提示词一起发给你的 AI 助手）。
> 2. 如果你电脑上**装过旧版发条**，**放心！所有已登录的平台账号、作品库、推流数据都存在独立的 `%APPDATA%\fatiao-desktop\fatiao-data\` 目录里，删掉旧版程序文件夹换新版 100% 无损继承，不用重新扫码！**
> 3. 把当前这个文件（或解压后的文件夹路径）发给你的 AI（**Antigravity / Claude Code / Codex / Cursor** 任一客户端），粘贴提示词即可一键完成 **旧版清理 + 新版部署 + MCP 更新 + 技能更新 + 握手自检**。
> （也可以直接双击 `发条桌面版.exe` → 左侧「AI 接入」里点一键配置按钮。）

---

## 一、v2.3.0 核心亮点（相比早期版本）

- **逐步回读校验 + 整页复核 + 单步重试（v2.3.0 新增）**：七大平台每一步填完都会实时回读页面并展示步骤状态（`✓` / `≠` / `–` / `✕`），整页填完还会自动复核一遍，防止后一步冲掉前一步；遇到某一步异常可直接点「重试这一步」（或让 AI 调 `fatiao_run_action(action: "retry_step", stepId)`）原地重做，不用重新传视频。
- **抖音 / 微信视频号高频补项 + 真人化操作节奏（v2.3.0 新增）**：新增抖音「保存权限（允许 / 不允许 / 保持默认）」与「视频章节：智能生成（≥15秒）」、微信视频号默认「位置：不显示位置」；相邻交互自动加入 0.5–1 秒真人节奏停顿与微抖动点击，插话题前自动把光标移到文末防乱序。
- **跨平台公共定时范围 + 兼容导入 `pub-conf.json`（v2.3.0 新增）**：「发布中心」自动计算已选定时平台的公共可定时时间交集并实时提示超界平台；兼容直接导入开源工具「马上发」的 `pub-conf.json`。
- **软件内置自动检查更新**：启动后自动静默检查公开下载页（https://github.com/wyu41790-png/fatiao-desktop-releases/releases/latest ）最新版本（自动兼容 Windows 系统代理，离线不报错），发现新版时在左下角弹出升级提示，支持一键下载 `.zip` 并复制 AI 无损升级提示词；「偏好设置」随时可手动点「立即检查更新」。

- **小红书「图文套图」双入口模式（v2.2.0 新增，实机 0 告警跑通）**：
  - 既支持点「新建发布 → 小红书图文套图」建**免视频独立图文项目**（批量添图/拖拽 1–18 张、调序与一键设封面、右侧实时手机轮播预览），也支持在任意视频项目的「分平台适配 → 小红书」里一键切 **`视频笔记` | `图文套图`**；
  - 自动批量注入多图、关掉引导气泡、填标题（≤20字）/正文/真实 `#话题` 词条、勾选 `笔记含AI合成内容` 与定时发布，停在发布键前终审。
- **七大平台全链路跑通**：哔哩哔哩、抖音、小红书（视频 + 图文）、微信视频号、快手、**微信公众号**（2026 新版独立 Markdown 纯图文排版 + 4 套内联主题 + 正文配图直传微信图床 + 16:9 封面 + 创作来源 AI 声明）、**YouTube Studio**（默认公开、原生 `Upload file` 缩略图上传、AI use 声明、标签芯片与地区日期精准定时）。
- **「发布中心」直接点卡片选平台**：不用再退回「内容创作」一个个勾启用，在发布中心直接点击平台卡片就会亮起选中/取消，顶部支持「全选 / 仅已登录 / 清空」。
- **静默秒检登录态**：点击「检测」不再重开或弹窗抢焦浏览器，微信视频号接入官方同源鉴权接口秒级识别昵称与在线态。
- **多平台推流数据复盘闭环（12 个 MCP 工具）**：一键同步 7 平台播放/赞/评/藏/转与完播率等指标，自动跨平台同集归组并反哺下期选题。

---

## 二、给 AI 执行的一键部署 / 旧版无损替换指令（AI 请严格按步骤执行）

当你（AI 助手）收到用户发来的压缩包、解压目录或本文件时，请自动完成全新部署或旧版无损升级（**全程无需安装 Node.js**，`发条桌面版.exe` 通过 `ELECTRON_RUN_AS_NODE=1` 内置零依赖运行 MCP）：

### 第 1 步：确认用户数据安全红线（绝对不能删！）
- 用户的登录会话、作品库与历史推流数据全部保存在 `%APPDATA%\fatiao-desktop\fatiao-data\`。
- **严禁删除或清空 `%APPDATA%\fatiao-desktop\fatiao-data\` 目录！** 只要保留该目录，卸载/删除旧版程序文件夹后所有已登录账号与历史数据 100% 无损继承。

### 第 2 步：自动排查并优雅停止旧版进程（仅升级用户）
1. 先读取以下位置，定位是否已有旧版发条路径（记为 `<OLD_DIR>`）：
   - `%APPDATA%\fatiao-desktop\fatiao-data\app-locator.json` 与 `ai-bridge.json` 中的 `exePath`；
   - 当前 AI 客户端已有的 MCP 配置文件中 `fatiao-desktop` 指向的旧 `command` 路径：
     - Antigravity：`~/.gemini/config/mcp_config.json`（及 `~/.gemini/antigravity/mcp_config.json` 若存在）
     - Claude Code：`~/.claude.json`
     - Cursor：`~/.cursor/mcp.json`
     - Codex CLI：`~/.codex/config.toml`
2. 若检测到正在运行的旧版 `发条桌面版.exe` 进程（含旧版 MCP 子进程），按精确 PID 优雅结束这些 `发条桌面版.exe` 进程（**注意不要误杀用户自己的普通 Edge/Chrome 浏览器**）。

### 第 3 步：部署新版 v2.3.0 程序目录并确认旧版卸载
1. **如果用户发来的是 `.zip` 压缩包**：
   - 将压缩包完整解压到一个固定且不含临时路径的目录 `<FATIAO_DIR>`（例如 `D:\发条桌面版\`，或若 `<OLD_DIR>` 存在且用户希望原地替换，也可先清空旧版程序目录或解压到同级新目录 `D:\发条桌面版-v2.3.0\`）。
2. **如果用户已经自行解压**：
   - 根据本文件（`把这文件发给AI就能一键配好.md`）所在目录自动推导 `<FATIAO_DIR>`（若本文件位于 `resources\ai\` 内则向上两级）。
3. 核验以下 3 个新版文件全部存在：
   - `EXE = <FATIAO_DIR>\发条桌面版.exe`
   - `MCP = <FATIAO_DIR>\resources\ai\fatiao-mcp.cjs`
   - `SKILL = <FATIAO_DIR>\resources\ai\SKILL.md`
4. **卸载/清理旧版程序目录**：
   - 若 `<OLD_DIR>` 存在、与 `<FATIAO_DIR>` 不同、且经核验 `<OLD_DIR>\发条桌面版.exe` 确实是旧版程序目录（不包含用户个人视频/文档），在用户授权或明确要求“把旧版本卸载换成新版本”的前提下，彻底删除旧版程序目录 `<OLD_DIR>`（如桌面/开始菜单有指向旧版 `发条桌面版.exe` 的快捷方式，也顺手更新指向新版 `<EXE>`）。
   - **再次确认绝对不动 `%APPDATA%\fatiao-desktop\fatiao-data\`！**

### 第 4 步：更新当前 AI 客户端的 MCP 配置（写入前务必做 `.bak` 备份）
将 `fatiao-desktop` 指向新版 `<EXE>` 与 `<MCP>`（JSON 中反斜杠正确转义，保留其他已配置的 `mcpServers`）：

- **Antigravity**：`~/.gemini/config/mcp_config.json`（若同时存在 `~/.gemini/antigravity/mcp_config.json` 且内含 `fatiao-desktop` 则一并更新）：
  ```json
  {
    "mcpServers": {
      "fatiao-desktop": {
        "command": "<EXE>",
        "args": ["<MCP>"],
        "env": {
          "ELECTRON_RUN_AS_NODE": "1"
        }
      }
    }
  }
  ```
- **Claude Code**：`~/.claude.json`（顶层 `mcpServers.fatiao-desktop`，同上，可带 `"type": "stdio"`）。
- **Cursor**：`~/.cursor/mcp.json`（`mcpServers.fatiao-desktop`，同上）。
- **Codex CLI**：`~/.codex/config.toml`（新增或覆盖更新）：
  ```toml
  [mcp_servers.fatiao-desktop]
  command = '<EXE>'
  args = ['<MCP>']

  [mcp_servers.fatiao-desktop.env]
  ELECTRON_RUN_AS_NODE = '1'
  ```

### 第 5 步：安装 / 覆盖升级团队技能 `fatiao-publish`
将新版 `<SKILL>` 复制覆盖到对应客户端技能目录（目录不存在则自动创建）：
- Antigravity：`~/.gemini/config/skills/fatiao-publish/SKILL.md` 和 `~/.agents/skills/fatiao-publish/SKILL.md`
- Claude Code：`~/.claude/skills/fatiao-publish/SKILL.md`
- Codex：`~/.codex/skills/fatiao-publish/SKILL.md` 和 `~/.agents/skills/fatiao-publish/SKILL.md`
- Cursor：`~/.cursor/skills/fatiao-publish/SKILL.md`

### 第 6 步：运行零依赖 MCP 握手自检并汇报结果
1. 以环境变量 `ELECTRON_RUN_AS_NODE=1` 启动 `<EXE> <MCP>`，通过 stdio 发送标准 JSON-RPC `initialize` 与 `tools/list`，核验：
   - `serverInfo.name === "fatiao-desktop"`
   - `serverInfo.version === "2.3.0"`
   - 工具总数 === **12** 个 `fatiao_*` 工具
   - `stderr` 为空
2. 向用户汇报：
   - 新版安装路径、旧版是否已清理、用户账号/项目数据是否完整保留；
   - 提醒用户 **重启或新开一个 AI 对话** 让新版 MCP 生效，然后双击新版 `发条桌面版.exe` 即可直接开用（新用户去「账号登录」扫码登录各平台；老用户原有登录态自动继承，点「检测」即可静默核验）。

---

## 三、接通后常用话术（直接发给 AI 即可）

### 场景 1：多平台一键制作发布包并自动填入（停在发布键前留你确认）
> 帮我给 `D:\视频\xxx.mp4`（封面都在同目录）做一份发条发布包（覆盖 B站/抖音/小红书/视频号/快手/微信公众号/YouTube）：
> - 主题/卖点：……
> - 是否 AI 生成：是 / 否（真人实拍选“否”）
> - 定时时间：明天 18:30
> 先把各平台的标题、简介、标签和分区列出来让我过一遍，我满意后再调用发条填好。

### 场景 2：只发个别平台 / 横竖屏分开投递 / 同平台多条批量排期
- **单发某一个平台**：
  > 这个视频只发 **微信视频号**，定时到周三 18:30，不勾 AI 声明，填好后留窗给我点发布。
- **同平台连续多条排期**：
  > `D:\项目目录\` 里有 C02、C03、C05、C08 四条视频，只发微信视频号，按周三到周六依次定时填好，同时保留 4 个 `[待发布]` 标签页让我挨个核对发表。

### 场景 3：单独发一篇微信公众号纯图文排版推文（免视频）
> 帮我把 `D:\文章\xxx.md`（配图在同目录）用发条的**「科研学术蓝」**公众号主题排成纯图文推文，作者填「你的署名」，16:9 封面用 `cover.jpg`，填好进微信公众号编辑器留给我终审发表。

### 场景 4：发一组小红书图文套图笔记（1–18 张，免视频）
> 帮我把 `D:\卡片\` 目录里的 6 张 3:4 科普卡片按顺序做成发条**小红书图文套图**发布包（`projectKind: "rednote_images"`，首图做封面），写 20 字内吸睛标题、分段正文和 5 个精准话题，定时到明天 18:30，填好停在发布前留给我确认。

### 场景 5：发布后同步推流数据做复盘
> 帮我同步发条里所有已登录平台最新的推流数据，横向对比最近几期视频的播放、互动率、转发率和完播率，给出下期选题、标题、封面和排期优化建议，并导出 Markdown 复盘报告。

---

## 四、AI 执行发条 MCP 的 12 个工具与 6 条安全铁律

| 工具名 | 作用 |
|---|---|
| `fatiao_get_schema` | 获取最新 `fatiao-pack.json` 规范、7 平台字数上限、B站 30 分区/6 声明及 4 套公众号排版主题 |
| `fatiao_check_accounts` | 静默查看 7 大平台当前登录状态（也支持唤起某平台扫码窗） |
| `fatiao_validate_pack` | 预检发布包（校验文件、`ffprobe` 分辨率比例/时长、字数、分区与定时规则） |
| `fatiao_import_pack` | 导入 `fatiao-pack.json` 到发条界面，返回 `projectId` |
| `fatiao_start_publish` | 启动自动上传填表（支持 `platforms` 单发或全发；**默认强制 `manualFinalSubmit: true`** 停在发布键前） |
| `fatiao_get_run_status` | 轮询任务进度、逐步回读结果（`steps` / `stepsNeedingAttention`）、告警和现场截图路径；遇 `waitingHuman` 立即提醒用户扫码 |
| `fatiao_focus_platform` | 将指定平台浏览器窗口置顶到前台 |
| `fatiao_run_action` | 人工接管后发送 `resume` / `cancel`，或发送 `retry_step` + `stepId` 在原窗口单步重做某一步 |
| `fatiao_list_projects` | 查看发条作品库已有项目 |
| `fatiao_sync_analytics` | 只读同步全部或指定已登录平台推流数据并记录时间序列快照 |
| `fatiao_get_analytics` | 获取跨平台汇总、同集多平台横评、互动/转发基准与自动诊断洞察 |
| `fatiao_export_analytics` | 导出 `多平台传播复盘报告.md` + `多平台推流明细.csv` + `analytics-snapshot.json` |

### 6 条实战红线
1. **默认永远停在最终发布键前（`manualFinalSubmit: true`）**：绝不代点最终发布，填完自动置顶留窗供作者核对。
2. **先确认目标账号**：正式发官号前提醒用户核对已登录账号，防误传个人号。
3. **区分真人实拍与 AI 生成**：真人出镜必须设 `aiLabel: false`（B站 `内容无需标注`）；AI 生成内容才设 `aiLabel: true`。
4. **B站分区严格按官网 30 分区**：先读 `fatiao_get_schema`，禁止自编分区名。
5. **各平台硬规则**：小红书标题 ≤20 字；视频号短标题 6–16 字、宽高比 `1:3 ~ 3:1`；快手自动匹配横屏 4:3 / 竖屏 3:4；公众号支持免视频纯图文内联排版与图床直传；YouTube 默认公开，超过 1.9MB 封面自动压至 2MB 内高清 JPG（新频道上传自定义封面需先在 YouTube Studio 完成手机号验证）。
6. **若返回任何告警**：必须高亮展示给用户，在点击最终发布前人工核对。
