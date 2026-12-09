<!-- i18n-source: 05-mcp/README.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="mcp-model-context-protocol"></a>

# MCP (Model Context Protocol)

ဒီ folder မှာ Claude Code နဲ့ MCP server configuration တွေနဲ့ အသုံးပြုပုံအတွက် documentation အပြည့်အစုံနဲ့ နမူနာတွေ ပါပါတယ်။

<a id="overview"></a>

## အကျဉ်းချုပ်

MCP (Model Context Protocol) ဆိုတာ Claude က ပြင်ပ tool တွေ၊ API တွေနဲ့ real-time data source တွေကို ရယူဖို့ standard နည်းလမ်း ဖြစ်ပါတယ်။ Memory နဲ့ မတူဘဲ MCP က ပြောင်းလဲနေတဲ့ data ကို live ရယူခွင့် ပေးပါတယ်။

အဓိက လက္ခဏာတွေ:
- ပြင်ပ service တွေကို real-time ရယူခြင်း
- Live data synchronization
- တိုးချဲ့လို့ရတဲ့ ဖွဲ့စည်းပုံ
- လုံခြုံတဲ့ authentication
- Tool အခြေပြု interaction တွေ

<a id="mcp-architecture"></a>

## MCP ဖွဲ့စည်းပုံ

```mermaid
graph TB
    A["Claude"]
    B["MCP Server"]
    C["External Service"]

    A -->|Request: list_issues| B
    B -->|Query| C
    C -->|Data| B
    B -->|Response| A

    A -->|Request: create_issue| B
    B -->|Action| C
    C -->|Result| B
    B -->|Response| A

    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#e8f5e9,stroke:#333,color:#333
```

<a id="mcp-ecosystem"></a>

## MCP Ecosystem

```mermaid
graph TB
    A["Claude"] -->|MCP| B["Filesystem<br/>MCP Server"]
    A -->|MCP| C["GitHub<br/>MCP Server"]
    A -->|MCP| D["Database<br/>MCP Server"]
    A -->|MCP| E["Slack<br/>MCP Server"]
    A -->|MCP| F["Google Docs<br/>MCP Server"]

    B -->|File I/O| G["Local Files"]
    C -->|API| H["GitHub Repos"]
    D -->|Query| I["PostgreSQL/MySQL"]
    E -->|Messages| J["Slack Workspace"]
    F -->|Docs| K["Google Drive"]

    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#f3e5f5,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#f3e5f5,stroke:#333,color:#333
    style F fill:#f3e5f5,stroke:#333,color:#333
    style G fill:#e8f5e9,stroke:#333,color:#333
    style H fill:#e8f5e9,stroke:#333,color:#333
    style I fill:#e8f5e9,stroke:#333,color:#333
    style J fill:#e8f5e9,stroke:#333,color:#333
    style K fill:#e8f5e9,stroke:#333,color:#333
```

<a id="mcp-installation-methods"></a>

## MCP Install လုပ်နည်းတွေ

Claude Code က MCP server connection တွေအတွက် transport protocol အများအပြားကို ထောက်ပံ့ပါတယ်:

<a id="http-transport-recommended"></a>

### HTTP Transport (အကြံပြု)

```bash
# အခြေခံ HTTP connection
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Authentication header ပါတဲ့ HTTP
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

<a id="stdio-transport-local"></a>

### Stdio Transport (Local)

Local မှာ run နေတဲ့ MCP server တွေအတွက်:

```bash
# Local Node.js server
claude mcp add --transport stdio myserver -- npx @myorg/mcp-server

# Environment variable တွေနဲ့
claude mcp add --transport stdio myserver --env KEY=value -- npx server
```

<a id="claude_project_dir-for-stdio-servers-v21139"></a>

#### Stdio server တွေအတွက် `CLAUDE_PROJECT_DIR` (v2.1.139+)

MCP stdio server တိုင်းကို environment ထဲမှာ `CLAUDE_PROJECT_DIR=<repo root ရဲ့ absolute path>` set လုပ်ပြီးသားနဲ့ spawn လုပ်ပါတယ် — hook တွေမှာ သုံးတဲ့ convention အတူတူပါ။ Plugin နဲ့ project `.mcp.json` file တွေက `command`၊ `args` နဲ့ `env` တန်ဖိုးတွေထဲမှာ `${CLAUDE_PROJECT_DIR}` ကို ကိုးကားနိုင်ပြီး substitution က `execve()` မတိုင်ခင် ဖြစ်ပါတယ်:

```json
{
  "mcpServers": {
    "repo-tools": {
      "type": "stdio",
      "command": "node",
      "args": ["${CLAUDE_PROJECT_DIR:-.}/.claude/mcp/repo-tools.js"],
      "env": {
        "REPO_ROOT": "${CLAUDE_PROJECT_DIR:-.}"
      }
    }
  }
}
```

> **မှတ်ချက်**: Project၊ local နဲ့ user config တွေမှာ `${CLAUDE_PROJECT_DIR:-.}` ကို default နဲ့ ရေးပါ: variable ကို Claude Code ရဲ့ ကိုယ်ပိုင် environment မှာ မဟုတ်ဘဲ server ရဲ့ environment မှာ set လုပ်တာပါ။ Plugin MCP config တွေကပဲ `${CLAUDE_PROJECT_DIR}` ကို တိုက်ရိုက် substitute လုပ်ပါတယ်။

Claude Code ကို ဘယ်နေရာကနေ launch လုပ်လုပ် stdio server က project root နဲ့ relative ဖြစ်တဲ့ file တွေကို ဖတ်ဖို့ လိုတဲ့အခါ ဒါကို သုံးပါ။

stdio MCP server တွေက session ကို `--resume` နဲ့ resume လုပ်တဲ့အခါ အပါအဝင် `CLAUDE_CODE_SESSION_ID` (hook တွေနဲ့ Bash ကို ပေးတဲ့ တန်ဖိုးနဲ့ တူ) ကိုလည်း ရပါတယ် (v2.1.163+)။

<a id="sse-transport-deprecated"></a>

### SSE Transport (Deprecated)

Server-Sent Events transport ကို `http` ကို ဦးစားပေးပြီး deprecate လုပ်ထားပေမဲ့ ထောက်ပံ့ဆဲပါ:

```bash
claude mcp add --transport sse legacy-server https://example.com/sse
```

<a id="websocket-transport-ws"></a>

### WebSocket Transport (`ws`)

WebSocket server တွေက persistent bidirectional connection ကို ထိန်းထားတာမို့ Claude ဆီ မတောင်းဘဲ event တွေ push လုပ်တဲ့ remote MCP server တွေနဲ့ ကိုက်ပါတယ်။ Server က request တွေကိုပဲ ပြန်ဖြေတာဆိုရင် HTTP ကို သုံးပါ၊ ဘာကြောင့်လဲဆိုတော့ HTTP က OAuth နဲ့ `claude mcp add --transport` flag ကို ထောက်ပံ့ပေမဲ့ WebSocket က နှစ်ခုလုံး မထောက်ပံ့ပါဘူး။

`--transport` က `ws` ကို လက်မခံတာမို့ `.mcp.json` ထဲမှာ ဒါမှမဟုတ် `claude mcp add-json` နဲ့ configure လုပ်ပါ:

```json
{
  "type": "ws",
  "url": "wss://mcp.example.com/socket",
  "headers": {
    "Authorization": "Bearer YOUR_TOKEN"
  }
}
```

`type: "ws"` entry က `http` လိုပဲ `url`၊ `headers`၊ `headersHelper`၊ `timeout` နဲ့ `alwaysLoad` field တွေကို လက်ခံပါတယ်။ Authentication က **header-only** ဖြစ်ပါတယ် — WebSocket server တွေအတွက် OAuth flow မရှိပါဘူး။

> **မှတ်ချက်**: v2.1.285 ကစပြီး `claude mcp list` က WebSocket (`ws`) server တွေကို URL နဲ့ health status နဲ့အတူ စာရင်းပြပါတယ် (version အဟောင်းတွေမှာ ချန်ထားခဲ့)။ `claude mcp get <name>` ဒါမှမဟုတ် `/mcp` panel နဲ့လည်း စစ်နိုင်ပါတယ်။

HTTP နဲ့ SSE လိုပဲ WebSocket connection တွေက 5 မိနစ် idle window ကို သုံးပါတယ်၊ stdio နဲ့ WebSocket မှာ request တစ်ခုချင်းစီအတွက် timer မရှိပါဘူး။ `type` မပါတဲ့ `url` entry က `"http"`၊ `"sse"` နဲ့ `"ws"` ကို valid တန်ဖိုးတွေအဖြစ် ဖော်ပြတဲ့ error ဖြစ်ပါတယ်။

<a id="session-working-directories-rootslist"></a>

### Session Working Directory တွေ (roots/list)

MCP server တွေက session ရဲ့ working directory တွေကို ရှာတွေ့နိုင်ပါတယ်: launch directory နဲ့ `--add-dir`/`additionalDirectories` entry အားလုံးကို MCP `roots/list` request ကနေ ပြန်ပေးပြီး အစုပြောင်းတိုင်း `notifications/roots/list_changed` notification ကို ပို့ပါတယ် (v2.1.203)။ Idle timeout က stdio server တွေမှာလည်း (30 မိနစ်) သက်ရောက်ပါပြီ၊ server တစ်ခုချင်းစီရဲ့ `timeout` က idle အနိမ့်ဆုံးအဖြစ် လုပ်ဆောင်ပါတယ် (v2.1.203)။

<a id="windows-specific-note"></a>

### Windows အတွက် မှတ်ချက်

Native Windows (WSL မဟုတ်) မှာ npx command တွေအတွက် `cmd /c` ကို သုံးပါ:

```bash
claude mcp add --transport stdio my-server -- cmd /c npx -y @some/package
```

<a id="oauth-20-authentication"></a>

### OAuth 2.0 Authentication

Claude Code က OAuth 2.0 လိုတဲ့ MCP server တွေအတွက် OAuth 2.0 ကို ထောက်ပံ့ပါတယ်။ OAuth ဖွင့်ထားတဲ့ server ကို ချိတ်တဲ့အခါ Claude Code က authentication flow တစ်ခုလုံးကို ကိုင်တွယ်ပေးပါတယ်:

```bash
# OAuth ဖွင့်ထားတဲ့ MCP server ကို ချိတ်ပါ (interactive flow)
claude mcp add --transport http my-service https://my-service.example.com/mcp

# Non-interactive setup အတွက် OAuth credential တွေကို ကြို configure လုပ်ပါ
claude mcp add --transport http my-service https://my-service.example.com/mcp \
  --client-id "your-client-id" \
  --client-secret "your-client-secret" \
  --callback-port 8080
```

| Feature | ဖော်ပြချက် |
|---------|-------------|
| **Interactive OAuth** | Browser အခြေပြု OAuth flow ကို trigger လုပ်ဖို့ `/mcp` ကို သုံးပါ |
| **ကြို configure လုပ်ထားတဲ့ OAuth client တွေ** | Notion၊ Stripe စတဲ့ အသုံးများတဲ့ service တွေအတွက် built-in OAuth client တွေ (v2.1.30+) |
| **ကြို configure လုပ်ထားတဲ့ credential တွေ** | Automated setup အတွက် `--client-id`၊ `--client-secret`၊ `--callback-port` flag တွေ |
| **Token သိမ်းဆည်းမှု** | Token တွေကို system keychain ထဲမှာ လုံခြုံစွာ သိမ်းပါတယ် |
| **Step-up auth** | Privileged operation တွေအတွက် step-up authentication ကို ထောက်ပံ့ပါတယ် |
| **Discovery caching** | ပြန်ချိတ်တာ ပိုမြန်အောင် OAuth discovery metadata ကို cache လုပ်ပါတယ် |
| **Metadata override** | Default OAuth metadata discovery ကို override လုပ်ဖို့ `.mcp.json` ထဲက `oauth.authServerMetadataUrl` |

<a id="overriding-oauth-metadata-discovery"></a>

#### OAuth Metadata Discovery ကို Override လုပ်ခြင်း

MCP server က standard OAuth metadata endpoint (`/.well-known/oauth-authorization-server`) မှာ error ပြန်ပေးပေမဲ့ အလုပ်လုပ်တဲ့ OIDC endpoint ကို ထုတ်ပေးထားရင် OAuth metadata ကို သီးသန့် URL တစ်ခုကနေ fetch လုပ်ဖို့ Claude Code ကို ပြောနိုင်ပါတယ်။ Server config ရဲ့ `oauth` object ထဲမှာ `authServerMetadataUrl` ကို set လုပ်ပါ:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```

