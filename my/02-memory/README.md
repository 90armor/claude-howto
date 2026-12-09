<!-- i18n-source: 02-memory/README.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="memory-guide"></a>

# Memory လမ်းညွှန်

Memory ကြောင့် Claude က session တွေနဲ့ conversation တွေကြားမှာ context ကို မှတ်ထားနိုင်ပါတယ်။ Memory မှာ ပုံစံ နှစ်မျိုး ရှိပါတယ်: claude.ai မှာ အလိုအလျောက် synthesis လုပ်တာနဲ့ Claude Code မှာ filesystem အခြေပြု CLAUDE.md ပါ။

<a id="overview"></a>

## အကျဉ်းချုပ်

Claude Code ရဲ့ memory က session တွေနဲ့ conversation တွေ အများကြီးကြားမှာ ဆက်ရှိနေတဲ့ persistent context ကို ပေးပါတယ်။ ယာယီ context window နဲ့ မတူဘဲ memory file တွေနဲ့ ဒါတွေ လုပ်နိုင်ပါတယ်:

- Project standard တွေကို team နဲ့ share လုပ်ခြင်း
- ကိုယ်ပိုင် development preference တွေကို သိမ်းထားခြင်း
- Directory တစ်ခုချင်းစီအတွက် rule နဲ့ configuration တွေ ထိန်းထားခြင်း
- ပြင်ပ documentation တွေကို import လုပ်ခြင်း
- Memory ကို project ရဲ့ အစိတ်အပိုင်းအဖြစ် version control လုပ်ခြင်း

Memory system က global ကိုယ်ပိုင် preference ကနေ သီးသန့် subdirectory အထိ အဆင့်အများအပြားမှာ အလုပ်လုပ်တာမို့ Claude က ဘာကို မှတ်ထားမလဲ၊ ဒီအသိကို ဘယ်လို သုံးမလဲဆိုတာကို အသေးစိတ် ထိန်းချုပ်လို့ရပါတယ်။

<a id="memory-commands-quick-reference"></a>

## Memory command တွေ အမြန် reference

| Command | ရည်ရွယ်ချက် | အသုံးပြုပုံ | ဘယ်အချိန်သုံးမလဲ |
|---------|---------|-------|-------------|
| `/init` | Project memory ကို initialize လုပ်ပါတယ် | `/init` | Project အသစ် စတဲ့အခါ၊ CLAUDE.md ကို ပထမဆုံး setup လုပ်တဲ့အခါ |
| `/memory` | Memory file တွေကို editor မှာ ပြင်ပါတယ် | `/memory` | အများကြီး update လုပ်တဲ့အခါ၊ ပြန်စီတဲ့အခါ၊ content ကို review လုပ်တဲ့အခါ |
| `#` prefix | ~~တစ်ကြောင်းတည်း memory ကို အမြန်ထည့်ခြင်း~~ **ရပ်ဆိုင်းသွားပါပြီ** | — | `/memory` ကို သုံးပါ၊ ဒါမှမဟုတ် စကားပြောသလို တောင်းပါ |
| `@path/to/file` | ပြင်ပ content ကို import လုပ်ပါတယ် | `@README.md` ဒါမှမဟုတ် `@docs/api.md` | CLAUDE.md ထဲမှာ ရှိပြီးသား documentation ကို ကိုးကားတဲ့အခါ |

<a id="quick-start-initializing-memory"></a>

## Quick Start: Memory ကို initialize လုပ်ခြင်း

<a id="the-init-command"></a>

### `/init` command

`/init` command က Claude Code မှာ project memory ကို setup လုပ်ဖို့ အမြန်ဆုံးနည်းပါ။ အခြေခံ project documentation ပါတဲ့ CLAUDE.md file တစ်ခုကို initialize လုပ်ပေးပါတယ်။

**အသုံးပြုပုံ:**

```bash
/init
```

**ဘာလုပ်ပေးသလဲ:**

- Project ထဲမှာ CLAUDE.md file အသစ်တစ်ခု ဖန်တီးပါတယ် (ပုံမှန်အားဖြင့် `./CLAUDE.md` ဒါမှမဟုတ် `./.claude/CLAUDE.md`)
- Project convention တွေနဲ့ guideline တွေကို သတ်မှတ်ပေးပါတယ်
- Session တွေကြားမှာ context ဆက်ရှိနေဖို့ အခြေခံ ချပေးပါတယ်
- Project standard တွေကို document လုပ်ဖို့ template ဖွဲ့စည်းပုံ ပေးပါတယ်

**Interactive mode အဆင့်မြှင့်:** `CLAUDE_CODE_NEW_INIT=1` ကို set လုပ်ရင် project setup ကို အဆင့်ဆင့် လမ်းပြပေးတဲ့ multi-phase interactive flow ကို ဖွင့်ပေးပါတယ်:

```bash
CLAUDE_CODE_NEW_INIT=1 claude
/init
```

**`/init` ကို ဘယ်အချိန်သုံးမလဲ:**

- Claude Code နဲ့ project အသစ် စတဲ့အခါ
- Team ရဲ့ coding standard နဲ့ convention တွေ သတ်မှတ်တဲ့အခါ
- Codebase ဖွဲ့စည်းပုံအကြောင်း documentation ဖန်တီးတဲ့အခါ
- ပူးပေါင်းဆောင်ရွက်တဲ့ development အတွက် memory hierarchy ကို setup လုပ်တဲ့အခါ

**Workflow နမူနာ:**

```markdown
# Project directory ထဲမှာ
/init

# Claude က ဒီလို ဖွဲ့စည်းပုံနဲ့ CLAUDE.md ကို ဖန်တီးပေးပါတယ်:
# Project Configuration
## Project Overview
- Name: Your Project
- Tech Stack: [Your technologies]
- Team Size: [Number of developers]

## Development Standards
- Code style preferences
- Testing requirements
- Git workflow conventions
```

<a id="quick-memory-updates"></a>

### Memory ကို အမြန် update လုပ်ခြင်း

> **မှတ်ချက်**: Inline memory အတွက် `#` shortcut ကို ရပ်ဆိုင်းလိုက်ပါပြီ။ Memory file တွေကို တိုက်ရိုက်ပြင်ဖို့ `/memory` ကို သုံးပါ၊ ဒါမှမဟုတ် Claude ကို စကားပြောသလို တစ်ခုခု မှတ်ထားခိုင်းပါ (ဥပမာ "remember that we always use TypeScript strict mode")။

Memory ထဲ အချက်အလက် ထည့်ဖို့ အကြံပြုထားတဲ့နည်းတွေက:

**နည်း 1: `/memory` command ကို သုံးခြင်း**

```bash
/memory
```

Memory file တွေကို system editor မှာ ဖွင့်ပေးလို့ တိုက်ရိုက်ပြင်နိုင်ပါတယ်။

**နည်း 2: စကားပြောသလို တောင်းခြင်း**

```
Remember that we always use TypeScript strict mode in this project.
Please add to memory: prefer async/await over promise chains.
```

Claude ကို တစ်ခုခု မှတ်ထားခိုင်းရင် auto memory ထဲ သိမ်းပါတယ်။ CLAUDE.md ကို ပြောင်းချင်ရင် "add this to CLAUDE.md" လို့ ပြောပါ၊ ဒါမှမဟုတ် `/memory` နဲ့ file ကို ကိုယ်တိုင်ပြင်ပါ။

**သမိုင်းကြောင်း reference** (အလုပ်မလုပ်တော့ပါ):

အရင်က `#` prefix shortcut နဲ့ rule တွေကို inline ထည့်လို့ရပါတယ်:

```markdown
# Always use TypeScript strict mode in this project  ← no longer works
```

ဒီပုံစံကို အားကိုးနေခဲ့ရင် `/memory` command ဒါမှမဟုတ် စကားပြောသလို တောင်းတဲ့နည်းကို ပြောင်းသုံးပါ။

<a id="the-memory-command"></a>

### `/memory` command

`/memory` command က Claude Code session တွေအတွင်းမှာ CLAUDE.md memory file တွေကို တိုက်ရိုက်ပြင်ဖို့ လမ်းဖွင့်ပေးပါတယ်။ Memory file တွေကို system editor မှာ ဖွင့်ပေးလို့ အပြည့်အစုံ ပြင်နိုင်ပါတယ်။ File က GUI editor မှာ ပွင့်တဲ့အခါ file ဖွင့်ထားတဲ့အချိန်မှာ session က မပိတ်ဆို့တော့လို့ အပြိုင် ဆက်အလုပ်လုပ်နိုင်ပါတယ် (v2.1.216)၊ Vim လို terminal editor တွေကတော့ ထွက်တဲ့အထိ terminal ကို ဆက်ပိုင်ထားပါတယ်။

**အသုံးပြုပုံ:**

```bash
/memory
```

**ဘာလုပ်ပေးသလဲ:**

- Memory file တွေကို system ရဲ့ default editor မှာ ဖွင့်ပေးပါတယ်
- အများကြီး ထပ်ထည့်တာ၊ ပြင်တာ၊ ပြန်စီတာတွေ လုပ်ခွင့်ပေးပါတယ်
- Hierarchy ထဲက memory file အားလုံးကို တိုက်ရိုက်ဖွင့်ခွင့်ပေးပါတယ်
- Session တွေကြားက persistent context ကို စီမံနိုင်စေပါတယ်

**`/memory` ကို ဘယ်အချိန်သုံးမလဲ:**

- ရှိပြီးသား memory content ကို review လုပ်တဲ့အခါ
- Project standard တွေကို အများကြီး update လုပ်တဲ့အခါ
- Memory ဖွဲ့စည်းပုံကို ပြန်စီတဲ့အခါ
- အသေးစိတ် documentation ဒါမှမဟုတ် guideline တွေ ထည့်တဲ့အခါ
- Project ဖွံ့ဖြိုးလာတာနဲ့အမျှ memory ကို ထိန်းသိမ်း update လုပ်တဲ့အခါ

**နှိုင်းယှဉ်ချက်: `/memory` vs `/init`**

| အချက် | `/memory` | `/init` |
|--------|-----------|---------|
| **ရည်ရွယ်ချက်** | ရှိပြီးသား memory file တွေကို ပြင်ပါတယ် | CLAUDE.md အသစ်ကို initialize လုပ်ပါတယ် |
| **ဘယ်အချိန်သုံးမလဲ** | Project context ကို update/ပြင်တဲ့အခါ | Project အသစ် စတဲ့အခါ |
| **လုပ်ဆောင်ချက်** | ပြင်ဖို့ editor ကို ဖွင့်ပါတယ် | Starter template ကို ထုတ်ပေးပါတယ် |
| **Workflow** | ဆက်တိုက် ထိန်းသိမ်းခြင်း | တစ်ကြိမ်တည်း setup လုပ်ခြင်း |

**Workflow နမူနာ:**

```markdown
# Memory ကို ပြင်ဖို့ ဖွင့်ပါ
/memory

# Claude က ရွေးစရာတွေ ပြပါတယ်:
# 1. Managed Policy Memory
# 2. Project Memory (./CLAUDE.md)
# 3. User Memory (~/.claude/CLAUDE.md)
# 4. Local Project Memory

# 2 (Project Memory) ကို ရွေးပါ
# Default editor မှာ ./CLAUDE.md content ပွင့်လာပါမယ်

# ပြင်ပြီး save လုပ်ကာ editor ကို ပိတ်ပါ
# Claude က update လုပ်ထားတဲ့ memory ကို အလိုအလျောက် reload လုပ်ပါတယ်
```

