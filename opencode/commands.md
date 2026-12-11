# OpenCode 2.x 常用命令速查

> 适用 OpenCode v2.x（本机验证版本 v2.5.1）。所有命令均可通过 `opencode <command> --help` 查看完整参数。

## 一、基础操作

### 启动与运行

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode` | 启动交互式 TUI 会话 | `opencode` |
| `opencode <dir>` | 在指定目录启动 | `opencode ~/my-project` |
| `opencode mini` | 启动最小交互界面（非全屏 TUI） | `opencode mini` |
| `opencode run "消息"` | 单次非交互式执行 | `opencode run "解释这段代码"` |
| `opencode run -c "消息"` | 继续最近会话并执行 | `opencode run -c "继续上次的任务"` |
| `opencode -c` | 在 TUI 中继续最近会话 | `opencode -c` |
| `opencode -s SESSION_ID` | 恢复或创建指定会话 | `opencode -s ses_4f2a1c` |
| `opencode -p "提示"` | 带初始提示启动 | `opencode -p "你是安全专家"` |
| `opencode --standalone` | 使用私有服务运行（隔离共享后台服务） | `opencode --standalone` |
| `opencode --server <url>` | 连接到指定服务 | `opencode --server http://localhost:4096` |

### 全局选项

| 选项 | 说明 | 示例 |
|---|---|---|
| `-c, --continue` | 继续最近会话 | `opencode -c` |
| `-s, --session <id>` | 指定会话 ID（不存在则创建） | `opencode -s ses_abc123` |
| `-p, --prompt <text>` | 初始提示词 | `opencode -p "review this repo"` |
| `--auto` | 自动批准未被显式拒绝的权限 | `opencode --auto` |
| `--standalone` | 私有服务模式（CI 或隔离环境） | `opencode --standalone` |
| `--server <url>` | 使用指定服务而非后台服务 | `opencode --server http://host:4096` |
| `--log-level <level>` | 日志级别（all/trace/debug/info/warn/error/fatal/none） | `opencode --log-level debug` |
| `--print-logs` | 日志输出到 stderr | `opencode --print-logs` |
| `--completions <shell>` | 输出补全脚本（bash/zsh/fish/shell） | `opencode --completions bash` |
| `--wizard` | 以向导模式运行子命令 | `opencode upgrade --wizard` |
| `-h, --help` | 显示帮助 | `opencode --help` |
| `-v, --version` | 显示版本号 | `opencode -v` |

---

## 二、run 子命令

| 选项 | 说明 | 示例 |
|---|---|---|
| `-c, --continue` | 继续最近会话 | `opencode run -c "继续实现接口"` |
| `-s, --session <id>` | 继续指定会话 | `opencode run -s ses_4f2a1c "检查边界情况"` |
| `--fork` | 继续前先 Fork 会话 | `opencode run --fork -c "尝试另一种方案"` |
| `-w, --worktree [=name]` | 在新 Git worktree 中创建会话 | `opencode run -w "实现该功能"` |
| `-m, --model <provider/model#variant>` | 指定模型与推理变体 | `opencode run -m gateway/glm-5.3 "解释代码"` |
| `--agent <name>` | 指定 Agent | `opencode run --agent plan "设计迁移方案"` |
| `--format <default\|json>` | 输出格式（json 为逐行 NDJSON，适合脚本） | `opencode run --format json "列出 TODO"` |
| `-f, --file <path>` | 附带文件到消息（可重复） | `opencode run -f src/main.ts "审查这个文件"` |
| `--title <text>` | 设置会话标题 | `opencode run "debug" --title "Auth Fix"` |
| `--archived` | 创建即归档，避免出现在会话列表 | `opencode run --archived "CI 检查"` |
| `--thinking` | 显示思考块 | `opencode run --thinking "复杂问题"` |
| `--auto` | 自动批准未被显式拒绝的权限 | `opencode run --auto "修复失败测试"` |

### CI 示例

```bash
opencode run --standalone \
  --model anthropic/claude-sonnet-5-5 \
  "Review this repository for correctness and summarize any issues."
```

---

