<!-- i18n-source: 06-hooks/README.md -->
<!-- i18n-source-sha: 7af3b2f -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="hooks"></a>

# Hooks

Hook တွေဆိုတာ Claude Code session တွေအတွင်းမှာ သတ်မှတ်ထားတဲ့ event တွေဖြစ်လာတဲ့အခါ အလိုအလျောက် အလုပ်လုပ်ပေးတဲ့ script တွေ ဖြစ်ပါတယ်။ Automation၊ validation၊ permission စီမံခန့်ခွဲမှုနဲ့ စိတ်ကြိုက် workflow တွေကို လုပ်နိုင်စေပါတယ်။

<a id="overview"></a>

## အကျဉ်းချုပ်

Hook တွေဆိုတာ Claude Code မှာ သတ်မှတ်ထားတဲ့ event တွေဖြစ်လာတဲ့အခါ အလိုအလျောက် run တဲ့ action တွေ (shell command၊ HTTP webhook၊ LLM prompt၊ MCP tool call ဒါမှမဟုတ် subagent evaluation) ဖြစ်ပါတယ်။ JSON input ကို လက်ခံပြီး ရလဒ်ကို exit code နဲ့ JSON output တွေကနေ ပြန်ပြောပါတယ်။

**အဓိက feature တွေ:**
- Event-driven automation
- JSON အခြေပြု input/output
- `command`၊ `http`၊ `mcp_tool`၊ `prompt` နဲ့ `agent` hook type တွေကို ထောက်ပံ့ခြင်း
- Tool အလိုက် hook တွေအတွက် pattern matching

<a id="configuration"></a>

## Configuration

Hook တွေကို settings file တွေထဲမှာ သတ်မှတ်ထားတဲ့ ဖွဲ့စည်းပုံနဲ့ configure လုပ်ပါတယ်:

- `~/.claude/settings.json` - User settings (project အားလုံး)
- `.claude/settings.json` - Project settings (မျှဝေလို့ရ၊ commit လုပ်ထား)
- `.claude/settings.local.json` - Local project settings (commit မလုပ်ထား)
- Managed policy - အဖွဲ့အစည်းတစ်ခုလုံးအတွက် settings
- Plugin `hooks/hooks.json` - Plugin scope hook တွေ
- Skill/Agent frontmatter - Component သက်တမ်းအတွင်း hook တွေ

<a id="basic-configuration-structure"></a>

### အခြေခံ Configuration ဖွဲ့စည်းပုံ