URL က `https://` ကို သုံးရပါမယ်။ ဒီ option အတွက် Claude Code v2.1.64 ဒါမှမဟုတ် နောက်ပိုင်း လိုပါတယ်။

<a id="authentication-startup-notice-and-dynamic-header-refresh-v21193"></a>

#### Authentication Startup Notice နဲ့ Dynamic-Header Refresh (v2.1.193)

- **Startup auth notice (v2.1.193+)**: Startup မှာ Claude Code က authentication လိုအပ်ဆဲ MCP server တွေကို စာရင်းပြတဲ့ notice ကို ပြပါတယ်၊ ဒါကြောင့် login လိုတဲ့ server က တိတ်တိတ်လေး အလုပ်မလုပ်ဘဲ ကျန်မနေပါဘူး။
- **`headersHelper` auto-refresh (v2.1.193+)**: `headersHelper` နဲ့ custom auth ပေးထားရင် server က HTTP 401 ဒါမှမဟုတ် 403 ပြန်ပေးတဲ့အခါ helper ကို အလိုအလျောက် ပြန်ခေါ်ပါတယ်။ ကိုယ်တိုင် ပြန်ချိတ်စရာ မလိုဘဲ credential တွေ ချက်ချင်း refresh ဖြစ်ပါတယ်။ [Use dynamic headers for custom authentication](https://code.claude.com/docs/en/mcp) ကို ကြည့်ပါ။
- **Authenticating proxy နောက်ကွယ်က OAuth (v2.1.299+)**: Proxy ရဲ့ ကိုယ်ပိုင် header ကို `--header`၊ `headers` ဒါမှမဟုတ် `headersHelper` နဲ့ ပေးပါ၊ အဲဒီ header တွေထဲမှာ `Authorization` မထည့်ပါနဲ့၊ ပြီးရင် `claude mcp login <name>` နဲ့ sign in လုပ်ပါ။ Configure လုပ်ထားတဲ့ `Authorization` header ကို credential အဖြစ် သုံးပြီး OAuth ကို fallback မလုပ်ပါဘူး။

> **သတိပေးချက်** (v2.1.238): Project `.mcp.json` ထဲက `headersHelper` နဲ့ project ဒါမှမဟုတ် `--add-dir` agent file တွေထဲက inline MCP server တွေအတွက် အဲဒီ folder ရဲ့ trust dialog ကို လက်ခံထားဖို့ လိုပါပြီ — `claude -p` အောက်မှာ အပါအဝင်။ အဲဒီ helper တွေက **inherit လုပ်ထားတဲ့ credential environment variable တွေ မပါဘဲ** run ပါတယ်၊ user-၊ managed- နဲ့ claude.ai-scope helper တွေကတော့ Claude config directory ကနေ run ပါတယ်။ Inherit လုပ်ထားတဲ့ credential တွေ ဒါမှမဟုတ် untrusted အဖြစ် run တာကို အားကိုးခဲ့တဲ့ project config က trust dialog ကို လက်ခံပြီး credential တွေကို တခြားနည်းနဲ့ ပေးတဲ့အထိ အလုပ်မလုပ်တော့ပါဘူး။

<a id="claudeai-mcp-connectors"></a>

### Claude.ai MCP Connector တွေ

Claude.ai account ထဲမှာ configure လုပ်ထားတဲ့ MCP server တွေကို Claude Code မှာ အလိုအလျောက် သုံးလို့ရပါတယ်။ ဆိုလိုတာက Claude.ai web interface ကနေ setup လုပ်ထားတဲ့ MCP connection မှန်သမျှကို အပို configuration မလိုဘဲ ရယူနိုင်ပါတယ်။

Claude.ai MCP connector တွေကို `--print` mode (v2.1.83+) မှာလည်း သုံးလို့ရတာမို့ non-interactive နဲ့ scripted အသုံးပြုမှုကို ဖြစ်စေပါတယ်။

> **Startup မှတ်ချက် (v2.1.117+):** Local နဲ့ claude.ai MCP server နှစ်မျိုးလုံး configure လုပ်ထားရင် တပြိုင်နက် connect လုပ်တာက default ဖြစ်ပါတယ် (အရင်က တစ်ခုပြီးတစ်ခု)၊ ဒါကြောင့် server အများအပြား သုံးတဲ့အခါ startup latency လျော့ပါတယ်။

Claude Code မှာ Claude.ai MCP server တွေကို ပိတ်ဖို့ `ENABLE_CLAUDEAI_MCP_SERVERS` environment variable ကို `false` လို့ set လုပ်ပါ:

```bash
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

> **မှတ်ချက်:** ဒီ feature က Claude.ai account နဲ့ login ဝင်ထားတဲ့ user တွေအတွက်ပဲ ရပါတယ်။

<a id="mcp-setup-process"></a>

## MCP Setup လုပ်ငန်းစဉ်

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant Config as Config File
    participant Service as External Service

    User->>Claude: Type /mcp
    Claude->>Claude: List available MCP servers
    Claude->>User: Show options
    User->>Claude: Select GitHub MCP
    Claude->>Config: Update configuration
    Config->>Claude: Activate connection
    Claude->>Service: Test connection
    Service-->>Claude: Authentication successful
    Claude->>User: ✅ MCP connected!
```

<a id="mcp-command"></a>

### `/mcp` command

ချိတ်ထားတဲ့ server တွေကို စာရင်းပြ၊ OAuth flow တွေ trigger လုပ်ပြီး connection state ကို စစ်ဖို့ session အတွင်းမှာ `/mcp` ကို ရိုက်ပါ။

- **v2.1.121** ကစပြီး MCP က ယာယီ error တွေမှာ ကနဦး connection ကို 3 ကြိမ်အထိ ပြန်ကြိုးစားပါတယ်။
- **v2.1.128** ကစပြီး `/mcp` က ချိတ်ထားတဲ့ server တစ်ခုချင်းစီရဲ့ **tool အရေအတွက်** ကို ပြပြီး **tool 0 ခု** လို့ report လုပ်တဲ့ server တွေကို အမှတ်အသားပြတာမို့ configuration မှားနေတဲ့ server တွေကို တစ်ချက်ကြည့်ရုံနဲ့ သိနိုင်ပါတယ်။

<a id="mcp-tool-search"></a>

## MCP Tool Search

Tool search ကို default အရ ဖွင့်ထားပါတယ်: MCP tool တွေကို defer လုပ်ပြီး on demand ရှာတာမို့ သူတို့ရဲ့ definition တွေက model context ကို မဖြည့်ပါဘူး။ v2.1.304 ကစပြီး custom `ANTHROPIC_BASE_URL` gateway နောက်ကွယ်မှာလည်း ဖွင့်ထားဆဲဖြစ်ပြီး gateway က `defer_loading` tool field တွေနဲ့ `tool_reference` block တွေကို forward လုပ်ရပါမယ်၊ v2.1.305 ကစပြီး gateway က 400 ဒါမှမဟုတ် 422 နဲ့ ငြင်းတဲ့ request ကို Claude Code က tool search မပါဘဲ ပြန်ကြိုးစားပါတယ်။ Tool အားလုံးကို အစကတည်းက load လုပ်ပြီး အဲဒီ ငြင်းခံရတဲ့ request တွေကို ကျော်ချင်ရင် `ENABLE_TOOL_SEARCH=false` ကို set လုပ်ပါ။ v2.1.304 မတိုင်ခင်က `ENABLE_TOOL_SEARCH` က `true`၊ `auto` ဒါမှမဟုတ် `auto:N` မဟုတ်ရင် gateway နောက်ကွယ်မှာ tool search ကို ပိတ်ထားခဲ့ပါတယ်။

| Setting | တန်ဖိုး | ဖော်ပြချက် |
|---------|-------|-------------|
| `ENABLE_TOOL_SEARCH` | (မသတ်မှတ် — default) | MCP tool အားလုံးကို defer လုပ်ပြီး on demand load လုပ်ပါတယ် |
| `ENABLE_TOOL_SEARCH` | `auto` | Threshold mode: tool definition တွေ context window ရဲ့ 10% ရောက်တဲ့အထိ tool တွေကို အစကတည်းက load လုပ်ပြီး နောက်မှ အားလုံးကို defer လုပ်ပါတယ် |
| `ENABLE_TOOL_SEARCH` | `auto:<N>` | Custom ရာခိုင်နှုန်း (0-100) ပါတဲ့ threshold mode — ဥပမာ 5% အတွက် `auto:5` |
| `ENABLE_TOOL_SEARCH` | `true` | MCP tool အားလုံးကို defer လုပ်ပါတယ် |
| `ENABLE_TOOL_SEARCH` | `false` | ပိတ်ထား၊ tool description အားလုံးကို အပြည့် ပို့ပါတယ် |

> **မှတ်ချက်:** Tool search အတွက် `tool_reference` block တွေကို ထောက်ပံ့တဲ့ model လိုပါတယ်: Claude Opus 4၊ Claude Sonnet 4၊ Claude Haiku 4.5 နဲ့ နောက်ပိုင်း model တွေ (Google Cloud ရဲ့ Agent Platform မှာတော့ Opus 4.5၊ Sonnet 4.5၊ Haiku 4.5 နဲ့ နောက်ပိုင်း)။

<a id="bypassing-tool-search-per-server-v21121"></a>

### Server တစ်ခုချင်းအလိုက် Tool Search ကို ကျော်ခြင်း (v2.1.121+)

MCP server တစ်ခုရဲ့ tool တွေကို turn တိုင်းမှာ လိုအပ်ရင် tool-search deferral ကို ကျော်ပြီး tool တွေကို အမြဲ သုံးလို့ရအောင် configuration မှာ `"alwaysLoad": true` လို့ မှတ်ပါ:

```json
{
  "mcpServers": {
    "always-on-tool": {
      "command": "node",
      "args": ["./tools/always.js"],
      "alwaysLoad": true
    }
  }
}
```

ချွေချွေတာတာ သုံးပါ — အမြဲ load လုပ်တဲ့ tool တိုင်းက tool search နဲ့ ပိုသက်ဆိုင်တဲ့ tool ကို ရှာပေးဖို့ သုံးနိုင်မယ့် context ကို စားပါတယ်။

Server တစ်ခုရဲ့ tool အားလုံးကို tool search နောက်ကွယ်မှာ ထားချင်ရင် အဲဒီ server ရဲ့ entry မှာ `"alwaysLoad": false` လို့ set လုပ်ပါ (v2.1.287+)။ ဒါက server ရေးသူက အစကတည်းက load လုပ်ဖို့ မှတ်ထားတဲ့ tool တွေကိုပါ ခြုံငုံပါတယ်၊ `alwaysLoad` ကို ချန်ထားရင် အဲဒီ မှတ်ထားတဲ့ tool တွေကို အစကတည်းက load လုပ်ပါတယ်။ Server ရေးသူတွေက tool တစ်ခုချင်းစီကို အဲဒီ tool ရဲ့ `_meta` object ထဲမှာ `"anthropic/alwaysLoad"` ကို set လုပ်ပြီး မှတ်ပါတယ်၊ ကိုယ့် configuration ထဲက server-level `alwaysLoad` setting က အဲဒါကို override လုပ်နိုင်ပါတယ်။

Server ရေးသူတွေ: နှစ်ကြိမ်ခေါ်လို့ လုံခြုံတဲ့ tool တွေကို `tools/list` entry ထဲမှာ `idempotentHint` ဒါမှမဟုတ် `readOnlyHint` annotation နဲ့ မှတ်ပါ။ v2.1.307 ကစပြီး HTTP ဒါမှမဟုတ် claude.ai connector connection ပိတ်သွားတဲ့အခါ pending ဖြစ်နေတဲ့ call ကို Claude Code က အဲဒီ tool တွေအတွက်ပဲ ပြန်ခေါ်ပါတယ်၊ တခြား call တွေက `connection closed before the tool call was answered` နဲ့ fail ဖြစ်ပါတယ်။

<a id="dynamic-tool-updates"></a>

## Dynamic Tool Update တွေ

Claude Code က MCP `list_changed` notification တွေကို ထောက်ပံ့ပါတယ်။ MCP server က သုံးလို့ရတဲ့ tool တွေကို dynamic ထည့်၊ ဖယ်၊ ပြင်တဲ့အခါ Claude Code က update ကို လက်ခံပြီး tool list ကို အလိုအလျောက် ချိန်ညှိပါတယ် -- ပြန်ချိတ်တာ ဒါမှမဟုတ် restart လုပ်တာ မလိုပါဘူး။

<a id="mcp-apps"></a>

## MCP Apps

MCP Apps က ပထမဆုံး official MCP extension ဖြစ်ပြီး MCP tool call တွေက chat interface ထဲမှာ တိုက်ရိုက် render ဖြစ်တဲ့ interactive UI component တွေကို ပြန်ပေးနိုင်စေပါတယ်။ ရိုးရိုး text အဖြေတွေအစား MCP server တွေက dashboard၊ form၊ data visualization နဲ့ အဆင့်များစွာ ပါတဲ့ workflow တွေကို ပေးနိုင်ပါတယ် -- conversation ကနေ မထွက်ဘဲ inline ပြပါတယ်။

<a id="mcp-elicitation"></a>

## MCP Elicitation

MCP server တွေက interactive dialog တွေကနေ user ဆီ structured input တောင်းနိုင်ပါတယ် (v2.1.49+)။ ဒါကြောင့် MCP server က workflow အလယ်မှာ အပို အချက်အလက် တောင်းနိုင်ပါတယ် -- ဥပမာ အတည်ပြုခိုင်းတာ၊ option စာရင်းကနေ ရွေးခိုင်းတာ ဒါမှမဟုတ် လိုအပ်တဲ့ field တွေ ဖြည့်ခိုင်းတာ -- MCP server interaction တွေကို interactive ဖြစ်စေပါတယ်။

Java MCP SDK 0.17.0 ဒါမှမဟုတ် အဟောင်းနဲ့ တည်ဆောက်ထားတဲ့ server က "rejected Claude Code's elicitation capability" နဲ့ ချိတ်ဖို့ ငြင်းရင် Java MCP SDK 0.17.1+ ကို upgrade လုပ်ပါ၊ ဒါမှမဟုတ် သူ့ entry မှာ `"bareElicitationCapability": true` ကို ထည့်ပါ (stdio၊ `sse`၊ `http` နဲ့ `ws`; v2.1.281+)၊ ဒါက form-mode elicitation ကိုပဲ ကန့်သတ်ပါတယ်။

<a id="tool-description-and-instruction-cap"></a>

## Tool Description နဲ့ Instruction Cap

စကားများတဲ့ server တွေက context ကို မဖောင်းစေဖို့ Claude Code က MCP tool description တစ်ခုချင်းစီနဲ့ server တစ်ခုချင်းစီရဲ့ instruction တွေကို ဖြတ်ပါတယ်။ Default limit တွေက server instruction တွေနဲ့ အစကတည်းက load လုပ်တဲ့ tool description တွေအတွက် **4,096 character** (v2.1.296၊ အဲဒီမတိုင်ခင် v2.1.84 ကစပြီး 2,048)၊ Claude က tool search ကနေ load လုပ်တဲ့ description တွေအတွက် **16,384 character** (v2.1.295) ဖြစ်ပါတယ်။ v2.1.280 ကစပြီး `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` က အဲဒါတွေကို override လုပ်ပါတယ်: set လုပ်တဲ့ ဂဏန်းက limit **နှစ်ခုလုံး** ကို အစားထိုးပါတယ် (`8192` က တိုတဲ့ဟာကို မြှင့်ပြီး ရှည်တဲ့ဟာကို လျှော့ပါတယ်)။ v2.1.299 ကစပြီး `api.anthropic.com` က Anthropic ရဲ့ first-party MCP server တွေရဲ့ description နဲ့ instruction တွေက Claude ဆီ အပြည့် ရောက်ပါတယ်။ အရေးကြီးတဲ့ အသေးစိတ်တွေကို description ရဲ့ အစနားမှာ ထားပါ။

<a id="mcp-prompts-as-slash-commands"></a>

## MCP Prompt တွေကို Slash Command အဖြစ်

MCP server တွေက Claude Code မှာ slash command အဖြစ် ပေါ်တဲ့ prompt တွေကို ထုတ်ပေးနိုင်ပါတယ်။ Prompt တွေကို ဒီ naming convention နဲ့ ရယူနိုင်ပါတယ်:

```
/mcp__<server>__<prompt>
```

ဥပမာ `github` လို့ နာမည်ပေးထားတဲ့ server က `review` ဆိုတဲ့ prompt ကို ထုတ်ပေးရင် `/mcp__github__review` အဖြစ် invoke လုပ်နိုင်ပါတယ်။

<a id="server-deduplication"></a>

## Server Deduplication

MCP server တစ်ခုတည်းကို scope အများအပြား (local၊ project၊ user) မှာ သတ်မှတ်ထားရင် local configuration ကို ဦးစားပေးပါတယ်။ ဒါကြောင့် project-level ဒါမှမဟုတ် user-level MCP setting တွေကို conflict မဖြစ်ဘဲ local customization တွေနဲ့ override လုပ်နိုင်ပါတယ်။

<a id="recent-lifecycle-fixes-v21136"></a>

## မကြာသေးခင်က Lifecycle Fix တွေ (v2.1.136)

ကြာရှည်ခဲ့တဲ့ MCP lifecycle bug နှစ်ခုကို v2.1.136 မှာ ပြင်ခဲ့ပါတယ် — multi-server setup တွေ run ရင် upgrade လုပ်ထိုက်ပါတယ်:

- **MCP server တွေက `/clear` ကြားမှာ ဆက်ရှိနေတယ်**: `.mcp.json`၊ plugin ဒါမှမဟုတ် claude.ai connector တွေကနေ configure လုပ်ထားတဲ့ server တွေက VS Code၊ JetBrains ဒါမှမဟုတ် Agent SDK မှာ `/clear` ပြီးနောက် မပျောက်တော့ပါဘူး။ Version အဟောင်းတွေက သူတို့ကို တိတ်တိတ်လေး ဖယ်ပစ်ပြီး restart လုပ်ဖို့ လိုခဲ့ပါတယ်။
- **OAuth refresh-token concurrent-refresh fix**: Server အများအပြားက တပြိုင်နက် refresh လုပ်ဖို့ ပြိုင်တဲ့အခါ multi-server OAuth setup တွေက refresh token တွေ မဆုံးရှုံးတော့ပါဘူး။ ဒါက OAuth နဲ့ ကာကွယ်ထားတဲ့ MCP server အများအပြားပါတဲ့ setup တွေကို ထိခိုက်ခဲ့တဲ့ "မနက်တိုင်း re-auth လုပ်ရတယ်" ဆိုတဲ့ ပုံစံကို ဖယ်ရှားပေးပါတယ်။

<a id="mcp-resources-via--mentions"></a>

## @ Mention တွေကနေ MCP Resource တွေ

`@` mention syntax ကို သုံးပြီး prompt တွေထဲမှာ MCP resource တွေကို တိုက်ရိုက် ကိုးကားနိုင်ပါတယ်:

```
@server-name:protocol://resource/path
```

ဥပမာ သီးသန့် database resource ကို ကိုးကားဖို့:

```
@database:postgres://mydb/users
```

ဒါက Claude ကို MCP resource content ကို fetch လုပ်ပြီး conversation context ရဲ့ အစိတ်အပိုင်းအဖြစ် inline ထည့်နိုင်စေပါတယ်။

<a id="mcp-scopes"></a>

## MCP Scope တွေ

MCP configuration တွေကို share အဆင့် မတူတဲ့ scope တွေမှာ သိမ်းနိုင်ပါတယ်:

| Scope | Flag | တည်နေရာ | ဖော်ပြချက် | Share လုပ်တဲ့သူ | အတည်ပြုချက် လိုမလို |
|-------|------|----------|-------------|-------------|------------------|
| **Local** (default) | `--scope local` | `~/.claude.json` (project path အောက်) | လက်ရှိ user၊ လက်ရှိ project အတွက်ပဲ private (version အဟောင်းတွေမှာ `project` လို့ ခေါ်ခဲ့) | ကိုယ်တစ်ယောက်တည်း | မလို |
| **Project** | `--scope project` | `.mcp.json` | git repository ထဲ check in လုပ်ထားတာ | Team member တွေ | လို (ပထမဆုံး သုံးတဲ့အခါ) |
| **User** | `--scope user` | `~/.claude.json` | Project အားလုံးမှာ သုံးလို့ရ (version အဟောင်းတွေမှာ `global` လို့ ခေါ်ခဲ့) | ကိုယ်တစ်ယောက်တည်း | မလို |

Server ထည့်တဲ့အခါ `--scope` (အတိုပုံစံ `-s`) နဲ့ scope ကို ရွေးပါ။ ချန်ထားရင် Claude Code က `local` ကို သုံးပါတယ်:

```bash
# Project scope — team က share လုပ်နိုင်အောင် .mcp.json ထဲ ရေးပါတယ်
claude mcp add --scope project --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"

# User scope — project တိုင်းမှာ သုံးလို့ရ
claude mcp add --scope user --transport stdio memory -- npx @modelcontextprotocol/server-memory
```

<a id="using-project-scope"></a>

### Project Scope ကို သုံးခြင်း

Project-specific MCP configuration တွေကို `.mcp.json` ထဲမှာ သိမ်းပါ:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```

Team member တွေက project MCP တွေကို ပထမဆုံး သုံးတဲ့အခါ အတည်ပြု prompt ကို မြင်ရပါမယ်။ Untrusted workspace မှာ commit လုပ်ထားတဲ့ `.claude/settings.json` ကနေ repo က ကိုယ်တိုင် အတည်ပြုထားတဲ့ server တွေကို `claude mcp list`/`get` က auto-spawn **မလုပ်ပါဘူး** — trust dialog ကို လက်ခံတဲ့အထိ `⏸ Pending approval` လို့ ပြပြီး untrusted folder မှာ `enableAllProjectMcpServers` ကို လျစ်လျူရှုပါတယ် (v2.1.196)။

<a id="mcp-configuration-management"></a>

## MCP Configuration စီမံခန့်ခွဲမှု

<a id="adding-mcp-servers"></a>

### MCP Server တွေ ထည့်ခြင်း

```bash
# HTTP အခြေပြု server ထည့်ပါ
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"

# Local stdio server ထည့်ပါ
claude mcp add --transport stdio database -- npx @company/db-server

# MCP server အားလုံးကို စာရင်းပြပါ
claude mcp list

# သီးသန့် server ရဲ့ အသေးစိတ်ကို ကြည့်ပါ
claude mcp get github

# MCP server ကို ဖယ်ပါ
claude mcp remove github

# Project-specific အတည်ပြု ရွေးချယ်မှုတွေကို reset လုပ်ပါ
claude mcp reset-project-choices

# CLI ကနေ MCP server ကို authenticate လုပ်ပါ (v2.1.186+)
claude mcp login github

# MCP server ကနေ sign out လုပ်ပါ (v2.1.186+)
claude mcp logout github

# Claude Desktop ကနေ import လုပ်ပါ
claude mcp add-from-claude-desktop

# JSON blob ကနေ server ထည့်ပါ (scripted setup အတွက် အသုံးဝင်)
claude mcp add-json events-server '{"type":"stdio","command":"npx","args":["@modelcontextprotocol/server-events"]}'
```

> **မှတ်ချက်**: JSON config တွေ — `.mcp.json`၊ `~/.claude.json` ဒါမှမဟုတ် `claude mcp add-json` — မှာ `type` field က `streamable-http` ကို `http` ရဲ့ alias အဖြစ် လက်ခံပါတယ်။ MCP specification က ဒီ transport အတွက် `streamable-http` ဆိုတဲ့ နာမည်ကို သုံးတာမို့ server ရဲ့ ကိုယ်ပိုင် documentation ကနေ copy ကူးတဲ့ configuration တွေက ပြင်စရာမလိုဘဲ အလုပ်လုပ်ပါတယ်။

v2.1.238 ကစပြီး `claude mcp list` နဲ့ `claude mcp get` က ပိတ်ထားတဲ့ server တွေကို health check အတွက် မချိတ်ဘဲ `⊘ Disabled` လို့ ပြပါတယ်။ ကိုယ့်အဖွဲ့အစည်းရဲ့ policy တစ်ခုက ငြင်းတဲ့ server ကို command နှစ်ခုလုံးမှာ `✘ Blocked by enterprise managed policy` လို့ ပြပါတယ်၊ allowlist၊ denylist ဒါမှမဟုတ် တခြား managed MCP ကန့်သတ်ချက်က filter လုပ်ထားတဲ့ server ကိုတော့ စာရင်းမပြဘဲ ဖျောက်ထားပါတယ်။

`claude mcp login <name>` / `claude mcp logout <name>` က `/mcp` menu ထဲက OAuth flow ရဲ့ non-interactive ညီမျှတဲ့ပုံစံ ဖြစ်ပါတယ် — menu ကို မဖွင့်ဘဲ authenticate ဒါမှမဟုတ် sign out လုပ်ပါတယ်။ SSH ကနေ ဒါမှမဟုတ် headless session မှာ OAuth ကို ပြီးအောင်လုပ်ဖို့ `login` မှာ `--no-browser` ကို ထည့်ပါ (flow ကို stdin ကနေ redirect လုပ်ပါတယ်)။ `claude mcp remove` က သိမ်းထားတဲ့ OAuth token တွေကို ဖျက်ပေမဲ့ revoke မလုပ်ပါဘူး၊ authorization server က ထောက်ပံ့ရင် revoke လုပ်ဖို့ `claude mcp remove <name>` မတိုင်ခင် `claude mcp logout <name>` ကို run ပါ။

<a id="available-mcp-servers-table"></a>

## သုံးလို့ရတဲ့ MCP Server ဇယား

| MCP Server | ရည်ရွယ်ချက် | အသုံးများတဲ့ Tool တွေ | Auth | Real-time |
|------------|---------|--------------|------|-----------|
| **Filesystem** | File လုပ်ဆောင်ချက်တွေ | read, write, delete | OS permission | ✅ ဟုတ် |
| **GitHub** | Repository စီမံခြင်း | list_prs, create_issue, push | OAuth | ✅ ဟုတ် |
| **Slack** | Team ဆက်သွယ်ရေး | send_message, list_channels | Token | ✅ ဟုတ် |
| **Database** | SQL query တွေ | query, insert, update | Credential | ✅ ဟုတ် |
| **Google Docs** | Document ရယူခြင်း | read, write, share | OAuth | ✅ ဟုတ် |
| **Asana** | Project စီမံခြင်း | create_task, update_status | API Key | ✅ ဟုတ် |
| **Stripe** | Payment data | list_charges, create_invoice | API Key | ✅ ဟုတ် |
| **Memory** | Persistent memory | store, retrieve, delete | Local | ❌ မဟုတ် |

<a id="practical-examples"></a>

## လက်တွေ့ နမူနာတွေ

<a id="example-1-github-mcp-configuration"></a>

### နမူနာ 1: GitHub MCP Configuration

**File:** `.mcp.json` (project root)

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```

**သုံးလို့ရတဲ့ GitHub MCP Tool တွေ:**

<a id="pull-request-management"></a>

#### Pull Request စီမံခြင်း
- `list_prs` - Repository ထဲက PR အားလုံးကို စာရင်းပြ
- `get_pr` - Diff အပါအဝင် PR အသေးစိတ်ကို ယူ
- `create_pr` - PR အသစ် ဖန်တီး
- `update_pr` - PR description/title ကို update
- `merge_pr` - PR ကို main branch ထဲ merge
- `review_pr` - Review comment တွေ ထည့်

**Request နမူနာ:**
```
/mcp__github__get_pr 456

# Returns:
Title: Add dark mode support
Author: @alice
Description: Implements dark theme using CSS variables
Status: OPEN
Reviewers: @bob, @charlie
```

<a id="issue-management"></a>

#### Issue စီမံခြင်း
- `list_issues` - Issue အားလုံးကို စာရင်းပြ
- `get_issue` - Issue အသေးစိတ်ကို ယူ
- `create_issue` - Issue အသစ် ဖန်တီး
- `close_issue` - Issue ကို ပိတ်
- `add_comment` - Issue မှာ comment ထည့်

<a id="repository-information"></a>

#### Repository အချက်အလက်
- `get_repo_info` - Repository အသေးစိတ်
- `list_files` - File tree ဖွဲ့စည်းပုံ
- `get_file_content` - File content ကို ဖတ်
- `search_code` - Codebase တစ်ခုလုံးမှာ ရှာ

<a id="commit-operations"></a>

#### Commit လုပ်ဆောင်ချက်တွေ
- `list_commits` - Commit history
- `get_commit` - သီးသန့် commit အသေးစိတ်
- `create_commit` - Commit အသစ် ဖန်တီး

**Setup**:
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_token"
# ဒါမှမဟုတ် CLI နဲ့ တိုက်ရိုက် ထည့်ပါ:
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

<a id="environment-variable-expansion-in-configuration"></a>

### Configuration ထဲမှာ Environment Variable Expansion

MCP configuration တွေက fallback default တွေနဲ့ environment variable expansion ကို ထောက်ပံ့ပါတယ်။ `${VAR}` နဲ့ `${VAR:-default}` syntax က ဒီ field တွေမှာ အလုပ်လုပ်ပါတယ်: `command`၊ `args`၊ `env`၊ `url` နဲ့ `headers`။

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}",
        "X-Custom-Header": "${CUSTOM_HEADER:-default-value}"
      }
    },
    "local-server": {
      "command": "${MCP_BIN_PATH:-npx}",
      "args": ["${MCP_PACKAGE:-@company/mcp-server}"],
      "env": {
        "DB_URL": "${DATABASE_URL:-postgresql://localhost/dev}"
      }
    }
  }
}
```

Variable တွေကို runtime မှာ expand လုပ်ပါတယ်:
- `${VAR}` - Environment variable ကို သုံးပါတယ်၊ မသတ်မှတ်ထားရင် (default လည်း မရှိရင်) server က literal `${VAR}` နဲ့ load ဖြစ်ဆဲဖြစ်ပြီး `claude mcp list` နဲ့ `/mcp` က ပျောက်နေတဲ့ variable အကြောင်း သတိပေးပါတယ်
- `${VAR:-default}` - Environment variable ကို သုံးပြီး မသတ်မှတ်ထားရင် default ကို သုံးပါတယ်။ Empty string လို့ set လုပ်ထားတဲ့ variable ကို set လုပ်ထားတယ်လို့ ယူဆပြီး အလွတ်အဖြစ် expand လုပ်ပါတယ် (ဥပမာ `url` က `/mcp` ဖြစ်သွားတယ်)၊ default ရချင်ရင် unset လုပ်ပါ

<a id="example-2-database-mcp-setup"></a>

### နမူနာ 2: Database MCP Setup

**Configuration:**

```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub", "--dsn", "${DATABASE_URL}"]
    }
  }
}
```

**အသုံးပြုပုံ နမူနာ:**

```markdown
User: Fetch all users with more than 10 orders

