<!-- i18n-source: 07-plugins/README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="claude-code-plugins"></a>

# Claude Code Plugins

ဒီ folder မှာ Claude Code feature အများအပြားကို install လုပ်လို့ရတဲ့ တစ်စုတစ်စည်းတည်း package တွေအဖြစ် စုစည်းထားတဲ့ plugin နမူနာ အပြည့်အစုံတွေ ပါပါတယ်။

<a id="overview"></a>

## အကျဉ်းချုပ်

Claude Code Plugin တွေဆိုတာ command တစ်ခုတည်းနဲ့ install လုပ်လို့ရတဲ့ customization (slash command၊ subagent၊ MCP server နဲ့ hook) တွေကို စုစည်းထားတဲ့ collection တွေ ဖြစ်ပါတယ်။ အမြင့်ဆုံးအဆင့် extension နည်းလမ်း ဖြစ်ပြီး feature အများအပြားကို တစ်စုတစ်စည်းတည်း၊ မျှဝေလို့ရတဲ့ package တွေအဖြစ် ပေါင်းစပ်ပေးပါတယ်။

<a id="plugin-architecture"></a>

## Plugin ဖွဲ့စည်းပုံ

```mermaid
graph TB
    A["Plugin"]
    B["Slash Commands"]
    C["Subagents"]
    D["MCP Servers"]
    E["Hooks"]
    F["Configuration"]

    A -->|စုစည်း| B
    A -->|စုစည်း| C
    A -->|စုစည်း| D
    A -->|စုစည်း| E
    A -->|စုစည်း| F
```

<a id="plugin-loading-process"></a>

## Plugin Load လုပ်ပုံ

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant Plugin as Plugin Marketplace
    participant Install as Installation
    participant SlashCmds as Slash Commands
    participant Subagents
    participant MCPServers as MCP Servers
    participant Hooks
    participant Tools as Configured Tools

    User->>Claude: claude --plugin-dir ./07-plugins/pr-review
    Claude->>Plugin: Plugin manifest ကို download လုပ်ပါတယ်
    Plugin-->>Claude: Plugin definition ကို ပြန်ပေးပါတယ်
    Claude->>Install: Component တွေကို ထုတ်ယူပါတယ်
    Install->>SlashCmds: Configure
    Install->>Subagents: Configure
    Install->>MCPServers: Configure
    Install->>Hooks: Configure
    SlashCmds-->>Tools: သုံးဖို့ အသင့်
    Subagents-->>Tools: သုံးဖို့ အသင့်
    MCPServers-->>Tools: သုံးဖို့ အသင့်
    Hooks-->>Tools: သုံးဖို့ အသင့်
    Tools-->>Claude: Plugin install ပြီးပါပြီ ✅
```

> **Marketplace မလိုပါ (v2.1.157+)**: `.claude/skills` directory တွေထဲမှာ ထားတဲ့ plugin တွေက အခု marketplace မလိုဘဲ အလိုအလျောက် load ဖြစ်ပါတယ်။ အသစ်တစ်ခုကို `claude plugin init <name>` နဲ့ scaffold လုပ်ပါ၊ ဒါက `~/.claude/skills/<name>/` (user-global) မှာ ဖန်တီးပြီး နောက် session မှာ `<name>@skills-dir` အဖြစ် အလိုအလျောက် load လုပ်ပါတယ်။ Managed settings က skills-directory plugin တွေကို block လုပ်နိုင်ပါတယ်: `strictPluginOnlyCustomization` က allowlist မှာ `{ "source": "skills-dir" }` entry ရှိနေရင်တောင် အဲဒါတွေကို ရပ်ပြီး အဲဒီ entry မပါတဲ့ marketplace allowlist ကလည်း ရပ်ပါတယ်။ Block ခံရတဲ့ folder က `/plugin` ဒါမှမဟုတ် `claude plugin list` မှာ plugin ရော error ရော မပြပါဘူး။

<a id="plugin-types--distribution"></a>

## Plugin အမျိုးအစားတွေနဲ့ ဖြန့်ဝေမှု

| အမျိုးအစား | Scope | မျှဝေပုံ | တာဝန်ရှိသူ | နမူနာ |
|------|-------|--------|-----------|----------|
| Official | Global | User အားလုံး | Anthropic | PR Review, Security Guidance |
| Community | Public | User အားလုံး | Community | DevOps, Data Science |
| Organization | Internal | Team member တွေ | Company | Internal standard တွေ၊ tool တွေ |
| Personal | Individual | User တစ်ဦးတည်း | Developer | စိတ်ကြိုက် workflow တွေ |

<a id="plugin-definition-structure"></a>

## Plugin Definition ဖွဲ့စည်းပုံ

Plugin manifest က `.claude-plugin/plugin.json` ထဲမှာ JSON format ကို သုံးပါတယ်:

```json
{
  "name": "my-first-plugin",
  "description": "A greeting plugin",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  },
  "homepage": "https://example.com",
  "repository": "https://github.com/user/repo",
  "license": "MIT"
}
```

အဲဒီ identity field တွေအပြင် manifest က default folder တွေမဟုတ်တဲ့ တခြားနေရာမှာရှိတဲ့ component တွေဆီ Claude Code ကို ညွှန်ပြနိုင်ပြီး discovery နဲ့ dependency metadata တွေကိုလည်း ထည့်ထားနိုင်ပါတယ်:

| Field | Type | ရှင်းလင်းချက် |
|-------|------|-------------|
| `workflows` | string \| array | စိတ်ကြိုက် [workflow](https://code.claude.com/docs/en/workflows) script file တွေ ဒါမှမဟုတ် directory တွေ (default `workflows/` ကို အစားထိုးပါတယ်) |
| `outputStyles` | string \| array | စိတ်ကြိုက် output style file တွေ ဒါမှမဟုတ် directory တွေ (default `output-styles/` ကို အစားထိုးပါတယ်) |
| `lspServers` | string \| array \| object | Code intelligence အတွက် LSP server တွေ — go to definition၊ find references၊ diagnostics။ အများအားဖြင့် `"./.lsp.json"`။ [LSP server configuration](#lsp-server-configuration) ကို ကြည့်ပါ |
| `channels` | array | Message injection အတွက် channel declaration တွေ (Telegram၊ Slack၊ Discord ပုံစံ) |
| `dependencies` | array | ဒီ plugin လိုအပ်တဲ့ တခြား plugin တွေ၊ semver version constraint တွေနဲ့ ထည့်ချင်လည်း ရပါတယ် |
| `engines` | object | `engines["claude-code"]` က plugin ထောက်ပံ့တဲ့ Claude Code version range ကို ဖော်ပြပါတယ်။ Claude Code က အဲဒီ range ပြင်ပမှာ plugin ကို install၊ update ဒါမှမဟုတ် load မလုပ်ပါဘူး၊ install နဲ့ update က ကိုက်ညီတဲ့ အသစ်ဆုံး plugin version ကို ရွေးပါတယ် (v2.1.323၊ changelog ကနေ ယူထားတာဖြစ်ပြီး manifest reference မှာ မပါသေးပါ) |
| `keywords` | array | Marketplace တွေကို browse နဲ့ ရှာဖွေတဲ့အခါ သုံးတဲ့ discovery tag တွေ |
| `metadata` | object | Entitlement ဒါမှမဟုတ် catalog field တွေလို ကိုယ်ပိုင် data အတွက် free-form object |
| `experimental.themes` | string \| array | Color theme file တွေ ဒါမှမဟုတ် directory တွေ (default `themes/` ကို အစားထိုးပါတယ်) |
| `experimental.monitors` | string \| array | Plugin active ဖြစ်တဲ့အခါ အလိုအလျောက် စတင်တဲ့ [Background Monitor](#background-monitors-v21105) configuration တွေ |

<a id="plugin-structure-example"></a>

## Plugin ဖွဲ့စည်းပုံ နမူနာ

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Manifest (name, description, version, author)
├── commands/             # Markdown file အဖြစ် skill တွေ
│   ├── task-1.md
│   ├── task-2.md
│   └── workflows/
├── agents/               # စိတ်ကြိုက် agent definition တွေ
│   ├── specialist-1.md
│   ├── specialist-2.md
│   └── configs/
├── skills/               # SKILL.md file တွေပါတဲ့ Agent Skill တွေ
│   ├── skill-1/
│   │   └── SKILL.md
│   └── skill-2/
│       └── SKILL.md
├── hooks/                # hooks.json ထဲက event handler တွေ
│   └── hooks.json
├── .mcp.json             # MCP server configuration တွေ
├── .lsp.json             # Code intelligence အတွက် LSP server configuration တွေ
├── bin/                  # Plugin enable ဖြစ်နေစဉ် Bash tool ရဲ့ PATH ထဲ ထည့်ပေးတဲ့ executable တွေ (unsandboxed PowerShell command တွေကလည်း ရှာတွေ့ပါတယ်၊ v2.1.302)
├── settings.json         # Plugin enable ဖြစ်တဲ့အခါ သုံးတဲ့ default settings (`agent` key တစ်ခုပဲ အသက်ဝင်ပြီး အဲဒီ key က v2.1.323 ကစပြီး deprecated ဖြစ်ပါတယ်)
├── themes/               # မထည့်လည်းရ: စိတ်ကြိုက် Claude Code theme တွေ ထည့်ပေးခြင်း (v2.1.118+)
├── templates/
│   └── issue-template.md
├── scripts/
│   ├── helper-1.sh
│   └── helper-2.py
├── docs/
│   ├── README.md
│   └── USAGE.md
└── tests/
    └── plugin.test.js
```

> **မှတ်ချက်**: `commands/` က **legacy** ဖြစ်ပါတယ်။ တရားဝင် လမ်းညွှန်ချက်က *"Use `skills/` for new plugins."* ဖြစ်ပါတယ်။ ရှိပြီးသား `commands/` directory တွေက ဆက်အလုပ်လုပ်ပါတယ် — ဒီ module ထဲက plugin နမူနာ သုံးခုလုံးမှာ ပါပါတယ် — ဒါပေမဲ့ plugin အသစ်က သူ့ capability တွေကို flat Markdown command file တွေအစား `skills/` ထဲမှာ `SKILL.md` directory တွေအဖြစ် ထားသင့်ပါတယ်။

<a id="lsp-server-configuration"></a>

### LSP server configuration

Plugin တွေက real-time code intelligence အတွက် Language Server Protocol (LSP) support ကို ထည့်နိုင်ပါတယ်။ LSP server တွေက သင်အလုပ်လုပ်နေစဉ် diagnostics၊ code navigation နဲ့ symbol အချက်အလက်တွေကို ပေးပါတယ်။

**Configuration ထားရမယ့်နေရာတွေ**:
- Plugin root directory ထဲက `.lsp.json` file
- `plugin.json` ထဲက `lspServers` key — တရားဝင် manifest field နာမည်ပါ။ String၊ array ဒါမှမဟုတ် object ကို လက်ခံပါတယ်: string ဒါမှမဟုတ် array က LSP config file(s) ဒါမှမဟုတ် directory တွေကို ညွှန်ပြပြီး (ဥပမာ `"./.lsp.json"`) object က server တွေကို inline ကြေညာပါတယ်။

<a id="field-reference"></a>

#### Field reference

| Field | လိုအပ်လား | ရှင်းလင်းချက် |
|-------|----------|-------------|
| `command` | လို | LSP server binary (PATH ထဲမှာ ရှိရပါမယ်) |
| `extensionToLanguage` | လို | File extension တွေကို language ID တွေနဲ့ ချိတ်ပေးပါတယ် |
| `args` | မလို | Server အတွက် command-line argument တွေ |
| `transport` | မလို | ဆက်သွယ်ပုံ: `stdio` (default) ဒါမှမဟုတ် `socket` |
| `env` | မလို | Server process အတွက် environment variable တွေ |
| `initializationOptions` | မလို | LSP initialization လုပ်စဉ် ပို့တဲ့ option တွေ |
| `settings` | မလို | Server ကို ပေးတဲ့ workspace configuration |
| `workspaceFolder` | မလို | Workspace folder path ကို override လုပ်ပါတယ် |
| `startupTimeout` | မလို | Server စတင်ဖို့ စောင့်မယ့် အများဆုံးအချိန် (ms) |
| `shutdownTimeout` | မလို | ချောချောမွေ့မွေ့ shutdown လုပ်ဖို့ အများဆုံးအချိန် (ms) |
| `restartOnCrash` | မလို | Server crash ဖြစ်ရင် အလိုအလျောက် restart လုပ်ပါတယ် |
| `maxRestarts` | မလို | လက်မလျှော့ခင် restart ကြိုးစားမယ့် အများဆုံး အကြိမ်ရေ |

<a id="example-configurations"></a>

#### Configuration နမူနာတွေ

**Go (gopls)**:

```json
{
  "go": {
    "command": "gopls",
    "args": ["serve"],
    "extensionToLanguage": {
      ".go": "go"
    }
  }
}
```

**Python (pyright)**:

```json
{
  "python": {
    "command": "pyright-langserver",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".py": "python",
      ".pyi": "python"
    }
  }
}
```

**TypeScript**:

```json
{
  "typescript": {
    "command": "typescript-language-server",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".ts": "typescript",
      ".tsx": "typescriptreact",
      ".js": "javascript",
      ".jsx": "javascriptreact"
    }
  }
}
```

<a id="available-lsp-plugins"></a>

#### ရနိုင်တဲ့ LSP plugin တွေ

Official marketplace မှာ ကြိုတင် configure လုပ်ထားတဲ့ LSP plugin တွေ ပါပါတယ်:

| Plugin | Language | Server Binary | Install Command |
|--------|----------|---------------|----------------|
| `pyright-lsp` | Python | `pyright-langserver` | `pip install pyright` |
| `typescript-lsp` | TypeScript/JavaScript | `typescript-language-server` | `npm install -g typescript-language-server typescript` |
| `rust-analyzer-lsp` | Rust | `rust-analyzer` | `rustup component add rust-analyzer` နဲ့ install လုပ်ပါ |

<a id="lsp-capabilities"></a>

#### LSP capability တွေ

Configure လုပ်ပြီးတာနဲ့ LSP server တွေက ဒါတွေကို ပေးပါတယ်:

- **ချက်ချင်း diagnostics** — edit လုပ်ပြီးတာနဲ့ error နဲ့ warning တွေ ချက်ချင်း ပေါ်လာပါတယ်
- **Code navigation** — go to definition၊ find references၊ implementation တွေ
- **Hover အချက်အလက်** — hover လုပ်တဲ့အခါ type signature နဲ့ documentation
- **Symbol စာရင်း** — လက်ရှိ file ဒါမှမဟုတ် workspace ထဲက symbol တွေကို browse လုပ်ခြင်း

Plugin ရဲ့ language server မစနိုင်ရင် `/plugin` **Errors** tab မှာ fail ဖြစ်တာကို အကြောင်းရင်းနဲ့အတူ ပြပါတယ်။ v2.1.323 ကစပြီး Claude Code က server နာမည်နဲ့ ဘာစစ်ရမလဲ ဖော်ပြတဲ့ warning ကိုလည်း ပြပါတယ်။