```json
{
  "hooks": {
    "EventName": [
      {
        "matcher": "ToolPattern",
        "hooks": [
          {
            "type": "command",
            "command": "your-command-here",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

**အဓိက field တွေ:**

| Field | ရှင်းလင်းချက် | နမူနာ |
|-------|-------------|---------|
| `matcher` | Tool နာမည်တွေနဲ့ ကိုက်ဖို့ pattern (case-sensitive) | `"Write"`, `"Edit\|Write"`, `"*"` |
| `hooks` | Hook definition တွေရဲ့ array | `[{ "type": "command", ... }]` |
| `type` | Hook type: `"command"` (bash)၊ `"prompt"` (LLM)၊ `"http"` (webhook)၊ `"mcp_tool"` (MCP tool ခေါ်ခြင်း၊ v2.1.118+) ဒါမှမဟုတ် `"agent"` (subagent) | `"command"` |
| `command` | Run မယ့် shell command | `"$CLAUDE_PROJECT_DIR/.claude/hooks/format.sh"` |
| `timeout` | မထည့်လည်းရတဲ့ timeout (စက္ကန့်)။ Default: command/http/mcp_tool အတွက် 600၊ prompt အတွက် 30၊ agent အတွက် 60။ Prompt နဲ့ agent hook တွေမှာ 1 အောက် တန်ဖိုးကို 1 စက္ကန့်လို့ ယူပါတယ် (v2.1.312+)။ | `30` |
| `once` | `true` ဆိုရင် ပထမဆုံး အောင်မြင်တဲ့ run ပြီးတာနဲ့ hook ကို ဖယ်ရှားပါတယ် (fail/block/timeout ဖြစ်တဲ့ run တွေမှာ ဆက်ထားပါတယ်)။ Skill frontmatter မှာပဲ ရပါတယ်။ Settings နဲ့ agent frontmatter မှာ လျစ်လျူရှုပါတယ် | `true` |
| `async` | `true` ဆိုရင် block မလုပ်ဘဲ background မှာ run ပါတယ် | `true` |
| `asyncRewake` | `true` ဆိုရင် background မှာ run ပြီး exit code 2 ဖြစ်ရင် Claude ကို နှိုးပါတယ်။ `async` ပါပြီးသား ဖြစ်ပါတယ်။ | `true` |
| `shell` | `"bash"` ဒါမှမဟုတ် `"powershell"` ကို လက်ခံပါတယ်။ Default က `"bash"` ဖြစ်ပြီး Windows မှာ Git Bash install မလုပ်ထားရင် `"powershell"` ဖြစ်ပါတယ်။ PowerShell hook ရဲ့ exit code 2 က v2.1.309 ကစမှ block လုပ်ပါတယ်။ PowerShell guard hook ကို အားမကိုးခင် upgrade လုပ်ပါ။ | `"bash"` |
| `statusMessage` | Hook run နေစဉ် ပြမယ့် စိတ်ကြိုက် spinner message | `"Formatting…"` |
| `onFailure` | Command ဒါမှမဟုတ် HTTP hook fail ဖြစ်တဲ့အခါ (မစနိုင်၊ timeout ဖြစ်၊ မမျှော်လင့်တဲ့ code နဲ့ exit ဖြစ်) action ကို ဘာလုပ်မလဲ: `"continue"` (default) ဒါမှမဟုတ် `"block"` (v2.1.295+)။ Agent SDK hook callback တွေမှာတော့ matcher ပေါ်မှာ set ပါတယ်: TypeScript မှာ `onFailure: "block"` (Agent SDK v0.3.317+) ဒါမှမဟုတ် Python မှာ `on_failure="block"` (v0.2.177+) က callback fail ဖြစ်တဲ့အခါ action ကို run ခွင့်မပေးဘဲ block လုပ်ပါတယ်။ | `"block"` |

> **မှတ်ချက်**: Event တချို့က default timeout ကို လျှော့ပါတယ်။ `UserPromptSubmit` က `command`၊ `http` နဲ့ `mcp_tool` default ကို 30 စက္ကန့်အထိ လျှော့ပြီး `MessageDisplay` က 10 စက္ကန့်အထိ လျှော့ပါတယ်။ `SessionEnd` hook တွေက 1.5 စက္ကန့် budget ကို မျှသုံးပါတယ်။ Settings ထဲမှာ hook တစ်ခုချင်းစီအတွက် `timeout` ကို ပိုရှည်အောင် set ထားရင် Claude Code က အဲဒီ budget ကို 60 စက္ကန့်အထိ လိုက်တိုးပေးပါတယ်။ `claude -p` နဲ့ Agent SDK session တွေမှာ hook တွေ ကြာကြာ run နေစဉ် Claude Code က 30 စက္ကန့်တိုင်း progress heartbeat ပို့ပါတယ် (v2.1.323)၊ ဒါကြောင့် Claude Desktop လို host က အဲဒီ version ပါလာတာနဲ့ turn ကို hang ဖြစ်နေတယ်ထင်ပြီး မပိတ်တော့ပါဘူး။

<a id="matcher-patterns"></a>

### Matcher Pattern တွေ

| Pattern | ရှင်းလင်းချက် | နမူနာ |
|---------|-------------|---------|
| တိကျတဲ့ string | သတ်မှတ်ထားတဲ့ tool နဲ့ ကိုက်ပါတယ် | `"Write"` |
| Regex pattern | Tool အများအပြားနဲ့ ကိုက်ပါတယ် | `"Edit\|Write"` |
| Comma ခြားထားတာ | စာရင်းထဲက ဘယ် tool နဲ့မဆို ကိုက်ပါတယ် (v2.1.191+) | `"Write,Edit"` |
| Wildcard | Tool အားလုံးနဲ့ ကိုက်ပါတယ် | `"*"` ဒါမှမဟုတ် `""` |
| MCP tool တွေ | Server နဲ့ tool pattern | `"mcp__memory__.*"` |

> **Matcher တွေကို အတိအကျ ကိုက်ပါတယ် (v2.1.195+)။** Hyphen ပါတဲ့ identifier (ဥပမာ hyphen ပါတဲ့ MCP tool နာမည်) က တခြား tool တစ်ခုနဲ့ substring အဖြစ် မတော်တဆ မကိုက်တော့ပါဘူး။ `"Write,Edit"` လို comma ခြားထားတဲ့ matcher တွေက စာရင်းထဲက ဘယ် tool မှာမဆို fire ဖြစ်ပါတယ် — build အဟောင်းတွေမှာ ဘာမှမပြောဘဲ ဘယ်တော့မှ fire မဖြစ်ခဲ့ပါဘူး။

**InstructionsLoaded matcher တန်ဖိုးတွေ:**

| Matcher Value | ရှင်းလင်းချက် |
|---------------|-------------|
| `session_start` | Session စတင်ချိန်မှာ load လုပ်တဲ့ instruction တွေ |
| `nested_traversal` | Nested directory တွေကို ဖြတ်သွားစဉ် load လုပ်တဲ့ instruction တွေ |
| `path_glob_match` | Path glob pattern ကိုက်လို့ load လုပ်တဲ့ instruction တွေ |

<a id="narrowing-with-if-conditions-tool-argument-paths"></a>

### `if` condition တွေနဲ့ ကျဉ်းအောင် စစ်ခြင်း (tool-argument path တွေ)

`matcher` field က hook ကို **tool နာမည်** (`"Write"`၊ `"Edit|Write"`၊ `"*"`) နဲ့ ရွေးပါတယ်။ Tool ရဲ့ **argument** တွေနဲ့ ပိုကျဉ်းအောင် စစ်ချင်ရင် — ဥပမာ edit က `src/` ကို ထိမှပဲ hook ကို run ဖို့ ဒါမှမဟုတ် secret file တွေကို ဖတ်တာကို ကာကွယ်ဖို့ — hook handler တစ်ခုချင်းစီမှာ `if` condition ထည့်ပါ။ ဒါက tool-name matcher နဲ့ မတူပါဘူး: `matcher` က *ဘယ် tool* လဲ ဆုံးဖြတ်ပြီး `if` က *ဘယ် call* လဲ ဆုံးဖြတ်ပါတယ်။

`if` က [permission-rule syntax](https://code.claude.com/docs/en/permissions) (`ToolName(pattern)`) ကို သုံးပြီး tool နာမည် **နဲ့** argument တွေကို တွဲစစ်ပါတယ်။ `Read`/`Edit`/`Write` အတွက် path pattern က gitignore semantics ကို လိုက်ပြီး permission rule တွေနဲ့ anchor တူတူ သုံးပါတယ်: `.env` လို နာမည်သက်သက်က ဘယ်အဆင့်မှာမဆို ကိုက်ပါတယ်၊ `src/**` က လက်ရှိ directory နဲ့ relative ဖြစ်ပါတယ်၊ `/src/**` က project root နဲ့၊ `~/...` က home directory နဲ့ relative ဖြစ်ပြီး `//...` က absolute filesystem path ဖြစ်ပါတယ်။

`if` field က `matcher` ပေါ်မှာ မဟုတ်ဘဲ **hook-handler အဆင့်** — `hooks` array ထဲမှာ `type` နဲ့ `command` တို့နဲ့ အဆင့်တူ — မှာ ရှိပါတယ်:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "if": "Edit(src/**)",
            "command": "./hooks/lint-src.sh"
          }
        ]
      },
      {
        "matcher": "Read",
        "hooks": [
          {
            "type": "command",
            "if": "Read(.env)",
            "command": "./hooks/block-secret-read.sh"
          }
        ]
      }
    ]
  }
}
```

မှန်ကန်တဲ့ `if` pattern နမူနာတွေ: `Edit(src/**)` (`src/` အောက်က edit တွေ)၊ `Read(~/.ssh/**)` (SSH key မှန်သမျှကို ဖတ်တာ)၊ `Read(.env)` (လက်ရှိ directory နဲ့ အောက်က `.env` မှန်သမျှ)၊ `Bash(git push *)` (`git push` subcommand တွေပဲ)။

> **v2.1.214 update**: Hook `if` condition ထဲက segment တစ်ခုတည်းပါတဲ့ `dir/**` pattern (`Edit(src/**)` လို) က အခု `<cwd>/dir` နဲ့ပဲ ကိုက်ပါတယ် — tree ထဲ ဘယ်အဆင့်မှာမဆိုရှိတဲ့ အဲဒီ directory နဲ့ မကိုက်တော့ပါဘူး။ အရင်က `src/**` က `foo/src/**` နဲ့လည်း ကိုက်ခဲ့ပါတယ်။ ဘယ်အဆင့်မှာမဆို ကိုက်ဖို့ လိုရင် `**/dir/**` ကို သုံးပါ။ **အရေးကြီး**: ဒီလို ကျဉ်းသွားတာက hook `if:` condition တွေနဲ့ allow-rule auto-approval မှာပဲ သက်ရောက်ပါတယ် — deny/ask permission rule တွေကတော့ `dir/**` ကို ဘယ်အဆင့်မှာမဆို ကိုက်ဆဲပါ။

> **v2.1.314 update**: `Monitor(tail *)` လို `if` pattern တွေက `Bash(tail *)` က Bash ရဲ့ command တွေနဲ့ ကိုက်သလိုပဲ Monitor tool စတင်တဲ့ shell command တွေနဲ့ ကိုက်ပါတယ်။ Matcher က `Bash` ဖြစ်တဲ့ hook တွေကလည်း Monitor ရဲ့ shell command တွေပေါ်မှာ run ပါတယ်။ အဲဒါတွေကို block ဒါမှမဟုတ် ask လုပ်လို့ရပေမဲ့ approve ဒါမှမဟုတ် ပြန်ရေးလို့ မရပါဘူး။

<a id="hook-types"></a>

## Hook အမျိုးအစားတွေ

Claude Code က hook type ငါးမျိုးကို ထောက်ပံ့ပါတယ်:

<a id="command-hooks"></a>

### Command Hook တွေ

Default hook type ဖြစ်ပါတယ်။ Shell command ကို run ပြီး JSON stdin/stdout နဲ့ exit code တွေကနေ ဆက်သွယ်ပါတယ်။

```json
{
  "type": "command",
  "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate.py\"",
  "timeout": 60
}
```

<a id="exec-form-args"></a>

#### Exec ပုံစံ (`args`)

> v2.1.139 မှာ ထည့်ခဲ့ပါတယ်။

Shell ပုံစံ `"command": "..."` အစား command hook က `args` array နဲ့ `execve()` ကနေ binary ကို တိုက်ရိုက် spawn လုပ်နိုင်ပါတယ်။ Shell parsing မရှိတာမို့ path placeholder တွေကို quote လုပ်စရာ ဘယ်တော့မှ မလိုဘဲ configuration က shell-injection bug တွေကနေ လွတ်ပါတယ်။

```json
{
  "type": "command",
  "command": "python3",
  "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/validate.py", "--strict"],
  "timeout": 60
}
```

`command` က အမြဲ လိုပါတယ်: `args` ကို set ထားရင် `command` က spawn လုပ်မယ့် executable (`PATH` ပေါ်မှာ ရှာ) ဖြစ်ပြီး `args` က သူ့ရဲ့ argument vector ဖြစ်ပါတယ်။ Pipe၊ redirection၊ `&&` chaining ဒါမှမဟုတ် shell expansion တွေ လိုရင် `args` ကို ချန်ထားပါ (shell ပုံစံ)။ Binary တစ်ခုကို argument တွေနဲ့ ခေါ်တဲ့အခါ `args` ကို သုံးပါ။

<a id="http-hooks"></a>

### HTTP Hook တွေ

> v2.1.63 မှာ ထည့်ခဲ့ပါတယ်။

Command hook တွေနဲ့ JSON input တူတူကို လက်ခံတဲ့ remote webhook endpoint တွေ ဖြစ်ပါတယ်။ HTTP hook တွေက JSON ကို URL ဆီ POST လုပ်ပြီး JSON response ကို ပြန်ရပါတယ်။ Sandboxing ဖွင့်ထားရင် HTTP hook တွေကို sandbox ကနေ ဖြတ်ပို့ပါတယ်။ လုံခြုံရေးအတွက် header value တွေထဲ environment variable ထည့်သုံး (interpolate) ဖို့ `allowedEnvVars` စာရင်းကို အတိအကျ ပေးဖို့ လိုပါတယ်။

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{
        "type": "http",
        "url": "https://my-webhook.example.com/hook"
      }]
    }]
  }
}
```

**အဓိက property တွေ:**
- `"type": "http"` -- ဒါက HTTP hook ဖြစ်ကြောင်း သတ်မှတ်ပါတယ်
- `"url"` -- webhook endpoint URL
- Sandbox ဖွင့်ထားရင် sandbox ကနေ ဖြတ်ပို့ပါတယ်
- `headers` value တွေထဲ environment variable interpolation လုပ်ဖို့ `allowedEnvVars` စာရင်းကို အတိအကျ ပေးဖို့ လိုပါတယ်

<a id="prompt-hooks"></a>

### Prompt Hook တွေ

Hook content က Claude အကဲဖြတ်မယ့် prompt ဖြစ်တဲ့ LLM-evaluated prompt တွေ ဖြစ်ပါတယ်။ Task ပြီးမပြီး ဉာဏ်ရှိရှိ စစ်ဖို့ `Stop` နဲ့ `SubagentStop` event တွေနဲ့ အဓိက သုံးပါတယ်။

```json
{
  "type": "prompt",
  "prompt": "Evaluate if Claude completed all requested tasks.",
  "timeout": 30
}
```

LLM က prompt ကို အကဲဖြတ်ပြီး structured decision တစ်ခု ပြန်ပေးပါတယ် (အသေးစိတ်ကို [Prompt-Based Hook တွေ](#prompt-based-hooks) မှာ ကြည့်ပါ)။

<a id="mcp-tool-hooks"></a>

### MCP Tool Hook တွေ

> v2.1.118 မှာ ထည့်ခဲ့ပါတယ်။

`mcp_tool` type က configure လုပ်ထားတဲ့ MCP tool ကို တိုက်ရိုက် ခေါ်ပါတယ်။ Configuration က shell command ဒါမှမဟုတ် URL အစား MCP server နဲ့ tool နာမည်ကို ကိုးကားပါတယ်။ Validation ဒါမှမဟုတ် တုံ့ပြန်မှု logic က configure လုပ်ထားတဲ့ MCP server ထဲမှာ ရှိပြီးသားဆိုရင် အသုံးဝင်ပါတယ်။

```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "mcp_tool",
    "server": "my-mcp-server",
    "tool": "validate_edit",
    "input": { "file_path": "${tool_input.file_path}" }
  }]
}
```

**အဓိက property တွေ:**
- `"type": "mcp_tool"` -- ဒါက MCP tool hook ဖြစ်ကြောင်း သတ်မှတ်ပါတယ်
- `"server"` -- configure လုပ်ထားတဲ့ MCP server ရဲ့ နာမည်
- `"tool"` -- အဲဒီ server ပေါ်မှာ ခေါ်မယ့် tool နာမည်
- `"input"` -- tool ကို ပေးမယ့် မထည့်လည်းရတဲ့ argument တွေ။ String value တွေမှာ hook ရဲ့ JSON input ကနေ `${path}` substitution ကို ထောက်ပံ့ပါတယ်၊ ဥပမာ `"${tool_input.file_path}"`

Tool ရဲ့ argument တွေက hook input ကနေ တိုက်ရိုက် မဟုတ်ဘဲ `input` (`${path}` substitution နဲ့) ကနေ လာပါတယ်။ MCP server တွေ configure လုပ်ဖို့ [MCP server setup](../05-mcp/README.md) ကို ကြည့်ပါ။ Claude Code က tool ရဲ့ အဖြေကို မဖတ်နိုင်ရင် (ဥပမာ stdio ဒါမှမဟုတ် HTTP server ကနေ 16 MiB ကျော်တဲ့ အဖြေ) `PreToolUse` `mcp_tool` hook က verdict မပေးဘဲ tool call ကို ငြင်းပါတယ် (v2.1.321၊ version အဟောင်းတွေမှာ hook ကို ကျော်ခဲ့ပါတယ်)။

<a id="agent-hooks"></a>

### Agent Hook တွေ

Condition တွေကို အကဲဖြတ်ဖို့ ဒါမှမဟုတ် ရှုပ်ထွေးတဲ့ စစ်ဆေးမှုတွေ လုပ်ဖို့ သီးသန့် agent တစ်ခုကို spawn လုပ်တဲ့ subagent အခြေပြု verification hook တွေ ဖြစ်ပါတယ်။ Prompt hook တွေ (turn တစ်ခုတည်း LLM evaluation) နဲ့ မတူဘဲ agent hook တွေက tool တွေကို သုံးပြီး အဆင့်များစွာ reasoning လုပ်နိုင်ပါတယ်။

> **မှတ်ချက်**: Agent hook တွေက experimental ဖြစ်ပြီး ပြောင်းလဲနိုင်ပါတယ်။

> **မှတ်ချက်**: v2.1.280 ကစပြီး agent hook တွေက `PermissionRequest` မှာ မ run တော့ပါဘူး — သူတို့ရဲ့ အဖြေက request ကို ဘယ်တော့မှ allow ဒါမှမဟုတ် deny မလုပ်နိုင်ခဲ့လို့ပါ။ အဲဒီမှာ decision object ပြန်ပေးတဲ့ command ဒါမှမဟုတ် HTTP hook ကို သုံးပါ (prompt hook ရဲ့ `ok: false` က `PermissionRequest` ပေါ်မှာ ဘာသက်ရောက်မှုမှ မရှိပါဘူး)။

```json
{
  "type": "agent",
  "prompt": "Verify the code changes follow our architecture guidelines. Check the relevant design docs and compare.",
  "timeout": 120
}
```

**အဓိက property တွေ:**
- `"type": "agent"` -- ဒါက agent hook ဖြစ်ကြောင်း သတ်မှတ်ပါတယ်
- `"prompt"` -- subagent အတွက် task ရှင်းလင်းချက်
- Agent က အကဲဖြတ်ဖို့ tool တွေ (Read၊ Grep၊ Bash စသည်) ကို သုံးနိုင်ပါတယ်
- Prompt hook တွေလိုပဲ structured decision ကို ပြန်ပေးပါတယ်

<a id="hook-events"></a>

## Hook Event တွေ

Claude Code က **hook event 33 ခု** ကို ထောက်ပံ့ပါတယ်:

| Event | Trigger ဖြစ်ချိန် | Matcher Input | Block လုပ်နိုင်လား | အသုံးများပုံ |
|-------|---------------|---------------|-----------|------------|
| **SessionStart** | Session စ/resume/clear/compact ဖြစ်ချိန် | startup/resume/clear/compact/fork | မရ | Environment setup |
| **Setup** | `--init-only` ဒါမှမဟုတ် `-p` နဲ့ `--init`/`--maintenance` (CI/script ပြင်ဆင်မှု) | `init`/`maintenance` | မရ | Tooling ပြင်ဆင်ခြင်း၊ dependency install |
| **InstructionsLoaded** | CLAUDE.md ဒါမှမဟုတ် rules file load ပြီးနောက် | Load အကြောင်းရင်း (`session_start`/`nested_traversal`/`path_glob_match`/`include`/`compact`) | မရ | Audit/observability logging |
| **UserPromptSubmit** | User က prompt ပို့ချိန် | (မရှိ) | ရ | Prompt တွေကို validate လုပ်ခြင်း |
| **UserPromptExpansion** | User ရိုက်တဲ့ slash command ဒါမှမဟုတ် MCP prompt က prompt အဖြစ် expand ဖြစ်ချိန် | Command နာမည် | ရ | Expand ဖြစ်တဲ့ prompt ကို ပြောင်းလဲ ဒါမှမဟုတ် စစ်ဆေးခြင်း |
| **PreToolUse** | Tool မ run ခင် | Tool နာမည် | ရ (allow/deny/ask/defer) | Input တွေကို validate၊ ပြင်ဆင်ခြင်း |
| **PermissionRequest** | Permission dialog ပြချိန် | Tool နာမည် | ရ | Auto-approve/deny |
| **PermissionDenied** | Auto mode က tool call ကို deny လုပ်ချိန် | Tool နာမည် | မရ | Logging၊ analytics၊ policy enforcement |
| **PostToolUse** | Tool အောင်မြင်ပြီးနောက် | Tool နာမည် | မရ | Context ထည့်ခြင်း၊ feedback |
| **PostToolUseFailure** | Tool run တာ fail ဖြစ်ချိန် | Tool နာမည် | မရ | Error handling၊ logging |
| **PostToolBatch** | Tool use batch တစ်ခု ပြီးပြီးနောက် | (မရှိ) | ရ | စုစည်း report လုပ်ခြင်း၊ batch validation |
| **Notification** | Notification ပို့ချိန် | Notification type | မရ | စိတ်ကြိုက် notification တွေ |
| **MessageDisplay** | Assistant message text ကို ပြနေစဉ် | (မရှိ) | မရ | ပြနေတဲ့ message text ကို ပြောင်းလဲ ဒါမှမဟုတ် ဖျောက်ခြင်း (v2.1.152) |
| **SubagentStart** | Subagent spawn ဖြစ်ချိန် | Agent type နာမည် | မရ | Subagent setup |
| **SubagentStop** | Subagent ပြီးဆုံးချိန် | Agent type နာမည် | ရ | Subagent validation |
| **Stop** | Claude က တုံ့ပြန်ပြီးချိန် | (မရှိ) | ရ | Task ပြီးမပြီး စစ်ခြင်း |
| **StopFailure** | API error က turn ကို အဆုံးသတ်ချိန် | Error type (`rate_limit`, `overloaded`, `server_error`, …) | မရ | Error recovery၊ logging |
| **TeammateIdle** | Agent team teammate idle ဖြစ်ချိန် | (မရှိ) | ရ | Teammate ညှိနှိုင်းခြင်း |
| **TaskCompleted** | Task ကို ပြီးပြီလို့ မှတ်ချိန် | (မရှိ) | ရ | Task ပြီးနောက် action တွေ |
| **TaskCreated** | TaskCreate နဲ့ task ဖန်တီးချိန် | (မရှိ) | ရ | Task tracking၊ logging |
| **ConfigChange** | Config file ပြောင်းချိန် | Config source (`user_settings`/`project_settings`/`local_settings`/`policy_settings`/`skills`) | ရ (policy မှလွဲ) | Config update တွေကို တုံ့ပြန်ခြင်း |
| **CwdChanged** | Working directory ပြောင်းချိန် | (မရှိ) | မရ | Directory အလိုက် setup |
| **DirectoryAdded** | Session အလယ်မှာ `/add-dir` ဒါမှမဟုတ် SDK `register_repo_root` control request နဲ့ working directory အသစ် register လုပ်ချိန် (v2.1.219) | `slash_command`/`register_repo_root` | မရ | အသစ်ထည့်တဲ့ directory အတွက် tooling setup |
| **FileChanged** | စောင့်ကြည့်ထားတဲ့ file ပြောင်းချိန် | စောင့်ကြည့်မယ့် filename တွေ (ဥပမာ `.envrc\|.env`) | မရ | File monitoring၊ rebuild |
| **PreCompact** | Context compaction မလုပ်ခင် | manual/auto | ရ | Compact မလုပ်ခင် action တွေ |
| **PostCompact** | Compaction ပြီးပြီးနောက် | (မရှိ) | မရ | Compact ပြီးနောက် action တွေ |
| **PreModelSwitch** | တောင်းဆိုထားတဲ့ model switch ကို Claude Code မအသုံးချခင် | ပြောင်းမယ့် model ရဲ့ canonical နာမည် (`to_model` ကနေ) | ရ | Model ပြောင်းတာကို ထိန်း ဒါမှမဟုတ် veto လုပ်ခြင်း |
| **PostModelSwitch** | Session ရဲ့ model ပြောင်းပြီးနောက်၊ Claude Code ကိုယ်တိုင် ပြောင်းတာ (resume မှာ model ကို ပြန်ထားတာလို) အပါအဝင် | ပြောင်းပြီး model ရဲ့ canonical နာမည် (`to_model` ကနေ) | မရ | Model ပြောင်းတာကို log ဒါမှမဟုတ် တုံ့ပြန်ခြင်း |
| **WorktreeCreate** | Worktree ဖန်တီးနေချိန် | (မရှိ) | ရ (path return) | Worktree initialization |
| **WorktreeRemove** | Worktree ဖယ်ရှားနေချိန် | (မရှိ) | ရ (non-zero exit က ဖယ်ရှားမှုကို fail စေ) | Worktree cleanup |
| **Elicitation** | MCP server က user input တောင်းချိန် | MCP server နာမည် | ရ | Input validation |
| **ElicitationResult** | User က elicitation ကို ပြန်ဖြေချိန် | MCP server နာမည် | ရ | Response processing |
| **SessionEnd** | Session ပြီးဆုံးချိန် | ပြီးဆုံးရတဲ့ အကြောင်းရင်း (`clear`/`resume`/`logout`/`prompt_input_exit`/`other`) | မရ | Cleanup၊ နောက်ဆုံး logging |

`PreModelSwitch` နဲ့ `PostModelSwitch` က v2.1.251 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပါတယ်။ နှစ်ခုလုံးက `from_model` နဲ့ `to_model` ကို လက်ခံပါတယ်။ Matcher ကို `to_model` ကနေ ထုတ်ယူတဲ့ canonical နာမည် (ဥပမာ `claude-opus-5`၊ `.*opus.*`) နဲ့ စစ်ပါတယ်။ သူတို့ရဲ့ `command`၊ `http` နဲ့ `mcp_tool` default timeout ကို 30 စက္ကန့်အထိ လျှော့ထားပါတယ်။

> **`TaskCreated` နဲ့ `TaskCompleted` က todo tool တွေ ဖွင့်ထားဖို့ လိုပါတယ် (v2.1.233)။** ဒီ
> event နှစ်ခုက todo/task-tracking tool တွေ (`TaskCreate`/`Get`/`Update`/`List`၊
> `TodoWrite`) ကနေ fire ဖြစ်ပါတယ်။ အဲဒီ tool တွေက **Claude 3.x model တွေ၊ Opus 4 ကနေ
> 4.7၊ Sonnet 4 ကနေ 4.6 နဲ့ Haiku 4.5 မှာပဲ default အနေနဲ့ ရပါတယ်**။ တခြား model တွေမှာ hook တွေက
> configuration အနေနဲ့ မှန်နေဆဲဖြစ်ပေမဲ့ ဘယ်တော့မှ fire မဖြစ်ပါဘူး — output လည်း မရ၊ error လည်း မရပါဘူး။
> Tool တွေကို ပြန်ရဖို့ (ဒါကြောင့် event တွေကိုလည်း ပြန်ရဖို့) `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` ကို set ပါ။

> **PostToolUse duration (v2.1.119):** `PostToolUse` နဲ့ `PostToolUseFailure` hook input တွေမှာ အခု `duration_ms` ပါလာပါပြီ — အသေးစိတ်ကို [PostToolUse](#posttooluse) အပိုင်းမှာ ကြည့်ပါ။

<a id="pretooluse"></a>

### PreToolUse

Claude က tool parameter တွေ ဖန်တီးပြီးနောက် processing မလုပ်ခင် run ပါတယ်။ Tool input တွေကို validate ဒါမှမဟုတ် ပြင်ဆင်ဖို့ သုံးပါ။

**Configuration:**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py"
          }
        ]
      }
    ]
  }
}
```

**အသုံးများတဲ့ matcher တွေ:** `Agent`, `Bash`, `Glob`, `Grep`, `Read`, `Edit`, `Write`, `WebFetch`, `WebSearch`

**Output ထိန်းချုပ်ခြင်း:**
- `permissionDecision`: `"allow"`, `"deny"`, `"ask"`, ဒါမှမဟုတ် `"defer"`
  - `"allow"` က permission prompt ကို ကျော်ပါတယ် (user interaction လိုတဲ့ tool တွေနဲ့ အဖွဲ့အစည်းက `ask` လို့ set ထားတဲ့ connector tool တွေ မှလွဲ)
  - `"deny"` က tool call ကို တားပါတယ်
  - `"ask"` က user ကို အတည်ပြုခိုင်းပါတယ်။ Prompt မှာ hook လာတဲ့ plugin ဒါမှမဟုတ် skill ရဲ့ နာမည်ကို ပြပါတယ် (v2.1.301)။ Auto mode မှာ call က classifier အစား prompt ဆီ သွားပါတယ်၊ ဒါပေမဲ့ Claude Code ရဲ့ ကိုယ်ပိုင် check တွေက flag လုပ်တဲ့ call တွေ (protected path တွေ၊ unsandboxed retry တွေ) ကို classifier က deny လုပ်နိုင်ဆဲဖြစ်ပြီး `SubagentHandback` call တွေက prompt မပါဘဲ run ပါတယ် — တစ်ခုကို ရပ်ဖို့ `"deny"` ကို return လုပ်ပါ
  - `"defer"` က tool ကို နောက်မှ ပြန်ဆက်လို့ရအောင် turn ကို အဆုံးသတ်ပါတယ်။ `-p` နဲ့ non-interactive mode မှာပဲ၊ Claude က turn ထဲမှာ tool call တစ်ခုတည်း လုပ်တဲ့အခါမှပဲ အလုပ်လုပ်ပါတယ် (interactive session တွေမှာ warning log ထုတ်ပြီး လျစ်လျူရှုပါတယ်)။ ရလဒ်မှာ `stop_reason: "tool_deferred"` ပါပါတယ်။ ဒီ value အတွက် `permissionDecisionReason`၊ `updatedInput` နဲ့ `additionalContext` အားလုံးကို လျစ်လျူရှုပါတယ်။ လိုက်နာလို့မရတဲ့ `defer` က တခြား hook ရဲ့ `ask` ကို မဖျက်ပစ်တော့ပါဘူး (v2.1.321)။ Resume လုပ်တဲ့အခါ defer လုပ်ထားတဲ့ call ရဲ့ tool မရှိရင် (`stop_reason: "tool_deferred_unavailable"`) call က pending အဖြစ် ကျန်နေပြီး run က 1 နဲ့ exit ဖြစ်ပါတယ် (v2.1.319)။ အဲဒါကို ဖယ်ဖို့ prompt တစ်ခုနဲ့ `CLAUDE_CODE_DROP_UNAVAILABLE_DEFERRED_TOOL=1` ကို သုံးပြီး resume လုပ်ပါ။
  - Hook က ဘာပဲ return လုပ်လုပ် deny နဲ့ ask rule တွေကို စစ်ဆဲပါ။ `PreToolUse` hook အများအပြား သဘောမတူကြရင် ဦးစားပေးအစဉ်က `deny` > `defer` > `ask` > `allow` ဖြစ်ပါတယ်
- `permissionDecisionReason`: Decision အတွက် ရှင်းလင်းချက်။ `"ask"` အတွက် user ကို ပြပါတယ် (Claude ကို မပြ)၊ `"deny"` အတွက် Claude ကို ပြပါတယ်၊ `"allow"` နဲ့ `"defer"` အတွက် debug log ထဲမှာပဲ ရေးပါတယ်
- `updatedInput`: အစားထိုးမယ့် tool input (input object တစ်ခုလုံးကို အစားထိုးပါတယ်)။ v2.1.300 ကစပြီး Claude ရဲ့ ကိုယ်ပိုင် input လိုပဲ validate လုပ်ပါတယ် — မသိတဲ့ key တွေကို ဖယ်ပြီး tool က လက်မခံတဲ့ input ဆိုရင် call ကို deny လုပ်ပါတယ်။ Call တစ်ခုတည်းအတွက် `PreToolUse` hook အများအပြားက `updatedInput` ကို return လုပ်ရင် Claude Code က ပြန်ရေးထားတာတွေကို ပေါင်းမပေးသလို tool က ဘယ်တစ်ခုနဲ့ run မလဲလည်း အာမမခံပါဘူး၊ ဒါကြောင့် tool တစ်ခုရဲ့ input ကို hook တစ်ခုတည်းကပဲ ပြန်ရေးခွင့်ပေးပါ။

<a id="posttooluse"></a>

### PostToolUse

Tool ပြီးတာနဲ့ ချက်ချင်း run ပါတယ်။ v2.1.319 ကစပြီး tool run နေစဉ် `Ctrl+Enter` နဲ့ ပို့တဲ့ message က turn ကို အဆုံးသတ်ပြီးမှ tool ပြီးသွားရင် `PostToolUse` hook တွေက သူ့ရလဒ်ပေါ်မှာ 10 စက္ကန့်အတွင်း ပြီးအောင် run ဆဲပါ (ပိုကြာတဲ့ အလုပ်အတွက် `async: true` ကို သုံးပါ)။ `Esc` က အဲဒါတွေကို cancel လုပ်ပါတယ်။ Verification၊ logging ဒါမှမဟုတ် Claude ဆီ context ပြန်ပေးဖို့ သုံးပါ။

**Configuration:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/security-scan.py"
          }
        ]
      }
    ]
  }
}
```

**Output ထိန်းချုပ်ခြင်း:**
- `"block"` decision က Claude ကို feedback နဲ့ prompt လုပ်ပါတယ်
- `additionalContext`: Claude အတွက် ထည့်ပေးတဲ့ context

**ထပ်ဆောင်း input field တွေ (v2.1.119):**

| Field | Type | ရှင်းလင်းချက် |
|-------|------|-------------|
| `duration_ms` | number | Tool run ချိန် (millisecond)။ Permission prompt တွေမှာ ကြာတဲ့အချိန်နဲ့ PreToolUse hook run ချိန် မပါပါဘူး။ `PostToolUse` နဲ့ `PostToolUseFailure` hook နှစ်ခုလုံးမှာ ရပါတယ်။ |

<a id="recoverable-blocks-continueonblock-v21139"></a>

#### ပြန်ဆက်လို့ရတဲ့ block တွေ (`continueOnBlock`, v2.1.139)

`PostToolUse` မှာ `"decision": "block"` ကို return လုပ်တဲ့ command hook က `reason` ကို tool result ဘေးမှာ ထည့်ပါတယ်။ Claude က မူရင်း output ကို မြင်ရဆဲပါ။ `continueOnBlock` က **prompt**-hook field ဖြစ်ပါတယ် (command နဲ့ agent hook တွေမှာ မရှိပါဘူး): Default အနေနဲ့ `PostToolUse` မှာ `ok: false` return လုပ်တဲ့ prompt hook က turn ကို အဆုံးသတ်ပြီး reason ကို warning line အဖြစ် ပြပါတယ်။ အဲဒီအစား reason ကို Claude ဆီ ပြန်ပေးပြီး turn ကို ဆက်ဖို့ prompt hook ပေါ်မှာ `"continueOnBlock": true` ကို set ပါ၊ ဒါမှ model က feedback ကို ဖတ်ပြီး ပြန်ကြိုးစား ဒါမှမဟုတ် ချိန်ညှိနိုင်ပါတယ်။

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check this edit against our write policy (for example, read-only paths). Hook input: $ARGUMENTS",
            "continueOnBlock": true
          }
        ]
      }
    ]
  }
}
```

Hook ရဲ့ `reason` က Claude လုပ်ဆောင်နိုင်တဲ့ အရာ ဖြစ်တဲ့အခါ (ဥပမာ "this file is read-only; write somewhere else") ဒါကို သုံးပါ။ Block က turn ကို လုံးဝ ရပ်ရမယ့်အခါ မထည့်ပါနဲ့။

<a id="userpromptsubmit"></a>

### UserPromptSubmit

User က prompt ပို့တဲ့အခါ Claude မ process လုပ်ခင် run ပါတယ်။ v2.1.299 ကစပြီး skill ဒါမှမဟုတ် custom command expand မဖြစ်ခင် run တာမို့ prompt ကို block လုပ်ရင် အဲဒီ command ရဲ့ `!` shell line တွေကိုလည်း ရပ်ပါတယ်။ `UserPromptExpansion` က သူ့နောက်မှာ fire ဖြစ်ပါတယ်။

**Configuration:**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-prompt.py"
          }
        ]
      }
    ]
  }
}
```

**Output ထိန်းချုပ်ခြင်း:**
- `decision`: processing ကို တားဖို့ `"block"`
- `reason`: block လုပ်ရင် ရှင်းလင်းချက်
- `additionalContext`: prompt ထဲ ထည့်ပေးတဲ့ context

<a id="stop-and-subagentstop"></a>

### Stop နဲ့ SubagentStop

Claude က တုံ့ပြန်ပြီးတဲ့အခါ (Stop) ဒါမှမဟုတ် subagent ပြီးဆုံးတဲ့အခါ (SubagentStop) run ပါတယ်။ Task ပြီးမပြီး ဉာဏ်ရှိရှိ စစ်ဖို့ prompt အခြေပြု evaluation ကို ထောက်ပံ့ပါတယ်။

**ထပ်ဆောင်း input field:** `Stop` နဲ့ `SubagentStop` hook နှစ်ခုလုံးက JSON input ထဲမှာ `last_assistant_message` field ကို ရပါတယ်။ အဲဒီထဲမှာ မရပ်ခင် Claude ဒါမှမဟုတ် subagent ရဲ့ နောက်ဆုံး message ပါပါတယ်။ Task ပြီးမပြီး အကဲဖြတ်ဖို့ အသုံးဝင်ပါတယ်။

**Configuration:**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate if Claude completed all requested tasks.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

> **ဆက်တိုက် block တွေအတွက် safety cap (v2.1.143)**: `Stop` hook က turn တစ်ခုတည်းအတွက် `"decision": "block"` ကို return လုပ်တာ (ဒါမှမဟုတ် `continue: false` ကို set တာ) **ဆက်တိုက် 8 ကြိမ်** ဖြစ်ရင် Claude Code က နောက် block ကို override လုပ်ပြီး turn ကို အဆုံးသတ်ပါတယ်။ Threshold ကို env var `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=<integer>` နဲ့ ပြောင်းပါ (cap ကို လုံးဝ ပိတ်ဖို့ `0` လို့ set ပါ)။ ဒါက bug ပါတဲ့ Stop hook က turn ကို အဆုံးမရှိ loop ပတ်တာကို ကာကွယ်ပါတယ်။

**Return field (v2.1.163):** `Stop` ဒါမှမဟုတ် `SubagentStop` hook က Claude ကို feedback ပေးပြီး **error label မပြဘဲ turn ကို ဆက်ဖို့** `hookSpecificOutput.additionalContext` ကို return လုပ်နိုင်ပါတယ်။ အရင်က Stop hook ကနေ model ကို လွှမ်းမိုးတာ အဆင်မပြေခဲ့ပါဘူး။ အခု hook က context ကို သန့်သန့်ရှင်းရှင်း ထည့်ပေးနိုင်ပြီး feedback လမ်းကြောင်းအဟောင်းတွေ (`"decision": "block"` လို) ရဲ့ error-label အပြုအမူကို ရှောင်နိုင်ပါတယ်။

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Stop",
    "additionalContext": "Reminder: run the test suite before declaring done."
  }
}
```

<a id="subagentstart"></a>

### SubagentStart

Subagent စ run တဲ့အခါ run ပါတယ်။ Matcher input က agent type နာမည် ဖြစ်တာမို့ hook တွေက သတ်မှတ်ထားတဲ့ subagent type တွေကို ရွေးပစ်မှတ်ထားနိုင်ပါတယ်။

**Configuration:**
```json
{
  "hooks": {
    "SubagentStart": [
      {
        "matcher": "code-review",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/subagent-init.sh"
          }
        ]
      }
    ]
  }
}
```

<a id="sessionstart"></a>

### SessionStart

Session စတဲ့အခါ ဒါမှမဟုတ် resume လုပ်တဲ့အခါ run ပါတယ်။ Environment variable တွေကို ဆက်ထိန်းထားနိုင်ပါတယ်။

**Matcher တွေ:** `startup`, `resume`, `clear`, `compact`, `fork`

> **v2.1.214 update**: Fork လုပ်ထားတဲ့ session က အခု source `"fork"` ကို report လုပ်ပါတယ် — အရင်က `"resume"` လို့ report လုပ်ခဲ့ပါတယ်။

**အထူး feature:** Environment variable တွေကို ဆက်ထိန်းထားဖို့ `CLAUDE_ENV_FILE` ကို သုံးပါ (`CwdChanged` နဲ့ `FileChanged` hook တွေမှာလည်း ရပါတယ်):

```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=development' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

**Session-scoped output တွေ (v2.1.152):** `SessionStart` hook က skill တွေကို ပြန် scan လုပ်ဖို့နဲ့ session title ကို set ဖို့ JSON ကို return လုပ်နိုင်ပါတယ်:

```json
{
  "reloadSkills": true,
  "hookSpecificOutput": {
    "sessionTitle": "Payments migration"
  }
}
```

Top-level `reloadSkills: true` က session တစ်ခုတည်းမှာ skill re-scan ကို trigger လုပ်ပါတယ် (`/reload-skills` command နဲ့ action တူ)၊ ဒါကြောင့် hook က ခုနက install လုပ်လိုက်တဲ့ skill တွေကို ချက်ချင်း သုံးလို့ရပါတယ်။ `hookSpecificOutput.sessionTitle` က startup နဲ့ resume မှာ session ရဲ့ display title ကို set ပါတယ်။

<a id="sessionend"></a>

### SessionEnd

Session ပြီးတဲ့အခါ cleanup ဒါမှမဟုတ် နောက်ဆုံး logging လုပ်ဖို့ run ပါတယ်။ ပိတ်တာကို block မလုပ်နိုင်ပါဘူး။

**Reason field တန်ဖိုးတွေ:**
- `clear` - User က session ကို clear လုပ်လိုက်တယ်
- `resume` - Interactive `/resume` နဲ့ session ပြောင်းလိုက်တယ်
- `logout` - User က logout လုပ်လိုက်တယ်
- `prompt_input_exit` - User က prompt input ကနေ ထွက်လိုက်တယ်
- `other` - တခြား အကြောင်းရင်း

**Configuration:**
```json
{
  "hooks": {
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-cleanup.sh\""
          }
        ]
      }
    ]
  }
}
```

<a id="notification-event"></a>

### Notification Event

Notification event တွေအတွက် update လုပ်ထားတဲ့ matcher တွေ:
- `permission_prompt` - Permission request notification
- `idle_prompt` - Idle state notification
- `auth_success` - Authentication အောင်မြင်ခြင်း
- `elicitation_dialog` - MCP server က elicitation form ဖွင့်လိုက်တယ်
- `elicitation_url_dialog` - MCP server က browser URL ဖွင့်ခိုင်းတယ်
- `elicitation_complete` - URL-mode elicitation ပြီးကြောင်း report လုပ်တယ်
- `elicitation_response` - Elicitation response ကို server ဆီ ပြန်ပို့လိုက်တယ်
- `agent_needs_input` - Background agent က input လိုတယ် (v2.1.198)
- `agent_completed` - Background agent ပြီးသွားတယ် (v2.1.198)
- `quota_auto_resume_fired` / `quota_auto_resume_stale` / `quota_auto_resume_disabled` - Usage-limit auto-resume ရလဒ်တွေ (v2.1.234)
- `plugin_notification` - Mod တစ်ခုက `$.ui.notify` နဲ့ notification ထုတ်လိုက်တယ်။ Mod က title မ set ထားရင် hook ရဲ့ `title` က mod ရဲ့ နာမည် ဖြစ်ပါတယ်

<a id="premodelswitch"></a>

### PreModelSwitch

တောင်းဆိုထားတဲ့ model switch ကို Claude Code မအသုံးချ**ခင်** run ပါတယ် — ဥပမာ `/model` ကို run တဲ့အခါ ဒါမှမဟုတ် component တစ်ခုက တခြား model ကို တောင်းတဲ့အခါ။ v2.1.251 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပါတယ်။

**Matcher တွေ:** `to_model` ကနေ ထုတ်ယူတဲ့ ပြောင်းမယ့် model ရဲ့ canonical နာမည်။ Model တစ်ခုကို အတိအကျ (`claude-opus-5`) ဒါမှမဟုတ် family တစ်ခုကို regex (`.*opus.*`) နဲ့ ကိုက်ပါ။

**Input field တွေ:** Common field တွေအပြင် hook က `from_model` (မပြောင်းခင် သုံးနေတဲ့ model) နဲ့ `to_model` (တောင်းဆိုထားတဲ့ model) ကို ရပါတယ်။

**Block လုပ်နိုင်လား:** ရပါတယ်။ Exit code `2` က switch ကို block လုပ်ပြီး stderr ကို error အဖြစ် ပြတာမို့ session က လက်ရှိ model ကို ဆက်သုံးပါတယ်။ Model ပြောင်းတာကို ထိန်း ဒါမှမဟုတ် veto လုပ်ဖို့ သုံးပါ — ဥပမာ ကုန်ကျစရိတ်ကို ဂရုစိုက်ရတဲ့ project ကို ဈေးအကြီးဆုံး model မသုံးမိအောင်။

**Timeout:** ဒီ event က `command`၊ `http` နဲ့ `mcp_tool` default timeout ကို 30 စက္ကန့်အထိ လျှော့ပါတယ်။

**Configuration:**
```json
{
  "hooks": {
    "PreModelSwitch": [
      {
        "matcher": ".*opus.*",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/gate-model-switch.sh"
          }
        ]
      }
    ]
  }
}
```

```bash
#!/bin/bash
# gate-model-switch.sh - ဒီ project မှာ Opus ကို ပြောင်းတာကို ငြင်းပါ
input=$(cat)
to_model=$(echo "$input" | jq -r '.to_model')

if [[ "$to_model" == *opus* ]]; then
  echo "This project is budgeted for Sonnet; staying on the current model." >&2
  exit 2
fi

exit 0
```

<a id="postmodelswitch"></a>

### PostModelSwitch

Session ရဲ့ model ပြောင်းပြီး**နောက်** run ပါတယ်။ သင်တောင်းဆိုတဲ့ switch တွေတင် မဟုတ်ဘဲ Claude Code ကိုယ်တိုင် လုပ်တဲ့ အပြောင်းအလဲတွေ — session ကို resume လုပ်တဲ့အခါ အရင်ရွေးထားတဲ့ model ကို ပြန်ထားတာလို — အတွက်လည်း fire ဖြစ်ပါတယ်။ v2.1.251 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပါတယ်။

**Matcher တွေ:** `PreModelSwitch` နဲ့ အတူတူပါ — `to_model` ကနေ ထုတ်ယူတဲ့ canonical နာမည်။

**Input field တွေ:** Common field တွေနဲ့အတူ `from_model` နဲ့ `to_model`။

**Block လုပ်နိုင်လား:** မရပါဘူး။ Switch ဖြစ်ပြီးသွားပြီမို့ hook က စောင့်ကြည့်ပြီး တုံ့ပြန်ရုံပဲ လုပ်နိုင်ပါတယ်။

**Timeout:** ဒီ event က `command`၊ `http` နဲ့ `mcp_tool` default timeout ကို 30 စက္ကန့်အထိ လျှော့ပါတယ်။

**Configuration:**
```json
{
  "hooks": {
    "PostModelSwitch": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/log-model-switch.sh"
          }
        ]
      }
    ]
  }
}
```

```bash
#!/bin/bash
# log-model-switch.sh - model ပြောင်းတိုင်း session log ထဲ ထပ်ထည့်ရေးပါ
input=$(cat)
from=$(echo "$input" | jq -r '.from_model')
to=$(echo "$input" | jq -r '.to_model')

echo "$(date -Iseconds) $from -> $to" >> ~/.claude/model-switches.log
exit 0
```

<a id="component-scoped-hooks"></a>

## Component-Scoped Hook တွေ

Hook တွေကို သတ်မှတ်ထားတဲ့ component တွေ (skill၊ agent၊ command) ရဲ့ frontmatter ထဲမှာ တွဲထားနိုင်ပါတယ်:

**SKILL.md၊ agent.md ဒါမှမဟုတ် command.md ထဲမှာ:**

```yaml
---
name: secure-operations
description: Perform operations with security checks
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/check.sh"
          once: true  # Skill frontmatter မှာပဲ: ပထမဆုံး အောင်မြင်တဲ့ run ပြီးရင် ဖယ်ရှားပါတယ်
---
```

**ထောက်ပံ့တဲ့ event တွေ:** hook event အားလုံး။ Subagent hook တွေက subagent active ဖြစ်နေစဉ်မှာပဲ run ပါတယ် (`Stop` → `SubagentStop`)။ Skill hook တွေက skill ကို invoke လုပ်တဲ့အခါ register ဖြစ်ပြီး session ကျန်တဲ့အချိန်တစ်လျှောက် active ဖြစ်နေပါတယ်။ v2.1.304 ကစပြီး source တစ်ခု (သင့် project၊ သင့် personal skills folder ဒါမှမဟုတ် plugin တစ်ခု) ရဲ့ skill တွေက session တစ်ခုမှာ hook အများဆုံး 1,024 ခုနဲ့ matcher character 16,384 လုံးအထိပဲ register လုပ်နိုင်ပါတယ်။ Limit ကျော်တဲ့ skill က သူ့ hook တစ်ခုမှ register မလုပ်ပါဘူး (`claude --debug` log ထဲမှာ `registers none of its hooks` ကို ရှာပါ)။

ဒါက hook တွေကို သုံးတဲ့ component ထဲမှာပဲ တိုက်ရိုက် သတ်မှတ်ခွင့်ပေးပြီး ဆက်စပ်တဲ့ code တွေကို တစ်နေရာတည်းမှာ ထားနိုင်စေပါတယ်။

<a id="hooks-in-subagent-frontmatter"></a>

### Subagent Frontmatter ထဲက Hook တွေ

Subagent ရဲ့ frontmatter ထဲမှာ `Stop` hook ကို သတ်မှတ်ထားရင် အဲဒီ subagent scope ရှိတဲ့ `SubagentStop` hook အဖြစ် အလိုအလျောက် ပြောင်းပါတယ်။ ဒါကြောင့် stop hook က main session ရပ်တဲ့အခါ မဟုတ်ဘဲ အဲဒီ subagent ပြီးဆုံးတဲ့အခါမှပဲ fire ဖြစ်ပါတယ်။

```yaml
---
name: code-review-agent
description: Automated code review subagent
hooks:
  Stop:
    - hooks:
        - type: prompt
          prompt: "Verify the code review is thorough and complete."
  # အပေါ်က Stop hook က ဒီ subagent အတွက် SubagentStop အဖြစ် အလိုအလျောက် ပြောင်းပါတယ်
---
```

**Workspace trust လိုပါတယ် (v2.1.218):** **Project** subagent ထဲက frontmatter hook တွေက agent file လာတဲ့ folder အတွက် workspace trust ကို လက်ခံထားမှ run ပါတော့တယ်။ v2.1.218 မတိုင်ခင်က ဒီ hook တွေက သင် trust မလုပ်ထားတဲ့ folder တွေကနေ run နိုင်ခဲ့ပါတယ်။ ဘယ် scope တွေကို ကင်းလွတ်ခွင့်ပေးထားလဲ သိဖို့ [subagents documentation](https://code.claude.com/docs/en/sub-agents#hooks-in-subagent-frontmatter) ကို ကြည့်ပါ။

<a id="permissionrequest-event"></a>

## PermissionRequest Event

Permission request တွေကို စိတ်ကြိုက် output format နဲ့ ကိုင်တွယ်ပါတယ်:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow|deny",
      "updatedInput": {},
      "message": "Custom message",
      "interrupt": false
    }
  }
}
```

<a id="hook-input-and-output"></a>

## Hook Input နဲ့ Output

<a id="json-input-via-stdin"></a>

### JSON Input (stdin ကနေ)

Hook အားလုံးက stdin ကနေ JSON input ကို ရပါတယ်:

```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.js",
    "content": "..."
  },
  "tool_use_id": "toolu_01ABC123...",
  "agent_id": "agent-abc123",
  "agent_type": "security-reviewer",
  "worktree": "/path/to/worktree",
  "effort": { "level": "medium" }
}
```

**Common field တွေ:**

| Field | ရှင်းလင်းချက် |
|-------|-------------|
| `session_id` | Session ရဲ့ unique identifier |
| `transcript_path` | Conversation transcript file ရဲ့ path |
| `cwd` | လက်ရှိ working directory |
| `prompt_id` | Process လုပ်နေတဲ့ prompt ရဲ့ UUID။ OpenTelemetry `prompt.id` attribute နဲ့ ချိတ်ဆက်ပါတယ် (v2.1.196) |
| `hook_event_name` | Hook ကို trigger လုပ်တဲ့ event ရဲ့ နာမည် |
| `agent_id` | ဒီ hook ကို run နေတဲ့ agent ရဲ့ identifier |
| `agent_type` | Agent နာမည် (ဥပမာ `"Explore"` ဒါမှမဟုတ် `"security-reviewer"`)။ Session က `--agent` ကို သုံးတဲ့အခါ ဒါမှမဟုတ် hook က subagent အတွင်းမှာ fire ဖြစ်တဲ့အခါမှပဲ ပါပါတယ် |
| `worktree` | Agent က git worktree ထဲမှာ run နေရင် အဲဒီ worktree ရဲ့ path |
| `effort.level` | (v2.1.133+) Hook run ချိန်မှာ effort level setting၊ skill၊ subagent ဒါမှမဟုတ် `ultrathink` level အပါအဝင်: `low`, `medium`, `high`, `xhigh`, ဒါမှမဟုတ် `max`။ ခုနကမှ ပြောင်းလိုက်တဲ့ level က မစခင် ဒီမှာ ပေါ်နိုင်ပါတယ် |

<a id="exit-codes"></a>

### Exit Code တွေ

| Exit Code | အဓိပ္ပာယ် | အပြုအမူ |
|-----------|---------|----------|
| **0** | အောင်မြင် | ဆက်လုပ်ပြီး JSON stdout ကို parse လုပ်ပါတယ် |
| **2** | Block လုပ်တဲ့ error | Operation ကို block လုပ်ပြီး stderr ကို error အဖြစ် ပြပါတယ် |
| **တခြား** | Block မလုပ်တဲ့ error | ဆက်လုပ်ပါတယ်။ Transcript ထဲက `<hook name> hook error` notice မှာ stderr ရဲ့ ပထမ line ကို ပြပါတယ် |

<a id="json-output-stdout-exit-code-0"></a>

### JSON Output (stdout၊ exit code 0)

```json
{
  "continue": true,
  "stopReason": "Optional message if stopping",
  "suppressOutput": false,
  "systemMessage": "Optional warning message",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "File is in allowed directory",
    "updatedInput": {
      "file_path": "/modified/path.js"
    }
  }
}
```

> **Scope (v2.1.121+):** `hookSpecificOutput.updatedToolOutput` ကို အခု MCP tool တွေတင် မဟုတ်ဘဲ tool **အားလုံး** အတွက် လက်ခံပါပြီ။ `Bash`၊ `Edit`၊ `Read` စတာတွေပေါ်က `PostToolUse` hook က Claude မမြင်ခင် tool ရဲ့ output ကို ပြန်ရေးနိုင်ပါတယ် — secret တွေကို ဖုံးဖို့၊ diff တွေကို normalize လုပ်ဖို့ ဒါမှမဟုတ် ဆူညံတဲ့ command output ကို စစ်ထုတ်ဖို့ အသုံးဝင်ပါတယ်။ Value က tool ရဲ့ output ပုံစံနဲ့ ကိုက်ရပါမယ် — `Bash` က `stdout`၊ `stderr`၊ `interrupted` နဲ့ `isImage` ပါတဲ့ object ကို return လုပ်ပါတယ်။ Built-in tool တွေအတွက် မကိုက်တဲ့ value ကို လျစ်လျူရှုပြီး မူရင်း output ကို သုံးပါတယ်။ နမူနာ (`Bash` output ကနေ ANSI color code တွေကို ဖယ်ခြင်း):
>
> ```json
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PostToolUse",
>     "updatedToolOutput": {
>       "stdout": "<output with ANSI escapes removed>",
>       "stderr": "",
>       "interrupted": false,
>       "isImage": false
>     }
>   }
> }
> ```

> **`retry` (PermissionDenied)**: Deny လုပ်ခံရတဲ့ tool call ကို ပြန်ကြိုးစားလို့ရကြောင်း model ကို ပြောဖို့ JSON `hookSpecificOutput.retry: true` ကို သုံးပါ။

> **Deprecated ဖြစ်တဲ့ `PreToolUse` decision ပုံစံ**: `PreToolUse` အတွက် top-level `decision` နဲ့ `reason` field တွေက **deprecated** ဖြစ်ပါတယ် — အစား `hookSpecificOutput.permissionDecision` (`allow` / `deny` / `ask` / `defer`) နဲ့ `permissionDecisionReason` ကို သုံးပါ။ Decision တွေကြား ဦးစားပေးအစဉ်က `deny` > `defer` > `ask` > `allow` ဖြစ်ပါတယ်။ `suppressOutput` ကို လက်ခံပေမဲ့ **ဘာသက်ရောက်မှုမှ မရှိ** ဆိုတာကိုလည်း သတိပြုပါ။

> **Output cap**: Hook ရဲ့ `additionalContext`၊ `systemMessage` နဲ့ `initialUserMessage` string တွေနဲ့ plain stdout တစ်ခုချင်းစီကို character 10,000 အထိ ကန့်သတ်ထားပါတယ်။ ပိုရှည်တဲ့ output ကို session directory ထဲက file တစ်ခုမှာ သိမ်းပြီး အဲဒီ path နဲ့ ပထမ character 2,000 ရဲ့ preview နဲ့ အစားထိုးပါတယ်။ Claude ကို အဲဒီ file ဖတ်ခိုင်းတာ မဟုတ်ပါဘူး။ v2.1.314 ကစပြီး ဒါက `PreCompact` hook တွေမှာလည်း သက်ရောက်ပါတယ်၊ အဲဒီ hook တွေရဲ့ အလွန်ကြီးတဲ့ output က compaction ကို fail ဖြစ်စေ ဒါမှမဟုတ် ထပ်ခါထပ်ခါ ဖြစ်စေနိုင်လို့ပါ။

<a id="terminalsequence-v21141"></a>

#### `terminalSequence` (v2.1.141)

Hook တွေက JSON output ထဲမှာ `terminalSequence` ကို set ပြီး raw OSC (operating system command) escape sequence တွေကို ထုတ်နိုင်ပါတယ်။ Hook return လုပ်တဲ့အခါ host က sequence ကို သူ့ရဲ့ controlling terminal ဆီ ရေးပါတယ် — ကိုယ်ပိုင် TTY မလိုဘဲ desktop notification၊ window-title update နဲ့ terminal bell တွေအတွက် အသုံးဝင်ပါတယ်။

| Field | Type | ရှင်းလင်းချက် |
|-------|------|-------------|
| `terminalSequence` | string | Raw escape sequence (ပုံမှန်အားဖြင့် OSC 9 / OSC 0 / OSC 777)။ Host terminal ဆီ ဒီအတိုင်း ရေးပါတယ်။ |

နမူနာ — ကြာတဲ့ task ပြီးတဲ့အခါ OSC 9 desktop notification ထုတ်ခြင်း။ ESC နဲ့ BEL ကို JSON escape (`\u001b`၊ `\u0007`) အဖြစ် ရေးပါ ဒါမှမဟုတ် value ကို `printf` နဲ့ `jq` နဲ့ တည်ဆောက်ပါ။ JSON string ထဲက raw control byte တွေက parse မဖြစ်ပါဘူး:

```json
{
  "terminalSequence": "\u001b]9;Task complete\u0007"
}
```

Claude က turn ပြီးတဲ့အခါ notification ထွက်အောင် `Stop` hook ပေါ်မှာ configure လုပ်ပါ။ Sequence ထောက်ပံ့မှုက terminal ပေါ် မူတည်ပါတယ်။ iTerm2၊ Windows Terminal နဲ့ WezTerm က OSC 9 ကို လက်ခံပြီး Kitty က OSC 99 ကို သုံးပါတယ်။

<a id="environment-variables"></a>

## Environment Variable တွေ

| Variable | ရနိုင်တဲ့နေရာ | ရှင်းလင်းချက် |
|----------|-------------|-------------|
| `CLAUDE_PROJECT_DIR` | Hook အားလုံး | Project root ရဲ့ absolute path |
| `CLAUDE_ENV_FILE` | SessionStart, CwdChanged, FileChanged | Env var တွေကို ဆက်ထိန်းထားဖို့ file path |
| `CLAUDE_CODE_REMOTE` | Hook အားလုံး | Remote environment မှာ run နေရင် `"true"` |
| `${CLAUDE_PLUGIN_ROOT}` | Plugin hook တွေ | Plugin directory ရဲ့ path |
| `${CLAUDE_PLUGIN_DATA}` | Plugin hook တွေ | Plugin data directory ရဲ့ path |
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | SessionEnd hook တွေ | SessionEnd hook တွေအတွက် millisecond နဲ့ ပြင်လို့ရတဲ့ timeout (default ကို override လုပ်ပါတယ်) |
| `CLAUDE_CODE_SESSION_ID` | Bash tool subprocess တွေ (v2.1.132+) | Session UUID။ Hook input JSON ထဲက `session_id` field နဲ့ တူပါတယ်။ Bash log တွေကို hook telemetry နဲ့ ချိတ်ဆက်ဖို့ သုံးပါ။ |
| `CLAUDE_EFFORT` | Bash tool subprocess တွေနဲ့ hook command တွေ (v2.1.133+) | Subprocess စချိန်မှာ effort level setting (`low`/`medium`/`high`/`xhigh`/`max`)။ Hook input JSON ထဲက `effort.level` နဲ့ တူပါတယ်။ |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | Process တစ်ခုလုံး (v2.1.143+) | Claude Code က နောက် block ကို override လုပ်ပြီး turn ကို အဆုံးမသတ်ခင် ဆက်တိုက် Stop-hook block အများဆုံး အရေအတွက် (default `8`)။ Cap ကို ပိတ်ဖို့ `0` လို့ set ပါ။ |

<a id="prompt-based-hooks"></a>

## Prompt-Based Hook တွေ

`Stop` နဲ့ `SubagentStop` event တွေအတွက် LLM အခြေပြု evaluation ကို သုံးနိုင်ပါတယ်:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review if all tasks are complete. Return your decision.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**LLM Response Schema:**
```json
{
  "ok": false,
  "reason": "Tests were not run after the last edit"
}
```

`ok: true` က action ကို ခွင့်ပြုပါတယ်။ `ok` က `false` ဖြစ်ရင် `reason` လိုပါတယ်။

<a id="examples"></a>

## နမူနာတွေ

<a id="example-1-bash-command-validator-pretooluse"></a>

### နမူနာ 1: Bash Command Validator (PreToolUse)

**File:** `.claude/hooks/validate-bash.py`

```python
#!/usr/bin/env python3
import json
import sys
import re

BLOCKED_PATTERNS = [
    (r"\brm\s+-rf\s+/", "Blocking dangerous rm -rf / command"),
    (r"\bsudo\s+rm", "Blocking sudo rm command"),
]

def main():
    input_data = json.load(sys.stdin)

    tool_name = input_data.get("tool_name", "")
    if tool_name != "Bash":
        sys.exit(0)

    command = input_data.get("tool_input", {}).get("command", "")

    for pattern, message in BLOCKED_PATTERNS:
        if re.search(pattern, command):
            print(message, file=sys.stderr)
            sys.exit(2)  # Exit 2 = block လုပ်တဲ့ error

    sys.exit(0)

if __name__ == "__main__":
    main()
```

**Configuration:**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py\""
          }
        ]
      }
    ]
  }
}
```

<a id="example-2-security-scanner-posttooluse"></a>

### နမူနာ 2: Security Scanner (PostToolUse)

**File:** `.claude/hooks/security-scan.py`

```python
#!/usr/bin/env python3
import json
import sys
import re

SECRET_PATTERNS = [
    (r"password\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded password"),
    (r"api[_-]?key\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded API key"),
]

def main():
    input_data = json.load(sys.stdin)

    tool_name = input_data.get("tool_name", "")
    if tool_name not in ["Write", "Edit"]:
        sys.exit(0)

    tool_input = input_data.get("tool_input", {})
    content = tool_input.get("content", "") or tool_input.get("new_string", "")
    file_path = tool_input.get("file_path", "")

    warnings = []
    for pattern, message in SECRET_PATTERNS:
        if re.search(pattern, content, re.IGNORECASE):
            warnings.append(message)

    if warnings:
        output = {
            "hookSpecificOutput": {
                "hookEventName": "PostToolUse",
                "additionalContext": f"Security warnings for {file_path}: " + "; ".join(warnings)
            }
        }
        print(json.dumps(output))

    sys.exit(0)

if __name__ == "__main__":
    main()
```

<a id="example-3-auto-format-code-posttooluse"></a>

### နမူနာ 3: Code ကို Auto-Format လုပ်ခြင်း (PostToolUse)

**File:** `.claude/hooks/format-code.sh`

```bash
#!/bin/bash

# stdin ကနေ JSON ကို ဖတ်ပါ
INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | python3 -c "import sys, json; print(json.load(sys.stdin).get('tool_name', ''))")
FILE_PATH=$(echo "$INPUT" | python3 -c "import sys, json; print(json.load(sys.stdin).get('tool_input', {}).get('file_path', ''))")

if [ "$TOOL_NAME" != "Write" ] && [ "$TOOL_NAME" != "Edit" ]; then
    exit 0
fi

# File extension အလိုက် format လုပ်ပါ
case "$FILE_PATH" in
    *.js|*.jsx|*.ts|*.tsx|*.json)
        command -v prettier &>/dev/null && prettier --write "$FILE_PATH" 2>/dev/null
        ;;
    *.py)
        command -v black &>/dev/null && black "$FILE_PATH" 2>/dev/null
        ;;
    *.go)
        command -v gofmt &>/dev/null && gofmt -w "$FILE_PATH" 2>/dev/null
        ;;
esac

exit 0
```

<a id="example-4-prompt-validator-userpromptsubmit"></a>

### နမူနာ 4: Prompt Validator (UserPromptSubmit)

**File:** `.claude/hooks/validate-prompt.py`

```python
#!/usr/bin/env python3
import json
import sys
import re

BLOCKED_PATTERNS = [
    (r"delete\s+(all\s+)?database", "Dangerous: database deletion"),
    (r"rm\s+-rf\s+/", "Dangerous: root deletion"),
]

def main():
    input_data = json.load(sys.stdin)
    prompt = input_data.get("prompt", "")

    for pattern, message in BLOCKED_PATTERNS:
        if re.search(pattern, prompt, re.IGNORECASE):
            output = {
                "decision": "block",
                "reason": f"Blocked: {message}"
            }
            print(json.dumps(output))
            sys.exit(0)

    sys.exit(0)

if __name__ == "__main__":
    main()
```

<a id="example-5-intelligent-stop-hook-prompt-based"></a>

### နမူနာ 5: ဉာဏ်ရှိတဲ့ Stop Hook (Prompt-Based)

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review if Claude completed all requested tasks. Check: 1) Were all files created/modified? 2) Were there unresolved errors? If incomplete, explain what's missing.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

<a id="example-6-context-usage-tracker-hook-pairs"></a>

### နမူနာ 6: Context Usage Tracker (Hook အတွဲ)

`UserPromptSubmit` (message မပို့ခင်) နဲ့ `Stop` (response ပြီးနောက်) hook တွေကို တွဲသုံးပြီး request တစ်ခုချင်းစီရဲ့ token သုံးစွဲမှုကို ခြေရာခံပါ။

**File:** `.claude/hooks/context-tracker.py`

```python
#!/usr/bin/env python3
"""
Context Usage Tracker - Tracks token consumption per request.

Uses UserPromptSubmit as "pre-message" hook and Stop as "post-response" hook
to calculate the delta in token usage for each request.

Token Counting Methods:
1. Character estimation (default): ~4 chars per token, no dependencies
2. tiktoken (optional): More accurate (~90-95%), requires: pip install tiktoken
"""
import json
import os
import sys
import tempfile

# Configuration
CONTEXT_LIMIT = 1000000  # Opus/Sonnet/Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Sonnet 4.6 မှာ 1M; Haiku 4.5 မှာ 200000 (သင့် model အလိုက် ပြင်ပါ)
USE_TIKTOKEN = False    # ပိုတိကျအောင် tiktoken install လုပ်ထားရင် True လို့ set ပါ


def get_state_file(session_id: str) -> str:
    """Get temp file path for storing pre-message token count, isolated by session."""
    return os.path.join(tempfile.gettempdir(), f"claude-context-{session_id}.json")


def count_tokens(text: str) -> int:
    """
    Count tokens in text.

    Uses tiktoken with p50k_base encoding if available (~90-95% accuracy),
    otherwise falls back to character estimation (~80-90% accuracy).
    """
    if USE_TIKTOKEN:
        try:
            import tiktoken
            enc = tiktoken.get_encoding("p50k_base")
            return len(enc.encode(text))
        except ImportError:
            pass  # ခန့်မှန်းနည်းကို ပြန်သုံးပါ

    # Character အခြေပြု ခန့်မှန်းချက်: English အတွက် token တစ်ခုကို character ~4 လုံး
    return len(text) // 4


def read_transcript(transcript_path: str) -> str:
    """Read and concatenate all content from transcript file."""
    if not transcript_path or not os.path.exists(transcript_path):
        return ""

    content = []
    with open(transcript_path, "r") as f:
        for line in f:
            try:
                entry = json.loads(line.strip())
                # Message format အမျိုးမျိုးကနေ text content ကို ထုတ်ယူပါ
                if "message" in entry:
                    msg = entry["message"]
                    if isinstance(msg.get("content"), str):
                        content.append(msg["content"])
                    elif isinstance(msg.get("content"), list):
                        for block in msg["content"]:
                            if isinstance(block, dict) and block.get("type") == "text":
                                content.append(block.get("text", ""))
            except json.JSONDecodeError:
                continue

    return "\n".join(content)


def handle_user_prompt_submit(data: dict) -> None:
    """Pre-message hook: Save current token count before request."""
    session_id = data.get("session_id", "unknown")
    transcript_path = data.get("transcript_path", "")

    transcript_content = read_transcript(transcript_path)
    current_tokens = count_tokens(transcript_content)

    # နောက်မှ နှိုင်းယှဉ်ဖို့ temp file ထဲ သိမ်းပါ
    state_file = get_state_file(session_id)
    with open(state_file, "w") as f:
        json.dump({"pre_tokens": current_tokens}, f)


def handle_stop(data: dict) -> None:
    """Post-response hook: Calculate and report token delta."""
    session_id = data.get("session_id", "unknown")
    transcript_path = data.get("transcript_path", "")

    transcript_content = read_transcript(transcript_path)
    current_tokens = count_tokens(transcript_content)

    # Message မပို့ခင်က အရေအတွက်ကို load လုပ်ပါ
    state_file = get_state_file(session_id)
    pre_tokens = 0
    if os.path.exists(state_file):
        try:
            with open(state_file, "r") as f:
                state = json.load(f)
                pre_tokens = state.get("pre_tokens", 0)
        except (json.JSONDecodeError, IOError):
            pass

    # ကွာခြားချက်ကို တွက်ပါ
    delta_tokens = current_tokens - pre_tokens
    remaining = CONTEXT_LIMIT - current_tokens
    percentage = (current_tokens / CONTEXT_LIMIT) * 100

    # အသုံးပြုမှုကို report လုပ်ပါ
    method = "tiktoken" if USE_TIKTOKEN else "estimated"
    print(f"Context ({method}): ~{current_tokens:,} tokens ({percentage:.1f}% used, ~{remaining:,} remaining)", file=sys.stderr)
    if delta_tokens > 0:
        print(f"This request: ~{delta_tokens:,} tokens", file=sys.stderr)


def main():
    data = json.load(sys.stdin)
    event = data.get("hook_event_name", "")

    if event == "UserPromptSubmit":
        handle_user_prompt_submit(data)
    elif event == "Stop":
        handle_stop(data)

    sys.exit(0)


if __name__ == "__main__":
    main()
```

**Configuration:**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/context-tracker.py\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/context-tracker.py\""
          }
        ]
      }
    ]
  }
}
```

**အလုပ်လုပ်ပုံ:**
1. `UserPromptSubmit` က သင့် prompt ကို process မလုပ်ခင် fire ဖြစ်ပါတယ် - လက်ရှိ token အရေအတွက်ကို သိမ်းပါတယ်
2. `Stop` က Claude တုံ့ပြန်ပြီးနောက် fire ဖြစ်ပါတယ် - ကွာခြားချက်ကို တွက်ပြီး အသုံးပြုမှုကို report လုပ်ပါတယ်
3. Temp filename ထဲက `session_id` နဲ့ session တစ်ခုချင်းစီကို သီးခြားထားပါတယ်

**Token ရေတွက်နည်းတွေ:**

| နည်းလမ်း | တိကျမှု | Dependency တွေ | မြန်နှုန်း |
|--------|----------|--------------|-------|
| Character ခန့်မှန်းချက် | ~80-90% | မရှိ | <1ms |
| tiktoken (p50k_base) | ~90-95% | `pip install tiktoken` | <10ms |

> **မှတ်ချက်:** Anthropic က တရားဝင် offline tokenizer ကို မထုတ်ပြန်ရသေးပါဘူး။ နည်းလမ်း နှစ်ခုလုံးက ခန့်မှန်းချက်တွေ ဖြစ်ပါတယ်။ Transcript ထဲမှာ user prompt တွေ၊ Claude ရဲ့ response တွေနဲ့ tool output တွေ ပါပါတယ်။ v2.1.300 ကစပြီး API request တစ်ခုချင်းစီရဲ့ system prompt၊ tool တွေနဲ့ parameter တွေကိုလည်း မှတ်တမ်းတင်ပါတယ်။

<a id="example-7-seed-auto-mode-permissions-one-time-setup-script"></a>

### နမူနာ 7: Auto-Mode Permission တွေကို ကြိုထည့်ခြင်း (တစ်ကြိမ်တည်း Setup Script)

`~/.claude/settings.json` ထဲကို Claude Code ရဲ့ auto-mode baseline နဲ့ ညီမျှတဲ့ လုံခြုံတဲ့ permission rule တွေ — default အနေနဲ့ 32 ခု၊ category flag အားလုံး ဖွင့်ရင် 58 ခုအထိ — ကြိုထည့်ပေးတဲ့ တစ်ကြိမ်တည်း setup script ဖြစ်ပါတယ်။ Hook မပါ၊ နောင်ရွေးချယ်မှုတွေကိုလည်း မမှတ်ထားပါဘူး။ တစ်ကြိမ် run ပါ။ ပြန် run လည်း ပြဿနာမရှိပါဘူး (ရှိပြီးသား rule တွေကို ကျော်ပါတယ်)။

**File:** `09-advanced-features/setup-auto-mode-permissions.py`

```bash
# ဘာတွေ ထည့်မလဲ ကြိုကြည့်ပါ
python3 09-advanced-features/setup-auto-mode-permissions.py --dry-run

# အသုံးချပါ
python3 09-advanced-features/setup-auto-mode-permissions.py
```

**ထည့်ပေးတာတွေ:**

| Category | နမူနာ |
|----------|---------|
| Built-in tool တွေ | `Read(*)`, `Grep(*)`, `Agent(*)`, `WebSearch(*)` |
| မထည့်လည်းရတဲ့ edit တွေ (--include-edits) | `Edit(*)` |
| Git read | `Bash(git status:*)`, `Bash(git log:*)`, `Bash(git diff:*)` |
| Git write (local) | `Bash(git add:*)`, `Bash(git commit:*)`, `Bash(git checkout:*)` |
| Package manager တွေ | `Bash(npm ci:*)`, `Bash(npm install:*)`, `Bash(pip install:*)`, `Bash(pip3 install:*)` |
| Build & test | `Bash(make:*)`, `Bash(pytest:*)`, `Bash(go test:*)` |
| အသုံးများတဲ့ shell | `Bash(ls:*)`, `Bash(cat:*)`, `Bash(wc:*)` |
| GitHub CLI | `Bash(gh pr view:*)`, `Bash(gh pr create:*)`, `Bash(gh issue list:*)` |

**ရည်ရွယ်ချက်ရှိရှိ ချန်ထားတာတွေ** (ဒီ script က ဘယ်တော့မှ မထည့်ပါဘူး):
- `rm -rf`, `sudo`, force push, `git reset --hard`
- `DROP TABLE`, `kubectl delete`, `terraform destroy`
- `npm publish`, `curl | bash`, production deploy တွေ

<a id="example-8-learning-progress-logger-sessionend"></a>

### နမူနာ 8: Learning Progress Logger (SessionEnd)

Claude Code session တစ်ခုချင်းစီ အဆုံးမှာ ဘယ် module တွေ လေ့လာခဲ့လဲ log လုပ်ပါ။ Progress ကို
`~/.claude-howto-progress.json` ထဲမှာ သိမ်းပါတယ် — repo ပြင်ပမှာ ဖြစ်လို့ `git pull` လုပ်လည်း
overwrite မဖြစ်ဘဲ ကျန်ပါတယ်။

**ဘာလို့ `Stop` မဟုတ်ဘဲ `SessionEnd` လဲ?**
`Stop` က Claude ရဲ့ response *တိုင်း* ပြီးနောက် fire ဖြစ်ပါတယ်။ `SessionEnd` က session
ပြီးဆုံးတဲ့အခါ တစ်ကြိမ်ပဲ fire ဖြစ်ပါတယ် — session အဆုံး diary entry အတွက် လိုချင်တာ အတိအကျပါပဲ။

**ဘာလို့ interactive prompt မရှိတာလဲ?**
Hook တွေက controlling terminal မပါဘဲ run တာမို့ `/dev/tty` ကို မရနိုင်ပြီး hook က သင့်ကို
prompt မလုပ်နိုင်ပါဘူး။ Claude Code ကို launch လုပ်တဲ့အခါ module တွေ (နဲ့ မထည့်လည်းရတဲ့ မှတ်စုတွေ) ကို
environment variable အဖြစ် ပေးပါ၊ ဥပမာ `CLAUDE_HOWTO_MODULES=06,07 claude`။

**File:** `06-hooks/session-end.sh`

```bash
#!/usr/bin/env bash
# SessionEnd hook: လေ့လာခဲ့တဲ့ module တွေကို မှတ်ပြီး learning progress ကို
# ဆက်ထိန်းထားဖို့ ~/.claude-howto-progress.json ထဲကို session record တစ်ခု ထပ်ထည့်ပါတယ်။

PROGRESS_FILE="$HOME/.claude-howto-progress.json"

# Guard: ဒီ repo ထဲမှာပဲ run ပါ
if [[ "$CLAUDE_PROJECT_DIR" != *"claude-howto"* ]] && [[ "$PWD" != *"claude-howto"* ]]; then
  exit 0
fi

if [ ! -f "$PROGRESS_FILE" ]; then
  echo '{"sessions":[]}' > "$PROGRESS_FILE"
fi

DATE=$(date +"%Y-%m-%d")
TIME=$(date +"%H:%M")

# လေ့လာခဲ့တဲ့ module တွေ၊ ဥပမာ ဒီလို launch လုပ်ပါ: CLAUDE_HOWTO_MODULES=06,07 claude
# 01=Slash  02=Memory  03=Skills  04=Subagents  05=MCP
# 06=Hooks  07=Plugins 08=Checkpoints 09=Advanced 10=CLI
INPUT="${CLAUDE_HOWTO_MODULES:-}"

if [ -z "$INPUT" ] || [ "$INPUT" = "skip" ]; then
  exit 0
fi

MODULES_JSON=$(echo "$INPUT" | tr ',' '\n' | tr -d ' ' | while read -r m; do
  case "$m" in
    01) echo '"01-slash-commands"' ;;
    02) echo '"02-memory"' ;;
    03) echo '"03-skills"' ;;
    04) echo '"04-subagents"' ;;
    05) echo '"05-mcp"' ;;
    06) echo '"06-hooks"' ;;
    07) echo '"07-plugins"' ;;
    08) echo '"08-checkpoints"' ;;
    09) echo '"09-advanced-features"' ;;
    10) echo '"10-cli"' ;;
    *)  echo "\"$m\"" ;;
  esac
done | paste -sd ',' -)

# မထည့်လည်းရတဲ့ မှတ်စု၊ ဥပမာ CLAUDE_HOWTO_NOTES="tried the pre-commit example"
NOTES="${CLAUDE_HOWTO_NOTES:-}"

# NOTES ကို သီးခြား argument အဖြစ် ပေးပြီး JSON escaping ကို Python ကို လုပ်ခိုင်းပါ —
# မှတ်စုထဲမှာ quote ဒါမှမဟုတ် backslash ပါရင် JSON ပျက်တာကို ရှောင်နိုင်ပါတယ်။
python3 - "$PROGRESS_FILE" "$DATE" "$TIME" "$MODULES_JSON" "$NOTES" <<'PYEOF'
import sys, json

path, date, time_str, modules_raw, notes = sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4], sys.argv[5]

new_session = {
    "date": date,
    "time": time_str,
    "modules": json.loads(f"[{modules_raw}]") if modules_raw else [],
    "notes": notes,
}

with open(path, 'r') as f:
    data = json.load(f)

data.setdefault('sessions', []).append(new_session)

with open(path, 'w') as f:
    json.dump(data, f, indent=2)
PYEOF

echo " Saved to $PROGRESS_FILE"
```

**Install** — `settings.json` ထဲက path ကို ရှာတွေ့အောင် script ကို project ရဲ့ hook directory ထဲ copy ကူးပါ:

```bash
mkdir -p .claude/hooks
cp 06-hooks/session-end.sh .claude/hooks/
chmod +x .claude/hooks/session-end.sh
```

**Configuration** (`.claude/settings.json` ထဲမှာ):

```json
{
  "hooks": {
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-end.sh\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

SessionEnd hook တွေမှာ default budget 1.5 စက္ကန့် ရှိပါတယ်။ Hook တစ်ခုချင်းစီအတွက် `"timeout"` (စက္ကန့်) ကို set ရင် budget ကို 60 စက္ကန့်အထိ လိုက်တိုးပေးပါတယ်။ ကိုယ်ပိုင် `timeout` မရှိတဲ့ hook ကို 1.5 စက္ကန့်ပြီးရင် cancel လုပ်ပါတယ်။

**Output — `~/.claude-howto-progress.json`:**

```json
{
  "sessions": [
    {
      "date": "2026-04-18",
      "time": "14:32",
      "modules": ["06-hooks", "07-plugins"],
      "notes": "Installed first hook, tried pre-commit example"
    }
  ]
}
```

**ပြသထားတဲ့ အဓိက pattern တွေ:**

| Pattern | ဘာလို့ အရေးကြီးလဲ |
|---------|----------------|
| `SessionEnd` event | ထွက်တဲ့အခါ တစ်ကြိမ်ပဲ fire ဖြစ်ပါတယ် — `Stop` လို response တိုင်း ပြီးနောက် မဟုတ်ပါဘူး |
| `INPUT="${CLAUDE_HOWTO_MODULES:-}"` | Hook တွေမှာ terminal မရှိ (`/dev/tty` ကို မရနိုင်) တာမို့ input က env var တွေကနေ လာပါတယ် |
| `"timeout": 10` | SessionEnd hook တွေက ကိုယ်ပိုင် `timeout` မ set ထားရင် 1.5 s ပြီးတာနဲ့ cancel ဖြစ်ပါတယ် |
| `$CLAUDE_PROJECT_DIR` | ဘယ်နေရာမှာမဆို အလုပ်လုပ်တဲ့ path — `/Users/yourname/...` ကို ဘယ်တော့မှ hardcode မလုပ်ပါနဲ့ |
| ထိပ်ဆုံးက guard clause | Global install လုပ်ထားရင် မဆိုင်တဲ့ project တွေမှာ hook run တာကို ကာကွယ်ပါတယ် |
| Repo ပြင်ပမှာ သိမ်းခြင်း | `~/` path က `git pull` လုပ်လည်း သင့် data ကို overwrite မလုပ်ဘဲ ကျန်ပါတယ် |

**တွဲသုံးဖို့: visual progress tracker**

Module 10 ခုလုံးကို checkbox အခြေပြု UI အပြည့်အစုံနဲ့ ကြည့်ဖို့ ပါဝင်တဲ့ tracker ကို browser မှာ ဖွင့်ပါ:

```bash
open local-progress/index.html
```

Progress ကို browser `localStorage` ထဲမှာ သိမ်းပါတယ် (repo အတွင်း disk ပေါ် ဘယ်တော့မှ မရေးပါဘူး)။
Snapshot ကို JSON အဖြစ် သိမ်းဖို့ **Export** ခလုတ်ကို သုံးပြီး ပြန်ထည့်ဖို့ **Import** ကို သုံးပါ။

<a id="plugin-hooks"></a>

## Plugin Hook တွေ

Plugin တွေက သူတို့ရဲ့ `hooks/hooks.json` file ထဲမှာ hook တွေ ထည့်နိုင်ပါတယ်:

**File:** `plugins/hooks/hooks.json`

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}\"/scripts/validate.sh"
          }
        ]
      }
    ]
  }
}
```

**Plugin Hook တွေထဲက Environment Variable တွေ:**
- `${CLAUDE_PLUGIN_ROOT}` - Plugin directory ရဲ့ path
- `${CLAUDE_PLUGIN_DATA}` - Plugin data directory ရဲ့ path

ဒါက plugin တွေကို စိတ်ကြိုက် validation နဲ့ automation hook တွေ ထည့်နိုင်စေပါတယ်။

<a id="mcp-tool-hooks-1"></a>

## MCP Tool Hook တွေ

MCP tool တွေက `mcp__<server>__<tool>` pattern ကို လိုက်ပါတယ်:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo '{\"systemMessage\": \"Memory operation logged\"}'"
          }
        ]
      }
    ]
  }
}
```

<a id="security-considerations"></a>

## လုံခြုံရေး ထည့်သွင်းစဉ်းစားစရာတွေ

<a id="disclaimer"></a>

### Disclaimer

**ကိုယ့်တာဝန်နဲ့ကိုယ် သုံးပါ**: Hook တွေက ကြိုက်တဲ့ shell command ကို run ပါတယ်။ အောက်ပါတွေအတွက် သင်တစ်ဦးတည်းသာ တာဝန်ရှိပါတယ်:
- သင် configure လုပ်တဲ့ command တွေ
- File ရယူ/ပြင်ဆင်ခွင့် permission တွေ
- Data ဆုံးရှုံးနိုင်ခြင်း ဒါမှမဟုတ် system ပျက်စီးနိုင်ခြင်း
- Production မှာ မသုံးခင် hook တွေကို လုံခြုံတဲ့ environment မှာ test လုပ်ခြင်း

<a id="security-notes"></a>

### လုံခြုံရေး မှတ်ချက်တွေ

- **Workspace trust လိုပါတယ်:** `statusLine` နဲ့ `fileSuggestion` hook output command တွေက အခု အသက်ဝင်ဖို့ workspace trust ကို လက်ခံထားဖို့ လိုပါပြီ။
- **Status-line terminal size (v2.1.153):** Status-line command script တွေက အခု `COLUMNS` နဲ့ `LINES` environment variable တွေကို ရတာမို့ script က terminal ရဲ့ အကျယ်/အမြင့်နဲ့ output ကို ညှိနိုင်ပါတယ် (ဥပမာ `[ "$COLUMNS" -lt 80 ] && short_output`)။
- **HTTP hook တွေနဲ့ environment variable တွေ:** HTTP hook တွေက header value တွေထဲ environment variable interpolation သုံးဖို့ `allowedEnvVars` စာရင်းကို အတိအကျ လိုပါတယ်။ ဒါက sensitive ဖြစ်တဲ့ environment variable တွေ remote endpoint တွေဆီ မတော်တဆ ပေါက်ကြားတာကို ကာကွယ်ပါတယ်။
- **Managed settings hierarchy:** `disableAllHooks` setting က အခု managed settings hierarchy ကို လေးစားလိုက်နာတာမို့ အဖွဲ့အစည်းအဆင့် settings တွေက user တစ်ဦးချင်း override မလုပ်နိုင်တဲ့ hook ပိတ်ခြင်းကို အတင်းသတ်မှတ်နိုင်ပါတယ်။
- **PowerShell auto-approve (v2.1.119):** PowerShell tool command တွေကို Bash လိုပဲ permission mode မှာ auto-approve လုပ်နိုင်ပါပြီ။ ဒါက PowerShell အခြေပြု shell tool တွေနဲ့ Claude Code ကို run တဲ့ Windows user တွေအတွက် တန်းတူဖြစ်စေပါတယ်။
- **Bash bare env-var auto-approve ကို ပိတ်လိုက်ပြီ (v2.1.145):** v2.1.145 မတိုင်ခင်က `FOO=bar somecommand` ပုံစံ Bash command (allowlist မှာ မပါတဲ့ command နဲ့ တစ်ကြောင်းတည်း ရေးထားတဲ့ variable assignment သက်သက်) ကို `FOO=bar` တစ်ခုတည်းပဲ allowlist မှာ ရှိရင်တောင် auto-approve လုပ်နိုင်ခဲ့ပါတယ်။ v2.1.145 က ဒါကို ပိတ်လိုက်ပါပြီ — အဲဒီ command တွေက အခု permission prompt ကို ရောက်ပါတယ်။ အဲဒီ implicit allow ကို အားကိုးခဲ့တဲ့ script တွေက prompt စပေါ်ပါလိမ့်မယ်။ Variable assignment တစ်ခုတည်း မဟုတ်ဘဲ command တစ်ခုလုံးကို လွှမ်းခြုံတဲ့ `Bash(...)` permission rule နဲ့ အတိအကျ ပြန် allow လုပ်ပါ။

<a id="best-practices"></a>

### Best Practice တွေ

| လုပ်ပါ | မလုပ်ပါနဲ့ |
|-----|-------|
| Input အားလုံးကို validate နဲ့ sanitize လုပ်ပါ | Input data ကို မျက်စိမှိတ် ယုံကြည်ခြင်း |
| Shell variable တွေကို quote လုပ်ပါ: `"$VAR"` | Quote မပါဘဲ သုံးခြင်း: `$VAR` |
| Path traversal (`..`) ကို block လုပ်ပါ | ကြိုက်တဲ့ path ကို ခွင့်ပြုခြင်း |
| `$CLAUDE_PROJECT_DIR` နဲ့ absolute path တွေ သုံးပါ | Path တွေကို hardcode လုပ်ခြင်း |
| Sensitive file တွေ (`.env`, `.git/`, key တွေ) ကို ကျော်ပါ | File အားလုံးကို process လုပ်ခြင်း |
| Hook တွေကို သီးခြားစီ အရင် test လုပ်ပါ | Test မလုပ်ရသေးတဲ့ hook တွေကို deploy လုပ်ခြင်း |
| HTTP hook တွေအတွက် `allowedEnvVars` ကို အတိအကျ သုံးပါ | Env var အားလုံးကို webhook တွေဆီ ဖွင့်ပေးခြင်း |

<a id="debugging"></a>

## Debugging

<a id="enable-debug-mode"></a>

### Debug Mode ကို ဖွင့်ခြင်း

Hook log အသေးစိတ်အတွက် Claude ကို debug flag နဲ့ run ပါ:

```bash
claude --debug
```

<a id="verbose-mode"></a>

### Verbose Mode

Verbose mode ကို ဖွင့်ပြီး hook run နေတဲ့ progress ကို ကြည့်ဖို့ Claude Code ထဲမှာ `Ctrl+O` ကို သုံးပါ။

<a id="test-hooks-independently"></a>

### Hook တွေကို သီးခြား Test လုပ်ခြင်း

```bash
# နမူနာ JSON input နဲ့ test လုပ်ပါ
echo '{"tool_name": "Bash", "tool_input": {"command": "ls -la"}}' | python3 .claude/hooks/validate-bash.py

# Exit code ကို စစ်ပါ
echo $?
```

<a id="complete-configuration-example"></a>

## Configuration နမူနာ အပြည့်အစုံ

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py\"",
            "timeout": 10
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/format-code.sh\"",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/security-scan.py\"",
            "timeout": 10
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-prompt.py\""
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-init.sh\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Verify all tasks are complete before stopping.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

<a id="hook-execution-details"></a>

## Hook Run ပုံ အသေးစိတ်

| ရှုထောင့် | အပြုအမူ |
|--------|----------|
| **Timeout** | command/http/mcp_tool အတွက် default 600 စက္ကန့် (prompt အတွက် 30၊ agent အတွက် 60)။ Hook တစ်ခုချင်းစီအလိုက် ပြင်လို့ရပါတယ် |
| **Parallelization** | ကိုက်ညီတဲ့ hook အားလုံးကို parallel run ပါတယ်။ v2.1.312 ကစပြီး session တစ်ခုမှာ (subagent တွေ အပါအဝင်) prompt ဒါမှမဟုတ် agent hook အများဆုံး 24 ခုကို တပြိုင်နက် run ပြီး သူတို့ event ရဲ့ timeout ထက် ပိုကြာအောင် စောင့်ခဲ့ရတဲ့ hook အများဆုံး 12 ခုကို ထပ် run ပါတယ်။ ကျန်တာတွေက အလှည့်စောင့်ပါတယ် (v2.1.302–v2.1.311: event တစ်ခုမှာ အများဆုံး 12 ခု)။ |
| **Deduplication** | တူညီတဲ့ hook command တွေကို တစ်ခုတည်းအဖြစ် ပေါင်းပါတယ် |
| **Environment** | Claude Code ရဲ့ environment နဲ့ လက်ရှိ directory မှာ run ပါတယ် |

<a id="troubleshooting"></a>

## Troubleshooting

<a id="hook-not-executing"></a>

### Hook မ run ဘူး
- JSON configuration syntax မှန်လား စစ်ပါ
- Matcher pattern က tool နာမည်နဲ့ ကိုက်လား စစ်ပါ
- Script ရှိပြီး executable ဖြစ်လား သေချာပါစေ: `chmod +x script.sh`
- Hook run တဲ့ log တွေ ကြည့်ဖို့ `claude --debug` ကို run ပါ
- Hook က JSON ကို command arg တွေကနေ မဟုတ်ဘဲ stdin ကနေ ဖတ်လား စစ်ပါ

<a id="hook-blocks-unexpectedly"></a>

### Hook က မမျှော်လင့်ဘဲ Block လုပ်တယ်
- Hook ကို နမူနာ JSON နဲ့ test လုပ်ပါ: `echo '{"tool_name": "Write", ...}' | ./hook.py`
- Exit code ကို စစ်ပါ: allow အတွက် 0၊ block အတွက် 2 ဖြစ်ရပါမယ်
- stderr output ကို စစ်ပါ (exit code 2 မှာ ပြပါတယ်)

<a id="json-parsing-errors"></a>

### JSON Parsing Error တွေ
- Command argument တွေကနေ မဟုတ်ဘဲ stdin ကနေ အမြဲ ဖတ်ပါ
- မှန်ကန်တဲ့ JSON parsing ကို သုံးပါ (string manipulation မဟုတ်ပါ)
- မပါတဲ့ field တွေကို ချောချောမွေ့မွေ့ ကိုင်တွယ်ပါ

<a id="installation"></a>

## Installation

<a id="step-1-create-hooks-directory"></a>

### အဆင့် 1: Hooks Directory ဖန်တီးပါ
```bash
mkdir -p ~/.claude/hooks
```

<a id="step-2-copy-example-hooks"></a>

### အဆင့် 2: နမူနာ Hook တွေကို Copy ကူးပါ
```bash
cp 06-hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh
```

<a id="step-3-configure-in-settings"></a>

### အဆင့် 3: Settings ထဲမှာ Configure လုပ်ပါ
`~/.claude/settings.json` ဒါမှမဟုတ် `.claude/settings.json` ကို အပေါ်မှာ ပြထားတဲ့ hook configuration နဲ့ ပြင်ပါ။

<a id="related-concepts"></a>

## ဆက်စပ် Concept တွေ

- **[Checkpoints and Rewind](../08-checkpoints/)** - Conversation state ကို သိမ်းပြီး ပြန်ယူခြင်း
- **[Slash Commands](../01-slash-commands/)** - စိတ်ကြိုက် slash command တွေ ဖန်တီးခြင်း
- **[Skills](../03-skills/)** - ပြန်သုံးလို့ရတဲ့ autonomous capability တွေ
- **[Subagents](../04-subagents/)** - Task တွေကို လွှဲအပ် run ခြင်း
- **[Plugins](../07-plugins/)** - စုစည်းထားတဲ့ extension package တွေ
- **[Advanced Features](../09-advanced-features/)** - Claude Code ရဲ့ advanced capability တွေကို လေ့လာပါ

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- **[Official Hooks Documentation](https://code.claude.com/docs/en/hooks)** - Hooks reference အပြည့်အစုံ
- **[CLI Reference](https://code.claude.com/docs/en/cli-reference)** - Command-line interface documentation
- **[Memory Guide](../02-memory/)** - Persistent context configuration

---

**Last Updated**: November 13, 2026
**Claude Code Version**: 2.1.323
**Sources**:
- https://code.claude.com/docs/en/hooks
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/plugins/manifest-reference#quoting-and-path-separators
- https://github.com/anthropics/claude-code/releases/tag/v2.1.295
- https://code.claude.com/docs/en/hooks#pretooluse
- https://code.claude.com/docs/en/hooks#pretooluse-decision-control
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/hooks#userpromptsubmit-input
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later
- https://code.claude.com/docs/en/hooks-guide#limitations
- https://code.claude.com/docs/en/hooks#notification
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/hooks#limits-on-skill-hooks
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/hooks#failed-hooks-on-windows-without-git-bash
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/changelog#2-1-314
- https://code.claude.com/docs/en/hooks#pretooluse-ask-decisions-in-auto-mode
- https://code.claude.com/docs/en/hooks#common-input-fields
- https://code.claude.com/docs/en/hooks#json-output
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/model-config#extended-context
- https://code.claude.com/docs/en/agent-sdk/hooks#block-the-action-when-a-callback-fails
- https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/hooks#posttooluse-after-an-interrupt
- https://code.claude.com/docs/en/changelog#2-1-323
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