Claude: I'll query your database to find that information.

# Using MCP database tool:
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id
HAVING COUNT(o.id) > 10
ORDER BY order_count DESC;

# Results:
- Alice: 15 orders
- Bob: 12 orders
- Charlie: 11 orders
```

**Setup**:
```bash
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
claude mcp add --transport stdio database -- npx -y @bytebase/dbhub \
  --dsn "$DATABASE_URL"
```

> **သတိပေးချက်**: ဒီ setup က Claude ကို write access ပေးပါတယ်။ Read-only mode ကို မဖွင့်ရင် DBHub ရဲ့ `execute_sql` tool က `UPDATE`၊ `DELETE` နဲ့ `DROP` အပါအဝင် ရလာတဲ့ SQL မှန်သမျှကို run ပါတယ်။ Local ဒါမှမဟုတ် ပစ်လို့ရတဲ့ database ကို သုံးပါ၊ production ကို ဘယ်တော့မှ မသုံးပါနဲ့။

**Read-only setup (အကြံပြု):**

`SELECT` ပဲ run နိုင်တဲ့ database user တစ်ယောက် ဖန်တီးပါ (PostgreSQL နမူနာ):

```sql
CREATE ROLE claude_readonly LOGIN PASSWORD 'change-me';
GRANT CONNECT ON DATABASE mydb TO claude_readonly;
GRANT USAGE ON SCHEMA public TO claude_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO claude_readonly;
```

`dbhub.toml` ထဲမှာ read-only mode ကို ဖွင့်ပါ။ `--readonly` flag အဟောင်းက အလုပ်မလုပ်တော့ပါဘူး။ DBHub က `${DATABASE_URL}` ကို ကိုယ့် environment ကနေ ဖြည့်တာမို့ file ထဲမှာ credential မပါပါဘူး:

```toml
[[sources]]
id = "default"
dsn = "${DATABASE_URL}"