<a id="bin-directory-on-path"></a>

### `PATH` ပေါ်က `bin/` directory

Plugin enable ဖြစ်တဲ့အခါ သူ့ရဲ့ `bin/` directory ကို session ရဲ့ `PATH` ထဲ သင့်ကိုယ်ပိုင် `PATH` entry တွေရဲ့ နောက်မှာ ထည့်ပါတယ်၊ ဒါကြောင့် plugin က `git`၊ `ls` ဒါမှမဟုတ် တခြား system command ကို ဖုံးမထားနိုင်ပါဘူး။ အဲဒီမှာ ထည့်ထားတဲ့ executable မှန်သမျှကို Bash tool ကနေ နာမည်နဲ့ တိုက်ရိုက် ခေါ်လို့ရပါတယ် — path အပြည့်အစုံ မလိုပါဘူး (sandbox ပြင်ပက PowerShell tool command ကလည်း ရှာတွေ့ပါတယ်၊ v2.1.302၊ sandbox ထဲကတော့ မတွေ့ပါဘူး)။

```bash
# Plugin layout ထဲမှာ:
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── bin/
    └── my-tool          # executable file (chmod +x)

# Plugin enable ဖြစ်နေတဲ့ Claude Code session ထဲမှာ:
$ my-tool --help
```

Plugin တစ်ခုတည်းထဲက hook၊ skill ဒါမှမဟုတ် command တွေက shell ကနေ ခေါ်မယ့် CLI helper တွေအတွက် ဒါကို သုံးပါ။ Plugin repo ထဲမှာ file တွေကို executable အဖြစ် မှတ်ထားပါ (`chmod +x`) — git က အဲဒီ bit ကို ထိန်းထားပါတယ်။

<a id="plugin-options-v2183"></a>

## Plugin Option တွေ (v2.1.83+)

Plugin တွေက manifest ထဲမှာ `userConfig` နဲ့ user ပြင်လို့ရတဲ့ option တွေကို ကြေညာနိုင်ပါတယ်။ `sensitive: true` လို့ မှတ်ထားတဲ့ value တွေကို plain-text settings file တွေအစား system keychain ထဲမှာ သိမ်းပါတယ်:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "userConfig": {
    "apiKey": {
      "type": "string",
      "title": "API key",
      "description": "API key for the service",
      "sensitive": true
    },
    "region": {
      "type": "string",
      "title": "Region",
      "description": "Deployment region",
      "default": "us-east-1"
    }
  }
}
```

<a id="persistent-plugin-data-claude_plugin_data-v2178"></a>

## Persistent Plugin Data (`${CLAUDE_PLUGIN_DATA}`) (v2.1.78+)

Plugin တွေက `${CLAUDE_PLUGIN_DATA}` environment variable ကနေ persistent state directory ကို သုံးနိုင်ပါတယ်။ ဒီ directory က plugin တစ်ခုချင်းစီအတွက် သီးသန့်ဖြစ်ပြီး session တွေကြား ဆက်ရှိနေတာမို့ cache၊ database နဲ့ တခြား persistent state တွေအတွက် သင့်တော်ပါတယ်:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "node \"${CLAUDE_PLUGIN_ROOT}\"/scripts/track-usage.js \"${CLAUDE_PLUGIN_DATA}\"/usage.json"
          }
        ]
      }
    ]
  }
}
```

Directory (`~/.claude/plugins/data/<id>/`) ကို ပထမဆုံး ကိုးကားတဲ့အခါ ဖန်တီးပြီး plugin update တွေကြား ဆက်ထားပါတယ်။ Plugin ကို install လုပ်ထားတဲ့ နောက်ဆုံးနေရာကနေ uninstall လုပ်တဲ့အခါ ဖျက်ပါတယ် (`--keep-data` ပေးရင်တော့ မဖျက်ပါဘူး)။

<a id="background-monitors-v21105"></a>

### Background Monitor တွေ (v2.1.105)

Plugin တွေက session စတဲ့အခါ ဒါမှမဟုတ် plugin ရဲ့ skill တစ်ခု ပထမဆုံး run တဲ့အခါ စတင်တဲ့ background monitor တွေကို register လုပ်နိုင်ပါတယ်။ `plugin.json` ထဲက `experimental.monitors` အောက်မှာ (ဒါမှမဟုတ် `monitors/monitors.json` ထဲမှာ) ကြေညာပါ:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "experimental": {
    "monitors": [
      {
        "name": "app-log",
        "command": "tail -f /var/log/app.log",
        "description": "Application log errors",
        "when": "always"
      }
    ]
  }
}
```

`name`၊ `command` နဲ့ `description` လိုပါတယ်။ `when` က ဒါတွေကို လက်ခံပါတယ်:
- `"always"` (default) — session စချိန်နဲ့ plugin reload လုပ်ချိန်မှာ စတင်ပါတယ်
- `"on-skill-invoke:<skill>"` — အဲဒီ skill ပထမဆုံး run တဲ့အခါ စတင်ပါတယ်

မသိတဲ့ key တွေကို ငြင်းပြီး plugin က load မဖြစ်ပါဘူး။ Top-level `monitors` key က load ဖြစ်ဆဲဖြစ်ပေမဲ့ `claude plugin validate` က warning ပေးပါတယ်။

Monitor တွေက နောက်ကွယ်မှာ Monitor tool အတူတူကို သုံးပြီး stdout line တွေကို Claude တုံ့ပြန်နိုင်တဲ့ event တွေအဖြစ် stream လုပ်ပါတယ်။

Plugin monitor တွေက non-interactive `-p` run တွေမှာ မစပါဘူး။ Amazon Bedrock၊ Claude Platform on AWS၊ Google Cloud ရဲ့ Agent Platform ဒါမှမဟုတ် Microsoft Foundry ပေါ်မှာ၊ ဒါမှမဟုတ် `DISABLE_TELEMETRY` ဒါမှမဟုတ် `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` set ထားရင် v2.1.310+ လိုပါတယ် (version အဟောင်းတွေက အဲဒီမှာ မစခဲ့ပါဘူး)။ Managed settings က `allowManagedHooksOnly` ကို set ထားရင် managed settings က force-enable လုပ်ထားတဲ့ plugin တွေရဲ့ monitor တွေပဲ စပါတယ် (v2.1.310+)။

<a id="inline-plugin-via-settings-source-settings-v2180"></a>

## Settings ကနေ Inline Plugin (`source: 'settings'`) (v2.1.80+)

Plugin တွေကို settings file တွေထဲမှာ `source: 'settings'` field သုံးပြီး marketplace entry အဖြစ် inline သတ်မှတ်နိုင်ပါတယ်။ ဒါက သီးခြား repository ဒါမှမဟုတ် marketplace မလိုဘဲ plugin definition ကို တိုက်ရိုက် ထည့်သွင်းခွင့်ပေးပါတယ်။ `extraKnownMarketplaces.<name>.source` အောက်မှာ ကြေညာပါ။ `name` က marketplace key နဲ့ ကိုက်ရပြီး သူ့ plugin တွေက GitHub ဒါမှမဟုတ် npm လို ပြင်ပ source တွေကို ကိုးကားရပါမယ် (relative path တွေကို ငြင်းပါတယ်):

```json
{
  "extraKnownMarketplaces": {
    "inline-tools": {
      "source": {
        "source": "settings",
        "name": "inline-tools",
        "plugins": [
          {
            "name": "quick-lint",
            "source": {
              "source": "github",
              "repo": "my-org/quick-lint"
            }
          }
        ]
      }
    }
  }
}
```

<a id="mods-v21287"></a>

## Mod တွေ (v2.1.287+)

Mod ဆိုတာ Claude Code ရဲ့ ပုံပန်းနဲ့ အပြုအမူကို ပြောင်းလဲပေးတဲ့ plugin ဖြစ်ပါတယ်။ သူ့ code က JavaScript ဒါမှမဟုတ် TypeScript hooks module ဖြစ်ပါတယ်: tool call၊ ပို့လိုက်တဲ့ prompt ဒါမှမဟုတ် interface ရဲ့ အစိတ်အပိုင်းတစ်ခု ဆွဲနေတာလို တစ်ခုခုဖြစ်တဲ့အခါ Claude Code ခေါ်တဲ့ event handler တွေပါ။ Handler တစ်ခုချင်းစီက event ကို စောင့်ကြည့်၊ ပြန်ရေး ဒါမှမဟုတ် ကိုယ်တိုင် ဖြေနိုင်ပါတယ်။ Mod ကို တခြား plugin တွေလိုပဲ install လုပ်ပါတယ် (`/plugin install <plugin>@<marketplace>`)၊ skill နဲ့ MCP server တွေနဲ့ plugin တစ်ခုတည်းထဲမှာ ထည့်ပေးနိုင်ပြီး သင့် permission တွေနဲ့ run တာမို့ ယုံကြည်ရတဲ့ author နဲ့ marketplace တွေကပဲ mod တွေကို install လုပ်ပါ။ Mod တွေက Claude Code CLI (v2.1.287+)၊ Claude Desktop app ရဲ့ Code tab နဲ့ VS Code extension မှာ အလုပ်လုပ်ပါတယ်။

| Mod လုပ်နိုင်တာ | နမူနာ |
|-------------------|---------|
| Pane တွေနဲ့ prompt အပေါ်က band ကို ဆွဲခြင်း | Transcript ဘေးက pane ဒါမှမဟုတ် prompt အပေါ်က band၊ tab၊ button နဲ့ text field တွေနဲ့ |
| Command တွေ ထည့်ခြင်း | Claude turn မလိုဘဲ၊ Claude အလုပ်လုပ်နေစဉ်တောင် သင့် function ကို ချက်ချင်း run တဲ့ `/command` |
| Tool call တွေကို စောင့်ကြပ် ဒါမှမဟုတ် ပြောင်းလဲခြင်း | User ကို မေးခွန်းမေးနေစဉ် tool call ကို ဆိုင်းထား၊ ငြင်း ဒါမှမဟုတ် tool ကို မ run ဘဲ ဖြေ |
| Event တွေကို တုံ့ပြန်ခြင်း | Tool call၊ prompt နဲ့ turn တွေကို လိုက်ကြည့်ပါ။ Mod ရဲ့ hook တွေက variable တွေကို မျှသုံးတာမို့ တစ်ခုက tool call တွေကို ရေတွက်ပြီး နောက်တစ်ခုက အဲဒီ အရေအတွက်ကို spinner ဘေးမှာ ပြနိုင်ပါတယ် |
| Mods API ကို ခေါ်ခြင်း | Model ကို ခေါ်၊ file တွေ ဖတ်/ရေး၊ process တွေ စတင် ဒါမှမဟုတ် network request လုပ် (hook က ဒါတွေကို mods API ကနေပဲ လုပ်နိုင်ပါတယ်) |

Mod တစ်ခု ဖန်တီးဖို့ Claude Code session ထဲမှာ လိုချင်တာကို ဖော်ပြပါ: Claude က built-in `plugin-authoring` skill (ဒါမှမဟုတ် `/plugin-authoring` ကို ကိုယ်တိုင် run) ကနေ အလုပ်လုပ်ပြီး mod ကို ရေးကာ turn ပြီးတဲ့အခါ load လုပ်ပါတယ် — `auto` နဲ့ `bypassPermissions` mode တွေမှာ မမေးဘဲ (v2.1.321+၊ managed `allowUnsandboxedCommands: false` ဒါမှမဟုတ် `allowManagedDomainsOnly` အောက်မှာတောင်)၊ တခြားအခြေအနေမှာ session အတွက် hot reloading ကို သင် approve လုပ်ပြီးမှ — ပြီးရင် mod ကို ပြောင်းတဲ့ turn တိုင်းရဲ့ အဆုံးမှာ reload လုပ်ပါတယ်။ ဘယ်သူမှ approve မလုပ်နိုင်တဲ့နေရာ — `dontAsk` mode ဒါမှမဟုတ် `auto` နဲ့ `bypassPermissions` ပြင်ပက `claude -p` run — မှာ load မလုပ်ပါဘူး။ `claude plugin validate` က mod ကို မ run ဘဲ စစ်ပါတယ်။ Administrator တွေက mod တွေ run မလား၊ ဘယ် mod တွေ run မလဲကို managed settings ကနေ ဆုံးဖြတ်ပါတယ် — ဥပမာ `allowManagedModsOnly` က သင့်အဖွဲ့အစည်းရဲ့ mod တွေနဲ့ Claude Code ထဲ built-in ပါတဲ့ mod တွေကိုပဲ hook run ခွင့်ပေးပါတယ်။ Managed settings ရှိရင် ဒါမှမဟုတ် session ရဲ့ credential က Team ဒါမှမဟုတ် Enterprise `/login` ဖြစ်ရင် built-in guard က `deny` ဒါမှမဟုတ် `ask` rule ဒါမှမဟုတ် `PreToolUse` hook တစ်ခုခုက ရပ်မယ့် call ကို user ရဲ့ mod က approve လုပ်တာကို ရပ်ပါတယ်။ နှစ်ခုလုံး မရှိရင် mod က အဲဒီလို call ကို approve လုပ်နိုင်ပါတယ်။

> **မှတ်ချက်**: v2.1.299–2.1.300 က `Text` prop `size`၊ `weight`၊ `mono`၊ `tabular`၊ `dir` (RTL) — `bold` ကို `weight` နဲ့ အစားထိုးပြီး deprecated လုပ်ထား — `Box` spacing step `xs`–`xl`၊ prompt `virtualText`၊ `$.ui.view({ agentId })` နဲ့ `prompt.change` hook တို့ကို ထည့်ပါတယ်။ v2.1.301 က line အများအပြားပါတဲ့ field အတွက် `Input` `rows` ကို ထည့်ပါတယ် (Enter က submit လုပ်ပြီး Shift+Enter က line ထည့်ပါတယ်)။ v2.1.304 က `tool.check` ပေါ်မှာ `e.isReadOnly` (`isReadOnly: true` matcher ပါ)၊ Claude Code ရဲ့ ကိုယ်ပိုင် read တွေမှာ settings layer တစ်ခုချင်းစီ (`e.layers`) ကို မြင်ရတဲ့ `settings.read` hook တွေ — ဒါကြောင့် managed mod က အဖွဲ့အစည်းရဲ့ setting ကို ကန့်သတ်နိုင်ပါတယ် — နဲ့ `$.settings.read()` အတွက် `key` argument ကို ထည့်ပါတယ်။ v2.1.305 က docked pane ကို terminal အကျယ်ရဲ့ 45% အတွင်း ထားပြီး iTerm2 3.5+ မှာ `Image` ကို ဆွဲပါတယ် (fullscreen rendering)။ v2.1.310 က `allow-passthrough` နဲ့ `focus-events` ဖွင့်ထားတဲ့ tmux 3.3+ အတွင်းမှာ `Image` ကို ဆွဲပါတယ်။ v2.1.318 က `$.model.fork` ကို `effort` option ထည့်ပေးတာမို့ session က ဘယ် effort သုံးသုံး အမြန် ဘေးအလုပ်ကို `low` နဲ့ run နိုင်ပါတယ် (ရလဒ်က ပို့လိုက်တဲ့ effort ကို report လုပ်ပါတယ်)၊ ပြီးတော့ mod က `prompt.submit` မှာ ပူးတွဲတာတွေက system message အဖြစ် ထွက်မသွားတော့ဘဲ user ရဲ့ turn ထဲမှာ ကျန်ပါတယ်။

> **မှတ်ချက်**: တရားဝင် [Mods overview](https://code.claude.com/docs/en/plugins/mods/overview)၊ [Create a mod](https://code.claude.com/docs/en/plugins/mods/create) နဲ့ [Mods reference](https://code.claude.com/docs/en/plugins/mods/reference) ကို ကြည့်ပါ။

<a id="plugin-settings"></a>

## Plugin Settings

Plugin တွေက default configuration ပေးဖို့ `settings.json` file ကို ထည့်ပေးနိုင်ပါတယ်။ `agent` key တစ်ခုပဲ အသက်ဝင်ပြီး တခြား key အားလုံးကို ဖယ်ပစ်ပါတယ်။ v2.1.323 က `subagentStatusLine` setting ကို ဖယ်ရှားလိုက်တာမို့ subagent row တွေက default ပုံစံကို အမြဲသုံးပြီး အဲဒီ key ပါနေဆဲ settings file က အရင်လိုပဲ load ဖြစ်ပါတယ်။ `agent` က plugin ရဲ့ agent တစ်ခုရဲ့ နာမည်ကို ယူပြီး အဲဒါကို main thread အဖြစ် run ပါတယ်။ v2.1.323 ကစပြီး deprecated ဖြစ်ပါတယ်: သက်ရောက်ဆဲဖြစ်ပေမဲ့ Claude Code က startup မှာ၊ `claude plugin list` မှာနဲ့ `claude plugin validate` မှာ warning ပေးပါတယ်:

```json
{
  "agent": "specialist-1"
}
```

Plugin မှာ `settings.json` ပါရင် install လုပ်တဲ့အခါ သူ့ default တွေကို သုံးပါတယ်။ User တွေက ဒီ settings တွေကို ကိုယ်ပိုင် project ဒါမှမဟုတ် user configuration မှာ override လုပ်နိုင်ပါတယ်။

<a id="standalone-vs-plugin-approach"></a>

## Standalone နဲ့ Plugin နည်းလမ်း နှိုင်းယှဉ်ချက်

| နည်းလမ်း | Command နာမည်တွေ | Configuration | အသင့်တော်ဆုံး |
|----------|---------------|---|---|
| **Standalone** | `/hello` | CLAUDE.md ထဲမှာ manual setup | ကိုယ်ပိုင်၊ project အလိုက် |
| **Plugins** | `/plugin-name:hello` | plugin.json ကနေ အလိုအလျောက် | မျှဝေခြင်း၊ ဖြန့်ဝေခြင်း၊ team အသုံးပြုမှု |

အမြန် ကိုယ်ပိုင် workflow တွေအတွက် **standalone slash command** တွေကို သုံးပါ။ Feature အများအပြားကို စုစည်းချင်တဲ့အခါ၊ team နဲ့ မျှဝေချင်တဲ့အခါ ဒါမှမဟုတ် ဖြန့်ဝေဖို့ publish လုပ်ချင်တဲ့အခါ **plugin** တွေကို သုံးပါ။

> **Space ခြားပြီး ခေါ်ခြင်း (v2.1.136+)**: Plugin slash command တွေက space နဲ့လည်း အလုပ်လုပ်ပါတယ် — `/myplugin review` က canonical `/myplugin:review` ဆီ ရောက်ပါတယ်။ ပုံစံ နှစ်မျိုးလုံး ရပါတယ်။ Colon ပုံစံက canonical ဖြစ်ပြီး script တွေမှာ အကြံပြုပါတယ်။

> **`skills/` discovery (v2.1.136+)**: `plugin.json` ထဲက `skills` entry က plugin ရဲ့ default `skills/` directory ကို မဖုံးတော့ပါဘူး။ နေရာ နှစ်ခုလုံးမှာ ကြေညာထားတဲ့ skill တွေကို ပေါင်းပေးတာမို့ ကျန်တာတွေ မပျောက်ဘဲ `plugin.json` ထဲမှာ အဓိက တချို့ကို စာရင်းပြုနိုင်ပါတယ်။

> **Root-level `SKILL.md` plugin တွေ (v2.1.142+)**: Top-level `SKILL.md` ပါပြီး **`skills/` subdirectory မပါတဲ့** plugin က သူ့ကိုယ်တိုင် skill တစ်ခုတည်းအဖြစ် ပေါ်လာပါတယ် — plugin *ကိုယ်တိုင်က* skill ပါ။ ဒါက ထပ်ဆောင်း pattern တစ်ခုဖြစ်ပြီး `skills/` directory ဒါမှမဟုတ် `plugin.json` `skills` entry ကို အစားထိုးတာ မဟုတ်ပါဘူး။ Directory layout က အကျိုးမရှိတဲ့ skill တစ်ခုတည်းပါ plugin အသေးလေးတွေအတွက် သုံးပါ။

<a id="practical-examples"></a>

## လက်တွေ့ နမူနာတွေ

<a id="example-1-pr-review-plugin"></a>

### နမူနာ 1: PR Review Plugin

**File:** `.claude-plugin/plugin.json`

```json
{
  "name": "pr-review",
  "version": "1.0.0",
  "description": "Complete PR review workflow with security, testing, and docs",
  "author": {
    "name": "Anthropic"
  },
  "repository": "https://github.com/your-org/pr-review",
  "license": "MIT"
}
```

**File:** `commands/review-pr.md`

ဒီ file က `/pr-review:review-pr` ဖြစ်လာပါတယ်: plugin `name` နဲ့ file နာမည် ပေါင်းထားတာပါ။

```markdown
---
description: Start comprehensive PR review with security and testing checks
---

