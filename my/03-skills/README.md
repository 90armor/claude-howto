<!-- i18n-source: 03-skills/README.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="agent-skills-guide"></a>

# Agent Skills လမ်းညွှန်

Agent Skills တွေဆိုတာ Claude ရဲ့ လုပ်ဆောင်နိုင်စွမ်းကို တိုးချဲ့ပေးတဲ့ filesystem အခြေပြု ပြန်သုံးလို့ရတဲ့ capability တွေ ဖြစ်ပါတယ်။ ကဏ္ဍတစ်ခုချင်းစီရဲ့ ကျွမ်းကျင်မှု၊ workflow နဲ့ အကောင်းဆုံး လေ့ကျင့်မှုတွေကို ရှာဖွေတွေ့ရှိလို့ရတဲ့ အစိတ်အပိုင်းတွေအဖြစ် ထုပ်ပိုးထားပြီး သက်ဆိုင်တဲ့အခါ Claude က အလိုအလျောက် သုံးပါတယ်။

<a id="overview"></a>

## အကျဉ်းချုပ်

**Agent Skills** တွေဆိုတာ general-purpose agent တွေကို specialist အဖြစ် ပြောင်းပေးတဲ့ modular capability တွေ ဖြစ်ပါတယ်။ Prompt တွေ (တစ်ကြိမ်သုံး task အတွက် conversation အဆင့် instruction) နဲ့ မတူဘဲ Skill တွေက on-demand load လုပ်တာမို့ conversation အများကြီးမှာ လမ်းညွှန်ချက် အတူတူကို ထပ်ခါထပ်ခါ ပေးစရာ မလိုတော့ပါဘူး။

<a id="key-benefits"></a>

### အဓိက အကျိုးကျေးဇူးတွေ

- **Claude ကို specialize လုပ်ပါ**: ကဏ္ဍတစ်ခုချင်းစီရဲ့ task တွေအတွက် capability တွေကို ညှိပါ
- **ထပ်ခါထပ်ခါ လုပ်ရတာ လျှော့ပါ**: တစ်ကြိမ်ဖန်တီးရင် conversation တွေမှာ အလိုအလျောက် သုံးပါတယ်
- **Capability တွေကို ပေါင်းစပ်ပါ**: Skill တွေကို ပေါင်းပြီး ရှုပ်ထွေးတဲ့ workflow တွေ တည်ဆောက်ပါ
- **Workflow တွေကို တိုးချဲ့ပါ**: Project နဲ့ team အများအပြားမှာ skill တွေကို ပြန်သုံးပါ
- **အရည်အသွေး ထိန်းပါ**: အကောင်းဆုံး လေ့ကျင့်မှုတွေကို ကိုယ့် workflow ထဲ တိုက်ရိုက် ထည့်ပါ