[[tools]]
name = "execute_sql"
source = "default"
readonly = true
```

ပြီးရင် `--dsn` ပေးမယ့်အစား DBHub ကို file ဆီ ညွှန်းပါ။ Claude Code က နာမည်တူ server ကို ဒုတိယ မထည့်တာမို့ အပေါ်မှာ ထည့်ခဲ့တဲ့ write-access `database` server ကို အရင် ဖယ်ပါ:

```bash
# အပေါ်မှာ ထည့်ခဲ့တဲ့ write-access server ကို အစားထိုးပါ
claude mcp remove database
export DATABASE_URL="postgresql://claude_readonly:change-me@localhost/mydb"
claude mcp add --transport stdio database -- npx -y @bytebase/dbhub \
  --config "$PWD/dbhub.toml"
```

Read-only mode က SQL text ကို filter လုပ်တာဖြစ်ပြီး အရင်က ကျော်လို့ရတဲ့ နည်းတွေ ရှိခဲ့တာမို့ (DBHub 0.22.6 မှာ ပြင်ခဲ့) ကိုယ့် data ကို တကယ်ကာကွယ်ပေးတာက `SELECT`-only user ပါ။ [DBHub read-only mode](https://dbhub.ai/tools/execute-sql#read-only-mode) ကို ကြည့်ပါ။

<a id="example-3-multi-mcp-workflow"></a>

### နမူနာ 3: Multi-MCP Workflow

**အခြေအနေ: နေ့စဉ် Report ထုတ်ခြင်း**

```markdown
# Daily Report Workflow using Multiple MCPs

## Setup
1. GitHub MCP - fetch PR metrics
2. Database MCP - query sales data
3. Slack MCP - post report
4. Filesystem MCP - save report

## Workflow

### Step 1: Fetch GitHub Data
/mcp__github__list_prs completed:true last:7days

Output:
- Total PRs: 42
- Average merge time: 2.3 hours
- Review turnaround: 1.1 hours