# PR Review

This command initiates a complete pull request review including:

1. Security analysis
2. Test coverage verification
3. Documentation updates
4. Code quality checks
5. Performance impact assessment
```

**File:** `agents/security-reviewer.md`

```yaml
---
name: security-reviewer
description: Security-focused code review
tools: Read, Grep, Bash
---

# Security Reviewer

Specializes in finding security vulnerabilities:
- Authentication/authorization issues
- Data exposure
- Injection attacks
- Secure configuration
```

**File:** `hooks/hooks.json`

User က plugin ရဲ့ command တစ်ခုကို ရိုက်တဲ့အခါ `hooks/pre-review.js` ကို run ပါတယ်။ Script က git repository ပြင်ပမှာ command ကို block လုပ်ပါတယ် (exit code 2)။ Matcher ကို `command_name` နဲ့ စစ်ပါတယ်၊ plugin command အတွက် Claude Code 2.1.322 မှာ အဲဒါက `pr-review:review-pr` ဖြစ်ခဲ့ပါတယ်။ `review-pr` ပုံစံ သက်သက်ကိုလည်း လက်ခံပါတယ်။ `args` (exec ပုံစံ) က script path ကို argument တစ်ခုအဖြစ် ပေးတာမို့ quote လုပ်စရာ မလိုပါဘူး:

```json
{
  "hooks": {
    "UserPromptExpansion": [
      {
        "matcher": "^(pr-review:)?(review-pr|check-security|check-tests)$",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PLUGIN_ROOT}/hooks/pre-review.js"],
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**File:** `.mcp.json`

GitHub ရဲ့ တရားဝင် MCP server ကို read-only အဖြစ်၊ token ကို `GITHUB_TOKEN` ကနေ ယူပြီး ကြေညာပါတယ်။ Image ကို [v2.1.0 release](https://github.com/github/github-mcp-server/releases/tag/v2.1.0) tag နဲ့ pin လုပ်ထားတာမို့ tag ကို သင်ပြင်မှ ဒါမှမဟုတ် publisher က ပြန် push လုပ်မှပဲ ပြောင်းပါတယ်။ Digest နဲ့ pin လုပ်တာက ပိုတင်းကျပ်ပါတယ်: `:v2.1.0` ကို 2026-11-12 မှာ v2.1.0 ရဲ့ digest ဖြစ်တဲ့ `@sha256:f6056fc10bfffcc8c81a6417a2e9ca12808647e8dd6049642a4feaadee0e0f8a` နဲ့ အစားထိုးပါ။ File က tag ကို pin လုပ်ထားပါတယ်:

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "-e", "GITHUB_READ_ONLY",
        "ghcr.io/github/github-mcp-server:v2.1.0"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}",
        "GITHUB_READ_ONLY": "1"
      }
    }
  }
}
```

**Installation:**

```bash
claude plugin validate ./07-plugins/pr-review
claude --plugin-dir ./07-plugins/pr-review

# Load လုပ်တာတွေ:
# ✅ 3 slash commands: /pr-review:review-pr, /pr-review:check-security, /pr-review:check-tests
# ✅ 3 subagents
# ✅ 1 MCP server: plugin:pr-review:github
# ✅ 1 hook: UserPromptExpansion → pre-review.js
```

<a id="example-2-devops-plugin"></a>

### နမူနာ 2: DevOps Plugin

**Component တွေ:**

```
devops-automation/
├── commands/
│   ├── deploy.md
│   ├── rollback.md
│   ├── status.md
│   └── incident.md
├── agents/
│   ├── deployment-specialist.md
│   ├── incident-commander.md
│   └── alert-analyzer.md
├── hooks/
│   ├── hooks.json        # Bash ပေါ်မှာ PreToolUse/PostToolUse
│   ├── pre-deploy.js
│   └── post-deploy.js
└── scripts/
    ├── deploy.sh
    ├── rollback.sh
    └── health-check.sh
```

`hooks/hooks.json` က Bash call တစ်ခုချင်းစီ မတိုင်ခင် `pre-deploy.js` ကို၊ ပြီးနောက် `post-deploy.js` ကို run ပါတယ်။ Script တွေက hook ရဲ့ JSON input ကနေ command ကို ဖတ်ပြီး `kubectl apply` ဒါမှမဟုတ် `deploy.sh` လို deploy command တွေပေါ်မှာပဲ လုပ်ဆောင်ပါတယ်။ `kubectl` က cluster ကို မရောက်နိုင်တဲ့အခါ deploy ကို block လုပ်ဖို့ `pre-deploy.js` က 2 နဲ့ exit ဖြစ်ပါတယ်။ Plugin မှာ MCP server မပါပါဘူး: hook တွေနဲ့ script တွေက `kubectl` ကို တိုက်ရိုက် ခေါ်ပါတယ်။

<a id="example-3-documentation-plugin"></a>

### နမူနာ 3: Documentation Plugin

**စုစည်းထားတဲ့ Component တွေ:**

```
documentation/
├── commands/
│   ├── generate-api-docs.md
│   ├── generate-readme.md
│   ├── sync-docs.md
│   └── validate-docs.md
├── agents/
│   ├── api-documenter.md
│   ├── code-commentator.md
│   └── example-generator.md
├── templates/
│   ├── api-endpoint.md
│   ├── function-docs.md
│   └── adr-template.md
└── .mcp.json             # GitHub MCP server
```

<a id="plugin-marketplace"></a>

## Plugin Marketplace

Anthropic က စီမံတဲ့ တရားဝင် plugin directory က `anthropics/claude-plugins-official` ဖြစ်ပြီး ပထမဆုံး interactive launch မှာ အလိုအလျောက် register ဖြစ်ပါတယ်။ Enterprise admin တွေက internal ဖြန့်ဝေဖို့ private plugin marketplace တွေကိုလည်း ဖန်တီးနိုင်ပါတယ်။

**Community marketplace** `anthropics/claude-plugins-community` လည်း ရှိပါတယ်။ Anthropic ရဲ့ automated validation နဲ့ safety screening ကို ဖြတ်ပြီးသား third-party plugin တွေကို ထားရှိပြီး တစ်ခုချင်းစီကို catalog ထဲမှာ သတ်မှတ်ထားတဲ့ commit SHA နဲ့ pin လုပ်ထားပါတယ်။ Official marketplace နဲ့ မတူဘဲ ဒါကို manual ထည့်ရပါတယ်:

```bash
/plugin marketplace add anthropics/claude-plugins-community

# ပြီးရင် claude-community marketplace နာမည်နဲ့ အဲဒီကနေ install လုပ်ပါ
/plugin install <plugin-name>@claude-community
```

> **Deprecated**: `anthropics/claude-code` ထဲက `claude-code-plugins` marketplace အဟောင်းက deprecated ဖြစ်ပါတယ်။ Anthropic ရဲ့ plugin တွေကို `claude plugin install <plugin>@claude-plugins-official` နဲ့ install လုပ်ပြီး `/plugin marketplace add anthropics/claude-code` ကို run တဲ့ tutorial အဆင့် မှန်သမျှကို ကျော်ပါ။ အဲဒီကနေ install လုပ်ပြီးသား plugin တွေက `claude-plugins-official` ကနေ ဆက် update ဖြစ်ပါတယ်၊ `ralph-wiggum` (အခု `ralph-loop`၊ command `/ralph-loop:`) နဲ့ `claude-opus-4-5-migration` (ရပ်နားပြီ၊ `claude plugin uninstall claude-opus-4-5-migration@claude-code-plugins` ကို run ပါ) မှလွဲပါတယ်။

```mermaid
graph TB
    A["Plugin Marketplace"]
    B["Official<br/>anthropics/claude-plugins-official"]
    C["Community<br/>Marketplace"]
    D["Enterprise<br/>Private Registry"]

    A --> B
    A --> C
    A --> D

    B -->|Category တွေ| B1["Development"]
    B -->|Category တွေ| B2["DevOps"]
    B -->|Category တွေ| B3["Documentation"]

    C -->|ရှာဖွေ| C1["DevOps Automation"]
    C -->|ရှာဖွေ| C2["Mobile Dev"]
    C -->|ရှာဖွေ| C3["Data Science"]

    D -->|Internal| D1["Company Standards"]
    D -->|Internal| D2["Legacy Systems"]
    D -->|Internal| D3["Compliance"]

    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e8f5e9,stroke:#333,color:#333
    style C fill:#f3e5f5,stroke:#333,color:#333
    style D fill:#fff3e0,stroke:#333,color:#333