**Memory import တွေ သုံးခြင်း:**

CLAUDE.md file တွေက ပြင်ပ content ကို ထည့်ဖို့ `@path/to/file` syntax ကို လက်ခံပါတယ်:

```markdown
# Project Documentation
See @README.md for project overview
See @package.json for available npm commands
See @docs/architecture.md for system design

# Import from home directory using absolute path
@~/.claude/my-project-instructions.md
```

**Import ရဲ့ လုပ်ဆောင်ချက်တွေ:**

- Relative path နဲ့ absolute path နှစ်မျိုးလုံးကို လက်ခံပါတယ် (ဥပမာ `@docs/api.md` ဒါမှမဟုတ် `@~/.claude/my-project-instructions.md`)
- Recursive import ကို အများဆုံး 4 hop အထိ လက်ခံပါတယ်
- ပြင်ပနေရာက ပထမဆုံး import တွေက လုံခြုံရေးအတွက် အတည်ပြု dialog ကို ပြပါတယ်
- Import directive တွေကို markdown code span ဒါမှမဟုတ် code block ထဲမှာ မ evaluate လုပ်ပါဘူး (ဒါကြောင့် နမူနာတွေထဲမှာ document လုပ်ရင် လုံခြုံပါတယ်)
- ရှိပြီးသား documentation ကို ကိုးကားတာမို့ ထပ်နေတာတွေ ရှောင်နိုင်ပါတယ်
- ကိုးကားထားတဲ့ content ကို Claude ရဲ့ context ထဲ အလိုအလျောက် ထည့်ပေးပါတယ်

<a id="memory-architecture"></a>

## Memory ဖွဲ့စည်းပုံ