## 三、会话管理

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode session list` | 列出当前项目的顶层会话 | `opencode session list` |
| `opencode session list -n 20 --format json` | 限制数量并输出 JSON | `opencode session list -n 20 --format json` |
| `opencode session delete <ID>` | 删除会话及其子会话 | `opencode session delete ses_9c1b08` |
| `opencode session export [ID]` | 导出会话为 JSON | `opencode session export ses_4f2a1c > backup.json` |
| `opencode session export --sanitize` | 导出并脱敏敏感内容 | `opencode session export ses_4f2a1c --sanitize` |
| `opencode session import <file\|url>` | 从 JSON 文件或 URL 导入会话 | `opencode session import backup.json` |
| `opencode session import <file> --directory <dir>` | 导入到指定目录 | `opencode session import backup.json --directory ~/code/proj` |
| `opencode reload` | 重新加载配置（无需重启服务） | `opencode reload` |

### 统计

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode stats` | 查看可分享的用量统计 | `opencode stats` |
| `opencode stats --days 7` | 最近 7 天 | `opencode stats --days 7` |
| `opencode stats --models` | 模型用量 | `opencode stats --models` |
| `opencode stats --cost` | 费用与 Token 明细 | `opencode stats --cost` |
| `opencode stats --project .` | 仅当前项目 | `opencode stats --project .` |
| `opencode stats --json` | JSON 输出 | `opencode stats --json` |

---

## 四、Provider 与模型

### 认证与模型列表

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode auth list` | 列出集成与凭据 | `opencode auth list` |
| `opencode auth list --format json` | JSON 输出 | `opencode auth list --format json` |
| `opencode auth login [provider]` | 登录/连接 Provider | `opencode auth login anthropic` |
| `opencode auth login <provider> --method key` | 指定认证方式 | `opencode auth login anthropic --method key` |
| `opencode auth logout <provider> [account]` | 登出账号 | `opencode auth logout anthropic work` |
| `opencode auth switch <provider> <account>` | 切换活跃账号 | `opencode auth switch anthropic work` |
| `opencode auth export <provider>` | 导出凭据（含密钥，谨慎使用） | `opencode auth export anthropic > creds.json` |
| `opencode auth import <file>` | 导入凭据 | `opencode auth import creds.json` |
| `opencode models` | 列出所有可用模型 | `opencode models` |

> 交互式连接也可在 TUI 中执行 `/connect`，然后执行 `/models` 选择模型。

### Provider 配置示例（V2）

`~/.config/opencode/opencode.jsonc`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "gateway": {
      "name": "AI Gateway",
      "package": "@opencode/ai/providers/openai-compatible",
      "env": ["GATEWAY_API_KEY"],
      "settings": {
        "baseURL": "https://gateway.example.com/v1",
        "apiKey": "{env:GATEWAY_API_KEY}"
      },
      "models": {
        "glm-5.3": { "name": "GLM 5.3" },
        "deepseek-v4.1-flash": { "name": "DeepSeek V4.1 Flash" }
      }
    }
  }
}
```

V2 字段要点：

| 字段 | 作用 |
|---|---|
| `providers` | Provider 映射，键为模型引用前缀（如 `gateway/glm-5.3`） |
| `package` | 运行时包（如 `@opencode/ai/providers/anthropic`） |
| `settings` | 传给运行时的配置（`baseURL`、`apiKey`、超时等） |
| `env` | 按顺序解析凭据的环境变量名 |
| `models` | 新增或覆盖模型，键为 OpenCode 模型 ID |
| `headers` / `body` | 为请求追加 HTTP 头和 JSON 字段 |

> 凭据建议使用 `{env:VAR}` 或 `{file:path}` 占位，不要硬编码明文密钥。

---

## 五、MCP 服务器

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode mcp list` | 列出 MCP 服务器及状态 | `opencode mcp list` |
| `opencode mcp add <name> --url <url>` | 添加远程服务器 | `opencode mcp add context7 --url https://mcp.context7.com/mcp` |
| `opencode mcp add <name> -- <cmd...>` | 添加本地服务器 | `opencode mcp add everything -- npx -y @modelcontextprotocol/server-everything` |
| `opencode mcp add <name> --env K=V -- <cmd...>` | 本地服务器 + 环境变量 | `opencode mcp add srv --env LOG_LEVEL=debug -- npx srv` |
| `opencode mcp add <name> --url <url> --header K=V` | 远程服务器 + HTTP 头 | `opencode mcp add api --url https://api.example.com --header CONTEXT7_API_KEY=secret` |
| `opencode mcp auth <name>` | OAuth 认证 | `opencode mcp auth sentry` |
| `opencode mcp logout <name>` | 移除 OAuth 凭据 | `opencode mcp logout sentry` |

> `mcp add` 默认写入项目配置，加 `--global` 写入全局配置。
> 交互式认证也可在 TUI 中打开 `/mcps` 选择服务器登录。

配置示例：

```jsonc
{
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": ["bunx", "@playwright/mcp"]
      }
    }
  }
}
```

---