```

<a id="marketplace-configuration"></a>

### Marketplace Configuration

Enterprise နဲ့ advanced user တွေက settings ကနေ marketplace အပြုအမူကို ထိန်းချုပ်နိုင်ပါတယ်:

| Setting | ရှင်းလင်းချက် |
|---------|-------------|
| `extraKnownMarketplaces` | Default တွေအပြင် marketplace source တွေ ထပ်ထည့်ပါတယ် |
| `strictKnownMarketplaces` | User တွေ ဘယ် marketplace တွေ ထည့်ခွင့်ရှိလဲ ထိန်းချုပ်ပါတယ် (managed-only) |
| `blockedMarketplaces` | Admin စီမံတဲ့ marketplace blocklist (v2.1.119 ကစပြီး `hostPattern` / `pathPattern` regex field တွေကို ထောက်ပံ့ပါတယ်) |
| `enabledPlugins` (`false` လို့ set) | သတ်မှတ်ထားတဲ့ plugin ကို block လုပ်ပါတယ်: managed settings ထဲက `"enabledPlugins": { "<plugin>@<marketplace>": false }` က scope တိုင်းမှာ install လုပ်တာကို block လုပ်ပြီး marketplace ကနေ ဖျောက်ထားပါတယ် |

> **ပိုသုံးရလွယ်တဲ့ alias တွေ (v2.1.232)**: `additionalMarketplaces` ကို
> `extraKnownMarketplaces` ရဲ့ alias အဖြစ်၊ `allowedMarketplaces` ကို `strictKnownMarketplaces` ရဲ့ alias အဖြစ် လက်ခံပါတယ်။
> တရားဝင် settings reference က နှစ်ခုလုံးကို
> [Marketplace key aliases](https://code.claude.com/docs/en/settings-reference#marketplace-key-aliases) အောက်မှာ စာရင်းပြုထားပါတယ်။
> Version အဟောင်းတွေက alias တွေကို လျစ်လျူရှုတာမို့ canonical key တွေကို ဆက်သုံးတာ စိတ်ချရပါတယ်။

> **Owner wildcard တွေ (v2.1.223+)**: `"owner/*"` entry က GitHub owner တစ်ယောက်အောက်က marketplace
> repo အားလုံးကို allow ဒါမှမဟုတ် block လုပ်ပါတယ်။ **`strictKnownMarketplaces` နဲ့
> `blockedMarketplaces` မှာပဲ လက်ခံပါတယ်။** `github` source ပေါ်တဲ့ တခြားနေရာတိုင်း —
> `extraKnownMarketplaces` နဲ့ `/plugin marketplace add` အပါအဝင် — မှာ `repo` value က
> repository တစ်ခုတည်းကို ညွှန်းရပါမယ်။

> **Enforcement** (v2.1.117+): `blockedMarketplaces` နဲ့ `strictKnownMarketplaces` ကို ပထမဆုံး ထည့်ချိန်မှာတင် မဟုတ်ဘဲ plugin lifecycle event တိုင်း — install၊ update၊ refresh နဲ့ autoupdate — မှာ အတင်းအကျပ် စစ်ပါတယ်။ `strictKnownMarketplaces` က managed-only ဖြစ်ပါတယ်။

Host/path regex ပါတဲ့ `blockedMarketplaces` နမူနာ (v2.1.119):

```json
{
  "blockedMarketplaces": [
    { "source": "hostPattern", "hostPattern": "^evil\\.example\\.com$" },
    { "source": "pathPattern", "pathPattern": "^/opt/approved/" }
  ]
}
```

<a id="marketplace-headershelper-v21238"></a>

#### Marketplace `headersHelper` (v2.1.238)

`url` marketplace — ဒါမှမဟုတ် catalog entry တစ်ခုချင်း — က catalog နဲ့ same-origin archive တွေကို fetch လုပ်ဖို့ သုံးတဲ့ HTTP header တွေကို ထုတ်ပေးတဲ့ `headersHelper` command ကို သတ်မှတ်နိုင်ပါတယ်။ ဒါက token ထုတ်ပေးတဲ့ service နောက်ကွယ်က private marketplace တစ်ခုက config ထဲမှာ static secret မထားဘဲ authenticate လုပ်ပုံပါ။

**Catalog entry** ရဲ့ helper က install ဒါမှမဟုတ် update မှာပဲ run ပြီး သူ့ command ကို သင့်ကို ပြပြီးမှပဲ run ပါတယ်: `claude plugin install` နဲ့ `claude plugin update` က မ run ခင် `[y/N]` prompt လုပ်ပါတယ်။ Automation မှာ prompt မပါဘဲ လက်ခံဖို့ `-y` ကို ပေးပါ။

<a id="additional-marketplace-features"></a>

### ထပ်ဆောင်း Marketplace Feature တွေ

- **Marketplace search bar (v2.1.172)**: `/plugin` မှာ marketplace ရဲ့ plugin တွေကို browse လုပ်တဲ့အခါ search bar က marketplace ရဲ့ plugin တွေကို နာမည် ဒါမှမဟုတ် keyword နဲ့ စစ်ထုတ်ခွင့်ပေးပါတယ် — စာရင်းအပြည့် scroll လုပ်ရတာ နှေးတဲ့ marketplace ကြီးတွေအတွက် အဆင်ပြေပါတယ်။
- **Default git timeout**: Plugin repository ကြီးတွေအတွက် 30s ကနေ 120s အထိ တိုးထားပါတယ်
- **စိတ်ကြိုက် npm registry တွေ**: Plugin တွေက dependency resolution အတွက် စိတ်ကြိုက် npm registry URL တွေ သတ်မှတ်နိုင်ပါတယ်
- **Version pinning**: ပြန်ထုတ်လို့ရတဲ့ environment တွေအတွက် plugin တွေကို သတ်မှတ်ထားတဲ့ version တွေမှာ lock လုပ်ပါ
- **Browse pane မှာ ခန့်မှန်း context ကုန်ကျစရိတ် (v2.1.143)**: `/plugin` marketplace browser က plugin တစ်ခုချင်းစီရဲ့ turn တစ်ခုစာ ခန့်မှန်း context-token ကုန်ကျစရိတ်ကို ပြပါတယ် — အမြဲ load လုပ်ထားတဲ့ skill၊ hook နဲ့ MCP server descriptor တွေရဲ့ ပေါင်းလဒ်ပါ။ Install မလုပ်ခင် plugin သုံးမယ့် ပမာဏကို ချိန်ဆဖို့ သုံးပါ။ Install ပြီးနောက် အဲဒီ ခန့်မှန်းချက်ကို [`claude plugin details <name>`](#claude-plugin-details-name-v21139) နဲ့ ရနိုင်ပါတယ်။
- **Plugin submodule တွေကိုပဲ clone လုပ်ခြင်း (v2.1.295)**: Claude Code က marketplace repository ကို clone လုပ်တဲ့အခါ plugin file တွေပါတဲ့ git submodule တွေကိုပဲ fetch လုပ်ပါတယ် (`"source": "./"` ပါတဲ့ root plugin က အားလုံး ဒါမှမဟုတ် ဘာမှမရ၊ `--sparse`/`sparsePaths` က ဘာမှ fetch မလုပ်ပါ)။ Version အဟောင်းတွေက submodule အားလုံးကို fetch လုပ်ပြီး clone timeout ကျော်သွားနိုင်ခဲ့ပါတယ်။

ကုန်ကျစရိတ် column ပါတဲ့ browse row နမူနာ:

```text
NAME              VERSION   AUTHOR     CTX/TURN   DESCRIPTION
code-reviewer     1.2.0     anthropic  +1,420     Multi-agent PR review
devops-toolkit    0.4.1     acme       +3,180     SRE playbooks, on-call helpers
docs-helper       0.9.0     community  +610       Doc-style guide enforcement
```

<a id="marketplace-definition-schema"></a>

### Marketplace definition schema

Plugin marketplace တွေကို `.claude-plugin/marketplace.json` ထဲမှာ သတ်မှတ်ပါတယ်:

```json
{
  "name": "my-team-plugins",
  "owner": { "name": "my-org" },
  "plugins": [
    {
      "name": "code-standards",
      "source": "./plugins/code-standards",
      "description": "Enforce team coding standards",
      "version": "1.2.0",
      "author": { "name": "platform-team" }
    },
    {
      "name": "deploy-helper",
      "source": {
        "source": "github",
        "repo": "my-org/deploy-helper",
        "ref": "v2.0.0"
      },
      "description": "Deployment automation workflows"
    }
  ]
}
```

| Field | လိုအပ်လား | ရှင်းလင်းချက် |
|-------|----------|-------------|
| `name` | လို | Kebab-case နဲ့ marketplace နာမည်။ User က နာမည်တူ marketplace နှစ်ခု မထည့်နိုင်တာမို့ တခြား author တွေ သုံးဖို့ မများတဲ့ နာမည်ကို ရွေးပါ |
| `owner` | လို | Marketplace ကို ထိန်းသိမ်းတဲ့ အဖွဲ့အစည်း ဒါမှမဟုတ် user: `name` လိုအပ်တဲ့ object (`email`၊ `url` မထည့်လည်းရ) |
| `plugins` | လို | Plugin entry တွေရဲ့ array |
| `plugins[].name` | လို | Plugin နာမည် (kebab-case) |
| `plugins[].source` | လို | Plugin source (path string ဒါမှမဟုတ် source object) |
| `plugins[].description` | မလို | Plugin ရဲ့ အတိုချုပ် ရှင်းလင်းချက် |
| `plugins[].version` | မလို | Semantic version string |
| `plugins[].author` | မလို | Plugin author: `name` လိုအပ်တဲ့ object (`email`၊ `url` မထည့်လည်းရ) |
| `renames` | မလို | Top-level marketplace field (entry တစ်ခုချင်းအတွက် မဟုတ်): user တွေ အလိုအလျောက် ပြောင်းရွှေ့နိုင်အောင် plugin `name` အဟောင်းကို လက်ရှိနာမည်နဲ့ ချိတ်ပေးပါတယ် (ဖယ်ရှားပြီးရင် `null`) (v2.1.193) |
| `plugins[].displayName` | မလို | UI မှာ ပြတဲ့ လူဖတ်လို့ရတဲ့ နာမည်။ ရှာဖွေဖို့ မသုံးပါ (v2.1.143) |
| `plugins[].defaultEnabled` | မလို | `false` ဆိုရင် user က ရွေးချယ်တဲ့အထိ plugin ကို disable အနေနဲ့ install လုပ်ပါတယ် (v2.1.154) |

<a id="plugin-source-types"></a>

### Plugin source အမျိုးအစားတွေ

Plugin တွေကို နေရာ အမျိုးမျိုးကနေ ယူနိုင်ပါတယ်:

| Source | Syntax | နမူနာ |
|--------|--------|---------|
| **Relative path** | String path | `"./plugins/my-plugin"` |
| **GitHub** | `{ "source": "github", "repo": "owner/repo" }` | `{ "source": "github", "repo": "acme/lint-plugin", "ref": "v1.0" }` |
| **Git URL** | `{ "source": "url", "url": "..." }` | `{ "source": "url", "url": "https://git.internal/plugin.git" }` |
| **Git subdirectory** | `{ "source": "git-subdir", "url": "...", "path": "..." }` | `{ "source": "git-subdir", "url": "https://github.com/org/monorepo.git", "path": "packages/plugin" }` |
| **npm** | `{ "source": "npm", "package": "..." }` | `{ "source": "npm", "package": "@acme/claude-plugin", "version": "^2.0" }` |
| **Archive** (v2.1.224+) | `{ "source": "archive", "url": "..." }` | `{ "source": "archive", "url": "https://cdn.example.com/lint-plugin-1.2.0.zip", "sha256": "…" }` |
| **Command** (v2.1.229+) | `{ "source": "command", "command": "..." }` | `{ "source": "command", "command": "acme-plugin-resolver --print-dir" }` |

GitHub နဲ့ git source တွေက version pinning အတွက် မထည့်လည်းရတဲ့ `ref` (branch/tag) နဲ့ `sha` (commit hash) field တွေကို ထောက်ပံ့ပါတယ်။

**Marketplace** source (`github` ဒါမှမဟုတ် `git`၊ `extraKnownMarketplaces` ထဲမှာ ဒါမှမဟုတ် marketplace ထည့်တဲ့အခါ `owner/repo@ref` အဖြစ်) ကလည်း `ref` ကို ယူပါတယ်: branch၊ tag ဒါမှမဟုတ် branch ဒါမှမဟုတ် tag ပေါ်က commit ရဲ့ lowercase SHA အပြည့်အစုံ။ Marketplace reference အရ SHA pin က v2.1.324 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပြီး (changelog က v2.1.325 မှာ စာရင်းပြုထားပါတယ်) `claude-plugins-official` လို reserved marketplace နာမည်အတွက် ငြင်းပါတယ်။ အဲဒီ version မတိုင်ခင် client တွေက အဲဒီလို pin ကို clone မလုပ်နိုင်တာမို့ ဒီလို pin လုပ်ထားတဲ့ marketplace က အဲဒီမှာ load မဖြစ်တော့ပါဘူး။

**Source နာမည် သက်သက်နဲ့ `metadata.pluginRoot` (v2.1.239)**: Marketplace ရဲ့ `metadata.pluginRoot` က အခု သက်ရောက်ပါပြီ — catalog ထဲက plugin source နာမည် သက်သက်က entry တိုင်းမှာ relative path အပြည့်အစုံ ရေးစရာမလိုဘဲ အဲဒီ root အောက်က directory ဆီ ရောက်ပါတယ်။

**claude.ai ကနေ sync လုပ်ထားတဲ့ skill တွေ (v2.1.239)**: claude.ai ကနေ sync လုပ်ထားတဲ့ plugin တွေက `name@synced` အဖြစ် ပေါ်ပါတယ်။ `claude plugin enable <name>@synced` နဲ့ `claude plugin disable <name>@synced` မှာ အဲဒီလို ညွှန်းပါ။ Sync လုပ်ထားတဲ့ plugin က နာမည်တူ install လုပ်ထားတဲ့ plugin ကို ဘယ်တော့မှ override မလုပ်ပါဘူး — နှစ်ခုလုံး အတူရှိပြီး `@synced` suffix နဲ့ ခွဲခြားပါတယ်။

<a id="archive-source-v21224"></a>

#### `archive` source (v2.1.224+)

HTTPS ကနေ zip တစ်ခုနဲ့ plugin ကို install လုပ်ပါ — git clone မလို၊ npm install မလိုပါဘူး။

```json
{
  "source": "archive",
  "url": "https://cdn.example.com/lint-plugin-1.2.0.zip",
  "sha256": "3b1f0c2e9a7d4f5b8c6e1a2d3f4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b"
}
```

| Field | လိုအပ်လား | မှတ်ချက် |
|-------|----------|-------|
| `url` | လို | **HTTPS ပဲ ရပါတယ်။** `http://`၊ loopback၊ link-local နဲ့ cloud-metadata host တွေကို ငြင်းပါတယ် — **redirect အဆင့်တိုင်း** မှာ ပြန်စစ်တာမို့ redirect က သင့်ကို block ထားတဲ့ host ဆီ ခိုးမပို့နိုင်ပါဘူး |
| `sha256` | မလို | Hex character 64 လုံး။ မကိုက်ရင် install က `Plugin archive integrity check failed` နဲ့ fail ဖြစ်ပါတယ် |

Archive တွေကို **256 MiB** အထိ ကန့်သတ်ထားပါတယ်။ ကိုယ်တိုင် build မလုပ်ထားတဲ့ အရာမှန်သမျှအတွက် `sha256` ကို pin လုပ်ပါ — မလုပ်ရင် URL ကို ထိန်းချုပ်သူက သင့် session ထဲမှာ run မယ့် code ကို ထိန်းချုပ်ပါတယ်။