Claude Code ရဲ့ memory က hierarchy စနစ်ကို လိုက်နာပြီး scope တစ်ခုချင်းစီက ရည်ရွယ်ချက် မတူပါဘူး။ Claude Web/Desktop ရဲ့ 24 နာရီ synthesis cycle နဲ့ မတူဘဲ (အောက်က [Claude Web/Desktop ရဲ့ Memory](#memory-in-claude-webdesktop) ကို ကြည့်ပါ) Claude Code မှာ memory system နှစ်ခု ရှိပြီး နှစ်ခုလုံး session တိုင်း စတဲ့အခါ load လုပ်ကာ အချိန်မှန် timer နဲ့ မဟုတ်ဘဲ ဆက်တိုက် update လုပ်ပါတယ်:

```mermaid
graph TB
    A["Session Start"]
    B["CLAUDE.md Files<br/>(you write)"]
    C["Auto Memory<br/>(Claude writes)"]
    D["Claude Session"]
    E["Your Correction /<br/>Preference"]

    B -->|loaded in full| A
    C -->|MEMORY.md loaded| A
    A --> D
    D -->|"Remember that..."| E
    E -->|writes during session| C
    D -->|"add this to CLAUDE.md"| B
```

<a id="memory-hierarchy-in-claude-code"></a>

## Claude Code ထဲက Memory Hierarchy

Claude Code မှာ ဖြည့်စွက်ပေးတဲ့ memory system နှစ်ခု ရှိပြီး conversation တိုင်း စတဲ့အခါ နှစ်ခုလုံး load လုပ်ပါတယ်: **CLAUDE.md file တွေ** (ကိုယ်ရေးတဲ့ instruction) နဲ့ **auto memory** (Claude က ကိုယ်တိုင်ရေးတဲ့ note)။ CLAUDE.md file တွေကို **တစ်ခုနဲ့တစ်ခု override မလုပ်ဘဲ context ထဲ ပေါင်းထည့်ပါတယ်** — အထက်အဆင့်က အောက်အဆင့်ကို အစားထိုးတဲ့ တင်းကျပ်တဲ့ precedence chain မဟုတ်ပါဘူး။ `.claude/rules/*.md` file တွေကတော့ topic ဒါမှမဟုတ် path အလိုက် instruction တွေအတွက် သီးခြား ဆက်စပ်တဲ့ mechanism ဖြစ်ပါတယ်။

**CLAUDE.md file တွေရဲ့ တည်နေရာ၊ load order အတိုင်း (အကျယ်ဆုံး scope ကနေ အတိကျဆုံးအထိ):**

| Scope | တည်နေရာ | ရည်ရွယ်ချက် |
|-------|----------|---------|
| Managed policy | macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md`<br>Linux/WSL: `/etc/claude-code/CLAUDE.md`<br>Windows: `C:\Program Files\ClaudeCode\CLAUDE.md` | IT/DevOps က စီမံတဲ့ အဖွဲ့အစည်းတစ်ခုလုံးအတွက် instruction တွေ။ Managed CLAUDE.md က အရင်ဆုံး load လုပ်ပြီး `claudeMdExcludes` နဲ့ ကျော်လို့မရပါဘူး၊ ဒါပေမဲ့ CLAUDE.md loading ကို ပိတ်ထားတဲ့ session ကလည်း ဒါကို load မလုပ်ပါဘူး — မဖြစ်မနေ လိုက်နာရမယ့် rule တွေကို managed `permissions.deny` နဲ့ ပြဋ္ဌာန်းပါ။ |
| User instructions | `~/.claude/CLAUDE.md` | Project အားလုံးအတွက် ကိုယ်ပိုင် preference တွေ |
| Project instructions | `./CLAUDE.md` သို့မဟုတ် `./.claude/CLAUDE.md` | Team နဲ့ share လုပ်တဲ့ instruction တွေ၊ version control လုပ်ထားတာ။ v2.1.277 ကစပြီး working directory (ဒါမှမဟုတ် အထက်) မှာ `CLAUDE.md` ဒါမှမဟုတ် `CLAUDE.local.md` မရှိရင် `./AGENTS.md` ကို ဒီ tier အတူတူမှာပဲ load လုပ်ပါတယ် — `/config` ထဲက **Project instructions** နဲ့ ထိန်းချုပ်ပါတယ် |
| Local instructions | `./CLAUDE.local.md` | ကိုယ်ပိုင် project-specific preference တွေ၊ `.gitignore` ထဲ ထည့်ပါ |

Directory tree အတွင်းမှာ Claude Code က working directory ကနေ အပေါ်ကို တက်ပြီး ရှာပါတယ်: `foo/bar/` ကနေ launch လုပ်ရင် `foo/CLAUDE.md` က `foo/bar/CLAUDE.md` ထက် အရင် load လုပ်ပါတယ်၊ ဒါကြောင့် launch လုပ်တဲ့နေရာနဲ့ ပိုနီးတဲ့ instruction တွေကို *နောက်ဆုံး* ဖတ်ပါတယ် — override အဓိပ္ပာယ်နဲ့ "ဦးစားအပေးဆုံး" မဟုတ်ဘဲ context ထဲမှာ အနောက်ဆုံးဖြစ်နေတာပဲ ဖြစ်ပါတယ်။ Directory တစ်ခုချင်းစီထဲမှာ `CLAUDE.local.md` ကို `CLAUDE.md` ရဲ့ နောက်မှာ ထည့်ပါတယ်။ Working directory *အောက်က* subdirectory တွေထဲက CLAUDE.md နဲ့ CLAUDE.local.md file တွေကိုတော့ launch မှာ မဟုတ်ဘဲ Claude က အဲဒီ subdirectory တွေထဲက file တွေကို ဖတ်တဲ့အခါ on demand load လုပ်ပါတယ်။ v2.1.309 ကစပြီး on-demand file တစ်ခုက per-file size limit ကို ကျော်ရင် အစကိုပဲ load လုပ်ပြီး ကျန်တာကို Read လုပ်ဖို့ Claude ကို ပြောတဲ့ မှတ်ချက်နဲ့ အဆုံးသတ်ပါတယ်။ ဒါက subdirectory `CLAUDE.md`/`CLAUDE.local.md` နဲ့ သူတို့ရဲ့ `@` import တွေ၊ subdirectory ရဲ့ `.claude/rules/` ထဲက rule တွေနဲ့ `.claude/rules/` ဒါမှမဟုတ် `~/.claude/rules/` ထဲက path-scoped rule တွေကို ခြုံငုံပါတယ်။ Limit က 200K context window မှာ character 40,000 ဖြစ်ပါတယ်။ 1M window မှာတော့ Opus 4.6 နဲ့ Sonnet 4.6 အတွက် character 200,000၊ နောက်ပိုင်း model တွေအတွက် 150,000 ဖြစ်ပါတယ်။ File ကို `wc -m path/to/CLAUDE.md` နဲ့ စစ်ပါ။

အဖွဲ့အစည်းတွေက သီးခြား file ကို deploy လုပ်မယ့်အစား `claudeMd` key ကို သုံးပြီး managed CLAUDE.md content ကို `managed-settings.json` ထဲမှာ တိုက်ရိုက် ထည့်လို့လည်း ရပါတယ်။ ဒါက managed/policy settings မှာပဲ အသက်ဝင်ပါတယ် — user ဒါမှမဟုတ် project settings မှာ `claudeMd` ကို သတ်မှတ်ရင် ဘာမှ မဖြစ်ပါဘူး။

**`.claude/rules/*.md`** — topic အလိုက် modular instruction တွေ၊ `paths` frontmatter နဲ့ file path တွေကို ရွေးချယ် scope လုပ်လို့ရပါတယ်။ `paths` မပါတဲ့ rule တွေကို `.claude/CLAUDE.md` နဲ့ တူညီတဲ့ priority နဲ့ အမြဲ load လုပ်ပါတယ်၊ path-scoped rule တွေကတော့ Claude က ကိုက်ညီတဲ့ file ကို ဖတ်၊ ရေး၊ ပြင်တဲ့အခါ on demand load လုပ်ပါတယ် — `cat`၊ `head`၊ `tail`၊ `sed -n` ဒါမှမဟုတ် `grep` လို single-file Bash read နဲ့ ကြည့်တာလည်း ပါပါတယ် (Write/Edit က v2.1.288 ကစပြီး၊ Bash read က v2.1.293 ကစပြီး)။ User-level rule (`~/.claude/rules/`) တွေက project rule တွေရဲ့ အရင်မှာ load လုပ်ပါတယ်။ `paths` pattern တစ်ခုချင်းစီက rule ရဲ့ base directory နဲ့ relative ဖြစ်ပါတယ်: project rule တွေအတွက် rule ရဲ့ `.claude` folder ပါတဲ့ directory၊ user-level rule တွေအတွက် session ရဲ့ primary working directory ဖြစ်ပါတယ်။ ကပ်လျက် (sibling) git worktree တစ်ခုထဲက file တွေအတွက် path-scoped rule တွေ load ဖြစ်စေချင်ရင် အဲဒီ worktree ထဲမှာ Claude Code ကို စတင်ပါ၊ ဒါမှမဟုတ် `/cd` နဲ့ session ကို အဲဒီကို ရွှေ့ပါ။

**Auto memory** (`~/.claude/projects/<project>/memory/`) က သီးခြား system ဖြစ်ပါတယ်: Claude ရဲ့ ကိုယ်ပိုင် note တွေဖြစ်ပြီး CLAUDE.md content မဟုတ်သလို အထက်က concatenation order ရဲ့ အစိတ်အပိုင်းလည်း မဟုတ်ပါဘူး။ အောက်က [Auto Memory](#auto-memory) ကို ကြည့်ပါ။

> **မှတ်ချက်**: `CLAUDE.local.md` ကို အပြည့်အဝ ထောက်ပံ့ထားပြီး [official documentation](https://code.claude.com/docs/en/memory) မှာ document လုပ်ထားပါတယ်။ Version control ထဲ commit မလုပ်တဲ့ ကိုယ်ပိုင် project-specific preference တွေကို ပေးပါတယ်။ `CLAUDE.local.md` ကို `.gitignore` ထဲ ထည့်ပါ။

**Memory ရှာဖွေတွေ့ရှိပုံ:**

```mermaid
graph TD
    A["Managed Policy<br/>/Library/.../ClaudeCode/CLAUDE.md"] -->|loads first| B["User Instructions<br/>~/.claude/CLAUDE.md"]
    B --> C["Project Instructions<br/>./CLAUDE.md or ./.claude/CLAUDE.md"]
    C --> D["Local Instructions<br/>./CLAUDE.local.md"]

    C -->|imports| H["@docs/architecture.md"]
    H -->|imports| I["@docs/api-standards.md"]

    style A fill:#fce4ec,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#e1f5fe,stroke:#333,color:#333
    style D fill:#e8f5e9,stroke:#333,color:#333
    style H fill:#e1f5fe,stroke:#333,color:#333
    style I fill:#e1f5fe,stroke:#333,color:#333
```

ပြထားတဲ့ file အားလုံးကို context တစ်ခုထဲ ပေါင်းထည့်ပါတယ်၊ override နဲ့ ရွေးတာ မဟုတ်ပါဘူး — နောက်ပိုင်း box တွေက အရင် box တွေ "အစား" မဟုတ်ဘဲ context ထဲမှာ နောက်မှ ပေါ်တာပါ။

<a id="agentsmd"></a>

## AGENTS.md

`AGENTS.md` ဆိုတာ tool အများအပြား သုံးလို့ရတဲ့ project-context file ဖြစ်ပါတယ်: CLAUDE.md နဲ့ document *အမျိုးအစား* တူပြီး coding agent အများအပြားက project convention အစုတစ်ခုတည်းကို share လုပ်နိုင်အောင် ရေးထားတာပါ။ **v2.1.277** ကစပြီး Claude Code က import လုပ်ဖို့ မလိုတော့ဘဲ ဒါကို project instruction အဖြစ် တိုက်ရိုက်ဖတ်ပါတယ်။

**Default အပြုအမူ** (`claude-md-or-agents-md`):

| Project ထဲမှာ ရှိတာ | Claude Code ဖတ်တာ |
|---------------------------|------------------------|
| `AGENTS.md` ရှိပြီး `CLAUDE.md` မရှိ | `AGENTS.md` |
| `AGENTS.md` နဲ့ `CLAUDE.md` နှစ်ခုလုံး ရှိ | `CLAUDE.md` ပဲ |
| `@AGENTS.md` နဲ့ `AGENTS.md` ကို import လုပ်တဲ့ `CLAUDE.md` | `CLAUDE.md`၊ import ကို ချဲ့ပြီး |

**ဘယ် file တွေက AGENTS.md ကို ဖိနှိပ်သလဲ။** Claude Code က working directory နဲ့ သူ့အထက် directory တိုင်းမှာ `CLAUDE.md`၊ `.claude/CLAUDE.md` ဒါမှမဟုတ် `CLAUDE.local.md` ကို စစ်ပါတယ်။ တစ်ခုခု တွေ့ရင် `AGENTS.md` ကို မဖတ်ပါဘူး။ `~/.claude/CLAUDE.md`၊ managed CLAUDE.md နဲ့ `.claude/rules/` တွေကတော့ ဒီစစ်ဆေးမှုမှာ **မပါ** ဘဲ အနိုင်ရတဲ့ project file နဲ့အတူ ဆက် load လုပ်ပါတယ်။

> **သတိပေးချက်**: `CLAUDE.local.md` ထည့်လိုက်ရင် `AGENTS.md` ကို ဖတ်တာ တိတ်တိတ်လေး ရပ်သွားပါတယ်။ Local override ဖန်တီးပြီးနောက် project instruction တွေ ပျောက်သွားသလို ဖြစ်နေရင် အများအားဖြင့် ဒါကြောင့်ပါ။

**ဘာတွေကို ဖတ်သလဲ။** Working directory နဲ့ အထက်က `AGENTS.md` နဲ့ `.claude/AGENTS.md` တိုင်းကို session စတဲ့အခါ load လုပ်ပါတယ်၊ subdirectory တွေထဲက file တွေကိုတော့ Claude က အဲဒီမှာ file တွေ ဖတ်တဲ့အခါ on demand load လုပ်ပါတယ်။ `@path` import တွေက CLAUDE.md မှာလိုပဲ ချဲ့ပြီး `claudeMdExcludes` လည်း သက်ရောက်ပါတယ်။

**ဘယ်တော့မှ မဖတ်တာတွေ**: `AGENTS.local.md`၊ `AGENTS.override.md` နဲ့ `.agents/` အောက်က အားလုံး။

**အပြုအမူ ရွေးချယ်ခြင်း။** **Project instructions** setting မှာ တန်ဖိုး လေးမျိုး ရှိပါတယ်:

| တန်ဖိုး | အကျိုးသက်ရောက်မှု |
|-------|--------|
| `claude-md-or-agents-md` | Default — CLAUDE.md file မတွေ့မှသာ `AGENTS.md` ကို ဖတ်ပါတယ် |
| `claude-md-and-agents-md` | နှစ်ခုလုံး ရှိရင် နှစ်ခုလုံး ဖတ်ပါတယ် |
| `claude-md` | CLAUDE.md file တွေပဲ ဖတ်ပြီး `AGENTS.md` ကို လျစ်လျူရှုပါတယ် |
| `managed-only` | Managed policy instruction တွေပဲ ဖတ်ပါတယ် |

`/config` ကနေ သတ်မှတ်ပါ၊ ဒါမှမဟုတ် settings ထဲမှာ သတ်မှတ်ပါ:

```jsonc
{
  "pluginConfigs": {
    "agents-md@builtin": {
      "options": {
        "instructionFiles": "claude-md-and-agents-md"
      }
    }
  }
}
```

ဒီ key ကို user နဲ့ managed settings မှာပဲ လက်ခံပါတယ် — project ဒါမှမဟုတ် local settings မှာ သတ်မှတ်ရင် ဘာမှ မဖြစ်ပါဘူး။

**တိုက်ရိုက်ဖတ်တာ မရနိုင်တဲ့ နေရာတွေ။** v2.1.277 မတိုင်ခင် version တွေမှာ (ဒါမှမဟုတ် Bedrock/Vertex/Foundry၊ LLM gateway တွေနောက်ကွယ် သို့မဟုတ် telemetry ပိတ်ထားတဲ့ အခြေအနေမှာ v2.1.281 မတိုင်ခင်)၊ upgrade ပြီးနောက် ပထမ session မှာ၊ ဒါမှမဟုတ် built-in `agents-md` plugin ကို ပိတ်ထားရင် Claude Code က `AGENTS.md` ကို ကိုယ်တိုင် မယူပါဘူး။ အဲဒီအခါမျိုးမှာ CLAUDE.md ကနေ import လုပ်ပါ:

```markdown
@AGENTS.md
```

<a id="excluding-claudemd-files-with-claudemdexcludes"></a>

## `claudeMdExcludes` နဲ့ CLAUDE.md file တွေကို ဖယ်ထားခြင်း

Monorepo ကြီးတွေမှာ CLAUDE.md file တချို့က လက်ရှိအလုပ်နဲ့ မဆိုင်နိုင်ပါဘူး။ `claudeMdExcludes` setting နဲ့ သီးသန့် CLAUDE.md file တွေကို ကျော်ထားလို့ context ထဲ မ load ဖြစ်စေနိုင်ပါတယ်:

```jsonc
// ~/.claude/settings.json ဒါမှမဟုတ် .claude/settings.json ထဲမှာ
{
  "claudeMdExcludes": [
    "**/packages/legacy-app/CLAUDE.md",
    "**/vendors/**/CLAUDE.md"
  ]
}
```

Pattern တွေကို glob syntax နဲ့ absolute file path တွေကို ယှဉ်ကြည့်တာမို့ repo-relative pattern တွေကို `**/` နဲ့ စပါ။ ဒါက အထူးသဖြင့် ဒီလိုအခါတွေမှာ အသုံးဝင်ပါတယ်:

- Sub-project အများကြီးရှိပြီး တချို့ပဲ သက်ဆိုင်တဲ့ monorepo တွေ
- Vendored ဒါမှမဟုတ် third-party CLAUDE.md file တွေ ပါတဲ့ repository တွေ
- ဟောင်းနွမ်းနေတဲ့ ဒါမှမဟုတ် မဆိုင်တဲ့ instruction တွေကို ဖယ်ပြီး Claude ရဲ့ context window ထဲက noise ကို လျှော့ချခြင်း

<a id="settings-file-hierarchy"></a>

## Settings File Hierarchy

Claude Code settings (`autoMemoryDirectory`၊ `claudeMdExcludes` နဲ့ တခြား configuration တွေ အပါအဝင်) တွေကို precedence နဲ့ ဖြေရှင်းပါတယ် — အပေါ်က CLAUDE.md file တွေနဲ့ မတူဘဲ settings တွေက ပေါင်းထည့်တာ မဟုတ်ဘဲ တကယ် override လုပ်ပါတယ်။ Setting တစ်ခုတည်း scope အများအပြားမှာ ပါနေရင် အဆင့်မြင့်တဲ့ဟာက အနိုင်ရပါတယ်:

| အဆင့် | တည်နေရာ | Scope |
|-------|----------|-------|
| 1 (အမြင့်ဆုံး) | Managed — `managed-settings.json`၊ plist/registry သို့မဟုတ် server-managed | အဖွဲ့အစည်းတစ်ခုလုံး ပြဋ္ဌာန်းမှု၊ override လုပ်လို့မရပါ |
| 2 | Command line argument တွေ | ယာယီ session override တွေ |
| 3 | `.claude/settings.local.json` | Local override တွေ (git-ignored) |
| 4 | `.claude/settings.json` | Project အဆင့် (git ထဲ commit လုပ်ထားတာ) |
| 5 (အနိမ့်ဆုံး) | `~/.claude/settings.json` | User preference တွေ |

Managed settings က `managed-settings.json` ဘေးမှာ `managed-settings.d/` drop-in directory ကိုလည်း ထောက်ပံ့ပါတယ်: base file ကို အရင်ပေါင်းပြီး drop-in directory ထဲက `*.json` file တွေကို အက္ခရာစဉ်အတိုင်း အပေါ်ကနေ ထပ်ပေါင်းပါတယ် (scalar တွေက override လုပ်၊ array တွေက ပေါင်းထည့်ပြီး ထပ်တာဖယ်၊ object တွေက deep-merge)။ ဒါကြောင့် team မတူတဲ့ အဖွဲ့တွေက ဘုံ file ကို မပြင်ဘဲ policy အပိုင်းအစတွေကို သီးခြားစီ deploy လုပ်နိုင်ပါတယ်။ ဒါက **settings.json** mechanism ဖြစ်ပြီး CLAUDE.md မဟုတ်ကြောင်း သတိပြုပါ — အထက်မှာ ဖော်ပြခဲ့တဲ့ CLAUDE.md file တည်နေရာတွေနဲ့ မသက်ဆိုင်ပါဘူး။

Permission rule တွေ (`allow`/`ask`/`deny`) က တခြား setting တွေနဲ့ ကွဲပြားပါတယ်: အဆင့်မြင့်တဲ့ဟာက အဆင့်နိမ့်တဲ့ဟာကို အစားမထိုးဘဲ scope တွေကြားမှာ ပေါင်းထည့်ပါတယ်။

**Platform-specific configuration (v2.1.51+):**

Settings တွေကို ဒီနည်းတွေနဲ့လည်း configure လုပ်နိုင်ပါတယ်:
- **macOS**: Property list (plist) file တွေ
- **Windows**: Windows Registry

ဒီ platform-native mechanism တွေကို JSON settings file တွေနဲ့အတူ ဖတ်ပြီး precedence စည်းမျဉ်း အတူတူ လိုက်နာပါတယ်။

> **မှတ်ချက် (v2.1.119)**: `/config` ပြောင်းလဲမှုတွေကို `~/.claude/settings.json` ထဲ persist လုပ်ပါပြီ။ `/config` ကနေ ရေးထားတဲ့ တန်ဖိုးတွေက အထက်မှာ ဖော်ပြတဲ့ ပုံမှန် policy/local/project precedence chain မှာ ပါဝင်ပါတယ် — session တစ်ခုတည်းအတွက်ပဲ မဟုတ်တော့ပါဘူး။ Interactive ပြင်ဆင်မှုတွေအတွက် `/config` ကို သုံးပြီး scripted ဒါမှမဟုတ် managed configuration အတွက် `settings.json` file တွေကို တိုက်ရိုက်ပြင်ပါ။

<a id="retention-and-cleanup-settings"></a>

### Retention နဲ့ Cleanup Settings

| Setting | Type | Default | ဖော်ပြချက် |
|---------|------|---------|-------------|
| `cleanupPeriodDays` | integer (ရက်) | 30 | Session transcript တွေနဲ့ `~/.claude/` အောက်က တခြား application data တွေ — `file-history/` (checkpoint snapshot)၊ `plans/`၊ `debug/`၊ `tasks/`၊ `shell-snapshots/` နဲ့ `backups/` အပါအဝင် — ရဲ့ retention window ပါ။ `~/.claude/checkpoints/` folder မရှိပါဘူး။ Window ထက်ဟောင်းတဲ့ file တွေကို startup မှာ ဖျက်ပါတယ်။ |

```jsonc
// ~/.claude/settings.json
{
  "cleanupPeriodDays": 14
}
```

<a id="attribution-voice-and-pr-url-settings"></a>

### Attribution၊ Voice နဲ့ PR URL Settings

| Setting | Type | ဖော်ပြချက် |
|---------|------|-------------|
| `attribution.commit` | string | Claude ဖန်တီးတဲ့ commit တွေရဲ့ နောက်ကို ထည့်တဲ့ စာသား (default က `Co-Authored-By: Claude` trailer)၊ `""` က ဖျောက်ပါတယ်။ Deprecated ဖြစ်တဲ့ `includeCoAuthoredBy` flag ကို အစားထိုးပါတယ်။ |
| `attribution.pr` | string | Claude ဖန်တီးတဲ့ pull request description တွေရဲ့ နောက်ကို ထည့်တဲ့ စာသား၊ `""` က ဖျောက်ပါတယ်။ PR တွေအတွက် deprecated ဖြစ်တဲ့ `includeCoAuthoredBy` flag ကို အစားထိုးပါတယ်။ |
| `attribution.sessionUrl` | boolean | Web နဲ့ Remote Control session တွေမှာ ဖန်တီးတဲ့ commit နဲ့ PR တွေက claude.ai session link ကို ချန်ထားပါတယ် (v2.1.183+)။ |
| `voice.enabled` | boolean | Push-to-talk voice dictation (`/voice`) ကို ဖွင့်ပါတယ်။ Deprecated ဖြစ်တဲ့ `voiceEnabled` flag ကို အစားထိုးပါတယ်။ |
| `prUrlTemplate` | string | **v2.1.119 မှာ အသစ်။** Footer PR badge အတွက် custom URL template၊ GitLab၊ Bitbucket ဒါမှမဟုတ် internal code-review platform တွေအတွက် အသုံးဝင်ပါတယ်။ `{host}`၊ `{owner}`၊ `{repo}`၊ `{number}` နဲ့ `{url}` placeholder တွေကို လက်ခံပါတယ်၊ GitLab merge request link တွေကတော့ မပြောင်းပါဘူး။ |

```jsonc
// ~/.claude/settings.json
{
  "attribution": {
    "commit": "",
    "pr": ""
  },
  "voice": {
    "enabled": true
  },
  "prUrlTemplate": "https://reviews.example.com/{owner}/{repo}/pull/{number}"
}
```

Empty string (`""`) က အဲဒီ attribution ကို ဖျောက်ပါတယ်၊ `"attribution": false` က အားလုံးကို ဖျောက်ပါတယ် (v2.1.281+)။

<a id="deprecated-setting-names"></a>

#### Deprecated setting နာမည်တွေ

အောက်ပါ legacy setting key တွေက အလုပ်လုပ်ဆဲပေမဲ့ deprecated ဖြစ်ပါတယ်။ အပေါ်က အစားထိုးတွေကို ဦးစားပေး သုံးပါ။

| Deprecated key | အစားထိုး | မှတ်ချက် |
|----------------|-------------|-------|
| `includeCoAuthoredBy` | `attribution.commit` / `attribution.pr` | အရင် flag တစ်ခုတည်းကို commit နဲ့ PR switch နှစ်ခုအဖြစ် ခွဲလိုက်ပါတယ်။ Install အဟောင်းတွေ သုံးတဲ့ user တွေက legacy key ကို ဆက်သုံးလို့ရပေမဲ့ project အသစ်တွေက nested ပုံစံကို သုံးသင့်ပါတယ်။ |
| `voiceEnabled` | `voice.enabled` | နောက်ထပ် voice နဲ့ ဆိုင်တဲ့ option တွေနဲ့အတူ `voice` namespace အောက်မှာ စုထားပါတယ်။ |

<a id="modular-rules-system"></a>

## Modular Rules System

`.claude/rules/` directory ဖွဲ့စည်းပုံကို သုံးပြီး စနစ်တကျ၊ path-specific rule တွေ ဖန်တီးပါ။ Rule တွေကို project level နဲ့ user level နှစ်ခုလုံးမှာ သတ်မှတ်လို့ရပါတယ်:

```
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── rules/
│       ├── code-style.md
│       ├── testing.md
│       ├── security.md
│       └── api/                  # Subdirectory တွေ ထောက်ပံ့ပါတယ်
│           ├── conventions.md
│           └── validation.md