## 六、插件

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode plugin list` | 列出插件 | `opencode plugin list` |
| `opencode plugin list --builtin` | 包含内置服务端插件 | `opencode plugin list --builtin` |
| `opencode plugin add <package>` | 安装并写入全局配置 | `opencode plugin add @example/opencode-tui` |
| `opencode plugin check` | 检查包插件更新 | `opencode plugin check` |
| `opencode plugin update` | 更新包插件 | `opencode plugin update` |
| `opencode plugin remove <package>` | 从全局配置移除插件 | `opencode plugin remove @example/opencode-tui` |

配置示例：

```jsonc
{
  "plugins": [
    "opencode-example-plugin",
    { "package": "./plugins/local", "options": { "enabled": true } }
  ]
}
```

> `-` 前缀可禁用内置插件，例如 `"plugins": ["-opencode.provider.openai-context-caps"]`。

---

## 七、Agent、Skill 与 Command

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode debug agents` | 列出所有 Agent（含内置） | `opencode debug agents` |

配置入口（`opencode.jsonc`）：

```jsonc
{
  "default_agent": "build",
  "agents": {
    "reviewer": {
      "description": "只审查、不修改文件",
      "mode": "subagent",
      "system": "关注正确性、安全性和缺失的测试。",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" }
      ]
    }
  },
  "skills": ["./team-skills"],
  "commands": {
    "review": {
      "description": "审查当前改动",
      "template": "Review $ARGUMENTS for bugs and missing tests.",
      "agent": "plan"
    }
  }
}
```

文件位置：

| 类型 | 全局 | 项目 |
|---|---|---|
| Agent | `~/.config/opencode/agents/*.md` | `.opencode/agents/*.md` |
| Command | `~/.config/opencode/commands/*.md` | `.opencode/commands/*.md` |
| Skill | `~/.config/opencode/skills/<name>/SKILL.md` | `.opencode/skills/<name>/SKILL.md` |

Command 模板支持 `$ARGUMENTS`、`$1`/`$2` 位置参数，以及 `` !`shell 命令` `` 插入命令输出。

---

## 八、服务、API 与远程访问

### 后台服务

| 命令 | 说明 |
|---|---|
| `opencode service start` | 启动后台服务 |
| `opencode service restart` | 重启后台服务 |
| `opencode service status` | 查看状态 |
| `opencode service stop` | 停止后台服务 |
| `opencode service get <key>` | 读取服务配置 |
| `opencode service set <key> <value>` | 设置服务配置 |
| `opencode service unset <key>` | 恢复默认值 |

示例：

```bash
opencode service set hostname 0.0.0.0
opencode service set cors https://app.example.com
opencode service set env OPENCODE_LOG_LEVEL DEBUG
```

> 修改配置后无需重启；仅在服务异常时使用 `opencode service restart`。

### API 与 Web 服务

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode serve` | 启动 V2 API 与 Web 服务 | `opencode serve` |
| `opencode serve --hostname 0.0.0.0 --port 4096` | 绑定地址与端口 | 同上 |
| `opencode serve --cors <origin>` | 追加允许的 CORS 来源 | `opencode serve --cors https://app.example.com` |
| `opencode pair` | 生成一次性配对链接（含二维码） | `opencode pair` |
| `opencode pair --url https://dev.example.com` | 使用外部地址生成链接 | `opencode pair --url https://dev.example.com` |
| `opencode pair --remote` | 通过 OpenTunnel 远程配对（会暴露服务） | `opencode pair --remote` |
| `opencode api <method> <path>` | 请求运行中的服务 | `opencode api GET /api/session` |
| `opencode api <operationID> --param k=v` | 按 OpenAPI 操作 ID 调用 | `opencode api session.list --param limit=10` |
| `opencode api <op> --data '{...}'` | 发送 JSON 请求体 | `opencode api session.create --data '{"title":"New"}'` |
| `opencode api <op> -H "k: v"` | 追加请求头 | `opencode api GET /api/session -H "accept: application/json"` |
| `opencode acp` | 启动 ACP（编辑器集成，stdin/stdout） | `opencode acp` |

### 远程机器

| 命令 | 说明 |
|---|---|
| `opencode machine add` | 添加机器并输出一次性加入串 |
| `opencode machine list` | 列出机器 |
| `opencode machine remove` | 移除机器 |
| `opencode machine update` | 更新机器 worker |

---

