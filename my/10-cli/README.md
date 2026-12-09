<!-- i18n-source: 10-cli/README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="cli-reference"></a>

# CLI Reference

<a id="overview"></a>

## အကျဉ်းချုပ်

Claude Code CLI (Command Line Interface) က Claude Code နဲ့ အပြန်အလှန် လုပ်ဆောင်တဲ့ အဓိကနည်းလမ်း ဖြစ်ပါတယ်။ Query တွေ run တာ၊ session တွေ စီမံတာ၊ model တွေ configure လုပ်တာနဲ့ Claude ကို development workflow တွေထဲ ပေါင်းစပ်တာအတွက် အစွမ်းထက်တဲ့ option တွေကို ပေးပါတယ်။

<a id="architecture"></a>

## ဖွဲ့စည်းပုံ

```mermaid
graph TD
    A["User Terminal"] -->|"claude [options] [query]"| B["Claude Code CLI"]
    B -->|Interactive| C["REPL Mode"]
    B -->|"--print"| D["Print Mode (SDK)"]
    B -->|"--resume"| E["Session Resume"]
    C -->|Conversation| F["Claude API"]
    D -->|"Query တစ်ခုတည်း"| F
    E -->|"Context ကို load"| F
    F -->|Response| G["Output"]
    G -->|text/json/stream-json| H["Terminal/Pipe"]
```

<a id="runtime--packaging"></a>

## Runtime နဲ့ Packaging

**v2.1.113** ကစပြီး Claude Code CLI က optional npm dependency တွေကနေတဆင့် **platform အလိုက် native binary** (macOS၊ Linux၊ Windows) ကို launch လုပ်ပါတယ်။ Binary ကို install လုပ်ချိန်မှာ သင့် OS နဲ့ architecture အလိုက် ကိုက်ညီအောင် ရွေးပါတယ် — အဟောင်း bundled-JavaScript runtime က macOS ဒါမှမဟုတ် Linux မှာ default မဟုတ်တော့ပါဘူး။

**အကြံပြုထားတဲ့ install နည်း** က native installer ဖြစ်ပါတယ် (`curl -fsSL https://claude.ai/install.sh | bash`၊ Windows မှာ `irm https://claude.ai/install.ps1 | iex`)။ တရားဝင် README မှာ npm installation ကို deprecate လုပ်ထားပါတယ်။ Native installer၊ Homebrew (`brew install --cask claude-code`) ဒါမှမဟုတ် WinGet (`winget install Anthropic.ClaudeCode`) ကို ဦးစားပေးပါ။ ကိုးကားဖို့အတွက် `npm install -g @anthropic-ai/claude-code` (Node.js 22+) က platform အလိုက် optional dependency ကနေတဆင့် native binary တူတူကို install လုပ်ပါတယ်။ Claude Code ရဲ့ postinstall step ကို default အနေနဲ့ ကျော်တဲ့ npm 12 မှာ အဲဒီ install က `Error: claude native binary not installed.` နဲ့ ပြီးဆုံးပါတယ် — native installer ကို ပြောင်းသုံးပါ ဒါမှမဟုတ် [Fix an npm 12 install](https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install) ကို လိုက်နာပါ။

**Download host** (v2.1.116+): native-binary artifact တွေကို `https://downloads.claude.ai/claude-code-releases` ကနေ serve လုပ်ပါတယ်။

> **Corporate / proxy user တွေ**: Network က တိတိကျကျ allowlist လိုရင် `downloads.claude.ai` (နဲ့ `https://downloads.claude.ai/claude-code-releases`) ကို proxy egress rule တွေထဲ ထည့်ပါ။ အရင်က `storage.googleapis.com` ဒါမှမဟုတ် npm registry ကိုပဲ allowlist လုပ်ထားခဲ့တဲ့ environment တွေကို update လုပ်ရပါမယ်၊ မဟုတ်ရင် `claude update` နဲ့ ကနဦး install fail ဖြစ်ပါလိမ့်မယ်။ Bedrock၊ Mantle၊ Vertex နဲ့ Foundry မှာ Claude Code က `downloads.claude.ai` ပေါ်က sign လုပ်ထားတဲ့ file ကနေ model settings တွေကိုလည်း load လုပ်ပါတယ် (v2.1.311)။ ပိတ်ဖို့ `CLAUDE_CODE_MODEL_CATALOG=off` ကို set လုပ်ပါ။