~/.claude/
├── CLAUDE.md
└── rules/                        # User-level rule တွေ (project အားလုံး)
    ├── personal-style.md
    └── preferred-patterns.md
```

Rule တွေကို `rules/` directory အတွင်းမှာ subdirectory တွေ အပါအဝင် recursive ရှာပါတယ်။ `~/.claude/rules/` ထဲက user-level rule တွေကို project-level rule တွေရဲ့ အရင်မှာ load လုပ်တာမို့ project တွေက override လုပ်နိုင်တဲ့ ကိုယ်ပိုင် default တွေ ထားလို့ရပါတယ်။

<a id="path-specific-rules-with-yaml-frontmatter"></a>

### YAML Frontmatter နဲ့ Path-Specific Rules

သီးသန့် file path တွေမှာပဲ သက်ရောက်တဲ့ rule တွေ သတ်မှတ်ပါ:

```markdown
---
paths: src/api/**/*.ts
---

# API Development Rules

- All API endpoints must include input validation
- Use Zod for schema validation
- Document all parameters and response types
- Include error handling for all operations
```

**Glob Pattern နမူနာတွေ:**

- `**/*.ts` - TypeScript file အားလုံး
- `src/**/*` - src/ အောက်က file အားလုံး
- `src/**/*.{ts,tsx}` - Extension အများအပြား
- `{src,lib}/**/*.ts, tests/**/*.test.ts` - Pattern အများအပြား

<a id="subdirectories-and-symlinks"></a>

### Subdirectory တွေနဲ့ Symlink တွေ

`.claude/rules/` ထဲက rule တွေက စီစဉ်ဖွဲ့စည်းမှု feature နှစ်ခုကို ထောက်ပံ့ပါတယ်:

- **Subdirectory တွေ**: Rule တွေကို recursive ရှာတာမို့ topic အလိုက် folder တွေအဖြစ် စီလို့ရပါတယ် (ဥပမာ `rules/api/`၊ `rules/testing/`၊ `rules/security/`)
- **Symlink တွေ**: Project အများအပြားကြား rule တွေ share ဖို့ symlink တွေကို ထောက်ပံ့ပါတယ်။ ဥပမာ ဗဟိုနေရာတစ်ခုက shared rule file ကို project တစ်ခုချင်းစီရဲ့ `.claude/rules/` directory ထဲကို symlink လုပ်နိုင်ပါတယ်။ v2.1.284 ကစပြီး project ပြင်ပကနေ symlink လုပ်ထားတဲ့ rule (ဒါမှမဟုတ် ပြင်ပကနေ symlink လုပ်ထားတဲ့ `.claude` directory) က `@path` import မှာလိုပဲ external-imports အတည်ပြု prompt ကို ပြပါတယ်

<a id="memory-locations-table"></a>

## Memory တည်နေရာ ဇယား

CLAUDE.md file တွေနဲ့ rule တွေကို တင်းကျပ်တဲ့ override နဲ့ ရွေးတာ မဟုတ်ဘဲ context ထဲ ပေါင်းထည့်ပါတယ် — အောက်က "Load order" က context ထဲမှာ *ဘယ်နေရာမှာ ပေါ်မလဲ* ကို ဆိုလိုတာဖြစ်ပြီး *ဘယ်ဟာ အနိုင်ရမလဲ* ကို မဆိုလိုပါဘူး။ Auto memory က ကိုယ်ပိုင် သိမ်းဆည်းရာနေရာနဲ့ သီးခြား mechanism ဖြစ်ပါတယ်။

| တည်နေရာ | Type | Load order | Share | Access | အကောင်းဆုံး အသုံးပြုရာ |
|----------|------|-------------|--------|--------|----------|
| `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | Managed Policy | 1st (အရင်ဆုံး load) | အဖွဲ့အစည်း | System | ကုမ္ပဏီတစ်ခုလုံး policy တွေ |
| `/etc/claude-code/CLAUDE.md` (Linux/WSL) | Managed Policy | 1st (အရင်ဆုံး load) | အဖွဲ့အစည်း | System | အဖွဲ့အစည်း standard တွေ |
| `C:\Program Files\ClaudeCode\CLAUDE.md` (Windows) | Managed Policy | 1st (အရင်ဆုံး load) | အဖွဲ့အစည်း | System | ကော်ပိုရိတ် guideline တွေ |
| `~/.claude/rules/*.md` | User Rules | 2nd | ကိုယ်ပိုင် | Filesystem | ကိုယ်ပိုင် rule တွေ (project အားလုံး) |
| `~/.claude/CLAUDE.md` | User Memory | 3rd | ကိုယ်ပိုင် | Filesystem | ကိုယ်ပိုင် preference တွေ (project အားလုံး) |
| `./.claude/rules/*.md` | Project Rules | 4th | Team | Git | Path-specific၊ modular rule တွေ |
| `./CLAUDE.md` သို့မဟုတ် `./.claude/CLAUDE.md` | Project Memory | 5th | Team | Git | Team standard တွေ၊ share လုပ်တဲ့ architecture |
| `./CLAUDE.local.md` | Project Local | 6th (နောက်ဆုံး load) | ကိုယ်ပိုင် | Git (ignored) | ကိုယ်ပိုင် project-specific preference တွေ |
| `~/.claude/projects/<project>/memory/` | Auto Memory | N/A — သီးခြား mechanism | ကိုယ်ပိုင် | Filesystem | Claude ရဲ့ အလိုအလျောက် note တွေနဲ့ သင်ယူထားတာတွေ |

