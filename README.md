# AI Workflow Notes

收录视频里实测跑通的开源自动化配置、系统权限路径与工作流实操笔记。

| 编号 | 笔记 | 适用环境 |
|---|---|---|
| 01 | [Mac 辅助功能树 + CUA 自动填表配置笔记（开源实操版）](./01-mac-cua-autofill.md) | macOS 13+ · CUA · Claude Code |

---

## 01. Mac 辅助功能树 + CUA 自动填表配置笔记（开源实操版）

> 对应短视频《不猜坐标，让 AI 读 Mac 底层“地图”后台帮填网申》。独立归档版见 [01-mac-cua-autofill.md](./01-mac-cua-autofill.md)。
> **合规与使用边界说明**：仅调用 macOS 系统自带的合法辅助功能接口（Accessibility API），将本人已整理好的简历信息填入重复的招聘网申表单；**最后一步「提交申请」强制停下，由本人核对后手动点击**，严禁批量群投或绕过风控。

### 一、为什么不让 AI「看截图猜坐标」？

传统「截图 → 猜像素坐标 `(x, y)` → 抢鼠标点击」在网申填表里有两个硬伤：
1. **网页一滚就点歪**：页面滚动或弹出提示条后，原像素坐标直接失效。
2. **抢占前台与鼠标**：运行期间电脑无法做别的事。

**Mac 辅助功能树（Accessibility Tree）**：
- macOS 原生为 VoiceOver（盲人读屏）提供结构化底层接口（AX API）。
- 浏览器页面在系统里对应一棵语义树：`Chrome 窗口 (AXWindow) → 表单区 (AXWebArea) → 姓名输入框 (AXTextField) / 学校下拉框 (AXPopUpButton) / 上传简历 (AXButton)`。
- 开源工具 **CUA** 直接按元素语义定位字段，在后台窗口逐格填入，不抢前台、不动真鼠标，填完在「提交」前停住等待人工核对。

### 二、Mac 辅助功能权限开启路径

1. 打开 **系统设置（System Settings）** → **隐私与安全性（Privacy & Security）**。
2. 进入 **辅助功能（Accessibility）**，点击左下角 `+` 添加终端 App（Terminal / iTerm2 / VS Code 等）或已安装的 `CuaDriver.app`，打开开关。
3. 如需视觉校验（可选），在同一页面进入 **屏幕录制与系统录音（Screen & System Audio Recording）** 勾选对应终端/驱动并重启生效。

> macOS 更新或应用重签后如权限失效，在列表中移除旧条目重新添加即可。

### 三、CUA + Claude Code 接入配置

- **基础环境**：macOS 13+（推荐 Apple Silicon）、Node.js 18+、Python 3.10+、[Claude Code](https://docs.anthropic.com/en/docs/claude-code)、本机 CUA Driver（以官方开源仓库最新版本为准）。
- **注册 MCP**：在 `~/.claude.json` 或项目级 `.mcp.json` 中加入：

```json
{
  "mcpServers": {
    "cua-driver": {
      "command": "cua-driver",
      "args": ["mcp"]
    }
  }
}
```

重启 Claude Code，运行 `/mcp` 确认 `cua-driver` 已连接。

- **三条安全约定（建议写入项目 `CLAUDE.md`）**：
  1. **只读授权简历资料**：提前准备标准 Markdown 简历，只从中提取事实，不编造经历。
  2. **后台单窗口、慢节奏输入**：优先走系统级辅助功能树逐格填入，不抢前台窗口。
  3. **最终提交必须人工把关**：填完后停在最终 `提交 / Submit` 按钮前汇报核对清单，严禁代点提交。

### 四、实测模型与稳定环境（每周限量，满额即停）

> **当前名额状态**：**本周开放中（每周控量 10–20 人）**

多轮读取辅助功能树填表，对模型环境的核心要求是：**真 Claude（不降智）** + **Prompt Cache（提示词缓存）稳定**（否则长上下文反复重算会让 token 费用成倍上升）。

我长期实测稳定跑通的方案是 **Photonmark 自营线路 Claude**：

- **推荐注册链接**：<https://codex.photonmark.com/r/uS2hlm0jF_1d>
- **推荐码（选填）**：`uS2hlm0jF_1d`（手机跳转未自动带入时可在注册页手动填入）

**实测核心特点（按公开规则与状态页口径）**：
1. **自营线路真 Claude + 高缓存命中**：12 月 1 日晚本机实测 Opus 5.5 17 项任务全过，缓存命中率 **95.4%**（官方状态页自营线路近 7 天平均 **97.1%**），适合 Claude Code 高上下文复用任务。
2. **国内支付门槛低、基本无额外损耗**：支持**支付宝 / 微信（PayPlus）**，**1 美元起充**；渠道 2% 手续费由平台额外赠送 2% 余额基本抵消。
3. **关于「1 美元续期」**：账户余额按规则续期时需充 1 美元——这 **1 美元全额进入账户余额、正常消费，不是手续费**；背靠**新西兰正规公司**运营，有成熟法律约束。
4. **附加权益**：首单单次充值满 **$20** 赠 1 个月独享 IP VPN；后台支持下载**英文 PDF 收据**。

**Claude Code 环境变量接入示例（切勿将真实 Key 提交到公开仓库）**：

```bash
export ANTHROPIC_BASE_URL="https://你的Photonmark控制台地址"
export ANTHROPIC_API_KEY="sk-your-key-here"
claude
```

### 五、常见问题（FAQ）

- **会帮我自动点「提交」吗？** 不会。AI 负责重复填表，人负责核对并点击最终提交。
- **遇到图形验证码或滑块怎么办？** 立刻停下由本人手动完成，不要尝试任何绕过脚本。
- **Windows 可以用吗？** Windows 对应 UI Automation（UIA）接口，底层思路相通，权限路径与驱动配置不同。