### Step 2: Query Database
SELECT COUNT(*) as sales, SUM(amount) as revenue
FROM orders
WHERE created_at > NOW() - INTERVAL '1 day'

Output:
- Sales: 247
- Revenue: $12,450

### Step 3: Generate Report
Combine data into HTML report

### Step 4: Save to Filesystem
Write report.html to /reports/

### Step 5: Post to Slack
Send summary to #daily-reports channel

Final Output:
✅ Report generated and posted
📊 47 PRs merged this week
💰 $12,450 in daily sales
```

**Setup**:
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_token"
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
export SLACK_BOT_TOKEN="your_slack_bot_token"
export SLACK_TEAM_ID="your_slack_team_id"
# MCP server တစ်ခုချင်းစီကို CLI နဲ့ ထည့်ပါ ဒါမှမဟုတ် .mcp.json ထဲမှာ configure လုပ်ပါ
```

<a id="example-4-filesystem-mcp-operations"></a>

### နမူနာ 4: Filesystem MCP လုပ်ဆောင်ချက်တွေ

**Configuration:**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "/home/user/projects"]
    }
  }
}
```

**သုံးလို့ရတဲ့ လုပ်ဆောင်ချက်တွေ:**

| လုပ်ဆောင်ချက် | Command | ရည်ရွယ်ချက် |
|-----------|---------|---------|
| File တွေ စာရင်းပြ | `ls ~/projects` | Directory content ကို ပြ |
| File ဖတ် | `cat src/main.ts` | File content ကို ဖတ် |
| File ရေး | `create docs/api.md` | File အသစ် ဖန်တီး |
| File ပြင် | `edit src/app.ts` | File ကို ပြင် |
| ရှာ | `grep "async function"` | File တွေထဲမှာ ရှာ |
| ဖျက် | `rm old-file.js` | File ကို ဖျက် |

**Setup**:
```bash
# CLI နဲ့ တိုက်ရိုက် ထည့်ပါ:
claude mcp add --transport stdio filesystem -- npx @modelcontextprotocol/server-filesystem /home/user/projects
```

<a id="mcp-vs-memory-decision-matrix"></a>

## MCP vs Memory: ဆုံးဖြတ်ချက် Matrix

```mermaid
graph TD
    A["Need external data?"]
    A -->|No| B["Use Memory"]
    A -->|Yes| C["Does it change frequently?"]
    C -->|No/Rarely| B
    C -->|Yes/Often| D["Use MCP"]

    B -->|Stores| E["Preferences<br/>Context<br/>History"]
    D -->|Accesses| F["Live APIs<br/>Databases<br/>Services"]

    style A fill:#fff3e0,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#fff3e0,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#e8f5e9,stroke:#333,color:#333
    style F fill:#e8f5e9,stroke:#333,color:#333
```

<a id="requestresponse-pattern"></a>

## Request/Response Pattern

```mermaid
sequenceDiagram
    participant App as Claude
    participant MCP as MCP Server
    participant DB as Database

    App->>MCP: Request: "SELECT * FROM users WHERE id=1"
    MCP->>DB: Execute query
    DB-->>MCP: Result set
    MCP-->>App: Return parsed data
    App->>App: Process result
    App->>App: Continue task

    Note over MCP,DB: Real-time access<br/>No caching
```

<a id="environment-variables"></a>

## Environment Variable တွေ

Sensitive credential တွေကို environment variable တွေထဲ သိမ်းပါ:

```bash
# ~/.bashrc ဒါမှမဟုတ် ~/.zshrc
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_xxxxxxxxxxxxx"
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
export SLACK_BOT_TOKEN="your-slack-bot-token"
export SLACK_TEAM_ID="T0000000000"
```

ပြီးရင် MCP config ထဲမှာ ကိုးကားပါ:

```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}"
  }
}
```

<a id="claude-as-mcp-server-claude-mcp-serve"></a>

## Claude ကို MCP Server အဖြစ် (`claude mcp serve`)

Claude Code ကိုယ်တိုင်က တခြား application တွေအတွက် MCP server အဖြစ် လုပ်ဆောင်နိုင်ပါတယ်။ ဒါကြောင့် ပြင်ပ tool တွေ၊ editor တွေနဲ့ automation system တွေက standard MCP protocol ကနေ Claude ရဲ့ capability တွေကို အသုံးချနိုင်ပါတယ်။

```bash
# Claude Code ကို stdio ပေါ်မှာ MCP server အဖြစ် စတင်ပါ
claude mcp serve
```

တခြား application တွေက stdio အခြေပြု MCP server ကို ချိတ်သလိုပဲ ဒီ server ကို ချိတ်နိုင်ပါတယ်။ ဥပမာ တခြား Claude Code instance တစ်ခုမှာ Claude Code ကို MCP server အဖြစ် ထည့်ဖို့:

```bash
claude mcp add --transport stdio claude-agent -- claude mcp serve
```

ဒါက Claude instance တစ်ခုက နောက်တစ်ခုကို orchestrate လုပ်တဲ့ multi-agent workflow တွေ တည်ဆောက်ဖို့ အသုံးဝင်ပါတယ်။

<a id="managed-mcp-configuration-enterprise"></a>

## Managed MCP Configuration (Enterprise)

Enterprise deployment တွေအတွက် IT administrator တွေက သီးခြား mechanism နှစ်ခုနဲ့ MCP server policy ကို ပြဋ္ဌာန်းပါတယ်: exclusive control နဲ့ ပုံသေ server အစုကို deploy လုပ်တဲ့ `managed-mcp.json` file နဲ့ configure လုပ်ထားတဲ့ server တွေထဲက ဘယ်ဟာ load လုပ်ခွင့်ရှိလဲ filter လုပ်တဲ့ `allowedMcpServers` / `deniedMcpServers` settings key တွေပါ။

**တည်နေရာ:**
- macOS: `/Library/Application Support/ClaudeCode/managed-mcp.json`
- Linux နဲ့ WSL: `/etc/claude-code/managed-mcp.json`
- Windows: `C:\Program Files\ClaudeCode\managed-mcp.json`

`managed-mcp.json` က project `.mcp.json` နဲ့ format အတူတူ — top-level `mcpServers` map — ကို သုံးပါတယ်။ Server တွေကို deploy လုပ်တာဖြစ်ပြီး filter မလုပ်ပါဘူး:

```json
{
  "mcpServers": {
    "example-remote": {
      "type": "http",
      "url": "https://mcp.example.com/mcp"
    },
    "company-internal": {
      "type": "stdio",
      "command": "/usr/local/bin/company-mcp-server",
      "args": ["--config", "/etc/company/mcp-config.json"]
    }
  }
}
```

စက်ပေါ်က user မှန်သမျှ ဒီ file ကို ဖတ်နိုင်တာမို့ `env` block ထဲမှာ credential ကို ဘယ်တော့မှ မထည့်ပါနဲ့။ အစား `${VAR}` expansion၊ OAuth ဒါမှမဟုတ် `headersHelper` ကို သုံးပါ။

> **မှတ်ချက် (v2.1.305):** `managed-mcp.json` ထဲက server တွေအတွက် `allowedMcpServers` entry မလိုပါဘူး။ Allowlist က managed server ကို `env` ပြင်ပမှာ `${VAR}` expansion သုံးမှသာ စစ်ပါတယ်၊ v2.1.305 မတိုင်ခင်က `env` ထဲမှာပဲ `${VAR}` သုံးတဲ့ server တွေကိုလည်း စစ်ခဲ့ပါတယ်။ အဲဒီလို server ကို ပိတ်ထားဖို့ `allowedMcpServers` ကို အားကိုးခဲ့ရင် upgrade လုပ်တာနဲ့ prompt မပါဘဲ load ဖြစ်သွားပါပြီ၊ အစား `deniedMcpServers` entry ထည့်ပါ။

**Filtering: allowlist တွေနဲ့ denylist တွေ**

`allowedMcpServers`၊ `deniedMcpServers` နဲ့ `allowAllClaudeAiMcps` တွေက **settings key တွေဖြစ်ပြီး `managed-mcp.json` ရဲ့ field တွေ မဟုတ်ပါဘူး**။ ပြဋ္ဌာန်းနိုင်ဖို့ managed settings source — server-managed settings၊ `managed-settings.json`၊ MDM profile ဒါမှမဟုတ် registry — ထဲမှာ ထည့်ပါ:

- `allowedMcpServers` -- ခွင့်ပြုထားတဲ့ server တွေရဲ့ allowlist။ Managed source အတူတူထဲမှာ `allowManagedMcpServersOnly: true` ကို တွဲ set လုပ်ပါ၊ မဟုတ်ရင် allowlist တွေက scope တိုင်းကနေ ပေါင်းပြီး user က ကိုယ့် allowlist ကို ချဲ့နိုင်ပါတယ်။
- `deniedMcpServers` -- block လုပ်ထားတဲ့ server တွေရဲ့ denylist။ ဘာပဲဖြစ်ဖြစ် scope တိုင်းကနေ ပေါင်းပါတယ်။
- `allowAllClaudeAiMcps` -- deploy လုပ်ထားတဲ့ `managed-mcp.json` နဲ့အတူ claude.ai cloud connector တွေကို load လုပ်ပါတယ် (v2.1.149+)။ Admin ထိန်းချုပ်တဲ့ policy tier တွေကနေပဲ ဖတ်ပါတယ်။

Entry တစ်ခုချင်းစီက key **တစ်ခုတည်း** ပါတဲ့ object ဖြစ်ပါတယ်:

| Key | ကိုက်တာ |
|-----|---------|
| `serverUrl` | Remote server URL၊ အတိအကျ ဒါမှမဟုတ် `*` wildcard တွေနဲ့ |
| `serverCommand` | stdio server ကို စတင်တဲ့ command နဲ့ argument အတိအကျ၊ array အဖြစ် — argument တိုင်း၊ အစဉ်အတိုင်း |
| `serverName` | User သတ်မှတ်တဲ့ label။ **အတိအကျ ကိုက်မှသာ၊ wildcard တွေကို expand မလုပ်ပါ** |

**Configuration နမူနာ:**

```json
{
  "allowedMcpServers": [
    { "serverUrl": "https://mcp.example.com/*" },
    { "serverCommand": ["/usr/local/bin/company-mcp-server", "--config", "/etc/company/mcp-config.json"] }
  ],
  "deniedMcpServers": [
    { "serverName": "untrusted-server" },
    { "serverUrl": "http://*" }
  ],
  "allowManagedMcpServersOnly": true
}
```

တတိယ managed setting ဖြစ်တဲ့ `managedMcpServers` (v2.1.259+) က အဖွဲ့အစည်းကို user တိုင်းအတွက် HTTP/SSE MCP server တွေ ပေးနိုင်စေပါတယ်။ Entry တွေက `.mcp.json` နဲ့ ပုံစံတူ သုံးပြီး run ရမယ့် command ကို ဖော်ပြတဲ့ entry တွေကို ကျော်ပါတယ်။

> **မှတ်ချက်:** `allowedMcpServers` နဲ့ `deniedMcpServers` နှစ်ခုလုံးက server တစ်ခုနဲ့ ကိုက်ရင် deny rule ကို ဦးစားပေးပါတယ်။

<a id="plugin-provided-mcp-servers"></a>

## Plugin က ပေးတဲ့ MCP Server တွေ

Plugin တွေက ကိုယ်ပိုင် MCP server တွေကို ထုပ်ပိုးနိုင်ပြီး plugin ကို install လုပ်တဲ့အခါ အလိုအလျောက် သုံးလို့ရပါတယ်။ Plugin က ပေးတဲ့ MCP server တွေကို နည်းနှစ်နည်းနဲ့ သတ်မှတ်နိုင်ပါတယ်:

1. **Standalone `.mcp.json`** -- Plugin root directory ထဲမှာ `.mcp.json` file ထားပါ
2. **`plugin.json` ထဲမှာ inline** -- Plugin manifest ထဲမှာ MCP server တွေကို တိုက်ရိုက် သတ်မှတ်ပါ

Plugin ရဲ့ installation directory နဲ့ relative ဖြစ်တဲ့ path တွေကို ကိုးကားဖို့ `${CLAUDE_PLUGIN_ROOT}` variable ကို သုံးပါ:

```json
{
  "mcpServers": {
    "plugin-tools": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/dist/mcp-server.js"],
      "env": {
        "CONFIG_PATH": "${CLAUDE_PLUGIN_ROOT}/config.json"
      }
    }
  }
}
```

<a id="subagent-scoped-mcp"></a>

## Subagent-Scoped MCP

MCP server တွေကို agent frontmatter ထဲမှာ `mcpServers:` key နဲ့ inline သတ်မှတ်ပြီး project တစ်ခုလုံးအစား subagent တစ်ခုတည်းကို scope လုပ်နိုင်ပါတယ်။ Workflow ထဲက တခြား agent တွေ မလိုတဲ့ MCP server တစ်ခုကို agent တစ်ခုက သုံးဖို့ လိုတဲ့အခါ အသုံးဝင်ပါတယ်။

```yaml
---
name: my-tool-agent
description: Uses my-tool for specialized operations
mcpServers:
  my-tool:
    type: http
    url: https://my-tool.example.com/mcp
