# dsh-mcp-apps-ui

DeepSeek Harness 的 MCP Apps 宿主插件。连接一个声明了 `io.modelcontextprotocol/ui` 扩展的 MCP 服务器，把工具结果中的 `_meta.ui` 渲染成对话里的交互式 HTML 卡片，并提供 `tools/call` / `resources/read` 的沙箱桥。

本包基于 `@deepseek-ai/dsh-mcp-apps-host@0.2.0`（MIT，`github:oriliz/dsh-mcp-apps-host`）打包并改名为 `dsh-mcp-apps-ui`，修复了两个导致卡片不显示的问题：

- **Host**：工具结果自带的 `_meta` 只有 `ui.resourceUri`、没有内联 HTML 时，仍会通过 `resources/read` 回读 UI 资源并写入 `ui.resource`（之前会跳过，导致 `mcpApp.resource` 缺失）。
- **Client**：适配 DSH 0.4 的聊天快照结构——`snapshot.nodes` 是带 `values()` 的 `MutableChatNodeStore`（不是 Map/数组），工具节点是 `kind: "tool-call"`，结果在 `node.data.root`；同时保留旧版 `tool-result` 数组结构的兼容。工具视图通过 `ctx.slots.inject("tool.call.toolview", ...)` 注册。

## 兼容性

- DSH：`^0.4.0-rc.2`（在 0.4.0-rc.2 上验证）。
- 运行方式：与 DSH Host 同进程，无需额外 Node 服务；MCP 服务器由插件按配置拉成子进程或用 HTTP 连接。
- 工具命名：`mcp__<serverName>__<rawName>`。

## 安装

DSH 设置 → 插件 → 添加插件，选择本包目录；或使用离线包的 `install.ps1` / `install.sh`。安装后按提示重启 DSH。

离线包（`*-offline.zip`）自带 `@modelcontextprotocol/sdk`、`zod` 等依赖闭包，目标机不需要联网，也不需要先跑 pnpm。

## 配置

安装后插件行默认未配置、保持休眠。在设置 → 插件 → **MCP Apps** 里填写：

| 字段 | 说明 |
| --- | --- |
| `serverName` | 服务器短名，同时决定工具前缀 `mcp__<serverName>__*` 和桥路径 `/mcp-apps/<serverName>/bridge`，只允许 `[A-Za-z0-9_-]{1,32}` |
| `transport` | `stdio`（默认）或 `streamable-http` |
| `command` / `args` / `env` / `cwd` | stdio 时启动 MCP 服务器的命令及参数 |
| `url` / `headers` | streamable-http 时的端点 |
| `toolCallTimeoutMs` | 工具调用超时，默认 60000 |

也可以直接覆盖 profile 的 `cordis.patch.yml` 中 id 为 `dsh-mcp-apps-ui` 的行，完整示例见 [examples/connect-server.patch.yml](examples/connect-server.patch.yml)。一个实例连接一个服务器；要连多个服务器，插入多个不同 id、相同包名 `dsh-mcp-apps-ui` 的行。

示例（hdf-semantic，路径请替换）：

```yaml
- id: dsh-mcp-apps-ui
  name: dsh-mcp-apps-ui
  config:
    transport: stdio
    serverName: hdf-semantic
    command: 'C:/path/to/node.exe'
    args: ['C:/path/to/server.cjs', '--registry', 'C:/path/to/semantic-model']
    env:
      HDF_REGISTRY: 'C:/path/to/semantic-model'
```

## 使用

1. 插件启用并连上服务器后，对应工具会以 `mcp__<serverName>__*` 出现。
2. 调用声明了 `_meta.ui` 的工具，结果在对话中显示为交互式卡片。
3. 卡片内的按钮可经桥调用该服务器已注册的工具、读取 `ui://` 资源；调试信息在 `GET /mcp-apps/<serverName>/debug`。

## 已知限制

- 只支持 stdio 和 streamable-http；一个插件实例只连一个服务器。
- 卡片运行在 `sandbox="allow-scripts allow-forms allow-popups"` 的 iframe 里，页面本身不直连网络。
- `ui/message` / `ui/update-model-context` 仍是上游 0.2.0 的行为；本包未包含 11-30 的交互通道补丁。
- 无 `_meta.ui` 的工具按普通工具结果行显示。

## 许可与来源

MIT。基于 `@deepseek-ai/dsh-mcp-apps-host@0.2.0`（`github:oriliz/dsh-mcp-apps-host`，commit `dbae84d859c4a42a7a279289c8feed13dc36583b`）修改；本包不是 DeepSeek 官方发布，使用非官方包名 `dsh-mcp-apps-ui`。
# dsh-apps-ui