## 九、诊断与调试

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode debug agents` | 列出所有 Agent | `opencode debug agents` |
| `opencode debug config` | 列出配置来源及解析结果 | `opencode debug config` |
| `opencode debug paths` | 显示全局路径（数据/缓存/配置/状态等） | `opencode debug paths` |
| `opencode debug paths db` | 查看单个路径 | `opencode debug paths db` |
| `opencode debug heap-dump` | 导出运行中服务的堆快照 | `opencode debug heap-dump` |
| `opencode debug heap-dump --directory ./snapshots` | 指定快照目录 | `opencode debug heap-dump --directory ./snapshots` |

日志位置：`~/.local/share/opencode/log/opencode.log`（客户端 `role=cli`，服务端 `role=server`）。需要更详细日志时：

```bash
OPENCODE_LOG_LEVEL=debug opencode --standalone
```

---

## 十、升级与卸载

| 命令 | 说明 | 示例 |
|---|---|---|
| `opencode upgrade` | 升级到最新版本（别名 `update`） | `opencode upgrade` |
| `opencode upgrade <version>` | 升级到指定版本 | `opencode upgrade 2.0.21` |
| `opencode upgrade <version> --method <m>` | 指定安装方式（curl/npm/pnpm/bun/yarn/vp/brew/winget） | `opencode upgrade 2.0.21 --method bun` |
| `opencode uninstall` | 卸载（保留会话数据、配置和状态） | `opencode uninstall` |
| `opencode uninstall --dry-run` | 预览将删除的内容 | `opencode uninstall --dry-run` |
| `opencode uninstall -f` | 跳过确认 | `opencode uninstall -f` |

---

## 十一、TUI 常用 Slash 命令

> 在 TUI 中输入 `/` 打开命令列表，继续输入可过滤；`Ctrl+P` 打开命令面板。

| 命令 | 说明 |
|---|---|
| `/new` | 新建会话（`Ctrl+X` 然后 `N`） |
| `/sessions` | 打开会话列表（`Ctrl+X` 然后 `L`） |
| `/models` | 选择模型（`Ctrl+X` 然后 `M`，或 `F2` 循环） |
| `/agents` | 选择 Agent（`Ctrl+X` 然后 `A`，或 `Shift+Tab` 循环） |
| `/connect` | 连接 Provider 账号 |
| `/mcps` | 管理 MCP 服务器并登录 |
| `/undo` | 撤销上一条消息及其改动（`Ctrl+X` 然后 `U`） |
| `/redo` | 恢复被撤销的改动（`Ctrl+X` 然后 `R`） |
| `/editor` | 用 `$EDITOR` 编辑当前输入（`Ctrl+X` 然后 `E`） |
| `/btw <问题>` | 基于当前上下文提一个不写入会话的侧问题 |
| `/highlights` | 重新查看版本更新亮点 |
| `/reload` | 重新加载配置、Agent、命令、Skill、MCP 与插件 |

> 安装插件后还会注册额外的 Slash 命令；具体以 `opencode plugin list` 和实际 `/` 列表为准。

---

## 十二、常用工作流

### 新功能开发

```bash
# 1. 规划（切换 plan agent）
opencode run --agent plan "为博客系统设计评论功能，输出实施计划"

# 2. 执行
opencode run -c "按计划实现，先写测试再实现"

# 3. 审查
opencode run "审查当前改动，优先报告缺陷和缺失测试"

# 4. 提交
opencode run "提交当前更改并写清楚 commit message"
```

### 调试修复

```bash
# 1. 复现与定位
opencode run "复现 Token 过期后不自动刷新的问题并定位原因"

# 2. 修复并验证
opencode run -c "修复该问题，补充回归测试并运行通过"

# 3. 审查
opencode run "审查刚才的修复"
```

### 脚本 / CI 使用

```bash
# 逐行 JSON 输出，便于解析
opencode run --standalone --format json "列出仓库中的 TODO 并分类"

# 不进入会话列表
opencode run --archived "检查文档中的失效链接"
```

### 继续、分叉与隔离

```bash
opencode run -c "继续上次的任务"
opencode run --fork -c "基于上次上下文尝试另一方案"
opencode run -w "在独立 worktree 中实现并测试"
```

---

## 关键路径速查

```text
~/.config/opencode/opencode.jsonc          全局配置
~/.config/opencode/cli.json                TUI/CLI 偏好（主题、按键等）
~/.config/opencode/agents/                 全局 Agent
~/.config/opencode/commands/               全局命令
~/.config/opencode/skills/                 全局 Skill
~/.local/share/opencode/                   数据、日志、仓库缓存
~/.local/share/opencode/opencode.db        会话数据库 (SQLite)
~/.cache/opencode/                         缓存与可执行文件
~/.local/state/opencode/                   状态文件
```

## 文档链接

- V2 文档: https://opencode.ai/docs/
- 配置参考: https://opencode.ai/docs/config/
- CLI 命令: https://opencode.ai/docs/cli/commands/
- Provider: https://opencode.ai/docs/providers/
- MCP: https://opencode.ai/docs/mcp-servers/
- 插件: https://opencode.ai/docs/plugins/