---

You are an agent with access to my-tool for specialized operations.
```

Subagent-scoped MCP server တွေကို အဲဒီ agent ရဲ့ execution context အတွင်းမှာပဲ သုံးလို့ရပြီး parent ဒါမှမဟုတ် အဆင့်တူ (sibling) agent တွေနဲ့ share မလုပ်ပါဘူး။

<a id="mcp-output-limits"></a>

## MCP Output ကန့်သတ်ချက်တွေ

Context ပြည့်လျှံတာ ကာကွယ်ဖို့ Claude Code က MCP tool output ပေါ် ကန့်သတ်ချက်တွေ ပြဋ္ဌာန်းပါတယ်:

| ကန့်သတ်ချက် | Threshold | အပြုအမူ |
|-------|-----------|----------|
| **Warning** | 10,000 token | Output ကြီးတယ်ဆိုတဲ့ warning ကို ပြပါတယ် |
| **Default max** | 25,000 token | ပိုကြီးတဲ့ output ကို file ထဲ save လုပ်ပြီး conversation ထဲမှာ file path ကို ထည့်ပါတယ် |
| **Disk persistence** | 50,000 character | 50K character ကျော်တဲ့ tool result တွေကို disk ပေါ် persist လုပ်ပါတယ် |

အများဆုံး output limit ကို `MAX_MCP_OUTPUT_TOKENS` environment variable နဲ့ configure လုပ်နိုင်ပါတယ်:

```bash
# အများဆုံး output ကို 50,000 token အထိ တိုးပါ
export MAX_MCP_OUTPUT_TOKENS=50000
```

<a id="auto-backgrounding-long-running-tool-calls-v21212"></a>

## ကြာရှည်တဲ့ Tool Call တွေကို အလိုအလျောက် Background ပို့ခြင်း (v2.1.212)

2 မိနစ်ထက် ကြာတဲ့ MCP tool call တွေက background ကို အလိုအလျောက် ရွှေ့တာမို့ နှေးတဲ့ tool ကြောင့် session က ပိတ်ဆို့မနေဘဲ ဆက်သုံးလို့ရပါတယ်။ Threshold ကို configure လုပ်နိုင်ပြီး အပြုအမူကို `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` နဲ့ ချိန်ညှိ ဒါမှမဟုတ် ပိတ်နိုင်ပါတယ်:

```bash
# Auto-background threshold ကို 5 မိနစ် (300,000ms) လို့ ပြောင်းပါ
export CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=300000
```

အလိုအလျောက် background ပို့တာကို ပိတ်ဖို့ `0` လို့ set လုပ်ပါ၊ `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` က ဒါကို background command တွေ၊ background subagent တွေနဲ့အတူ ပိတ်ပါတယ်။ Call တစ်ခု ဘယ်လောက်ကြာ run နိုင်လဲ ကန့်သတ်ချင်ရင် server တစ်ခုချင်းစီမှာ millisecond နဲ့ `timeout` ကို ထည့်ပါ (wall-clock limit အတိအကျ)၊ ဒါမှမဟုတ် server အားလုံးအတွက် `MCP_TOOL_TIMEOUT` ကို set လုပ်ပါ (default က 28 နာရီလောက်)။

<a id="mcp-tasks-public-beta-v21304"></a>

### MCP Task တွေ (public beta, v2.1.304+)

MCP tasks extension ကို ထောက်ပံ့တဲ့ server က ကြာရှည်တဲ့ job ကို ကိုယ်တိုင် run နိုင်ပါတယ်: server က job ကို လက်ခံတာနဲ့ Claude ရဲ့ tool call က ပြန်လာပြီး footer မှာ `1 MCP task` လို အရေအတွက်ကို ပြကာ job ပြီးတဲ့အခါ Claude က ရလဒ်ကို ရပါတယ်။ `/tasks` မှာ `x` နဲ့ တစ်ခုကို ရပ်ပါ။ Remote server ပေါ်က task က ကိုယ်ထွက်သွားပြီးနောက်လည်း ဆက် run ပါတယ်၊ ပြန်လိုက်ကြည့်ဖို့ session အတူတူကို resume လုပ်ပါ။ Task တွေအတွက် protocol revision 2026-07-28၊ feature-flag fetching (ဒါကြောင့် Bedrock၊ Vertex၊ Foundry ဒါမှမဟုတ် telemetry ပိတ်ထားတာ မဖြစ်ရ) နဲ့ terminal CLI၊ Agent SDK ဒါမှမဟုတ် GitHub Actions session လိုပါတယ်။ Non-interactive run က Agent SDK ဒါမှမဟုတ် `claude -p --input-format stream-json` ကနေပဲ ရပြီး နှစ်ခုလုံးအတွက် `CLAUDE_AUTO_BACKGROUND_TASKS=1` လိုပါတယ် (ရိုးရိုး `claude -p "<prompt>"` က မရပါဘူး)။ VS Code နဲ့ desktop app က မရပါဘူး၊ subagent တွေက call တွေကလည်း task ဘယ်တော့မှ မဖြစ်ပါဘူး။ Task ရဲ့ ရလဒ်ကို Claude စောင့်စေချင်ရင် `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1` ကို set လုပ်ပါ (ဒါမှမဟုတ် MCP call တိုင်းကို စောင့်ဖို့ `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=0`)။

<a id="solving-context-bloat-with-code-execution"></a>

## Code Execution နဲ့ Context Bloat ကို ဖြေရှင်းခြင်း

MCP အသုံးပြုမှု ကြီးထွားလာတာနဲ့အမျှ tool ရာနဲ့ချီ ထောင်နဲ့ချီ ပါတဲ့ server ဒါဇင်နဲ့ချီကို ချိတ်တာက ကြီးမားတဲ့ စိန်ခေါ်မှု ဖြစ်လာပါတယ်: **context bloat**။ ဒါက scale ကြီးတဲ့ MCP ရဲ့ အကြီးဆုံး ပြဿနာလို့ ဆိုနိုင်ပြီး Anthropic ရဲ့ engineering team က ပြေပြစ်တဲ့ ဖြေရှင်းချက်တစ်ခု အဆိုပြုခဲ့ပါတယ် — tool call တွေကို တိုက်ရိုက်ခေါ်မယ့်အစား code execution ကို သုံးတာပါ။

> **Source**: [Code Execution with MCP: Building More Efficient Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) — Anthropic Engineering Blog

<a id="the-problem-two-sources-of-token-waste"></a>

### ပြဿနာ: Token ဖြုန်းတီးမှု အရင်းအမြစ် နှစ်ခု

**1. Tool definition တွေက context window ကို ဝန်ပိစေတယ်**

MCP client အများစုက tool definition အားလုံးကို အစကတည်းက load လုပ်ပါတယ်။ Tool ထောင်နဲ့ချီကို ချိတ်ထားရင် model က user ရဲ့ request ကို မဖတ်ရသေးခင်ကတည်းက token သိန်းနဲ့ချီကို process လုပ်ရပါတယ်။

**2. ကြားဖြတ် ရလဒ်တွေက token အပို စားတယ်**

ကြားဖြတ် tool result တိုင်းက model ရဲ့ context ကို ဖြတ်သွားပါတယ်။ Meeting transcript ကို Google Drive ကနေ Salesforce ဆီ လွှဲပြောင်းတာကို စဉ်းစားကြည့်ပါ — transcript အပြည့်က context ကို **နှစ်ကြိမ်** ဖြတ်သွားပါတယ်: ဖတ်တုန်း တစ်ကြိမ်နဲ့ ဦးတည်ရာဆီ ရေးတုန်း နောက်တစ်ကြိမ်။ 2 နာရီ meeting transcript က token 50,000+ အပို ဖြစ်နိုင်ပါတယ်။

```mermaid
graph LR
    A["Model"] -->|"Tool Call: getDocument"| B["MCP Server"]
    B -->|"Full transcript (50K tokens)"| A
    A -->|"Tool Call: updateRecord<br/>(re-sends full transcript)"| B
    B -->|"Confirmation"| A

    style A fill:#ffcdd2,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
```

<a id="the-solution-mcp-tools-as-code-apis"></a>

### ဖြေရှင်းချက်: MCP Tool တွေကို Code API အဖြစ်

Tool definition တွေနဲ့ ရလဒ်တွေကို context window ကနေ ဖြတ်ပို့မယ့်အစား agent က MCP tool တွေကို API အဖြစ် ခေါ်တဲ့ **code ကို ရေးပါတယ်**။ Code က sandboxed execution environment ထဲမှာ run ပြီး နောက်ဆုံး ရလဒ်ပဲ model ဆီ ပြန်လာပါတယ်။

```mermaid
graph LR
    A["Model"] -->|"Writes code"| B["Code Execution<br/>Environment"]
    B -->|"Calls tools directly"| C["MCP Servers"]
    C -->|"Data stays in<br/>execution env"| B
    B -->|"Only final result<br/>(minimal tokens)"| A

    style A fill:#c8e6c9,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#f3e5f5,stroke:#333,color:#333
```

<a id="how-it-works"></a>

#### ဘယ်လို အလုပ်လုပ်သလဲ

MCP tool တွေကို typed function တွေရဲ့ file tree အဖြစ် ပြပါတယ်:

```
servers/
├── google-drive/
│   ├── getDocument.ts
│   └── index.ts
├── salesforce/
│   ├── updateRecord.ts
│   └── index.ts
└── ...
```

Tool file တစ်ခုချင်းစီမှာ typed wrapper ပါပါတယ်:

```typescript
// ./servers/google-drive/getDocument.ts
import { callMCPTool } from "../../../client.js";

interface GetDocumentInput {
  documentId: string;
}

interface GetDocumentResponse {
  content: string;
}

export async function getDocument(
  input: GetDocumentInput
): Promise<GetDocumentResponse> {
  return callMCPTool<GetDocumentResponse>(
    'google_drive__get_document', input
  );
}
```

ပြီးရင် agent က tool တွေကို orchestrate လုပ်ဖို့ code ရေးပါတယ်:

```typescript
import * as gdrive from './servers/google-drive';
import * as salesforce from './servers/salesforce';

// Data က tool တွေကြား တိုက်ရိုက် စီးဆင်းပါတယ် — model ကို ဘယ်တော့မှ မဖြတ်ပါ
const transcript = (
  await gdrive.getDocument({ documentId: 'abc123' })
).content;

