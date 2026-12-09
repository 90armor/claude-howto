<!-- i18n-source: 04-subagents/README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="subagents---complete-reference-guide"></a>

# Subagent တွေ - Reference လမ်းညွှန် အပြည့်အစုံ

Subagent တွေဆိုတာ Claude Code က task တွေကို လွှဲပေးနိုင်တဲ့ specialized AI assistant တွေ ဖြစ်ပါတယ်။ Subagent တစ်ခုချင်းစီမှာ သီးသန့် ရည်ရွယ်ချက် ရှိပြီး main conversation နဲ့ သီးခြားဖြစ်တဲ့ ကိုယ်ပိုင် context window ကို သုံးကာ သီးသန့် tool တွေနဲ့ custom system prompt ကို configure လုပ်လို့ရပါတယ်။

<a id="table-of-contents"></a>

## မာတိကာ

1. [အကျဉ်းချုပ်](#overview)
2. [အဓိက အကျိုးကျေးဇူးတွေ](#key-benefits)
3. [File တည်နေရာတွေ](#file-locations)
4. [Configuration](#configuration)
5. [Built-in Subagent တွေ](#built-in-subagents)
6. [Subagent တွေကို စီမံခြင်း](#managing-subagents)
7. [Subagent တွေကို သုံးခြင်း](#using-subagents)
8. [Resume လုပ်လို့ရတဲ့ Agent တွေ](#resumable-agents)
9. [Subagent တွေကို Chain လုပ်ခြင်း](#chaining-subagents)
10. [Subagent တွေအတွက် Persistent Memory](#persistent-memory-for-subagents)
11. [Background Subagent တွေ](#background-subagents)
12. [Worktree Isolation](#worktree-isolation)
13. [Forked Subagent တွေ](#forked-subagents)
14. [Spawn လုပ်နိုင်တဲ့ Subagent တွေကို ကန့်သတ်ခြင်း](#restrict-spawnable-subagents)
15. [`claude agents` CLI Command](#claude-agents-cli-command)
16. [Agent Teams (စမ်းသပ်ဆဲ)](#agent-teams-experimental)
17. [Plugin Subagent လုံခြုံရေး](#plugin-subagent-security)
18. [ဖွဲ့စည်းပုံ](#architecture)
19. [Context စီမံခန့်ခွဲမှု](#context-management)
20. [Subagent တွေကို ဘယ်အချိန်သုံးမလဲ](#when-to-use-subagents)
21. [အကောင်းဆုံး လေ့ကျင့်မှုတွေ](#best-practices)
22. [ဒီ Folder ထဲက Subagent နမူနာတွေ](#example-subagents-in-this-folder)
23. [Install လုပ်ဖို့ လမ်းညွှန်ချက်တွေ](#installation-instructions)
24. [File ဖွဲ့စည်းပုံ](#file-structure)
25. [ဆက်စပ် Concept တွေ](#related-concepts)
26. [Observability](#observability)
27. [ထပ်ဆောင်း Resource တွေ](#additional-resources)

---

<a id="overview"></a>

## အကျဉ်းချုပ်

Subagent တွေက Claude Code မှာ task တွေကို လွှဲပြီး execute လုပ်နိုင်အောင် ဒီလို လုပ်ပေးပါတယ်:

- သီးခြား context window တွေနဲ့ **isolated AI assistant** တွေ ဖန်တီးပေးခြင်း
- Specialized ကျွမ်းကျင်မှုအတွက် **customized system prompt** တွေ ပေးခြင်း
- Capability တွေကို ကန့်သတ်ဖို့ **tool access control** ကို ပြဋ္ဌာန်းခြင်း
- ရှုပ်ထွေးတဲ့ task တွေကြောင့် ဖြစ်တဲ့ **context pollution** ကို ကာကွယ်ခြင်း
- Specialized task အများအပြားကို **parallel execution** လုပ်နိုင်စေခြင်း

Subagent တစ်ခုချင်းစီက ကိုယ့် task အတွက် လိုအပ်တဲ့ context ကိုပဲ လက်ခံပြီး အစကနေ သန့်သန့်ရှင်းရှင်း သီးခြား အလုပ်လုပ်ကာ ရလဒ်တွေကို synthesis လုပ်ဖို့ main agent ဆီ ပြန်ပေးပါတယ်။

**Quick Start**: Claude ကို subagent တစ်ခု ဖန်တီးခိုင်းပါ ("create a subagent that reviews security")၊ ဒါမှမဟုတ် `.claude/agents/<name>.md` file ကို တိုက်ရိုက် ထည့်ပါ — အောက်က [Subagent တွေကို စီမံခြင်း](#managing-subagents) ကို ကြည့်ပါ။

> **မှတ်ချက်**: v2.1.198 အရ `/agents` command က interactive creation wizard ကို မဖွင့်တော့ပါဘူး။ Subagent တွေကို Claude ကို ပြောပြီး ဒါမှမဟုတ် `.claude/agents/` file တွေကို တိုက်ရိုက်ပြင်ပြီး ဖန်တီး၊ စီမံပါ။

---

<a id="key-benefits"></a>

## အဓိက အကျိုးကျေးဇူးတွေ

| အကျိုးကျေးဇူး | ဖော်ပြချက် |
|---------|-------------|
| **Context ကို ထိန်းထားခြင်း** | သီးခြား context မှာ အလုပ်လုပ်တာမို့ main conversation ကို မညစ်ညမ်းစေပါ |
| **Specialized ကျွမ်းကျင်မှု** | သီးသန့် ကဏ္ဍတွေအတွက် ညှိထားတာမို့ အောင်မြင်နှုန်း ပိုမြင့်ပါတယ် |
| **ပြန်သုံးနိုင်မှု** | Project မတူတာတွေမှာ သုံးပြီး team တွေနဲ့ share နိုင်ပါတယ် |
| **ပြောင်းလွယ်တဲ့ permission** | Subagent type မတူတာတွေအတွက် tool access level မတူအောင် ထားနိုင်ပါတယ် |
| **Scalability** | Agent အများအပြားက ကဏ္ဍမတူတာတွေကို တပြိုင်နက် အလုပ်လုပ်ပါတယ် |

---

<a id="file-locations"></a>

## File တည်နေရာတွေ

Subagent file တွေကို scope မတူတဲ့ နေရာအများအပြားမှာ သိမ်းနိုင်ပါတယ်:

| Priority | Type | တည်နေရာ | Scope |
|----------|------|----------|-------|
| 1 (အမြင့်ဆုံး) | **Managed** | Managed settings | အဖွဲ့အစည်းတစ်ခုလုံး |
| 2 | **CLI-defined** | `--agents` flag (JSON) ကနေ | Session တစ်ခုတည်း |
| 3 | **Project subagents** | `.claude/agents/` | လက်ရှိ project |
| 4 | **User subagents** | `~/.claude/agents/` | Project အားလုံး |
| 5 (အနိမ့်ဆုံး) | **Plugin agents** | Plugin ရဲ့ `agents/` directory | Plugin တွေကနေ |

နာမည်တူတွေ ရှိရင် priority မြင့်တဲ့ source က ဦးစားပေးခံရပါတယ်။

> **Nested `.claude/` precedence (v2.1.178)**: Agent နာမည်တစ်ခုတည်းကို nested `.claude/agents/` directory အများအပြားမှာ သတ်မှတ်ထားရင် (ဥပမာ package-level `.claude/` folder တွေပါတဲ့ monorepo) **လက်ရှိ working directory နဲ့ အနီးဆုံး definition က အနိုင်ရပါတယ်**။ Nested workflow နဲ့ output-style definition တွေမှာလည်း အနီးဆုံး အနိုင်ရတဲ့ စည်းမျဉ်း အတူတူ သက်ရောက်ပါတယ်။

---

<a id="configuration"></a>

## Configuration

<a id="file-format"></a>

### File Format

Subagent တွေကို YAML frontmatter နဲ့ သတ်မှတ်ပြီး နောက်မှာ markdown နဲ့ system prompt ကို ရေးပါတယ်:

```yaml
---
name: your-sub-agent-name
description: Description of when this subagent should be invoked
tools: tool1, tool2, tool3  # ရွေးချယ် - ချန်ထားရင် tool အားလုံးကို inherit လုပ်ပါတယ်
disallowedTools: tool4  # ရွေးချယ် - ပြတ်ပြတ်သားသား တားထားတဲ့ tool တွေ
model: sonnet  # ရွေးချယ် - sonnet, opus, haiku, ဒါမှမဟုတ် inherit
permissionMode: default  # ရွေးချယ် - permission mode
maxTurns: 20  # ရွေးချယ် - agentic turn တွေကို ကန့်သတ်
skills: skill1, skill2  # ရွေးချယ် - context ထဲ ကြို load လုပ်မယ့် skill တွေ
mcpServers: server1  # ရွေးချယ် - သုံးခွင့်ပေးမယ့် MCP server တွေ
memory: user  # ရွေးချယ် - persistent memory scope (user, project, local)
background: false  # ရွေးချယ် - background task အဖြစ် run
effort: high  # ရွေးချယ် - reasoning effort (low, medium, high, xhigh, max)
isolation: worktree  # ရွေးချယ် - git worktree isolation
initialPrompt: "Start by analyzing the codebase"  # ရွေးချယ် - အလိုအလျောက် submit လုပ်တဲ့ ပထမ turn
experimental:  # ရွေးချယ် - experimental settings block
  cacheTtl: "1h"  # ဒီ subagent အတွက် cache TTL: "5m" ဒါမှမဟုတ် "1h" (v2.1.248+)
hooks:  # ရွေးချယ် - component-scoped hook တွေ
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/security-check.sh"
---

Your subagent's system prompt goes here. This can be multiple paragraphs
and should clearly define the subagent's role, capabilities, and approach
to solving problems.
```

<a id="configuration-fields"></a>

### Configuration Field တွေ

| Field | လိုအပ် | ဖော်ပြချက် |
|-------|----------|-------------|
| `name` | လို | Unique identifier (အသေးစာလုံးနဲ့ hyphen)။ Lookup ကို normalize လုပ်ပါတယ် (အကြီးအသေးနဲ့ separator မခွဲ — အောက်မှာ ကြည့်ပါ)၊ ဒါပေမဲ့ v2.1.218 အရ `:` ပါတဲ့ နာမည်ကို **ငြင်းပါတယ်**: `:` ကို plugin namespacing အတွက် reserve လုပ်ထားပါတယ် |
| `description` | လို | ရည်ရွယ်ချက်ကို သဘာဝဘာသာစကားနဲ့ ဖော်ပြချက်။ အလိုအလျောက် invoke ဖြစ်အောင် အားပေးဖို့ "use PROACTIVELY" ကို ထည့်ပါ |
| `tools` | မလို | သီးသန့် tool တွေရဲ့ comma ခြားထားတဲ့ စာရင်း။ Tool အားလုံး inherit လုပ်ချင်ရင် ချန်ထားပါ။ Agent ကို `claude --agent` နဲ့ main thread အဖြစ် run တဲ့အခါ spawn လုပ်နိုင်တဲ့ subagent တွေကို ကန့်သတ်ဖို့ `Agent(agent_name)` syntax ကို ထောက်ပံ့ပါတယ်၊ subagent အတွင်းမှာတော့ type list ကို လျစ်လျူရှုပါတယ်။ MCP: `mcp__<server>__*` က server တစ်ခုလုံးကို ခွင့်ပြုပါတယ် (v2.1.299+: အဲဒီ server နာမည်အတိအကျကိုပဲ ကိုက်ပါတယ်)။ |
| `disallowedTools` | မလို | Subagent မသုံးရမယ့် tool တွေရဲ့ comma ခြားထားတဲ့ စာရင်း။ နာမည်ထဲမှာ `__` ပါတဲ့ MCP server တွေအတွက်: ဒီမှာ `mcp__reports__*` က `reports__v2` tool အားလုံးကိုပါ တားပါတယ်၊ ဒါကြောင့် `reports` tool တွေကို တစ်ခုချင်း စာရင်းသွင်းပါ၊ `tools` ထဲမှာတော့ အဲဒီလို server ကို `mcp__reports__v2__*` အဖြစ် ခွင့်ပြုပါ |
| `model` | မလို | သုံးမယ့် model: `sonnet`၊ `opus`၊ `haiku`၊ full model ID ဒါမှမဟုတ် `inherit`။ Default က configure လုပ်ထားတဲ့ subagent model ပါ။ Claude က Agent tool ကို ခေါ်တဲ့အခါ `model` ကို ပေးနိုင်ပေမဲ့ alias (`sonnet`၊ `opus`၊ `haiku` ဒါမှမဟုတ် `fable`) အဖြစ်ပဲ ပေးနိုင်ပြီး full model ID ဒါမှမဟုတ် `inherit` မရပါဘူး |
| `permissionMode` | မလို | `default` (Manual mode၊ v2.1.200 ကစပြီး `manual` ကို alias အဖြစ် လက်ခံ)၊ `acceptEdits`၊ `dontAsk`၊ `bypassPermissions`၊ `plan`၊ `auto`။ v2.1.212 အရ Task tool ရဲ့ `mode` invocation parameter ကို deprecate လုပ်ပြီး လျစ်လျူရှုပါတယ် — ဒီမှာ override မလုပ်ရင် subagent တွေက parent session ရဲ့ permission mode ကို default အရ inherit လုပ်ပါတယ်။ Parent က `bypassPermissions`၊ `acceptEdits` ဒါမှမဟုတ် `auto` မှာ run နေရင် subagent ရဲ့ `permissionMode` ကို လျစ်လျူရှုပါတယ်။ Parent က `plan` mode မှာ ရှိရင် `permissionMode` ဘာပဲပြောပြော subagent က plan mode မှာပဲ ရှိနေပါတယ် (agent-team teammate အဖြစ် run တာကလွဲရင်)၊ `dontAsk` ကို set လုပ်ထားရင် plan mode က မေးမယ့် action တွေကို ငြင်းပါတယ် |
| `maxTurns` | မလို | Subagent လုပ်နိုင်တဲ့ agentic turn အများဆုံး အရေအတွက် |
| `skills` | မလို | ကြို load လုပ်မယ့် skill တွေရဲ့ comma ခြားထားတဲ့ စာရင်း။ Startup မှာ skill content အပြည့်ကို subagent ရဲ့ context ထဲ ထည့်ပါတယ်။ **v2.1.133+:** subagent တွေက Skill tool ကနေ project၊ user နဲ့ plugin skill တွေကိုလည်း ရှာတွေ့ပါတယ် — main session နဲ့ catalog အတူတူ ဖြစ်ပြီး ကိုယ်ပိုင် embedded အစုနဲ့ပဲ မကန့်သတ်တော့ပါဘူး။ Skill အများဆုံး 32 ခုကို တစ်ခုစီ တစ်ကြိမ်ပဲ ကြို load လုပ်ပါတယ်၊ Skill tool ရှိတဲ့ subagent က ကျန်တာတွေကို invoke လုပ်နိုင်ဆဲပါ (v2.1.295)။ |
| `mcpServers` | မလို | Subagent ကို သုံးခွင့်ပေးမယ့် MCP server တွေ |
| `hooks` | မလို | ဒီ subagent active ဖြစ်နေတုန်းပဲ run တဲ့ hook တွေ။ Hook event အားလုံးကို ထောက်ပံ့ပါတယ်၊ အသုံးအများဆုံးက `PreToolUse`၊ `PostToolUse`၊ `Stop` (`SubagentStop` အဖြစ် run) |
| `memory` | မလို | Persistent memory directory scope: `user`၊ `project` ဒါမှမဟုတ် `local` |
| `background` | မလို | Subagent တွေက default အရ background မှာ run ပြီးသားပါ (v2.1.198)။ v2.1.302 ကစပြီး desktop app နဲ့ VS Code မှာ main conversation ရဲ့ subagent တွေလည်း background မှာ စပါတယ်။ Fork mode ဖွင့်ထားချိန် (default) မှာ Claude က သူတို့ကို မစောင့်နိုင်ပါဘူး။ `claude -p`၊ Agent SDK၊ desktop app နဲ့ VS Code မှာ subagent ရဲ့ ကိုယ်ပိုင် Agent call တွေကတော့ default အရ foreground မှာ run ပါတယ်။ အမြဲ background *ဖြစ်အောင် အတင်းလုပ်ပြီး* inline execution ကို တားချင်ရင် `true` လို့ set လုပ်ပါ |
| `effort` | မလို | Reasoning effort level: `low`၊ `medium`၊ `high`၊ `xhigh` ဒါမှမဟုတ် `max`။ Session effort level ကို override လုပ်ပြီး ရနိုင်တဲ့ level တွေက model ပေါ် မူတည်ပါတယ်။ Claude က Agent tool ကို ခေါ်တဲ့အခါ `effort` တန်ဖိုးကိုလည်း ပေးနိုင်ပါတယ် (v2.1.292)။ ဘာမှ level မသတ်မှတ်ရင် `CLAUDE_CODE_SUBAGENT_EFFORT` က session ရဲ့ level အစား subagent တွေ run မယ့် level ကို သတ်မှတ်ပါတယ် (v2.1.316)။ Main conversation နဲ့ model မတူတဲ့ subagent က session ရဲ့ level ကို မသုံးပါဘူး: အဲဒီ model ရဲ့ save ထားတဲ့ effort level ဒါမှမဟုတ် default နဲ့ run ပါတယ် (v2.1.317)၊ ဒါကြောင့် ရွေးချင်ရင် ဒီမှာ `effort` ကို set လုပ်ပါ။ |
| `isolation` | မလို | Subagent ကို ကိုယ်ပိုင် git worktree ပေးဖို့ `worktree` လို့ set လုပ်ပါ |
| `initialPrompt` | မလို | Subagent ကို main agent အဖြစ် run တဲ့အခါ အလိုအလျောက် submit လုပ်တဲ့ ပထမ turn |
| `color` | မလို | Task list နဲ့ transcript မှာ subagent အတွက် ပြမယ့် အရောင်။ `red`၊ `blue`၊ `green`၊ `yellow`၊ `purple`၊ `orange`၊ `pink` ဒါမှမဟုတ် `cyan` ကို လက်ခံပါတယ် |
| `experimental` | မလို | Experimental settings block (v2.1.248+)။ `experimental.cacheTtl` က ဒီ subagent အတွက် cache TTL ကို သတ်မှတ်ပါတယ် — `"5m"` ဒါမှမဟုတ် `"1h"` |
| `omitClaudeMd` | မလို | User၊ project နဲ့ local CLAUDE.md file တွေ မပါဘဲ subagent ကို launch လုပ်ဖို့ `true` လို့ set လုပ်ပါ (v2.1.271+)။ Managed subagent တွေကလွဲရင် managed policy file တွေကတော့ load ဖြစ်ဆဲပါ။ `--agent` ဒါမှမဟုတ် `agent` setting နဲ့ agent ကို main session agent အဖြစ် run တဲ့အခါ လျစ်လျူရှုပါတယ်။ `--agents` JSON မှာလည်း လက်ခံပါတယ် |
| `autoCompactWindow` | မလို | ဒီ subagent ရဲ့ context ကို main conversation ရဲ့ window ထက် စောပြီး auto-compact လုပ်ပါတယ် (v2.1.296+၊ `--agents` JSON မှာလည်း လက်ခံ)။ v2.1.312 ကစပြီး အရင်က override မလုပ်နိုင်ခဲ့တဲ့ `CLAUDE_CODE_AUTO_COMPACT_WINDOW` နဲ့ သတ်မှတ်ထားတဲ့ window ကိုလည်း လျှော့ပေးပါတယ်၊ အဲဒီ window ကို ဘယ်တော့မှ မမြှင့်ပါဘူး |

<a id="subagent-model-environment-variables"></a>

#### Subagent Model Environment Variable တွေ

Subagent ဘယ် model ပေါ်မှာ run မလဲဆိုတာကို environment variable နှစ်ခုက သက်ရောက်ပါတယ်:

| Variable | Version | ဖော်ပြချက် |
|----------|---------|-------------|
| `CLAUDE_CODE_SUBAGENT_MODEL` | — | Subagent တွေအတွက် သုံးမယ့် model ကို သတ်မှတ်ပါတယ် |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | v2.1.257+ | Subagent ရဲ့ frontmatter `model:` ထက် subagent model ကို အတင်းသုံးစေဖို့ `1` လို့ set လုပ်ပါ |

> **v2.1.251 မှာ precedence ပြောင်းခဲ့တယ်**: အဲဒီ release မတိုင်ခင်က `CLAUDE_CODE_SUBAGENT_MODEL` က ဦးစားပေးပြီး agent frontmatter ကို — `model: inherit` အပါအဝင် — override လုပ်ခဲ့ပါတယ်။ v2.1.251 ကစပြီး subagent ရဲ့ ကိုယ်ပိုင် `model:` frontmatter က အနိုင်ရပါတယ်။ Environment variable က frontmatter ကို ပြန် override လုပ်စေချင်ရင် (ဥပမာ evaluation run တစ်ခုလုံးကို model တစ်ခုတည်းမှာ ချိတ်ထားချင်ရင်) `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) ကို set လုပ်ပါ။

<a id="main-thread-agent-frontmatter-honoring-v21117v21119"></a>

### Main-Thread Agent မှာ Frontmatter ကို လိုက်နာခြင်း (v2.1.117+/v2.1.119+)

Agent ကို main-thread agent အဖြစ် invoke လုပ်တဲ့အခါ (`claude --agent <name>` ဒါမှမဟုတ် `--print` mode ကနေ) ဒီ frontmatter field တွေကို လိုက်နာပါတယ်:

| Field | Version | မှတ်ချက် |
|-------|---------|-------|
| `mcpServers` | v2.1.117+ | `claude --agent <name>` နဲ့ agent ကို main-thread agent အဖြစ် invoke လုပ်တဲ့အခါ load လုပ်ပါတယ် |
| `permissionMode` | v2.1.119+ | `--agent <name>` ကနေ built-in agent တွေအတွက် လိုက်နာပါတယ် |
| `tools` / `disallowedTools` | v2.1.119+ | `--print` mode (non-interactive/scripted အသုံးပြုမှု) မှာ လိုက်နာပါတယ် |

**နမူနာ — `mcpServers` နဲ့ `permissionMode` ပါတဲ့ agent:**

```yaml
---
name: secure-researcher
description: Research agent with scoped MCP access and restricted permissions
permissionMode: acceptEdits
mcpServers:
  notion:
    type: http
    url: https://mcp.notion.com/mcp
  github:
    type: http
    url: https://api.githubcopilot.com/mcp/
    headers:
      Authorization: "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
tools: Read, Grep, Glob
---

You are a research agent. You may query Notion and GitHub through the
configured MCP servers, and read local files, but you cannot write or
execute commands outside of accepted edits.
```

ဒီလို run ပါ:

```bash
claude --agent secure-researcher
```

<a id="tool-configuration-options"></a>

### Tool Configuration ရွေးစရာတွေ

**ရွေးစရာ 1: Tool အားလုံးကို Inherit လုပ်ခြင်း (field ကို ချန်ထားပါ)**
```yaml
---
name: full-access-agent
description: Agent with all available tools
---
```

**ရွေးစရာ 2: Tool တစ်ခုချင်းစီကို သတ်မှတ်ခြင်း**
```yaml
---
name: limited-agent
description: Agent with specific tools only
tools: Read, Grep, Glob, Bash
---
```

> **Glob/Grep အကြောင်း မှတ်ချက် (v2.1.113+):** Native macOS/Linux build တွေမှာ Glob နဲ့ Grep ကို သီးခြား tool အဖြစ် မဟုတ်ဘဲ Bash tool ကနေ `bfs`/`ugrep` အဖြစ် ပေးပါတယ်။ Windows နဲ့ npm-JS build တွေမှာတော့ standalone tool အဖြစ် ဆက်ပေးထားပါတယ်။ ရေးသူတွေက `allowedTools` ထဲမှာ Glob/Grep ကို ဆက်ကိုးကားလို့ရပြီး backend substitution က မမြင်ရအောင် ဖြစ်ပါတယ်။

**ရွေးစရာ 3: အခြေအနေအလိုက် Tool Access**
```yaml
---
name: conditional-agent
description: Agent with filtered tool access
tools: Read, Bash(npm:*), Bash(test:*)
---
```

<a id="cli-based-configuration"></a>

### CLI အခြေပြု Configuration

`--agents` flag ကို JSON format နဲ့ သုံးပြီး session တစ်ခုတည်းအတွက် subagent တွေကို သတ်မှတ်ပါ:

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  }
}'
```

**`--agents` flag အတွက် JSON Format:**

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

> **မှတ်ချက်**: v2.1.243 ကစပြီး `--agents` က invalid JSON ဒါမှမဟုတ် invalid agent definition တွေကို တိတ်တိတ်လေး လျစ်လျူမရှုတော့ပါဘူး — `--mcp-config` ရဲ့ အပြုအမူနဲ့ ကိုက်ညီအောင် Claude Code က ရှင်းလင်းတဲ့ error နဲ့ ထွက်ပါတယ်။

**Agent Definition တွေရဲ့ Priority:**

Agent definition တွေကို ဒီ priority အစဉ်အတိုင်း load လုပ်ပါတယ် (ပထမ ကိုက်တာက အနိုင်ရ):
1. **Managed** - managed settings (အဖွဲ့အစည်းတစ်ခုလုံး)
2. **CLI-defined** - `--agents` flag (session တစ်ခုတည်း၊ JSON)
3. **Project-level** - `.claude/agents/` (လက်ရှိ project)
4. **User-level** - `~/.claude/agents/` (project အားလုံး)
5. **Plugin-level** - Plugin ရဲ့ `agents/` directory

ဒါကြောင့် CLI definition တွေက session တစ်ခုအတွက် project၊ user နဲ့ plugin definition တွေကို override လုပ်နိုင်ပါတယ်၊ managed definition တွေကတော့ ဦးစားပေးခံရဆဲပါ။

---

<a id="built-in-subagents"></a>

## Built-in Subagent တွေ

Claude Code မှာ အမြဲသုံးလို့ရတဲ့ built-in subagent အများအပြား ပါပါတယ်:

| Agent | Model | ရည်ရွယ်ချက် |
|-------|-------|---------|
| **general-purpose** | Inherit | ရှုပ်ထွေးပြီး အဆင့်များစွာပါတဲ့ task တွေ |
| **Plan** | Inherit | Plan mode အတွက် research |
| **Explore** | Inherit (Opus မှာ ကန့်သတ်) | Read-only codebase exploration (quick/medium/very thorough) |
| **claude** | Inherit | ပိုသီးသန့်တဲ့ agent နဲ့ မကိုက်တဲ့ task တွေအတွက် catch-all၊ subagent တွေ သုံးလို့ရတဲ့ tool အားလုံး ရှိပါတယ်။ Dispatch လုပ်တဲ့ background session ရဲ့ default agent လည်း ဖြစ်ပါတယ် |
| **statusline-setup** | Sonnet | Status line ကို configure လုပ်ဖို့ `/statusline` ကို သုံးတဲ့အခါ run ပါတယ် |
| **claude-code-guide** | Haiku | Claude Code feature တွေအကြောင်း မေးခွန်းတွေကို ဖြေပါတယ် |

<a id="general-purpose-subagent"></a>

### General-Purpose Subagent

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Parent ကနေ inherit |
| **Tools** | Tool အားလုံး |
| **Purpose** | ရှုပ်ထွေးတဲ့ research task တွေ၊ အဆင့်များစွာ ပါတဲ့ လုပ်ဆောင်ချက်တွေ၊ code ပြင်ဆင်မှုတွေ |

**ဘယ်အချိန်သုံးသလဲ**: ရှုပ်ထွေးတဲ့ reasoning နဲ့ exploration ရော ပြင်ဆင်မှုပါ လိုတဲ့ task တွေ။

<a id="plan-subagent"></a>

### Plan Subagent

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Parent ကနေ inherit |
| **Tools** | Read, Glob, Grep, Bash |
| **Purpose** | Codebase ကို research လုပ်ဖို့ plan mode မှာ အလိုအလျောက် သုံးပါတယ် |

**ဘယ်အချိန်သုံးသလဲ**: Plan မတင်ပြခင် Claude က codebase ကို နားလည်ဖို့ လိုတဲ့အခါ။

<a id="explore-subagent"></a>

### Explore Subagent

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Session model ကို inherit လုပ်ပြီး Opus မှာ ကန့်သတ်ပါတယ် (v2.1.198)။ မြန်ပြီး သက်သာအောင် `model: haiku` လို့ set လုပ်ပါ |
| **Mode** | တင်းကျပ်စွာ read-only |
| **Tools** | Glob, Grep, Read, Bash (read-only command တွေပဲ) |
| **Purpose** | မြန်ဆန်တဲ့ codebase ရှာဖွေမှုနဲ့ analysis |

**ဘယ်အချိန်သုံးသလဲ**: ပြောင်းလဲမှု မလုပ်ဘဲ code ကို ရှာ/နားလည်တဲ့အခါ။

**Thoroughness Level တွေ** - Exploration ရဲ့ အနက်ကို သတ်မှတ်ပါ:
- **"quick"** - အနည်းဆုံး exploration နဲ့ မြန်ဆန်တဲ့ ရှာဖွေမှု၊ သီးသန့် pattern တွေ ရှာဖို့ ကောင်းပါတယ်
- **"medium"** - အလယ်အလတ် exploration၊ မြန်နှုန်းနဲ့ စေ့စပ်မှု ချိန်ခွင်လျှာညီ၊ default နည်းလမ်း
- **"very thorough"** - နေရာအများအပြားနဲ့ naming convention အမျိုးမျိုးကို ခြုံငုံတဲ့ analysis အပြည့်အစုံ၊ ကြာနိုင်ပါတယ်

<a id="claude-subagent"></a>

### Claude Subagent

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Parent ကနေ inherit |
| **Tools** | Subagent တွေ သုံးလို့ရတဲ့ tool အားလုံး |
| **Purpose** | ပိုသီးသန့်တဲ့ agent နဲ့ မကိုက်တဲ့ task တွေအတွက် catch-all agent |

**ဘယ်အချိန်သုံးသလဲ**: Task က ပိုသီးသန့်တဲ့ built-in agent နဲ့ မကိုက်တဲ့အခါ။ Dispatch လုပ်တဲ့ background session ရဲ့ default agent လည်း ဖြစ်ပြီး ဘယ် permission mode နဲ့ စမလဲဆိုတာက အဲဒီ session ကို ဘယ်လို စတင်ခဲ့လဲ ပေါ် မူတည်ပါတယ်။

<a id="statusline-setup-subagent"></a>

### Statusline Setup Subagent

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Sonnet |
| **Tools** | Read, Write, Bash |
| **Purpose** | Claude Code status line display ကို configure လုပ်ပါတယ် |

**ဘယ်အချိန်သုံးသလဲ**: Status line ကို setup ဒါမှမဟုတ် customize လုပ်တဲ့အခါ။

<a id="claude-code-guide-subagent-claude-code-guide"></a>

### Claude Code Guide Subagent (`claude-code-guide`)

| Property | တန်ဖိုး |
|----------|-------|
| **Model** | Haiku (မြန်ပြီး latency နည်း) |
| **Tools** | Read-only |
| **Purpose** | Claude Code feature တွေနဲ့ အသုံးပြုပုံအကြောင်း မေးခွန်းတွေကို ဖြေပါတယ် |

**ဘယ်အချိန်သုံးသလဲ**: Claude Code ဘယ်လို အလုပ်လုပ်လဲ ဒါမှမဟုတ် သီးသန့် feature တွေကို ဘယ်လိုသုံးလဲ user တွေ မေးတဲ့အခါ။

---

<a id="managing-subagents"></a>

## Subagent တွေကို စီမံခြင်း

<a id="ask-claude-recommended"></a>

### Claude ကို မေးခြင်း (အကြံပြု)

Subagent ကို ဖန်တီး ဒါမှမဟုတ် စီမံဖို့ အလွယ်ဆုံးနည်းက Claude ကို တိုက်ရိုက် ပြောတာပါ:

```text
Create a subagent that reviews code for security vulnerabilities.
```

Claude က သင့်တော်တဲ့ frontmatter (tools၊ model၊ description) ကို ရွေးပြီး `.claude/agents/<name>.md` file ကို ရေးပေးပါတယ်။ ပြီးရင် file ကို ကိုယ်တိုင် ပြင်နိုင်သလို Claude ကို ချိန်ညှိခိုင်းလည်း ရပါတယ်။

> **မှတ်ချက်**: `/agents` command က interactive creation wizard ကို မဖွင့်တော့ပါဘူး (v2.1.198 မှာ ဖယ်ရှားခဲ့)။ အခု Claude ကို မေးဖို့ ဒါမှမဟုတ် `.claude/agents/` file တွေကို တိုက်ရိုက်ပြင်ဖို့ ညွှန်ပြပါတယ်။

<a id="direct-file-management"></a>

### File တွေကို တိုက်ရိုက် စီမံခြင်း

```bash
# Project subagent တစ်ခု ဖန်တီးပါ
mkdir -p .claude/agents
cat > .claude/agents/test-runner.md << 'EOF'
---
name: test-runner
description: Use proactively to run tests and fix failures
---

You are a test automation expert. When you see code changes, proactively
run the appropriate tests. If tests fail, analyze the failures and fix
them while preserving the original test intent.
EOF

# User subagent တစ်ခု ဖန်တီးပါ (project အားလုံးမှာ သုံးလို့ရ)
mkdir -p ~/.claude/agents
```

---

<a id="using-subagents"></a>

## Subagent တွေကို သုံးခြင်း

<a id="automatic-delegation"></a>

### အလိုအလျောက် လွှဲပေးခြင်း

Claude က ဒီအချက်တွေကို အခြေခံပြီး task တွေကို ကိုယ်တိုင် လွှဲပေးပါတယ်:
- ကိုယ့်တောင်းဆိုမှုထဲက task ဖော်ပြချက်
- Subagent configuration တွေထဲက `description` field
- လက်ရှိ context နဲ့ သုံးလို့ရတဲ့ tool တွေ

ကိုယ်တိုင် အသုံးပြုမှုကို အားပေးဖို့ `description` field ထဲမှာ "use PROACTIVELY" ဒါမှမဟုတ် "MUST BE USED" ကို ထည့်ပါ:

```yaml
---
name: code-reviewer
description: Expert code review specialist. Use PROACTIVELY after writing or modifying code.
---
```

<a id="explicit-invocation"></a>

### ပြတ်ပြတ်သားသား Invoke လုပ်ခြင်း

သီးသန့် subagent တစ်ခုကို ပြတ်ပြတ်သားသား တောင်းဆိုနိုင်ပါတယ်:

```
> Use the test-runner subagent to fix failing tests
> Have the code-reviewer subagent look at my recent changes
> Ask the debugger subagent to investigate this error
```

> **အကြီးအသေးနဲ့ separator မခွဲတဲ့ `subagent_type` matching (v2.1.140)**: `subagent_type` (`Agent` tool call တွေ ဒါမှမဟုတ် `--agent` flag တွေထဲက) ကို အကြီးအသေး မခွဲဘဲ ကိုက်ပြီး separator ပုံစံကိုလည်း လျစ်လျူရှုပါတယ် — `code-reviewer`၊ `Code Reviewer` နဲ့ `code_reviewer` အားလုံး agent တစ်ခုတည်းကို ညွှန်းပါတယ်။ စာလုံးအကြီးအသေး အနည်းငယ် ကွာရုံနဲ့ default agent ဆီ တိတ်တိတ်လေး ပြန်သွားတဲ့ ကြာရှည်ခဲ့တဲ့ ထောင်ချောက်ကို ဒါက ဖယ်ရှားပေးပါတယ်။

<a id="-mention-invocation"></a>

### @-Mention နဲ့ Invoke လုပ်ခြင်း

သီးသန့် subagent ကို သေချာ invoke လုပ်စေဖို့ `@` prefix ကို သုံးပါ (automatic delegation heuristics ကို ကျော်ပါတယ်):

```
> @"code-reviewer (agent)" review the auth module
```

<a id="session-wide-agent"></a>

### Session တစ်ခုလုံးအတွက် Agent

Session တစ်ခုလုံးကို သီးသန့် agent တစ်ခုကို main agent အဖြစ် သုံးပြီး run ပါ:

```bash
# CLI flag ကနေ
claude --agent code-reviewer

# settings.json ကနေ
{
  "agent": "code-reviewer"
}
```

<a id="listing-available-agents"></a>

### သုံးလို့ရတဲ့ Agent တွေကို စာရင်းပြခြင်း

ဘယ် subagent တွေ configure လုပ်ထားလဲ သိချင်ရင် Claude ကို မေးပါ၊ ဒါမှမဟုတ် `.claude/agents/` နဲ့ `~/.claude/agents/` ကို ကြည့်ပါ။ (`claude agents` က မသက်ဆိုင်ပါဘူး: background session တွေအတွက် agent view ကို ဖွင့်တာပါ — [CLI](../10-cli/README.md#agent-view-claude-agents-v21139) ကို ကြည့်ပါ။)

---

<a id="resumable-agents"></a>

## Resume လုပ်လို့ရတဲ့ Agent တွေ

Subagent တွေက context အပြည့်ကို ထိန်းထားပြီး အရင် conversation တွေကို ဆက်လုပ်နိုင်ပါတယ်:

```bash
# ပထမ invocation
> Use the code-analyzer agent to start reviewing the authentication module
# agentId: "abc123" ကို ပြန်ပေးပါတယ်

# နောက်မှ agent ကို resume လုပ်ပါ
> Resume agent abc123 and now analyze the authorization logic as well
```

**အသုံးပြုမှုတွေ**:
- Session အများအပြားကြား ကြာရှည်တဲ့ research
- Context မဆုံးရှုံးဘဲ ထပ်ခါထပ်ခါ ပြုပြင်ခြင်း
- Context ကို ထိန်းထားတဲ့ အဆင့်များစွာ ပါတဲ့ workflow တွေ

---

<a id="chaining-subagents"></a>

## Subagent တွေကို Chain လုပ်ခြင်း

Subagent အများအပြားကို အစဉ်လိုက် execute လုပ်ပါ:

```bash
> First use the code-analyzer subagent to find performance issues,
  then use the optimizer subagent to fix them
```

ဒါက subagent တစ်ခုရဲ့ output ကို နောက်တစ်ခုဆီ ပို့တဲ့ ရှုပ်ထွေးတဲ့ workflow တွေကို ဖြစ်စေပါတယ်။

---

<a id="persistent-memory-for-subagents"></a>

## Subagent တွေအတွက် Persistent Memory

`memory` field က subagent တွေကို conversation တွေကြားမှာ ဆက်ရှိနေတဲ့ persistent directory ပေးပါတယ်။ ဒါကြောင့် subagent တွေက session တွေကြား ဆက်ရှိနေတဲ့ note၊ ရှာတွေ့ချက်နဲ့ context တွေကို သိမ်းပြီး အချိန်နဲ့အမျှ အသိပညာ တည်ဆောက်နိုင်ပါတယ်။

<a id="memory-scopes"></a>

### Memory Scope တွေ

| Scope | Directory | အသုံးပြုမှု |
|-------|-----------|----------|
| `user` | `~/.claude/agent-memory/<name>/` | Project အားလုံးကြား ကိုယ်ပိုင် note နဲ့ preference တွေ |
| `project` | `.claude/agent-memory/<name>/` | Team နဲ့ share လုပ်တဲ့ project-specific အသိပညာ |
| `local` | `.claude/agent-memory-local/<name>/` | Version control ထဲ commit မလုပ်တဲ့ local project အသိပညာ |

<a id="how-it-works"></a>

### ဘယ်လို အလုပ်လုပ်သလဲ

- Memory directory ထဲက `MEMORY.md` ရဲ့ ပထမ line 200 ကို subagent ရဲ့ system prompt ထဲ အလိုအလျောက် load လုပ်ပါတယ်
- Subagent က ကိုယ့် memory file တွေကို စီမံနိုင်အောင် `Read`၊ `Write` နဲ့ `Edit` tool တွေကို အလိုအလျောက် ဖွင့်ပေးပါတယ်
- Subagent က လိုအပ်သလို memory directory ထဲမှာ အပို file တွေ ဖန်တီးနိုင်ပါတယ်

<a id="example-configuration"></a>

### Configuration နမူနာ

```yaml
---
name: researcher
description: Research assistant that keeps findings in persistent memory across sessions
memory: user
---

You are a research assistant. Use your memory directory to store findings,
track progress across sessions, and build up knowledge over time.

Check your MEMORY.md file at the start of each session to recall previous context.
```

```mermaid
graph LR
    A["Subagent<br/>Session 1"] -->|writes| M["MEMORY.md<br/>(persistent)"]
    M -->|loads into| B["Subagent<br/>Session 2"]
    B -->|updates| M
    M -->|loads into| C["Subagent<br/>Session 3"]

    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#e1f5fe,stroke:#333,color:#333
    style M fill:#f3e5f5,stroke:#333,color:#333
```

---

<a id="background-subagents"></a>

## Background Subagent တွေ

Subagent တွေက default အရ background မှာ run ပါတယ် (v2.1.198)။ v2.1.302 ကစပြီး desktop app နဲ့ VS Code မှာ main conversation ရဲ့ subagent တွေလည်း background မှာ စပါတယ်။ Fork mode ဖွင့်ထားချိန် (default) မှာ Claude က သူတို့ကို မစောင့်နိုင်ပါဘူး။ `claude -p`၊ Agent SDK၊ desktop app နဲ့ VS Code မှာ subagent ရဲ့ ကိုယ်ပိုင် Agent call တွေကတော့ default အရ foreground မှာ run ပါတယ်။ Subagent run နေတုန်း Claude က main conversation မှာ ဆက်အလုပ်လုပ်ပြီး ပြီးသွားတဲ့အခါ အကြောင်းကြားခံရတာမို့ ဆက်မလုပ်ခင် subagent ပြန်လာတာကို စောင့်စရာ မလိုတော့ပါဘူး။ Background subagent ရဲ့ shell command က 3 မိနစ်ကြာပြီးနောက် run နေဆဲဆိုရင် background ကို ရွှေ့တာမို့ run နေတုန်း prompt cache သက်တမ်း မကုန်ပါဘူး (v2.1.318)။ Run နေတဲ့ background subagent ဆီ `SendMessage` ပို့ရင် သူ run နေတဲ့ command ကို မရပ်ဘဲ background ကို ရွှေ့တာမို့ message က ပိုစောရောက်ပါတယ် (v2.1.317)။ VS Code (v2.1.304+) မှာ background subagent က အဆင့်တိုင်းကို chat ထဲ stream မလုပ်ဘဲ Agent card အောက်မှာ status line တစ်ကြောင်းအဖြစ် ပြပါတယ်၊ tool call တွေနဲ့ transcript ကို ကြည့်ဖို့ `/tasks` ကို ဖွင့်ပြီး နှိပ်ပါ။

<a id="configuration-1"></a>

### Configuration

Background က default ဖြစ်ပြီးသားမို့ frontmatter ထဲက `background: true` က subagent ကို အမြဲ background မှာ run *အောင် အတင်းလုပ်ပြီး* inline run တာကို တားပါတယ်:

```yaml
---
name: long-runner
background: true
description: Performs long-running analysis tasks in the background
---
```

<a id="keyboard-shortcuts"></a>

### Keyboard Shortcut တွေ

| Shortcut | လုပ်ဆောင်ချက် |
|----------|--------|
| `Ctrl+B` | လက်ရှိ run နေတဲ့ subagent task ကို background ပို့ပါတယ် |
| `Ctrl+X` `Ctrl+K` | Run နေတဲ့ background subagent အားလုံးကို ရပ်ပါတယ် (အတည်ပြုဖို့ 3 စက္ကန့်အတွင်း နှစ်ခါနှိပ်ပါ၊ ဒါက `Ctrl+F` ကို အစားထိုးခဲ့ပါတယ်) |

<a id="disabling-background-tasks"></a>

### Background Task တွေကို ပိတ်ခြင်း

Background task support ကို လုံးဝ ပိတ်ဖို့ environment variable ကို set လုပ်ပါ:

```bash
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
```

<a id="let-claude-wait-for-a-subagent"></a>

### Claude ကို Subagent တစ်ခုကို စောင့်ခိုင်းခြင်း

ဘာမှ configure မလုပ်ထားရင် main conversation ကနေ Claude spawn လုပ်တဲ့ subagent က background မှာ စပါတယ်။ `claude -p` နဲ့ Agent SDK မှာတော့ Claude က ကိုယ်ပိုင် ဆုံးဖြတ်ချက်နဲ့ ဒါမှမဟုတ် ကိုယ်တောင်းတဲ့အခါ တစ်ခုကို စောင့်နိုင်ဆဲပါ။ Interactive terminal၊ VS Code ဒါမှမဟုတ် desktop session မှာတော့ fork mode ကို ပိတ်မှသာ Claude က စောင့်နိုင်ပါတယ် (v2.1.302+):

```json
{
  "env": {
    "CLAUDE_CODE_FORK_SUBAGENT": "0"
  }
}
```

`claude` ကို ပြန်စပါ (ဒါမှမဟုတ် VS Code conversation အသစ် ဖွင့်ပါ)၊ ပြီးရင် ဥပမာ "run the reviewer subagent and wait for its report" လို့ တောင်းပါ။ `Ctrl+B` က စောင့်နေတာကို background ပို့ဆဲပါ။ အစား `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` ကို set လုပ်ရင် Claude က subagent တိုင်းကို စောင့်ပြီး background command တွေကိုလည်း ပိတ်ပါတယ်။

---

<a id="worktree-isolation"></a>

## Worktree Isolation

`isolation: worktree` setting က subagent ကို ကိုယ်ပိုင် git worktree ပေးတာမို့ main working tree ကို မထိခိုက်ဘဲ သီးခြား ပြောင်းလဲမှုတွေ လုပ်နိုင်ပါတယ်။

<a id="configuration-2"></a>

### Configuration

```yaml
---
name: feature-builder
isolation: worktree
description: Implements features in an isolated git worktree
tools: Read, Write, Edit, Bash, Grep, Glob
---
```

<a id="how-it-works-1"></a>

### ဘယ်လို အလုပ်လုပ်သလဲ

```mermaid
graph TB
    Main["Main Working Tree"] -->|spawns| Sub["Subagent with<br/>Isolated Worktree"]
    Sub -->|makes changes in| WT["Separate Git<br/>Worktree + Branch"]
    WT -->|no changes| Clean["Auto-cleaned"]
    WT -->|has changes| Return["Returns worktree<br/>path and branch"]

    style Main fill:#e1f5fe,stroke:#333,color:#333
    style Sub fill:#f3e5f5,stroke:#333,color:#333
    style WT fill:#e8f5e9,stroke:#333,color:#333
    style Clean fill:#fff3e0,stroke:#333,color:#333
    style Return fill:#fff3e0,stroke:#333,color:#333
```

- Subagent က သီးခြား branch ပေါ်က ကိုယ်ပိုင် git worktree မှာ အလုပ်လုပ်ပါတယ်
- Subagent က ဘာမှ မပြောင်းရင် worktree ကို အလိုအလျောက် ရှင်းပစ်ပါတယ်
- ပြောင်းလဲမှုတွေ ရှိရင် review ဒါမှမဟုတ် merge လုပ်ဖို့ worktree path နဲ့ branch နာမည်ကို main agent ဆီ ပြန်ပေးပါတယ်

---

<a id="forked-subagents"></a>

## Forked Subagent တွေ

Forked subagent က အစကနေ သန့်သန့်ရှင်းရှင်း မစဘဲ fork လုပ်တဲ့အချိန်က parent ရဲ့ conversation တစ်ခုလုံး — system prompt၊ tool တွေ၊ model၊ message history နဲ့ prompt cache — ကို inherit လုပ်ပါတယ်။ ဒါက ဒီအထိ လုပ်ခဲ့တဲ့ အလုပ်ကို မဆုံးရှုံးဘဲ အခြားလမ်းကြောင်းတွေကို စူးစမ်းဖို့ အသုံးဝင်ပါတယ်။

> **ရနိုင်မှု**: v2.1.117 မှာ GA ဖြစ်ခဲ့ပါတယ်။ **v2.1.232 ကစပြီး interactive session တွေမှာ fork mode ကို default အရ ဖွင့်ထားပါတယ်** — first-party ဖြစ်ဖြစ် မဖြစ်ဖြစ် build တိုင်းမှာ။ v2.1.302 ကစပြီး non-interactive mode (`claude -p`)၊ Agent SDK၊ desktop app နဲ့ VS Code မှာလည်း default အရ ဖွင့်ထားပါတယ်၊ `claude mcp serve` ကတော့ fork subagent တွေကို ဘယ်တော့မှ မပေးပါဘူး။ v2.1.232 ထက်ဟောင်းတဲ့ Claude Code မှာ ဖွင့်ချင်ရင် `CLAUDE_CODE_FORK_SUBAGENT=1` ကို set လုပ်ပါ။

> **Fork-mode subagent တွေက background မှာ run ပါတယ်။** Fork mode ဖွင့်ထားတဲ့နေရာ — v2.1.302 ကစပြီး default အရ နေရာတိုင်း — မှာ Claude Code က forked ဖြစ်ဖြစ် non-forked ဖြစ်ဖြစ် subagent ကို background မှာ run ပါတယ်။ ဒါကြောင့် interactive terminal၊ VS Code ဒါမှမဟုတ် desktop session မှာ Claude က subagent ကို မစောင့်နိုင်ပါဘူး၊ စောင့်စေချင်ရင် fork mode ကို ပိတ်ပါ ([Claude ကို Subagent တစ်ခုကို စောင့်ခိုင်းခြင်း](#let-claude-wait-for-a-subagent) ကို ကြည့်ပါ)။

<a id="configuration-3"></a>

### Configuration

Fork ကို agent file ထဲမှာ သတ်မှတ်စရာ မလိုပါဘူး။ Claude က Agent tool ကနေ `subagent_type: "fork"` နဲ့ စတင်ပါတယ်၊ ဒါမှမဟုတ် `/subtask <task>` (v2.1.212+) နဲ့ ကိုယ်တိုင် စတင်နိုင်ပါတယ်:

```text
/subtask Explore an alternative implementation path and report the trade-offs
```

Fork က နောက်ထပ် fork တွေကို spawn မလုပ်နိုင်ပါဘူး။ Fork တွေကို block လုပ်ချင်ရင် deny rule `Agent(fork)` ကို ထည့်ပါ:

```json
{
  "permissions": {
    "deny": ["Agent(fork)"]
  }
}
```

> **မှတ်ချက်**: `context: fork` က subagent field မဟုတ်ဘဲ **skill** frontmatter field ([Skills](../03-skills/README.md) ကို ကြည့်ပါ) ဖြစ်ပါတယ်။ Claude Code က agent definition ထဲက မသိတဲ့ field တွေကို တိတ်တိတ်လေး လျစ်လျူရှုပါတယ်။

<a id="enabling-fork-mode-explicitly"></a>

### Fork Mode ကို ပြတ်ပြတ်သားသား ဖွင့်ခြင်း

Fork mode ကို နေရာတိုင်းမှာ ပိတ်ဖို့ `CLAUDE_CODE_FORK_SUBAGENT=0` ကို set လုပ်ပါ။ v2.1.302 မတိုင်ခင် version တွေမှာ `claude -p` နဲ့ Agent SDK မှာ fork တွေ ဖွင့်ဖို့ `1` လို့ set လုပ်ပါ။

```bash
export CLAUDE_CODE_FORK_SUBAGENT=0
claude
```

<a id="when-to-use-fork-vs-clean-context"></a>

### Fork နဲ့ Clean Context ကို ဘယ်အချိန်သုံးမလဲ

| အခြေအနေ | Fork (`subagent_type: "fork"`) | Clean context (default) |
|----------|-----------------|-------------------------|
| အခြား implementation တွေကို စူးစမ်းခြင်း | သုံး | မသုံး (context ဆုံးရှုံးမယ်) |
| ရှိပြီးသား context နဲ့ ကြာရှည်တဲ့ research | သုံး | မသုံး |
| သီးခြား specialized task | မသုံး | သုံး |
| Context pollution ကို ရှောင်ခြင်း | မသုံး | သုံး |

---

<a id="restrict-spawnable-subagents"></a>

## Spawn လုပ်နိုင်တဲ့ Subagent တွေကို ကန့်သတ်ခြင်း

`tools` field ထဲမှာ `Agent(agent_type)` syntax ကို သုံးပြီး `claude --agent` နဲ့ main thread အဖြစ် run နေတဲ့ agent က ဘယ် subagent တွေကို spawn ခွင့်ရှိလဲ ထိန်းချုပ်နိုင်ပါတယ်။ ဒါက delegation အတွက် သီးသန့် subagent တွေကို allowlist လုပ်နိုင်တဲ့နည်း ဖြစ်ပါတယ်။ Subagent definition ထဲမှာတော့ ကွင်းထဲက type list ကို လျစ်လျူရှုပါတယ်။

> **မှတ်ချက်**: v2.1.63 မှာ `Task` tool ကို `Agent` လို့ နာမည်ပြောင်းခဲ့ပါတယ်။ ရှိပြီးသား `Task(...)` reference တွေက alias အဖြစ် အလုပ်လုပ်ဆဲပါ။

<a id="example"></a>

### နမူနာ

```yaml
---
name: coordinator
description: Coordinates work between specialized agents
tools: Agent(worker, researcher), Read, Bash
---

You are a coordinator agent. You can delegate work to the "worker" and
"researcher" subagents only. Use Read and Bash for your own exploration.
```

ဒီနမူနာမှာ `claude --agent coordinator` ကို run တဲ့အခါ main thread က `worker` နဲ့ `researcher` subagent တွေကိုပဲ spawn လုပ်နိုင်ပါတယ်။ တခြားနေရာမှာ သတ်မှတ်ထားရင်တောင် တခြား subagent တွေကို spawn မလုပ်နိုင်ပါဘူး။ `coordinator` ကို subagent အဖြစ် run ရင်တော့ type list ကို လျစ်လျူရှုပါတယ်။

---

<a id="claude-agents-cli-command"></a>

## `claude agents` CLI Command

`claude agents` က **agent view** (v2.1.139+) ကို ဖွင့်ပါတယ်: ကိုယ့် background session တွေကို state အလိုက် စုထားတဲ့ full-screen list ပါ။ Configure လုပ်ထားတဲ့ subagent definition တွေကို စာရင်းမပြပါဘူး၊ session state ကို script နဲ့ သုံးချင်ရင် `claude agents --json` ကို သုံးပါ။

```bash
claude agents
claude agents --json
```

Configure လုပ်ထားတဲ့ subagent တွေက `.claude/agents/` (project) နဲ့ `~/.claude/agents/` (user) မှာ ရှိပါတယ်။

---

<a id="agent-teams-experimental"></a>

## Agent Teams (စမ်းသပ်ဆဲ)

Agent Teams က ရှုပ်ထွေးတဲ့ task တွေပေါ် အတူတကွ အလုပ်လုပ်တဲ့ Claude Code instance အများအပြားကို ညှိနှိုင်းပေးပါတယ်။ Subagent တွေ (ရလဒ်ပြန်ပေးတဲ့ လွှဲထားတဲ့ subtask တွေ) နဲ့ မတူဘဲ teammate တွေက ကိုယ်ပိုင် context window တွေနဲ့ သီးခြား အလုပ်လုပ်ပြီး shared mailbox system ကနေ တစ်ယောက်ကိုတစ်ယောက် တိုက်ရိုက် message ပို့နိုင်ပါတယ်။

> **Official Documentation**: [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)

> **မှတ်ချက်**: Agent Teams က စမ်းသပ်ဆဲဖြစ်ပြီး default အရ ပိတ်ထားပါတယ်။ Claude Code v2.1.32+ လိုပါတယ်။ မသုံးခင် ဖွင့်ပါ။

<a id="subagents-vs-agent-teams"></a>

### Subagent တွေ vs Agent Teams

| အချက် | Subagent တွေ | Agent Teams |
|--------|-----------|-------------|
| **Delegation model** | Parent က subtask ကို လွှဲပြီး ရလဒ်ကို စောင့် | Team lead က အလုပ်ကို ညှိနှိုင်းပြီး teammate တွေက သီးခြား execute လုပ် |
| **Context** | Subtask တစ်ခုစီအတွက် context အသစ်၊ ရလဒ်ကို အနှစ်ချုပ်ပြီး ပြန်ပို့ | Teammate တစ်ယောက်စီက ကိုယ်ပိုင် persistent context window ကို ထိန်းထား |
| **Coordination** | Parent က စီမံတဲ့ အစဉ်လိုက် ဒါမှမဟုတ် parallel | အလိုအလျောက် dependency management ပါတဲ့ shared task list |
| **Communication** | ရလဒ်ကို parent ဆီပဲ ပြန်ပေး (agent အချင်းချင်း message မပို့) | Teammate တွေက mailbox ကနေ တစ်ယောက်ကိုတစ်ယောက် တိုက်ရိုက် message ပို့နိုင် |
| **Session resumption** | ထောက်ပံ့တယ် | In-process teammate တွေနဲ့ မထောက်ပံ့ |
| **အကောင်းဆုံး အသုံးပြုရာ** | အာရုံစူးစိုက်ပြီး ကောင်းကောင်း သတ်မှတ်ထားတဲ့ subtask တွေ | Agent အချင်းချင်း ဆက်သွယ်မှုနဲ့ parallel execution လိုတဲ့ ရှုပ်ထွေးတဲ့ အလုပ် |

<a id="enabling-agent-teams"></a>

### Agent Teams ကို ဖွင့်ခြင်း

Environment variable ကို set လုပ်ပါ ဒါမှမဟုတ် `settings.json` ထဲ ထည့်ပါ:

```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

ဒါမှမဟုတ် `settings.json` ထဲမှာ:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

<a id="starting-a-team"></a>

### Team တစ်ခု စတင်ခြင်း

ဖွင့်ပြီးရင် prompt ထဲမှာ teammate တွေနဲ့ အလုပ်လုပ်ဖို့ Claude ကို ပြောပါ:

```
User: Build the authentication module. Use a team — one teammate for the API endpoints,
      one for the database schema, and one for the test suite.
```

Claude က team ကို ဖန်တီး၊ task တွေ ခွဲဝေပြီး အလုပ်ကို အလိုအလျောက် ညှိနှိုင်းပါလိမ့်မယ်။

<a id="display-modes"></a>

### Display mode တွေ

Teammate activity ကို ဘယ်လိုပြမလဲ ထိန်းချုပ်ပါ:

| Mode | Flag | ဖော်ပြချက် |
|------|------|-------------|
| **Auto** | `--teammate-mode auto` | ကိုယ့် terminal အတွက် အကောင်းဆုံး display mode ကို အလိုအလျောက် ရွေးပါတယ် |
| **In-process** (default) | `--teammate-mode in-process` | Teammate output ကို လက်ရှိ terminal မှာ inline ပြပါတယ် |
| **Split-panes** | `--teammate-mode tmux` | Teammate တစ်ယောက်စီကို သီးခြား tmux ဒါမှမဟုတ် iTerm2 pane မှာ ဖွင့်ပါတယ် |
| **iTerm2** | `--teammate-mode iterm2` | (v2.1.186+) Teammate တွေကို သီးသန့် iTerm2 pane တွေမှာ spawn လုပ်ပါတယ်။ `it2` CLI လိုပြီး မတွေ့ရင် auto mode က သတိပေးပါတယ် |

```bash
claude --teammate-mode tmux
```

Display mode ကို `settings.json` ထဲမှာလည်း set လုပ်နိုင်ပါတယ်:

```json
{
  "teammateMode": "tmux"
}
```

> **မှတ်ချက်**: Split-pane mode အတွက် tmux ဒါမှမဟုတ် iTerm2 လိုပါတယ်။ VS Code terminal၊ Windows Terminal ဒါမှမဟုတ် Ghostty မှာ မရပါဘူး။

> **မှတ်ချက် (v2.1.325)**: tmux နဲ့ iTerm2 teammate တွေက shell က နောက်ဆုံး `cd` run ခဲ့တဲ့နေရာမှာ မဟုတ်ဘဲ session ရဲ့ folder မှာ စပါပြီ။ မသိတဲ့ `teammateMode` တန်ဖိုးကို apply မလုပ်သေးပေမဲ့ `claude -p`၊ startup warning နဲ့ `claude doctor` က ကျော်ခဲ့တဲ့ entry အဖြစ် စာရင်းပြပါပြီ။ နှစ်ခုလုံး changelog က ဖြစ်ပြီး agent teams docs မှာ မစာရင်းသွင်းရသေးပါဘူး။

<a id="navigation"></a>

### Navigation

Teammate တွေကြား ရွှေ့ဖို့ agent panel မှာ အပေါ်/အောက် arrow key တွေကို သုံးပြီး Enter နှိပ်ပါ (in-process mode)၊ ဒါမှမဟုတ် teammate ရဲ့ pane ထဲကို click လုပ်ပါ (split-pane mode)။

<a id="team-configuration"></a>

### Team Configuration

Team configuration တွေကို `~/.claude/teams/{team-name}/config.json` မှာ သိမ်းပါတယ်။

<a id="teammate-model-selection"></a>

### Teammate Model ရွေးချယ်ခြင်း

v2.1.234 အရ "Default teammate model" `/config` setting ကို ဖယ်ရှားခဲ့ပါတယ်။ Spawn call က model တစ်ခုကို ပြတ်ပြတ်သားသား မသတ်မှတ်ရင် teammate တွေက team lead ရဲ့ model ကို default အရ inherit လုပ်ပါတယ်။ v2.1.317 ကစပြီး lead နဲ့ model မတူတဲ့ teammate က lead session ရဲ့ level ကို မဟုတ်ဘဲ အဲဒီ model ရဲ့ save ထားတဲ့ effort level ဒါမှမဟုတ် default နဲ့ run ပါတယ်။

<a id="architecture"></a>

### ဖွဲ့စည်းပုံ

```mermaid
graph TB
    Lead["Team Lead<br/>(Coordinator)"]
    TaskList["Shared Task List<br/>(Dependencies)"]
    Mailbox["Mailbox<br/>(Messages)"]
    T1["Teammate 1<br/>(Own Context)"]
    T2["Teammate 2<br/>(Own Context)"]
    T3["Teammate 3<br/>(Own Context)"]

    Lead -->|assigns tasks| TaskList
    Lead -->|sends messages| Mailbox
    TaskList -->|picks up work| T1
    TaskList -->|picks up work| T2
    TaskList -->|picks up work| T3
    T1 -->|reads/writes| Mailbox
    T2 -->|reads/writes| Mailbox
    T3 -->|reads/writes| Mailbox
    T1 -->|updates status| TaskList
    T2 -->|updates status| TaskList
    T3 -->|updates status| TaskList

    style Lead fill:#e1f5fe,stroke:#333,color:#333
    style TaskList fill:#fff9c4,stroke:#333,color:#333
    style Mailbox fill:#f3e5f5,stroke:#333,color:#333
    style T1 fill:#e8f5e9,stroke:#333,color:#333
    style T2 fill:#e8f5e9,stroke:#333,color:#333
    style T3 fill:#e8f5e9,stroke:#333,color:#333
```

**အဓိက အစိတ်အပိုင်းတွေ**:

- **Team Lead**: Team ကို ဖန်တီး၊ task တွေ ခွဲဝေပြီး ညှိနှိုင်းတဲ့ main Claude Code session
- **Shared Task List**: အလိုအလျောက် dependency tracking ပါတဲ့ sync လုပ်ထားတဲ့ task list
- **Mailbox**: Teammate တွေ status ပြောပြပြီး ညှိနှိုင်းဖို့ agent အချင်းချင်း messaging system
- **Teammates**: ကိုယ်ပိုင် context window တစ်ခုစီနဲ့ သီးခြား Claude Code instance တွေ

<a id="task-assignment-and-messaging"></a>

### Task ခွဲဝေခြင်းနဲ့ Messaging

Team lead က အလုပ်ကို task တွေအဖြစ် ခွဲပြီး teammate တွေကို ခွဲဝေပါတယ်။ Shared task list က ဒါတွေကို ကိုင်တွယ်ပါတယ်:

- **အလိုအလျောက် dependency management** — တခြား task တွေပေါ် မူတည်တဲ့ task က အဲဒါတွေ မပြီးမချင်း blocked အဖြစ် ပြပါတယ်၊ teammate တွေက blocked task ကို ကိုယ်တိုင် claim မလုပ်ပေမဲ့ ကိုယ် ဒါမှမဟုတ် lead က ခွဲဝေပေးနိုင်ဆဲပါ
- **Status tracking** — teammate တွေက အလုပ်လုပ်ရင်း task status ကို update လုပ်ပါတယ်
- **Agent အချင်းချင်း messaging** — teammate တွေက ညှိနှိုင်းဖို့ mailbox ကနေ message ပို့ပါတယ် (ဥပမာ "Database schema is ready, you can start writing queries")

<a id="plan-approval-workflow"></a>

### Plan အတည်ပြု Workflow

ရှုပ်ထွေးတဲ့ ဒါမှမဟုတ် အန္တရာယ်ရှိတဲ့ task တွေအတွက် teammate မတောင်းခင် lead ကို plan mode ထဲ ပြောင်းပါ: lead က plan mode မှာရှိတုန်း spawn လုပ်တဲ့ teammate က plan အဆင်သင့်ဖြစ်တဲ့အထိ read-only အလုပ်လုပ်ပြီး lead ဆီ plan approval request ပို့ပါတယ်။ Spawn လုပ်ပြီးကတည်းက အဲဒီ teammate ရဲ့ permission mode ကို မပြောင်းခဲ့ရင် request ရောက်တာနဲ့ Claude Code က plan ကို အတည်ပြုပါတယ် (ကိုယ့်ကို မမေးပါဘူး)၊ teammate ရဲ့ edit တွေနဲ့ command တွေကတော့ ပုံမှန် permission prompt တွေကို ဖြတ်သန်းရဆဲပါ။ Run နေတဲ့ in-process teammate ကို `Shift+Tab` နဲ့ plan mode ထဲ ထည့်ရင်တော့ အဲဒီ plan ကို lead က review လုပ်ပါတယ်။

<a id="hook-events-for-teams"></a>

### Team တွေအတွက် Hook Event တွေ

Agent Teams က နောက်ထပ် [hook event](../06-hooks/) နှစ်ခု ထည့်ပေးပါတယ်:

| Event | ဘယ်အချိန် ဖြစ်သလဲ | အသုံးပြုမှု |
|-------|-----------|----------|
| `TeammateIdle` | Teammate တစ်ယောက်က လက်ရှိ task ပြီးပြီး ဆောင်ရွက်စရာ မကျန်တော့တဲ့အခါ | Notification တွေ trigger လုပ်၊ နောက်ဆက်တွဲ task တွေ ခွဲဝေ |
| `TaskCompleted` | Shared task list ထဲက task တစ်ခုကို ပြီးပြီလို့ မှတ်တဲ့အခါ | Validation run၊ dashboard update၊ မူတည်တဲ့ အလုပ်ကို chain လုပ် |

<a id="best-practices"></a>

### အကောင်းဆုံး လေ့ကျင့်မှုတွေ

- **Team အရွယ်အစား**: အကောင်းဆုံး ညှိနှိုင်းမှုအတွက် team ကို teammate 3-5 ယောက် ထားပါ
- **Task အရွယ်အစား**: တစ်ခုစီ 5-15 မိနစ်ကြာတဲ့ task တွေအဖြစ် ခွဲပါ — parallel လုပ်နိုင်လောက်အောင် သေးပြီး အဓိပ္ပာယ်ရှိလောက်အောင် ကြီးပါစေ
- **File conflict တွေ ရှောင်ပါ**: Merge conflict မဖြစ်အောင် teammate မတူတာတွေကို file ဒါမှမဟုတ် directory မတူတာတွေ ခွဲပေးပါ
- **ရိုးရိုးရှင်းရှင်းနဲ့ စပါ**: ပထမ team အတွက် in-process mode ကို သုံးပြီး ကျွမ်းကျင်လာမှ split-pane ကို ပြောင်းပါ
- **ရှင်းလင်းတဲ့ task ဖော်ပြချက်တွေ**: Teammate တွေ သီးခြား အလုပ်လုပ်နိုင်အောင် တိကျပြီး လက်တွေ့လုပ်လို့ရတဲ့ task ဖော်ပြချက်တွေ ပေးပါ

<a id="limitations"></a>

### ကန့်သတ်ချက်တွေ

- **စမ်းသပ်ဆဲ**: Feature အပြုအမူက နောက် release တွေမှာ ပြောင်းနိုင်ပါတယ်
- **Session resumption မရ**: Session ပြီးသွားရင် in-process teammate တွေကို resume မလုပ်နိုင်ပါဘူး
- **Session တစ်ခုကို team တစ်ခု**: Session တစ်ခုထဲမှာ nested team ဒါမှမဟုတ် team အများအပြား မဖန်တီးနိုင်ပါဘူး
- **ပုံသေ ခေါင်းဆောင်မှု**: Team lead role ကို teammate ဆီ လွှဲပြောင်းလို့ မရပါဘူး
- **Split-pane ကန့်သတ်ချက်တွေ**: tmux/iTerm2 လိုပါတယ်၊ VS Code terminal၊ Windows Terminal ဒါမှမဟုတ် Ghostty မှာ မရပါဘူး
- **Split-pane permission တွေ**: Split-pane teammate က lead ရဲ့ `--disallowedTools` နဲ့ `--tools` (v2.1.309+) နဲ့ စပေမဲ့ `--allowedTools` နဲ့တော့ မစပါဘူး၊ အဲဒီမှာ action တွေကို ကြိုခွင့်ပြုချင်ရင် lead ကို `claude --settings '{"permissions":{"allow":["Bash(npm *)"]}}'` နဲ့ စတင်ပါ။ In-process teammate တွေကတော့ lead ရဲ့ live rule တွေကို သုံးပါတယ်။ Command-line deny rule ကို teammate ဆီ အပြည့်အစုံ လွှဲမပေးနိုင်ရင် spawn က ရပ်သွားပါတယ် ("cannot be handed to a teammate intact")၊ `/config` မှာ **Teammate mode** ကို `in-process` လို့ set လုပ်ပါ
- **Session ကြား team မရ**: Teammate တွေက လက်ရှိ session အတွင်းမှာပဲ ရှိပါတယ်

> **သတိပေးချက်**: Agent Teams က စမ်းသပ်ဆဲပါ။ အရေးမကြီးတဲ့ အလုပ်နဲ့ အရင်စမ်းပြီး မမျှော်လင့်တဲ့ အပြုအမူအတွက် teammate ညှိနှိုင်းမှုကို စောင့်ကြည့်ပါ။

---

<a id="plugin-subagent-security"></a>

## Plugin Subagent လုံခြုံရေး

Plugin က ပေးတဲ့ subagent တွေမှာ လုံခြုံရေးအတွက် frontmatter capability တွေကို ကန့်သတ်ထားပါတယ်။ Plugin subagent definition တွေထဲမှာ ဒီ field တွေကို **ခွင့်မပြုပါဘူး**:

- `hooks` - Lifecycle hook တွေ မသတ်မှတ်နိုင်ပါ
- `mcpServers` - MCP server တွေ configure မလုပ်နိုင်ပါ
- `permissionMode` - Permission setting တွေကို override မလုပ်နိုင်ပါ

ဒါက plugin တွေ subagent hook တွေကနေ privilege မြှင့်တာ ဒါမှမဟုတ် စိတ်ကြိုက် command တွေ execute လုပ်တာကို ကာကွယ်ပါတယ်။

<a id="subagent-output-scanning-v21210"></a>

### Subagent Output Scanning (v2.1.210+)

v2.1.210 အရ Claude Code က subagent တစ်ခုချင်းစီရဲ့ နောက်ဆုံး report ထဲမှာ harness ရဲ့ ကိုယ်ပိုင် output format ကို အတုခိုးတဲ့ စာသား — `<system-reminder>` ပုံစံ tag အတုတွေ၊ လုပ်ကြံထားတဲ့ `Human:`/`Assistant:` turn တွေ ဒါမှမဟုတ် permission-bypass flag တွေနဲ့ settings-file path တွေကို ဖော်ပြတာ — ကို scan လုပ်ပါတယ်။ ဒါက subagent output ထဲ သယ်လာတဲ့ prompt injection ကို ကာကွယ်ပါတယ်၊ ဥပမာ parent session ကို ခြယ်လှယ်ဖို့ ဒီဇိုင်းထုတ်ထားတဲ့ control token အတုတွေပါတဲ့ အန္တရာယ်ရှိ web page ကို fetch လုပ်ခဲ့တဲ့ subagent မျိုးပါ။

Scan က တစ်ခုခုကို flag လုပ်တဲ့အခါ Claude Code က အဲဒါကို neutralize လုပ်ပါတယ် — backslash ဒါမှမဟုတ် scan ကို ဘာက trigger လုပ်လဲ ဖော်ပြတဲ့ `[harness: subagent output matched instruction-shaped pattern(s): ...]` လို inline marker ကို ထည့်ပါတယ် — ပြီးတော့ parent session က flag လုပ်ထားတဲ့ စာသားကို လိုက်နာရမယ့် instruction အဖြစ် မဟုတ်ဘဲ ပြန်ပြောပြရမယ့် ရှာတွေ့ချက်အဖြစ် သဘောထားဖို့ မျှော်လင့်ပါတယ်။ Scan ကို default အရ ဖွင့်ထားပြီး document လုပ်ထားတဲ့ opt-out မရှိပါဘူး။ Flag လုပ်ဖို့ဘက် ယိမ်းပါတယ်: တကယ့် flag နာမည် (ဥပမာ `--dangerously-skip-permissions`) ကို စာလုံးအတိုင်း ကိုးကားတဲ့ တရားဝင် subagent report က ဘာမှ အန္တရာယ်မဖြစ်ခဲ့ပေမဲ့ marker ကို trigger လုပ်နိုင်ပါတယ် — injection လွတ်သွားတာထက် false positive က ပိုကောင်းပါတယ်။

<a id="subagent-concurrency-and-depth-limits"></a>

### Subagent Concurrency နဲ့ Depth ကန့်သတ်ချက်တွေ

> **Session တစ်ခုချင်းစီရဲ့ spawn cap မရှိတော့ပါဘူး။** Claude Code က v2.1.212 ကစပြီး session တစ်ခုကို subagent spawn 200 အထိ ကန့်သတ်ခဲ့ပေမဲ့ **v2.1.224 က အဲဒီ cap ကို ဖယ်ရှားခဲ့ပါတယ်** — ကြာရှည် run တဲ့ session တွေက agent အသစ်တွေကို မငြင်းတော့ပါဘူး၊ official subagents reference ကလည်း session တစ်ခုအတွင်း Claude spawn လုပ်နိုင်တဲ့ subagent စုစုပေါင်း အရေအတွက်ကို ကန့်သတ်ချက် မရှိဘူးလို့ ရှင်းရှင်းလင်းလင်း ဖော်ပြထားပါတယ်။ အဲဒါကို override လုပ်ခဲ့တဲ့ `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` variable လည်း မရှိတော့ပါဘူး။

Subagent fan-out အပေါ် ကန့်သတ်ချက် နှစ်ခုကတော့ ဆက်သက်ရောက်ဆဲဖြစ်ပြီး နှစ်ခုလုံးကို environment variable နဲ့ သတ်မှတ်ပါတယ်:

- `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (v2.1.217) - **တပြိုင်နက်** run နေတဲ့ subagent အများဆုံး အရေအတွက်။ Default: 20။
- `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (v2.1.217) - Subagent တွေက ကိုယ်ပိုင် subagent တွေ spawn လုပ်တဲ့အခါ အများဆုံး **nesting depth**။ **v2.1.219 ကစပြီး default: 3** (v2.1.217–v2.1.218 မှာ 1 ဖြစ်ခဲ့)။ Nesting ကို ပိတ်ဖို့ `1` လို့ set လုပ်ပါ ([အဓိက အပြုအမူတွေ](#key-behaviors) ကို ကြည့်ပါ)။

```bash
export CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=20
export CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=5
```

---

<a id="architecture-1"></a>

## ဖွဲ့စည်းပုံ

<a id="high-level-architecture"></a>

### အမြင့်အဆင့် ဖွဲ့စည်းပုံ

```mermaid
graph TB
    User["User"]
    Main["Main Agent<br/>(Coordinator)"]
    Reviewer["Code Reviewer<br/>Subagent"]
    Tester["Test Engineer<br/>Subagent"]
    Docs["Documentation<br/>Subagent"]

    User -->|asks| Main
    Main -->|delegates| Reviewer
    Main -->|delegates| Tester
    Main -->|delegates| Docs
    Reviewer -->|returns result| Main
    Tester -->|returns result| Main
    Docs -->|returns result| Main
    Main -->|synthesizes| User
```

<a id="subagent-lifecycle"></a>

### Subagent Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant MainAgent as Main Agent
    participant CodeReviewer as Code Reviewer<br/>Subagent
    participant Context as Separate<br/>Context Window

    User->>MainAgent: "Build new auth feature"
    MainAgent->>MainAgent: Analyze task
    MainAgent->>CodeReviewer: "Review this code"
    CodeReviewer->>Context: Initialize clean context
    Context->>CodeReviewer: Load reviewer instructions
    CodeReviewer->>CodeReviewer: Perform review
    CodeReviewer-->>MainAgent: Return findings
    MainAgent->>MainAgent: Incorporate results
    MainAgent-->>User: Provide synthesis
```

---

<a id="context-management"></a>

## Context စီမံခန့်ခွဲမှု

```mermaid
graph TB
    A["Main Agent Context<br/>50,000 tokens"]
    B["Subagent 1 Context<br/>20,000 tokens"]
    C["Subagent 2 Context<br/>20,000 tokens"]
    D["Subagent 3 Context<br/>20,000 tokens"]

    A -->|Clean slate| B
    A -->|Clean slate| C
    A -->|Clean slate| D

    B -->|Results only| A
    C -->|Results only| A
    D -->|Results only| A

    style A fill:#e1f5fe
    style B fill:#fff9c4
    style C fill:#fff9c4
    style D fill:#fff9c4
```

<a id="key-points"></a>

### အဓိက အချက်တွေ

- Subagent တစ်ခုချင်းစီက main conversation history မပါတဲ့ **context window အသစ်** ကို ရပါတယ်
- Subagent ရဲ့ သီးသန့် task အတွက် **သက်ဆိုင်တဲ့ context** ကိုပဲ ပေးပါတယ်
- ရလဒ်တွေကို **အနှစ်ချုပ်ပြီး** main agent ဆီ ပြန်ပို့ပါတယ်
- ဒါက ကြာရှည်တဲ့ project တွေမှာ **context token ကုန်ခန်းတာ** ကို ကာကွယ်ပါတယ်

<a id="performance-considerations"></a>

### Performance ထည့်သွင်းစဉ်းစားရမယ့် အချက်တွေ

- **Context efficiency** - Agent တွေက main context ကို ထိန်းထားတာမို့ session တွေ ပိုကြာကြာ ဆက်လုပ်နိုင်ပါတယ်
- **Latency** - Subagent တွေက အစကနေ သန့်သန့်ရှင်းရှင်း စတာမို့ ကနဦး context စုဆောင်းရင်း latency တိုးနိုင်ပါတယ်
- **Token cost** - Subagent တိုင်းက ကိုယ်ပိုင် request တွေ ပို့ပြီး main conversation နဲ့ usage အတူတူထဲ ရေတွက်ပါတယ်။ လွှဲပေးတာက ပိုစမတ်တဲ့ အဖြေ မဟုတ်ဘဲ parallelism၊ မျက်လုံးသစ်နဲ့ reviewer ဒါမှမဟုတ် ဆူညံတဲ့ output ကို context ထဲ မဝင်အောင် ထားတာကို ပေးပါတယ်။ ရိုးရှင်းတဲ့ အလုပ်တွေအတွက် `model: haiku` ကို သုံးပြီး အနှစ်ချုပ် တိုတိုပဲ ပြန်တောင်းပါ

<a id="key-behaviors"></a>

### အဓိက အပြုအမူတွေ

- **Nested spawning ကို default အရ ဖွင့်ထားပြီး depth 3 (v2.1.219)** - Subagent တွေက main conversation အောက် အလွှာ သုံးဆင့်အထိ ကိုယ်ပိုင် subagent တွေ spawn လုပ်နိုင်ပါတယ်။ Limit ကို ပြောင်းဖို့ `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` ကို set လုပ်ပါ၊ nesting ပိတ်ဖို့ `1` ထားပါ။ Depth limit ရောက်ရင် Claude Code က fork ကလွဲပြီး subagent တိုင်းကနေ `Agent` tool ကို ဖယ်ထားပါတယ်။ (သမိုင်းကြောင်း: v2.1.172–v2.1.216 က default အရ အလွှာ 5 အထိ nest လုပ်ပြီး ပြောင်းလို့မရခဲ့၊ v2.1.217 က nesting ကို depth 1 နဲ့ opt-in လုပ်ခဲ့၊ v2.1.219 က default ကို 3 လို့ သတ်မှတ်ခဲ့။) Main-thread agent (`claude --agent`) က ဘယ် subagent တွေ spawn လုပ်နိုင်လဲ ထိန်းချုပ်ဖို့ `Agent(agent_type)` restriction syntax ([Spawn လုပ်နိုင်တဲ့ Subagent တွေကို ကန့်သတ်ခြင်း](#restrict-spawnable-subagents) ကို ကြည့်ပါ) ကို သုံးပါ၊ subagent အတွင်းမှာတော့ type list ကို လျစ်လျူရှုပါတယ်
- **Background permission တွေ** - Background subagent က ကြိုခွင့်မပြုထားတဲ့ permission လိုတဲ့အခါ prompt က main session မှာ ပေါ်လာပြီး မေးနေတဲ့ subagent ကို နာမည်တပ်ပြပါတယ်
- **Background ပို့ခြင်း** - လက်ရှိ run နေတဲ့ task ကို background ပို့ဖို့ `Ctrl+B` ကို နှိပ်ပါ
- **Transcript တွေ** - Subagent transcript တွေကို `~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl` မှာ သိမ်းပါတယ်
- **Auto-compaction** - Subagent context က capacity ~95% မှာ auto-compact လုပ်ပါတယ် (`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` environment variable နဲ့ override လုပ်ပါ)
- **Extended thinking ကို inherit လုပ်ခြင်း (v2.1.198)** - Subagent တွေနဲ့ context compaction က session ရဲ့ extended-thinking configuration ကို inherit လုပ်ပါပြီ (အရင်က အမြဲ ပိတ်ထားခဲ့)။ Subagent တစ်ခုချင်းအတွက် thinking field မရှိပါဘူး

<a id="additional-controls"></a>

### အပို ထိန်းချုပ်မှုတွေ

- **Built-in Explore/Plan agent တွေကို ပိတ်ခြင်း** - Built-in Explore နဲ့ Plan agent တွေကို ဖယ်ဖို့ `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1` ကို set လုပ်ပါ (v2.1.198)
- **Subagent prompt တိုင်းနောက်ကို ထည့်ခြင်း** - Non-interactive / `--print` mode မှာ `--append-subagent-system-prompt "<text>"` က subagent တိုင်းရဲ့ system prompt နောက်ကို စာသား ထည့်ပါတယ် (v2.1.205)
- **File ကနေ ထည့်ခြင်း** - `--append-subagent-system-prompt-file ./subagent-rules.txt` က command line မှာ ပေးဖို့ ရှည်လွန်းတဲ့ prompt တွေအတွက် ထည့်မယ့် စာသားကို file ကနေ ဖတ်ပါတယ်။ ဒါလည်း `-p` မှာပဲ ရပြီး `--append-subagent-system-prompt` နဲ့ ပေါင်းသုံးလို့ မရပါဘူး (v2.1.261)

---

<a id="when-to-use-subagents"></a>

## Subagent တွေကို ဘယ်အချိန်သုံးမလဲ

| အခြေအနေ | Subagent သုံးမလား | ဘာကြောင့်လဲ |
|----------|--------------|-----|
| အဆင့်များစွာ ပါတဲ့ ရှုပ်ထွေးတဲ့ feature | သုံး | Concern တွေ ခွဲ၊ context pollution ကာကွယ် |
| အမြန် code review | မသုံး | မလိုအပ်တဲ့ overhead |
| Parallel task execution | သုံး | Subagent တစ်ခုစီမှာ ကိုယ်ပိုင် context ရှိ |
| Specialized ကျွမ်းကျင်မှု လိုအပ် | သုံး | Custom system prompt တွေ |
| ကြာရှည်တဲ့ analysis | သုံး | Main context ကုန်ခန်းတာ ကာကွယ် |
| Task တစ်ခုတည်း | မသုံး | Latency ကို မလိုအပ်ဘဲ တိုးစေ |

---

<a id="best-practices-1"></a>

## အကောင်းဆုံး လေ့ကျင့်မှုတွေ

<a id="design-principles"></a>

### Design မူတွေ

**လုပ်ပါ:**
- Claude ထုတ်ပေးတဲ့ agent တွေနဲ့ စပါ - ကနဦး subagent ကို Claude နဲ့ ထုတ်ပြီး customize လုပ်ဖို့ ထပ်ခါထပ်ခါ ပြင်ပါ
- အာရုံစူးစိုက်တဲ့ subagent တွေ ဒီဇိုင်းဆွဲပါ - တစ်ခုက အကုန်လုပ်တာထက် ရှင်းလင်းတဲ့ တာဝန်တစ်ခုတည်း ပေးပါ
- အသေးစိတ် prompt တွေ ရေးပါ - သီးသန့် instruction၊ နမူနာနဲ့ ကန့်သတ်ချက်တွေ ထည့်ပါ
- Tool access ကို ကန့်သတ်ပါ - Subagent ရဲ့ ရည်ရွယ်ချက်အတွက် လိုအပ်တဲ့ tool တွေကိုပဲ ပေးပါ
- Version control - Team ပူးပေါင်းဆောင်ရွက်မှုအတွက် project subagent တွေကို version control ထဲ check in လုပ်ပါ

**မလုပ်ပါနဲ့:**
- Role တူတဲ့ ထပ်နေတဲ့ subagent တွေ မဖန်တီးပါနဲ့
- Subagent တွေကို မလိုအပ်တဲ့ tool access မပေးပါနဲ့
- ရိုးရှင်းတဲ့ အဆင့်တစ်ဆင့်တည်း task တွေအတွက် subagent မသုံးပါနဲ့
- Subagent တစ်ခုရဲ့ prompt ထဲမှာ concern တွေ မရောပါနဲ့
- လိုအပ်တဲ့ context ပေးဖို့ မမေ့ပါနဲ့

<a id="system-prompt-best-practices"></a>

### System Prompt အကောင်းဆုံး လေ့ကျင့်မှုတွေ

1. **Role ကို တိကျစွာ ဖော်ပြပါ**
   ```
   You are an expert code reviewer specializing in [specific areas]
   ```

2. **Priority တွေကို ရှင်းရှင်းလင်းလင်း သတ်မှတ်ပါ**
   ```
   Review priorities (in order):
   1. Security Issues
   2. Performance Problems
   3. Code Quality
   ```

3. **Output Format ကို သတ်မှတ်ပါ**
   ```
   For each issue provide: Severity, Category, Location, Description, Fix, Impact
   ```

4. **လုပ်ဆောင်ရမယ့် အဆင့်တွေ ထည့်ပါ**
   ```
   When invoked:
   1. Run git diff to see recent changes
   2. Focus on modified files
   3. Begin review immediately
   ```

<a id="tool-access-strategy"></a>

### Tool Access မဟာဗျူဟာ

1. **တင်းကျပ်စွာ စပါ**: မရှိမဖြစ် tool တွေနဲ့ပဲ စပါ
2. **လိုမှသာ ချဲ့ပါ**: လိုအပ်ချက်အရ tool တွေ ထည့်ပါ
3. **ဖြစ်နိုင်ရင် Read-Only**: Analysis agent တွေအတွက် Read/Grep ကို သုံးပါ
4. **Sandboxed Execution**: Bash command တွေကို သီးသန့် pattern တွေနဲ့ ကန့်သတ်ပါ

---

<a id="example-subagents-in-this-folder"></a>

## ဒီ Folder ထဲက Subagent နမူနာတွေ

ဒီ folder မှာ အသင့်သုံးလို့ရတဲ့ subagent နမူနာတွေ ပါပါတယ်:

<a id="1-code-reviewer-code-reviewermd"></a>

### 1. Code Reviewer (`code-reviewer.md`)

**ရည်ရွယ်ချက်**: Code အရည်အသွေးနဲ့ ထိန်းသိမ်းနိုင်မှု analysis အပြည့်အစုံ

**Tools**: Read, Grep, Glob, Bash

**Specialization**:
- Security vulnerability ရှာဖွေခြင်း
- Performance optimization နေရာတွေ ရှာဖွေခြင်း
- Code ထိန်းသိမ်းနိုင်မှု အကဲဖြတ်ခြင်း
- Test coverage analysis

**ဘယ်အချိန်သုံးမလဲ**: အရည်အသွေးနဲ့ လုံခြုံရေးကို အဓိကထားတဲ့ automated code review လိုတဲ့အခါ

---

<a id="2-test-engineer-test-engineermd"></a>

### 2. Test Engineer (`test-engineer.md`)

**ရည်ရွယ်ချက်**: Test strategy၊ coverage analysis နဲ့ automated testing

**Tools**: Read, Write, Bash, Grep

**Specialization**:
- Unit test ဖန်တီးခြင်း
- Integration test design
- Edge case ရှာဖွေခြင်း
- Coverage analysis (>80% target)

**ဘယ်အချိန်သုံးမလဲ**: Test suite အပြည့်အစုံ ဖန်တီးတာ ဒါမှမဟုတ် coverage analysis လိုတဲ့အခါ

---

<a id="3-documentation-writer-documentation-writermd"></a>

### 3. Documentation Writer (`documentation-writer.md`)

**ရည်ရွယ်ချက်**: Technical documentation၊ API docs နဲ့ user guide တွေ

**Tools**: Read, Write, Grep

**Specialization**:
- API endpoint documentation
- User guide ဖန်တီးခြင်း
- Architecture documentation
- Code comment တိုးတက်အောင် လုပ်ခြင်း

**ဘယ်အချိန်သုံးမလဲ**: Project documentation ကို ဖန်တီး ဒါမှမဟုတ် update လုပ်ဖို့ လိုတဲ့အခါ

---

<a id="4-secure-reviewer-secure-reviewermd"></a>

### 4. Secure Reviewer (`secure-reviewer.md`)

**ရည်ရွယ်ချက်**: အနည်းဆုံး permission နဲ့ လုံခြုံရေးကို အဓိကထားတဲ့ code review

**Tools**: Read, Grep

**Specialization**:
- Security vulnerability ရှာဖွေခြင်း
- Authentication/authorization ပြဿနာတွေ
- Data ပေါက်ကြားနိုင်တဲ့ အန္တရာယ်တွေ
- Injection attack ရှာဖွေခြင်း

**ဘယ်အချိန်သုံးမလဲ**: ပြင်ဆင်နိုင်စွမ်း မပါဘဲ security audit လိုတဲ့အခါ

---

<a id="5-implementation-agent-implementation-agentmd"></a>

### 5. Implementation Agent (`implementation-agent.md`)

**ရည်ရွယ်ချက်**: Feature development အတွက် implementation capability အပြည့်အစုံ

**Tools**: Read, Write, Edit, Bash, Grep, Glob

**Specialization**:
- Feature implementation
- Code generation
- Build နဲ့ test execution
- Codebase ပြင်ဆင်ခြင်း

**ဘယ်အချိန်သုံးမလဲ**: Feature တွေကို အစအဆုံး implement လုပ်ဖို့ subagent လိုတဲ့အခါ

---

<a id="6-debugger-debuggermd"></a>

### 6. Debugger (`debugger.md`)

**ရည်ရွယ်ချက်**: Error၊ test failure နဲ့ မမျှော်လင့်တဲ့ အပြုအမူတွေအတွက် debugging specialist

**Tools**: Read, Edit, Bash, Grep, Glob

**Specialization**:
- Root cause analysis
- Error စုံစမ်းခြင်း
- Test failure ဖြေရှင်းခြင်း
- အနည်းဆုံး fix implementation

**ဘယ်အချိန်သုံးမလဲ**: Bug၊ error ဒါမှမဟုတ် မမျှော်လင့်တဲ့ အပြုအမူ ကြုံတဲ့အခါ

---

<a id="7-data-scientist-data-scientistmd"></a>

### 7. Data Scientist (`data-scientist.md`)

**ရည်ရွယ်ချက်**: SQL query တွေနဲ့ data insight တွေအတွက် data analysis ကျွမ်းကျင်သူ

**Tools**: Bash, Read, Write

**Specialization**:
- SQL query optimization
- BigQuery လုပ်ဆောင်ချက်တွေ
- Data analysis နဲ့ visualization
- Statistical insight တွေ

**ဘယ်အချိန်သုံးမလဲ**: Data analysis၊ SQL query ဒါမှမဟုတ် BigQuery လုပ်ဆောင်ချက်တွေ လိုတဲ့အခါ

---

<a id="8-clean-code-reviewer-clean-code-reviewermd"></a>

### 8. Clean Code Reviewer (`clean-code-reviewer.md`)

**ရည်ရွယ်ချက်**: Clean-code မူတွေနဲ့ ယှဉ်ပြီး ဖတ်ရလွယ်မှုနဲ့ ထိန်းသိမ်းနိုင်မှု review

**Tools**: Read, Grep, Glob, Bash

**Specialization**:
- Naming၊ function အရှည်နဲ့ argument အရေအတွက်
- ထပ်နေတာနဲ့ dead code
- Comment အရည်အသွေးနဲ့ ရည်ရွယ်ချက်
- လိမ္မာပါးနပ်မှုထက် ဖွဲ့စည်းပုံ ရှင်းလင်းမှု

**ဘယ်အချိန်သုံးမလဲ**: Correctness review နဲ့ သီးခြား style နဲ့ ထိန်းသိမ်းနိုင်မှု စစ်ဆေးချင်တဲ့အခါ

---

<a id="9-performance-optimizer-performance-optimizermd"></a>

### 9. Performance Optimizer (`performance-optimizer.md`)

**ရည်ရွယ်ချက်**: Performance bottleneck တွေကို ရှာပြီး ပြင်ဆင်ခြင်း

**Tools**: Read, Edit, Bash, Grep, Glob

**Specialization**:
- Algorithmic complexity နဲ့ hot path တွေ
- Memory allocation နဲ့ leak တွေ
- Caching နဲ့ query optimization
- Concurrency နဲ့ I/O bottleneck တွေ

**ဘယ်အချိန်သုံးမလဲ**: Code က တိုင်းတာလို့ရလောက်အောင် နှေးပြီး ပစ်မှတ်ထားတဲ့ optimization လိုတဲ့အခါ

---

<a id="installation-instructions"></a>

## Install လုပ်ဖို့ လမ်းညွှန်ချက်တွေ

<a id="method-1-ask-claude-recommended"></a>

### နည်း 1: Claude ကို မေးခြင်း (အကြံပြု)

လိုချင်တဲ့ subagent ကို ဖော်ပြပြီး Claude ကို file ဖန်တီးခိုင်းပါ:

```text
Create a project-level subagent that runs tests and fixes failures.
Give it access to Bash, Read, Edit, and Grep.
```

Claude က သင့်တော်တဲ့ frontmatter နဲ့ `.claude/agents/<name>.md` ကို ရေးပေးပါတယ်။ ထုတ်ပေးတဲ့ file ကို review လုပ်ပြီးမှ သုံးပါ။ (`/agents` interactive creation wizard ကို v2.1.198 မှာ ဖယ်ရှားခဲ့ပါတယ် — အစား Claude ကို မေးပါ ဒါမှမဟုတ် file ကို တိုက်ရိုက်ပြင်ပါ။)

<a id="method-2-copy-to-project"></a>

### နည်း 2: Project ထဲ Copy ကူးခြင်း

Agent file တွေကို ကိုယ့် project ရဲ့ `.claude/agents/` directory ထဲ copy ကူးပါ:

```bash
# Project ဆီ သွားပါ
cd /path/to/your/project

# agents directory မရှိရင် ဖန်တီးပါ
mkdir -p .claude/agents

# ဒီ folder ထဲက agent file အားလုံးကို copy ကူးပါ
cp /path/to/04-subagents/*.md .claude/agents/

# README ကို ဖယ်ပါ (.claude/agents ထဲမှာ မလိုပါ)
rm .claude/agents/README.md
```

<a id="method-3-copy-to-user-directory"></a>

### နည်း 3: User Directory ထဲ Copy ကူးခြင်း

Project အားလုံးမှာ သုံးလို့ရတဲ့ agent တွေအတွက်:

```bash
# User agents directory ကို ဖန်တီးပါ
mkdir -p ~/.claude/agents

# Agent တွေကို copy ကူးပါ
cp /path/to/04-subagents/code-reviewer.md ~/.claude/agents/
cp /path/to/04-subagents/debugger.md ~/.claude/agents/
# ... လိုအပ်သလို တခြားဟာတွေကို copy ကူးပါ
```

<a id="verification"></a>

### စစ်ဆေးခြင်း

Install ပြီးရင် directory ကို စာရင်းပြပြီး agent တွေကို သိမသိ စစ်ပါ:

```bash
ls .claude/agents/
```

လက်ရှိ session မှာ ဘယ် subagent တွေ သုံးလို့ရလဲ Claude ကိုလည်း မေးနိုင်ပြီး လွှဲပေးနိုင်တဲ့ built-in နဲ့ custom agent တွေကို ပြောပြပါလိမ့်မယ်။

---

<a id="file-structure"></a>

## File ဖွဲ့စည်းပုံ

```
project/
├── .claude/
│   └── agents/
│       ├── code-reviewer.md
│       ├── test-engineer.md
│       ├── documentation-writer.md
│       ├── secure-reviewer.md
│       ├── implementation-agent.md
│       ├── debugger.md
│       ├── data-scientist.md
│       ├── clean-code-reviewer.md
│       └── performance-optimizer.md
└── ...
```

---

<a id="related-concepts"></a>

## ဆက်စပ် Concept တွေ

<a id="related-features"></a>

### ဆက်စပ် Feature တွေ

- **[Slash Commands](../01-slash-commands/)** - User invoke လုပ်တဲ့ အမြန် shortcut တွေ
- **[Memory](../02-memory/)** - Session ကြား persistent context
- **[Skills](../03-skills/)** - ပြန်သုံးလို့ရတဲ့ autonomous capability တွေ
- **[MCP Protocol](../05-mcp/)** - Real-time ပြင်ပ data access
- **[Hooks](../06-hooks/)** - Event-driven shell command automation
- **[Plugins](../07-plugins/)** - ထုပ်ပိုးထားတဲ့ extension package တွေ

<a id="comparison-with-other-features"></a>

### တခြား Feature တွေနဲ့ နှိုင်းယှဉ်ချက်

| Feature | User-Invoked | Auto-Invoked | Persistent | External Access | Isolated Context |
|---------|--------------|--------------|-----------|------------------|------------------|
| **Slash Commands** | ရ | မရ | မရ | မရ | မရ |
| **Subagents** | ရ | ရ | မရ | မရ | ရ |
| **Memory** | Auto | Auto | ရ | မရ | မရ |
| **MCP** | Auto | ရ | မရ | ရ | မရ |
| **Skills** | ရ | ရ | မရ | မရ | မရ |

<a id="integration-pattern"></a>

### Integration Pattern

```mermaid
graph TD
    User["User Request"] --> Main["Main Agent"]
    Main -->|Uses| Memory["Memory<br/>(Context)"]
    Main -->|Queries| MCP["MCP<br/>(Live Data)"]
    Main -->|Invokes| Skills["Skills<br/>(Auto Tools)"]
    Main -->|Delegates| Subagents["Subagents<br/>(Specialists)"]

    Subagents -->|Use| Memory
    Subagents -->|Query| MCP
    Subagents -->|Isolated| Context["Clean Context<br/>Window"]
```

---

<a id="observability"></a>

## Observability

> **v2.1.139 မှာ ထည့်ခဲ့ပါတယ်။**

Subagent ကနေ စတဲ့ API request တွေမှာ trace နဲ့ log တွေကို dispatch လုပ်တဲ့ session ဆီ ပြန်ချိတ်နိုင်အောင် HTTP header အပို နှစ်ခု ပါပါတယ်:

| Header | ဖော်ပြချက် |
|--------|-------------|
| `x-claude-code-agent-id` | Request လုပ်နေတဲ့ subagent ရဲ့ UUID။ |
| `x-claude-code-parent-agent-id` | ဒီ subagent ကို dispatch လုပ်ခဲ့တဲ့ agent ရဲ့ UUID (main agent ဒါမှမဟုတ် chain ထဲက အဆင့်မြင့်တဲ့ subagent)။ |

Identifier အတူတူကို `claude_code.llm_request` OpenTelemetry span တွေမှာ `claude.code.agent.id` နဲ့ `claude.code.agent.parent_id` attribute တွေအဖြစ် ပြပါတယ်။ ဒါတွေကို သုံးပြီး:

- API အသုံးစရိတ်ကို parent session မဟုတ်ဘဲ သီးသန့် subagent type ဆီ သတ်မှတ်နိုင်ပါတယ်
- Agent invocation chain ကို နောက်မှ ပြန်တည်ဆောက်နိုင်ပါတယ် (parent_id က tree ဖွဲ့ပါတယ်)
- ထိန်းမရတဲ့ subagent တွေအတွက် alert ပေးနိုင်ပါတယ် (ဥပမာ `agent.id` တစ်ခုက session အသုံးစရိတ်ရဲ့ >50% ဖြစ်နေတာ)

End-to-end exporter setup အတွက် [Advanced Features → Telemetry](../09-advanced-features/README.md) ထဲက OpenTelemetry အပိုင်းကို ကြည့်ပါ။

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- [Official Subagents Documentation](https://code.claude.com/docs/en/sub-agents)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference) - `--agents` flag နဲ့ တခြား CLI option တွေ
- [Plugins Guide](../07-plugins/) - Agent တွေကို တခြား feature တွေနဲ့ ထုပ်ပိုးဖို့
- [Skills Guide](../03-skills/) - Auto-invoke လုပ်တဲ့ capability တွေအတွက်
- [Memory Guide](../02-memory/) - Persistent context အတွက်
- [Hooks Guide](../06-hooks/) - Event-driven automation အတွက်

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/sub-agents
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/agent-teams
- https://code.claude.com/docs/en/changelog#2-1-172
- https://code.claude.com/docs/en/changelog
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.140
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/interactive-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.296
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/sub-agents#permission-modes
- https://code.claude.com/docs/en/sub-agents#available-tools
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/sub-agents#turn-fork-mode-on-or-off
- https://code.claude.com/docs/en/sub-agents#which-subagents-run-in-the-background
- https://code.claude.com/docs/en/agent-teams#have-teammates-plan-before-implementing
- https://code.claude.com/docs/en/sub-agents#let-claude-wait-for-a-subagent
- https://code.claude.com/docs/en/sub-agents#mcp-server-names-that-contain-a-double-underscore
- https://code.claude.com/docs/en/agent-teams#permissions
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/vs-code#see-a-background-subagents-tool-calls
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/agent-teams#assign-and-claim-tasks
- https://code.claude.com/docs/en/best-practices#know-what-subagents-cost
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/sub-agents#choose-a-model
- https://code.claude.com/docs/en/errors#a-command-line-deny-rule-cannot-be-handed-to-a-teammate-intact
- https://code.claude.com/docs/en/model-config#effort-level-of-subagents-and-teammates
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-325
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