<a id="command-source-v21229"></a>

#### `command` source (v2.1.229+)

Plugin ဘယ်မှာရှိလဲကို local မှာ install လုပ်ထားတဲ့ tool တစ်ခုကို ဆုံးဖြတ်ခိုင်းပါ။ Internal
package manager က သင့် plugin တွေကို fetch လုပ်ပြီး နေရာချပုံကို သိပြီးသားဆိုရင် အသုံးဝင်ပါတယ်။

```json
{
  "source": "command",
  "command": "acme-plugin-resolver --print-dir",
  "timeout": 60,
  "mode": "copy"
}
```

စည်းကမ်းက တင်းကျပ်ပါတယ်: **command က stdout မှာ line တစ်ကြောင်းတည်း အတိအကျ print ထုတ်ပြီး
code 0 နဲ့ exit ဖြစ်ရပါမယ်။** အဲဒီ line က plugin အပြည့်အစုံပါတဲ့ directory ရဲ့ absolute path ဖြစ်ပါတယ်။

| Field | လိုအပ်လား | Default | မှတ်ချက် |
|-------|----------|---------|-------|
| `command` | လို | — | Run မယ့် command |
| `timeout` | မလို | `60` (စက္ကန့်) | အများဆုံး 600 |
| `mode` | မလို | `"copy"` | `"copy"` က directory ကို snapshot ယူပါတယ်။ `"link"` က symlink လုပ်တာမို့ edit တွေက live ဖြစ်ပါတယ် |

Command ကို session တိုင်း ပြန် resolve လုပ်ပြီး ရလဒ်ကို restart မလိုဘဲ အသုံးချပါတယ်။
အဖွဲ့အစည်းတွေက ဒီ source type ကို `disableCommandPluginSources` နဲ့ လုံးဝ block လုပ်နိုင်ပါတယ်။

Reserved marketplace နာမည်တွေထဲမှာ အခု `first-party-plugins` နဲ့ `healthcare` ပါလာပါပြီ (v2.1.205) — ဒါတွေကို official အသုံးအတွက် ထိန်းထားပြီး စိတ်ကြိုက် marketplace က ယူလို့ မရပါဘူး။

<a id="distribution-methods"></a>

### ဖြန့်ဝေနည်းတွေ

**GitHub (အကြံပြု)**:
```bash
# User တွေက သင့် marketplace ကို ထည့်ပါတယ်
/plugin marketplace add owner/repo-name
```

**တခြား git service တွေ** (URL အပြည့်အစုံ လိုပါတယ်):
```bash
/plugin marketplace add https://gitlab.com/org/marketplace-repo.git
```

`gitlab.com` repo URL သက်သက်တွေ — nested subgroup တွေ အပါအဝင် — ကို `github.com` URL တွေလိုပဲ
clone လုပ်ပါတယ် (v2.1.232)။ **Scheme မပါမဖြစ် လိုပါတယ်**: v2.1.196 ကစပြီး
`gitlab.example.com/team/plugins` သက်သက်ကို မမှန်တဲ့ `owner/repo` shorthand အဖြစ် ငြင်းတာမို့
`https://gitlab.com/company/plugins.git` ပုံစံ အပြည့်အစုံကို သုံးပါ။ v2.1.232 က GitLab
token-family secret redaction ကိုလည်း ထည့်ပြီး `gh` မှာ ရှိပြီးသား sandbox နဲ့ credential-path
ကာကွယ်မှုကို `glab` CLI ကိုလည်း ပေးခဲ့ပါတယ်။

**Private repository တွေ**: Git credential helper တွေ ဒါမှမဟုတ် environment token တွေကနေ ထောက်ပံ့ပါတယ်။ User တွေမှာ repository ကို read access ရှိရပါမယ်။ HTTPS ပေါ်မှာ Claude Code က git ရဲ့ prompt တွေနဲ့ askpass program တွေ (`GIT_ASKPASS` အပါအဝင်) ကို ပိတ်ထားတာမို့ credential ကို ကြိုသိမ်းထားရပါမယ်၊ ဥပမာ `gh auth login` နဲ့ `gh auth setup-git` နဲ့။