<a id="memory-update-lifecycle"></a>

## Memory Update Lifecycle

Claude Code session တွေထဲမှာ memory update တွေ ဘယ်လို စီးဆင်းသလဲဆိုတာ ဒီမှာ ပြထားပါတယ်:

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant Editor as File System
    participant Memory as CLAUDE.md

    User->>Claude: "Add async/await rule to CLAUDE.md"
    Claude->>User: "Which memory file?"
    User->>Claude: "Project memory"
    Claude->>Editor: Open ./CLAUDE.md
    Claude->>Memory: Write to ./CLAUDE.md
    Memory-->>Claude: File saved
    Claude->>Claude: Load updated memory
    Claude-->>User: "Memory saved!"
```

<a id="auto-memory"></a>

## Auto Memory

Auto memory ဆိုတာ Claude က project နဲ့ အလုပ်လုပ်ရင်း typed note တွေ (`user`၊ `feedback`၊ `project`၊ `reference`) ကို အလိုအလျောက် သိမ်းတဲ့ persistent directory ဖြစ်ပါတယ်။ Architecture၊ file path ဒါမှမဟုတ် debugging fix လို codebase ကနေ ကိုယ်တိုင်ရနိုင်တာတွေကို ကျော်ပါတယ်။ ကိုယ်တိုင်ရေးပြီး ထိန်းသိမ်းရတဲ့ CLAUDE.md file တွေနဲ့ မတူဘဲ auto memory ကို Claude က session တွေအတွင်း ကိုယ်တိုင်ရေးပါတယ်။

<a id="how-auto-memory-works"></a>

### Auto Memory ဘယ်လို အလုပ်လုပ်သလဲ

- **တည်နေရာ**: `~/.claude/projects/<project>/memory/`
- **Entrypoint**: `MEMORY.md` က auto memory directory ထဲက main file ဖြစ်ပါတယ်
- **Topic file တွေ**: ရွေးချယ်စရာ အပိုထပ်ဆောင်း file တွေ၊ memory တစ်ခုကို file တစ်ခု (ဥပမာ `prefers-pnpm.md`၊ `release-checklist.md`)
- **Loading အပြုအမူ**: `MEMORY.md` ရဲ့ ပထမ line 200 (ဒါမှမဟုတ် ပထမ 25KB၊ ဘယ်ဟာအရင်ပြည့်ပြည့်) ကို session စတဲ့အခါ context ထဲ load လုပ်ပါတယ်။ Topic file တွေကို startup မှာ မဟုတ်ဘဲ on demand load လုပ်ပါတယ်။
- **Read/write**: Claude က ကိုယ့်ရဲ့ preference၊ feedback နဲ့ project context ကို သိလာတာနဲ့အမျှ session တွေအတွင်း memory file တွေကို ဖတ်၊ ရေးပါတယ်
- **Frontmatter**: YAML frontmatter နဲ့ စတဲ့ file တွေမှာ `modified` field ပါလာပါတယ် — Claude Code က file ကို ရေးတိုင်း မှတ်တဲ့ ISO 8601 timestamp ပါ (v2.1.214)

<a id="auto-memory-architecture"></a>

### Auto Memory ဖွဲ့စည်းပုံ

```mermaid
graph TD
    A["Claude Session Starts"] --> B["Load MEMORY.md<br/>(first 200 lines / 25KB)"]
    B --> C["Session Active"]
    C --> D["Claude learns<br/>preferences & feedback"]
    D --> E{"Write to<br/>auto memory"}
    E -->|General notes| F["MEMORY.md"]
    E -->|Topic-specific| G["prefers-pnpm.md"]
    E -->|Topic-specific| H["release-checklist.md"]
    C --> I["On-demand load<br/>topic files"]
    I --> C

    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#e8f5e9,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#fff3e0,stroke:#333,color:#333
    style F fill:#fce4ec,stroke:#333,color:#333
    style G fill:#fce4ec,stroke:#333,color:#333
    style H fill:#fce4ec,stroke:#333,color:#333
    style I fill:#f3e5f5,stroke:#333,color:#333
```

<a id="auto-memory-directory-structure"></a>

### Auto Memory Directory ဖွဲ့စည်းပုံ

```
~/.claude/projects/<project>/memory/
├── MEMORY.md              # Entrypoint (startup မှာ ပထမ line 200 / 25KB ကို load လုပ်ပါတယ်)
├── prefers-pnpm.md        # Topic file (on demand load)
├── release-checklist.md   # Topic file (on demand load)
└── team-contacts.md       # Topic file (on demand load)
```

<a id="version-requirement"></a>

### Version လိုအပ်ချက်

Auto memory အတွက် **Claude Code v2.1.59 ဒါမှမဟုတ် နောက်ပိုင်း** လိုပါတယ်။ Version အဟောင်း သုံးနေရင် အရင် upgrade လုပ်ပါ:

```bash
npm install -g @anthropic-ai/claude-code@latest
```

> **မှတ်ချက်**: Claude Code ရဲ့ postinstall step ကို default အရ ကျော်တဲ့ npm 12 မှာ ဒီ command က `Error: claude native binary not installed.` နဲ့ ပြီးပါတယ်။ Native installer ကို ပြောင်းသုံးပါ၊ ဒါမှမဟုတ် [Fix an npm 12 install](https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install) ကို လိုက်လုပ်ပါ။

<a id="turning-auto-memory-on-or-off"></a>

### Auto Memory ကို ဖွင့်/ပိတ်ခြင်း

Auto memory က **default အရ ဖွင့်ထားပါတယ်**။ `autoMemoryEnabled` setting (default `true`) က ထိန်းချုပ်ပါတယ်၊ `false` ဆိုရင် Claude က auto memory directory ကို ဖတ်လည်း မဖတ်၊ ရေးလည်း မရေးပါဘူး။ Session အတွင်း `/memory` နဲ့လည်း အဖွင့်အပိတ်လုပ်နိုင်ပါတယ်။

```json
{
  "autoMemoryEnabled": false
}
```

Environment နဲ့ ပိတ်ချင်ရင် `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` ကို set လုပ်ပါ။ `0` လို့ set လုပ်ရင် `--bare` mode ဒါမှမဟုတ် `autoMemoryEnabled: false` က ပိတ်ခိုင်းတဲ့အခါမှာတောင် auto memory ကို **ဖွင့်** ခိုင်းပါတယ်။

<a id="custom-auto-memory-directory"></a>

### Custom Auto Memory Directory

Default အရ auto memory ကို `~/.claude/projects/<project>/memory/` မှာ သိမ်းပါတယ်။ `autoMemoryDirectory` setting (**v2.1.74** ကစပြီး ရပါတယ်) နဲ့ ဒီတည်နေရာကို ပြောင်းလို့ရပါတယ်:

```jsonc
// Settings file ဘယ်ဟာမဆို: user၊ project၊ local ဒါမှမဟုတ် managed policy
{
  "autoMemoryDirectory": "/path/to/custom/memory/directory"
}
```

> **မှတ်ချက်**: `autoMemoryDirectory` ကို settings scope ဘယ်ဟာကမဆို ဖတ်ပါတယ်: user၊ project၊ local၊ managed policy ဒါမှမဟုတ် `--settings`။ တန်ဖိုးက absolute path ဖြစ်ရမယ် ဒါမှမဟုတ် `~/` နဲ့ စရပါမယ်။

ဒါက ဒီလိုအခါတွေမှာ အသုံးဝင်ပါတယ်:

- Auto memory ကို share လုပ်ထားတဲ့ ဒါမှမဟုတ် sync လုပ်ထားတဲ့ နေရာမှာ သိမ်းချင်တဲ့အခါ
- Auto memory ကို default Claude configuration directory နဲ့ ခွဲထားချင်တဲ့အခါ
- Default hierarchy ပြင်ပက project-specific path ကို သုံးချင်တဲ့အခါ

<a id="worktree-and-repository-sharing"></a>

### Worktree နဲ့ Repository Share လုပ်ခြင်း

Git repository တစ်ခုတည်းအတွင်းက worktree အားလုံးနဲ့ subdirectory အားလုံးက auto memory directory တစ်ခုတည်းကို share လုပ်ပါတယ်။ ဆိုလိုတာက worktree တွေကြား ပြောင်းတာ ဒါမှမဟုတ် repo တစ်ခုတည်းရဲ့ subdirectory မတူတာတွေမှာ အလုပ်လုပ်တာတွေက memory file အတူတူကိုပဲ ဖတ်၊ ရေးပါတယ်။

<a id="subagent-memory"></a>

### Subagent Memory

Subagent တွေ (Agent tool နဲ့ spawn လုပ်တာ) က ကိုယ်ပိုင် persistent memory ကို ထားနိုင်ပါတယ်။ Subagent definition ထဲက `memory` frontmatter field က အဲဒီ memory directory ကို ဘယ်မှာထားမလဲ ရွေးပါတယ်:

```yaml
memory: user      # ~/.claude/agent-memory/<agent-name>/
memory: project   # .claude/agent-memory/<agent-name>/ (git ကနေ share လုပ်လို့ရ)
memory: local     # .claude/agent-memory-local/<agent-name>/ (check in မလုပ်)
```

Subagent က startup မှာ အဲဒီ directory ရဲ့ `MEMORY.md` ရဲ့ ပထမ line 200 / 25KB ကို ဖတ်ပြီး ထိန်းသိမ်းဖို့ Read/Write/Edit ရပါတယ်။ Auto memory ကို ပိတ်ထားရင် ဘာမှ မသက်ရောက်ပါဘူး။

> **မှတ်ချက်**: Subagent တွေက ကိုယ်ပိုင် auto memory ကိုလည်း ထိန်းသိမ်းနိုင်ပါတယ်။ အသေးစိတ်အတွက် [official subagent memory documentation](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory) ကို ကြည့်ပါ။

<a id="controlling-auto-memory"></a>

### Auto Memory ကို ထိန်းချုပ်ခြင်း

Auto memory ကို `CLAUDE_CODE_DISABLE_AUTO_MEMORY` environment variable နဲ့ ထိန်းချုပ်နိုင်ပါတယ်:

| တန်ဖိုး | အပြုအမူ |
|-------|----------|
| `0` | Auto memory ကို **ဖွင့်** ခိုင်းပါတယ် |
| `1` | Auto memory ကို **ပိတ်** ခိုင်းပါတယ် |
| *(မသတ်မှတ်)* | Default အပြုအမူ (auto memory ဖွင့်ထားပါတယ်) |

```bash
# Session တစ်ခုအတွက် auto memory ကို ပိတ်ပါ
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude

