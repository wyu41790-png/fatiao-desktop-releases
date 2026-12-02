# 把这个文件直接发给你的 AI，一键全新部署 / 无损升级「发条桌面版 v2.2.1」

> **给同事看的 10 秒用法（新装 / 旧版换新通用）**：
> 1. 从公开下载页（https://github.com/wyu41790-png/fatiao-desktop-releases/releases/latest ）下载最新 **`发条桌面版-x.y.z-团队绿色版.zip`** 后，解压到一个固定目录（或直接把压缩包和下面那段提示词一起发给你的 AI 助手）。
> 2. 如果你电脑上**装过旧版发条**，**放心！所有已登录的平台账号、作品库、推流数据都存在独立的 `%APPDATA%\fatiao-desktop\fatiao-data\` 目录里，删掉旧版程序文件夹换新版 100% 无损继承，不用重新扫码！**
> 3. 把当前这个文件（或解压后的文件夹路径）发给你的 AI（**Antigravity / Claude Code / Codex / Cursor** 任一客户端），粘贴提示词即可一键完成 **旧版清理 + 新版部署 + MCP 更新 + 技能更新 + 握手自检**。
> （也可以直接双击 `发条桌面版.exe` → 左侧「AI 接入」里点一键配置按钮。）

---

## 一、核心亮点

- **内置自动检查更新（v2.2.1 新增）**：启动后自动检查 GitHub 公开 Releases，发现新版在左下角提示，一键直达下载并可复制 AI 升级提示词；「偏好设置」里支持随时手动检查更新或开关自动检查。
- **小红书「图文套图」双入口模式**：既支持建**免视频独立图文项目**（1–18 张批量拖拽排序、设封面、实时手机轮播预览），也支持在视频项目的「分平台适配 → 小红书」里一键切 **`视频笔记` | `图文套图`**。
- **七大平台全链路跑通**：哔哩哔哩、抖音、小红书（视频 + 图文）、微信视频号、快手、**微信公众号**（独立 Markdown 纯图文排版 + 4 套内联主题 + 正文配图直传微信图床 + 16:9 封面 + AI 声明）、**YouTube Studio**（默认公开、自定义缩略图、AI 声明、标签芯片与多地区日期定时）。
- **「发布中心」直接点卡片选平台**：点击平台卡片直接亮起选中/取消，顶部支持「全选 / 仅已登录 / 清空」。
- **静默秒检登录态 & 多平台推流数据复盘闭环（12 个 MCP 工具）**。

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

### 第 3 步：部署新版程序目录并确认旧版卸载
1. **如果用户发来的是 `.zip` 压缩包**：将压缩包完整解压到一个固定目录 `<FATIAO_DIR>`（例如 `D:\发条桌面版\`）。
2. **如果用户已经自行解压**：根据本文件所在目录自动推导 `<FATIAO_DIR>`（若位于 `resources\ai\` 内则向上两级）。
3. 核验以下 3 个新版文件全部存在：
   - `EXE = <FATIAO_DIR>\发条桌面版.exe`
   - `MCP = <FATIAO_DIR>\resources\ai\fatiao-mcp.cjs`
   - `SKILL = <FATIAO_DIR>\resources\ai\SKILL.md`
4. **卸载/清理旧版程序目录**：若 `<OLD_DIR>` 存在、与 `<FATIAO_DIR>` 不同且确认为旧版发条程序目录，在用户要求清理旧版时删除 `<OLD_DIR>`（绝对不动 `%APPDATA%\fatiao-desktop\fatiao-data\`！）。

### 第 4 步：更新当前 AI 客户端的 MCP 配置（写入前务必做 `.bak` 备份）
将 `fatiao-desktop` 指向新版 `<EXE>` 与 `<MCP>`（JSON 中反斜杠正确转义，保留其他已配置的 `mcpServers`）：

- **Antigravity / Claude Code / Cursor**：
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
- **Codex CLI**（`~/.codex/config.toml`）：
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
1. 以环境变量 `ELECTRON_RUN_AS_NODE=1` 启动 `<EXE> <MCP>`，通过 stdio 发送 JSON-RPC `initialize` 与 `tools/list`，核验：
   - `serverInfo.name === "fatiao-desktop"`
   - 工具总数 === **12** 个 `fatiao_*` 工具
   - `stderr` 为空
2. 汇报新版路径与数据保留状态，提醒用户重启或新开一个 AI 对话即可生效。

---

## 三、接通后常用话术示例

- **多平台一键发视频**：`帮我给 D:\视频\xxx.mp4 做一份七平台发条发布包，定时到明天 18:30，先给我过目再调用发条填好。`
- **小红书图文套图（1–18 张免视频）**：`帮我把 D:\卡片\ 里的 6 张图做成发条小红书图文套图发布包（projectKind: "rednote_images"），定时到明天 18:30，填好停在发布前给我确认。`
- **公众号纯图文排版（免视频）**：`帮我把 D:\文章\xxx.md 用发条「科研学术蓝」主题排成公众号纯图文推文，作者填「你的署名」，填好进公众号草稿箱留我终审。`
- **推流数据复盘**：`帮我同步发条里所有已登录平台最新的推流数据，横向对比最近几期传播效果并导出 Markdown 复盘报告。`