DeepSeek Harness 的 MCP Apps 宿主插件。连接一个声明了 `io.modelcontextprotocol/ui` 扩展的 MCP 服务器，把工具结果中的 `_meta.ui` 渲染成对话里的交互式 HTML 卡片，并提供 `tools/call` / `resources/read` 的沙箱桥。

本包基于 `@deepseek-ai/dsh-mcp-apps-host@0.2.0`（MIT，`github:oriliz/dsh-mcp-apps-host`）打包并改名为 `dsh-apps-ui`，修复了两个导致卡片不显示的问题：

- **Host**：工具结果自带的 `_meta` 只有 `ui.resourceUri`、没有内联 HTML 时，仍会通过 `resources/read` 回读 UI 资源并写入 `ui.resource`（之前会跳过，导致 `mcpApp.resource` 缺失）。
- **Client**：适配 DSH 0.4 的聊天快照结构——`snapshot.nodes` 是带 `values()` 的 `MutableChatNodeStore`（不是 Map/数组），工具节点是 `kind: "tool-call"`，结果在 `node.data.root`；同时保留旧版 `tool-result` 数组结构的兼容。工具视图通过 `ctx.slots.inject("tool.call.toolview", ...)` 注册。

## 兼容性

- DSH：`^0.4.0-rc.2`（在 0.4.0-rc.2 上验证）。
- 运行方式：与 DSH Host 同进程，无需额外 Node 服务；MCP 服务器由插件按配置拉成子进程或用 HTTP 连接。
- 工具命名：`mcp__<serverName>__<rawName>`。

## 安装

DSH 设置 → 插件 → 添加插件，选择本包目录；或使用离线包的 `install.ps1` / `install.sh`。安装后按提示重启 DSH。

离线包（`*-offline.zip`）自带 `@modelcontextprotocol/sdk`、`zod` 等依赖闭包，目标机不需要联网，也不需要先跑 pnpm。

## 配置

安装后插件行默认未配置、保持休眠。在设置 → 插件 → **MCP Apps** 里填写：

| 字段 | 说明 |
| --- | --- |
| `serverName` | 服务器短名，同时决定工具前缀 `mcp__<serverName>__*` 和桥路径 `/mcp-apps/<serverName>/bridge`，只允许 `[A-Za-z0-9_-]{1,32}` |
| `transport` | `stdio`（默认）或 `streamable-http` |
| `command` / `args` / `env` / `cwd` | stdio 时启动 MCP 服务器的命令及参数 |
| `url` / `headers` | streamable-http 时的端点 |
| `toolCallTimeoutMs` | 工具调用超时，默认 60000 |

也可以直接覆盖 profile 的 `cordis.patch.yml` 中 id 为 `dsh-apps-ui` 的行，完整示例见 [examples/connect-server.patch.yml](examples/connect-server.patch.yml)。一个实例连接一个服务器；要连多个服务器，插入多个不同 id、相同包名 `dsh-apps-ui` 的行。

示例（hdf-semantic，路径请替换）：

```yaml
- id: dsh-apps-ui
  name: dsh-apps-ui
  config:
    transport: stdio
    serverName: hdf-semantic
    command: 'C:/path/to/node.exe'
    args: ['C:/path/to/server.cjs', '--registry', 'C:/path/to/semantic-model']
    env:
      HDF_REGISTRY: 'C:/path/to/semantic-model'
```

## 使用

1. 插件启用并连上服务器后，对应工具会以 `mcp__<serverName>__*` 出现。
2. 调用声明了 `_meta.ui` 的工具，结果在对话中显示为交互式卡片。
3. 卡片内的按钮可经桥调用该服务器已注册的工具、读取 `ui://` 资源；调试信息在 `GET /mcp-apps/<serverName>/debug`。

## 已知限制

- 只支持 stdio 和 streamable-http；一个插件实例只连一个服务器。
- 卡片运行在 `sandbox="allow-scripts allow-forms allow-popups"` 的 iframe 里，页面本身不直连网络。
- `ui/message` / `ui/update-model-context` 仍是上游 0.2.0 的行为；本包未包含 11-30 的交互通道补丁。
- 无 `_meta.ui` 的工具按普通工具结果行显示。

## 许可与来源

MIT。基于 `@deepseek-ai/dsh-mcp-apps-host@0.2.0`（`github:oriliz/dsh-mcp-apps-host`，commit `dbae84d859c4a42a7a279289c8feed13dc36583b`）修改；本包不是 DeepSeek 官方发布，使用非官方包名 `dsh-apps-ui`。