await salesforce.updateRecord({
  objectType: 'SalesMeeting',
  recordId: '00Q5f000001abcXYZ',
  data: { Notes: transcript }
});
```

**ရလဒ်: Token အသုံးပြုမှု ~150,000 ကနေ ~2,000 အထိ ကျသွားပါတယ် — 98.7% လျှော့ချမှု။**

<a id="key-benefits"></a>

### အဓိက အကျိုးကျေးဇူးတွေ

| အကျိုးကျေးဇူး | ဖော်ပြချက် |
|---------|-------------|
| **Progressive Disclosure** | Tool အားလုံးကို အစကတည်းက မ load ဘဲ agent က filesystem ကို ရှာကြည့်ပြီး လိုတဲ့ tool definition တွေကိုပဲ load လုပ်ပါတယ် |
| **Context ချွေတာတဲ့ ရလဒ်တွေ** | Data ကို model ဆီ မပြန်ခင် execution environment ထဲမှာ filter/transform လုပ်ပါတယ် |
| **အားကောင်းတဲ့ Control Flow** | Loop၊ conditional နဲ့ error handling တွေက model ကို အသွားအပြန် မဖြတ်ဘဲ code ထဲမှာ run ပါတယ် |
| **Privacy ထိန်းသိမ်းမှု** | ကြားဖြတ် data (PII၊ sensitive record တွေ) က execution environment ထဲမှာပဲ ရှိပြီး model context ထဲ ဘယ်တော့မှ မဝင်ပါ |
| **State Persistence** | Agent တွေက ကြားဖြတ် ရလဒ်တွေကို file တွေထဲ save လုပ်ပြီး ပြန်သုံးလို့ရတဲ့ skill function တွေ တည်ဆောက်နိုင်ပါတယ် |

<a id="example-filtering-large-datasets"></a>

#### နမူနာ: ကြီးမားတဲ့ Dataset တွေကို Filter လုပ်ခြင်း

```typescript
// Code execution မပါဘဲ — row 10,000 အားလုံး context ကို ဖြတ်သွားပါတယ်
// TOOL CALL: gdrive.getSheet(sheetId: 'abc123')
//   -> context ထဲမှာ row 10,000 ပြန်ပေးပါတယ်

// Code execution နဲ့ — execution environment ထဲမှာ filter လုပ်ပါတယ်
const allRows = await gdrive.getSheet({ sheetId: 'abc123' });
const pendingOrders = allRows.filter(
  row => row["Status"] === 'pending'
);
console.log(`Found ${pendingOrders.length} pending orders`);
console.log(pendingOrders.slice(0, 5)); // Row 5 ခုပဲ model ဆီ ရောက်ပါတယ်
```

<a id="example-loop-without-round-tripping"></a>

#### နမူနာ: အသွားအပြန် မလုပ်ဘဲ Loop

```typescript
// Deployment notification ကို poll လုပ်ပါ — code ထဲမှာ အပြည့် run ပါတယ်
let found = false;
while (!found) {
  const messages = await slack.getChannelHistory({
    channel: 'C123456'
  });
  found = messages.some(
    m => m.text.includes('deployment complete')
  );
  if (!found) await new Promise(r => setTimeout(r, 5000));
}
console.log('Deployment notification received');
```

<a id="trade-offs-to-consider"></a>

### ထည့်သွင်းစဉ်းစားရမယ့် Trade-off တွေ

Code execution က ကိုယ်ပိုင် ရှုပ်ထွေးမှုကို ယူလာပါတယ်။ Agent ထုတ်ပေးတဲ့ code ကို run ဖို့ ဒါတွေ လိုပါတယ်:

- သင့်တော်တဲ့ resource limit တွေပါတဲ့ **လုံခြုံတဲ့ sandboxed execution environment**
- Execute လုပ်တဲ့ code ကို **monitoring နဲ့ logging** လုပ်ခြင်း
- Tool call တိုက်ရိုက်ခေါ်တာနဲ့ နှိုင်းယှဉ်ရင် အပို **infrastructure overhead**

အကျိုးကျေးဇူးတွေ — token ကုန်ကျစရိတ် လျှော့ချမှု၊ latency နည်းမှု၊ tool ပေါင်းစပ်မှု ပိုကောင်းမှု — ကို ဒီ implementation ကုန်ကျစရိတ်တွေနဲ့ ချိန်ဆသင့်ပါတယ်။ MCP server အနည်းငယ်ပဲ ရှိတဲ့ agent တွေအတွက် tool call တိုက်ရိုက်ခေါ်တာက ပိုရိုးရှင်းနိုင်ပါတယ်။ Scale ကြီးတဲ့ agent တွေ (server ဒါဇင်နဲ့ချီ၊ tool ရာနဲ့ချီ) အတွက်တော့ code execution က သိသိသာသာ တိုးတက်မှု ဖြစ်ပါတယ်။

<a id="mcporter-a-runtime-for-mcp-tool-composition"></a>

### MCPorter: MCP Tool ပေါင်းစပ်မှုအတွက် Runtime

[MCPorter](https://github.com/steipete/mcporter) က boilerplate မလိုဘဲ MCP server တွေကို ခေါ်တာကို လက်တွေ့ကျစေတဲ့ TypeScript runtime နဲ့ CLI toolkit ဖြစ်ပါတယ် — tool တွေကို ရွေးချယ်ထုတ်ပြခြင်းနဲ့ typed wrapper တွေကနေ context bloat ကို လျှော့ချဖို့ ကူညီပါတယ်။

**ဘာကို ဖြေရှင်းသလဲ:** MCP server အားလုံးက tool definition အားလုံးကို အစကတည်းက load လုပ်မယ့်အစား MCPorter က သီးသန့် tool တွေကို on demand ရှာ၊ စစ်ပြီး ခေါ်နိုင်စေတာမို့ context ကို ပေါ့ပါးအောင် ထားပေးပါတယ်။

**အဓိက feature တွေ:**

| Feature | ဖော်ပြချက် |
|---------|-------------|
| **Zero-config discovery** | Cursor၊ Claude၊ Codex ဒါမှမဟုတ် local config တွေကနေ MCP server တွေကို အလိုအလျောက် ရှာတွေ့ပါတယ် |
| **Typed tool client တွေ** | `mcporter emit-ts` က `.d.ts` interface တွေနဲ့ အသင့် run လို့ရတဲ့ wrapper တွေကို ထုတ်ပေးပါတယ် |
| **ပေါင်းစပ်လို့ရတဲ့ API** | `createServerProxy()` က tool တွေကို `.text()`၊ `.json()`၊ `.markdown()` helper တွေပါတဲ့ camelCase method တွေအဖြစ် ထုတ်ပေးပါတယ် |
| **CLI generation** | `mcporter generate-cli` က MCP server မှန်သမျှကို `--include-tools` / `--exclude-tools` filtering ပါတဲ့ standalone CLI အဖြစ် ပြောင်းပေးပါတယ် |
| **Parameter ဖျောက်ခြင်း** | ရွေးချယ်စရာ parameter တွေကို default အရ ဖျောက်ထားတာမို့ schema စကားများမှု လျော့ပါတယ် |

**Installation:**

```bash
npx mcporter list          # Install မလို — server တွေကို ချက်ချင်း ရှာပါ
pnpm add mcporter          # Project ထဲ ထည့်ပါ
brew install steipete/tap/mcporter  # Homebrew နဲ့ macOS
```

**နမူနာ — TypeScript မှာ tool တွေ ပေါင်းစပ်ခြင်း:**

```typescript
import { createRuntime, createServerProxy } from "mcporter";

const runtime = await createRuntime();
const gdrive = createServerProxy(runtime, "google-drive");
const salesforce = createServerProxy(runtime, "salesforce");

// Data က model context ကို မဖြတ်ဘဲ tool တွေကြား စီးဆင်းပါတယ်
const doc = await gdrive.getDocument({ documentId: "abc123" });
await salesforce.updateRecord({
  objectType: "SalesMeeting",
  recordId: "00Q5f000001abcXYZ",
  data: { Notes: doc.text() }
});
```

**နမူနာ — CLI tool call:**

```bash
# သီးသန့် tool ကို တိုက်ရိုက် ခေါ်ပါ
npx mcporter call linear.create_comment issueId:ENG-123 body:'Looks good!'

# သုံးလို့ရတဲ့ server တွေနဲ့ tool တွေကို စာရင်းပြပါ
npx mcporter list
```

MCPorter က MCP tool တွေကို typed API အဖြစ် ခေါ်ဖို့ runtime infrastructure ကို ပေးပြီး အထက်မှာ ဖော်ပြခဲ့တဲ့ code-execution နည်းလမ်းကို ဖြည့်ပေးပါတယ် — ကြားဖြတ် data ကို model context ပြင်ပမှာ ထားဖို့ လွယ်ကူစေပါတယ်။

<a id="best-practices"></a>

## အကောင်းဆုံး လေ့ကျင့်မှုတွေ

<a id="security-considerations"></a>

### လုံခြုံရေး ထည့်သွင်းစဉ်းစားရမယ့် အချက်တွေ

<a id="dos-"></a>

#### လုပ်သင့်တာတွေ ✅
- Credential အားလုံးအတွက် environment variable တွေ သုံးပါ
- Token နဲ့ API key တွေကို ပုံမှန် rotate လုပ်ပါ (လစဉ် အကြံပြု)
- ဖြစ်နိုင်ရင် read-only token တွေ သုံးပါ
- MCP server access scope ကို အနည်းဆုံး လိုအပ်တာအထိ ကန့်သတ်ပါ
- MCP server အသုံးပြုမှုနဲ့ access log တွေကို စောင့်ကြည့်ပါ
- ရနိုင်ရင် ပြင်ပ service တွေအတွက် OAuth သုံးပါ
- MCP request တွေမှာ rate limiting ကို implement လုပ်ပါ
- Production မှာ မသုံးခင် MCP connection တွေကို စမ်းသပ်ပါ
- Active MCP connection အားလုံးကို document လုပ်ပါ
- MCP server package တွေကို update ဖြစ်အောင် ထားပါ

<a id="donts-"></a>

#### မလုပ်သင့်တာတွေ ❌
- Config file တွေထဲမှာ credential တွေ hardcode မလုပ်ပါနဲ့
- Token ဒါမှမဟုတ် secret တွေကို git ထဲ commit မလုပ်ပါနဲ့
- Team chat ဒါမှမဟုတ် email တွေထဲမှာ token တွေ မ share ပါနဲ့
- Team project တွေအတွက် ကိုယ်ပိုင် token တွေ မသုံးပါနဲ့
- မလိုအပ်တဲ့ permission တွေ မပေးပါနဲ့
- Authentication error တွေကို လျစ်လျူမရှုပါနဲ့
- MCP endpoint တွေကို အများပြည်သူဆီ မဖွင့်ပါနဲ့
- MCP server တွေကို root/admin privilege နဲ့ မ run ပါနဲ့
- Sensitive data ကို log တွေထဲ cache မလုပ်ပါနဲ့
- Authentication mechanism တွေကို မပိတ်ပါနဲ့

<a id="configuration-best-practices"></a>

### Configuration အကောင်းဆုံး လေ့ကျင့်မှုတွေ

1. **Version Control**: `.mcp.json` ကို git ထဲ ထားပေမဲ့ secret တွေအတွက် environment variable တွေ သုံးပါ
2. **Least Privilege**: MCP server တစ်ခုချင်းစီအတွက် လိုအပ်တဲ့ အနည်းဆုံး permission ကိုပဲ ပေးပါ
3. **Isolation**: ဖြစ်နိုင်ရင် MCP server မတူတာတွေကို သီးခြား process တွေမှာ run ပါ
4. **Monitoring**: Audit trail အတွက် MCP request နဲ့ error အားလုံးကို log လုပ်ပါ
5. **Testing**: Production ကို deploy မလုပ်ခင် MCP configuration အားလုံးကို စမ်းသပ်ပါ

<a id="performance-tips"></a>

### Performance အကြံပြုချက်တွေ

- မကြာခဏ ရယူတဲ့ data ကို application အဆင့်မှာ cache လုပ်ပါ
- Data လွှဲပြောင်းမှု လျော့အောင် တိကျတဲ့ MCP query တွေ သုံးပါ
- MCP လုပ်ဆောင်ချက်တွေရဲ့ response time ကို စောင့်ကြည့်ပါ
- ပြင်ပ API တွေအတွက် rate limiting ကို စဉ်းစားပါ
- လုပ်ဆောင်ချက် အများအပြား လုပ်တဲ့အခါ batching ကို သုံးပါ

<a id="installation-instructions"></a>

## Install လုပ်ဖို့ လမ်းညွှန်ချက်တွေ

<a id="prerequisites"></a>

### ကြိုတင်လိုအပ်ချက်တွေ
- Node.js နဲ့ npm install လုပ်ထားခြင်း
- Claude Code CLI install လုပ်ထားခြင်း
- ပြင်ပ service တွေအတွက် API token/credential တွေ

<a id="step-by-step-setup"></a>

### အဆင့်ဆင့် Setup

1. **CLI နဲ့ ပထမဆုံး MCP server ကို ထည့်ပါ** (နမူနာ: GitHub):
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

   ဒါမှမဟုတ် project root မှာ `.mcp.json` file တစ်ခု ဖန်တီးပါ:
```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```

2. **Environment variable တွေ set လုပ်ပါ:**
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_personal_access_token"
```