# Auto memory ကို ပြတ်ပြတ်သားသား ဖွင့်ခိုင်းပါ
CLAUDE_CODE_DISABLE_AUTO_MEMORY=0 claude
```

<a id="additional-directories-with---add-dir"></a>

## `--add-dir` နဲ့ အပို Directory တွေ

`--add-dir` flag က Claude Code ကို လက်ရှိ working directory ပြင်ပက directory တွေထဲက CLAUDE.md file တွေကိုပါ load လုပ်စေပါတယ်။ တခြား directory တွေက context က သက်ဆိုင်တဲ့ monorepo ဒါမှမဟုတ် multi-project setup တွေမှာ အသုံးဝင်ပါတယ်။

ဒီ feature ကို ဖွင့်ဖို့ environment variable ကို set လုပ်ပါ:

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1
```

ပြီးရင် flag နဲ့ Claude Code ကို launch လုပ်ပါ:

```bash
claude --add-dir /path/to/other/project
```

Claude က လက်ရှိ working directory ရဲ့ memory file တွေနဲ့အတူ သတ်မှတ်ထားတဲ့ အပို directory ထဲက CLAUDE.md ကိုပါ load လုပ်ပါတယ်။

<a id="practical-examples"></a>

## လက်တွေ့ နမူနာတွေ

<a id="example-1-project-memory-structure"></a>

### နမူနာ 1: Project Memory ဖွဲ့စည်းပုံ

**File:** `./CLAUDE.md`

```markdown
# Project Configuration

## Project Overview
- **Name**: E-commerce Platform
- **Tech Stack**: Node.js, PostgreSQL, React 18, Docker
- **Team Size**: 5 developers
- **Deadline**: Q4 2025

## Architecture
@docs/architecture.md
@docs/api-standards.md
@docs/database-schema.md

## Development Standards

### Code Style
- Use Prettier for formatting
- Use ESLint with airbnb config
- Maximum line length: 100 characters
- Use 2-space indentation

### Naming Conventions
- **Files**: kebab-case (user-controller.js)
- **Classes**: PascalCase (UserService)
- **Functions/Variables**: camelCase (getUserById)
- **Constants**: UPPER_SNAKE_CASE (API_BASE_URL)
- **Database Tables**: snake_case (user_accounts)

### Git Workflow
- Branch names: `feature/description` or `fix/description`
- Commit messages: Follow conventional commits
- PR required before merge
- All CI/CD checks must pass
- Minimum 1 approval required

### Testing Requirements
- Minimum 80% code coverage
- All critical paths must have tests
- Use Jest for unit tests
- Use Cypress for E2E tests
- Test filenames: `*.test.ts` or `*.spec.ts`

### API Standards
- RESTful endpoints only
- JSON request/response
- Use HTTP status codes correctly
- Version API endpoints: `/api/v1/`
- Document all endpoints with examples

### Database
- Use migrations for schema changes
- Never hardcode credentials
- Use connection pooling
- Enable query logging in development
- Regular backups required

### Deployment
- Docker-based deployment
- Kubernetes orchestration
- Blue-green deployment strategy
- Automatic rollback on failure
- Database migrations run before deploy

## Common Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start development server |
| `npm test` | Run test suite |
| `npm run lint` | Check code style |
| `npm run build` | Build for production |
| `npm run migrate` | Run database migrations |

## Team Contacts
- Tech Lead: Sarah Chen (@sarah.chen)
- Product Manager: Mike Johnson (@mike.j)
- DevOps: Alex Kim (@alex.k)

## Known Issues & Workarounds
- PostgreSQL connection pooling limited to 20 during peak hours
- Workaround: Implement query queuing
- Safari 14 compatibility issues with async generators
- Workaround: Use Babel transpiler

## Related Projects
- Analytics Dashboard: `/projects/analytics`
- Mobile App: `/projects/mobile`
- Admin Panel: `/projects/admin`
```

<a id="example-2-directory-specific-memory"></a>

### နမူနာ 2: Directory-Specific Memory

**File:** `./src/api/CLAUDE.md`

````markdown
# API Module Standards

This file supplements root CLAUDE.md for everything in /src/api/. Memory files are
concatenated, not overridden — the root CLAUDE.md still applies, and Claude Code
loads this file on demand when it reads, writes, or edits files in this subtree.

## API-Specific Standards

### Request Validation
- Use Zod for schema validation
- Always validate input
- Return 400 with validation errors
- Include field-level error details

### Authentication
- All endpoints require JWT token
- Token in Authorization header
- Token expires after 24 hours
- Implement refresh token mechanism

### Response Format

All responses must follow this structure:

```json
{
  "success": true,
  "data": { /* actual data */ },
  "timestamp": "2025-11-06T10:30:00Z",
  "version": "1.0"
}
```

Error responses:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "User message",
    "details": { /* field errors */ }
  },
  "timestamp": "2025-11-06T10:30:00Z"
}
```

### Pagination
- Use cursor-based pagination (not offset)
- Include `hasMore` boolean
- Limit max page size to 100
- Default page size: 20

### Rate Limiting
- 1000 requests per hour for authenticated users
- 100 requests per hour for public endpoints
- Return 429 when exceeded
- Include retry-after header

### Caching
- Use Redis for session caching
- Cache duration: 5 minutes default
- Invalidate on write operations
- Tag cache keys with resource type
````

<a id="example-3-personal-memory"></a>

### နမူနာ 3: ကိုယ်ပိုင် Memory

**File:** `~/.claude/CLAUDE.md`

```markdown
# My Development Preferences

## About Me
- **Experience Level**: 8 years full-stack development
- **Preferred Languages**: TypeScript, Python
- **Communication Style**: Direct, with examples
- **Learning Style**: Visual diagrams with code

## Code Preferences

### Error Handling
I prefer explicit error handling with try-catch blocks and meaningful error messages.
Avoid generic errors. Always log errors for debugging.

### Comments
Use comments for WHY, not WHAT. Code should be self-documenting.
Comments should explain business logic or non-obvious decisions.

### Testing
I prefer TDD (test-driven development).
Write tests first, then implementation.
Focus on behavior, not implementation details.

### Architecture
I prefer modular, loosely-coupled design.
Use dependency injection for testability.
Separate concerns (Controllers, Services, Repositories).

## Debugging Preferences
- Use console.log with prefix: `[DEBUG]`
- Include context: function name, relevant variables
- Use stack traces when available
- Always include timestamps in logs

## Communication
- Explain complex concepts with diagrams
- Show concrete examples before explaining theory
- Include before/after code snippets
- Summarize key points at the end

## Project Organization
I organize my projects as:

   project/
   ├── src/
   │   ├── api/
   │   ├── services/
   │   ├── models/
   │   └── utils/
   ├── tests/
   ├── docs/
   └── docker/

## Tooling
- **IDE**: VS Code with vim keybindings
- **Terminal**: Zsh with Oh-My-Zsh
- **Format**: Prettier (100 char line length)
- **Linter**: ESLint with airbnb config
- **Test Framework**: Jest with React Testing Library
```

_My Test_
Claude ကို rule အသစ်တစ်ခု save ခိုင်းပါ

![Ask Claude to save a new rule](../../02-memory/memory-ask-claude.png)
ကိုယ့်မှာ `Claude.md` file တစ်ခုမှ ဘယ်နေရာမှာမှ မရှိလို့ Claude က rule ကို save မလုပ်ခဲ့ပါဘူး။ ပြီးတော့ တည်နေရာကို အတည်ပြုဖို့ Claude ကို ပြောခဲ့ပါတယ်။

![Ask Claude to save a new rule](../../02-memory/memory-saved.png)

<a id="example-4-memory-update-during-session"></a>

### နမူနာ 4: Session အတွင်း Memory ကို Update လုပ်ခြင်း

Claude Code session ဖွင့်ထားတုန်း Claude ကို တိုက်ရိုက်ပြောပြီး CLAUDE.md ထဲ rule အသစ်တွေ ထည့်လို့ရပါတယ် (တစ်ခုခုကို *remember* လုပ်ခိုင်းရင်တော့ auto memory ထဲ သိမ်းပါတယ်):

```markdown
User: Add this to CLAUDE.md: I prefer using React hooks instead of class components
     for all new components.

Claude: I'm adding that to your memory. Which memory file should this go in?
        1. Project memory (./CLAUDE.md)
        2. Personal memory (~/.claude/CLAUDE.md)

User: Project memory

Claude: ✅ Memory saved!

Added to ./CLAUDE.md:
---

### Component Development
- Use functional components with React Hooks
- Prefer hooks over class components
- Custom hooks for reusable logic
- Use useCallback for event handlers
- Use useMemo for expensive computations
```

ဒါမှမဟုတ် အများကြီး update လုပ်ဖို့ ဒါမှမဟုတ် ပြန်စီဖို့ `/memory` ကို သုံးပြီး memory file တွေကို တိုက်ရိုက်ပြင်ပါ။

<a id="tips-for-adding-memory"></a>

#### Memory ထည့်ဖို့ အကြံပြုချက်တွေ

- Rule တွေကို တိကျပြီး လက်တွေ့ လိုက်လုပ်လို့ရအောင် ရေးပါ
- ဆက်စပ်တဲ့ rule တွေကို section header တစ်ခုအောက်မှာ စုပါ
- Content ကို ထပ်မရေးဘဲ ရှိပြီးသား section တွေကို update လုပ်ပါ
- သင့်တော်တဲ့ memory scope ကို ရွေးပါ (project vs. ကိုယ်ပိုင်)

<a id="memory-features-comparison"></a>

## Memory Feature နှိုင်းယှဉ်ချက်

| Feature | Claude Web/Desktop | Claude Code (CLAUDE.md) |
|---------|-------------------|------------------------|
| Auto-synthesis | ✅ 24h တိုင်း | ✅ Auto memory |
| Cross-project | ✅ Share | ❌ Project-specific |
| Team access | ✅ Share လုပ်ထားတဲ့ project တွေ | ✅ Git-tracked |
| Searchable | ✅ Built-in | ✅ `/memory` ကနေ |
| Editable | ✅ Chat ထဲမှာ | ✅ File ကို တိုက်ရိုက်ပြင် |
| Import/Export | ✅ ရတယ် | ✅ Copy/paste |
| Persistent | ✅ 24h+ | ✅ အကန့်အသတ်မရှိ |

<a id="memory-in-claude-webdesktop"></a>

### Claude Web/Desktop ရဲ့ Memory

<a id="memory-synthesis-timeline"></a>

#### Memory Synthesis Timeline

```mermaid
graph LR
    A["Day 1: User<br/>Conversations"] -->|24 hours| B["Day 2: Memory<br/>Synthesis"]
    B -->|Automatic| C["Memory Updated<br/>Summarized"]
    C -->|Loaded in| D["Day 2-N:<br/>New Conversations"]
    D -->|Add to| E["Memory"]
    E -->|24 hours later| F["Memory Refreshed"]