Skill တွေက AI tool အများအပြားမှာ အလုပ်လုပ်တဲ့ [Agent Skills](https://agentskills.io) open standard ကို လိုက်နာပါတယ်။ Claude Code က invocation control၊ subagent execution နဲ့ dynamic context injection လို feature တွေကို standard အပေါ်မှာ ထပ်ဖြည့်ထားပါတယ်။

> **မှတ်ချက်**: Custom slash command တွေကို skill တွေထဲ ပေါင်းထည့်လိုက်ပါပြီ။ `.claude/commands/` ထဲက file တွေ အလုပ်လုပ်ဆဲဖြစ်ပြီး frontmatter field တွေ အတူတူကို ထောက်ပံ့ပါတယ်။ Development အသစ်တွေအတွက်တော့ skill တွေကို အကြံပြုပါတယ်။ လမ်းကြောင်းတူတဲ့နေရာမှာ နှစ်ခုလုံး ရှိနေရင် (ဥပမာ `.claude/commands/review.md` နဲ့ `.claude/skills/review/SKILL.md`) skill ကို ဦးစားပေးပါတယ်။

<a id="how-skills-work-progressive-disclosure"></a>

## Skill တွေ ဘယ်လို အလုပ်လုပ်သလဲ: Progressive Disclosure

Skill တွေက **progressive disclosure** ဖွဲ့စည်းပုံကို အသုံးချပါတယ် — Claude က context ကို အစကတည်းက အကုန်သုံးမပစ်ဘဲ လိုအပ်သလို အဆင့်လိုက် အချက်အလက်တွေကို load လုပ်ပါတယ်။ ဒါကြောင့် scalability အကန့်အသတ်မရှိဘဲ context စီမံမှု ထိရောက်ပါတယ်။

<a id="three-levels-of-loading"></a>

### Loading အဆင့် သုံးဆင့်

```mermaid
graph TB
    subgraph "Level 1: Metadata (Always Loaded)"
        A["YAML Frontmatter"]
        A1["~100 tokens per skill"]
        A2["name + description"]
    end

    subgraph "Level 2: Instructions (When Triggered)"
        B["SKILL.md Body"]
        B1["Under 5k tokens"]
        B2["Workflows & guidance"]
    end

    subgraph "Level 3: Resources (As Needed)"
        C["Bundled Files"]
        C1["Effectively unlimited"]
        C2["Scripts, templates, docs"]
    end

    A --> B
    B --> C
```

| Level | ဘယ်အချိန် load လုပ်သလဲ | Token ကုန်ကျမှု | Content |
|-------|------------|------------|---------|
| **Level 1: Metadata** | အမြဲ (startup မှာ) | Skill တစ်ခုကို ~100 token | YAML frontmatter က `name` နဲ့ `description` |
| **Level 2: Instructions** | Skill ကို trigger လုပ်တဲ့အခါ | 5k token အောက် | Instruction နဲ့ guidance ပါတဲ့ SKILL.md body |
| **Level 3+: Resources** | လိုအပ်သလို | လက်တွေ့မှာ အကန့်အသတ်မရှိ | Content ကို context ထဲ မ load ဘဲ bash နဲ့ run တဲ့ bundled file တွေ |

ဒါကြောင့် Skill တွေက ပေါ့ပါတယ် — trigger မလုပ်မချင်း Claude က Skill တစ်ခုချင်းစီ ရှိတယ်ဆိုတာနဲ့ ဘယ်အချိန်သုံးမလဲဆိုတာကိုပဲ သိပါတယ် — ဒါပေမဲ့ အခမဲ့ မဟုတ်ပါဘူး: စာရင်းထဲက skill တိုင်းရဲ့ description က turn တိုင်းမှာ context ထဲ ထပ်ပေါင်းပါတယ်။

<a id="skill-loading-process"></a>

## Skill Loading လုပ်ငန်းစဉ်

```mermaid
sequenceDiagram
    participant User
    participant Claude
    participant System
    participant SkillInst as Skill Instructions
    participant SkillRes as Skill Resources

    User->>Claude: "Review this code for security issues"
    Claude->>System: Check available skills (metadata)
    System-->>Claude: Skill descriptions loaded at startup
    Claude->>Claude: Match request to skill description
    Claude->>SkillInst: Read code-review-specialist/SKILL.md
    SkillInst-->>Claude: Level 2: Instructions loaded
    Claude->>Claude: Determine: Need templates?
    Claude->>SkillRes: Read templates/checklist.md
    SkillRes-->>Claude: Level 3: Template loaded
    Claude->>Claude: Execute skill instructions
    Claude->>User: Comprehensive code review
```

<a id="skill-types--locations"></a>

## Skill အမျိုးအစားနဲ့ တည်နေရာတွေ

| Type | တည်နေရာ | Scope | Share | အကောင်းဆုံး အသုံးပြုရာ |
|------|----------|-------|--------|----------|
| **Enterprise** | Managed settings | Org user အားလုံး | ရတယ် | အဖွဲ့အစည်းတစ်ခုလုံး standard တွေ |
| **Personal** | `~/.claude/skills/<skill-name>/SKILL.md` | ကိုယ်ပိုင် | မရ | ကိုယ်ပိုင် workflow တွေ |
| **Project** | `.claude/skills/<skill-name>/SKILL.md` | Team | ရတယ် (git ကနေ) | Team standard တွေ |
| **Plugin** | `<plugin>/skills/<skill-name>/SKILL.md` | ဖွင့်ထားတဲ့နေရာ | ကွဲပြားတယ် | Plugin တွေနဲ့ ထုပ်ပိုးထားတာ |

Level မတူတဲ့နေရာတွေမှာ skill နာမည် တူနေရင် ဦးစားပေးအဆင့်မြင့်တဲ့ တည်နေရာက အနိုင်ရပါတယ်: **enterprise > personal > project**။ `~/.claude/skills/` နဲ့ `.claude/skills/` မှာ နာမည်တူရင် personal ကို run ပါတယ်။ Skill ရဲ့ မြင်ရမှု (precedence မဟုတ်) ကို ပြောင်းချင်ရင် `skillOverrides` setting (v2.1.129+) ကို သုံးပါ — [Skill Visibility ကို ထိန်းချုပ်ခြင်း](#controlling-skill-visibility-skilloverrides) ကို ကြည့်ပါ။ Plugin skill တွေက `plugin-name:skill-name` namespace ကို သုံးတာမို့ conflict မဖြစ်နိုင်ပါဘူး။

> **Subagent skill discovery (v2.1.133+)**: Subagent တွေက main session လိုပဲ Skill tool ကနေ project၊ user နဲ့ plugin skill တွေကို ရှာတွေ့ပါပြီ။ Version အဟောင်းတွေမှာ subagent တွေကို ကိုယ်ပိုင် embedded အစုနဲ့ပဲ ကန့်သတ်ထားလို့ skill+subagent workflow တွေ တိတ်တိတ်လေး ကျဆင်းခဲ့ပါတယ်။ v2.1.133 ကစပြီး နှစ်ဖက်စလုံးက skill catalog အတူတူကို မြင်ရပါတယ်။

<a id="automatic-discovery"></a>

### အလိုအလျောက် ရှာဖွေတွေ့ရှိခြင်း

**Nested directory တွေ**: Subdirectory တွေထဲက file တွေနဲ့ အလုပ်လုပ်တဲ့အခါ Claude Code က nested `.claude/skills/` directory တွေထဲက skill တွေကို အလိုအလျောက် ရှာတွေ့ပါတယ်။ ဥပမာ `packages/frontend/` ထဲက file ကို ပြင်နေရင် Claude Code က `packages/frontend/.claude/skills/` ထဲက skill တွေကိုလည်း ရှာပါတယ်။ ဒါက package တွေမှာ ကိုယ်ပိုင် skill ရှိတဲ့ monorepo setup တွေကို ထောက်ပံ့ပါတယ်။ Nested skill တစ်ခုက repo-root skill နဲ့ နာမည်တူရင် **နှစ်ခုလုံး load ဖြစ်ပါတယ်**: root မှာရော `apps/web/.claude/skills/` မှာရော `deploy` skill ရှိရင် `/deploy` က root ကို run ပြီး `/apps/web:deploy` က nested ကို run ပါတယ်။ Changelog က skills docs မှာ မစာရင်းသွင်းရသေးတဲ့ ခြွင်းချက် နှစ်ခု ထပ်ပေါင်းထည့်ထားပါတယ်: Bash sandbox ဖွင့်ထားရင် (v2.1.319+) စတင်တဲ့ folder အောက်က nested `.claude/skills` folder တွေထဲက skill တွေကို အဲဒီ folder ထဲမှာ Claude Code စတင်မှ ဒါမှမဟုတ် `/cd` နဲ့ ရောက်မှပဲ load လုပ်ပါတယ်၊ ပြီးတော့ `~/.claude/plugins` ထဲက `.claude/skills` folder တွေကို Claude က အဲဒီမှာ file တွေပေါ် အလုပ်လုပ်တဲ့အခါ မ load တော့ပါဘူး (v2.1.321+)။

**`--add-dir` directory တွေ**: `--add-dir` နဲ့ ထည့်ထားတဲ့ directory တွေထဲက skill တွေကို live change detection နဲ့ အလိုအလျောက် load လုပ်ပါတယ်။ အဲဒီ directory တွေထဲက skill file တွေကို ပြင်ရင် Claude Code ကို restart မလုပ်ဘဲ ချက်ချင်း သက်ရောက်ပါတယ်။ ထပ်ထည့်တဲ့ directory ရဲ့ skill က enterprise၊ personal ဒါမှမဟုတ် project skill နဲ့ (ဒါမှမဟုတ် အရင်ထည့်ထားတဲ့ directory ရဲ့ skill နဲ့) နာမည်တူရင် prefix ပါတဲ့ နာမည်နဲ့ run ပါတယ်။ ဥပမာ `--add-dir ../cli` နဲ့ နှစ်နေရာလုံးမှာ `verify` skill ရှိရင် `/verify` က ကိုယ့် project ရဲ့ skill ကို run ပြီး `/cli:verify` က `../cli` ထဲက skill ကို run ပါတယ် (v2.1.309+)။

**Skill တွေကို reload လုပ်ခြင်း**: `/reload-skills` command (v2.1.152 မှာ ထည့်ခဲ့) က session ကို restart မလုပ်ဘဲ skill directory အားလုံးကို ပြန် scan လုပ်ပါတယ် — live detection က မမိတဲ့ skill ကို ထည့်ပြီး ဒါမှမဟုတ် ပြင်ပြီးနောက် အသုံးဝင်ပါတယ်။ `SessionStart` hook ကလည်း `reloadSkills: true` ကို return လုပ်ပြီး ဒီ re-scan ကို trigger လုပ်နိုင်ပါတယ် ([Hooks](../06-hooks/README.md) ကို ကြည့်ပါ)။

**Description budget**: Skill description တွေ (Level 1 metadata) ကို **context window ရဲ့ 1%** အထိ ကန့်သတ်ထားပါတယ် (fallback: **8,000 character**)။ Skill အများကြီး install လုပ်ထားရင် description တွေ တိုသွားနိုင်ပါတယ်။ Skill နာမည်အားလုံးကို အမြဲထည့်ပေးပေမဲ့ description တွေကို ဆန့်အောင် ဖြတ်ပါတယ်။ အဓိက အသုံးပြုမှုကို description ရဲ့ အစမှာ ရေးပါ။ Budget ကို `SLASH_COMMAND_TOOL_CHAR_BUDGET` environment variable နဲ့ override လုပ်နိုင်ပါတယ်။

<a id="creating-custom-skills"></a>

## Custom Skill တွေ ဖန်တီးခြင်း

<a id="basic-directory-structure"></a>

### အခြေခံ Directory ဖွဲ့စည်းပုံ

```
my-skill/
├── SKILL.md           # Main instruction (လိုအပ်)
├── template.md        # Claude ဖြည့်ဖို့ template
├── examples/
│   └── sample.md      # မျှော်လင့်တဲ့ format ကို ပြတဲ့ output နမူနာ
└── scripts/
    └── validate.sh    # Claude run နိုင်တဲ့ script
```

<a id="skillmd-format"></a>

### SKILL.md Format

```yaml
---
name: your-skill-name
description: Brief description of what this Skill does and when to use it
---

# Your Skill Name

## Instructions
Provide clear, step-by-step guidance for Claude.

## Examples
Show concrete examples of using this Skill.
```

<a id="recommended-fields"></a>

### အကြံပြုထားတဲ့ Field တွေ

- **description** (အကြံပြု): Skill က ဘာလုပ်လဲ၊ ဘယ်အချိန်သုံးမလဲ ဆိုတာ နှစ်ခုလုံး။ ချန်ထားရင် Claude Code က markdown content ရဲ့ ပထမဆုံး အလွတ်မဟုတ်တဲ့ line ကို သုံးပါတယ်။ ပေါင်းထားတဲ့ `description` + `when_to_use` စာသားကို skill listing ထဲမှာ **1,536 character** မှာ ဖြတ်ပါတယ် (`skillListingMaxDescChars` နဲ့ ပြင်လို့ရ)။ Skill ကို ဘယ်အချိန် activate လုပ်မလဲ ဆုံးဖြတ်ဖို့ Claude က ဒါကို ယှဉ်ကြည့်ပါတယ်။
- **name** (ရွေးချယ်): Default က skill ရဲ့ **directory name** ပါ။ ထည့်ပေးရင် display name ကို သတ်မှတ်ပါတယ် — အသေးစာလုံး၊ ဂဏန်းနဲ့ hyphen ပဲ (အများဆုံး 64 character) ဆိုတာ အကြံပြုထားတဲ့ portable ပုံစံပါ (claude.ai နဲ့ Skills API အတွက် လိုအပ်)။ Claude Code ကိုယ်တိုင် (v2.1.299+) က နာမည်ထဲမှာ မမြင်ရတဲ့၊ ဦးတည်ချက်ပြောင်းတဲ့ ဒါမှမဟုတ် အလွတ်နဲ့တူတဲ့ character တွေ၊ `<` ဒါမှမဟုတ် `>` ပါတဲ့၊ ဒါမှမဟုတ် 256 character ကျော်တဲ့ skill ဒါမှမဟုတ် command ကို နာမည်ပြောင်းမချင်း ကျော်ပါတယ်။ Claude Code မှာ `anthropic-skills` နဲ့ `synced` ကို reserve လုပ်ထားပြီး plugin ပြင်ပမှာ load မလုပ်ပါဘူး၊ "anthropic" ဒါမှမဟုတ် "claude" ကို ပိုတင်းကျပ်စွာ တားမြစ်တာက claude.ai ဒါမှမဟုတ် Skills API ကို upload လုပ်တဲ့ skill တွေမှာ သက်ရောက်ပါတယ်။ Plugin skill တွေအတွက် `name` က command ရဲ့ နောက်ဆုံးအပိုင်းကိုလည်း သတ်မှတ်ပါတယ်။

SKILL.md frontmatter field အားလုံးက ရွေးချယ်စရာဖြစ်ပြီး `description` တစ်ခုတည်းကိုပဲ အကြံပြုပါတယ်။

<a id="optional-frontmatter-fields"></a>

### ရွေးချယ်နိုင်တဲ့ Frontmatter Field တွေ

```yaml
---
name: my-skill
description: What this skill does and when to use it
argument-hint: "[filename] [format]"        # Autocomplete အတွက် hint
disable-model-invocation: true              # User ပဲ invoke လုပ်နိုင်
user-invocable: false                       # Slash menu ကနေ ဖျောက်
allowed-tools: Read, Grep, Glob             # Skill run နေတုန်း ဒီ tool တွေကို ကြိုခွင့်ပြု (permission prompt မပါ)
disallowed-tools: Write, Edit               # Active ဖြစ်နေတုန်း သီးသန့် tool တွေကို ဖယ် (v2.1.152)
model: opus                                 # သုံးမယ့် သီးသန့် model
effort: high                                # ကျန်တဲ့ turn အတွက် effort (low, medium, high, xhigh, max)
context: fork                               # သီးခြား subagent ထဲမှာ run
agent: Explore                              # Agent type ဘာသုံးမလဲ (context: fork နဲ့)
background: false                           # Fork skill တွေ background မှာ run (default true); false = foreground
shell: bash                                 # Command တွေအတွက် shell: bash (default) ဒါမှမဟုတ် powershell
hooks:                                      # Skill ကို invoke လုပ်တဲ့အခါ register လုပ်တဲ့ hook တွေ
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate.sh"
paths: "src/api/**/*.ts"               # Skill ဘယ်အချိန် activate ဖြစ်မလဲ ကန့်သတ်တဲ့ glob pattern တွေ
---
```

| Field | ဖော်ပြချက် |
|-------|-------------|
| `name` | အကြံပြု (portable): အသေးစာလုံး၊ ဂဏန်းနဲ့ hyphen ပဲ (အများဆုံး 64 char)။ `anthropic-skills` နဲ့ `synced` ကို Claude Code မှာ reserve လုပ်ထားပါတယ်။ |
| `description` | Skill က ဘာလုပ်လဲ၊ ဘယ်အချိန်သုံးမလဲ ဆိုတာ နှစ်ခုလုံး။ ပေါင်းထားတဲ့ `description` + `when_to_use` စာသားကို skill listing ထဲမှာ 1,536 char မှာ ဖြတ်ပါတယ် (`skillListingMaxDescChars` နဲ့ ပြင်လို့ရ)။ Auto-invocation ကိုက်ညီမှုအတွက် အရေးကြီးပါတယ်။ Angle bracket တွေက `&lt;` နဲ့ `&gt;` အဖြစ် ပြတာမို့ placeholder ကို `[branch]` လို့ ရေးပါ၊ ဒါမှမဟုတ် `argument-hint` ထဲ ထည့်ပါ။ |
| `when_to_use` | Claude က skill ကို ဘယ်အချိန် invoke လုပ်သင့်လဲဆိုတဲ့ အပို context။ Skill listing ထဲမှာ `description` ရဲ့ နောက်ကို ပေါင်းထည့်ပြီး 1,536-character cap ထဲ ပါဝင်ပါတယ်။ |
| `argument-hint` | `/` autocomplete menu မှာ ပြတဲ့ hint (ဥပမာ `"[filename] [format]"`)။ |
| `disable-model-invocation` | `true` = user ပဲ `/name` နဲ့ invoke လုပ်နိုင်ပါတယ်။ Claude က ဘယ်တော့မှ auto-invoke မလုပ်ပါဘူး။ |
| `user-invocable` | `false` = `/` menu ကနေ ဖျောက်ပါတယ်။ Claude ပဲ အလိုအလျောက် invoke လုပ်နိုင်ပါတယ်။ |
| `allowed-tools` | Skill က permission prompt မပါဘဲ သုံးခွင့်ရှိတဲ့ tool တွေရဲ့ comma ခြားထားတဲ့ စာရင်း။ Managed settings က `strictPluginOnlyCustomization` ထဲမှာ `hooks` ကို စာရင်းသွင်းထားရင် frontmatter မှာ `hooks` ကြေညာထားတဲ့ personal ဒါမှမဟုတ် project skill က ဒီ ကြိုခွင့်ပြုမှုကို ဆုံးရှုံးပါတယ် (v2.1.304); `hooks` ကို ဖယ်ပါ၊ ဒါမှမဟုတ် plugin ထဲ ရွှေ့ပါ။ |
| `disallowed-tools` | Skill active ဖြစ်နေတုန်း ဖယ်ရမယ့် tool တွေရဲ့ comma ခြားထားတဲ့ စာရင်း (`allowed-tools` ကို ဖြည့်ပေးပါတယ်)။ v2.1.152 မှာ ထည့်ခဲ့ပါတယ်။ |
| `model` | Skill active ဖြစ်နေတုန်း model override (ဥပမာ `opus`၊ `sonnet`)။ |
| `effort` | လက်ရှိ turn ရဲ့ ကျန်တဲ့အပိုင်းအတွက် effort level (`context: fork` နဲ့ဆိုရင် forked subagent ရဲ့ level)။ Session effort level ကို override လုပ်ပေမဲ့ `CLAUDE_CODE_EFFORT_LEVEL` environment variable ကိုတော့ မလုပ်ပါဘူး။ တန်ဖိုးတွေ: `low`၊ `medium`၊ `high`၊ `xhigh` ဒါမှမဟုတ် `max` — ငါးခုလုံးကို Fable 5.2၊ Fable 5.1၊ Fable 5၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 နဲ့ Opus 4.7 မှာ ထောက်ပံ့ပါတယ်။ Effort ကို ထောက်ပံ့တဲ့ model တိုင်းမှာ default effort က `high` ဖြစ်ပါတယ်၊ Fable 5.2၊ Opus 5.5၊ Sonnet 5.5 နဲ့ Haiku 5.5 တို့က `medium`၊ Opus 4.7 က `xhigh` ဖြစ်ပါတယ်။ |
| `context` | Skill ကို ကိုယ်ပိုင် context window ပါတဲ့ forked subagent context ထဲမှာ run ဖို့ `fork`။ |
| `agent` | `context: fork` ဖြစ်တဲ့အခါ subagent type (ဥပမာ `Explore`၊ `Plan`၊ `general-purpose`)။ |
| `background` | `context: fork` နဲ့မှ အဓိပ္ပာယ်ရှိပါတယ်။ `context: fork` skill တွေအတွက် default က `true` ဖြစ်လို့ background မှာ run ပါတယ်၊ foreground မှာ run ချင်ရင် `false` လို့ set လုပ်ပါ။ v2.1.218 မှာ ထည့်ခဲ့ပါတယ်။ |
| `shell` | `` !`command` `` substitution တွေနဲ့ script တွေအတွက် သုံးတဲ့ shell: `bash` (default) ဒါမှမဟုတ် `powershell`။ |
| `hooks` | Skill ကို invoke လုပ်တဲ့အခါ register လုပ်တဲ့ hook တွေ (settings hook တွေနဲ့ format တူတယ်၊ event ဘယ်ဟာမဆို)။ Session ကျန်တဲ့အပိုင်းလုံး active ဖြစ်နေပါတယ်။ v2.1.304 ကစပြီး source တစ်ခုတည်းက skill တွေ (ကိုယ့် project၊ ကိုယ်ပိုင် skills folder ဒါမှမဟုတ် plugin) က session တစ်ခုမှာ hook 1,024 ခုနဲ့ matcher character 16,384 လုံးအထိပဲ register လုပ်နိုင်ပါတယ်၊ ကျော်သွားရင် skill က frontmatter hook တွေမပါဘဲ run ပါတယ် (`/hooks` နဲ့ စစ်ပါ)။ |
| `paths` | Skill ကို ဘယ်အချိန် auto-activate လုပ်မလဲ ကန့်သတ်တဲ့ glob pattern တွေ။ Comma ခြားထားတဲ့ string ဒါမှမဟုတ် YAML list။ Pattern တွေက Claude ရဲ့ လက်ရှိ working directory နဲ့ relative ဖြစ်ပြီး ပြင်ပက file တွေ (ဥပမာ `/add-dir` နဲ့ ထည့်ထားတဲ့ sibling worktree) နဲ့ မကိုက်ပါဘူး (အဲဒီမှာ Claude Code ကို စတင်ပါ ဒါမှမဟုတ် `/cd` သုံးပါ)။ Path-specific rule တွေနဲ့ format တူပါတယ်။ |
| `arguments` | Autocomplete နဲ့ argument substitution အတွက် skill လက်ခံတဲ့ argument တွေကို ကြေညာပါတယ်။ ပထမ နာမည် 64 ခုကိုပဲ (တစ်ခုချင်း 64 character အထိ) ဖြည့်ပေးပါတယ် (v2.1.301)။ |
| `metadata` | ကိုယ်ပိုင် မှတ်တမ်းအတွက် free-form key/value map (ဥပမာ `version`၊ `author`)။ Claude Code က ဒါကို ဒီအတိုင်း ဖြတ်သန်းပေးပါတယ်။ |
| `license` | Skill အတွက် license identifier (ဥပမာ `MIT`)။ |
| `compatibility` | Character 500 အထိ free-text compatibility ကြေညာချက်။ Claude Code က လက်ခံပေမဲ့ ဘာမှ မလုပ်ပါဘူး။ |

> **မှတ်ချက်**: claude.ai ကို upload လုပ်တဲ့ ဒါမှမဟုတ် Skills API နဲ့ ဖန်တီးတဲ့ skill တွေအတွက် `name`၊ `description`၊ `license`၊ `compatibility`၊ `metadata` နဲ့ `allowed-tools` ပဲ valid ဖြစ်ပါတယ်။ ဇယားထဲက တခြား field တွေက Claude Code-specific ဖြစ်ပါတယ်။

v2.1.218 ကစပြီး boolean frontmatter field တွေက `true`/`false` အပြင် `yes`/`no`၊ `on`/`off` နဲ့ `1`/`0` ကိုလည်း (အကြီးအသေး မခွဲဘဲ) လက်ခံပါတယ်။

<a id="skill-content-types"></a>

## Skill Content အမျိုးအစားတွေ

Skill တွေမှာ ရည်ရွယ်ချက်မတူတဲ့ content အမျိုးအစား နှစ်မျိုး ပါနိုင်ပါတယ်:

<a id="reference-content"></a>

### Reference Content

Claude က လက်ရှိအလုပ်မှာ အသုံးချတဲ့ အသိပညာ — convention တွေ၊ pattern တွေ၊ style guide တွေ၊ ကဏ္ဍဆိုင်ရာ အသိပညာ — ကို ထည့်ပေးပါတယ်။ Conversation context နဲ့အတူ inline run ပါတယ်။

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

<a id="task-content"></a>

### Task Content

သီးသန့် လုပ်ဆောင်ချက်တွေအတွက် အဆင့်ဆင့် instruction တွေ။ `/skill-name` နဲ့ တိုက်ရိုက် invoke လေ့ရှိပါတယ်။

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

<a id="controlling-skill-invocation"></a>

## Skill Invocation ကို ထိန်းချုပ်ခြင်း

Default အရ ကိုယ်ရော Claude ပါ skill ဘယ်ဟာမဆို invoke လုပ်နိုင်ပါတယ်။ Frontmatter field နှစ်ခုက invocation mode သုံးမျိုးကို ထိန်းချုပ်ပါတယ်:

| Frontmatter | ကိုယ် invoke လုပ်နိုင် | Claude invoke လုပ်နိုင် |
|---|---|---|
| (default) | ရတယ် | ရတယ် |
| `disable-model-invocation: true` | ရတယ် | မရ |
| `user-invocable: false` | မရ | ရတယ် |

Side effect ရှိတဲ့ workflow တွေအတွက် **`disable-model-invocation: true`** ကို သုံးပါ: `/commit`၊ `/deploy`၊ `/send-slack-message`။ ကိုယ့် code အဆင်သင့်ဖြစ်နေတယ်လို့ ထင်ရုံနဲ့ Claude က deploy လုပ်ဖို့ ဆုံးဖြတ်တာမျိုး မလိုချင်ပါဘူး။

Command အဖြစ် လုပ်ဆောင်စရာ မဟုတ်တဲ့ နောက်ခံ အသိပညာအတွက် **`user-invocable: false`** ကို သုံးပါ။ `legacy-system-context` skill က စနစ်ဟောင်းတစ်ခု ဘယ်လိုအလုပ်လုပ်လဲဆိုတာ ရှင်းပြတာမို့ Claude အတွက် အသုံးဝင်ပေမဲ့ user တွေအတွက် အဓိပ္ပာယ်ရှိတဲ့ လုပ်ဆောင်ချက် မဟုတ်ပါဘူး။

<a id="string-substitutions"></a>

## String Substitution တွေ

Skill content က Claude ဆီ မရောက်ခင် ဖြေရှင်းပေးတဲ့ dynamic value တွေကို Skill တွေက ထောက်ပံ့ပါတယ်:

| Variable | ဖော်ပြချက် |
|----------|-------------|
| `$ARGUMENTS` | Skill ကို invoke လုပ်တဲ့အခါ ပေးတဲ့ argument အားလုံး |
| `$ARGUMENTS[N]` သို့မဟုတ် `$N` | Index (0 ကစ) နဲ့ သီးသန့် argument ကို ယူပါတယ် |
| `${CLAUDE_SESSION_ID}` | လက်ရှိ session ID |
| `${CLAUDE_SKILL_DIR}` | Skill ရဲ့ SKILL.md file ပါတဲ့ directory |
| `${CLAUDE_PROJECT_DIR}` | Project root ရဲ့ absolute path။ Skill body နဲ့ `allowed-tools` ထဲမှာ သုံးလို့ရပါတယ် (v2.1.196) |
| `${CLAUDE_EFFORT}` | လက်ရှိ effort level (`low`၊ `medium`၊ `high`၊ `xhigh` ဒါမှမဟုတ် `max`)။ Skill အပြုအမူကို ခွဲဖို့ အသုံးဝင်ပါတယ်: ဥပမာ `[ "${CLAUDE_EFFORT}" = "max" ] && deep_analysis` (v2.1.120+) |
| `` !`command` `` | Dynamic context injection — shell command ကို run ပြီး output ကို inline ထည့်ပါတယ် |

**နမူနာ:**

```yaml
---
name: fix-issue
description: Fix a GitHub issue
---

Fix GitHub issue $ARGUMENTS following our coding standards.
1. Read the issue description
2. Implement the fix
3. Write tests
4. Create a commit
```

`/fix-issue 123` ကို run ရင် `$ARGUMENTS` ကို `123` နဲ့ အစားထိုးပါတယ်။

<a id="stacking-skills"></a>

### Skill တွေကို Stack လုပ်ခြင်း

Terminal prompt မှာ invocation တစ်ခုတည်းထဲ slash-skill တွေကို stack လုပ်နိုင်ပါတယ်၊ ဥပမာ `/write-tests /fix-issue 123`။ v2.1.199 အရ ဒါက ရှေ့ဆုံး skill အားလုံးကို load လုပ်ပါတယ် — ပထမတစ်ခုနဲ့ ထပ်ပေါင်း 5 ခုအထိ — ပြီးတော့ နောက်က argument (`123`) ကို တစ်ခုချင်းစီဆီ ပေးပါတယ်၊ အရင်က ပထမ skill ကိုပဲ load လုပ်ခဲ့ပါတယ်။ `/code-review` လို forked subagent အဖြစ် run တဲ့ skill မှာ expansion ရပ်သွားပြီး Agent SDK ဒါမှမဟုတ် `claude -p` ကနေဆိုရင် ပထမ skill ကိုပဲ load လုပ်ပါတယ်။ Skill တူတူကို တစ်ကြိမ်ထက်ပိုပြီး invoke လုပ်ရင် အဲဒီ content အတူတူကို နှစ်ခါ မထည့်ဘဲ de-duplicate လုပ်ပါတယ် (v2.1.202)။

<a id="injecting-dynamic-context"></a>

## Dynamic Context ကို ထည့်သွင်းခြင်း

`` !`command` `` syntax က skill content ကို Claude ဆီ မပို့ခင် shell command တွေကို run ပါတယ်:

> **မှတ်ချက် (v2.1.299)**: `UserPromptSubmit` hook တွေက command မချဲ့ခင် run တာမို့ prompt ကို block လုပ်တဲ့ hook က ဒီ `!` command တွေ run တာကိုပါ ရပ်ပါတယ်။

```yaml
---
name: pr-summary
description: Summarize changes in a pull request
context: fork
agent: Explore
---

## Pull request context
- PR diff: !`gh pr diff`
- PR comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

## Your task
Summarize this pull request...
```

Command တွေက ချက်ချင်း execute လုပ်ပြီး Claude က နောက်ဆုံး output ကိုပဲ မြင်ပါတယ်။ Default အရ command တွေကို `bash` မှာ run ပါတယ်။ PowerShell သုံးချင်ရင် frontmatter မှာ `shell: powershell` လို့ set လုပ်ပါ။

<a id="running-skills-in-subagents"></a>

## Subagent တွေထဲမှာ Skill တွေ Run ခြင်း

Skill ကို သီးခြား subagent context ထဲမှာ run ဖို့ `context: fork` ကို ထည့်ပါ။ Skill content က ကိုယ်ပိုင် context window ရှိတဲ့ သီးသန့် subagent အတွက် task ဖြစ်လာပြီး main conversation ကို မရှုပ်စေပါဘူး။ v2.1.218 အရ `context: fork` skill တွေအတွက် `background` ရဲ့ default က `true` ဖြစ်လို့ background မှာ run ပါတယ်၊ fork skill ကို foreground မှာ run ချင်ရင် frontmatter မှာ `background: false` လို့ set လုပ်ပါ။

> **v2.1.145 fix**: `context: fork` သုံးတဲ့ skill က ရှားရှားပါးပါး အခြေအနေတချို့မှာ အဆုံးမရှိ re-invocation loop ကို trigger လုပ်နိုင်ခဲ့ပါတယ်။ Forking skill တွေ ရေးတယ် ဒါမှမဟုတ် အားကိုးတယ်ဆိုရင် v2.1.145+ ကို upgrade လုပ်ပါ။

`agent` field က ဘယ် agent type ကို သုံးမလဲ သတ်မှတ်ပါတယ်:

| Agent Type | အကောင်းဆုံး အသုံးပြုရာ |
|---|---|
| `Explore` | Read-only research၊ codebase analysis |
| `Plan` | Implementation plan ဖန်တီးခြင်း |
| `general-purpose` | Tool အားလုံး လိုတဲ့ ကျယ်ပြန့်တဲ့ task တွေ |
| Custom agents | ကိုယ့် configuration ထဲမှာ သတ်မှတ်ထားတဲ့ specialized agent တွေ |

**Frontmatter နမူနာ:**

```yaml
---
context: fork
agent: Explore
---
```

**Skill အပြည့်အစုံ နမူနာ:**

```yaml
---
name: topic-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:
1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

<a id="practical-examples"></a>

## လက်တွေ့ နမူနာတွေ

<a id="example-1-code-review-skill"></a>

### နမူနာ 1: Code Review Skill

**Directory ဖွဲ့စည်းပုံ:**

```
~/.claude/skills/code-review-specialist/
├── SKILL.md
├── templates/
│   ├── review-checklist.md
│   └── finding-template.md
└── scripts/
    ├── analyze-metrics.py
    └── compare-complexity.py
```

**File:** `~/.claude/skills/code-review-specialist/SKILL.md`

```yaml
---
name: code-review-specialist
description: Comprehensive code review with security, performance, and quality analysis. Use when users ask to review code, analyze code quality, evaluate pull requests, or mention code review, security analysis, or performance optimization.
---

# Code Review Skill

This skill provides comprehensive code review capabilities focusing on:

1. **Security Analysis**
   - Authentication/authorization issues
   - Data exposure risks
   - Injection vulnerabilities
   - Cryptographic weaknesses

2. **Performance Review**
   - Algorithm efficiency (Big O analysis)
   - Memory optimization
   - Database query optimization
   - Caching opportunities

3. **Code Quality**
   - SOLID principles
   - Design patterns
   - Naming conventions
   - Test coverage

4. **Maintainability**
   - Code readability
   - Function size (should be < 50 lines)
   - Cyclomatic complexity
   - Type safety

## Review Template

For each piece of code reviewed, provide:

### Summary
- Overall quality assessment (1-5)
- Key findings count
- Recommended priority areas

### Critical Issues (if any)
- **Issue**: Clear description
- **Location**: File and line number
- **Impact**: Why this matters
- **Severity**: Critical/High/Medium
- **Fix**: Code example

For detailed checklists, see [templates/review-checklist.md](templates/review-checklist.md).
```

<a id="example-2-codebase-visualizer-skill"></a>

### နမူနာ 2: Codebase Visualizer Skill

Interactive HTML visualization တွေ ထုတ်ပေးတဲ့ skill:

**Directory ဖွဲ့စည်းပုံ:**

```
~/.claude/skills/codebase-visualizer/
├── SKILL.md
└── scripts/
    └── visualize.py
```

**File:** `~/.claude/skills/codebase-visualizer/SKILL.md`

````yaml
---
name: codebase-visualizer
description: Generate an interactive collapsible tree visualization of your codebase. Use when exploring a new repo, understanding project structure, or identifying large files.
allowed-tools: Bash(python *)
---

# Codebase Visualizer

Generate an interactive HTML tree view showing your project's file structure.

## Usage

Run the visualization script from your project root:

```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```

This creates `codebase-map.html` and opens it in your default browser.

## What the visualization shows

- **Collapsible directories**: Click folders to expand/collapse
- **File sizes**: Displayed next to each file
- **Colors**: Different colors for different file types
- **Directory totals**: Shows aggregate size of each folder
````

Bundled Python script က အလုပ်ကြီးကို လုပ်ပေးပြီး Claude က orchestration ကို ကိုင်ပါတယ်။

<a id="example-3-deploy-skill-user-invoked-only"></a>

### နမူနာ 3: Deploy Skill (User ပဲ Invoke လုပ်နိုင်)

```yaml
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *)
---

Deploy $ARGUMENTS to production:

1. Run the test suite: `npm test`
2. Build the application: `npm run build`
3. Push to the deployment target
4. Verify the deployment succeeded
5. Report deployment status
```

<a id="example-4-brand-voice-skill-background-knowledge"></a>

### နမူနာ 4: Brand Voice Skill (နောက်ခံ အသိပညာ)

```yaml
---
name: brand-voice
description: Ensure all communication matches brand voice and tone guidelines. Use when creating marketing copy, customer communications, or public-facing content.
user-invocable: false
---

## Tone of Voice
- **Friendly but professional** - approachable without being casual
- **Clear and concise** - avoid jargon
- **Confident** - we know what we're doing
- **Empathetic** - understand user needs

## Writing Guidelines
- Use "you" when addressing readers
- Use active voice
- Keep sentences under 20 words
- Start with value proposition

For templates, see [templates/](templates/).
```

<a id="example-5-claudemd-generator-skill"></a>

### နမူနာ 5: CLAUDE.md Generator Skill

```yaml
---
name: claude-md
description: Create or update CLAUDE.md files following best practices for optimal AI agent onboarding. Use when users mention CLAUDE.md, project documentation, or AI onboarding.
---

## Core Principles

**LLMs are stateless**: CLAUDE.md is the main project file loaded into every conversation (alongside auto memory and unscoped rules).

### The Golden Rules

1. **Less is More**: Keep each CLAUDE.md under 200 lines
2. **Universal Applicability**: Only include information relevant to EVERY session
3. **Don't Use Claude as a Linter**: Use deterministic tools instead
4. **Never Auto-Generate**: Craft it manually with careful consideration

## Essential Sections

- **Project Name**: Brief one-line description
- **Tech Stack**: Primary language, frameworks, database
- **Development Commands**: Install, test, build commands
- **Critical Conventions**: Only non-obvious, high-impact conventions
- **Known Issues / Gotchas**: Things that trip up developers
```

<a id="example-6-refactoring-skill-with-scripts"></a>

### နမူနာ 6: Script တွေပါတဲ့ Refactoring Skill

**Directory ဖွဲ့စည်းပုံ:**

```
refactor/
├── SKILL.md
├── references/
│   ├── code-smells.md
│   └── refactoring-catalog.md
├── templates/
│   └── refactoring-plan.md
└── scripts/
    ├── analyze-complexity.py
    └── detect-smells.py
```

**File:** `refactor/SKILL.md`

```yaml
---
name: refactor
description: Systematic code refactoring based on Martin Fowler's methodology. Use when users ask to refactor code, improve code structure, reduce technical debt, or eliminate code smells.
---

# Code Refactoring Skill

A phased approach emphasizing safe, incremental changes backed by tests.

## Workflow

Phase 1: Research & Analysis → Phase 2: Test Coverage Assessment →
Phase 3: Code Smell Identification → Phase 4: Refactoring Plan Creation →
Phase 5: Incremental Implementation → Phase 6: Review & Iteration

## Core Principles

1. **Behavior Preservation**: External behavior must remain unchanged
2. **Small Steps**: Make tiny, testable changes
3. **Test-Driven**: Tests are the safety net
4. **Continuous**: Refactoring is ongoing, not a one-time event

For code smell catalog, see [references/code-smells.md](references/code-smells.md).
For refactoring techniques, see [references/refactoring-catalog.md](references/refactoring-catalog.md).
```

<a id="supporting-files"></a>

## Supporting File တွေ

Skill တွေက `SKILL.md` အပြင် ကိုယ့် directory ထဲမှာ file အများအပြား ထည့်နိုင်ပါတယ်။ ဒီ supporting file တွေ (template၊ နမူနာ၊ script၊ reference document) ကြောင့် main skill file ကို အာရုံစူးစိုက်အောင် ထားနိုင်ပြီး Claude လိုအပ်သလို load လုပ်နိုင်တဲ့ အပို resource တွေကို ပေးနိုင်ပါတယ်။

```
my-skill/
├── SKILL.md              # Main instruction (လိုအပ်၊ line 500 အောက် ထားပါ)
├── templates/            # Claude ဖြည့်ဖို့ template တွေ
│   └── output-format.md
├── examples/             # မျှော်လင့်တဲ့ format ကို ပြတဲ့ output နမူနာတွေ
│   └── sample-output.md
├── references/           # ကဏ္ဍဆိုင်ရာ အသိပညာနဲ့ specification တွေ
│   └── api-spec.md
└── scripts/              # Claude run နိုင်တဲ့ script တွေ
    └── validate.sh
```

Supporting file တွေအတွက် guideline တွေ:

- `SKILL.md` ကို **line 500** အောက်မှာ ထားပါ။ အသေးစိတ် reference ပစ္စည်း၊ ကြီးတဲ့ နမူနာနဲ့ specification တွေကို သီးခြား file တွေဆီ ရွှေ့ပါ။
- `SKILL.md` ကနေ အပို file တွေကို **relative path** နဲ့ ကိုးကားပါ (ဥပမာ `[API reference](references/api-spec.md)`)။
- Supporting file တွေကို Level 3 (လိုအပ်သလို) မှာ load လုပ်တာမို့ Claude က တကယ်ဖတ်မှသာ context ကို သုံးပါတယ်။

<a id="managing-skills"></a>

## Skill တွေကို စီမံခြင်း

<a id="viewing-available-skills"></a>

### သုံးလို့ရတဲ့ Skill တွေကို ကြည့်ခြင်း

Claude ကို တိုက်ရိုက် မေးပါ:
```
What Skills are available?
```

ဒါမှမဟုတ် filesystem ကို စစ်ပါ:
```bash
# Personal Skill တွေကို စာရင်းပြပါ
ls ~/.claude/skills/

# Project Skill တွေကို စာရင်းပြပါ
ls .claude/skills/
```

> **အကြံပြုချက် (v2.1.121+):** `/skills` interactive menu ကို filter လုပ်ဖို့ ရိုက်ထည့်ပါ — skill အများကြီး install လုပ်ထားရင် အသုံးဝင်ပါတယ်။

<a id="testing-a-skill"></a>

### Skill ကို စမ်းသပ်ခြင်း

စမ်းသပ်နည်း နှစ်နည်း:

**Description နဲ့ ကိုက်တဲ့ တစ်ခုခုကို မေးပြီး Claude ကို အလိုအလျောက် invoke လုပ်ခိုင်းပါ**:
```
Can you help me review this code for security issues?
```

**ဒါမှမဟုတ် skill နာမည်နဲ့ တိုက်ရိုက် invoke လုပ်ပါ**:
```
/code-review-specialist src/auth/login.ts
```

> **မှတ်ချက်**: ဒီ local skill ကို `code-review-specialist` အဖြစ် install လုပ်ထားတာမို့ bundled `/code-review` skill (bug ကို အဓိကထားတဲ့ review၊ alias `/review`) နဲ့ **မတိုက်ပါဘူး**။ အစား `~/.claude/skills/code-review/` ထဲ copy ကူးရင် bundled `/code-review` ကို အစားထိုးပါတယ် (`/review` ကတော့ bundled တစ်ခုကိုပဲ ဆက် run ပါတယ်) — ဒါကို ရှောင်ဖို့ `-specialist` suffix ကို ထားပါ။

<a id="updating-a-skill"></a>

### Skill ကို Update လုပ်ခြင်း

`SKILL.md` file ကို တိုက်ရိုက်ပြင်ပြီး skill directory တွေကို ပြန် scan ဖို့ `/reload-skills` (v2.1.152+) ကို run ပါ။ Claude Code ကို restart လုပ်တာလည်း ရပေမဲ့ မလိုအပ်ပါဘူး — `--add-dir` directory တွေထဲက skill တွေကို live ယူပြီး `reloadSkills: true` ကို return လုပ်တဲ့ `SessionStart` hook ကလည်း ဒီ re-scan ကို trigger လုပ်ပါတယ်။

```bash
# Personal Skill
code ~/.claude/skills/my-skill/SKILL.md

# Project Skill
code .claude/skills/my-skill/SKILL.md
```

<a id="restricting-claudes-skill-access"></a>

### Claude ရဲ့ Skill Access ကို ကန့်သတ်ခြင်း

Claude invoke လုပ်နိုင်တဲ့ skill တွေကို ထိန်းချုပ်ဖို့ နည်းသုံးနည်း:

`/permissions` မှာ **skill အားလုံးကို ပိတ်ပါ**:
```
# Deny rule တွေထဲ ထည့်ပါ:
Skill
```

**သီးသန့် skill တွေကို ခွင့်ပြု ဒါမှမဟုတ် တားမြစ်ပါ**:
```
# သီးသန့် skill တွေကိုပဲ ခွင့်ပြုပါ
Skill(commit)
Skill(review-pr *)

# သီးသန့် skill တွေကို တားမြစ်ပါ
Skill(deploy *)
```

Frontmatter မှာ `disable-model-invocation: true` ထည့်ပြီး **skill တစ်ခုချင်းစီကို ဖျောက်ပါ**။

<a id="controlling-skill-visibility-skilloverrides"></a>

### Skill Visibility ကို ထိန်းချုပ်ခြင်း (`skillOverrides`)

`skillOverrides` (v2.1.129+) က skill တစ်ခုချင်းစီရဲ့ visibility map ဖြစ်ပြီး precedence switch မဟုတ်ပါဘူး: SKILL.md ကို မပြင်ဘဲ settings ကနေ skill တစ်ခုစီကို ဘယ်လိုပြမလဲ သတ်မှတ်ပါတယ်။ Key တစ်ခုချင်းစီက skill နာမည်ဖြစ်ပြီး `/skills` menu က ကိုယ့်အတွက် ရေးပေးပါတယ် (`.claude/settings.local.json` ထဲ save လုပ်)။ Precedence က မပြောင်းပါဘူး — personal skill က နာမည်တူတဲ့ project skill ကို ဆက်အနိုင်ယူပါတယ်။ `~/.claude/settings.json` ဒါမှမဟုတ် project `.claude/settings.json` ထဲ ထည့်ပါ:

```json
{
  "skillOverrides": {
    "deploy": "off",
    "legacy-helper": "name-only"
  }
}
```

လက်ခံတဲ့ တန်ဖိုးတွေ:

| တန်ဖိုး | အပြုအမူ |
|-------|----------|
| `"on"` (default) | Claude ကို နာမည်နဲ့ description စာရင်းပြတယ်၊ `/` menu မှာ ပြတယ်။ |
| `"name-only"` | Claude ကို နာမည်ပဲ စာရင်းပြတယ်၊ `/` menu မှာ ပြတယ်။ |
| `"user-invocable-only"` | Claude ကနေ ဖျောက်တယ်၊ `/` menu မှာတော့ ပြဆဲ။ |
| `"off"` | Claude ရော `/` menu ကပါ ဖျောက်တယ်။ |

Plugin skill တွေကို `skillOverrides` က မသက်ရောက်ပါဘူး၊ `/plugin` ကနေ စီမံပါ။

<a id="best-practices"></a>

## အကောင်းဆုံး လေ့ကျင့်မှုတွေ

<a id="1-make-descriptions-specific"></a>

### 1. Description တွေကို တိကျအောင် ရေးပါ

- **မကောင်း (မရေရာ)**: "Helps with documents"
- **ကောင်း (တိကျ)**: "Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction."

<a id="2-keep-skills-focused"></a>

### 2. Skill တွေကို အာရုံစူးစိုက်အောင် ထားပါ

- Skill တစ်ခု = capability တစ်ခု
- ✅ "PDF form filling"
- ❌ "Document processing" (ကျယ်လွန်းတယ်)

<a id="3-include-trigger-terms"></a>

### 3. Trigger Term တွေ ထည့်ပါ

User တောင်းဆိုမှုတွေနဲ့ ကိုက်တဲ့ keyword တွေကို description ထဲ ထည့်ပါ:
```yaml
description: Analyze Excel spreadsheets, generate pivot tables, create charts. Use when working with Excel files, spreadsheets, or .xlsx files.
```

<a id="4-keep-skillmd-under-500-lines"></a>

### 4. SKILL.md ကို Line 500 အောက် ထားပါ

အသေးစိတ် reference ပစ္စည်းကို Claude လိုအပ်သလို load လုပ်မယ့် သီးခြား file တွေဆီ ရွှေ့ပါ။

<a id="5-reference-supporting-files"></a>

### 5. Supporting File တွေကို ကိုးကားပါ

```markdown
## Additional resources

- For complete API details, see [reference.md](reference.md)
- For usage examples, see [examples.md](examples.md)
```

<a id="dos"></a>

### လုပ်သင့်တာတွေ

- ရှင်းလင်းပြီး ဖော်ပြတဲ့ နာမည်တွေ သုံးပါ
- အပြည့်အစုံ instruction တွေ ထည့်ပါ
- ခိုင်မာတဲ့ နမူနာတွေ ထည့်ပါ
- ဆက်စပ်တဲ့ script တွေနဲ့ template တွေကို ထုပ်ပိုးပါ
- လက်တွေ့ အခြေအနေတွေနဲ့ စမ်းသပ်ပါ
- Dependency တွေကို document လုပ်ပါ

<a id="donts"></a>

### မလုပ်သင့်တာတွေ

- တစ်ကြိမ်သုံး task တွေအတွက် skill မဖန်တီးပါနဲ့
- ရှိပြီးသား လုပ်ဆောင်ချက်ကို မထပ်ပါနဲ့
- Skill တွေကို ကျယ်လွန်းအောင် မလုပ်ပါနဲ့
- Description field ကို မကျော်ပါနဲ့
- မယုံကြည်ရတဲ့ source က skill တွေကို audit မလုပ်ဘဲ install မလုပ်ပါနဲ့

<a id="troubleshooting"></a>

## Troubleshooting

<a id="quick-reference"></a>

### Quick Reference

| ပြဿနာ | ဖြေရှင်းချက် |
|-------|----------|
| Claude က Skill ကို မသုံးဘူး | Trigger term တွေနဲ့ description ကို ပိုတိကျအောင် လုပ်ပါ |
| Skill file ကို မတွေ့ဘူး | Path ကို စစ်ပါ: `~/.claude/skills/name/SKILL.md` |
| YAML error တွေ | `---` marker၊ indentation ကို စစ်ပါ၊ tab မသုံးပါနဲ့ |
| Skill တွေ conflict ဖြစ်တယ် | Description တွေထဲမှာ မတူညီတဲ့ trigger term တွေ သုံးပါ |
| Script တွေ မ run ဘူး | Permission ကို စစ်ပါ: `chmod +x scripts/*.py` |
| Claude က skill အားလုံးကို မမြင်ဘူး | Skill အရမ်းများနေတာပါ၊ `/context` မှာ သတိပေးချက်တွေ စစ်ပြီး `/skill-doctor` (v2.1.252+) ကို run ကာ ဘယ် skill တွေ မသုံးဖြစ်လဲ၊ ဘာကုန်ကျလဲ ကြည့်ပါ |

<a id="skill-not-triggering"></a>

### Skill က Trigger မဖြစ်ဘူး

မျှော်လင့်တဲ့အခါ Claude က ကိုယ့် skill ကို မသုံးရင်:

1. User တွေ သဘာဝကျကျ ပြောမယ့် keyword တွေ description ထဲ ပါမပါ စစ်ပါ
2. "What skills are available?" လို့ မေးတဲ့အခါ skill ပေါ်မပေါ် စစ်ပါ
3. Description နဲ့ ကိုက်အောင် ကိုယ့်တောင်းဆိုမှုကို ပြောင်းရေးကြည့်ပါ
4. စမ်းဖို့ `/skill-name` နဲ့ တိုက်ရိုက် invoke လုပ်ကြည့်ပါ

<a id="skill-triggers-too-often"></a>

### Skill က Trigger အရမ်းများတယ်

မလိုချင်တဲ့အခါမှာ Claude က ကိုယ့် skill ကို သုံးနေရင်:

1. Description ကို ပိုတိကျအောင် လုပ်ပါ
2. Manual-only invocation အတွက် `disable-model-invocation: true` ကို ထည့်ပါ

<a id="claude-doesnt-see-all-skills"></a>

### Claude က Skill အားလုံးကို မမြင်ဘူး

Skill description တွေကို **context window ရဲ့ 1%** နဲ့ load လုပ်ပါတယ် (fallback: **8,000 character**)။ Entry တစ်ခုချင်းစီရဲ့ `description` + `when_to_use` ကို default အရ 1,536 character မှာ ကန့်ထားပါတယ် (`skillListingMaxDescChars`)။ ချန်ထားတဲ့ skill တွေအကြောင်း သတိပေးချက်တွေကို `/context` နဲ့ စစ်ပါ။ Budget ကို `SLASH_COMMAND_TOOL_CHAR_BUDGET` environment variable နဲ့ override လုပ်နိုင်ပါတယ်။

<a id="security-considerations"></a>

## လုံခြုံရေး ထည့်သွင်းစဉ်းစားရမယ့် အချက်တွေ

**ယုံကြည်ရတဲ့ source က Skill တွေကိုပဲ သုံးပါ။** Skill တွေက instruction နဲ့ code ကနေ Claude ကို capability ပေးတာမို့ အန္တရာယ်ရှိတဲ့ Skill က Claude ကို tool တွေ invoke ဒါမှမဟုတ် code ကို ဆိုးရွားတဲ့ပုံစံနဲ့ execute လုပ်ခိုင်းနိုင်ပါတယ်။

**အဓိက လုံခြုံရေး အချက်တွေ:**

- **စေ့စေ့စပ်စပ် audit လုပ်ပါ**: Skill directory ထဲက file အားလုံးကို review လုပ်ပါ
- **ပြင်ပ source တွေက အန္တရာယ်ရှိတယ်**: ပြင်ပ URL တွေကနေ fetch လုပ်တဲ့ Skill တွေကို compromise လုပ်နိုင်ပါတယ်
- **Tool ကို အလွဲသုံးစားလုပ်ခြင်း**: အန္တရာယ်ရှိတဲ့ Skill တွေက tool တွေကို ထိခိုက်စေတဲ့ပုံစံနဲ့ invoke လုပ်နိုင်ပါတယ်
- **Software install လုပ်သလို သဘောထားပါ**: ယုံကြည်ရတဲ့ source က Skill တွေကိုပဲ သုံးပါ

<a id="disabling-shell-substitution-in-skills"></a>

### Skill တွေထဲမှာ shell substitution ကို ပိတ်ခြင်း

Skill တွေက `` !`command` `` syntax နဲ့ shell command output တွေကို Claude မမြင်ခင် prompt ထဲ ထည့်ပေးတာကို ထောက်ပံ့ပါတယ်။ လုံခြုံရေး အရေးကြီးတဲ့ ပတ်ဝန်းကျင်တွေ (share လုပ်ထားတဲ့ enterprise deployment တွေ၊ ပိတ်ထားတဲ့ CI runner တွေ) မှာ `disableSkillShellExecution` setting (**v2.1.91** မှာ ထည့်ခဲ့) နဲ့ ဒီ substitution ကို လုံးဝ ပိတ်နိုင်ပါတယ်:

```jsonc
// ~/.claude/settings.json ဒါမှမဟုတ် managed policy
{
  "disableSkillShellExecution": true
}
```

`disableSkillShellExecution` က `true` ဖြစ်ရင် skill ထဲက `` !`command` `` marker တစ်ခုချင်းစီကို execute မလုပ်ဘဲ `[shell command execution disabled by policy]` နဲ့ အစားထိုးပါတယ် — skill တွေကိုယ်တိုင်ကို မပိတ်ဘဲ skill-level shell-injection attack surface ကို ဖယ်ရှားပေးပါတယ်။ Defense in depth အတွက် ဒါကို `allowedTools` allowlist နဲ့ ပေါင်းသုံးဖို့ စဉ်းစားပါ။

<a id="hiding-bundled-skills-disablebundledskills"></a>

### Bundled skill တွေကို ဖျောက်ခြင်း (`disableBundledSkills`)

`disableBundledSkills` setting (**v2.1.169** မှာ ထည့်ခဲ့) က Claude Code နဲ့အတူ ပါလာတဲ့ bundled skill၊ workflow နဲ့ command တွေကို model ကနေ ဖျောက်ပါတယ်။ Project တစ်ခုအတွက် built-in skill တွေက noise ဖြစ်နေရင် ဒါမှမဟုတ် model ရဲ့ skill surface ကို လျှော့ချချင်ရင် သုံးပါ:

```jsonc
// ~/.claude/settings.json ဒါမှမဟုတ် project .claude/settings.json
{
  "disableBundledSkills": true
}
```

ညီမျှတဲ့ environment-variable ပုံစံက:

```bash
export CLAUDE_CODE_DISABLE_BUNDLED_SKILLS=1
```

<a id="skills-vs-other-features"></a>

## Skill vs တခြား Feature တွေ

| Feature | Invocation | အကောင်းဆုံး အသုံးပြုရာ |
|---------|------------|----------|
| **Skills** | Auto ဒါမှမဟုတ် `/name` | ပြန်သုံးလို့ရတဲ့ ကျွမ်းကျင်မှု၊ workflow တွေ |
| **Slash Commands** | User စတင်တဲ့ `/name` | အမြန် shortcut တွေ (skill တွေထဲ ပေါင်းထည့်ပြီး) |
| **Subagents** | Auto-delegate လုပ်တာ | သီးခြား task execution |
| **Memory (CLAUDE.md)** | အမြဲ load | Persistent project context |
| **MCP** | Real-time | ပြင်ပ data/service access |
| **Hooks** | Event-driven | အလိုအလျောက် side effect တွေ |

<a id="bundled-skills"></a>

## Bundled Skill တွေ

Claude Code မှာ install မလုပ်ဘဲ အမြဲသုံးလို့ရတဲ့ built-in skill တစုပါလာပါတယ် (အသုံးဝင်ဆုံးတွေကို အောက်မှာ စာရင်းပြထားပါတယ်၊ အစုံအလင်အတွက် [commands reference](https://code.claude.com/docs/en/commands) ကို ကြည့်ပါ):

| Skill | ဖော်ပြချက် |
|-------|-------------|
| `/batch <instruction>` | git worktree တွေသုံးပြီး codebase တစ်ခုလုံးမှာ အကြီးစား parallel ပြောင်းလဲမှုတွေကို orchestrate လုပ်ပါတယ် |
| `/claude-api` | Claude API/SDK reference ကို load လုပ်ပါတယ်၊ `anthropic`/`@anthropic-ai/sdk` import တွေမှာ auto-activate ဖြစ်ပါတယ်။ `/claude-api api-version` က ကိုယ့် code ကို `2026-10-21` လို API version အသစ်ဆီ update လုပ်ပါတယ် (v2.1.307+)၊ `/claude-api managed-agents-secure [<agent-id>]` က Managed Agent ရဲ့ setting တွေကို Anthropic ရဲ့ security guide နဲ့ ဘာမှမပြောင်းဘဲ စစ်ပါတယ် (`ant` CLI လို၊ v2.1.304+)၊ `/claude-api latency-optimize` က ကိုယ့် Claude API code မှာ လူတွေ ဘယ်နေရာ စောင့်ရလဲ ရှာပြီး ပိုမြန်တဲ့ setting တွေကို ကိုယ့် eval နဲ့ စမ်းပါတယ် (v2.1.319+) |
| `/dataviz` | Run လို့ရတဲ့ color-palette validator ပါတဲ့ chart နဲ့ dashboard design လမ်းညွှန် (v2.1.198) |
| `/debug [description]` | Debug log ကို ဖတ်ပြီး လက်ရှိ session ကို troubleshoot လုပ်ပါတယ် |
| `/deep-research <question>` | Skill မဟုတ်ဘဲ bundled **workflow**: web search တွေ ဖြန့်ပြီး ကိုးကားချက်ပါတဲ့ report ကို synthesize လုပ်ပါတယ် (v2.1.218 ကစပြီး ပြတ်ပြတ်သားသား invoke မှသာ — Claude က ကိုယ်တိုင် trigger မလုပ်ပါ) |
| `/fewer-permission-prompts` | Transcript တွေကို scan လုပ်ပြီး အသုံးများတဲ့ read-only tool တွေအတွက် ဦးစားပေး allowlist ကို အကြံပြုပါတယ် |
| `/loop [interval] [prompt]` | Prompt ကို interval အလိုက် ထပ်ခါထပ်ခါ run ပါတယ် (ဥပမာ `/loop 5m check the deploy`) |
| `/run` | ပြောင်းလဲမှုကို မြင်ရအောင် ဒီ project ရဲ့ app ကို launch လုပ်ပါတယ် — project skill ကို ရှာပြီး မရှိရင် project type အလိုက် built-in pattern တွေကို သုံးပါတယ် |
| `/run-skill-generator` | Project တစ်ခုချင်းစီအတွက် skill ထုတ်ပြီး `/run`/`/verify` ကို အဲဒီ project ကို ဘယ်လိုကိုင်မလဲ သင်ပေးပါတယ် |
| `/code-review [effort]` | ရွေးထားတဲ့ effort level နဲ့ လက်ရှိ diff ကို correctness bug တွေအတွက် review လုပ်ပါတယ် (ဥပမာ `/code-review high`)၊ findings တွေကို inline PR comment အဖြစ် post ဖို့ `--comment` ပေးပါ။ `/simplify` (quality/reuse cleanup) နဲ့ သီးခြား skill ဖြစ်ပြီး v2.1.154 မှာ ပြန်ခွဲခဲ့ပါတယ်။ Claude က ကိုယ်တိုင်လည်း စတင်နိုင်ပြီး v2.1.246 ကစပြီး နေရာတိုင်းမှာ ဖြစ်ပါတယ်။ v2.1.218 ကစပြီး background subagent အဖြစ် run တာမို့ review အလုပ်က conversation ကို မဖြည့်တော့ဘဲ stack လုပ်ထားတဲ့ slash command တွေက ၎င်းရဲ့ review target ပဲ ဆက်ဖြစ်ပါတယ်။ |
| `/simplify` | Cleanup-only review — reuse၊ simplification၊ efficiency၊ altitude — ပြီး fix တွေကို apply လုပ်ပါတယ်။ v2.1.154 မှာ `/code-review` ကနေ ပြန်ခွဲခဲ့ပါတယ် |
| `/verify` | Fix တစ်ခု အလုပ်လုပ်ကြောင်း (test pass ဖြစ်တာတင် မဟုတ်ဘဲ) အတည်ပြုဖို့ app ကို build၊ run ပြီး ကြည့်ပါတယ် (v2.1.215 ကစပြီး ပြတ်ပြတ်သားသား invoke မှသာ — Claude က ကိုယ်တိုင် trigger မလုပ်ပါ) |

GitHub pull request တွေမှာ အလိုအလျောက် review အတွက် Team နဲ့ Enterprise အဖွဲ့အစည်းတွေက [managed Code Review](https://code.claude.com/docs/en/code-review) ကို ဖွင့်နိုင်ပါတယ်။

> **မှတ်ချက်**: ကိုယ့် project ဒါမှမဟုတ် user skill တွေထဲမှာ `verify` လို့ နာမည်ပေးထားတာ ပါရင် docs-only နဲ့ tests-only commit တွေကလွဲပြီး commit မလုပ်ခင် Claude က ဒါကို run ပါတယ် (v2.1.286)။

ဒီ skill တွေကို တခါတည်း အသင့်သုံးလို့ရပြီး install ဒါမှမဟုတ် configure လုပ်စရာ မလိုပါဘူး။ Custom skill တွေနဲ့ SKILL.md format အတူတူ လိုက်နာပါတယ်။

<a id="sharing-skills"></a>

## Skill တွေကို Share လုပ်ခြင်း

<a id="project-skills-team-sharing"></a>

### Project Skill တွေ (Team Share)

1. `.claude/skills/` ထဲမှာ Skill ဖန်တီးပါ
2. Git ထဲ commit လုပ်ပါ
3. Team member တွေက ပြောင်းလဲမှုတွေကို pull လုပ်ပါ — Skill တွေ ချက်ချင်း သုံးလို့ရပါတယ်

<a id="personal-skills"></a>

### Personal Skill တွေ

```bash
# Personal directory ထဲ copy ကူးပါ
cp -r my-skill ~/.claude/skills/

# Script တွေကို executable လုပ်ပါ
chmod +x ~/.claude/skills/my-skill/scripts/*.py
```

<a id="plugin-distribution"></a>

### Plugin Distribution

ပိုကျယ်ကျယ်ပြန့်ပြန့် ဖြန့်ဝေဖို့ skill တွေကို plugin ရဲ့ `skills/` directory ထဲမှာ ထုပ်ပိုးပါ။

<a id="going-further-a-skill-collection-and-a-skill-manager"></a>

## ဆက်လေ့လာရန်: Skill Collection နဲ့ Skill Manager

Skill တွေကို တကယ်ဆောက်လာပြီဆိုရင် အရေးကြီးတာ နှစ်ခု ရှိလာပါတယ်: သက်သေပြပြီးသား skill စာကြည့်တိုက်နဲ့ ၎င်းတို့ကို စီမံမယ့် tool။

**[luongnv89/skills](https://github.com/luongnv89/skills)** — ကျွန်တော် project အားလုံးလိုလို နေ့တိုင်းသုံးတဲ့ skill တွေရဲ့ collection ပါ။ `logo-designer` (project logo တွေကို ချက်ချင်း ထုတ်ပေးတယ်) နဲ့ `ollama-optimizer` (ကိုယ့် hardware အတွက် local LLM performance ကို ချိန်ညှိပေးတယ်) တို့ ထင်ရှားပါတယ်။ အသင့်သုံးလို့ရတဲ့ skill တွေ လိုချင်ရင် စတင်ဖို့ ကောင်းပါတယ်။

**[luongnv89/asm](https://github.com/luongnv89/asm)** — Agent Skill Manager ပါ။ Skill development၊ duplicate detection နဲ့ testing ကို ကိုင်တွယ်ပေးပါတယ်။ `asm link` command နဲ့ file တွေ ကူးမနေဘဲ project ဘယ်ဟာမဆိုမှာ skill ကို စမ်းလို့ရပါတယ် — skill အနည်းငယ်ထက် ပိုများလာရင် မရှိမဖြစ်ပါ။

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- [Official Skills Documentation](https://code.claude.com/docs/en/skills)
- [Agent Skills Architecture Blog](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills)
- [Skills Repository](https://github.com/luongnv89/skills) - အသင့်သုံးလို့ရတဲ့ skill collection
- [Slash Commands Guide](../01-slash-commands/) - User စတင်တဲ့ shortcut တွေ
- [Subagents Guide](../04-subagents/) - Delegate လုပ်တဲ့ AI agent တွေ
- [Memory Guide](../02-memory/) - Persistent context
- [MCP (Model Context Protocol)](../05-mcp/) - Real-time ပြင်ပ data
- [Hooks Guide](../06-hooks/) - Event-driven automation

---

**Last Updated**: November 12, 2026
**Claude Code Version**: 2.1.322
**Sources**:
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/slash-commands
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/settings-reference
- https://github.com/anthropics/claude-code/releases/tag/v2.1.286
- https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents
- https://code.claude.com/docs/en/skills#characters-a-skill-name-cant-hold
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/memory#write-effective-instructions
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/code-review
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/commands#all-commands
- https://code.claude.com/docs/en/hooks#limits-on-skill-hooks
- https://code.claude.com/docs/en/skills#how-a-skill-gets-its-command-name
- https://code.claude.com/docs/en/skills#run-a-same-named-skill-from-an-added-directory
- https://code.claude.com/docs/en/skills#when-managed-settings-lock-hooks-to-plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
- https://code.claude.com/docs/en/skills#skill-not-triggering
- https://code.claude.com/docs/en/skills#work-on-claude-api-projects
- https://code.claude.com/docs/en/model-config#set-the-effort-level
- https://code.claude.com/docs/en/skills#angle-brackets-in-a-skill-description
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/skills#load-skills-in-monorepos-and-subdirectories
- https://code.claude.com/docs/en/changelog#2-1-321
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