3. **Connection ကို စမ်းသပ်ပါ:**
```bash
claude /mcp
```

4. **MCP tool တွေကို သုံးပါ:**
```bash
/mcp__github__list_prs
/mcp__github__create_issue "Title" "Description"
```

<a id="installation-for-specific-services"></a>

### သီးသန့် Service တွေအတွက် Installation

**GitHub MCP:**
```bash
npm install -g @modelcontextprotocol/server-github
```

**Database MCP:**
```bash
npm install -g @bytebase/dbhub
```

**Filesystem MCP:**
```bash
npm install -g @modelcontextprotocol/server-filesystem
```

**Slack MCP (deprecated package):**
```bash
npm install -g @modelcontextprotocol/server-slack
```

<a id="troubleshooting"></a>

## Troubleshooting

<a id="start-with-the-error-output-v21219"></a>

### Error Output ကနေ စပါ (v2.1.219+)

Server က မချိတ်ရင် ဘာမှ မပြောင်းခင် `claude mcp list` (ဒါမှမဟုတ် session အတွင်းမှာ `/mcp`) ကို run ပါ။ Claude Code က fail ဖြစ်နေတဲ့ server ဘေးမှာ **HTTP status code နဲ့ server ရဲ့ error text** ကို print ထုတ်ပေးပါပြီ၊ ဒါကြောင့် ယေဘုယျ "failed to connect" အစား `401 Unauthorized` ဒါမှမဟုတ် `404 Not Found` ကို ရပါတယ်:

```bash
# Connection status နဲ့ fail ဖြစ်တာတွေအတွက် HTTP status နဲ့ error text ကို ပြပါတယ်
claude mcp list
```

Status ကို အရင်ဖတ်ပါ — ဘယ် fix က သက်ဆိုင်လဲ ပြောပြပါတယ်:

- `401` / `403` → credential မှားနေ ဒါမှမဟုတ် သက်တမ်းကုန်နေ၊ `claude mcp login <name>` နဲ့ ပြန် authenticate လုပ်ပါ
- `404` → URL မှားနေ (`/mcp` ဒါမှမဟုတ် `/sse` path suffix ပျောက်နေတာက အဖြစ်များတဲ့ အကြောင်းရင်း)
- `5xx` / timeout → remote server down နေ၊ [Connection Timeout](#connection-timeout) ကို ကြည့်ပါ

<a id="hidden-whitespace-in-config-values-v21219"></a>

### Config Value တွေထဲက မမြင်ရတဲ့ Whitespace (v2.1.219+)

MCP config value မှာ **ရှေ့ ဒါမှမဟုတ် နောက်က whitespace** ပါရင် Claude Code က သတိပေးပါတယ်။ ဒါက auth fail ဖြစ်ရတဲ့ အဖြစ်များပြီး သတိထားမိခဲတဲ့ အကြောင်းရင်းပါ: browser ဒါမှမဟုတ် chat message ကနေ copy-paste လုပ်ထားတဲ့ token မှာ နောက်က space ဒါမှမဟုတ် newline ပါလာတတ်ပြီး `Authorization` header ထဲ ဒီအတိုင်း ပို့သွားကာ invalid credential အဖြစ် fail ဖြစ်ပါတယ်။

ဒီ warning ကို မြင်ရင် `.mcp.json` ထဲက value (ဒါမှမဟုတ် အဲဒါ expand လုပ်တဲ့ env var) ကို ပြန်စစ်ပြီး ဖြတ်ပါ:

```bash
# Delimiter တွေကြားမှာ မမြင်ရတဲ့ ရှေ့/နောက် whitespace ကို ပြပါတယ်
printf '[%s]\n' "$GITHUB_PERSONAL_ACCESS_TOKEN"
```

<a id="skipped-servers-in-headless-runs-v21219"></a>

### Headless Run တွေမှာ ကျော်ခဲ့တဲ့ Server တွေ (v2.1.219+)

`--mcp-config` နဲ့ ပေးထားပြီး config validation fail ဖြစ်တဲ့ server တွေကို run ကို ရပ်မပစ်ဘဲ **ကျော်ပါတယ်**၊ ဒါကြောင့် headless script က tool တစ်ဝက် ပျောက်နေရင်တောင် အလုပ်လုပ်နေသလို ထင်ရနိုင်ပါတယ်။ Claude Code က ဘယ်ဟာတွေ ကျော်ခဲ့လဲ report လုပ်ပါပြီ:

- **Headless / `-p` run တွေ**: stream-json `init` event မှာ ကျော်ခဲ့တဲ့ entry တိုင်းကို စာရင်းပြတဲ့ `mcp_server_errors` field ပါပါတယ်။ Run ရဲ့ output ကို မယုံခင် ဒါကို စစ်ပါ။
- **Interactive terminal run တွေ**: ပြဿနာ အတူတူကို session စတဲ့အခါ startup warning အဖြစ် print ထုတ်ပါတယ်။

```bash
# Headless run မှာ ကျော်ခဲ့တဲ့ --mcp-config entry တွေကို စစ်ပါ
claude -p "list my tools" --mcp-config ./servers.json \
  --output-format stream-json --verbose \
  | jq -r 'select(.type == "system" and .subtype == "init") | .mcp_server_errors'
```

<a id="mcp-server-not-found"></a>

### MCP Server ကို မတွေ့ဘူး
```bash
# MCP server install လုပ်ထားလား စစ်ပါ
npm list -g @modelcontextprotocol/server-github

# မရှိရင် install လုပ်ပါ
npm install -g @modelcontextprotocol/server-github
```

<a id="authentication-failed"></a>

### Authentication Fail ဖြစ်တယ်
```bash
# Environment variable set လုပ်ထားလား စစ်ပါ
echo $GITHUB_PERSONAL_ACCESS_TOKEN

# လိုရင် ပြန် export လုပ်ပါ
export GITHUB_PERSONAL_ACCESS_TOKEN="your_token"

# Token မှာ မှန်ကန်တဲ့ permission ရှိလား စစ်ပါ
# GitHub token scope တွေကို ဒီမှာ စစ်ပါ: https://github.com/settings/tokens
```

<a id="connection-timeout"></a>

### Connection Timeout
- Network connectivity ကို စစ်ပါ: `ping api.github.com`
- API endpoint ကို ရယူလို့ရလား စစ်ပါ
- API ရဲ့ rate limit တွေကို စစ်ပါ
- Config entry ထဲမှာ server ရဲ့ `timeout` (millisecond) ကို မြှင့်ပါ၊ ဒါမှမဟုတ် server အားလုံးအတွက် `MCP_TOOL_TIMEOUT` ကို မြှင့်ပါ
- Firewall ဒါမှမဟုတ် proxy ပြဿနာတွေ ရှိမရှိ စစ်ပါ

<a id="mcp-server-crashes"></a>

### MCP Server Crash ဖြစ်တယ်
- MCP server log တွေကို စစ်ပါ: `~/.claude/logs/`
- Environment variable အားလုံး set လုပ်ထားလား စစ်ပါ
- File permission မှန်ကန်ကြောင်း သေချာပါစေ
- MCP server package ကို ပြန် install လုပ်ကြည့်ပါ
- Port အတူတူမှာ conflict ဖြစ်နေတဲ့ process တွေ ရှိမရှိ စစ်ပါ

<a id="related-concepts"></a>

## ဆက်စပ် Concept တွေ

<a id="memory-vs-mcp"></a>

### Memory vs MCP
- **Memory**: Persistent၊ မပြောင်းလဲတဲ့ data တွေကို သိမ်းပါတယ် (preference၊ context၊ history)
- **MCP**: Live၊ ပြောင်းလဲနေတဲ့ data တွေကို ရယူပါတယ် (API၊ database၊ real-time service)

<a id="when-to-use-each"></a>

### တစ်ခုချင်းစီကို ဘယ်အချိန်သုံးမလဲ
- **Memory ကို သုံးပါ**: User preference တွေ၊ conversation history၊ သင်ယူထားတဲ့ context
- **MCP ကို သုံးပါ**: လက်ရှိ GitHub issue တွေ၊ live database query တွေ၊ real-time data

<a id="integration-with-other-claude-features"></a>

### တခြား Claude Feature တွေနဲ့ ပေါင်းစပ်ခြင်း
- Context ကြွယ်ဝအောင် MCP ကို Memory နဲ့ ပေါင်းသုံးပါ
- ပိုကောင်းတဲ့ reasoning အတွက် prompt တွေထဲမှာ MCP tool တွေ သုံးပါ
- ရှုပ်ထွေးတဲ့ workflow တွေအတွက် MCP အများအပြားကို အသုံးချပါ

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- [Official MCP Documentation](https://code.claude.com/docs/en/mcp)
- [MCP Protocol Specification](https://modelcontextprotocol.io/specification)
- [MCP GitHub Repository](https://github.com/modelcontextprotocol/servers)
- [Available MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCPorter](https://github.com/steipete/mcporter) — Boilerplate မလိုဘဲ MCP server တွေကို ခေါ်ဖို့ TypeScript runtime & CLI
- [Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) — Context bloat ကို ဖြေရှင်းခြင်းအကြောင်း Anthropic ရဲ့ engineering blog
- [Claude Code CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Claude API Documentation](https://docs.anthropic.com)

---

**Last Updated**: November 1, 2026
**Claude Code Version**: 2.1.316
**Sources**:
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/managed-mcp
- https://code.claude.com/docs/en/changelog
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/mcp#configure-tool-search
- https://code.claude.com/docs/en/env-vars
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://github.com/anthropics/claude-code/releases/tag/v2.1.296
- https://code.claude.com/docs/en/mcp#tool-search-for-mcp-server-authors
- https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/changelog#2-1-305
- https://code.claude.com/docs/en/mcp#tool-search-through-an-llm-gateway
- https://code.claude.com/docs/en/managed-mcp#how-allowlists-and-denylists-apply-to-the-managed-set
- https://code.claude.com/docs/en/mcp#mcp-tasks-that-run-on-the-server
- https://code.claude.com/docs/en/mcp#what-a-call-needs-to-become-an-mcp-task
- https://code.claude.com/docs/en/mcp#make-claude-wait-for-the-result-of-an-mcp-task
- https://code.claude.com/docs/en/mcp#automatic-backgrounding-of-long-tool-calls
- https://code.claude.com/docs/en/mcp#time-limits-on-mcp-tool-calls
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/mcp#mark-tools-that-are-safe-to-call-twice
- https://code.claude.com/docs/en/mcp#variables-set-to-an-empty-string
- https://code.claude.com/docs/en/mcp#managing-your-servers
- https://code.claude.com/docs/en/mcp#server-status
- https://code.claude.com/docs/en/errors#mcp-server-rejected-the-elicitation-capability
- https://code.claude.com/docs/en/mcp#elicitation-modes-claude-code-declares
- https://code.claude.com/docs/en/mcp#use-oauth-with-a-server-behind-an-authenticating-proxy
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