```

**Memory Summary နမူနာ:**

```markdown
## Claude's Memory of User

### Professional Background
- Senior full-stack developer with 8 years experience
- Focus on TypeScript/Node.js backends and React frontends
- Active open source contributor
- Interested in AI and machine learning

### Project Context
- Currently building e-commerce platform
- Tech stack: Node.js, PostgreSQL, React 18, Docker
- Working with team of 5 developers
- Using CI/CD and blue-green deployments

### Communication Preferences
- Prefers direct, concise explanations
- Likes visual diagrams and examples
- Appreciates code snippets
- Explains business logic in comments

### Current Goals
- Improve API performance
- Increase test coverage to 90%
- Implement caching strategy
- Document architecture
```

<a id="best-practices"></a>

## အကောင်းဆုံး လေ့ကျင့်မှုတွေ

<a id="dos---what-to-include"></a>

### လုပ်သင့်တာတွေ - ဘာတွေ ထည့်မလဲ

- **တိကျပြီး အသေးစိတ်ဖြစ်ပါစေ**: မရေရာတဲ့ လမ်းညွှန်ချက်အစား ရှင်းလင်းပြီး အသေးစိတ်ကျတဲ့ instruction တွေ သုံးပါ
  - ✅ ကောင်းတယ်: "Use 2-space indentation for all JavaScript files"
  - ❌ ရှောင်ပါ: "Follow best practices"

- **စနစ်တကျ ထားပါ**: Memory file တွေကို ရှင်းလင်းတဲ့ markdown section နဲ့ heading တွေနဲ့ ဖွဲ့စည်းပါ

- **သင့်တော်တဲ့ hierarchy အဆင့်တွေ သုံးပါ**:
  - **Managed policy**: ကုမ္ပဏီတစ်ခုလုံး policy တွေ၊ security standard တွေ၊ compliance လိုအပ်ချက်တွေ
  - **Project memory**: Team standard တွေ၊ coding convention တွေနဲ့ Claude က code ထဲက မဖတ်နိုင်တဲ့ ဆုံးဖြတ်ချက်တွေ (git ထဲ commit လုပ်ပါ)
  - **User memory**: ကိုယ်ပိုင် preference တွေ၊ ဆက်သွယ်ပုံ ရေးဟန်၊ tooling ရွေးချယ်မှုတွေ
  - **Directory memory**: Module-specific rule တွေနဲ့ override တွေ

- **Import တွေကို အသုံးချပါ**: ရှိပြီးသား documentation ကို ကိုးကားဖို့ `@path/to/file` syntax ကို သုံးပါ
  - Recursive import အတွက် အများဆုံး 4 hop အထိ ထောက်ပံ့ပါတယ်
  - Memory file တွေကြား ထပ်နေတာကို ရှောင်နိုင်ပါတယ်
  - ဥပမာ: `See @README.md for project overview`

- **မကြာခဏသုံးတဲ့ command တွေကို document လုပ်ပါ**: အချိန်ခြွေတာဖို့ ထပ်ခါထပ်ခါ သုံးတဲ့ command တွေကို ထည့်ပါ

- **Project memory ကို version control လုပ်ပါ**: Team အတွက် အကျိုးရှိအောင် project-level CLAUDE.md file တွေကို git ထဲ commit လုပ်ပါ

- **ကာလအလိုက် review လုပ်ပါ**: Project တွေ ဖွံ့ဖြိုးပြီး လိုအပ်ချက်တွေ ပြောင်းလာတာနဲ့အမျှ memory ကို ပုံမှန် update လုပ်ပါ

- **ခိုင်မာတဲ့ နမူနာတွေ ပေးပါ**: Code snippet တွေနဲ့ တိကျတဲ့ အခြေအနေတွေ ထည့်ပါ

<a id="donts---what-to-avoid"></a>

### မလုပ်သင့်တာတွေ - ဘာတွေ ရှောင်မလဲ

- **Secret တွေ မသိမ်းပါနဲ့**: API key၊ password၊ token ဒါမှမဟုတ် credential တွေကို ဘယ်တော့မှ မထည့်ပါနဲ့

- **Sensitive data မထည့်ပါနဲ့**: PII၊ ကိုယ်ရေးကိုယ်တာ အချက်အလက် ဒါမှမဟုတ် proprietary လျှို့ဝှက်ချက်တွေ မပါစေနဲ့

- **Content မထပ်ပါနဲ့**: ရှိပြီးသား documentation ကို ကိုးကားဖို့ import (`@path`) တွေ သုံးပါ

- **Claude ကိုယ်တိုင် ဖတ်နိုင်တာတွေကို မဖော်ပြပါနဲ့**: Claude က repo ကို ဖတ်တာမို့ architecture overview တွေနဲ့ file layout တွေကို ကျော်ပါ။ Claude က ဆက်တိုက် လွတ်သွားတဲ့ line တစ်ကြောင်းမှာ IMPORTANT ဒါမှမဟုတ် ALL CAPS လည်း မထည့်ပါနဲ့: file ကို တိုတိုလုပ်ပါ၊ ဒါမှမဟုတ် ကွေးလို့မရတဲ့ rule ကို hook ဒါမှမဟုတ် deny rule အဖြစ် ပြောင်းပါ

- **မရေရာတာ မရေးပါနဲ့**: "follow best practices" ဒါမှမဟုတ် "write good code" လို အထွေထွေ စကားတွေ ရှောင်ပါ

- **အရမ်းမရှည်စေပါနဲ့**: CLAUDE.md တစ်ခုကို **line 200 အောက်** ရည်မှန်းပါ။ ပိုရှည်တဲ့ file တွေကို launch မှာ အပြည့် load လုပ်ဆဲပေမဲ့ လိုက်နာမှု ကျသွားပါတယ် — အောက်က [CLAUDE.md ကို သေးအောင်ထားခြင်း](#keeping-claudemd-small) ကို ကြည့်ပါ

- **အရမ်း မစီစဉ်ပါနဲ့**: Hierarchy ကို မဟာဗျူဟာကျကျ သုံးပါ၊ subdirectory override တွေ အလွန်အကျွံ မဖန်တီးပါနဲ့

- **Update လုပ်ဖို့ မမေ့ပါနဲ့**: ဟောင်းနွမ်းတဲ့ memory က ရှုပ်ထွေးမှုနဲ့ ခေတ်နောက်ကျတဲ့ လေ့ကျင့်မှုတွေ ဖြစ်စေနိုင်ပါတယ်

- **Nesting limit ကို မကျော်ပါနဲ့**: Memory import တွေက အများဆုံး 4 hop အထိပဲ ထောက်ပံ့ပါတယ်

<a id="keeping-claudemd-small"></a>

### CLAUDE.md ကို သေးအောင် ထားခြင်း

Anthropic ရဲ့ လက်ရှိ လမ်းညွှန်ချက်က "အားလုံးကို CLAUDE.md ထဲ ထည့်ပါ" ဆိုတာနဲ့ ပြောင်းပြန်ပါ။ File က session **တိုင်း** မှာ load ဖြစ်တာမို့ ထည့်လိုက်တဲ့ line တိုင်းက သူနဲ့ မဆိုင်တဲ့ task တွေမှာ အာရုံအတွက် ပြိုင်ဆိုင်ပါတယ်။

**လက်ညှိုးပြစည်းမျဉ်း: CLAUDE.md ကို line 200 အောက်မှာ ထားပါ။** Launch မှာ load ဖြစ်တဲ့ CLAUDE.md က အပြည့် load ဖြစ်ဆဲပေမဲ့ (4 MiB အထိ၊ ပိုကြီးတဲ့ file ကို Claude Code က ကျော်ပါတယ်) file ကြီးလာတာနဲ့အမျှ instruction လိုက်နာမှု ကျလာပါတယ်။ On demand load လုပ်တဲ့ subdirectory CLAUDE.md file တွေနဲ့ path-scoped rule တွေကိုတော့ per-file limit မှာ ဖြတ်ပါတယ် (v2.1.309): [Claude Code ထဲက Memory Hierarchy](#memory-hierarchy-in-claude-code) ကို ကြည့်ပါ။

ကြီးလာပြီဆိုရင် စာကို ဖြတ်တာထက် content ကို ပြင်ပ ရွှေ့ပါ:

| Content | ဘယ်မှာ ထားသင့်သလဲ | ဘာကြောင့်လဲ |
|---------|------------------|-----|
| အဆင့်များစွာ ပါတဲ့ လုပ်ထုံးလုပ်နည်းတွေ | [skill](../03-skills/) | သက်ဆိုင်မှသာ on demand load လုပ်ပါတယ် |
| Directory ဒါမှမဟုတ် file-type အလိုက် rule တွေ | `paths:` frontmatter ပါတဲ့ `.claude/rules/*.md` | Glob နဲ့ scope လုပ်ထားတာမို့ ကိုက်ညီတဲ့ file တွေကို ထိတဲ့အခါမှပဲ load လုပ်ပါတယ် |
| Reference ပစ္စည်းနဲ့ ရှည်တဲ့ နမူနာတွေ | Skill ရဲ့ `references/` directory | Skill က လိုမှပဲ ဖတ်ပါတယ် |
| *ကိုယ့်အကြောင်း* Claude မှတ်ထားသင့်တာတွေ | Auto memory (default အရ ဖွင့်ထား) | အလိုအလျောက် ရေးပြီး load လုပ်ပါတယ် |

> **မှတ်ချက်**: `@path` import တွေက ကြီးတဲ့ CLAUDE.md ကို စီစဉ်ပေးပေမဲ့ context ကို **မခြွေတာပါဘူး** — import လုပ်ထားတဲ့ file တွေကိုလည်း load လုပ်ချိန်မှာ အတူတူပဲ ထည့်ပါတယ်။ Load ဖြစ်တာကို တကယ်လျှော့ပေးတာက path-scoped rule တွေအဖြစ် ခွဲတာပါ။

`/doctor` (v2.1.206+) က ကိုယ့် configuration ကို စစ်ပြီး CLAUDE.md က အသုံးဝင်မှုထက် ကြီးလာရင် ဖြတ်ဖို့ အကြံပြုပါတယ်။

<a id="dont-write-verification-reminders"></a>

### Verification Reminder တွေ မရေးပါနဲ့

အရင် လမ်းညွှန်ချက်တွေက "always run the tests before saying you're done" ဒါမှမဟုတ် "double-check your work" လို line တွေကို အားပေးခဲ့ပါတယ်။ **Claude Opus 5 နဲ့ Fable 5 မှာ ဒါတွေက over-verification ဖြစ်စေပါတယ်** — မှန်ပြီးသား အလုပ်ကို Claude က ပြန်စစ်လို့ turn တွေနဲ့ token တွေ ကုန်ပါတယ်။

Anthropic က Claude 5 မျိုးဆက်အတွက် Claude Code ရဲ့ ကိုယ်ပိုင် system prompt ရဲ့ 80% ကျော်ကို ဖယ်ထုတ်ခဲ့ပြီး တိုင်းတာလို့ရတဲ့ regression မရှိခဲ့ပါဘူး။ ဒီမူကို CLAUDE.md မှာလည်း အသုံးချပါ: Claude လုပ်သင့်တဲ့ စစ်ဆေးမှုတွေကို စာရင်းပြုစုတာထက် ရည်မှန်းချက်ကို ပြောပြီး Claude ရဲ့ judgment ကို သုံးခိုင်းတာကို ဦးစားပေးပါ။

Opus 5 ဒါမှမဟုတ် Fable 5 ကို ရည်ရွယ်တဲ့ ရှိပြီးသား CLAUDE.md file တွေထဲက verification reminder တွေကို ဖျက်ပါ။ ကြည့်ရုံနဲ့ မသိနိုင်တဲ့ project လိုအပ်ချက်တွေကိုတော့ ထားပါ — "integration tests need Docker running" က reminder မဟုတ်ဘဲ အချက်အလက်ပါ။

<a id="memory-management-tips"></a>

### Memory စီမံခန့်ခွဲမှု အကြံပြုချက်တွေ

**သင့်တော်တဲ့ memory level ကို ရွေးပါ:**

| အသုံးပြုမှု | Memory Level | အကြောင်းပြချက် |
|----------|-------------|-----------|
| ကုမ္ပဏီ security policy | Managed Policy | အဖွဲ့အစည်းတစ်ခုလုံး project အားလုံးမှာ သက်ရောက်ပါတယ် |
| Team code style guide | Project | git ကနေ team နဲ့ share လုပ်ပါတယ် |
| ကိုယ်နှစ်သက်တဲ့ editor shortcut တွေ | User | ကိုယ်ပိုင် preference၊ share မလုပ်ပါ |
| API module standard တွေ | Directory | အဲဒီ module တစ်ခုတည်းအတွက်ပဲ သီးသန့်ပါ |

**အမြန် update workflow:**

1. Rule တစ်ခုတည်းအတွက်: `/memory` နဲ့ editor ကို ဖွင့်ပါ၊ ဒါမှမဟုတ် စကားပြောသလို တောင်းပါ
2. ပြောင်းလဲမှု အများကြီးအတွက်: `/memory` နဲ့ editor ကို ဖွင့်ပါ
3. ပထမဆုံး setup အတွက်: `/init` နဲ့ template ဖန်တီးပါ

**Import အကောင်းဆုံး လေ့ကျင့်မှုတွေ:**

```markdown
# Good: Reference existing docs
@README.md
@docs/architecture.md
@package.json

# Avoid: Copying content that exists elsewhere
# Instead of copying README content into CLAUDE.md, just import it
```

<a id="installation-instructions"></a>

## Install လုပ်ဖို့ လမ်းညွှန်ချက်တွေ

<a id="setup-project-memory"></a>

### Project Memory ကို Setup လုပ်ခြင်း

<a id="method-1-using-init-command-recommended"></a>

#### နည်း 1: `/init` Command ကို သုံးခြင်း (အကြံပြု)

Project memory ကို setup လုပ်ဖို့ အမြန်ဆုံးနည်း:

1. **Project directory ဆီ သွားပါ:**
   ```bash
   cd /path/to/your/project
   ```

2. **Claude Code ထဲမှာ init command ကို run ပါ:**
   ```bash
   /init
   ```

3. **Claude က CLAUDE.md ကို ဖန်တီးပြီး** template ဖွဲ့စည်းပုံနဲ့ ဖြည့်ပေးပါလိမ့်မယ်

4. **ထုတ်ပေးတဲ့ file ကို** project လိုအပ်ချက်နဲ့ ကိုက်အောင် ပြင်ပါ

5. **Git ထဲ commit လုပ်ပါ:**
   ```bash
   git add CLAUDE.md
   git commit -m "Initialize project memory with /init"
   ```

<a id="method-2-manual-creation"></a>

#### နည်း 2: ကိုယ်တိုင် ဖန်တီးခြင်း

ကိုယ်တိုင် setup လုပ်ချင်ရင်:

1. **Project root မှာ CLAUDE.md ဖန်တီးပါ:**
   ```bash
   cd /path/to/your/project
   touch CLAUDE.md
   ```

2. **Project standard တွေ ထည့်ပါ:**
   ```bash
   cat > CLAUDE.md << 'EOF'
   # Project Configuration

   ## Project Overview
   - **Name**: Your Project Name
   - **Tech Stack**: List your technologies
   - **Team Size**: Number of developers

   ## Development Standards
   - Your coding standards
   - Naming conventions
   - Testing requirements
   EOF
   ```

3. **Git ထဲ commit လုပ်ပါ:**
   ```bash
   git add CLAUDE.md
   git commit -m "Add project memory configuration"
   ```

<a id="setup-personal-memory"></a>

### ကိုယ်ပိုင် Memory ကို Setup လုပ်ခြင်း

1. **~/.claude directory ကို ဖန်တီးပါ:**
   ```bash
   mkdir -p ~/.claude
   ```

2. **ကိုယ်ပိုင် CLAUDE.md ကို ဖန်တီးပါ:**
   ```bash
   touch ~/.claude/CLAUDE.md
   ```

3. **ကိုယ့် preference တွေ ထည့်ပါ:**
   ```bash
   cat > ~/.claude/CLAUDE.md << 'EOF'
   # My Development Preferences

   ## About Me
   - Experience Level: [Your level]
   - Preferred Languages: [Your languages]
   - Communication Style: [Your style]

   ## Code Preferences
   - [Your preferences]
   EOF
   ```

<a id="setup-directory-specific-memory"></a>

### Directory-Specific Memory ကို Setup လုပ်ခြင်း

1. **သီးသန့် directory တွေအတွက် memory ဖန်တီးပါ:**
   ```bash
   mkdir -p /path/to/directory/.claude
   touch /path/to/directory/CLAUDE.md
   ```

2. **Directory-specific rule တွေ ထည့်ပါ:**
   ```bash
   cat > /path/to/directory/CLAUDE.md << 'EOF'
   # [Directory Name] Standards

   This file supplements root CLAUDE.md for this directory. Memory files are
   concatenated, not overridden — Claude Code loads this file on demand when it
   reads, writes, or edits files in this directory.

   ## [Specific Standards]
   EOF
   ```

3. **Version control ထဲ commit လုပ်ပါ:**
   ```bash
   git add /path/to/directory/CLAUDE.md
   git commit -m "Add [directory] memory configuration"
   ```

<a id="verify-setup"></a>

### Setup ကို စစ်ဆေးခြင်း

1. **Memory တည်နေရာတွေကို စစ်ပါ:**
   ```bash
   # Project root memory
   ls -la ./CLAUDE.md

   # Personal memory
   ls -la ~/.claude/CLAUDE.md
   ```

2. **Claude Code က** session စတဲ့အခါ ဒီ file တွေကို **အလိုအလျောက် load လုပ်ပါလိမ့်မယ်**

3. **Project ထဲမှာ session အသစ်တစ်ခု စပြီး** Claude Code နဲ့ စမ်းကြည့်ပါ

<a id="official-documentation"></a>

## Official Documentation

နောက်ဆုံး အချက်အလက်အတွက် official Claude Code documentation ကို ကြည့်ပါ:

- **[Memory Documentation](https://code.claude.com/docs/en/memory)** - Memory system reference အပြည့်အစုံ
- **[Slash Commands Reference](https://code.claude.com/docs/en/interactive-mode)** - `/init` နဲ့ `/memory` အပါအဝင် built-in command အားလုံး
- **[CLI Reference](https://code.claude.com/docs/en/cli-reference)** - Command-line interface documentation

<a id="key-technical-details-from-official-docs"></a>

### Official Docs က အဓိက နည်းပညာဆိုင်ရာ အသေးစိတ်တွေ

**Memory Loading:**

- Working directory နဲ့ အထက်က CLAUDE.md file တွေ၊ scope မလုပ်ထားတဲ့ rule တွေနဲ့ `MEMORY.md` ရဲ့ အစကို Claude Code launch လုပ်တဲ့အခါ အလိုအလျောက် load လုပ်ပါတယ်
- Claude က လက်ရှိ working directory ကနေ အပေါ်ကို တက်ပြီး CLAUDE.md file တွေကို ရှာပါတယ်
- Subtree file တွေကို အဲဒီ directory တွေကို ဝင်ကြည့်တဲ့အခါ context အလိုက် ရှာပြီး load လုပ်ပါတယ်

**Import Syntax:**

- ပြင်ပ content ထည့်ဖို့ `@path/to/file` ကို သုံးပါ (ဥပမာ `@~/.claude/my-project-instructions.md`)
- Relative path နဲ့ absolute path နှစ်မျိုးလုံးကို လက်ခံပါတယ် (relative path တွေက working directory မဟုတ်ဘဲ import ပါတဲ့ file နဲ့ relative ဖြစ်ပါတယ်)
- Recursive import ကို အများဆုံး 4 hop အထိ လက်ခံပါတယ်
- ပြင်ပ import ပထမဆုံးအကြိမ်တွေက အတည်ပြု dialog ကို ပြပါတယ်
- Markdown code span ဒါမှမဟုတ် code block ထဲမှာ မ evaluate လုပ်ပါဘူး
- ကိုးကားထားတဲ့ content ကို Claude ရဲ့ context ထဲ အလိုအလျောက် ထည့်ပေးပါတယ်

**CLAUDE.md Load Order** (context ထဲ ပေါင်းထည့်တာ၊ တင်းကျပ်တဲ့ override မဟုတ်ပါ — အထက်က [Claude Code ထဲက Memory Hierarchy](#memory-hierarchy-in-claude-code) ကို ကြည့်ပါ):

1. Managed Policy (အရင်ဆုံး load)
2. User-Level Rules (`~/.claude/rules/`)
3. User Memory
4. Project Rules (`.claude/rules/`)
5. Project Memory
6. Local Project Memory (နောက်ဆုံး load)

Auto Memory က သီးခြား mechanism (`~/.claude/projects/<project>/memory/`) ဖြစ်ပြီး ဒီ concatenation order ရဲ့ အစိတ်အပိုင်း မဟုတ်ပါဘူး။

<a id="related-concepts-links"></a>

## ဆက်စပ် Concept Link တွေ

<a id="integration-points"></a>

### Integration Point တွေ
- [MCP Protocol](../05-mcp/) - Memory နဲ့အတူ live data ကို ရယူခြင်း
- [Slash Commands](../01-slash-commands/) - Session-specific shortcut တွေ
- [Skills](../03-skills/) - Memory context နဲ့ အလိုအလျောက် workflow တွေ

<a id="related-claude-features"></a>

### ဆက်စပ် Claude Feature တွေ
- [Claude Web Memory](https://claude.ai) - အလိုအလျောက် synthesis
- [Official Memory Docs](https://code.claude.com/docs/en/memory) - Anthropic documentation

---

**Last Updated**: November 1, 2026
**Claude Code Version**: 2.1.316
**Sources**:
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/memory#agents-md
- https://code.claude.com/docs/en/memory#when-agents-md-support-is-unavailable
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/claude-directory
- https://code.claude.com/docs/en/memory#deploy-organization-wide-claude-md
- https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/memory#claude-ignores-the-end-of-my-subdirectory-claude-md
- https://code.claude.com/docs/en/memory#how-it-works
- https://code.claude.com/docs/en/memory#path-specific-rules
- https://code.claude.com/docs/en/memory#how-claude-md-files-load
- https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install
- https://code.claude.com/docs/en/best-practices
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