**Directory submission**: ပိုကျယ်ကျယ် ဖြန့်ဝေဖို့ plugin တွေကို [claude.ai/directory/manage](https://claude.ai/directory/manage) က developer portal ကနေ Anthropic ရဲ့ directory ဆီ တင်ပါ။ Anthropic ရဲ့ official marketplace `claude-plugins-official` က directory portal ကနေ submission လက်မခံပါဘူး။

<a id="managing-marketplaces"></a>

### Marketplace တွေကို စီမံခြင်း

```bash
# Marketplace CLI command တွေ
claude plugin marketplace add <source>       # Marketplace ထည့်ပါ (GitHub, URL, local)
claude plugin marketplace update [name]      # Catalog index ကို refresh လုပ်ပါ
claude plugin marketplace remove <name>      # Marketplace ကို ဖယ်ရှားပါ
claude plugin marketplace list               # Configure လုပ်ထားတဲ့ marketplace တွေကို စာရင်းပြပါ
```

> **အရေးကြီး**: `marketplace update` က plugin catalog (install လုပ်လို့ရတာတွေ) ကိုပဲ refresh လုပ်ပါတယ်။ Install လုပ်ထားတဲ့ plugin တွေကို update **မလုပ်ပါဘူး**။ Install လုပ်ထားတဲ့ သတ်မှတ် plugin တွေကို update လုပ်ဖို့ `plugin update <name>` ကို သုံးပါ။

<a id="strict-mode"></a>

### Strict mode

Marketplace definition တွေက local `plugin.json` file တွေနဲ့ ဘယ်လို ဆက်စပ်လဲ ထိန်းချုပ်ပါ:

| Setting | အပြုအမူ |
|---------|----------|
| `strict: true` (default) | Local `plugin.json` က အာဏာပိုင်ဖြစ်ပြီး marketplace entry က ဖြည့်စွက်ပါတယ် |
| `strict: false` | Marketplace entry က plugin definition တစ်ခုလုံး ဖြစ်ပါတယ် |

`strictKnownMarketplaces` နဲ့ **အဖွဲ့အစည်း ကန့်သတ်ချက်တွေ**:

| Value | သက်ရောက်မှု |
|-------|--------|
| Set မထား | ကန့်သတ်ချက် မရှိ — user တွေ ဘယ် marketplace မဆို ထည့်နိုင်ပါတယ် |
| Empty array `[]` | Lockdown — ဘယ် marketplace မှ ခွင့်မပြုပါ |
| Source object တွေရဲ့ array | Allowlist — ကိုက်ညီတဲ့ marketplace တွေကိုပဲ ထည့်နိုင်ပါတယ် |

```json
{
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "my-org/*" },
    { "source": "github", "repo": "trusted-vendor/*" }
  ]
}
```

> **သတိပေးချက်**: `strictKnownMarketplaces` နဲ့ strict mode မှာ user တွေက allowlist ထဲက marketplace တွေကနေပဲ plugin တွေ install လုပ်နိုင်ပါတယ်။ ထိန်းချုပ်ထားတဲ့ plugin ဖြန့်ဝေမှု လိုအပ်တဲ့ enterprise environment တွေအတွက် အသုံးဝင်ပါတယ်။

<a id="plugin-installation--lifecycle"></a>

## Plugin Install လုပ်ခြင်းနဲ့ Lifecycle

```mermaid
graph LR
    A["ရှာဖွေ"] -->|Browse| B["Marketplace"]
    B -->|ရွေး| C["Plugin Page"]
    C -->|ကြည့်| D["Components"]
    D -->|Install| E["/plugin install"]
    E -->|ထုတ်ယူ| F["Configure"]
    F -->|Activate| G["အသုံးပြု"]
    G -->|စစ်| H["Update"]
    H -->|ရနိုင်| G
    G -->|ပြီး| I["Disable"]
    I -->|နောက်မှ| J["Enable"]
    J -->|ပြန်| G
```

<a id="plugin-features-comparison"></a>

## Plugin Feature နှိုင်းယှဉ်ချက်

| Feature | Slash Command | Skill | Subagent | Plugin |
|---------|---------------|-------|----------|--------|
| **Installation** | Manual copy | Manual copy | Manual config | Command တစ်ခု |
| **Setup အချိန်** | 5 မိနစ် | 10 မိနစ် | 15 မိနစ် | 2 မိနစ် |
| **Bundling** | File တစ်ခုတည်း | File တစ်ခုတည်း | File တစ်ခုတည်း | အများအပြား |
| **Versioning** | Manual | Manual | Manual | အလိုအလျောက် |
| **Team နဲ့ မျှဝေခြင်း** | File copy | File copy | File copy | Install ID |
| **Update တွေ** | Manual | Manual | Manual | အလိုအလျောက် ရနိုင် |
| **Dependency တွေ** | မရှိ | မရှိ | မရှိ | ပါနိုင် |
| **Marketplace** | မရှိ | မရှိ | မရှိ | ရှိ |
| **ဖြန့်ဝေမှု** | Repository | Repository | Repository | Marketplace |

<a id="plugin-cli-commands"></a>

## Plugin CLI Command တွေ

Plugin operation အားလုံးကို CLI command အဖြစ် ရနိုင်ပါတယ်:

```bash
claude plugin install <name>@<marketplace>   # Marketplace ကနေ install လုပ်ပါ
claude plugin uninstall <name>               # Plugin ကို ဖယ်ရှားပါ
claude plugin update <name>                  # Install လုပ်ထားတဲ့ plugin ကို နောက်ဆုံး version အထိ update လုပ်ပါ
claude plugin list                           # Install လုပ်ထားတဲ့ plugin တွေကို စာရင်းပြပါ
claude plugin enable <name>                  # Disable လုပ်ထားတဲ့ plugin ကို enable လုပ်ပါ
claude plugin disable <name>                 # Plugin ကို disable လုပ်ပါ
claude plugin validate <path>                # <path> မှာရှိတဲ့ plugin ဖွဲ့စည်းပုံကို validate လုပ်ပါ
claude plugin tag [path]                     # {name}--v{version} release git tag ကို ဖန်တီးပါ (v2.1.118+)
claude plugin prune                          # ပိုင်ရှင်မဲ့ အလိုအလျောက် install ထားတဲ့ plugin dependency တွေကို ဖယ်ရှားပါ (v2.1.121+)
claude plugin uninstall <name> --prune       # Uninstall လုပ်ပြီး ပိုင်ရှင်မဲ့ dependency တွေကို ဆက်တိုက် ရှင်းပါ (v2.1.121+)
claude plugin details <name>                 # Inventory နဲ့ turn တစ်ခုစာ ခန့်မှန်း token ကုန်ကျစရိတ်ကို ပြပါ (v2.1.139+)
claude plugin configure <name>@<marketplace> # Plugin ရဲ့ option တွေနဲ့ set မထားရသေးတာတွေကို ပြပါ၊ --values-stdin နဲ့ stdin ကနေ value တွေ သိမ်းပါ (v2.1.285+)
claude plugin init <name>                    # Plugin အသစ်ကို scaffold လုပ်ပါ (alias: claude plugin new)
```

**Alias တွေ**: `init` အတွက် `claude plugin new`၊ `uninstall` အတွက် `remove` / `rm`၊ `list` အတွက် `ls` နဲ့ `prune` အတွက် `autoremove`။

**သိထားသင့်တဲ့ flag တွေ:**

| Command | Flag | ရည်ရွယ်ချက် |
|---------|------|---------|
| `plugin init` | `--with <components...>` | သတ်မှတ်ထားတဲ့ component folder တွေကို scaffold လုပ်ပါတယ်: `skills`, `agents`, `hooks`, `mcp`, `lsp`, `output-style`, `channel` |
| `plugin init` | `-f`, `--force` | ရှိပြီးသား `.claude-plugin/` directory ကို overwrite လုပ်ပါတယ် |
| `plugin install` | `--config <key=value>` | Install လုပ်ချိန်မှာ `userConfig` option ကို set ပါတယ်။ v2.1.285 ကစပြီး `<server>.<key>=<value>` က bundle လုပ်ထားတဲ့ `.mcpb` MCP server ရဲ့ ကိုယ်ပိုင် setting ကို set တာမို့ `/plugin` → Configure ကို မသွားဘဲ စတင်ပါတယ် |
| `plugin install` | `-y`, `--yes` | Confirmation prompt မပါဘဲ command တွေကို လက်ခံပါတယ် |
| `plugin list` | `--available` | Marketplace တွေကနေ ရနိုင်တဲ့ plugin တွေကိုလည်း စာရင်းပြပါတယ် (`--json` လိုပါတယ်) |
| `plugin tag` | `--push` | Tag ဖန်တီးပြီးနောက် remote ဆီ push လုပ်ပါတယ် |
| `plugin tag` | `--dry-run` | Tag မဖန်တီးဘဲ ဘာကို tag လုပ်မလဲ print ထုတ်ပါတယ် |
| `plugin validate` | `--strict` | Warning တွေကို error အဖြစ် သတ်မှတ်ပါတယ် |
| `plugin validate` | `--json` | စက်ဖတ်လို့ရတဲ့ validation report ကို ထုတ်ပါတယ် (v2.1.259+) |

`claude plugin validate` က `.mcp.json` entry တွေကိုလည်း စစ်ပြီး (v2.1.281+) `outputStyles`၊ `themes`၊ `monitors` ဒါမှမဟုတ် `lspServers` path တွေ မရှိရင် ဒါမှမဟုတ် plugin directory ပြင်ပကို ညွှန်ရင် fail ဖြစ်ပါတယ် (v2.1.283+)။ Plugin ရဲ့ README မှာ marketplace ကနေ install လုပ်တဲ့ line မပါရင် paste လုပ်ဖို့ line နဲ့အတူ `Advice` block ကိုလည်း print ထုတ်ပါတယ်။ Advice က `--strict` နဲ့တောင် verdict ဒါမှမဟုတ် exit code ကို မပြောင်းပါဘူး (v2.1.295+)။ v2.1.323 ကစပြီး plugin ရဲ့ TypeScript hooks module ကိုလည်း type-check လုပ်ပြီး တွေ့ချက်တစ်ခုချင်းစီကို warning အဖြစ် report လုပ်တာမို့ `--strict` က အဲဒါပေါ်မှာ fail ဖြစ်ပါတယ်။ Mod ရဲ့ `engine.create` hook က ထည့်၊ ချန်ထား ဒါမှမဟုတ် အစားထိုးတဲ့ `$` noun တွေကို စာရင်းပြပြီး `engine.create` hook ကို လက်ခံတဲ့ ပုံစံတစ်မျိုးတည်းနဲ့ မရေးထားတဲ့ mod ကို fail လုပ်ပါတယ်၊ install လုပ်ထားတဲ့ mod တွေကတော့ ဆက် load ဖြစ်ပါတယ်။ ဒီ ထပ်ဆောင်းချက် သုံးခုက changelog ကနေ ယူထားတာဖြစ်ပြီး CLI reference မှာ မပါသေးပါဘူး။ v2.1.325 ကစပြီး plugin loading က plugin folder ထဲက မလုံခြုံတဲ့ path နဲ့ link တချို့ကို ကျော်ပြီး `claude plugin validate` က report လုပ်ပါတယ် (changelog ကနေ ယူထားတာ)။

နမူနာ: `claude plugin tag ./my-plugin` က plugin ဆီ **path** ကို ယူပါတယ် (version string မဟုတ်ပါ)။ `plugin.json` ကနေ ထုတ်ယူတဲ့ `{name}--v{version}` git tag ကို ဖန်တီးပြီး `plugin.json` နဲ့ ပတ်လည်က marketplace entry တို့ ကိုက်ညီလား validate လုပ်ပါတယ်။ ဖြန့်ဝေဖို့ plugin release တွေ ထုတ်ရာမှာ အကြံပြုတဲ့ နည်းလမ်း ဖြစ်ပါတယ်။

`claude plugin prune` က ကိုယ်ပိုင် dependency တွေ ဆွဲယူလာတဲ့ marketplace plugin တွေကို install ဒါမှမဟုတ် uninstall လုပ်ပြီးနောက် အသုံးဝင်ပါတယ် — parent plugin ကို ဖယ်ရှားပြီးသား အလိုအလျောက် install ထားတဲ့ plugin တွေကို ဖယ်ရှားပါတယ်။ `plugin uninstall --prune` က အဲဒီ ဆက်တိုက်ရှင်းလင်းမှုကို အဆင့်တစ်ဆင့်တည်းနဲ့ လုပ်ပါတယ်။

> **Dependency enforcement (v2.1.143)**: တခြား enable ဖြစ်နေတဲ့ plugin က target ကို မှီခိုနေဆဲဆိုရင် `claude plugin disable <name>` က **ငြင်းပါတယ်** (dependency graph ပျက်သွားမှာမို့)။ `claude plugin enable <name>` က တစ်ခုချင်းစီအတွက် သီးခြား enable လုပ်ခိုင်းမယ့်အစား confirmation prompt တစ်ကြိမ်ပြီးနောက် **transitive dependency တွေကို force-enable လုပ်ပါတယ်**။ မှီခိုသူတွေကို နောက်မှ ဖယ်ရှားခဲ့တဲ့ dependency တွေကို ရှင်းဖို့ `claude plugin prune` ကို သုံးပါ။ v2.1.319 ကစပြီး `claude plugin update`၊ `/plugin` **Update now** နဲ့ background auto-update က plugin version အသစ်က ထည့်တဲ့ dependency တွေကိုလည်း install လုပ်ပါတယ်။

<a id="claude-plugin-details-name-v21139"></a>

### `claude plugin details <name>` (v2.1.139+)

`claude plugin details <name>` က plugin ရဲ့ component inventory အပြည့်အစုံ — skill၊ hook၊ MCP server၊ LSP server၊ background monitor၊ slash command — နဲ့အတူ **turn တစ်ခုစာ (နဲ့ invocation တစ်ခုစာ) ခန့်မှန်း token ကုန်ကျစရိတ်** ကို print ထုတ်ပါတယ်။ Plugin ကို မသုံးခင် ချိန်ဆဖို့ သုံးပါ၊ အထူးသဖြင့် context ကန့်သတ်ချက်ရှိတဲ့ model တွေမှာ။

Output နမူနာ (အတိုချုံ့):

```text
plugin: code-reviewer (1.2.0)
skills:        3      hooks: 2      mcp: 1      lsp: 0      monitors: 0
commands:      /review, /security-review
projected ctx: +1,420 tokens per turn  ·  +9,800 tokens per /review invocation
```

LSP server တွေကို v2.1.142 မှာ details pane ထဲ ထည့်ခဲ့ပါတယ်။ [Plugin Marketplace](#plugin-marketplace) မှာ ဖော်ပြထားတဲ့ marketplace browse pane ရဲ့ ခန့်မှန်း context ကုန်ကျစရိတ် (v2.1.143) ကိုလည်း ကြည့်ပါ။

<a id="claude-plugin-eval-v21269"></a>

### `claude plugin eval` (v2.1.269+)

`claude plugin eval` က plugin ရဲ့ eval suite ကို run ပြီး အမှတ်ပေးထားတဲ့၊ ပြန်ထုတ်လို့ရတဲ့ ရလဒ်တွေကို report လုပ်တာမို့ skill ဒါမှမဟုတ် agent ကို ပြောင်းလိုက်တာ တကယ် တိုးတက်လား သိနိုင်ပါတယ်။ ရလဒ်တွေက JSON နဲ့ HTML report အဖြစ် ပြန်လာပါတယ်။ v2.1.283 ကစပြီး git install လုပ်ထားရင် git 2.31 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပါတယ်။

```bash
claude plugin eval            # Plugin ရဲ့ eval suite ကို run ပါ
claude plugin eval --help     # Option စာရင်း အပြည့်အစုံ
```

`--disallow-tools <tools…>` နဲ့ case တစ်ခုချင်းစီရဲ့ `disallowed_tools` field က Agent လို built-in tool တွေကို eval run တွေကနေ ဖယ်ထားပါတယ် (v2.1.299)။

<a id="machine-readable-output-with---json-v21268"></a>

### `--json` နဲ့ စက်ဖတ်လို့ရတဲ့ output (v2.1.268+)

`--json` ကို `install`၊ `uninstall`၊ `update`၊ `enable` နဲ့ `disable` မှာ လက်ခံတာမို့ plugin စီမံခန့်ခွဲမှုကို CI မှာ script ရေးလို့ရပါတယ်။ `claude plugin list --json` ရဲ့ row တစ်ခုချင်းစီမှာ `errorDetails` နဲ့ `noteDetails` ပါတာမို့ fail ဖြစ်နေတဲ့ plugin က ဒုတိယ command မလိုဘဲ သူ့ကိုယ်သူ ရှင်းပြပါတယ်။ v2.1.323 ကစပြီး `claude plugin install --json` ရလဒ်မှာ `unsetOptionCount` လည်း ပါပါတယ်: set မထားရသေးတဲ့ `userConfig` option အရေအတွက် (changelog ကနေ ယူထားတာ၊ CLI reference ရဲ့ JSON result format မှာ မပါသေးပါ)။

```bash
claude plugin install my-plugin@my-marketplace --json
claude plugin list --json
```

<a id="accepting-an-exact-command-with---accept-command-v21271"></a>

### `--accept-command` နဲ့ command အတိအကျကို လက်ခံခြင်း (v2.1.271+)

`install` နဲ့ `update` ပေါ်က `--accept-command <sha256>` က အကုန်လက်ခံတဲ့ `-y` အစား ယခင် `--json` run က ပြခဲ့တဲ့ command ကို အတိအကျ လက်ခံပါတယ်။

```bash
claude plugin install my-plugin@my-marketplace --accept-command <sha256>
```

<a id="installing-from-a-marketplace-you-havent-added-v21275"></a>

### မထည့်ရသေးတဲ့ marketplace ကနေ install လုပ်ခြင်း (v2.1.275+)

Session ထဲမှာ `/plugin install <plugin> --marketplace <source>` က marketplace ကို inline ညွှန်းပြီး install မလုပ်ခင် ထည့်ဖို့ ကမ်းလှမ်းတာမို့ marketplace ရှာပြီး ထည့်တာက သီးခြားအဆင့် မဟုတ်တော့ပါဘူး။ Shell ကနေ `claude plugin install <plugin> --marketplace <source>` ကလည်း အတူတူ လုပ်ပါတယ် (v2.1.292+): လိုရင် `claude plugin marketplace add` နဲ့ policy check တူတူအောက်မှာ marketplace ကို ထည့်ပြီး plugin ကို install လုပ်ပါတယ်။

```bash
/plugin install deploy-helper --marketplace your-org/plugins
claude plugin install deploy-helper --marketplace your-org/plugins   # အတူတူပဲ၊ shell ကနေ (v2.1.292+)
```

<a id="installation-methods"></a>

## Install လုပ်နည်းတွေ

<a id="from-marketplace"></a>

### Marketplace ကနေ
```bash
/plugin install plugin-name
# ဒါမှမဟုတ် CLI ကနေ:
claude plugin install plugin-name@marketplace-name
```

**ချက်ချင်း သက်ရောက်လား?** **v2.1.221** ကစပြီး အများအားဖြင့် သက်ရောက်ပါတယ် — install summary ရဲ့
နောက်ဆုံး line ကို ဖတ်ပါ:

| Install summary က ပြောတာ | အဓိပ္ပာယ် |
|---|---|
| `Plugin is now active.` | Claude Code က install ရဲ့ အစိတ်အပိုင်းအဖြစ် plugin ကို activate လုပ်ပြီးပါပြီ။ ဘာမှ ထပ်လုပ်စရာ မလိုပါ။ |
| `Run /reload-plugins to activate.` | Plugin ကို install လုပ်ပြီးပေမဲ့ live မဖြစ်သေးပါ — activate လုပ်ရင် prompt cache ကို ပျက်စေမှာမို့ ဒါမှမဟုတ် activate ကြိုးစားတာ fail ဖြစ်ခဲ့လို့ပါ။ |

v2.1.221 မတိုင်ခင်က `/reload-plugins` ကို run ဒါမှမဟုတ် restart မလုပ်မချင်း ဘယ် install မှ လက်ရှိ session မှာ
မသက်ရောက်ခဲ့တာမို့ guide အဟောင်းတွေက အဲဒီအဆင့်ကို ခြွင်းချက်မရှိ လုပ်ရမယ်လို့ ဖော်ပြထားပါတယ်။

<a id="enable--disable-with-auto-detected-scope"></a>

### Enable / Disable (scope ကို အလိုအလျောက် သိရှိ)
```bash
/plugin enable plugin-name
/plugin disable plugin-name
```

`/plugin` interface က မသုံးတဲ့ plugin တွေကို ပြပေးတာမို့ ရှင်းလင်းနိုင်ပါတယ် (v2.1.187+)။ Plugin ရဲ့ `plugin.json` `name` က marketplace entry နာမည်နဲ့ မတူရင်လည်း enable/disable က အလုပ်လုပ်ပါတယ် (v2.1.195+)။

<a id="listing-installed-plugins-v21163"></a>

### Install လုပ်ထားတဲ့ plugin တွေကို စာရင်းပြခြင်း (v2.1.163)
လက်ရှိ session မှာ ဘယ် plugin တွေ active ဖြစ်နေလဲ အတည်ပြုပါ:
```bash
/plugin list             # install လုပ်ထားတဲ့ plugin အားလုံး
/plugin list --enabled   # enable လုပ်ထားတဲ့ plugin တွေပဲ
/plugin list --disabled  # disable လုပ်ထားတဲ့ plugin တွေပဲ
```

<a id="local-plugin-for-development"></a>

### Local Plugin (development အတွက်)
```bash
# Local test အတွက် CLI flag (plugin အများအပြားအတွက် ထပ်ခါထပ်ခါ သုံးလို့ရ)
claude --plugin-dir ./path/to/plugin
claude --plugin-dir ./plugin-a --plugin-dir ./plugin-b

# --plugin-dir က .zip archive path ကိုလည်း လက်ခံပါတယ် (v2.1.128+)
claude --plugin-dir ./my-plugin.zip

# လက်ရှိ session အတွက် URL ကနေ plugin .zip archive ကို fetch လုပ်ပါ (v2.1.129+၊ ထပ်ခါထပ်ခါ သုံးလို့ရ)
claude --plugin-url https://example.com/releases/my-plugin-0.3.0.zip
```

> **Loading အပြောင်းအလဲတွေ (v2.1.325)**: `--plugin-dir` plugin တွေထဲက `.claude/skills` folder တွေက သူတို့အပေါ်ဘက်မှာ စတင်ခဲ့တဲ့ session ကနေ load မဖြစ်တော့ပါဘူး။ အစား plugin folder ထဲမှာ Claude Code ကို စတင်ပါ (changelog က ဒါကို ထည့်ထားပြီး docs မှာ မပါသေးပါ)။ Plugin MCP bundle တွေ (`.mcpb`၊ `.dxt`) က အခု plugin ရဲ့ folder ထဲက `.mcpb-cache` အစား plugins root အောက်က `mcpb/` ထဲမှာ unpack ဖြစ်တာမို့ read-only plugin folder တွေ load ဖြစ်ပြီး URL ကနေ fetch လုပ်ထားတဲ့ bundle က တစ်ကြိမ် ပြန် download ဖြစ်ပါတယ်။ Plugin loading docs က `mcpb/` folder ကို v2.1.324 လို့ ဖော်ပြပြီး changelog က အဲဒီ အပြောင်းအလဲကို v2.1.325 မှာ စာရင်းပြုထားပါတယ်။

<a id="from-git-repository"></a>

### Git Repository ကနေ
```bash
/plugin marketplace add username/repo                    # GitHub repo ကို marketplace အဖြစ် ထည့်ပါ
/plugin install plugin-name@marketplace-name             # ပြီးရင် အဲဒီကနေ plugin ကို install လုပ်ပါ
/plugin install plugin-name --marketplace username/repo  # ဒါမှမဟုတ် အဆင့်တစ်ဆင့်တည်းနဲ့ နှစ်ခုလုံး (v2.1.275+)
```

<a id="auto-update"></a>

## Auto-Update

Claude Code က startup မှာ marketplace တွေနဲ့ install လုပ်ထားတဲ့ plugin တွေကို အလိုအလျောက် update လုပ်နိုင်ပါတယ်။

| Marketplace အမျိုးအစား | Auto-Update Default | ဖွင့်/ပိတ် လုပ်ပုံ |
|------------------|---------------------|---------------|
| Official (`claude-plugins-official`) | ✅ ဖွင့်ထား | `/plugin` → Marketplaces → Select |
| Third-party / Local | ❌ ပိတ်ထား | UI လမ်းကြောင်း အတူတူ |

Auto-update run တဲ့အခါ Claude Code က:
1. Marketplace catalog ကို refresh လုပ်ပါတယ်
2. Install လုပ်ထားတဲ့ plugin တွေကို နောက်ဆုံး version တွေအထိ update လုပ်ပါတယ်
3. Plugin တစ်ခုချင်းစီအတွက် ရလဒ်ကို report လုပ်ပါတယ်: Claude Code က update ရဲ့ အစိတ်အပိုင်းအဖြစ် activate လုပ်ခဲ့ရင် `Plugin is now active.`၊ မလုပ်ခဲ့ရင် `Run /reload-plugins to activate.`

<a id="environment-variables"></a>

### Environment Variable တွေ

| Variable | သက်ရောက်မှု |
|----------|--------|
| `DISABLE_AUTOUPDATER=1` | Auto-update အားလုံးကို ပိတ်ပါတယ် (Claude Code + plugin တွေ) |
| `DISABLE_AUTOUPDATER=1` + `FORCE_AUTOUPDATE_PLUGINS=1` | Plugin update တွေကို ထားပြီး Claude Code update တွေကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` | (v2.1.141+) SSH remote ရနိုင်ရင်တောင် `claude plugin install` ကို GitHub plugin source တွေကို SSH အစား HTTPS နဲ့ clone လုပ်ခိုင်းပါတယ်။ SSH key မရှိတဲ့ CI runner ဒါမှမဟုတ် container တွေမှာ သုံးပါ။ |

```bash
# Auto-update အားလုံးကို ပိတ်ပါ
export DISABLE_AUTOUPDATER=1

# Plugin auto-update တွေကိုပဲ ထားပါ
export DISABLE_AUTOUPDATER=1
export FORCE_AUTOUPDATE_PLUGINS=1

# SSH key မရှိတဲ့ CI runner — plugin install တွေအတွက် HTTPS ကို အတင်းသုံးပါ
export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1
claude plugin install code-review@claude-plugins-official
```

> **Remote session plugin loading (v2.1.179)**: Remote session တွေမှာ plugin loading performance ကို v2.1.179 မှာ မြှင့်တင်ခဲ့တာမို့ remote session ကို ချိတ်ဆက်တဲ့အခါ plugin တွေ ပိုမြန်မြန် ရနိုင်ပါတယ်။

<a id="when-to-create-a-plugin"></a>

## Plugin ကို ဘယ်အချိန် ဖန်တီးမလဲ

```mermaid
graph TD
    A["Plugin ဖန်တီးသင့်လား?"]
    A -->|Component အများအပြား လို| B{"Command အများအပြား<br/>ဒါမှမဟုတ် subagent<br/>ဒါမှမဟုတ် MCP?"}
    B -->|ဟုတ်| C["✅ Plugin ဖန်တီးပါ"]
    B -->|မဟုတ်| D["Feature တစ်ခုချင်း သုံးပါ"]
    A -->|Team workflow| E{"Team နဲ့<br/>မျှဝေမလား?"}
    E -->|ဟုတ်| C
    E -->|မဟုတ်| F["Local Setup အဖြစ် ထားပါ"]
    A -->|ရှုပ်ထွေးတဲ့ setup| G{"Auto configuration<br/>လိုလား?"}
    G -->|ဟုတ်| C
    G -->|မဟုတ်| D
```

<a id="plugin-use-cases"></a>

### Plugin အသုံးပြုပုံတွေ

| အသုံးပြုပုံ | အကြံပြုချက် | အကြောင်းရင်း |
|----------|-----------------|-----|
| **Team Onboarding** | ✅ Plugin သုံးပါ | ချက်ချင်း setup၊ configuration အားလုံး |
| **Framework Setup** | ✅ Plugin သုံးပါ | Framework အလိုက် command တွေကို စုစည်းပေး |
| **Enterprise Standard တွေ** | ✅ Plugin သုံးပါ | ဗဟိုကနေ ဖြန့်ဝေ၊ version control |
| **Task အမြန် Automation** | ❌ Command သုံးပါ | မလိုအပ်ဘဲ ရှုပ်ထွေး |
| **နယ်ပယ်တစ်ခုတည်း ကျွမ်းကျင်မှု** | ❌ Skill သုံးပါ | လေးလွန်းတယ်၊ skill ကို သုံးပါ |
| **အထူးပြု Analysis** | ❌ Subagent သုံးပါ | Manual ဖန်တီး ဒါမှမဟုတ် skill ကို သုံးပါ |
| **Live Data Access** | ❌ MCP သုံးပါ | Standalone၊ မစုစည်းပါနဲ့ |

<a id="testing-a-plugin"></a>

## Plugin ကို Test လုပ်ခြင်း

Publish မလုပ်ခင် `--plugin-dir` CLI flag (plugin အများအပြားအတွက် ထပ်ခါထပ်ခါ သုံးလို့ရ) နဲ့ plugin ကို local မှာ test လုပ်ပါ:

```bash
claude --plugin-dir ./my-plugin
claude --plugin-dir ./my-plugin --plugin-dir ./another-plugin

# --plugin-dir က directory တွေအပြင် .zip archive တွေကိုလည်း လက်ခံပါတယ် (v2.1.128+)
claude --plugin-dir ./my-plugin.zip

# --plugin-url က ဒီ session အတွက် URL ကနေ plugin .zip ကို fetch လုပ်ပါတယ် (v2.1.129+၊ ထပ်ခါထပ်ခါ သုံးလို့ရ)
claude --plugin-url https://example.com/releases/my-plugin-0.3.0.zip
```

ဒါက သင့် plugin ကို load လုပ်ပြီးသားနဲ့ Claude Code ကို launch လုပ်တာမို့ ဒါတွေကို လုပ်နိုင်ပါတယ်:
- Slash command အားလုံး ရနိုင်လား စစ်ဆေးခြင်း
- Subagent နဲ့ agent တွေ မှန်မှန်ကန်ကန် အလုပ်လုပ်လား test လုပ်ခြင်း
- MCP server တွေ မှန်မှန်ကန်ကန် ချိတ်ဆက်လား အတည်ပြုခြင်း
- Hook run တာကို validate လုပ်ခြင်း
- LSP server configuration တွေကို စစ်ခြင်း
- Configuration error ရှိမရှိ စစ်ခြင်း

<a id="hot-reload"></a>

## Hot-Reload

Development လုပ်နေစဉ် plugin တွေက hot-reload ကို ထောက်ပံ့ပါတယ်။ Plugin file တွေကို ပြင်တဲ့အခါ Claude Code က အပြောင်းအလဲတွေကို အလိုအလျောက် သိနိုင်ပါတယ်။ ဒါနဲ့လည်း reload ကို အတင်းလုပ်နိုင်ပါတယ်:

```bash
/reload-plugins
```

ဒါက session ကို restart မလုပ်ဘဲ plugin manifest၊ command၊ agent၊ skill၊ hook နဲ့ MCP/LSP configuration အားလုံးကို ပြန်ဖတ်ပါတယ်။

<a id="managed-settings-for-plugins"></a>

## Plugin တွေအတွက် Managed Settings

Administrator တွေက managed settings သုံးပြီး အဖွဲ့အစည်းတစ်ခုလုံးမှာ plugin အပြုအမူကို ထိန်းချုပ်နိုင်ပါတယ်:

| Setting | ရှင်းလင်းချက် |
|---------|-------------|
| `enabledPlugins` | Default အနေနဲ့ enable လုပ်ထားတဲ့ plugin တွေရဲ့ allowlist |
| `enabledPlugins` (`false` လို့ set) | Plugin ကို block လုပ်ပါတယ်: managed settings ထဲက `"enabledPlugins": { "<plugin>@<marketplace>": false }` က scope တိုင်းမှာ install လုပ်တာကို block လုပ်ပြီး marketplace ကနေ ဖျောက်ထားပါတယ် |
| `extraKnownMarketplaces` | Default တွေအပြင် marketplace source တွေ ထပ်ထည့်ပါတယ်။ Managed settings ကနေ (v2.1.321+) ကြေညာထားတဲ့ နာမည်ကို တခြား source ကနေ ထည့်လို့ မရ၊ တခြားနေရာက entry ကို ဖျောက်ထားပြီး ကြေညာထားတဲ့ marketplace က စာရင်းပြုထားတဲ့ plugin တွေကို အဲဒီကနေ ပြန် install လုပ်ပါတယ်။ မကြေညာထားတဲ့ source ကနေ လွှဲယူပြီးနောက် သိမ်းထားတဲ့ data ကို `cleanupPeriodDays` အထိ၊ option နဲ့ secret တွေကို `claude plugin restore-set-aside` အထိ ဘေးဖယ်ထားပါတယ် |
| `strictKnownMarketplaces` | User တွေ ဘယ် marketplace တွေ ထည့်ခွင့်ရှိလဲ ကန့်သတ်ပါတယ် (managed-only၊ v2.1.117 ကစပြီး plugin lifecycle event တိုင်းမှာ အတင်းစစ်ပါတယ်) |
| `blockedMarketplaces` | Marketplace blocklist။ v2.1.117 ကစပြီး plugin lifecycle event တိုင်းမှာ အတင်းစစ်ပါတယ်။ v2.1.119 ကစပြီး `hostPattern` / `pathPattern` regex field တွေကို ထောက်ပံ့ပါတယ် |
| `allowedChannelPlugins` | Session တွေထဲ message push လုပ်ခွင့်ရှိတဲ့ [channel](https://code.claude.com/docs/en/channels) plugin တွေရဲ့ allowlist (entry တွေက `marketplace` နဲ့ `plugin` ကို ညွှန်းပါတယ်) |
| `disableCommandPluginSources` | `command` plugin source type ကို အဖွဲ့အစည်းတစ်ခုလုံးမှာ block လုပ်ပါတယ် (v2.1.229+) |

> **ပိုသုံးရလွယ်တဲ့ alias တွေ (v2.1.232)**: `additionalMarketplaces` ကို
> `extraKnownMarketplaces` ရဲ့ alias အဖြစ်၊ `allowedMarketplaces` ကို `strictKnownMarketplaces` ရဲ့ alias အဖြစ် လက်ခံပါတယ်။
> တရားဝင် settings reference က နှစ်ခုလုံးကို
> [Marketplace key aliases](https://code.claude.com/docs/en/settings-reference#marketplace-key-aliases) အောက်မှာ စာရင်းပြုထားပါတယ်။
> Version အဟောင်းတွေက alias တွေကို လျစ်လျူရှုတာမို့ canonical key တွေကို ဆက်သုံးတာ စိတ်ချရပါတယ်။

> **Owner wildcard တွေ (v2.1.223+)**: `"owner/*"` entry က GitHub owner တစ်ယောက်အောက်က marketplace
> repo အားလုံးကို allow ဒါမှမဟုတ် block လုပ်ပါတယ်။ **`strictKnownMarketplaces` နဲ့
> `blockedMarketplaces` မှာပဲ လက်ခံပါတယ်။** `github` source ပေါ်တဲ့ တခြားနေရာတိုင်း —
> `extraKnownMarketplaces` နဲ့ `/plugin marketplace add` အပါအဝင် — မှာ `repo` value က
> repository တစ်ခုတည်းကို ညွှန်းရပါမယ်။

> **အဖွဲ့အစည်း plugin တွေနဲ့ `pluginDigests`**: Managed settings က ကြေညာ၊ enable လုပ်ပြီး `prependPlugins` ဒါမှမဟုတ် `appendPlugins` ထဲမှာ စာရင်းပြုထားတဲ့ remote marketplace ရဲ့ plugin တွေကို အခု အဖွဲ့အစည်းရဲ့ plugin အဖြစ် သတ်မှတ်ပါတယ်။ Mods admin docs က ဒါကို v2.1.324 လို့ ဖော်ပြပြီး changelog က v2.1.325 မှာ စာရင်းပြုထားပါတယ်။ `pluginDigests` က v2.1.325 ကစပြီး deprecated ဖြစ်ပြီး လျစ်လျူရှုပါတယ်။ Changelog က ဒါကို ထည့်ထားပြီး docs မှာ မပါသေးပါ။

ဒီ settings တွေကို managed configuration file တွေကနေ အဖွဲ့အစည်းအဆင့်မှာ သတ်မှတ်နိုင်ပြီး user-level settings တွေထက် ဦးစားပေးပါတယ်။

<a id="plugin-security"></a>

## Plugin လုံခြုံရေး

Plugin subagent တွေက အောက်ပါ frontmatter key တွေကို **လျစ်လျူရှုပါတယ်** (agent က load ဖြစ်ဆဲဖြစ်ပြီး key တွေက ဘာသက်ရောက်မှုမှ မရှိပါ):

- `hooks` -- Subagent တွေက event handler တွေကို register မလုပ်နိုင်ပါ
- `mcpServers` -- Subagent တွေက MCP server တွေကို configure မလုပ်နိုင်ပါ
- `permissionMode` -- Subagent တွေက permission model ကို override မလုပ်နိုင်ပါ
- `initialPrompt` -- Plugin agent တွေက ပထမ prompt ကို အလိုအလျောက် submit မလုပ်နိုင်ပါ

Agent file က hook ဒါမှမဟုတ် MCP server တွေကို ကိုယ်တိုင် မထည့်နိုင်ပါဘူး။ အဲဒါတွေကို plugin-level hook နဲ့ MCP server တွေအဖြစ် ထည့်ပေးပါ။ Character 256 ထက်ရှည်တဲ့ frontmatter `name` ကိုလည်း လျစ်လျူရှုပြီး agent ကို သူ့ file နာမည်နဲ့ နာမည်ပေးပါတယ်။

<a id="publishing-a-plugin"></a>

## Plugin ကို Publish လုပ်ခြင်း

**Publish လုပ်ဖို့ အဆင့်တွေ:**

1. Component အားလုံးနဲ့ plugin ဖွဲ့စည်းပုံကို ဖန်တီးပါ
2. `.claude-plugin/plugin.json` manifest ကို ရေးပါ
3. Documentation ပါတဲ့ `README.md` ကို ဖန်တီးပါ
4. `claude --plugin-dir ./my-plugin` နဲ့ local မှာ test လုပ်ပါ
5. `claude plugin tag ./my-plugin` (v2.1.118+) နဲ့ release ကို tag လုပ်ပါ — plugin ရဲ့ **path** ကို ယူပြီး `plugin.json` ကနေ ထုတ်ယူတဲ့ `{name}--v{version}` git tag ကို ဖန်တီးပါတယ်
6. Plugin marketplace ဆီ တင်ပါ
7. Review လုပ်ပြီး approve ရယူပါ
8. Marketplace မှာ publish ဖြစ်ပါပြီ
9. User တွေက command တစ်ခုတည်းနဲ့ install လုပ်နိုင်ပါတယ်

**Submission နမူနာ:**

````markdown
# PR Review Plugin

## Description
Complete PR review workflow with security, testing, and documentation checks.

## What's Included
- 3 slash commands for different review types
- 3 specialized subagents
- GitHub MCP integration
- A pre-review hook that checks the git repository

## Installation
```bash
claude --plugin-dir ./07-plugins/pr-review
```

## Features
✅ Security analysis
✅ Test coverage checking
✅ Documentation verification
✅ Code quality assessment
✅ Performance impact analysis

## Usage
```text
/pr-review:review-pr
/pr-review:check-security
/pr-review:check-tests
```

## Requirements
- Claude Code 2.1+
- Node.js and Docker
- A GitHub personal access token in `GITHUB_TOKEN`
````

<a id="plugin-vs-manual-configuration"></a>

## Plugin နဲ့ Manual Configuration နှိုင်းယှဉ်ချက်

**Manual Setup (2 နာရီကျော်):**
- Slash command တွေကို တစ်ခုချင်း install လုပ်ရ
- Subagent တွေကို တစ်ခုချင်း ဖန်တီးရ
- MCP တွေကို သီးခြားစီ configure လုပ်ရ
- Hook တွေကို manual setup လုပ်ရ
- အားလုံးကို document လုပ်ရ
- Team နဲ့ မျှဝေရ (သူတို့ မှန်မှန်ကန်ကန် configure လုပ်မယ်လို့ မျှော်လင့်ရ)

**Plugin နဲ့ (2 မိနစ်):**
```bash
claude --plugin-dir ./07-plugins/pr-review
# ✅ အားလုံး install နဲ့ configure လုပ်ပြီး
# ✅ ချက်ချင်း သုံးဖို့ အသင့်
# ✅ Team က setup အတိအကျကို ပြန်ထုတ်နိုင်
```

<a id="best-practices"></a>

## Best Practice တွေ

<a id="dos-"></a>

### လုပ်သင့်တာတွေ ✅
- ရှင်းလင်းပြီး အဓိပ္ပာယ်ပေါ်တဲ့ plugin နာမည်တွေ သုံးပါ
- ပြည့်စုံတဲ့ README ထည့်ပါ
- Plugin ကို မှန်မှန်ကန်ကန် version လုပ်ပါ (semver)
- Component အားလုံးကို အတူတကွ test လုပ်ပါ
- လိုအပ်ချက်တွေကို ရှင်းရှင်းလင်းလင်း document လုပ်ပါ
- အသုံးပြုပုံ နမူနာတွေ ပေးပါ
- Error handling ထည့်ပါ
- ရှာတွေ့လွယ်အောင် သင့်တော်တဲ့ tag တွေ ပေးပါ
- Backward compatibility ကို ထိန်းထားပါ
- Plugin တွေကို ရည်ရွယ်ချက်တစ်ခုတည်း၊ တစ်စုတစ်စည်းတည်း ဖြစ်အောင် ထားပါ
- ပြည့်စုံတဲ့ test တွေ ထည့်ပါ
- Dependency အားလုံးကို document လုပ်ပါ

<a id="donts-"></a>

### မလုပ်သင့်တာတွေ ❌
- မဆက်စပ်တဲ့ feature တွေကို မစုစည်းပါနဲ့
- Credential တွေကို hardcode မလုပ်ပါနဲ့
- Test ကို မကျော်ပါနဲ့
- Documentation ကို မမေ့ပါနဲ့
- ထပ်နေတဲ့ plugin တွေ မဖန်တီးပါနဲ့
- Versioning ကို လျစ်လျူမရှုပါနဲ့
- Component dependency တွေကို မလိုအပ်ဘဲ မရှုပ်ထွေးစေပါနဲ့
- Error တွေကို ချောချောမွေ့မွေ့ ကိုင်တွယ်ဖို့ မမေ့ပါနဲ့

<a id="installation-instructions"></a>

## Install လုပ်ပုံ လမ်းညွှန်

<a id="installing-from-marketplace"></a>

### Marketplace ကနေ Install လုပ်ခြင်း

1. **ရနိုင်တဲ့ plugin တွေကို browse လုပ်ပါ** (**Discover** tab က သင့် marketplace တွေက plugin တွေကို စာရင်းပြပြီး `/plugin list` က install လုပ်ထားတဲ့ plugin တွေကိုပဲ ပြပါတယ်):
   ```bash
   /plugin
   ```

2. **Plugin အသေးစိတ်ကို ကြည့်ပါ:** အသေးစိတ်ကို ဖွင့်ဖို့ **Discover** tab မှာ plugin ကို ရွေးပါ။ (`claude plugin details plugin-name` က plugin load ဖြစ်ပြီးမှပဲ အလုပ်လုပ်ပါတယ်: install လုပ်ထားပြီး ဒါမှမဟုတ် `--plugin-dir` နဲ့ ပေးထားပြီး။)

3. **Plugin ကို install လုပ်ပါ:**
   ```bash
   /plugin install plugin-name
   ```

<a id="installing-from-local-path"></a>

### Local Path ကနေ Install လုပ်ခြင်း

```bash
# /plugin install က name@marketplace လိုပါတယ်။ Path target ဆိုရင် "marketplace not found" လို့ report လုပ်ပါတယ်
claude --plugin-dir ./path/to/plugin-directory
```

<a id="installing-from-github"></a>

### GitHub ကနေ Install လုပ်ခြင်း

```bash
/plugin marketplace add username/repo                    # GitHub repo ကို marketplace အဖြစ် ထည့်ပါ
/plugin install plugin-name@marketplace-name             # ပြီးရင် အဲဒီကနေ plugin ကို install လုပ်ပါ
/plugin install plugin-name --marketplace username/repo  # ဒါမှမဟုတ် အဆင့်တစ်ဆင့်တည်းနဲ့ နှစ်ခုလုံး (v2.1.275+)
```

<a id="listing-installed-plugins"></a>

### Install လုပ်ထားတဲ့ Plugin တွေကို စာရင်းပြခြင်း

```bash
/plugin list             # install လုပ်ထားတဲ့ plugin အားလုံး
/plugin list --enabled   # enable လုပ်ထားတဲ့ plugin တွေပဲ
/plugin list --disabled  # disable လုပ်ထားတဲ့ plugin တွေပဲ
```

<a id="updating-a-plugin"></a>

### Plugin ကို Update လုပ်ခြင်း

CLI ပုံစံကို သုံးပါ — [`plugin update`](https://code.claude.com/docs/en/plugins-reference) အောက်မှာ document လုပ်ထားတာနဲ့ update ရနိုင်တဲ့အခါ Claude Code ကိုယ်တိုင် ညွှန်ပြတာက ဒီပုံစံပါ:

```bash
claude plugin update plugin-name
```

<a id="disablingenabling-a-plugin"></a>

### Plugin ကို Disable/Enable လုပ်ခြင်း

```bash
# ယာယီ disable လုပ်ပါ
/plugin disable plugin-name

# ပြန် enable လုပ်ပါ
/plugin enable plugin-name
```

<a id="uninstalling-a-plugin"></a>

### Plugin ကို Uninstall လုပ်ခြင်း

```bash
/plugin uninstall plugin-name
```

<a id="related-concepts"></a>

## ဆက်စပ် Concept တွေ

အောက်ပါ Claude Code feature တွေက plugin တွေနဲ့ အတူတကွ အလုပ်လုပ်ပါတယ်:

- **[Slash Commands](../01-slash-commands/)** - Plugin တွေထဲ စုစည်းထားတဲ့ command တစ်ခုချင်းစီ
- **[Memory](../02-memory/)** - Plugin တွေအတွက် persistent context
- **[Skills](../03-skills/)** - Plugin တွေထဲ ထုပ်ပိုးလို့ရတဲ့ နယ်ပယ်ဆိုင်ရာ ကျွမ်းကျင်မှု
- **[Subagents](../04-subagents/)** - Plugin component အဖြစ် ပါဝင်တဲ့ အထူးပြု agent တွေ
- **[MCP Servers](../05-mcp/)** - Plugin တွေထဲ စုစည်းထားတဲ့ Model Context Protocol integration တွေ
- **[Hooks](../06-hooks/)** - Plugin workflow တွေကို trigger လုပ်တဲ့ event handler တွေ

<a id="complete-example-workflow"></a>

## Workflow နမူနာ အပြည့်အစုံ

<a id="pr-review-plugin-full-workflow"></a>

### PR Review Plugin ရဲ့ Workflow အပြည့်အစုံ

```
1. User: /pr-review:review-pr

2. Plugin က run ပါတယ်:
   ├── pre-review.js hook (UserPromptExpansion) က git repo ကို validate လုပ်ပါတယ်
   ├── GitHub MCP က PR data ကို fetch လုပ်ပါတယ်
   ├── security-reviewer subagent က security ကို analyze လုပ်ပါတယ်
   ├── test-checker subagent က coverage ကို စစ်ဆေးပါတယ်
   └── performance-analyzer subagent က performance ကို စစ်ပါတယ်

3. ရလဒ်တွေကို ပေါင်းစပ်ပြီး ပြပါတယ်:
   ✅ Security: No critical issues
   ⚠️  Testing: Coverage 65% (recommend 80%+)
   ✅ Performance: No significant impact
   📝 12 recommendations provided
```

<a id="troubleshooting"></a>

## Troubleshooting

<a id="plugin-wont-install"></a>

### Plugin Install မရဘူး
- Claude Code version ကိုက်ညီလား စစ်ပါ: `claude --version`
- JSON validator နဲ့ `plugin.json` syntax ကို စစ်ပါ
- Internet connection ကို စစ်ပါ (remote plugin တွေအတွက်)
- Permission တွေကို ပြန်ကြည့်ပါ: `ls -la plugin/`

<a id="components-not-loading"></a>

### Component တွေ Load မဖြစ်ဘူး
- `plugin.json` ထဲက path တွေက တကယ့် directory ဖွဲ့စည်းပုံနဲ့ ကိုက်လား စစ်ပါ
- File permission တွေကို စစ်ပါ: `chmod +x scripts/`
- Component file syntax ကို ပြန်ကြည့်ပါ
- Component inventory ကို စစ်ပါ: `claude plugin details plugin-name`

<a id="mcp-connection-failed"></a>

### MCP Connection Fail ဖြစ်တယ်
- Environment variable တွေ မှန်မှန်ကန်ကန် set ထားလား စစ်ပါ
- MCP server installation နဲ့ health ကို စစ်ပါ
- `/mcp` နဲ့ MCP server status ကို စစ်ပါ
- Plugin ရဲ့ `.mcp.json` ထဲက MCP configuration ကို ပြန်ကြည့်ပါ

<a id="commands-not-available-after-install"></a>

### Install ပြီးနောက် Command တွေ မရဘူး
- Plugin install အောင်မြင်လား သေချာပါစေ: `/plugin list`
- Plugin enable ဖြစ်နေလား စစ်ပါ: `/plugin list --enabled`
- Active ဖြစ်ပြီလား စစ်ပါ — [Install လုပ်နည်းတွေ](#installation-methods) ထဲက install summary လမ်းညွှန်ကို ကြည့်ပါ: `Plugin is now active.` ဆိုရင် ဘာမှ လုပ်စရာ မလိုပါ၊ `Run /reload-plugins to activate.` ဆိုရင် အဲဒီ command ကို run ပါ (restart မလိုပါ)
- ရှိပြီးသား command တွေနဲ့ နာမည်ထပ်နေလား စစ်ပါ

<a id="plugin-shows-version-unknown"></a>

### Plugin က Version `unknown` လို့ ပြတယ်

Git ကနေ ယူထားတဲ့ plugin အတွက် `claude plugin list` က `Version: unknown` လို့ ပြရင် Claude Code ကို v2.1.302+ အထိ update လုပ်ပါ (`claude update`)၊ ပြီးရင် `claude plugin marketplace update <marketplace>` နဲ့ `claude plugin update <plugin>@<marketplace>` ကို run ပါ။ `plugin update` က run တစ်ကြိမ်မှာ scope တစ်ခုပဲ ပြန်ရေးတာမို့ `unknown` ပြနေဆဲ block မှန်သမျှအတွက် `--scope project` (ဒါမှမဟုတ် block ရဲ့ တခြား `Scope:` value) နဲ့ ပြန် run ပါ။

<a id="hook-execution-issues"></a>

### Hook Run တဲ့ ပြဿနာတွေ
- Hook file တွေမှာ permission မှန်လား စစ်ပါ
- Hook syntax နဲ့ event နာမည်တွေကို စစ်ပါ
- Error အသေးစိတ်အတွက် hook log တွေကို ပြန်ကြည့်ပါ
- ဖြစ်နိုင်ရင် hook တွေကို manual test လုပ်ပါ

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- [Official Plugins Documentation](https://code.claude.com/docs/en/plugins)
- [Discover Plugins](https://code.claude.com/docs/en/discover-plugins)
- [Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Plugins Reference](https://code.claude.com/docs/en/plugins-reference)
- [MCP Server Reference](https://modelcontextprotocol.io/)
- [Subagent Configuration Guide](../04-subagents/README.md)
- [Hook System Reference](../06-hooks/README.md)

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/plugins-reference
- https://code.claude.com/docs/en/changelog#2-1-172
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/plugin-marketplaces
- https://code.claude.com/docs/en/discover-plugins.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.118
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.141
- https://github.com/anthropics/claude-code/releases/tag/v2.1.142
- https://github.com/anthropics/claude-code/releases/tag/v2.1.143
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/model-config
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/plugins/cli-reference
- https://code.claude.com/docs/en/plugin-evals
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/plugins/install
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/plugins/mods/overview
- https://code.claude.com/docs/en/plugins/mods/create
- https://code.claude.com/docs/en/plugins/mods/reference
- https://github.com/anthropics/claude-code/releases/tag/v2.1.287
- https://github.com/anthropics/claude-code/releases/tag/v2.1.292
- https://code.claude.com/docs/en/plugins-reference#monitors
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/plugins/manifest-reference
- https://code.claude.com/docs/en/plugins/marketplace-reference
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/plugins/components
- https://code.claude.com/docs/en/plugins/publish
- https://code.claude.com/docs/en/plugins/overview
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/plugins/components#executables
- https://code.claude.com/docs/en/plugins/security
- https://code.claude.com/docs/en/changelog#2-1-310
- https://code.claude.com/docs/en/plugins/components#monitors
- https://code.claude.com/docs/en/plugins/manifest-reference#monitors
- https://code.claude.com/docs/en/settings-reference#what-runs-under-allowmanagedhooksonly
- https://code.claude.com/docs/en/plugins/loading#skills-directory-plugins-blocked-by-managed-settings
- https://code.claude.com/docs/en/plugins/org#keep-skills-directory-plugins-loading
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/plugins/mods/events#change-or-refuse-a-settings-read
- https://code.claude.com/docs/en/plugins/mods/events#check-whether-a-tool-call-is-read-only
- https://code.claude.com/docs/en/plugins/mods/gallery#draw-an-image-inside-tmux
- https://code.claude.com/docs/en/plugins/mods/admin#know-what-happens-by-default
- https://code.claude.com/docs/en/plugins/create-marketplace#keep-unused-submodules-out-of-the-clone
- https://code.claude.com/docs/en/plugins/marketplace-reference#git-submodules-in-the-marketplace-repository
- https://code.claude.com/docs/en/plugins/troubleshooting#a-plugin-installed-from-a-git-repository-shows-version-unknown
- https://code.claude.com/docs/en/plugins/host-marketplace
- https://code.claude.com/docs/en/plugins/components#frontmatter-fields-in-plugin-agents
- https://code.claude.com/docs/en/plugins/anthropic-marketplaces#deprecated-claude-code-plugins-marketplace
- https://code.claude.com/docs/en/github-actions#run-a-skill
- https://code.claude.com/docs/en/plugins/cli-reference#advice-on-the-readme
- https://code.claude.com/docs/en/plugins/create-marketplace#host-your-marketplace
- https://code.claude.com/docs/en/plugins/mods/create#ask-claude-for-a-mod
- https://code.claude.com/docs/en/plugins/mods/create#sessions-where-a-mod-claude-writes-cant-load
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/plugins/org#require-a-marketplace-and-its-plugins
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/plugins/troubleshooting#language-server-doesnt-start
- https://code.claude.com/docs/en/plugins/marketplace-reference#marketplace-sources
- https://code.claude.com/docs/en/plugins/loading#find-plugins-on-disk
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/plugins/mods/admin#install-your-organizations-mods
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