အဟောင်း JavaScript bundle ကို Windows နဲ့ အဲဒါကို pin လုပ်ထားတဲ့ environment တွေအတွက် ထုတ်ပေးဆဲပါ။ အဲဒီ install တွေက Glob နဲ့ Grep ကို first-class tool အဖြစ် ဆက်ပါဝင်ပါတယ် ([Tool တွေ](#tool--permission-management) အောက်က Glob/Grep footnote ကို ကြည့်ပါ)။

<a id="cli-commands"></a>

## CLI Command တွေ

| Command | ဖော်ပြချက် | နမူနာ |
|---------|-------------|---------|
| `claude` | Interactive REPL ကို စပါတယ် | `claude` |
| `claude "query"` | ကနဦး prompt နဲ့ REPL ကို စပါတယ် | `claude "explain this project"` |
| `claude -p "query"` | Print mode - query လုပ်ပြီး exit လုပ်ပါတယ် | `claude -p "explain this function"` |
| `cat file \| claude -p "query"` | Pipe လုပ်ထားတဲ့ content ကို process လုပ်ပါတယ် | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | နောက်ဆုံး conversation ကို ဆက်လုပ်ပါတယ် | `claude -c` |
| `claude -c -p "query"` | Print mode နဲ့ ဆက်လုပ်ပါတယ် | `claude -c -p "check for type errors"` |
| `claude -r "<session>" "query"` | ID ဒါမှမဟုတ် နာမည်နဲ့ session ကို ပြန်စပါတယ် | `claude -r "auth-refactor" "finish this PR"` |
| `claude update` | နောက်ဆုံး version ကို update လုပ်ပါတယ် | `claude update` |
| `/restart` (slash command၊ alias `/update`) | Install လုပ်ထားတဲ့ update ကို apply လုပ်ဖို့ Claude Code ကို restart လုပ်ပြီး ဒီ session ကို ပြန်စပါတယ်။ Pro၊ Max နဲ့ Ultra plan တွေ၊ macOS ဒါမှမဟုတ် Linux ပေါ်က native install၊ WSL မဟုတ်ပါ (v2.1.288+) | `/restart` |
| `/doctor` (slash command) | Installation၊ config နဲ့ plugin health ကို စစ်ဆေးပါတယ်။ v2.1.116 ကစပြီး **Claude တုံ့ပြန်နေတုန်း** ဖွင့်နိုင်ပြီး status icon တွေကို inline ပြကာ တွေ့ရှိထားတဲ့ ပြဿနာတွေကို auto-fix လုပ်ဖို့ `f` keypress ကို လက်ခံပါတယ်။ v2.1.178 က ပိုရှင်းတဲ့ status icon တွေနဲ့ highlight လုပ်ထားတဲ့ command တွေပါတဲ့ flat tree layout ကို ပြန်ပြင်ခဲ့ပါတယ် | REPL ထဲမှာ `/doctor` ကို run ပါ |
| `claude mcp` | MCP server တွေကို configure လုပ်ပါတယ် (auth အတွက် `login`/`logout` အပါအဝင်၊ v2.1.186+) | [MCP documentation](../05-mcp/) ကို ကြည့်ပါ |
| `claude mcp serve` | Claude Code ကို MCP server အဖြစ် run ပါတယ် | `claude mcp serve` |
| `claude agents` | **Agent View** (Research Preview၊ v2.1.139+) ကို ဖွင့်ပါတယ် — Claude Code session တိုင်းကို status နဲ့ စာရင်းပြတဲ့ multi-session manager။ အောက်က [Agent View](#agent-view-claude-agents-v21139) ကို ကြည့်ပါ။ | `claude agents` |
| `claude auto-mode defaults` | Auto mode default rule တွေကို JSON အဖြစ် print လုပ်ပါတယ် | `claude auto-mode defaults` |
| `claude auto-mode reset` | Default auto-mode configuration ကို confirmation prompt နဲ့ ပြန်ထားပါတယ် (`--yes` နဲ့ ကျော်နိုင်) (v2.1.212) | `claude auto-mode reset --yes` |
| `claude remote-control` | Remote Control server တစ်ခုကို စပါတယ် (server mode၊ local interactive session မပါ၊ session အများအပြားကို serve လုပ်ပြီး `--capacity` default 32) | `claude remote-control --name "My Project"` |
| `claude --remote-control [name]` | Remote Control ဖွင့်ထားတဲ့ interactive session တစ်ခုကို စပါတယ် (alias `--rc`) | `claude --rc` |
| `claude plugin` | Plugin တွေကို စီမံပါတယ် (install၊ enable၊ disable) | `claude plugin install my-plugin` |
| `claude plugin init <name>` | `~/.claude/skills/<name>/` (user-global) မှာ plugin အသစ်တစ်ခုကို scaffold လုပ်ပါတယ် — နောက် session မှာ `<name>@skills-dir` အဖြစ် အလိုအလျောက် load ဖြစ်ပြီး marketplace မလိုပါ (v2.1.157+) | `claude plugin init my-plugin` |
| `claude plugin tag [path]` | `plugin.json` နဲ့ ဝန်းရံထားတဲ့ marketplace entry တို့ ကိုက်ညီကြောင်း validate လုပ်ပြီး `[path]` က plugin အတွက် `{name}--v{version}` release git tag တစ်ခု ဖန်တီးပါတယ် (v2.1.118+) | `claude plugin tag ./my-plugin` |
| `claude install [version]` | သတ်မှတ်ထားတဲ့ native-binary version ကို install လုပ်ပါတယ်။ `stable`၊ `latest` ဒါမှမဟုတ် version string ကို လက်ခံပါတယ် | `claude install 2.1.131` |
| `claude purge [path]` | Project တစ်ခုအတွက် local Claude Code state အားလုံး (transcript၊ task၊ debug log၊ file-edit history၊ prompt history နဲ့ `~/.claude.json` entry) ကို ဖျက်ပါတယ်။ Interactive picker အတွက် `[path]` ကို ချန်ထားပါ။ Flag တွေ: preview အတွက် `--dry-run`၊ confirmation ကျော်ဖို့ `-y/--yes`၊ item တစ်ခုစီ confirm လုပ်ဖို့ `-i/--interactive`၊ project တိုင်းအတွက် `--all` (v2.1.126+) — v2.1.288 မှာ `claude project purge` ကနေ နာမည်ပြောင်းခဲ့ပြီး နာမည်အဟောင်းက အလုပ်လုပ်ဆဲဖြစ်ကာ notice ပြပါတယ် | `claude purge ~/work/repo --dry-run` |
| `claude plugin prune` | မိဘမဲ့ဖြစ်နေတဲ့ (parent plugin မရှိတော့တဲ့) အလိုအလျောက် install လုပ်ထားတဲ့ plugin dependency တွေကို ဖယ်ရှားပါတယ်။ `plugin uninstall --prune` က target ကို uninstall လုပ်ပြီးနောက် အဲဒီ cascade ကိုပဲ လုပ်ပါတယ် (v2.1.121+) | `claude plugin prune` |
| `claude ultrareview [target]` | `/ultrareview` ကို non-interactive အနေနဲ့ run ပါတယ်။ တွေ့ရှိချက်တွေကို stdout ထဲ print လုပ်ပြီး အောင်မြင်ရင် 0 / fail ရင် 1 / Ctrl-C နဲ့ ရပ်ရင် 130 နဲ့ exit လုပ်ပါတယ်။ Raw payload အတွက် `--json`၊ 45 မိနစ် default ကို override လုပ်ဖို့ `--timeout <minutes>` (v2.1.260 ကစပြီး) နဲ့ တွေ့ရှိချက်တွေကို PR ဆီ ပြန် post လုပ်မလုပ် ထိန်းချုပ်ဖို့ `--post` / `--no-post` ကို သုံးပါ။ မယုံကြည်ရသေးတဲ့ folder ထဲမှာ terminal ပေါ်ဆို မေးပြီး မဟုတ်ရင် 1 နဲ့ exit လုပ်ပါတယ်။ Script နဲ့ CI တွေမှာ target နောက်မှာ `--trust-workspace` ကို ထည့်ပါ (v2.1.309+)။ **Claude Code v2.1.227 ဒါမှမဟုတ် နောက်ပိုင်း လိုပါတယ်** | `claude ultrareview 1234 --json --no-post` |
| `claude self-hosted-runner [setup\|doctor\|orchestrator]` | Claude Code cloud session တွေကို သင့်ကိုယ်ပိုင်စက် ဒါမှမဟုတ် container ပေါ်မှာ host လုပ်တဲ့ runner တစ်ခုကို စပါတယ်။ `setup` က လမ်းညွှန်ပေးတဲ့ operator walkthrough၊ `doctor` က deploy လုပ်ထားတဲ့ runner ကို စစ်ဆေးပြီး `orchestrator` က လိုအပ်တဲ့အခါ runner တွေကို spawn လုပ်ပါတယ် (သူ့ရဲ့ `--shutdown-drain-sec`၊ v2.1.299၊ က SIGTERM မှာ လုပ်ဆောင်နေဆဲ poll နဲ့ spawn hook တွေကို ပြီးအောင် လုပ်ခွင့်ပေးပါတယ်)။ **Team နဲ့ Enterprise plan တွေ၊ Claude Code v2.1.224 ဒါမှမဟုတ် နောက်ပိုင်း လိုပါတယ်။** Windows မှာ startup က `--base-dir` ကို တိတိကျကျ လိုပါတယ် (v2.1.229)။ v2.1.307 ကစပြီး checkout hook တွေကို default အနေနဲ့ 30 မိနစ်ကြာရင် ရပ်လို့ session ရဲ့ setup fail ဖြစ်ပါတယ်။ `--checkout-hook-timeout-min` ကို မြှင့်ပါ ဒါမှမဟုတ် `0` လို့ set လုပ်ပါ။ v2.1.311 ကစပြီး `--hold-idle-file <path>` နဲ့ `--max-hold-min <n>` (default `1440`၊ `0` က ပိတ်ပါတယ်) က host က ချန်ထားခဲ့တဲ့ run နေဆဲ process တွေကို report လုပ်နေတုန်း idle session ကို ထိန်းထားပါတယ် | `claude self-hosted-runner setup` |
| `claude auth login` | Login ဝင်ပါတယ် (`--email`၊ `--sso` ကို support လုပ်ပါတယ်)။ v2.1.126 ကစပြီး browser callback က localhost ကို မရောက်နိုင်တဲ့အခါ (WSL2၊ SSH၊ container) terminal ထဲ paste လုပ်တဲ့ OAuth code ကို fallback အဖြစ် လက်ခံပါတယ် | `claude auth login --email user@example.com` |
| `claude auth logout` | လက်ရှိ account ကနေ logout လုပ်ပါတယ် | `claude auth logout` |
| `claude auth status` | Auth status ကို စစ်ပါတယ် (login ဝင်ထားရင် exit 0၊ မဝင်ထားရင် 1)။ v2.1.318 ကစပြီး output မှာ သိမ်းထားတဲ့ claude.ai sign-in ပြီးဆုံးမယ့် ရက်စွဲ `loginExpiresAt` ပါပါတယ် | `claude auth status` |

<a id="core-flags"></a>

## အဓိက Flag တွေ

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `-p, --print` | Interactive mode မပါဘဲ response ကို print လုပ်ပါတယ် | `claude -p "query"` |
| `-c, --continue` | နောက်ဆုံး conversation ကို load လုပ်ပါတယ် | `claude --continue` |
| `-r, --resume` | ID ဒါမှမဟုတ် နာမည်နဲ့ သတ်မှတ်ထားတဲ့ session ကို ပြန်စပါတယ် | `claude --resume auth-refactor` |
| `-v, --version` | Version နံပါတ်ကို output ထုတ်ပါတယ် | `claude -v` |
| `--system-prompt-snapshot off` | Conversation နဲ့ မှတ်တမ်းတင်ထားတဲ့ prompt ကို ပြန်မသုံးဘဲ request တိုင်းမှာ system prompt ကို အသစ် render လုပ်ပါတယ်။ Prompt text ကို ထပ်ခါထပ်ခါ ပြင်နေတုန်း အသုံးဝင်ပါတယ် (v2.1.257+) | `claude --system-prompt-snapshot off` |
| `-w, --worktree` | သီးခြား git worktree ထဲမှာ စပါတယ်။ v2.1.233 ကစပြီး GitHub PR URL အပြင် GitLab merge-request URL ကိုလည်း လက်ခံပါတယ် | `claude -w` |
| `-n, --name` | Session display နာမည် | `claude -n "auth-refactor"` |
| `--from-pr <url-or-number>` | Pull/merge request နဲ့ ချိတ်ထားတဲ့ session တွေကို ပြန်စပါတယ်။ v2.1.119 ကစပြီး GitHub (cloud + Enterprise)၊ GitLab MR နဲ့ Bitbucket PR URL တွေကို လက်ခံပါတယ်။ အရင်က GitHub.com ပဲ | `claude --from-pr 42` ဒါမှမဟုတ် `claude --from-pr https://gitlab.example.com/org/repo/-/merge_requests/17` |
| `--cloud [description\|session_id\|url]` | ပေးထားတဲ့ description နဲ့ claude.ai ပေါ်မှာ cloud session တစ်ခု ဖန်တီးပါတယ်၊ ဒါမှမဟုတ် session ID ဒါမှမဟုတ် claude.ai/code URL နဲ့ ရှိပြီးသားတစ်ခုကို ချိတ်ပါတယ် | `claude --cloud "implement API"` |
| `--remote "task"` | ရှိပြီးသား session ပုံစံ အပါအဝင် **`--cloud` ရဲ့ deprecated alias** ဖြစ်ပါတယ်။ `--cloud` ကို သုံးပါ | `claude --remote "implement API"` |
| `--remote-control, --rc` | Remote Control နဲ့ interactive session | `claude --rc` |
| `--teleport [session]` | Web session ကို local မှာ ပြန်စပါတယ်။ Argument မပါတဲ့ပုံစံက web session တွေရဲ့ picker ကို ဖွင့်ပါတယ်၊ session ID ပေးရင် အဲဒီ session ကို တိုက်ရိုက် ပြန်စပါတယ်။ claude.ai subscription လိုပါတယ် | `claude --teleport` |
| `--teammate-mode` | Agent team display mode | `claude --teammate-mode tmux` |
| `--bare` | Minimal mode (hook၊ skill၊ plugin၊ MCP၊ auto memory၊ CLAUDE.md တွေကို ကျော်ပါတယ်) | `claude --bare` |
| `--safe-mode` | Config ပြဿနာတွေကို ခွဲခြားဖို့ customization အားလုံး (CLAUDE.md၊ plugin၊ skill၊ hook၊ MCP) ပိတ်ပြီး စပါတယ်။ `CLAUDE_CODE_SAFE_MODE=1` လည်း ရပါတယ် (v2.1.169) | `claude --safe-mode` |
| `--restricted` | မယုံကြည်ရတဲ့ ဒါမှမဟုတ် မျှဝေသုံးတဲ့ အသုံးပြုမှုအတွက် session ကို ပိတ်ဆို့ပါတယ်: built-in command နဲ့ code run တဲ့ tool တွေနဲ့ WebFetch ကို ဖယ်ရှားပြီး user/project/local settings ကို လျစ်လျူရှုကာ file tool တွေကို working directory တွေအတွင်း ကန့်သတ်ပြီး `bypassPermissions` နဲ့ cloud session တွေကို ငြင်းပါတယ်။ `CLAUDE_CODE_RESTRICTED=1` လည်း ရပါတယ် (v2.1.248+) | `claude --restricted -p "summarize this repo"` |
| `--permission-mode auto` | Auto permission mode နဲ့ စပါတယ် (v2.1.111 ကစပြီး ဖယ်ရှားခဲ့တဲ့ `--enable-auto-mode` flag ကို အစားထိုးပါတယ်) | `claude --permission-mode auto` |
| `--channels` | MCP channel plugin တွေကို subscribe လုပ်ပါတယ်။ Entry တွေကို `plugin:<name>@<marketplace>` လို့ tag တပ်ရပါမယ်၊ နာမည်ချည်းသက်သက်ကို ငြင်းပါတယ် | `claude --channels plugin:discord@my-marketplace` |
| `--chrome` / `--no-chrome` | Chrome browser integration ကို ဖွင့်/ပိတ် | `claude --chrome` |
| `--effort` | Thinking effort level ကို သတ်မှတ်ပါတယ် | `claude --effort high` |
| `--desktop` | လက်ရှိ directory ပေါ်မှာ session ကို Claude desktop app ထဲ ဖွင့်ပါတယ်။ Session ကို ရွေးဖို့ `--continue` ဒါမှမဟုတ် `--resume <id>` ကို ထည့်ပါ (v2.1.285) | `claude --desktop --continue` |
| `--init` / `--init-only` | `--init` က session မစခင် initialization (Setup) hook တွေကို run ပါတယ်၊ print mode မှာပဲ။ `--init-only` က Setup နဲ့ `SessionStart` hook တွေကို run ပြီး exit လုပ်ပါတယ် | `claude -p --init "query"` |
| `--maintenance` | Session မစခင် maintenance (Setup) hook တွေကို run ပါတယ် (print mode မှာပဲ) | `claude -p --maintenance "query"` |
| `--disable-slash-commands` | Skill နဲ့ slash command အားလုံးကို ပိတ်ပါတယ် | `claude --disable-slash-commands` |
| `--no-session-persistence` | Session သိမ်းခြင်းကို ပိတ်ပါတယ် (print mode) | `claude -p --no-session-persistence "query"` |
| `--exclude-dynamic-system-prompt-sections` | ပိုကောင်းတဲ့ prompt cache hit rate အတွက် system prompt ကနေ dynamic section တွေကို ဖယ်ထုတ်ပါတယ် | `claude -p --exclude-dynamic-system-prompt-sections "query"` |

<a id="restricted-mode---restricted-v21248"></a>

### Restricted Mode (`--restricted`၊ v2.1.248+)

`--restricted` (ဒါမှမဟုတ် `CLAUDE_CODE_RESTRICTED=1`) က input ကို သင် မထိန်းချုပ်နိုင်တဲ့ တစ်စုံတစ်ယောက်ကိုယ်စား `claude` ကို run ဖို့ ဖြစ်ပါတယ် — မျှဝေသုံးတဲ့ စက်ပေါ်က evaluation harness၊ ပြင်ပ contributor က trigger လုပ်တဲ့ CI job၊ demo box။ အောက်ပါအားလုံးကို apply လုပ်ပါတယ်:

- **Command ဒါမှမဟုတ် code run တဲ့ tool တွေကို ဖယ်ရှားပါတယ်** — Bash၊ PowerShell နဲ့ REPL — နဲ့ WebFetch ကိုပါ၊ `--tools` က တိတိကျကျ နာမည်တပ်ထားခြင်း မရှိရင်။
- **User၊ project နဲ့ local settings file တွေကို လျစ်လျူရှုပါတယ်။** Managed settings နဲ့ တိတိကျကျ ပေးထားတဲ့ `--settings` file ကတော့ သက်ရောက်ဆဲဖြစ်လို့ administrator က ထိန်းချုပ်မှု ရှိနေပြီး check in လုပ်ထားတဲ့ `.claude/settings.json` က sandbox ကို မချဲ့နိုင်ပါဘူး။
- **File tool တွေကို working directory တွေအတွင်း ကန့်သတ်ပါတယ်**၊ ဒါကြောင့် read နဲ့ write တွေက သင် စတင်ခဲ့တဲ့ path တွေကနေ မထွက်နိုင်ပါဘူး။
- **`bypassPermissions` ကို ငြင်းပါတယ်**၊ ဘယ်လိုနည်းနဲ့ တောင်းဆိုသည်ဖြစ်စေ။
- **Cloud session တွေ ဖန်တီးတာကို ငြင်းပါတယ်**၊ ဒါကြောင့် restricted run က အလုပ်ကို စက်အပြင် မပို့နိုင်ပါဘူး။

```bash
# Evaluation harness: shell မပါ၊ network fetch မပါ၊ settings inheritance မပါ
claude --restricted -p "summarize the architecture of this repo"

# Lockdown တူတူ၊ ဒါပေမဲ့ tool တစ်ခုကို ရည်ရွယ်ချက်ရှိရှိ ပြန်ဖွင့်ပါ
claude --restricted --tools WebFetch -p "check the linked RFC"
```

> **မှတ်ချက်**: `--restricted` က `--permission-mode` ထက် ပိုကြမ်းတဲ့ lock ဖြစ်ပါတယ်။ Tool တွေအတွက် prompt မမေးဘဲ လုံးဝ ဖယ်ရှားလို့ restricted session ကို session အတွင်းကနေ မချဲ့နိုင်ပါဘူး။

<a id="interactive-vs-print-mode"></a>

### Interactive နဲ့ Print Mode နှိုင်းယှဉ်ချက်

```mermaid
graph LR
    A["claude"] -->|Default| B["Interactive REPL"]
    A -->|"-p flag"| C["Print Mode"]
    B -->|"Feature တွေ"| D["Multi-turn conversation<br>Tab completion<br>History<br>Slash commands"]
    C -->|"Feature တွေ"| E["Query တစ်ခုတည်း<br>Script ရေးလို့ရ<br>Pipe လုပ်လို့ရ<br>JSON output"]
```

**Interactive Mode** (default):
```bash
# Interactive session ကို စပါ
claude

# ကနဦး prompt နဲ့ စပါ
claude "explain the authentication flow"
```

**Print Mode** (non-interactive):
```bash
# Query တစ်ခုတည်း လုပ်ပြီး exit လုပ်ပါ
claude -p "what does this function do?"

# File content ကို process လုပ်ပါ
cat error.log | claude -p "explain this error"

# တခြား tool တွေနဲ့ ဆက်တွဲပါ
claude -p "list todos" | grep "URGENT"
```

<a id="model--configuration"></a>

## Model နဲ့ Configuration

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--model` | Model ကို သတ်မှတ်ပါတယ် (sonnet၊ opus၊ haiku ဒါမှမဟုတ် နာမည်အပြည့်) | `claude --model opus` |
| `--fallback-model` | Primary model overload ဖြစ်တဲ့အခါ/မရနိုင်တဲ့အခါ အလိုအလျောက် model fallback။ `fallbackModel` setting နဲ့ သုံးခုအထိ configure လုပ်နိုင်ပါတယ်။ v2.1.166 ကစပြီး interactive session တွေမှာလည်း သက်ရောက်ပါတယ် (အရင်က print mode မှာပဲ) | `claude -p --fallback-model sonnet "query"` |
| `--agent` | Session အတွက် agent ကို သတ်မှတ်ပါတယ် | `claude --agent my-custom-agent` |
| `--agents` | JSON နဲ့ custom subagent တွေကို သတ်မှတ်ပါတယ် | [Agents Configuration](#agents-configuration) ကို ကြည့်ပါ |
| `--effort` | Effort level ကို သတ်မှတ်ပါတယ် (low၊ medium၊ high၊ xhigh၊ max) | `claude --effort xhigh` |

<a id="model-selection-examples"></a>

### Model ရွေးချယ်ခြင်း နမူနာတွေ

```bash
# ရှုပ်ထွေးတဲ့ task တွေအတွက် Opus 5.5 ကို သုံးပါ
claude --model opus "design a caching strategy"

# အမြန် task တွေအတွက် Haiku ကို သုံးပါ (v2.1.293 ကစပြီး Anthropic API မှာ Haiku 5.5၊ Bedrock၊ Vertex နဲ့ Foundry မှာ Haiku 4.5)
claude --model haiku -p "format this JSON"

# Model နာမည်အပြည့်
claude --model claude-sonnet-4-6 "review this code"

# ယုံကြည်စိတ်ချရမှုအတွက် fallback နဲ့
claude -p --model opus --fallback-model sonnet "analyze architecture"

# opusplan ကို သုံးပါ (Opus က plan ဆွဲပြီး Sonnet က execute လုပ်ပါတယ်)
claude --model opusplan "design and implement the caching layer"
```

> **Gateway model discovery (v2.1.129+၊ opt-in)**: `ANTHROPIC_BASE_URL` က Anthropic-compatible gateway တစ်ခုကို ညွှန်နေရင် gateway ရဲ့ `/v1/models` endpoint ကနေ `/model` ကို ဖြည့်ဖို့ `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` ကို set လုပ်ပါ။ Env var မပါရင် `/model` က built-in static list ကို ပြန်သုံးပါတယ်။ Discovery call က user သုံးခွင့်မရှိနိုင်တဲ့ model တွေကို ပြနိုင်လို့ flag က opt-in ဖြစ်ပါတယ် (v2.1.129 မှာ ပြောင်းခဲ့)။ v2.1.126 က implicit ဖြစ်အောင် လုပ်ခဲ့ပြီး အဲဒီ behavior ကို ပြန်ပြောင်းခဲ့ပါတယ်။

> **Custom base URL နောက်ကွယ်က 1M context (v2.1.285)**: `ANTHROPIC_BASE_URL` က custom endpoint ကို ညွှန်တဲ့ session တွေက အခု 1M context window ရှိတဲ့ model တွေ (Opus 4.7+၊ Sonnet 5+၊ Fable) ရဲ့ 1M context window ကို သုံးပါတယ်။ Gateway က 200K မှာ ရပ်ရင် `/autocompact 200k` ကို run ပါ။

> **Third-party provider တွေမှာ default 1M context (v2.1.287)**: Opus 4.7+ နဲ့ Fable က အခု Amazon Bedrock၊ Google Vertex AI၊ Microsoft Foundry နဲ့ Claude apps gateway မှာ `[1m]` suffix မပါဘဲ 1M context window ကို default သုံးပါတယ်။ 200K မှာ ထားချင်ရင် `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` ကို set လုပ်ပါ။

> **Org default model (v2.1.196)**: Org admin က default model ကို သတ်မှတ်ထားရင် `/model` က "Org default" (ဒါမှမဟုတ် "Role default") လို့ label တပ်ပါတယ်။

<a id="system-prompt-customization"></a>

## System Prompt Customization

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--system-prompt` | Default prompt တစ်ခုလုံးကို အစားထိုးပါတယ် | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | Default prompt ကို အစားထိုးပြီး file ကနေ prompt ကို load လုပ်ပါတယ် | `claude -p --system-prompt-file ./prompt.txt "query"` |
| `--append-system-prompt` | Default prompt နောက်မှာ ထပ်ဖြည့်ပါတယ် | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-subagent-system-prompt` | Subagent တိုင်းရဲ့ system prompt နောက်မှာ text ထပ်ဖြည့်ပါတယ် (non-interactive) | `claude -p --append-subagent-system-prompt "Cite sources" "query"` |
| `--append-subagent-system-prompt-file` | (v2.1.261) Command line မှာ ပေးဖို့ ရှည်လွန်းတဲ့ prompt တွေအတွက် ထပ်ဖြည့်မယ့် text ကို file ကနေ load လုပ်ပါတယ်။ Non-interactive မှာပဲ ဖြစ်ပြီး `--append-subagent-system-prompt` နဲ့ **တွဲသုံးလို့ မရပါ** | `claude -p --append-subagent-system-prompt-file ./subagent-rules.txt "query"` |

<a id="system-prompt-examples"></a>

### System Prompt နမူနာတွေ

```bash
# Custom persona အပြည့်အစုံ
claude --system-prompt "You are a senior security engineer. Focus on vulnerabilities."

# သတ်မှတ်ထားတဲ့ instruction တွေ ထပ်ဖြည့်ပါ
claude --append-system-prompt "Always include unit tests with code examples"

# ရှုပ်ထွေးတဲ့ prompt ကို file ကနေ load လုပ်ပါ
claude -p --system-prompt-file ./prompts/code-reviewer.txt "review main.py"
```

<a id="system-prompt-flags-comparison"></a>

### System Prompt Flag တွေ နှိုင်းယှဉ်ချက်

| Flag | Behavior | Interactive | Print |
|------|----------|-------------|-------|
| `--system-prompt` | Default system prompt တစ်ခုလုံးကို အစားထိုးပါတယ် | ✅ | ✅ |
| `--system-prompt-file` | File ထဲက prompt နဲ့ အစားထိုးပါတယ် | ✅ | ✅ |
| `--append-system-prompt` | Default system prompt နောက်မှာ ထပ်ဖြည့်ပါတယ် | ✅ | ✅ |

**System prompt flag အားလုံးက interactive နဲ့ print mode နှစ်ခုလုံးမှာ အလုပ်လုပ်ပါတယ် (file ပုံစံတွေက v2.1.69 ကစပြီး)။ `--system-prompt` နဲ့ `--system-prompt-file` က default prompt ကို အစားထိုးပြီး append flag တွေက ထပ်ဖြည့်ပါတယ်။**

<a id="tool--permission-management"></a>

## Tool နဲ့ Permission Management

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--tools` | ရနိုင်တဲ့ built-in tool တွေကို ကန့်သတ်ပါတယ် | `claude -p --tools "Bash,Edit,Read" "query"` |
| `--allowedTools` | Prompt မမေးဘဲ execute လုပ်မယ့် tool တွေ | `"Bash(git log:*)" "Read"` |
| `--disallowedTools` | Context ကနေ ဖယ်ရှားထားတဲ့ tool တွေ | `"Bash(rm:*)" "Edit"` |
| `--dangerously-skip-permissions` | Permission prompt အားလုံးကို ကျော်ပါတယ် | `claude --dangerously-skip-permissions` |
| `--permission-mode` | သတ်မှတ်ထားတဲ့ permission mode နဲ့ စပါတယ် | `claude --permission-mode auto` |
| `--permission-prompt-tool` | Print mode မှာ permission prompt တွေကို ဖြေပေးတဲ့ MCP tool။ Run က load လုပ်တဲ့ server ကနေ သူ့ရဲ့ `mcp__<server>__<tool>` နာမည်အပြည့်ကို ပေးပါ | `claude -p --mcp-config ./mcp.json --permission-prompt-tool mcp__permissions__approve "query"` |
| `--permission-prompts` | (v2.1.259) Print mode မှာ permission prompt တွေကို ဘယ်သူ ဖြေမလဲ။ Default `host` က Agent SDK host ဒါမှမဟုတ် `--permission-prompt-tool` tool ဆီ ပို့ပါတယ်။ ဘယ်သူမှ မဖြေနိုင်တဲ့အခါ `none` ကို ပေးရင် Claude Code က ငြင်းပါတယ် | `claude -p --permission-prompts none "query"` |

> **v2.1.111 update**: `--enable-auto-mode` ကို ဖယ်ရှားခဲ့ပါတယ်။ Auto mode က အခု default အနေနဲ့ `Shift+Tab` cycle ထဲမှာ ရှိပါတယ် — တိုက်ရိုက် စဖို့ `--permission-mode auto` ကို သုံးပါ။

> **Glob / Grep footnote (v2.1.113+)**: Native macOS/Linux build တွေမှာ `Glob` နဲ့ `Grep` ကို သီးခြား first-class tool တွေအဖြစ် မဟုတ်ဘဲ Bash tool ကနေ ခေါ်တဲ့ embedded `bfs` နဲ့ `ugrep` binary တွေအဖြစ် ပေးပါတယ်။ Windows နဲ့ npm-bundled (JS) install တွေကတော့ standalone tool တွေအဖြစ် ပြဆဲပါ။ Subagent `allowedTools` / `disallowedTools` list တွေအတွက် backend အစားထိုးမှုက ပွင့်လင်းပါတယ် — platform တိုင်းမှာ configuration ထဲ `Glob` / `Grep` ကို ဆက်ညွှန်းနိုင်ပါတယ်။

> **PowerShell auto-approve (v2.1.119)**: PowerShell tool command တွေကို Bash command တွေလိုပဲ permission mode မှာ auto-approve လုပ်နိုင်ပါတယ်။ PowerShell permission တွေကို scope လုပ်ဖို့ `Bash(...)` rule တွေအတွက် သုံးနေကျ matcher syntax တူတူကို သုံးပါ — ဥပမာ `PowerShell(Get-ChildItem:*)`။

> **Resume မှာ `--permission-mode` ကို လိုက်နာခြင်း (v2.1.132+)**: `claude -p --continue --permission-mode plan` (နဲ့ `--resume`) က အခု flag ကို လိုက်နာပါတယ်။ အရင် version တွေက session ကို resume လုပ်တဲ့အခါ `--permission-mode` ကို တိတ်တဆိတ် ပစ်ချခဲ့လို့ flag ကို ပြန်မပေးဘဲ resume လုပ်တဲ့ plan-mode session က တိတ်တဆိတ် အဆင့်လျှော့ခံရခဲ့ပါတယ် — အဲဒါကို ပြင်ပြီးပါပြီ။

> **Permission hardening (v2.1.214)**: Daemon-redirect flag တွေ (ဥပမာ `--url`၊ `--connection`၊ `--identity`) သုံးတဲ့ Docker/Podman command တွေက အခု အလိုအလျောက် မ run တော့ဘဲ permission prompt လိုပါတယ်။ `-m`/`--magic-file` ဒါမှမဟုတ် `-f`/`--files-from` သုံးတဲ့ `file` command တွေကလည်း အခု permission လိုပါတယ်။ Character 10,000 ကျော်တဲ့ Bash command တွေက allow rule တွေ ဘယ်လိုပဲရှိရှိ permission ကို အမြဲမေးပါတယ်။

> **Permission hardening (v2.1.319–v2.1.321)**: Bash tool က lookup/display set အပြင်ဘက်က flag တွေနဲ့ `which` ကို မ run ခင် အခု မေးပါတယ်။ ရိုးရိုး `timeout DURATION` နဲ့ ထုပ်ထားတဲ့ read-only command တွေ (`timeout 30 rg foo` လိုမျိုး) က prompt မမေးတော့ပါဘူး။ ပိုကျယ်တဲ့ deny rule က command ကို cover လုပ်ရင် session ရဲ့ တိကျတဲ့ Bash ဒါမှမဟုတ် PowerShell ask rule ကို မမေးဘဲ ငြင်းပါတယ် (v2.1.319)။ `/bin/cp` လို path နဲ့ ရေးထားတဲ့ `cp` နဲ့ `mv` က `cp` နဲ့ `mv` နဲ့ တူတဲ့ path စစ်ဆေးမှုတွေကို ခံရပြီး directory ထဲ `cp` ဒါမှမဟုတ် `mv` လုပ်လို့ ရေးတဲ့ file အပေါ် deny rule တွေနဲ့ protected-file prompt တွေ အခု သက်ရောက်ပါတယ် (v2.1.321)။

> **Permission hardening (v2.1.323)**: Claude Code က `Bash(PORT=* npm run dev)` လို variable ရဲ့ value ထဲမှာ `*` ပါတဲ့ Bash allow rule အကြောင်း start-up မှာ သတိပေးပါတယ်။ `Bash(ls*)` လို wildcard တွဲထားတဲ့ allow rule တွေက တချို့ကိစ္စတွေမှာ permission prompt ကို ကျော်သွားတာကို ပြင်ပါတယ်။ `Bash(NODE_ENV*)` လို variable ကို နာမည်တပ်တဲ့ rule က အခု မေးပါတယ်။ Bash deny နဲ့ ask rule တွေက `sudo`၊ `env` နဲ့ အလားတူ wrapper တွေကနေ run တဲ့ command တချို့ကို မလွတ်တော့ပါဘူး၊ ပြီးတော့ Write နဲ့ Edit tool တွေက `Read` deny rule က cover လုပ်တဲ့ path ကို ရေးနိုင်ခဲ့တဲ့ ကိစ္စကို ပြင်ပြီးပါပြီ။ `plansDirectory` set လုပ်ထားရင် project အတွင်း ရှိနေကြောင်း ပြလို့မရတဲ့ plan-file write ကို ငြင်းပါတယ်။ Bash prompt တွေက `.git` ဒါမှမဟုတ် `.claude` လို sensitive path တွေကို ရေးတဲ့ command တွေအတွက် "don't ask again" ကို မကမ်းလှမ်းတော့ပါဘူး၊ အဲဒီမှာ သိမ်းထားတဲ့ rule က နောက် prompt ကို မရပ်ခဲ့လို့ပါ။ Secret ပါပုံရတဲ့ allow rule ဒါမှမဟုတ် git track လုပ်တဲ့ `settings.local.json` ထဲ သိမ်းမယ့် allow rule ပေါ်က "don't ask again" က session အတွက်ပဲ တည်ပြီး မသိမ်းပါဘူး။

> **Permission hardening (v2.1.325)**: Project ရဲ့ repository ဒါမှမဟုတ် သင် ယုံကြည်ထားတဲ့ repository မဟုတ်တဲ့ repository ထဲမှာ read-only git command တွေက အခု အရင်မေးပါတယ်။ အဲဒီမှာ prompt မပါဘဲ run ဖို့ `additionalDirectories` setting နဲ့ မဟုတ်ဘဲ `--add-dir` နဲ့ အဲဒီ repository ကို နာမည်တပ်ပါ။ `Read(./.env)` လို relative deny နဲ့ ask rule တွေက `cd` ပြီးနောက်မှာလည်း project ကို ဆက် cover လုပ်ပြီး ထပ်ထည့်ထားတဲ့ directory တွေမှာလည်း အခု သက်ရောက်ပါတယ်။ မမေးဘဲ run နိုင်ခဲ့တဲ့ compound Bash command တချို့က အခု မေးပါတယ်၊ Bash allow rule က နာမည်တပ်ထားတာနဲ့ မတူတဲ့ program ကို run လို့ မရတော့ပါဘူး၊ ပြီးတော့ Bash command တချို့အပေါ် မသက်ရောက်ခဲ့တဲ့ deny နဲ့ ask rule တချို့က အခု သက်ရောက်ပါတယ်။ `plansDirectory` set လုပ်ထားရင် folder က လက်မခံနိုင်တဲ့ approve လုပ်ထားတဲ့ plan edit ကို default plans folder ထဲ သိမ်းပြီး ဘယ်မှာနဲ့ ဘာကြောင့်လဲ warning က ပြောပါတယ်။ ဒါတွေက changelog ကနေ လာတာဖြစ်ပြီး permissions docs မှာ git နဲ့ added-directory ပြောင်းလဲမှုတွေကို မဖော်ပြရသေးပါဘူး။

<a id="permission-examples"></a>

### Permission နမူနာတွေ

```bash
# Code review အတွက် read-only mode
claude --permission-mode plan "review this codebase"

# ဘေးကင်းတဲ့ tool တွေကိုပဲ ကန့်သတ်ပါ
claude --tools "Read,Grep,Glob" -p "find all TODO comments"

# သတ်မှတ်ထားတဲ့ git command တွေကို prompt မမေးဘဲ ခွင့်ပြုပါ
claude --allowedTools "Bash(git status:*)" "Bash(git log:*)"

# အန္တရာယ်ရှိတဲ့ operation တွေကို block လုပ်ပါ
claude --disallowedTools "Bash(rm -rf:*)" "Bash(git push --force:*)"
```

> **Parameter matching `Tool(param:value)` (v2.1.178)**: Permission rule တွေက `Tool` (အသုံးပြုမှုတိုင်း) ဒါမှမဟုတ် `Tool(specifier)` ပုံစံကို လိုက်နာပါတယ်။ v2.1.178 အရ specifier က command ဒါမှမဟုတ် path pattern တွေတင်မကဘဲ tool ရဲ့ input **parameter** တွေနဲ့လည်း ကိုက်ညီနိုင်ပါတယ် — wildcard support ပါတဲ့ `Tool(param:value)` ပုံစံကို သုံးပါတယ်။ ဒါက `Bash(...)` command prefix တွေ (ဥပမာ `Bash(npm run test *)`) နဲ့ `Read(...)` path glob တွေ (ဥပမာ `Read(./.env.*)`) အတွက် သုံးနေကျ matching ကို ယေဘုယျဖြစ်အောင် လုပ်လို့ တခြား tool တွေကို သူတို့ရဲ့ argument တွေနဲ့ scope လုပ်နိုင်ပါတယ်။ Tool အလိုက် parameter နာမည်တွေ ကွာလို့ rule မရေးခင် လက်ရှိ tool အလိုက် နမူနာ string တွေအတွက် [permissions reference](https://code.claude.com/docs/en/settings) ကို စစ်ပါ။

<a id="output--format"></a>

## Output နဲ့ Format

| Flag | ဖော်ပြချက် | Option တွေ | နမူနာ |
|------|-------------|---------|---------|
| `--output-format` | Output format ကို သတ်မှတ်ပါတယ် (print mode) | `text`၊ `json`၊ `stream-json` | `claude -p --output-format json "query"` |
| `--input-format` | Input format ကို သတ်မှတ်ပါတယ် (print mode) | `text`၊ `stream-json` | `claude -p --input-format stream-json` |
| `--verbose` | Verbose logging ကို ဖွင့်ပါတယ် | | `claude --verbose` |
| `--include-partial-messages` | Streaming event တွေ ထည့်ပါတယ် | `stream-json` လိုပါတယ် | `claude -p --output-format stream-json --include-partial-messages "query"` |
| `--forward-subagent-text` | Subagent text output ကို stream ထဲ forward လုပ်ပါတယ်။ v2.1.219 အရ depth 2 ဒါမှမဟုတ် ပိုနက်တဲ့နေရာမှာ spawn လုပ်ထားတဲ့ subagent တွေကိုလည်း သူတို့ကို spawn လုပ်ခဲ့တဲ့ `Agent` `tool_use` id နဲ့ key လုပ်ပြီး forward လုပ်ပါတယ် (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` နဲ့ default ဖွင့်ထားတဲ့ nesting ကို ဒီလို ကြည့်ပါတယ်) | `stream-json` လိုပါတယ် | `claude -p --output-format stream-json --forward-subagent-text "query"` |
| `--json-schema` | Schema နဲ့ ကိုက်ညီတဲ့ validate လုပ်ထားတဲ့ JSON ကို ရယူပါတယ် | | `claude -p --json-schema '{"type":"object"}' "query"` |
| `--max-budget-usd` | Print mode အတွက် အများဆုံး သုံးစွဲငွေ။ v2.1.217 ကစပြီး ကန့်သတ်ချက်ကို ရောက်ရင် run နေတဲ့ background subagent တွေကိုပါ ရပ်ပြီး spawn အသစ်တွေကို ငြင်းပါတယ် (အရင်က background agent တွေက ကန့်သတ်ချက်ကျော်ပြီး ဆက် run ခဲ့ပါတယ်) | | `claude -p --max-budget-usd 5.00 "query"` |

<a id="output-format-examples"></a>

### Output Format နမူနာတွေ

```bash
# Plain text (default)
claude -p "explain this code"

# Program နဲ့ သုံးဖို့ JSON
claude -p --output-format json "list all functions in main.py"

# Real-time processing အတွက် streaming JSON
claude -p --output-format stream-json "generate a long report"

# Schema validation နဲ့ structured output
claude -p --json-schema '{"type":"object","properties":{"bugs":{"type":"array"}}}' \
  "find bugs in this code and return as JSON"
```

<a id="workspace--directory"></a>

## Workspace နဲ့ Directory

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--add-dir` | ထပ်ဆောင်း working directory တွေ ထည့်ပါတယ် | `claude --add-dir ../apps ../lib` |
| `--setting-sources` | Comma ခြားထားတဲ့ setting source တွေ | `claude --setting-sources user,project` |

> **`/config` persistence (v2.1.119)**: `/config` command နဲ့ interactive အနေနဲ့ လုပ်တဲ့ ပြောင်းလဲမှုတွေကို အခု `~/.claude/settings.json` ထဲ ရေးပြီး ပုံမှန် precedence chain (policy → local → project → user) ထဲ ပါဝင်ပါတယ်။ v2.1.119 မတိုင်ခင်က `/config` ပြောင်းလဲမှု တချို့က session အတွက်ပဲ ဖြစ်ခဲ့ပါတယ်။ Precedence အစဉ်အပြည့်အစုံအတွက် [Memory & Settings](../02-memory/README.md) ကို ကြည့်ပါ။
| `--settings` | File ဒါမှမဟုတ် JSON ကနေ settings ကို load လုပ်ပါတယ်။ File က 2 MiB ထက် မကြီးရပါ (v2.1.214) | `claude --settings ./settings.json` |
| `--plugin-dir` | Directory ကနေ plugin တွေကို load လုပ်ပါတယ် (ထပ်ခါထပ်ခါ ပေးနိုင်)။ v2.1.265 ကစပြီး **plugin folder** ကိုလည်း လက်ခံပါတယ် — manifest ပါတဲ့ child folder တိုင်း load ဖြစ်ပြီး session run နေတုန်း ထည့်ဒါမှမဟုတ် ဖယ်တဲ့ child တွေကိုလည်း သိပါတယ် | `claude --plugin-dir ./my-plugin` |

<a id="multi-directory-example"></a>

### Directory အများအပြား နမူနာ

```bash
# Project directory အများအပြားကို ဖြတ်ပြီး အလုပ်လုပ်ပါ
claude --add-dir ../frontend ../backend ../shared "find all API endpoints"

# Custom settings ကို load လုပ်ပါ
claude --settings '{"model":"opus","verbose":true}' "complex task"
```

<a id="mcp-configuration"></a>

## MCP Configuration

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--mcp-config` | JSON ကနေ MCP server တွေကို load လုပ်ပါတယ် | `claude --mcp-config ./mcp.json` |
| `--strict-mcp-config` | သတ်မှတ်ထားတဲ့ MCP config ကိုပဲ သုံးပါတယ် | `claude --strict-mcp-config --mcp-config ./mcp.json` |
| `--channels` | MCP channel plugin တွေကို subscribe လုပ်ပါတယ်။ Entry တွေကို `plugin:<name>@<marketplace>` လို့ tag တပ်ရပါမယ်၊ နာမည်ချည်းသက်သက်ကို ငြင်းပါတယ် | `claude --channels plugin:discord@my-marketplace` |

<a id="mcp-examples"></a>

### MCP နမူနာတွေ

```bash
# GitHub MCP server ကို load လုပ်ပါ
claude --mcp-config ./github-mcp.json "list open PRs"

# Strict mode - သတ်မှတ်ထားတဲ့ server တွေပဲ
claude --strict-mcp-config --mcp-config ./production-mcp.json "deploy to staging"
```

<a id="session-management"></a>

## Session Management

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--session-id` | သတ်မှတ်ထားတဲ့ session ID (UUID) ကို သုံးပါတယ် | `claude --session-id "550e8400-..."` |
| `--fork-session` | Resume လုပ်တဲ့အခါ session အသစ် ဖန်တီးပါတယ် | `claude --resume abc123 --fork-session` |

<a id="session-examples"></a>

### Session နမူနာတွေ

```bash
# နောက်ဆုံး conversation ကို ဆက်လုပ်ပါ
claude -c

# နာမည်ပေးထားတဲ့ session ကို ပြန်စပါ
claude -r "feature-auth" "continue implementing login"

# စမ်းသပ်ဖို့ session ကို fork လုပ်ပါ
claude --resume feature-auth --fork-session "try alternative approach"

# သတ်မှတ်ထားတဲ့ session ID ကို သုံးပါ
claude --session-id "550e8400-e29b-41d4-a716-446655440000" "continue"
```

> **v2.1.299**: Exit မှာ print လုပ်တဲ့ resume command က session ကို ID နဲ့ ညွှန်းပါတယ်။ v2.1.317 ကစပြီး launch လုပ်ခဲ့တဲ့ flag တွေ (ဥပမာ `--chrome --debug`) ကိုလည်း `--resume` ရှေ့မှာ ထပ်ပြပါတယ်။

<a id="session-fork"></a>

### Session Fork

စမ်းသပ်ဖို့ ရှိပြီးသား session ကနေ branch တစ်ခု ဖန်တီးပါ:

```bash
# တခြားနည်းလမ်း စမ်းဖို့ session ကို fork လုပ်ပါ
claude --resume abc123 --fork-session "try alternative implementation"

# Custom message နဲ့ fork လုပ်ပါ
claude -r "feature-auth" --fork-session "test with different architecture"
```

**အသုံးပြုပုံ ဥပမာတွေ:**
- မူရင်း session ကို မဆုံးရှုံးဘဲ တခြား implementation တွေ စမ်းကြည့်ခြင်း
- နည်းလမ်းအမျိုးမျိုးကို အပြိုင် စမ်းသပ်ခြင်း
- အောင်မြင်တဲ့ အလုပ်ကနေ ကွဲပြားမှုတွေအတွက် branch တွေ ဖန်တီးခြင်း
- Main session ကို မထိခိုက်ဘဲ breaking change တွေကို test လုပ်ခြင်း

မူရင်း session က မပြောင်းဘဲ ရှိနေပြီး fork က သီးခြား session အသစ်တစ်ခု ဖြစ်လာပါတယ်။

<a id="project-state-cleanup-v21126"></a>

### Project State ရှင်းလင်းခြင်း (v2.1.126+)

`claude purge` က project တစ်ခုအတွက် local Claude Code state အားလုံး — transcript၊ task list၊ debug log၊ file-edit history၊ prompt history line တွေနဲ့ project ရဲ့ `~/.claude.json` entry — ကို ဖျက်ပါတယ်။ v2.1.288 မတိုင်ခင်က `claude project purge` လို့ ခေါ်ခဲ့ပြီး အဲဒီနာမည်က အလုပ်လုပ်ဆဲဖြစ်ကာ notice ပြပါတယ်။ ဖျက်မယ့်ဟာကို preview ကြည့်ဖို့ `--dry-run` ကို အရင်သုံးပါ။ `--all` က စက်ပေါ်က project တိုင်းကို ဖြတ်သွားပါတယ်။

```bash
# ဘာတွေ ဖျက်မလဲ preview ကြည့်ပါ (ဘေးကင်း)
claude purge ~/work/repo --dry-run

# သတ်မှတ်ထားတဲ့ project အတွက် state ကို prompt မမေးဘဲ ဖျက်ပါ
claude purge ~/work/repo --yes

# Project တိုင်းကို interactive အနေနဲ့ ဖြတ်သွားပါ
claude purge --all --interactive
```

<a id="advanced-features"></a>

## Advanced Feature တွေ

| Flag | ဖော်ပြချက် | နမူနာ |
|------|-------------|---------|
| `--chrome` | Chrome browser integration ကို ဖွင့်ပါတယ် | `claude --chrome` |
| `--no-chrome` | Chrome browser integration ကို ပိတ်ပါတယ် | `claude --no-chrome` |
| `--ide` | IDE ရနိုင်ရင် အလိုအလျောက် ချိတ်ဆက်ပါတယ် | `claude --ide` |
| `--max-turns` | Agentic turn တွေကို ကန့်သတ်ပါတယ် (non-interactive) | `claude -p --max-turns 3 "query"` |
| `--debug` | Filtering နဲ့ debug mode ကို ဖွင့်ပါတယ် (filter က `=` ပုံစံမှာပဲ သက်ရောက်ပါတယ်) | `claude --debug=api,mcp` |
| `--enable-lsp-logging` | Verbose LSP logging ကို ဖွင့်ပါတယ် | `claude --enable-lsp-logging` |
| `--betas` | API request တွေအတွက် beta header တွေ | `claude --betas interleaved-thinking` |
| `--plugin-dir` | Directory ကနေ plugin တွေကို load လုပ်ပါတယ် (ထပ်ခါထပ်ခါ ပေးနိုင်)။ v2.1.265 ကစပြီး **plugin folder** ကိုလည်း လက်ခံပါတယ် — manifest ပါတဲ့ child folder တိုင်း load ဖြစ်ပြီး session run နေတုန်း ထည့်ဒါမှမဟုတ် ဖယ်တဲ့ child တွေကိုလည်း သိပါတယ် | `claude --plugin-dir ./my-plugin` |
| `--effort` | Thinking effort level ကို သတ်မှတ်ပါတယ် | `claude --effort high` |
| `--bare` | Minimal mode (hook၊ skill၊ plugin၊ MCP၊ auto memory၊ CLAUDE.md တွေကို ကျော်ပါတယ်) | `claude --bare` |
| `--channels` | MCP channel plugin တွေကို subscribe လုပ်ပါတယ် (`plugin:<name>@<marketplace>` လို့ tag တပ်ထား) | `claude --channels plugin:discord@my-marketplace` |
| `--tmux` | Worktree အတွက် tmux session ဖန်တီးပါတယ် (`--worktree` လိုပါတယ်) | `claude --worktree feature-x --tmux` |
| `--fork-session` | Resume လုပ်တဲ့အခါ session ID အသစ် ဖန်တီးပါတယ် | `claude --resume abc --fork-session` |
| `--max-budget-usd` | အများဆုံး သုံးစွဲငွေ (print mode)၊ ရောက်ရင် background subagent တွေကိုပါ ရပ်ပါတယ် (v2.1.217) | `claude -p --max-budget-usd 5.00 "query"` |
| `--json-schema` | Validate လုပ်ထားတဲ့ JSON output | `claude -p --json-schema '{"type":"object"}' "q"` |
| `--ax-screen-reader` | Screen reader တွေအတွက် plain-text rendering mode (v2.1.208) | `claude --ax-screen-reader` |

<a id="platform--theme-notes-v21111"></a>

### Platform နဲ့ Theme မှတ်ချက်တွေ (v2.1.111)

- **Windows ပေါ်က PowerShell tool**: သီးသန့် PowerShell tool ကို Windows မှာ ဖြန့်ချိနေပြီး environment variable နဲ့ ထိန်းချုပ်နိုင်ပါတယ်။
- **Auto (match terminal) theme**: "Auto (match terminal)" theme အသစ်က Claude Code ရဲ့ light/dark အသွင်ကို terminal နဲ့ ကိုက်ညီအောင် sync လုပ်ပါတယ်။
- **ပိုတိတ်ဆိတ်တဲ့ permission prompt တွေ**: `ls *.ts` လို glob pattern ပါတဲ့ read-only Bash command တွေနဲ့ `cd <project-dir> &&` နဲ့ စတဲ့ command တွေက permission prompt ကို trigger မလုပ်တော့ပါဘူး။

<a id="advanced-examples"></a>

### Advanced နမူနာတွေ

```bash
# ကိုယ်တိုင်လုပ်ဆောင်တဲ့ action တွေကို ကန့်သတ်ပါ
claude -p --max-turns 5 "refactor this module"

# API call တွေကို debug လုပ်ပါ
claude --debug=api "test query"

# IDE integration ကို ဖွင့်ပါ
claude --ide "help me with this file"
```

<a id="agents-configuration"></a>

## Agents Configuration

`--agents` flag က session တစ်ခုအတွက် custom subagent တွေကို သတ်မှတ်တဲ့ JSON object တစ်ခုကို လက်ခံပါတယ်။

**v2.1.243** အရ `--agents` က မမှန်ကန်တဲ့ JSON ဒါမှမဟုတ် မမှန်ကန်တဲ့ agent definition ကို တိတ်တဆိတ် လျစ်လျူမရှုတော့ပါဘူး — `--mcp-config` ရဲ့ behavior အတိုင်း ရှင်းလင်းတဲ့ error နဲ့ exit လုပ်ပါတယ်။

<a id="agents-json-format"></a>

### Agents JSON Format

```json
{
  "agent-name": {
    "description": "Required: when to invoke this agent",
    "prompt": "Required: system prompt for the agent",
    "tools": ["Optional", "array", "of", "tools"],
    "model": "optional: sonnet|opus|haiku"
  }
}
```

**မဖြစ်မနေ လိုအပ်တဲ့ Field တွေ:**
- `description` - ဒီ agent ကို ဘယ်အချိန် သုံးမလဲဆိုတာ သဘာဝဘာသာစကားနဲ့ ဖော်ပြချက်
- `prompt` - Agent ရဲ့ role နဲ့ behavior ကို သတ်မှတ်တဲ့ system prompt

**ရွေးချယ်နိုင်တဲ့ Field တွေ:**
- `tools` - ရနိုင်တဲ့ tool တွေရဲ့ array (ချန်ထားရင် အားလုံးကို အမွေဆက်ခံပါတယ်)
  - Format: `["Read", "Grep", "Glob", "Bash"]`
- `model` - သုံးမယ့် model: `sonnet`၊ `opus` ဒါမှမဟုတ် `haiku`

<a id="complete-agents-example"></a>

### Agents နမူနာ အပြည့်အစုံ

```json
{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  },
  "debugger": {
    "description": "Debugging specialist for errors and test failures.",
    "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes.",
    "tools": ["Read", "Edit", "Bash", "Grep"],
    "model": "opus"
  },
  "documenter": {
    "description": "Documentation specialist for generating guides.",
    "prompt": "You are a technical writer. Create clear, comprehensive documentation.",
    "tools": ["Read", "Write"],
    "model": "haiku"
  }
}
```

<a id="agents-command-examples"></a>

### Agents Command နမူနာတွေ

```bash
# Custom agent တွေကို inline သတ်မှတ်ပါ
claude --agents '{
  "security-auditor": {
    "description": "Security specialist for vulnerability analysis",
    "prompt": "You are a security expert. Find vulnerabilities and suggest fixes.",
    "tools": ["Read", "Grep", "Glob"],
    "model": "opus"
  }
}' "audit this codebase for security issues"

# File ကနေ agent တွေကို load လုပ်ပါ
claude --agents "$(cat ~/.claude/agents.json)" "review the auth module"

# တခြား flag တွေနဲ့ ပေါင်းသုံးပါ
claude -p --agents "$(cat agents.json)" --model sonnet "analyze performance"
```

<a id="agent-priority"></a>

### Agent Priority

Agent definition အများအပြား ရှိရင် ဒီ priority အစဉ်အတိုင်း load လုပ်ပါတယ်:
1. **CLI က သတ်မှတ်ထားတာ** (`--agents` flag) - Session အလိုက်
2. **Project အဆင့်** (`.claude/agents/`) - လက်ရှိ project
3. **User အဆင့်** (`~/.claude/agents/`) - Project အားလုံး

CLI က သတ်မှတ်ထားတဲ့ agent တွေက session အတွက် project နဲ့ user agent နှစ်ခုလုံးကို override လုပ်ပါတယ်။ နာမည်တူရင် project အဆင့် agent တွေက user အဆင့် agent တွေကို override လုပ်ပါတယ်။ Plugin အဆင့် agent တွေ အပါအဝင် priority ဇယားအပြည့်အစုံအတွက် [Lesson 04 — Subagents](../04-subagents/README.md#file-locations) ကို ကြည့်ပါ။

<a id="agent-view-claude-agents-v21139"></a>

### Agent View (`claude agents`၊ v2.1.139+)

> **Research Preview** — feature က နေ့စဉ်သုံးဖို့ တည်ငြိမ်လောက်ပေမဲ့ ပြောင်းလဲနိုင်ပါတယ်။

`claude agents` က **Agent View** ကို ဖွင့်ပါတယ် — စက်ပေါ်က Claude Code session တိုင်းကို လက်ရှိ status (`running`၊ `blocked on you`၊ `done`) နဲ့ ပြတဲ့ list တစ်ခုတည်း ဖြစ်ပါတယ်။ Background agent၊ scheduled task ဒါမှမဟုတ် `--bg` နဲ့ launch လုပ်ထားတဲ့ session တွေ run တဲ့အခါ terminal tab အများအပြားကြား ကူးပြောင်းနေရတာကို အစားထိုးပါတယ်။

```bash
# Agent View ကို ဖွင့်ပါ
claude agents
```

View ကနေ (ဒါမှမဟုတ် `claude --bg <prompt>` နဲ့) session တစ်ခုကို dispatch လုပ်တဲ့အခါ `claude` ကိုယ်တိုင်ဆီ ပေးမယ့် configuration flag တွေ တူတူကို ပေးနိုင်ပါတယ်။ Agent View dispatch လမ်းကြောင်းအတွက် မိတ်ဆက်ခဲ့တဲ့ flag တွေ:

| Flag | စတင်ချိန် | ဖော်ပြချက် |
|------|-------|-------------|
| `--cwd <path>` | v2.1.141 | Session list (ဒါမှမဟုတ် session အသစ်) ကို သတ်မှတ်ထားတဲ့ working directory တစ်ခုအတွက် scope လုပ်ပါတယ် |
| `--add-dir <path>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session ရဲ့ workspace ထဲ directory တွေ ထည့်ပါတယ် |
| `--settings <path>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session အတွက် သတ်မှတ်ထားတဲ့ `settings.json` ကို သုံးပါတယ် |
| `--mcp-config <path>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session အတွက် သတ်မှတ်ထားတဲ့ MCP config ကို သုံးပါတယ် |
| `--plugin-dir <path>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session အတွက် သတ်မှတ်ထားတဲ့ plugin directory ကို သုံးပါတယ် |
| `--permission-mode <mode>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session အတွက် permission mode (`plan`၊ `acceptEdits`၊ `auto` စတာတွေ) ကို သတ်မှတ်ပါတယ် |
| `--model <model>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session အတွက် model ကို pin လုပ်ပါတယ် |
| `--effort <level>` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session ရဲ့ စတင် effort level (`low`/`medium`/`high`/`xhigh`/`max`) ကို သတ်မှတ်ပါတယ် — session ထဲမှာ ရွေးတဲ့ level ဒါမှမဟုတ် `CLAUDE_CODE_EFFORT_LEVEL` က ဒါထက် ဦးစားပေးခံရပါတယ် |
| `--dangerously-skip-permissions` | v2.1.142 | Dispatch လုပ်ထားတဲ့ session ကို permission prompt မပါဘဲ run ပါတယ် (sandbox တွေမှာပဲ သုံးပါ) |
| `--agent <name>` | — | Dispatch prompt က (`@name` နဲ့ ဒါမှမဟုတ် ပထမစကားလုံးအဖြစ်) subagent ကို နာမည်မတပ်တဲ့အခါ သုံးမယ့် subagent။ Default က `agent` setting ဖြစ်ပြီး မရှိရင် built-in `claude` agent |
| `--json` | v2.1.145 | Scripting (status bar၊ session picker၊ tmux-resurrect integration) အတွက် agent list ကို machine-readable JSON အဖြစ် print လုပ်ပါတယ် |

v2.1.321 မတိုင်ခင်က `--permission-mode`၊ `--dangerously-skip-permissions`၊ `--model`၊ `--effort` နဲ့ `--agent` ကို `--verbose` လို flag တစ်ခုနဲ့ အတူ `agents` ရှေ့မှာ ရိုက်ရင် လျစ်လျူရှုခဲ့ပါတယ်။

အလုပ်ပြီးသွားပေမဲ့ background shell ကို ဖွင့်ထားခဲ့တဲ့ session တွေက "Working" ကနေ "Completed" ကို ရွှေ့ပါတယ် (v2.1.141 fix)။ ချိတ်ထားတဲ့ agent session တစ်ခုအတွင်းမှာ `Shift+Tab` က auto mode အပါအဝင် permission mode တွေကို လှည့်ပြောင်းပါတယ် (v2.1.143)။

**GitLab merge request တွေ (v2.1.233)** — Agent View က GitHub PR URL တွေနဲ့ အတူ GitLab MR URL တွေကိုလည်း သိပြီး merge request တွေကို `!N` အဖြစ် ပြပါတယ် (GitHub pull request တွေက `#N` အတိုင်း ရှိနေပါတယ်)။ အဲဒီ release မှာပဲ `--worktree` ကို GitLab MR URL လက်ခံအောင် လုပ်ခဲ့ပါတယ်။

**Session တစ်ခုကို pin လုပ်ခြင်း** — pin လုပ်ဖို့ `claude agents` ထဲက session တစ်ခုပေါ်မှာ `Ctrl+T` ကို နှိပ်ပါ (v2.1.147)။ Pin လုပ်ထားတဲ့ background session တွေက idle ဖြစ်တဲ့အခါ ဆက်ရှင်နေပြီး Claude Code update တွေကို apply လုပ်ဖို့ နေရာမှာပဲ restart လုပ်ကာ memory ကျပ်တည်းတဲ့အခါ pin မလုပ်ထားတဲ့ session တွေ ပြီးမှပဲ ဖယ်ရှားခံရပါတယ်။ (ဒီ `Ctrl+T` က Agent View အတွက်ပဲ ဖြစ်ပါတယ်၊ main session မှာ task list view ကို toggle လုပ်ပါတယ်။)

**Session အသစ်တွေအတွက် default တွေ (v2.1.299)** — agent view ထဲမှာ `/effort` နဲ့ `/fast` က session အသစ်တွေ ဘာနဲ့ စမလဲ သတ်မှတ်ပါတယ်။ `/model`၊ `/effort` ဒါမှမဟုတ် `/fast` ချည်းသက်သက်က picker ကို ဖွင့်ပါတယ်။

---

<a id="high-value-use-cases"></a>

## အကျိုးများတဲ့ အသုံးပြုပုံ ဥပမာတွေ

<a id="1-cicd-integration"></a>

### 1. CI/CD Integration

အလိုအလျောက် code review၊ testing နဲ့ documentation အတွက် CI/CD pipeline တွေထဲမှာ Claude Code ကို သုံးပါ။

**GitHub Actions နမူနာ:**

```yaml
name: AI Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p --output-format json \
            --max-turns 5 \
            "Review the changes in this PR for:
            - Security vulnerabilities
            - Performance issues
            - Code quality
            Output as JSON with 'issues' array" > review.json

      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            // Review comment တွေကို process လုပ်ပြီး post လုပ်ပါ
```

**Jenkins Pipeline:**

```groovy
pipeline {
    agent any
    stages {
        stage('AI Review') {
            steps {
                sh '''
                    claude -p --output-format json \
                      --max-turns 3 \
                      "Analyze test coverage and suggest missing tests" \
                      > coverage-analysis.json
                '''
            }
        }
    }
}
```

**Headless `ultrareview` (v2.1.227+ လိုပါတယ်၊ `--trust-workspace` က v2.1.309+ လိုပါတယ်):**

```yaml
# .github/workflows/ultrareview.yml
# ယုံကြည်ရတဲ့ branch ကို check out လုပ်ပါ၊ ဥပမာ `ref: ${{ github.base_ref }}` နဲ့ actions/checkout
# ultrareview က pull request ကို cloud ထဲမှာ ကိုယ်တိုင် clone လုပ်ပါတယ်။
- name: Claude ultrareview
  run: claude ultrareview ${{ github.event.pull_request.number }} --trust-workspace --json --no-post > review.json
```

`claude ultrareview` က review ပြီးရင် တွေ့ရှိချက် ရှိသည်ဖြစ်စေ မရှိသည်ဖြစ်စေ 0 နဲ့၊ launch မလုပ်နိုင်ရင်၊ error ဖြစ်ရင်၊ timeout ဖြစ်ရင် ဒါမှမဟုတ် folder ကို မယုံကြည်ထားရင် 1 နဲ့၊ review ကို launch လုပ်နေတုန်း၊ တွေ့ရှိချက်တွေကို စောင့်နေတုန်း ဒါမှမဟုတ် `--post` comment ကို post လုပ်နေတုန်း Ctrl-C နှိပ်ရင် 130 နဲ့ exit လုပ်ပါတယ်၊ ဒါကြောင့် PR ကို exit code ပေါ်မှာ မဟုတ်ဘဲ `review.json` ထဲက တွေ့ရှိချက်တွေပေါ်မှာ gate လုပ်ပါ။ CI မှာ run က checkout ကို ယုံကြည်လား မမေးနိုင်လို့ v2.1.309 ကစပြီး PR နံပါတ် ဒါမှမဟုတ် base branch နောက်မှာ `--trust-workspace` (value မယူပါ) ကို ပေးတာ ဒါမှမဟုတ် job ရဲ့ environment ထဲမှာ `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1` ကို set လုပ်တာ မလုပ်ရင် `Error: Workspace not trusted` နဲ့ 1 exit လုပ်ပါတယ်။ ယုံကြည်ရတဲ့ checkout ပေါ်မှာပဲ တစ်ခုခုကို သုံးပါ။ 45 မိနစ် default ကို override လုပ်ဖို့ `--timeout <minutes>` ကို သုံးပါ (v2.1.260 ကစပြီး)။ `--post` က ပြီးဆုံးတဲ့ တွေ့ရှိချက်တွေကို pull request ဆီ post လုပ်ပါတယ်။ `--no-post` က stdout ထဲမှာပဲ ထားပါတယ်၊ နောက်ပိုင်း CI step တစ်ခုက report ကို ကိုယ်တိုင် format လုပ်တဲ့အခါ ဒါကို လိုချင်ပါတယ်။

<a id="2-script-piping"></a>

### 2. Script Piping

ခွဲခြမ်းစိတ်ဖြာဖို့ file၊ log နဲ့ data တွေကို Claude ကနေ ဖြတ်ပြီး process လုပ်ပါ။

**Log ခွဲခြမ်းစိတ်ဖြာခြင်း:**

```bash
# Error log တွေကို ခွဲခြမ်းစိတ်ဖြာပါ
tail -1000 /var/log/app/error.log | claude -p "summarize these errors and suggest fixes"

# Access log တွေထဲက pattern တွေကို ရှာပါ
cat access.log | claude -p "identify suspicious access patterns"

# Git history ကို ခွဲခြမ်းစိတ်ဖြာပါ
git log --oneline -50 | claude -p "summarize recent development activity"
```

**Code Processing:**

```bash
# သတ်မှတ်ထားတဲ့ file တစ်ခုကို review လုပ်ပါ
cat src/auth.ts | claude -p "review this authentication code for security issues"

# Documentation ထုတ်ပါ
cat src/api/*.ts | claude -p "generate API documentation in markdown"

# TODO တွေကို ရှာပြီး ဦးစားပေးအစဉ် စီပါ
grep -r "TODO" src/ | claude -p "prioritize these TODOs by importance"
```

<a id="3-multi-session-workflows"></a>

### 3. Session အများအပြားပါတဲ့ Workflow တွေ

Conversation thread အများအပြားနဲ့ ရှုပ်ထွေးတဲ့ project တွေကို စီမံပါ။

```bash
# Feature branch session တစ်ခုကို စပါ
claude -r "feature-auth" "let's implement user authentication"

# နောက်မှ session ကို ဆက်လုပ်ပါ
claude -r "feature-auth" "add password reset functionality"

# တခြားနည်းလမ်း စမ်းဖို့ fork လုပ်ပါ
claude --resume feature-auth --fork-session "try OAuth instead"

# Feature session အမျိုးမျိုးကြား ပြောင်းပါ
claude -r "feature-payments" "continue with Stripe integration"
```

<a id="4-custom-agent-configuration"></a>

### 4. Custom Agent Configuration

Team ရဲ့ workflow တွေအတွက် အထူးပြု agent တွေကို သတ်မှတ်ပါ။

```bash
# Agent config ကို file ထဲ သိမ်းပါ
cat > ~/.claude/agents.json << 'EOF'
{
  "reviewer": {
    "description": "Code reviewer for PR reviews",
    "prompt": "Review code for quality, security, and maintainability.",
    "model": "opus"
  },
  "documenter": {
    "description": "Documentation specialist",
    "prompt": "Generate clear, comprehensive documentation.",
    "model": "sonnet"
  },
  "refactorer": {
    "description": "Code refactoring expert",
    "prompt": "Suggest and implement clean code refactoring.",
    "tools": ["Read", "Edit", "Glob"]
  }
}
EOF

# Session ထဲမှာ agent တွေကို သုံးပါ
claude --agents "$(cat ~/.claude/agents.json)" "review the auth module"
```

<a id="5-batch-processing"></a>

### 5. Batch Processing

တသမတ်တည်း setting တွေနဲ့ query အများအပြားကို process လုပ်ပါ။

```bash
# File အများအပြားကို process လုပ်ပါ
for file in src/*.ts; do
  echo "Processing $file..."
  claude -p --model haiku "summarize this file: $(cat $file)" >> summaries.md
done

# Batch code review
find src -name "*.py" -exec sh -c '
  echo "## $1" >> review.md
  cat "$1" | claude -p "brief code review" >> review.md
' _ {} \;

# Module အားလုံးအတွက် test တွေ ထုတ်ပါ
for module in $(ls src/modules/); do
  claude -p "generate unit tests for src/modules/$module" > "tests/$module.test.ts"
done
```

<a id="6-security-conscious-development"></a>

### 6. လုံခြုံရေးကို သတိထားတဲ့ Development

ဘေးကင်းတဲ့ operation အတွက် permission control တွေကို သုံးပါ။

```bash
# Read-only security audit
claude --permission-mode plan \
  --tools "Read,Grep,Glob" \
  "audit this codebase for security vulnerabilities"

# အန္တရာယ်ရှိတဲ့ command တွေကို block လုပ်ပါ
claude --disallowedTools "Bash(rm:*)" "Bash(curl:*)" "Bash(wget:*)" \
  "help me clean up this project"

# ကန့်သတ်ထားတဲ့ automation
claude -p --max-turns 2 \
  --allowedTools "Read" "Glob" \
  "find all hardcoded credentials"
```

<a id="7-json-api-integration"></a>

### 7. JSON API Integration

`jq` parsing နဲ့ Claude ကို သင့် tool တွေအတွက် program လုပ်လို့ရတဲ့ API အဖြစ် သုံးပါ။

```bash
# Structured analysis ကို ရယူပါ
claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array"},"complexity":{"type":"string"}}}' \
  "analyze main.py and return function list with complexity rating"

# Processing အတွက် jq နဲ့ ပေါင်းစပ်ပါ (schema output က .structured_output ထဲ ရောက်ပါတယ်)
claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"endpoints":{"type":"array"}}}' \
  "list all API endpoints" | jq '.structured_output.endpoints[]'

# Script တွေထဲမှာ သုံးပါ
RESULT=$(claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"secure":{"type":"boolean"},"issues":{"type":"array"}},"required":["secure","issues"]}' \
  "is this code secure?" < code.py)
if echo "$RESULT" | jq -e '.structured_output.secure == false' > /dev/null; then
  echo "Security issues found!"
  echo "$RESULT" | jq '.structured_output.issues[]'
fi
```

<a id="jq-parsing-examples"></a>

### jq Parsing နမူနာတွေ

`jq` ကို သုံးပြီး Claude ရဲ့ JSON output ကို parse လုပ်ကာ process လုပ်ပါ။ Response text က `.result` ထဲမှာ ရှိပါတယ်။ `--json-schema` နဲ့ဆိုရင် validate လုပ်ထားတဲ့ object က `.structured_output` ထဲမှာ ရှိပါတယ် (အောက်က `$SCHEMA` က filter တစ်ခုစီ ဖတ်တဲ့ field တွေကို သတ်မှတ်ထားတဲ့ schema ကို ကိုယ်စားပြုပါတယ်):

```bash
# Response text ကို ထုတ်ယူပါ
claude -p --output-format json "analyze this code" | jq -r '.result'

# Array element တွေကို filter လုပ်ပါ
claude -p --output-format json --json-schema "$SCHEMA" "list issues" | jq -r '.structured_output.issues[] | select(.severity=="high")'

# Field အများအပြားကို ထုတ်ယူပါ
claude -p --output-format json --json-schema "$SCHEMA" "describe the project" | jq -r '.structured_output | {name, version, description}'

# CSV ကို ပြောင်းပါ
claude -p --output-format json --json-schema "$SCHEMA" "list functions" | jq -r '.structured_output.functions[] | [.name, .lineCount] | @csv'

# အခြေအနေအလိုက် processing
claude -p --output-format json --json-schema "$SCHEMA" "check security" | jq 'if (.structured_output.vulnerabilities | length) > 0 then "UNSAFE" else "SAFE" end'

# Nested value တွေကို ထုတ်ယူပါ
claude -p --output-format json --json-schema "$SCHEMA" "analyze performance" | jq '.structured_output.metrics.cpu.usage'

# Array တစ်ခုလုံးကို process လုပ်ပါ
claude -p --output-format json --json-schema "$SCHEMA" "find todos" | jq '.structured_output.todos | length'

# Output ကို ပုံပြောင်းပါ
claude -p --output-format json --json-schema "$SCHEMA" "list improvements" | jq '.structured_output.improvements | map({title: .title, priority: .priority})'
```

သိမ်းထားတဲ့ claude.ai sign-in ရှိရင် JSON ရလဒ်တွေမှာ `credential_expires_at` ပါပြီး text output က အဲဒီ sign-in မပြီးခင် 10 ရက်ကစပြီး stderr warning တစ်ကြောင်းကို print လုပ်ပါတယ် (v2.1.318)။

---

<a id="models"></a>

## Model တွေ

Claude Code က capability မတူတဲ့ model အများအပြားကို support လုပ်ပါတယ်:

| Model | ID | Context Window | မှတ်ချက် |
|-------|-----|----------------|-------|
| Opus 5.5 | `claude-opus-5-5` | 1M token | v2.1.280 ကစပြီး Pro၊ Max၊ Ultra၊ Team၊ Enterprise၊ Anthropic API၊ Claude Platform on AWS၊ Amazon Bedrock နဲ့ Google Cloud's Agent Platform မှာ default model နဲ့ default Opus model ဖြစ်ပါတယ် (Pro နဲ့ Team Standard က အရင်က Sonnet 5 ကို default ထားခဲ့ပါတယ်)။ Microsoft Foundry ကတော့ `opus` ကို Opus 4.6 ဆီ၊ `default` ကို Sonnet 4.5 ဆီ resolve လုပ်ဆဲပါ။ Adaptive effort level `low → max`၊ default effort `medium`၊ thinking ကို ပိတ်လို့ မရပါ။ v2.1.280+ လိုပါတယ် |
| Sonnet 5.5 | `claude-sonnet-5-5` | 1M token | v2.1.284 ကစပြီး Anthropic API မှာ default Sonnet model (`sonnet` alias က အဲဒီမှာ ဒါကို resolve လုပ်ပါတယ်)။ Adaptive effort level `low → max`၊ default effort `medium`၊ thinking ကို ပိတ်လို့ မရပါ၊ fast mode မှာ မရနိုင်ပါ။ v2.1.284+ လိုပါတယ် |
| Haiku 5.5 | `claude-haiku-5-5` | 1M token | v2.1.293 ကစပြီး Anthropic API မှာ default Haiku model (`haiku` alias က အဲဒီမှာ ဒါကို resolve လုပ်ပါတယ်၊ Bedrock၊ Vertex၊ Foundry နဲ့ Claude Platform on AWS ကတော့ `haiku` ကို Haiku 4.5 ဆီ resolve လုပ်ဆဲပါ)။ Adaptive effort level `low → max`၊ default effort `medium`၊ thinking ကို ပိတ်လို့ မရပါ။ v2.1.293+ လိုပါတယ် |
| Sonnet 5 | `claude-sonnet-5` | 1M token | v2.1.197 ကနေ v2.1.280 အထိ Pro / Team Standard seat တွေမှာ default ဖြစ်ခဲ့ပြီး v2.1.280 မှာ အဲဒီ plan တွေ Opus 5.5 ကို ပြောင်းခဲ့ပါတယ်။ Native 1M-token context window |
| Opus 5 | `claude-opus-5` | 1M token | v2.1.219 ကနေ v2.1.280 အထိ default Opus model (အခု Opus 5.5)၊ ရွေးလို့ ရဆဲပါ။ Adaptive effort level `low → max`၊ default effort `high` |
| Opus 4.8 | `claude-opus-4-8` | 1M token | အရင် flagship Opus၊ ရွေးလို့ ရဆဲပါ။ Adaptive effort level `low → max`၊ default effort `high` (v2.1.154) |
| Sonnet 4.6 | `claude-sonnet-4-6` | 1M token | Speed နဲ့ capability ချိန်ခွင်လျှာညီ။ Pro/Max subscriber တွေအတွက် default effort ကို v2.1.117 မှာ `medium` ကနေ `high` ကို မြှင့်ခဲ့ပါတယ် |
| Haiku 4.5 | `claude-haiku-4-5` | 200K token | အရင် Haiku၊ Bedrock၊ Vertex၊ Foundry နဲ့ Claude Platform on AWS မှာ `haiku` alias ဖြစ်ဆဲပါ။ Effort level မရှိပါ |
| Fable 5.2 | `claude-fable-5-2` | 1M token | v2.1.321 ကစပြီး လက်ရှိ Fable model။ Claude apps gateway session တွေ (အဲဒီမှာ Fable 5) ကလွဲပြီး `fable` alias က ဒါကို resolve လုပ်ပါတယ်။ Default effort `medium`၊ fast mode ကို support လုပ်ပါတယ်။ v2.1.321+ လိုပါတယ် |
| Fable 5.1 | `claude-fable-5-1` | — | အရင် Fable model (`fable` alias က v2.1.257 ကနေ v2.1.321 အထိ ဒါကို ညွှန်ခဲ့ပါတယ်)။ `/model claude-fable-5-1` နဲ့ ရွေးပါ။ v2.1.257+ လိုပါတယ် |
| Fable 5 | `claude-fable-5` | — | ယေဘုယျ အသုံးပြုမှုအတွက် ဘေးကင်းအောင် လုပ်ထားတဲ့ Mythos-class model (v2.1.170) |

> **မှတ်ချက်**: Sonnet 4.5 က Claude API၊ Claude Platform on AWS၊ Claude Models on Google Cloud (Anthropic managed) နဲ့ Microsoft Foundry မှာ November 30, 2026 မှာ retire ဖြစ်ပါတယ်။ Amazon Bedrock နဲ့ Google Cloud's Agent Platform က ကိုယ်ပိုင်ရက်စွဲတွေ သတ်မှတ်ပါတယ်။ `default` နဲ့ `sonnet` က Sonnet 4.5 ဆီ resolve လုပ်ဆဲဖြစ်တဲ့ Foundry မှာ ပိုအသစ်တဲ့ model ကို တိတိကျကျ သတ်မှတ်ပါ။

<a id="model-selection"></a>

### Model ရွေးချယ်ခြင်း

```bash
# နာမည်တိုတွေကို သုံးပါ
claude --model opus "complex architectural review"
claude --model sonnet "implement this feature"
claude --model haiku -p "format this JSON"

# opusplan alias ကို သုံးပါ (Opus က plan ဆွဲပြီး Sonnet က execute လုပ်ပါတယ်)
claude --model opusplan "design and implement the API"

# Session အတွင်းမှာ fast mode ကို toggle လုပ်ပါ
/fast
```

> **Fable 5.2 နဲ့ `fable` alias (v2.1.321)**: Fable 5.2 (`claude-fable-5-2`) က **v2.1.321** မှာ ပါလာပြီး `fable` က အခု ဒါကို resolve လုပ်ပါတယ်၊ Claude apps gateway session တွေကလွဲပြီးပါ၊ အဲဒီမှာ `fable` က **Fable 5** ကို resolve လုပ်ဆဲပါ (gateway က serve လုပ်ရင် အဲဒီမှာ `/model claude-fable-5-2` ကို run ပါ)။ Fable 5.2 မှာ 1M context window ရှိပြီး Mtok တစ်ခုကို $8/$40 ကုန်ကျကာ cache read က $0.20/Mtok ဖြစ်ပါတယ်။ `best` alias က အခု `opus` နဲ့ model တူတူကို resolve လုပ်ပါတယ်။ v2.1.321 မတိုင်ခင်က Fable ရနိုင်တဲ့နေရာမှာ `fable` resolve လုပ်တဲ့ model ကို သုံးခဲ့ပါတယ်။ Fable 5.1 (`claude-fable-5-1`၊ v2.1.257+) နဲ့ Fable 5 ကို model ID နဲ့ ရွေးလို့ ရဆဲပါ။ Pro၊ Max နဲ့ Ultra plan တွေမှာ user settings ထဲ သိမ်းထားတဲ့ `claude-fable-5-1` model က v2.1.321 ဒါမှမဟုတ် နောက်ပိုင်းကို ပထမဆုံး run တဲ့အခါ `fable` ကို ရွှေ့ပါတယ်။ Team နဲ့ Enterprise plan တွေမှာ ရွှေ့တာက organization ရဲ့ settings ကို စောင့်ပါတယ်။ Console account၊ third-party provider နဲ့ project၊ local ဒါမှမဟုတ် managed settings တွေက `claude-fable-5-1` ကို ထိန်းထားပါတယ်။ ပြန်ပြောင်းဖို့ `/model claude-fable-5-1` ကို run ပါ။ အသစ်ဆုံး Fable model ကို organization က မရနိုင်ရင် `fable` က အရင် Fable model ပေါ်မှာ တစ်ကြိမ် ပြန်ကြိုးစားပါတယ် (v2.1.301)။

> **Fast Mode က Fable 5.2၊ Opus 5.5၊ Opus 5 နဲ့ Opus 4.8 ပေါ်မှာ run ပါတယ် (v2.1.321)**: v2.1.219 အရ `/fast` က **Opus 5 နဲ့ Opus 4.8** မှာ သက်ရောက်ပါတယ် — Opus 4.7 ကို fast mode ကနေ ဖယ်ရှားခဲ့ပါတယ်။ Opus 5 ရဲ့ fast mode ကို Mtok တစ်ခု $10/$50 နဲ့ ကောက်ခံပါတယ်။ Fast mode က v2.1.142 မှာ Opus 4.6 ကနေ Opus 4.7 ကို ပြောင်းခဲ့ပြီးနောက် v2.1.154 မှာ Opus 4.8 ကို ပထမဆုံး ရွှေ့ခဲ့ပါတယ် (output speed ~2.5 ဆအတွက် standard rate ရဲ့ 2 ဆခန့်)။ `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` env var ကို **v2.1.154 မှာ deprecate လုပ်ပြီး 2026-06-01 မှာ ဖယ်ရှားခဲ့ပါတယ်**။ Opus 4.6 မှာ fast mode မရနိုင်တော့ပါဘူး — Opus 5 ဒါမှမဟုတ် Opus 4.8 ကို ရွေးပါ။ **v2.1.280 ကစပြီး fast mode က Opus 5.5 ကို default ထားပါတယ်** (Mtok တစ်ခု $8/$40)။ Opus 5 နဲ့ Opus 4.8 ကို research preview အဖြစ် $10/$50 နဲ့ support လုပ်ဆဲပါ (Opus 5.5 ပေါ်က fast mode က generally available ဖြစ်ပါတယ်)။ **v2.1.321 ကစပြီး fast mode က Fable 5.2 ပေါ်မှာလည်း** Mtok တစ်ခု $16/$80 နဲ့ run ပါတယ်။ Fable 5.2 မှာ Fable 5.2 ကို သုံးနေတုန်း `/fast` နဲ့ ဖွင့်ခဲ့မှပဲ session တွေကို ဖြတ်ပြီး ဖွင့်လျက် ရှိနေပြီး `"fastMode": true` setting တစ်ခုတည်းက အဲဒီမှာ အကျိုးသက်ရောက်မှု မရှိပါဘူး။ **Opus 4.8 ပေါ်က fast mode ကို October 30, 2026 အရ deprecate လုပ်ထားပြီး November 30, 2026 မှာ ဖယ်ရှားပါမယ်** (v2.1.316)။ အဲဒီနောက် Opus 4.8 ပေါ်က fast mode request တွေက standard speed ကို ပြန်မကျဘဲ error ပြန်ပေးလို့ speedup ကို ထိန်းထားဖို့ Opus 5.5 ကို ရွှေ့ပါ။ Fast mode နဲ့ standard speed က prompt cache တွေကို သီးခြားထားပါတယ်: fast mode ကို ပထမဆုံး ပြောင်းတဲ့အခါ conversation ကို cache မပါဘဲ fast-mode နှုန်းနဲ့ ပြန်ဖတ်ပြီး rate limit ပြီးနောက် အလိုအလျောက် fallback အပါအဝင် နောက်ပိုင်း toggle တိုင်းက အဲဒီ speed က cache မလုပ်ရသေးတာကို ပြန်ဖတ်ပါတယ်၊ ဒါကြောင့် session အစမှာ ဖွင့်ပါ။

> **Google Cloud's Agent Platform (Vertex AI၊ v2.1.322) ပေါ်က fast mode**: အဲဒီမှာ fast mode က `global`၊ `us` ဒါမှမဟုတ် `eu` region မှာ Fable 5.2 အတွက်ပဲ အလုပ်လုပ်ပါတယ် (ဥပမာ `export VERTEX_REGION_CLAUDE_FABLE_5_2=global`)။ `/fast` က fast mode ကို default အဖြစ် မသိမ်းဘဲ session ကို Fable 5.2 ကို ပြောင်းပြီး settings ထဲက `"fastMode": true` က အကျိုးသက်ရောက်မှု မရှိပါဘူး။ `-p` run မှာ `--model claude-fable-5-2 --settings '{"fastMode": true}'` ကို ပေးပါ။ Agent Platform က fast mode ကို ငြင်းရင် Claude Code က standard speed ကို ပြန်ကျပါတယ်။

<a id="effort-levels-opus-5--sonnet-5--opus-48--opus-47"></a>

### Effort Level တွေ (Opus 5 / Sonnet 5 / Opus 4.8 / Opus 4.7)

Fable model တွေ၊ Opus 5၊ Sonnet 5၊ Opus 4.8 နဲ့ Opus 4.7 က အပေါ့ဆုံးကနေ အလေးဆုံးအထိ စီထားတဲ့ effort level တွေနဲ့ adaptive reasoning ကို support လုပ်ပါတယ်: `low` (○)၊ `medium` (◐)၊ `high` (●)၊ `xhigh` နဲ့ `max`။ Opus 5.5၊ Sonnet 5.5 နဲ့ Haiku 5.5 ကလည်း level ငါးခုလုံးကို support လုပ်ပါတယ်။ **Default** က Fable 5.2၊ Opus 5.5 (v2.1.280 ကစပြီး default model)၊ Sonnet 5.5 နဲ့ Haiku 5.5 မှာ `medium`၊ Fable 5.1၊ Fable 5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 (v2.1.154 ကစပြီး)၊ Opus 4.6 နဲ့ Sonnet 4.6 မှာ `high`၊ Opus 4.7 မှာ `xhigh` ဖြစ်ပါတယ်။ `xhigh` ကို Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 နဲ့ Opus 4.7 မှာ ရနိုင်ပါတယ်။ `max` က Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7/4.6 နဲ့ Sonnet 4.6 မှာ အလုပ်လုပ်ပါတယ် (session အတွက်ပဲ)။ Haiku 4.5 မှာ effort level မရှိပါဘူး။ Opus 4.6 / Sonnet 4.6 မှာ Pro/Max subscriber တွေအတွက် default effort ကို v2.1.117 မှာ `medium` ကနေ `high` ကို မြှင့်ခဲ့ပါတယ်။

```bash
# CLI flag နဲ့ effort level ကို သတ်မှတ်ပါ
claude --effort high "complex review"

# Slash command နဲ့ effort level ကို သတ်မှတ်ပါ
/effort high

# Environment variable နဲ့ effort level ကို သတ်မှတ်ပါ
export CLAUDE_CODE_EFFORT_LEVEL=high   # low၊ medium၊ high၊ xhigh (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7) ဒါမှမဟုတ် max — Opus 5 မှာ default က high
```

Prompt ထဲက "ultrathink" keyword က deep reasoning ကို ဖွင့်ပါတယ်။ v2.1.311 ကစပြီး interactive terminal ထဲမှာ ရိုက်ရင် Anthropic ရဲ့ API ကနေ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Fable 5.2 (v2.1.321+) နဲ့ Fable 5.1 မှာ အဲဒီ turn ကို `xhigh` နဲ့ပါ run ပါတယ် (ဖြစ်နိုင်တဲ့အခါ သက်တံ့ရောင်ပြောင်းပါတယ်၊ VS Code မှာ v2.1.316 ကစပြီး)၊ ပြီးတော့ `CLAUDE_CODE_DISABLE_ULTRATHINK=1` (v2.1.316) က ပိတ်ပါတယ်။ `/effort` slider မှာ **Ultracode** toggle (Tab ဒါမှမဟုတ် `/effort ultracode [on|off]`) လည်း ပါပါတယ်။ ဒါက model effort level **မဟုတ်ပါဘူး** — session run နေတဲ့ effort level အတိုင်း Claude ကို dynamic workflow တွေ orchestrate လုပ်စေပါတယ်။ v2.1.284 ကစပြီး `xhigh` ကို အတင်းမသတ်မှတ်တော့ဘဲ level ပြောင်းရင်လည်း ဖွင့်လျက် ရှိနေပါတယ်။ `--effort ultracode` နဲ့ Agent SDK ရဲ့ `effortLevel: "ultracode"` ကတော့ `xhigh` ကို သတ်မှတ်ဆဲပါ။

---

<a id="key-environment-variables"></a>

## အဓိက Environment Variable တွေ

| Variable | ဖော်ပြချက် |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Authentication အတွက် API key |
| `ANTHROPIC_MODEL` | Default model ကို override လုပ်ပါတယ် |
| `ANTHROPIC_DEFAULT_MODEL` | (v2.1.236) Session အသစ်တွေ စတင်မယ့် model ကို သတ်မှတ်ပါတယ်။ Model ကို pin လုပ်တဲ့ `ANTHROPIC_MODEL` နဲ့ မတူဘဲ `/model` ရွေးချယ်မှုက ဒီ value ကို override လုပ်ဆဲဖြစ်ပြီး **restart တွေကို ဖြတ်ပြီး ဆက်ရှိနေပါတယ်** — အဲဒီ ကွာခြားချက်က variable ရဲ့ ရည်ရွယ်ချက် ဖြစ်ပါတယ်။ |
| `ANTHROPIC_CUSTOM_MODEL_OPTION` | API အတွက် custom model option |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Default Opus model ID ကို override လုပ်ပါတယ် |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Default Sonnet model ID ကို override လုပ်ပါတယ် |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Default Haiku model ID ကို override လုပ်ပါတယ် |
| `MAX_THINKING_TOKENS` | Extended thinking token budget ကို သတ်မှတ်ပါတယ် |
| `CLAUDE_CODE_EFFORT_LEVEL` | Effort level (`low`/`medium`/`high`/`xhigh`/`max`) ကို သတ်မှတ်ပါတယ် — default က Fable 5.2၊ Opus 5.5၊ Sonnet 5.5 နဲ့ Haiku 5.5 မှာ `medium`၊ Fable 5.1၊ Fable 5၊ Opus 5၊ Sonnet 5 နဲ့ Opus 4.8 မှာ `high` (Opus 4.7 မှာ `xhigh`)။ `xhigh` က Fable model၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5 ဒါမှမဟုတ် Opus 4.8/4.7 လိုပါတယ်။ `max` က Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7/4.6 နဲ့ Sonnet 4.6 မှာ အလုပ်လုပ်ပါတယ်။ API ရဲ့ default သက်ရောက်အောင် effort level မပို့ဖို့ `auto` ဒါမှမဟုတ် `unset` ကို set လုပ်ပါ။ `--effort` နဲ့ `/effort` ထက် ဦးစားပေးခံရပါတယ် |
| `CLAUDE_CODE_SIMPLE` | Minimal mode၊ `--bare` flag က set လုပ်ပါတယ် |
| `CLAUDE_CODE_SAFE_MODE` | Customization အားလုံး (CLAUDE.md၊ plugin၊ skill၊ hook၊ MCP) ပိတ်ပြီး စဖို့ `1` လို့ set လုပ်ပါ — config ပြဿနာတွေကို ခွဲခြားဖို့ `--safe-mode` ရဲ့ env-var ပုံစံ (v2.1.169) |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | Bundled skill၊ workflow နဲ့ command တွေကို model ကနေ ဖျောက်ဖို့ `1` လို့ set လုပ်ပါ (v2.1.169) |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | Auto memory ကို ပိတ်ဖို့ `1` လို့ set လုပ်ပါ (auto memory file တွေကို မဖန်တီး၊ load မလုပ်ပါ) |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | Background task execution ကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_DISABLE_CRON` | Session-scoped scheduled task တွေ (`/loop`၊ cron tool တွေ) ကို ပိတ်ပါတယ်။ Cloud scheduled task တွေကို မထိခိုက်ပါ |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` | Telemetry ကို မပိတ်ဘဲ feature-flag fetching ကို ရပ်ဖို့ `1` လို့ set လုပ်ပါ။ ပြီးရင် flag တိုင်းက built-in default ကို သုံးပါတယ်။ Set လုပ်ထားရင် Remote Control နဲ့ feature-flag fetching လိုတဲ့ တခြား feature တွေ မရနိုင်ပါဘူး။ နာမည်အဟောင်း `DISABLE_GROWTHBOOK` က အလုပ်လုပ်ဆဲပါ (v2.1.319) |
| `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` | Git နဲ့ ဆိုင်တဲ့ instruction တွေကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | Terminal title update တွေကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | 1M token context window ကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | Fullscreen mode မှာ mouse click/drag/hover ကို ပိတ်ပါတယ်၊ wheel scroll ကတော့ အလုပ်လုပ်ဆဲပါ (v2.1.195+) |
| `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` | Session အတွင်းက `claude -p` run က v2.1.317 မတိုင်ခင်ကလို အဲဒီ session ရဲ့ ID နဲ့ transcript ကို သုံးစေဖို့ self-hosted runner ပေါ်မှာ `1` လို့ set လုပ်ပါ |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | Non-streaming fallback ကို ပိတ်ပါတယ် |
| `CLAUDE_CODE_ENABLE_TASKS` | Task tool တွေက default ဖြစ်ပါတယ်၊ legacy `TodoWrite` tool ကို ပြန်သုံးဖို့ `0` လို့ set လုပ်ပါ |
| `CLAUDE_CODE_TASK_LIST_ID` | Session တွေကြား မျှဝေထားတဲ့ နာမည်ပေးထားတဲ့ task directory |
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | Prompt suggestion တွေကို toggle လုပ်ပါတယ် (`true`/`false`) |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | Experimental agent team တွေကို ဖွင့်ပါတယ် |
| `CLAUDE_CODE_NEW_INIT` | Initialization flow အသစ်ကို သုံးပါတယ် |
| `CLAUDE_CODE_SUBAGENT_MODEL` | Subagent execution အတွက် model |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | Plugin seed file တွေအတွက် directory |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Subprocess တွေကနေ ဖယ်ရှားမယ့် env var တွေ |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Auto-compaction ရာခိုင်နှုန်းကို override လုပ်ပါတယ် |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Auto-compact window၊ `100000` ကနေ `1000000` token အထိ။ v2.1.304 ကစပြီး `200k` လို `k`/`M` suffix တွေကို လက်ခံပါတယ် (အရင် version တွေက `200k` ကို 200 လို့ ဖတ်ပြီး 100K ကို ကန့်သတ်ခဲ့ပါတယ်)၊ အပိုင်းအခြားပြင်ပ value တွေအတွက် သတိပေးပါတယ် |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | Millisecond နဲ့ stream idle timeout |
| `API_TIMEOUT_MS` | API request ကြိုးစားမှုတစ်ခုစီက response header တွေကို လက်ခံရရှိဖို့ အချိန် (default 600000)။ v2.1.305 ကစပြီး `0` က ကန့်သတ်ချက်ကို ဖယ်ရှားပါတယ်။ Non-streaming ကြိုးစားမှုကတော့ local မှာ 300 s ပြီးရင် ရပ်ဆဲပါ |
| `CLAUDE_CODE_WARN_DISK_FREE_GIB` / `CLAUDE_CODE_WARN_MEMORY_FREE_GIB` | Working directory ရဲ့ filesystem ပေါ်က free disk space / ရနိုင်တဲ့ memory (memory: Linux နဲ့ WSL) အကြောင်း Claude ကို သတိပေးမယ့် GiB ကိန်းပြည့် threshold တွေ။ Launch environment မှာပဲ (v2.1.304) |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | Slash command tool တွေအတွက် character budget |
| `ENABLE_TOOL_SEARCH` | Tool search capability ကို ဖွင့်ပါတယ် |
| `MAX_MCP_OUTPUT_TOKENS` | MCP tool output အတွက် အများဆုံး token |
| `CLAUDE_CODE_PERFORCE_MODE` | Perforce ကို သိတဲ့ write protection ကို ဖွင့်ဖို့ `1` လို့ set လုပ်ပါ: target file မှာ owner-write bit မရှိရင် Edit၊ Write နဲ့ NotebookEdit က `p4 edit <file>` hint နဲ့ fail ဖြစ်ပါတယ်၊ Perforce က sync လုပ်ထားတဲ့ file တွေမှာ `p4 edit` နဲ့ မဖွင့်မချင်း အဲဒီ bit ကို ဖယ်ထားလို့ပါ (v2.1.98 မှာ ထည့်ခဲ့)။ v2.1.323 ကစပြီး Perforce settings တွေ့ပြီး mode ပိတ်ထားရင် တစ်ကြိမ်တည်း start-up notice က ဒီ variable ကို ဖော်ပြပါတယ် |
| `DISABLE_UPDATES` | ကိုယ်တိုင် `claude update` အပါအဝင် update လမ်းကြောင်းအားလုံးကို block လုပ်ပါတယ်။ Background autoupdater ကိုပဲ block လုပ်တဲ့ `DISABLE_AUTOUPDATER` ထက် ပိုတင်းကျပ်ပါတယ် (v2.1.118+) |
| `CLAUDE_CODE_HIDE_CWD` | `1` လို့ set လုပ်ရင် startup logo မှာ လက်ရှိ working directory ကို ဖျောက်ပါတယ် (privacy / screen-share အသုံးပြုမှု) (v2.1.119+) |
| `CLAUDE_CODE_FORK_SUBAGENT` | Fork subagent တွေကို ပိတ်ဖို့ `0` လို့ set လုပ်ပါ။ v2.1.302 ကစပြီး terminal၊ `claude -p`၊ Agent SDK၊ desktop app နဲ့ VS Code မှာ default ဖွင့်ထားပါတယ်။ v2.1.302 မတိုင်ခင်က `claude -p` နဲ့ Agent SDK မှာ ဖွင့်ဖို့ `1` လို့ set လုပ်ပါ။ |
| `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` | Fullscreen alternate-screen renderer ကနေ opt out လုပ်ဖို့ `1` လို့ set လုပ်ပါ။ Session က ပုံမှန် terminal scrollback ထဲမှာ ရှိနေပါတယ်။ Transcript တွေကို log ဆီ pipe လုပ်တဲ့အခါ ဒါမှမဟုတ် `script(1)` နဲ့ တွဲသုံးတဲ့အခါ အသုံးဝင်ပါတယ် (v2.1.132+)။ |
| `CLAUDE_CODE_SESSION_ID` | Claude Code launch လုပ်တဲ့ Bash tool subprocess တိုင်းမှာ set လုပ်ထားပြီး hook input JSON ထဲက `session_id` နဲ့ တူပါတယ်။ Bash log တွေကို hook telemetry နဲ့ ချိတ်ဆက်ဖို့ သုံးပါ (v2.1.132+)။ |
| `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL` | OpenTelemetry data ကို ဖမ်းယူတဲ့ organization တွေအတွက် Anthropic ရဲ့ session-quality survey ကို ပြန်ဖွင့်ဖို့ `1` လို့ set လုပ်ပါ။ OTEL deployment တွေမှာ default ပိတ်ထားပါတယ် (v2.1.136+)။ |
| `OTEL_LOG_TOOL_DETAILS` | OpenTelemetry event တွေထဲက custom နဲ့ MCP command နာမည်တွေကို unredact လုပ်ဖို့ `1` လို့ set လုပ်ပါ (v2.1.117+)။ Redaction က default ဖြစ်ဆဲပါ။ `tool_decision` event တွေမှာ `classifier_category` ကိုလည်း ထည့်ပါတယ် (v2.1.301)။ |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | OpenTelemetry content attribute တွေမှာ apply လုပ်တဲ့ truncation limit (default 60 KB) ကို configure လုပ်ပါတယ် (v2.1.214) |
| `FORCE_HYPERLINK` | Terminal support ကို auto-detect မလုပ်နိုင်တဲ့အခါမှာတောင် အခု render ဖြစ်တဲ့ footer ထဲက နှိပ်လို့ရတဲ့ PR-badge hyperlink တွေကနေ opt out လုပ်ဖို့ `0` လို့ set လုပ်ပါ (v2.1.217) |
| `ANTHROPIC_BEDROCK_SERVICE_TIER` | Bedrock service tier ကို ရွေးပါတယ်: `default`၊ `flex` ဒါမှမဟုတ် `priority` (v2.1.122+) |
| `AI_AGENT` | ပြင်ပ CLI တွေ (ဥပမာ `gh`) က traffic ကို Claude Code ဆီ ညွှန်းနိုင်အောင် subprocess တွေမှာ အလိုအလျောက် set လုပ်ပါတယ် (v2.1.120+) |
| `CLAUDE_CODE_FORCE_SYNC_OUTPUT` | Auto-detection လွတ်သွားတဲ့ terminal တွေ (ဥပမာ Emacs `eat`) အတွက် synchronous output ကို အတင်းသုံးဖို့ `1` လို့ set လုပ်ပါ (v2.1.129+) |
| `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` | Homebrew/WinGet install တွေ (ပုံမှန်အားဖြင့် auto-update မလုပ်ပါ) အတွက် background upgrade ကို ဖွင့်ဖို့ `1` လို့ set လုပ်ပါ (v2.1.129+) |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `ANTHROPIC_BASE_URL` set လုပ်ထားရင် gateway `/v1/models` discovery ကို opt in လုပ်ဖို့ `1` လို့ set လုပ်ပါ။ မပါရင် `/model` က built-in static list ကို ပြပါတယ် (v2.1.129+) |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | Upstream က ငြင်းတဲ့ LLM gateway အတွက် structured-output `output_config.format` field နဲ့ တွဲထားတဲ့ `anthropic-beta` value ကို မပို့ဖို့ `1` လို့ set လုပ်ပါ။ `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` က ပိတ်တဲ့ တခြား pre-release capability တွေကိုတော့ ဖွင့်ထားပါတယ် (v2.1.288) |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | Bedrock၊ Vertex နဲ့ Foundry မှာ auto mode အတွက် legacy opt-in (v2.1.158–v2.1.206)။ v2.1.207 အရ အဲဒီ provider တွေမှာ Sonnet 5၊ Opus 4.7/4.8 နဲ့ Fable 5 (v2.1.219 မှာ Opus 5 ထည့်ခဲ့) အတွက် auto mode ကို default ရနိုင်ပါတယ် — ဒီ variable ကို compatibility အတွက် လက်ခံပေမဲ့ အကျိုးသက်ရောက်မှု မရှိပါ |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | ထိန်းမရတဲ့ search loop တွေကို ရပ်ဖို့ session တစ်ခုမှာ WebSearch tool call ကန့်သတ်ချက်။ Default 200 (v2.1.212)။ v2.1.290 ကစပြီး interactive session တွေမှာ budget က အချိန်နဲ့အမျှ ပြန်ဖြည့်ပါတယ် — `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` ကို ကြည့်ပါ |
| `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` | Session ရဲ့ WebSearch budget ပြန်ဖြည့်နှုန်း၊ call/နာရီ။ Interactive session မှာ default `100`၊ non-interactive (`-p`) session မှာ `0` (refill မရှိ)။ ဂဏန်းချည်းသက်သက်ပဲ (v2.1.290) |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | တစ်ပြိုင်နက် run နေတဲ့ subagent ကန့်သတ်ချက်။ Default 20 (v2.1.217) |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | Nested subagent spawn တွေ ဘယ်လောက်နက်နိုင်လဲ ထိန်းချုပ်ပါတယ်။ v2.1.219 ကစပြီး default က **အလွှာ 3 ခု** (အရင်က 1) ဖြစ်ပါတယ်။ Nesting ကို လုံးဝပိတ်ဖို့ `1` လို့ set လုပ်ပါ |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | ကြာရှည်တဲ့ MCP tool call က အလိုအလျောက် background ဖြစ်မယ့် millisecond threshold။ Default 120000 (2 မိနစ်) (v2.1.212) |
| `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` | Interactive session မှာ Claude ကို MCP task ရဲ့ ရလဒ်ကို စောင့်စေဖို့ `1` လို့ set လုပ်ပါ။ နှစ်မိနစ်ပြီးရင် အလိုအလျောက် backgrounding က သက်ရောက်ဆဲပါ (v2.1.304) |
| `CLAUDE_AX_SCREEN_READER` | Plain-text screen reader rendering mode ကို ဖွင့်ဖို့ `1`၊ အတင်းပိတ်ဖို့ `0` လို့ set လုပ်ပါ။ `--ax-screen-reader` ဒါမှမဟုတ် user/managed settings ထဲက `"axScreenReader": true` နဲ့ အကျိုးသက်ရောက်မှု တူပါတယ် (v2.1.208)။ v2.1.305 ကစပြီး key နဲ့ settings `env` block ထဲက ဒီ variable ကို project နဲ့ local settings မှာ လျစ်လျူရှုပါတယ် |
| `CLAUDE_CLIENT_PRESENCE_FILE` | စက်ရှေ့မှာ ရှိနေတုန်း mobile push notification တွေကို နှိမ်ထားဖို့ marker file တစ်ခုကို ညွှန်ပါ (v2.1.181+)။ မှတ်ချက်: နာမည်က `CLAUDE_CODE_CLIENT_PRESENCE_FILE` မဟုတ်ဘဲ `CLAUDE_CLIENT_PRESENCE_FILE` ဖြစ်ပါတယ်။ |
| `CLAUDE_CODE_MAX_RETRIES` | API retry ကြိုးစားမှု အများဆုံး အရေအတွက်။ v2.1.186 အရ 15 မှာ ကန့်သတ်ထားပါတယ်။ |
| `CLAUDE_CODE_RETRY_WATCHDOG` | `CLAUDE_CODE_MAX_RETRIES` ကို မြှင့်မယ့်အစား ကြီးကြပ်သူမရှိတဲ့ session တွေအတွက် အကြံပြုထားတဲ့ retry control (v2.1.186+)။ |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | `CLAUDE_CODE_RETRY_WATCHDOG` set လုပ်ထားရင် API request တစ်ခုစီက `429` နဲ့ `529` error တွေကို စောင့်ဖို့ သုံးတဲ့ အများဆုံး millisecond။ ကုန်သွားရင် နောက်ထပ် အဲဒီလို error က request ကို အဆုံးသတ်ပါတယ်။ ဂဏန်းချည်းသက်သက်နဲ့ အပေါင်းကိန်းပြည့် (ဥပမာ 30 မိနစ်အတွက် `1800000`)၊ unset ဆိုရင် ကန့်သတ်ချက် မရှိပါ (v2.1.295) |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` | ကြီးကြပ်သူမရှိတဲ့ retry mode (`CLAUDE_CODE_RETRY_WATCHDOG`) က စောင့်မယ့် အရှည်ဆုံး usage-limit reset။ ဒီထက် နောက်ကျပြီး reset ဖြစ်မယ့် limit ကို ရောက်နေတဲ့ request က မစောင့်ဘဲ ပြီးဆုံးပါတယ် (v2.1.301) |
| `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` | `CLAUDE_CODE_RETRY_WATCHDOG` က reset ကို စောင့်နေတုန်း claude.ai usage limit ကို စောစော ဖယ်ရှားလိုက်ပြီလား စစ်တာတွေကြား အနည်းဆုံး interval။ `60000` ကနေ `10800000` အထိ ဂဏန်းချည်းသက်သက်။ Unset ဆိုရင် မစစ်ပါ (v2.1.305) |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | `529` overloaded error နဲ့ ငြင်းခံရတဲ့ request ကို အလိုအလျောက် retry လုပ်တာတွေကြား exponential backoff ရဲ့ default 500 အစား စတင် delay (millisecond)။ 500 ကနေ 32000 အထိ millisecond ကိန်းပြည့် ဂဏန်းချည်းသက်သက်။ `CLAUDE_CODE_RETRY_WATCHDOG=1` ဒါမှမဟုတ် fast mode မှာ အကျိုးသက်ရောက်မှု မရှိပါ (v2.1.292) |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | Streaming idle watchdog (stream event မရှိဘဲ 5 မိနစ်ကြာရင် abort/retry လုပ်ပါတယ်) ကို provider အားလုံးအတွက် default ဖွင့်ထားပါတယ်။ ပိတ်ဖို့ `0` လို့ set လုပ်ပါ (v2.1.196)။ |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | Response မရှိဘဲ ချိတ်မိနေတဲ့ remote MCP tool call တွေအတွက် 5 မိနစ် idle abort ကို override လုပ်ပါတယ် (v2.1.187+)။ |
| `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` | **ဖယ်ရှားပြီး (v2.1.160 အရ no-op)။** အရင်က Fast Mode (`/fast`) ကို Opus 4.6 မှာ pin လုပ်ခဲ့ပါတယ်။ `/fast` က **Fable 5.2 (v2.1.321+)၊ Opus 5.5 (v2.1.280 ကစပြီး default)၊ Opus 5 နဲ့ Opus 4.8** မှာပဲ သက်ရောက်ပါတယ် (Opus 4.8 fast mode ကို deprecate လုပ်ထားပြီး November 30, 2026 မှာ ဖယ်ရှားပါမယ်၊ v2.1.316) — Opus 4.6 နဲ့ Opus 4.7 က fast-mode target မဟုတ်တော့ပါဘူး။ |
| `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` | ပထမဆုံး non-interactive turn က ချိတ်ဆက်နေဆဲ MCP server တွေကို ဘယ်လောက်ကြာ စောင့်မလဲ ကန့်သတ်ပါတယ်။ မစောင့်ဖို့ `0` လို့ set လုပ်ပါ (v2.1.274)၊ ဒါပေမဲ့ v2.1.284 ကစပြီး `--allowedTools` ဒါမှမဟုတ် `mcp_tool` hook က နာမည်တပ်ထားတဲ့ server တွေအတွက် ပထမ turn က 2 s အထိ စောင့်ဆဲပါ |
| `MCP_PROTOCOL_NEGOTIATION` | v2 MCP client runtime မှာပဲ Claude Code က server တွေကို MCP protocol revision 2026-07-28 အတွက် probe လုပ်မလုပ်: `auto` က HTTP၊ claude.ai connector နဲ့ stdio server တွေကို probe လုပ်ပါတယ်၊ `legacy` က ဘာမှ probe မလုပ်ပါ။ တခြား value တွေကို debug log ထဲ warning နဲ့ လျစ်လျူရှုပါတယ် (v2.1.221)။ Unset ဆိုရင် Claude Code က stdio server ကို 7 ရက်ကြာ မမေးဘဲ ကျော်နိုင်ပါတယ်၊ ဥပမာ မေးတဲ့အခါ server က exit ဖြစ်သွားပြီးနောက် (v2.1.318)။ Upgrade လုပ်ထားတဲ့ server ကို ပိုစောစော မေးစေချင်ရင် `auto` လို့ set လုပ်ပါ။ |
| `CLAUDE_CODE_DISABLE_WEB_FETCH` | WebFetch tool ကို ပိတ်ပါတယ် (v2.1.285) |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | Timeout ဖြစ်တဲ့ non-streaming fallback request ကို ဘယ်နှကြိမ် ပြန်ပို့မလဲ ကန့်သတ်ပါတယ် (v2.1.285) |
| `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` | v2.1.268 မှာ မိတ်ဆက်ခဲ့တဲ့ WebFetch ရဲ့ 300 စက္ကန့် deadline ကို override လုပ်ပါတယ်။ Deadline ကို ပိတ်ဖို့ `0` လို့ set လုပ်ပါ (v2.1.268) |
| `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` | Workflow tool ရဲ့ run တစ်ခုချင်း concurrent agent ကန့်သတ်ချက်ကို မြှင့်ပါတယ်။ 1–256 လက်ခံပါတယ် (v2.1.269) |
| `CLAUDE_CODE_AUTO_MODE_SERVER` | Server-side review အစား Claude Code ရဲ့ ကိုယ်ပိုင် auto-mode classifier request တွေကို သုံးဖို့ `0` လို့ set လုပ်ပါ — v2.1.278 ကစပြီး Bedrock၊ Vertex၊ Foundry နဲ့ gateway တွေမှာ၊ v2.1.281 ကစပြီး direct Anthropic API connection မှာ (အဲဒီမှာ local classifier က usage ထဲ ထည့်တွက်ပြီး `1` က opt in လုပ်ပါတယ်) |
| `CLAUDE_CODE_AUTO_MODE_MODEL` | Client-side auto mode classifier အတွက် `claude-sonnet-4-6` လို model ID အပြည့်၊ မဟုတ်ရင် Sonnet 5 ကို သုံးပါတယ်။ Server-side auto mode ရဲ့ model ကို မပြောင်းပါ။ Opus 5၊ Sonnet 5.5၊ Opus 5.5 ဒါမှမဟုတ် organization ရဲ့ policy က ဖယ်ထားတဲ့ model အတွက် လျစ်လျူရှုပါတယ် (v2.1.302)။ v2.1.323 ကစပြီး third-party provider ပေါ်က Claude Desktop session တွေအတွက် managed settings မှာလည်း အလုပ်လုပ်ပြီး Claude Desktop မှာ အဲဒီ version ပါလာမှ သက်ရောက်ပါတယ် |
| `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` | Critical-path `rm` prompt ကို ပြောင်းဖို့ launch environment ထဲမှာ `1` လို့ set လုပ်ပါ: `--dangerously-skip-permissions` (bypassPermissions) mode မှာ terminal prompt က အချိန်ကန့်သတ်ချက် မရှိဘဲ VS Code chat panel က မေးပါတယ်။ Auto mode မှာ terminal၊ VS Code panel၊ `-p` run နဲ့ Agent SDK session တွေမှာ classifier က ဆုံးဖြတ်ပါတယ်။ မပါရင် ကြီးကြပ်သူမရှိတဲ့ session တွေ ဆက်သွားနိုင်အောင် terminal prompt က 2 မိနစ်ကြာရင် rewrite hint နဲ့ command ကို ငြင်းပါတယ် (v2.1.281) |
| `CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT` | `/Volumes/USB` ဒါမှမဟုတ် WSL ရဲ့ `/mnt/c` လို mounted drive path ကို recursive `rm` လုပ်တဲ့အခါ prompt ကို ပိတ်ဖို့ launch environment ထဲမှာ `1` လို့ set လုပ်ပါ (settings `env` block ထဲမှာဆို လျစ်လျူရှုပါတယ်) (v2.1.304) |
| `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | CI လို မမေးနိုင်တဲ့ folder ထဲမှာ `claude ultrareview` က `Error: Workspace not trusted` နဲ့ exit မလုပ်အောင် launch environment ထဲမှာ `1` လို့ set လုပ်ပါ။ Run တိုင်းက ယုံကြည်ရတဲ့ folder ထဲမှာ စတဲ့နေရာမှာပဲ သုံးပါ (v2.1.309) |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | File နဲ့ directory တွေရဲ့ `@` mention တွေကို မချဲ့ဖို့ `1` လို့ set လုပ်ပါ။ Claude က mention လုပ်ထားတဲ့ path တွေကို file tool တွေနဲ့ ဖတ်ဖို့ မှတ်ချက်နဲ့ အတူ ရပါတယ်။ Project နဲ့ local settings မှာ လျစ်လျူရှုပါတယ် (v2.1.299) |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | Idle compaction သက်ရောက်မယ့် token နဲ့ context size (default `200000`၊ `100000` အောက် value တွေကို `100000` အထိ မြှင့်ပါတယ်)။ `"idleCompaction": false` နဲ့ ဒါမှမဟုတ် `/config` ထဲက `Idle compaction` row ကနေ idle compaction ကို ပိတ်ပါ (v2.1.302)။ v2.1.299 မှာ ထည့်ခဲ့ပြီး v2.1.290+ လိုပါတယ် |
| `CLAUDE_CODE_GZIP_REQUEST_BODIES` | `api.anthropic.com` ဆီ ပို့တဲ့ ကြီးမားတဲ့ API၊ telemetry နဲ့ artifact-publish request body တွေရဲ့ gzip compression ကို ပိတ်ဖို့ `0` လို့ set လုပ်ပါ။ Proxy နောက်ကွယ်မှာ၊ client certificate နဲ့ ဒါမှမဟုတ် `NODE_EXTRA_CA_CERTS` နဲ့ဆိုရင် compression ကို အလိုအလျောက် ကျော်ပါတယ်။ Claude Code က detect မလုပ်နိုင်တဲ့ TLS-inspecting proxy က compressed request တွေကို မှားကိုင်တွယ်ရင် `0` ကို သုံးပါ။ v2.1.300 ကစပြီး telemetry ပိတ်ထားရင်တောင် compression သက်ရောက်ပါတယ် (v2.1.300) |
| `CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS` | Publish လုပ်တဲ့အဆင့်ရဲ့ အစိတ်အပိုင်းအဖြစ် artifact file ကို ပြောင်းလဲမှုအသေးလေးတွေ Claude apply မလုပ်စေဖို့ `0` လို့ set လုပ်ပါ။ ပြီးရင် Claude က file tool တွေနဲ့ file ကို edit လုပ်ပြီး သီးခြားအဆင့်အဖြစ် publish လုပ်ပါတယ် (v2.1.300) |
| `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` | `bypassPermissions` mode မှာ critical-path `rm`/`rmdir` command တွေကို prompt မပါဘဲ run ခွင့်ပေးဖို့ launch environment ထဲမှာ `1` လို့ set လုပ်ပါ (settings `env` block ထဲမှာဆို လျစ်လျူရှုပါတယ်)။ Plan mode၊ VS Code panel၊ Desktop မှာ ဒါမှမဟုတ် `PermissionRequest` hook ဒါမှမဟုတ် Bash/Edit/Read ask ဒါမှမဟုတ် deny rule သက်ရောက်နေတုန်း အကျိုးသက်ရောက်မှု မရှိပါ (v2.1.311) |
| `CLAUDE_CODE_MODEL_CATALOG` | Bedrock၊ Mantle၊ Vertex နဲ့ Foundry ပေါ်က Claude Code က `downloads.claude.ai` ပေါ်က sign လုပ်ထားတဲ့ file ကနေ model settings တွေကို load မလုပ်ဖို့ `off` လို့ set လုပ်ပါ (v2.1.311) |
| `CLAUDE_CODE_DISABLE_ULTRATHINK` | `ultrathink` keyword ကို ပိတ်ဖို့ `1` လို့ set လုပ်ပါ (v2.1.316) |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | တခြားဘာမှ မသတ်မှတ်တဲ့အခါ subagent တွေ session ရဲ့ effort ကို အမွေမဆက်ခံဘဲ run မယ့် effort level (v2.1.316)။ v2.1.317 ကစပြီး main conversation နဲ့ model မတူတဲ့ subagent က session ရဲ့ effort level အစား အဲဒီ model ရဲ့ သိမ်းထားတဲ့ effort level ဒါမှမဟုတ် default ကို သုံးပါတယ် |
| `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` | Subagent progress summary တွေနဲ့ အဲဒါတွေကို ရေးတဲ့ request တွေကို ပိတ်ဖို့ `1` လို့ set လုပ်ပါ။ v2.1.318 ကစပြီး ရနိုင်ပြီး v2.1.323 changelog မှာ ကြေညာခဲ့ပါတယ်။ env-vars docs page မှာ မဖော်ပြရသေးပါဘူး |
| `CLAUDE_CODE_RESUME_HINT_COMMAND` | Claude Code ကို စတင်တဲ့ program တစ်ခုက exit hint ထဲမှာ အဲဒီ program ရဲ့ ကိုယ်ပိုင် resume command ကို ဖော်ပြအောင် set လုပ်နိုင်ပါတယ် (v2.1.323၊ changelog ကနေ ယူထားတာ၊ env-vars docs page မှာ မဖော်ပြရသေးပါ) |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | Claude 3.x model တွေ၊ Opus 4 ကနေ 4.7၊ Sonnet 4 ကနေ 4.6 နဲ့ Haiku 4.5 မှာပဲ default ရနိုင်တဲ့ todo/task-tracking tool တွေ (`TaskCreate`/`Get`/`Update`/`List`၊ `TodoWrite`) ကို ပြန်ယူဖို့ `1` လို့ set လုပ်ပါ (v2.1.268) |
| `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` | WebFetch က fetch လုပ်ထားတဲ့ URL ကို ဘယ်လောက်ကြာ cache လုပ်မလဲ။ Default 15 မိနစ် (v2.1.233) |
| `CLAUDE_CODE_TOOL_MEMORY_LIMIT` | Linux မှာပဲ: Bash command တွေမှာ apply လုပ်တဲ့ memory cgroup ကို opt in လုပ်ပါတယ် (v2.1.233) |
| `ANTHROPIC_BEDROCK_REGION_PREFIX` | သတ်မှတ်ထားတဲ့ Bedrock cross-region inference profile ကို ဦးစားပေးပါတယ် (v2.1.224) |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | မသိတဲ့ model ID တွေပေါ်မှာ v2.1.223 မတိုင်ခင်က auto-compact behavior ကို ပြန်ယူဖို့ `1` လို့ set လုပ်ပါ (v2.1.223) |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | Active model အတွက် Claude Code ယူဆတဲ့ context window size (token) ကို override လုပ်ပါတယ်၊ ဥပမာ gateway ဒါမှမဟုတ် custom model ID အတွက် `400000`။ မသိတဲ့ ID ဖြစ်ပြီး `[1m]` မပါရင် value က သူ့ဘာသာ သက်ရောက်ပါတယ်။ Model configuration docs အရ v2.1.324 ကစပြီး gateway ရဲ့ `claude-sonnet-latest` လို `claude-` နဲ့ စတဲ့ ID တွေလည်း ပါဝင်ပါတယ် (changelog က v2.1.325 မှာ ဖော်ပြထားပါတယ်)။ `[1m]` ပါတဲ့ မသိတဲ့ ID အတွက် 1M အောက် value က `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` ကိုပါ လိုပါတယ်။ သိတဲ့ ID အတွက် value က compaction အားလုံးကို ပိတ်တဲ့ `DISABLE_COMPACT` နဲ့မှပဲ သက်ရောက်ပါတယ် |
| `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` | Dynamic-workflow fan-out မှာ prefix staggering ကို ပိတ်ဖို့ `0` လို့ set လုပ်ပါ (v2.1.229) |
| `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS` | `dialogExpiry` setting ကို override လုပ်ပါတယ် (v2.1.224) |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | Claude Code က project path ကနေ ထုတ်တဲ့ project အလိုက် transcript directory နာမည်ကို override လုပ်ပါတယ် (v2.1.234) |

> **ဒီ row ရှစ်ခုက changelog ကနေ ယူထားတာ ဖြစ်ပါတယ်။** CLI reference page မှာ သီးသန့်
> environment-variable section မရှိလို့ reference page အစား v2.1.221–v2.1.234
> changelog entry တွေကနေ မှတ်တမ်းတင်ထားပါတယ်။

> **v2.1.223 မှာ `CLAUDE_CODE_DISABLE_1M_CONTEXT` ကို ချဲ့ထွင်ခဲ့**: Model ID စာရင်း ပုံသေတစ်ခုတည်းကို မဟုတ်တော့ဘဲ native 1M-token window ရှိတဲ့ Claude model **တိုင်း** ကို auto-compaction နဲ့ 200K မှာ ထိန်းထားပါတယ်။

> **Agent Platform (Vertex AI) နဲ့ gateway တွေပေါ်က `ENABLE_TOOL_SEARCH`**: v2.1.221 မတိုင်ခင်က `ENABLE_TOOL_SEARCH=true` ကို set မလုပ်ရင် Google Cloud's Agent Platform မှာ tool search ပိတ်ထားခဲ့ပါတယ်။ အခု အဲဒီမှာ Claude Opus 4.5၊ Sonnet 4.5၊ Haiku 4.5 နဲ့ နောက်ပိုင်း model တွေအတွက် ဖွင့်ထားပါတယ် (အရင် model တွေက MCP tool အားလုံးကို ကြိုတင် load လုပ်ပြီး `true` က အဲဒါကို မပြောင်းပါ)။ Tool search ကို default ဖွင့်ထားပြီး v2.1.304 ကစပြီး custom `ANTHROPIC_BASE_URL` gateway နောက်ကွယ်မှာလည်း ပါဝင်ပါတယ် (v2.1.305 ကစပြီး 400 ဒါမှမဟုတ် 422 နဲ့ ငြင်းတဲ့ gateway ကို ဒါမပါဘဲ ပြန်ကြိုးစားပါတယ်)။ Tool တိုင်းကို ကြိုတင် load လုပ်ဖို့ `ENABLE_TOOL_SEARCH=false` လို့ set လုပ်ပါ။

> **Project settings ထဲက OpenTelemetry variable တွေ (v2.1.282)**: Project နဲ့ local settings က export ကို ဖွင့်တဲ့၊ endpoint ကို သတ်မှတ်တဲ့ ဒါမှမဟုတ် content ကို ဖမ်းယူတဲ့ OpenTelemetry variable တွေ (`CLAUDE_CODE_ENABLE_TELEMETRY` နဲ့ `OTEL_LOG_*` လိုမျိုး) ကို လျစ်လျူရှုပါတယ်။

---

<a id="settingsjson-keys"></a>

## Settings.json Key တွေ

ဒီ key တွေက flag ဒါမှမဟုတ် env var အဖြစ် ပေးတာ မဟုတ်ဘဲ `settings.json` file (user scope အတွက် `~/.claude/settings.json`၊ project scope အတွက် `.claude/settings.json`) ထဲမှာ ရှိပါတယ်။ အောက်က ဇယားက မကြာသေးခင် ထည့်ခဲ့တဲ့ UI/UX key အနည်းငယ်ကို ဖော်ပြထားပါတယ်။ Managed `enforceAvailableModels` key အတွက် [Advanced Features → Managed Settings](../09-advanced-features/README.md#available-managed-settings) ကို ကြည့်ပါ။

| Key | ဖော်ပြချက် |
|-----|-------------|
| `respondToBashCommands` | (v2.1.186) `!` bash command တွေရဲ့ output ကို အလိုအလျောက် တုံ့ပြန်ပါတယ်။ Default `true`။ Context-only (v2.1.186 မတိုင်ခင်) behavior အတွက် `false` လို့ set လုပ်ပါ။ [Advanced Features → Bash Mode](../09-advanced-features/README.md#bash-mode) ကို ကြည့်ပါ။ |
| `wheelScrollAccelerationEnabled` | (v2.1.174) Fullscreen renderer ထဲမှာ mouse-wheel scroll acceleration ကို ပိတ်ဖို့ `false` လို့ set လုပ်ပါ။ Wheel ကို မြန်မြန်လှည့်တဲ့အခါ ကျော်လွန်သွားရင် အသုံးဝင်ပါတယ်။ |
| `footerLinksRegexes` | (v2.1.176) ကိုက်ညီတဲ့ link တွေကို footer row မှာ badge အဖြစ် render လုပ်တဲ့ regex array။ User ဒါမှမဟုတ် managed settings မှာ configure လုပ်နိုင်ပါတယ်။ |
| `language` | Claude ရဲ့ ဦးစားပေး response ဘာသာစကားနဲ့ voice-dictation ဘာသာစကားကို သတ်မှတ်ပါတယ် (ဥပမာ `"french"`၊ `"japanese"`)။ **v2.1.176** အရ အလိုအလျောက် ထုတ်တဲ့ session title တွေအတွက် ဘာသာစကားကိုလည်း pin လုပ်ပါတယ်။ |
| `sandbox.filesystem.disabled` | (v2.1.216) Network egress control ကို ဆက်ကျင့်သုံးထားရင်း filesystem sandboxing ကို ကျော်ပါတယ်။ File sandboxing က tooling ကို ပျက်စေပေမဲ့ network policy ကို ဆက်ကျင့်သုံးရမယ့် workflow တွေအတွက် ဖြစ်ပါတယ်။ |
| `emojiCompletionEnabled` | (v2.1.217) Prompt input ထဲမှာ emoji shortcode autocomplete ကို ဖွင့်ပါတယ် (ဥပမာ `:heart:` ရိုက်ရင် ❤️ ထည့်ပါတယ်)။ ပိတ်ဖို့ `false` လို့ set လုပ်ပါ။ |
| `workflowSizeGuideline` | (v2.1.219) ဘယ် settings file ကမဆို အကြံပြုချက်သဘော Dynamic workflow size guideline ကို သတ်မှတ်ပါတယ်။ Guideline က hard cap မဟုတ်ဘဲ Claude ရည်မှန်းတဲ့ လမ်းညွှန်ချက် ဖြစ်ပါတယ် — default က medium (agent 10 ခုအောက် ရည်မှန်းပါ)၊ ဒါမှမဟုတ် Pro plan နဲ့ sign in ဝင်ထားရင် small (v2.1.271+) ဖြစ်ပြီး တခြား size တွေ ဒါမှမဟုတ် ကန့်သတ်ချက်မရှိကို ရွေးနိုင်ပါတယ်။ ဒီ key set လုပ်ထားတုန်း `/config` ထဲက "Dynamic workflow size" row ကို ဖျောက်ထားပါတယ်။ အတင်းကျင့်သုံးတဲ့ concurrency limit ဖြစ်တဲ့ `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` နဲ့ မတူပါဘူး။ |
| `spellcheck` | (v2.1.235) `PATH` ပေါ်မှာရှိတဲ့ `aspell`၊ `hunspell` ဒါမှမဟုတ် `ispell` ထဲက တစ်ခုကို အဲဒီအစဉ်အတိုင်း စမ်းပြီး prompt input ထဲက စာလုံးပေါင်းမှားတဲ့ စကားလုံးတွေကို မျဉ်းသားပါတယ်။ Object-valued — `{"enabled": true, "language": "en_GB"}` — ဖြစ်ပြီး default ပိတ်ထားပါတယ်။ **User settings၊ `--settings` flag နဲ့ managed settings ကနေပဲ ဖတ်ပါတယ်**: project `.claude/settings.json` ဒါမှမဟုတ် `.claude/settings.local.json` ထဲက `spellcheck` block ကို လျစ်လျူရှုပါတယ်။ [Advanced Features → Additional Per-User Settings](../09-advanced-features/README.md#additional-per-user-settings) ကိုလည်း ကြည့်ပါ။ |
| `modelPicker` | (v2.1.243) `/model` picker က ဘယ် model တွေကို ကိုယ်ပိုင်အစဉ်နဲ့ ကိုယ်ပိုင် label တွေနဲ့ ပြမလဲ ရွေးပါတယ်။ Settings layer တွေကြား **merge မလုပ်ဘဲ အစားထိုးတဲ့** setting အနည်းငယ်ထဲက တစ်ခု ဖြစ်ပါတယ်။ |
| `promptCacheTtl` | (v2.1.243) Main conversation အတွက် prompt cache သက်တမ်းကို ရွေးပါတယ်။ |
| `subagentPromptCacheTtl` | (v2.1.243) Subagent တွေနဲ့ main conversation အပြင်ဘက်က တခြား request တွေအတွက် အဲဒီ ရွေးချယ်မှုပဲ ဖြစ်ပါတယ်။ |
| `modelPricing` | (v2.1.243) **Managed setting။** `/cost`၊ status line နဲ့ telemetry က list price အစား organization ရဲ့ စာချုပ်နှုန်းထားတွေကို report လုပ်အောင် ပေးပါတယ်။ |
| `availableModelsMatch` | (v2.1.283) **Managed setting။** `"exact"` နဲ့ဆိုရင် `availableModels` entry က နာမည်တပ်ထားတဲ့ model version ကိုပဲ ခွင့်ပြုလို့ release အသစ်တွေကို list ထဲ မထည့်မချင်း block လုပ်ထားပါတယ်။ |
| `deniedModels` | (v2.1.283) **Managed setting။** `availableModels` က ခွင့်ပြုထားရင်တောင် သတ်မှတ်ထားတဲ့ model တွေကို block လုပ်ပါတယ်။ |
| `keybindingFlavor` | **v2.1.261 ကစပြီး deprecated ဖြစ်ပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။** Prompt ရဲ့ word-editing key တွေက Bash လိုပဲ readline convention တွေကို အမြဲလိုက်နာပါတယ်: `Ctrl+W` က whitespace အထိ နောက်ပြန်ဖျက်ပြီး `Alt+F` နဲ့ `Alt+D` က စကားလုံးအဆုံးမှာ ရပ်ကာ punctuation က စကားလုံးတွေကို ခွဲပါတယ်။ Claude Code က key ကို လက်ခံဆဲဖြစ်လို့ set လုပ်ထားတဲ့ settings file က valid ဖြစ်နေဆဲပါ။ (v2.1.238–v2.1.260 မှာ `"classic"` နဲ့ `"readline"` ကြား ရွေးခဲ့ပါတယ်။) |
| `bashOutputMaxChars` | (v2.1.261) **အောင်မြင်တဲ့** Bash ဒါမှမဟုတ် PowerShell command ရဲ့ output ကို Claude က inline အနေနဲ့ character ဘယ်နှလုံး လက်ခံမလဲ၊ 128K အထိ။ Limit ကျော်ရင် Claude Code က output ကို file ထဲ သိမ်းပြီး Claude က preview တိုနဲ့ path ကို ရပါတယ်။ ဒါကို set လုပ်ရင် Claude Code က `BASH_MAX_OUTPUT_LENGTH` ကို လျစ်လျူရှုပါတယ်။ |
| `taskOutputMaxChars` | (v2.1.261) **v2.1.278 မှာ အစားထိုးခံရပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။** အရင်က `TaskOutput` tool နဲ့ ဖတ်တဲ့အခါ **background task** ရဲ့ output ကို Claude က inline အနေနဲ့ character ဘယ်နှလုံး လက်ခံမလဲ ကန့်သတ်ခဲ့ပါတယ်။ v2.1.278 က `TaskOutput` tool ကို ဖယ်ရှားခဲ့ပါတယ် — Claude က အခု background task ရဲ့ output file ကို `Read` နဲ့ ဖတ်ပါတယ် — ဒါကြောင့် ဒီ key နဲ့ `TASK_MAX_OUTPUT_LENGTH` နှစ်ခုလုံး အလုပ်မလုပ်တော့ပါဘူး။ Claude Code က key ကို လက်ခံဆဲဖြစ်လို့ set လုပ်ထားတဲ့ settings file က valid ဖြစ်နေဆဲပါ။ |
| `maxEffortLevel` | (v2.1.267) Bedrock၊ Vertex နဲ့ Foundry အပါအဝင် provider တိုင်းမှာ Claude Code သုံးနိုင်တဲ့ effort level ကို ကန့်သတ်ပါတယ်။ Top-level ဒါမှမဟုတ် `modelSettings` အောက်မှာ model အလိုက် set လုပ်ပါ။ User တွေက ပိုနိမ့်တဲ့ level ကို ရွေးနိုင်ဆဲပါ။ |
| `bashEditDiffEnabled` | (v2.1.269) Bash tool ရလဒ်တွေမှာ command က ပြောင်းခဲ့တဲ့ file တွေရဲ့ diff ပါပါတယ်။ |
| `syncClaudeAiSkills` / `syncClaudeAiPlugins` | (v2.1.275) claude.ai account မှာ ဖွင့်ထားတဲ့ skill ဒါမှမဟုတ် plugin တွေကို terminal session တွေထဲ sync မလုပ်ချင်ရင် တစ်ခုခုကို `false` လို့ set လုပ်ပါ။ |
| `attribution` | (v2.1.281) Commit နဲ့ PR attribution အားလုံးကို ဖျောက်ဖို့ `"attribution": false` လို့ set လုပ်ပါ။ CLI version အဟောင်းတွေက ဒါပါတဲ့ settings file ကို ကျော်လို့ version တွေကြား မျှဝေထားတဲ့ file တွေမှာ object ပုံစံကို ထားပါ။ |
| `maxProseWidth` | (v2.1.282) ကျယ်တဲ့ terminal တွေမှာ Claude ရဲ့ စာသား အကျယ်ကို ကန့်သတ်ပါတယ်။ ဇယားနဲ့ code block တွေကတော့ အကျယ်အပြည့် ရှိနေပါတယ်။ |
| `idleCompaction` | (v2.1.290) ခဏထွက်သွားတဲ့ ရှည်လျားတဲ့ conversation ကို prompt cache သက်တမ်းမကုန်ခင် ခဏအလိုမှာ compact လုပ်လို့ နောက် message က conversation တစ်ခုလုံးအစား summary ကို ပို့ပါတယ်။ One-hour cache TTL ပေါ်က interactive terminal session တွေမှာ context က 200K token (`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`) ရောက်ပြီး တစ်နာရီခန့် ကြာသွားရင် default ဖွင့်ထားပါတယ်။ v2.1.314 ကစပြီး VS Code chat panel နဲ့ Desktop app ရဲ့ Code tab (local ဒါမှမဟုတ် SSH session) မှာ၊ telemetry ပိတ်ထားတဲ့ subscriber တွေအတွက်နဲ့ one-hour prompt cache ဖွင့်ထားပြီးရင် Bedrock၊ Vertex၊ Foundry နဲ့ LLM gateway တွေမှာလည်း run ပါတယ်။ ပိတ်ဖို့ `false` လို့ set လုပ်ပါ ဒါမှမဟုတ် `/config` ထဲက `Idle compaction` row ကနေ ပိတ်ပါ (v2.1.302)။ `DISABLE_AUTO_COMPACT` ကလည်း ပိတ်ပါတယ်။ |
| `permissions.denyInsteadOfPrompting` | (v2.1.319) `true` က permission prompt ကို စောင့်ရမယ့် tool call ကို ငြင်းပြီး turn က ဆက်သွားပါတယ်။ Allow rule၊ permission mode ဒါမှမဟုတ် auto mode က approve လုပ်တဲ့ call တွေကတော့ run ဆဲပါ။ User ဒါမှမဟုတ် managed settings ဒါမှမဟုတ် `--settings` — repository က set မလုပ်နိုင်ပါ |

```json
{
  "wheelScrollAccelerationEnabled": false,
  "language": "french",
  "footerLinksRegexes": ["https://jira\\.example\\.com/.*"]
}
```

---

<a id="quick-reference"></a>

## အမြန် Reference

<a id="most-common-commands"></a>

### အသုံးအများဆုံး Command တွေ

```bash
# Interactive session
claude

# အမြန်မေးခွန်း
claude -p "how do I..."

# Conversation ကို ဆက်လုပ်ပါ
claude -c

# File တစ်ခုကို process လုပ်ပါ
cat file.py | claude -p "review this"

# Script တွေအတွက် JSON output
claude -p --output-format json "query"
```

<a id="flag-combinations"></a>

### Flag ပေါင်းစပ်မှုတွေ

| အသုံးပြုပုံ | Command |
|----------|---------|
| အမြန် code review | `cat file \| claude -p "review"` |
| Structured output | `claude -p --output-format json "query"` |
| ဘေးကင်းတဲ့ ရှာဖွေမှု | `claude --permission-mode plan` |
| ဘေးကင်းရေးနဲ့ ကိုယ်တိုင်လုပ်ဆောင်ခြင်း | `claude --permission-mode auto` |
| CI/CD integration | `claude -p --max-turns 3 --output-format json` |
| အလုပ်ကို ပြန်စခြင်း | `claude -r "session-name"` |
| Custom model | `claude --model opus "complex task"` |
| Minimal mode | `claude --bare "quick query"` |
| Budget ကန့်သတ်ထားတဲ့ run | `claude -p --max-budget-usd 2.00 "analyze code"` |

---

<a id="troubleshooting"></a>

## Troubleshooting

<a id="command-not-found"></a>

### Command ရှာမတွေ့ခြင်း

**ပြဿနာ:** `claude: command not found`

**ဖြေရှင်းနည်းတွေ:**
- Claude Code ကို install လုပ်ပါ: `curl -fsSL https://claude.ai/install.sh | bash` (native၊ အကြံပြုထား) ဒါမှမဟုတ် `npm install -g @anthropic-ai/claude-code`
- PATH ထဲမှာ `~/.local/bin` (native install) ဒါမှမဟုတ် npm ရဲ့ global bin directory ပါလား စစ်ပါ
- `claude doctor` ကို run ပါ

<a id="api-key-issues"></a>

### API Key ပြဿနာတွေ

**ပြဿနာ:** Authentication fail ဖြစ်ပါတယ်

**ဖြေရှင်းနည်းတွေ:**
- API key ကို set လုပ်ပါ: `export ANTHROPIC_API_KEY=your-key`
- Key က valid ဖြစ်ပြီး credit လုံလောက်လား စစ်ပါ
- တောင်းဆိုထားတဲ့ model အတွက် key permission တွေကို အတည်ပြုပါ

<a id="session-not-found"></a>

### Session ရှာမတွေ့ခြင်း

**ပြဿနာ:** Session ကို ပြန်စလို့ မရပါ

**ဖြေရှင်းနည်းတွေ:**
- မှန်ကန်တဲ့ နာမည်/ID ကို ရှာဖို့ ရနိုင်တဲ့ session တွေကို စာရင်းပြပါ
- မသုံးဘဲ အချိန်တစ်ခုကြာရင် session တွေ သက်တမ်းကုန်နိုင်ပါတယ်
- နောက်ဆုံး session ကို ဆက်လုပ်ဖို့ `-c` ကို သုံးပါ

<a id="output-format-issues"></a>

### Output Format ပြဿနာတွေ

**ပြဿနာ:** JSON output ပုံစံမမှန်ပါ

**ဖြေရှင်းနည်းတွေ:**
- ဖွဲ့စည်းပုံကို အတင်းကျင့်သုံးဖို့ `--json-schema` ကို သုံးပါ
- Prompt ထဲမှာ JSON instruction တွေကို တိတိကျကျ ထည့်ပါ
- `--output-format json` ကို သုံးပါ (prompt ထဲမှာ JSON တောင်းရုံနဲ့ မလုံလောက်ပါ)

<a id="permission-denied"></a>

### Permission ငြင်းခံရခြင်း

**ပြဿနာ:** Tool execution ကို block လုပ်ထားပါတယ်

**ဖြေရှင်းနည်းတွေ:**
- `--permission-mode` setting ကို စစ်ပါ
- v2.1.302 ကစပြီး permission mode မသတ်မှတ်ထားတဲ့ `claude -p` ဒါမှမဟုတ် Agent SDK run က Manual mode (config value `default`) နဲ့ စပြီး approval လိုတဲ့ tool call တွေကို ငြင်းပါတယ်။ `--permission-mode` (ဥပမာ `auto` ဒါမှမဟုတ် `acceptEdits`) ဒါမှမဟုတ် `--allowedTools` ကို ပေးပါ။
- `--allowedTools` နဲ့ `--disallowedTools` flag တွေကို ပြန်စစ်ပါ
- Automation အတွက် `--dangerously-skip-permissions` ကို သုံးပါ (သတိထားပြီး)

---

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- **[တရားဝင် CLI Reference](https://code.claude.com/docs/en/cli-reference)** - Command reference အပြည့်အစုံ
- **[Headless Mode Documentation](https://code.claude.com/docs/en/headless)** - အလိုအလျောက် execution
- **[Slash Commands](../01-slash-commands/)** - Claude အတွင်းက custom shortcut တွေ
- **[Memory လမ်းညွှန်](../02-memory/)** - CLAUDE.md ကနေတဆင့် persistent context
- **[MCP Protocol](../05-mcp/)** - ပြင်ပ tool integration တွေ
- **[Advanced Features](../09-advanced-features/)** - Planning mode၊ extended thinking
- **[Subagents လမ်းညွှန်](../04-subagents/)** - လွှဲပေးထားတဲ့ task execution

---

*[Claude How To](../../) လမ်းညွှန် series ရဲ့ အစိတ်အပိုင်း*

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/agent-sdk/agent-loop#turns-and-messages
- https://code.claude.com/docs/en/permission-modes#time-limits-and-denials-in-auto-and-bypasspermissions-modes
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install
- https://code.claude.com/docs/en/model-config#send-no-effort-level
- https://code.claude.com/docs/en/changelog#2-1-311
- https://code.claude.com/docs/en/changelog#2-1-314
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://code.claude.com/docs/en/workflows#set-a-size-guideline
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/env-vars
- https://code.claude.com/docs/en/changelog#2-1-174
- https://code.claude.com/docs/en/changelog#2-1-176
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/settings
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/troubleshooting
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/model-config
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://www.anthropic.com/news/claude-opus-4-8
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.142
- https://github.com/anthropics/claude-code/releases/tag/v2.1.154
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/overview
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/cli-reference.md
- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/fast-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.282
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/settings-reference#ultracode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/permission-modes
- https://github.com/anthropics/claude-code/releases/tag/v2.1.287
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.290
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/cli-reference#cli-commands
- https://code.claude.com/docs/en/remote-control
- https://code.claude.com/docs/en/setup
- https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation
- https://code.claude.com/docs/en/self-hosted-environments-reference
- https://code.claude.com/docs/en/settings-reference#idlecompaction
- https://code.claude.com/docs/en/prompt-caching#compacting-the-conversation
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://github.com/anthropics/claude-code
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/errors#workspace-not-trusted-when-running-claude-ultrareview
- https://code.claude.com/docs/en/ultrareview#trust-the-folder-before-the-review-runs
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/ultrareview#run-ultrareview-non-interactively
- https://code.claude.com/docs/en/settings-reference#axscreenreader
- https://code.claude.com/docs/en/cli-reference#cli-flags
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/mcp#configure-tool-search
- https://code.claude.com/docs/en/mcp#tool-search-through-a-gateway
- https://code.claude.com/docs/en/permission-modes#default-classifier-model
- https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in
- https://code.claude.com/docs/en/prompt-caching#turning-on-fast-mode
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/model-config#model-aliases
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/model-config#work-with-fable
- https://code.claude.com/docs/en/model-config#version-history
- https://code.claude.com/docs/en/model-config#effort-level-of-subagents-and-teammates
- https://code.claude.com/docs/en/fast-mode#use-fast-mode-on-agent-platform
- https://code.claude.com/docs/en/changelog#2-1-322
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/permissions#read-only-commands
- https://code.claude.com/docs/en/agent-view#dispatch-defaults
- https://code.claude.com/docs/en/mcp#mcp-client-runtimes
- https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching
- https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/permissions#wildcard-patterns
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/model-config#which-ids-claude_code_max_context_tokens-applies-to
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
