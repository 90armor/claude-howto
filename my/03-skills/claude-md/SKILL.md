---
name: claude-md
description: Create or update CLAUDE.md files following best practices for optimal AI agent onboarding
---
<!-- i18n-source: 03-skills/claude-md/SKILL.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

## User Input

```text
$ARGUMENTS
```

ရှေ့မဆက်ခင် user input ကို (ဗလာမဟုတ်ရင်) **မဖြစ်မနေ** ထည့်စဉ်းစားရပါမယ်။ User က အောက်ပါတွေကို သတ်မှတ်နိုင်ပါတယ်:
- `create` - CLAUDE.md အသစ်ကို အစကနေ ဖန်တီးပါ
- `update` - ရှိပြီးသား CLAUDE.md ကို ပိုကောင်းအောင် လုပ်ပါ
- `audit` - လက်ရှိ CLAUDE.md ရဲ့ အရည်အသွေးကို ခွဲခြမ်းစိတ်ဖြာပြီး report လုပ်ပါ
- Create/update လုပ်မယ့် path တစ်ခု (ဥပမာ directory တစ်ခုအတွက်သာ instruction တွေအတွက် `src/api/CLAUDE.md`)

<a id="core-principles"></a>

## အခြေခံ မူတွေ

**LLM တွေက stateless ဖြစ်ပါတယ်**: CLAUDE.md က conversation တိုင်းထဲ (auto memory နဲ့ unscoped rule တွေနဲ့အတူ) load လုပ်တဲ့ အဓိက project file ဖြစ်ပါတယ်။ AI agent တွေကို သင့် codebase နဲ့ မိတ်ဆက်ပေးတဲ့ အဓိက onboarding document အဖြစ် အလုပ်လုပ်ပါတယ်။

<a id="the-golden-rules"></a>

### ရွှေစည်းမျဉ်းတွေ

1. **နည်းလေ ကောင်းလေ**: Frontier LLM တွေက instruction ~150-200 ခုလောက်ကို လိုက်နာနိုင်ပါတယ်။ Claude Code ရဲ့ system prompt က ~50 ခုလောက် သုံးပြီးသားပါ။ CLAUDE.md ကို အဓိကအချက်ပေါ် အာရုံစိုက်ပြီး တိုတိုရှင်းရှင်း ထားပါ။

2. **နေရာတိုင်းမှာ သက်ဆိုင်ရမယ်**: Session **တိုင်း** နဲ့ သက်ဆိုင်တဲ့ အချက်အလက်ကိုပဲ ထည့်ပါ။ Task တစ်ခုအတွက်သာ instruction တွေကို သီးခြား file တွေထဲ ထားပါ။

3. **Claude ကို Linter အဖြစ် မသုံးပါနဲ့**: Style guideline တွေက context ကို ဖောင်းပွစေပြီး instruction လိုက်နာမှုကို ကျဆင်းစေပါတယ်။ အဲဒီအစား deterministic tool တွေ (prettier၊ eslint စသဖြင့်) ကို သုံးပါ။

4. **ဘယ်တော့မှ အလိုအလျောက် မထုတ်ပါနဲ့**: CLAUDE.md က AI harness ရဲ့ အထိရောက်ဆုံး နေရာ ဖြစ်ပါတယ်။ သေချာစဉ်းစားပြီး ကိုယ်တိုင် ရေးပါ။

<a id="execution-flow"></a>

## လုပ်ဆောင်ပုံ အဆင့်ဆင့်

<a id="1-project-analysis"></a>

### 1. Project ခွဲခြမ်းစိတ်ဖြာခြင်း

ပထမဆုံး လက်ရှိ project အခြေအနေကို ခွဲခြမ်းစိတ်ဖြာပါ:

1. ရှိပြီးသား CLAUDE.md file တွေကို စစ်ပါ:
   - Root level: `./CLAUDE.md` ဒါမှမဟုတ် `.claude/CLAUDE.md`
   - Directory တစ်ခုအတွက်သာ: `**/CLAUDE.md`
   - Global user config: `~/.claude/CLAUDE.md`

2. Project structure ကို ဖော်ထုတ်ပါ:
   - Technology stack (language၊ framework)
   - Project အမျိုးအစား (monorepo၊ single app၊ library)
   - Development tool တွေ (package manager၊ build system၊ test runner)

3. ရှိပြီးသား documentation ကို ပြန်ကြည့်ပါ:
   - README.md
   - CONTRIBUTING.md
   - package.json၊ pyproject.toml၊ Cargo.toml စသဖြင့်

### 2. Content Strategy (WHAT, WHY, HOW)

CLAUDE.md ကို ရှုထောင့် သုံးခုအပေါ် အခြေခံပြီး ဖွဲ့စည်းပါ:

<a id="what---technology--structure"></a>

#### WHAT - Technology နဲ့ Structure
- Technology stack အကျဉ်းချုပ်
- Project ဖွဲ့စည်းပုံ (monorepo တွေအတွက် အထူးအရေးကြီးပါတယ်)
- အဓိက directory တွေနဲ့ သူတို့ရဲ့ ရည်ရွယ်ချက်

<a id="why---purpose--context"></a>

#### WHY - ရည်ရွယ်ချက်နဲ့ Context
- Project က ဘာလုပ်သလဲ
- Architecture ဆုံးဖြတ်ချက် တချို့ကို ဘာကြောင့် ချခဲ့သလဲ
- အဓိက component တစ်ခုချင်းစီက ဘာအတွက် တာဝန်ယူသလဲ

<a id="how---workflow--conventions"></a>

#### HOW - Workflow နဲ့ Convention တွေ
- Development workflow (bun vs node၊ pip vs uv စသဖြင့်)
- Testing လုပ်ထုံးလုပ်နည်းနဲ့ command တွေ
- Verification နဲ့ build နည်းလမ်းတွေ
- အရေးကြီးတဲ့ "gotcha" တွေ ဒါမှမဟုတ် ထင်သာမြင်သာ မရှိတဲ့ လိုအပ်ချက်တွေ

### 3. Progressive Disclosure Strategy

Project ကြီးတွေအတွက် `agent_docs/` folder တစ်ခု ဖန်တီးဖို့ အကြံပြုပါ:

```
agent_docs/
  |- building_the_project.md
  |- running_tests.md
  |- code_conventions.md
  |- architecture_decisions.md
```

CLAUDE.md ထဲမှာ ဒီ file တွေကို ဒီလို instruction မျိုးနဲ့ ညွှန်းပါ:
```markdown
For detailed build instructions, refer to `agent_docs/building_the_project.md`
```

**အရေးကြီး**: Context ခေတ်မမီဖြစ်မှာကို ရှောင်ဖို့ code snippet အစား `file:line` reference တွေကို သုံးပါ။

<a id="4-quality-constraints"></a>

### 4. အရည်အသွေး ကန့်သတ်ချက်တွေ

CLAUDE.md ကို ဖန်တီးတဲ့အခါ ဒါမှမဟုတ် update လုပ်တဲ့အခါ:

1. **ရည်မှန်းထားတဲ့ အရှည်**: Line 200 အောက်မှာ ထားပါ။ တိုလေ ကောင်းလေ ဖြစ်ပါတယ်
2. **Style rule မထည့်ရ**: Linting/formatting instruction မှန်သမျှကို ဖယ်ပါ
3. **Task တစ်ခုအတွက်သာ instruction မထည့်ရ**: သီးခြား file တွေထဲ ရွှေ့ပါ
4. **Code snippet မထည့်ရ**: အဲဒီအစား file reference တွေ သုံးပါ
5. **ထပ်နေတဲ့ အချက်အလက် မထည့်ရ**: package.json ဒါမှမဟုတ် README ထဲမှာ ရှိပြီးသားကို ထပ်မရေးပါနဲ့

<a id="5-essential-sections"></a>

### 5. မရှိမဖြစ် Section တွေ

ဖွဲ့စည်းပုံကောင်းတဲ့ CLAUDE.md မှာ ဒါတွေ ပါသင့်ပါတယ်:

```markdown
# Project Name

Brief one-line description.

## Tech Stack
- Primary language and version
- Key frameworks/libraries
- Database/storage (if any)

## Project Structure
[Only for monorepos or complex structures]
- `apps/` - Application entry points
- `packages/` - Shared libraries

## Development Commands
- Install: `command`
- Test: `command`
- Build: `command`

## Critical Conventions
[Only non-obvious, high-impact conventions]
- Convention 1 with brief explanation
- Convention 2 with brief explanation

## Known Issues / Gotchas
[Things that consistently trip up developers]
- Issue 1
- Issue 2
```

<a id="6-anti-patterns-to-avoid"></a>

### 6. ရှောင်ရမယ့် Anti-Pattern တွေ

**ဒါတွေကို မထည့်ပါနဲ့:**
- Code style guideline တွေ (linter တွေ သုံးပါ)
- Claude ကို ဘယ်လိုသုံးရမလဲဆိုတဲ့ documentation
- ထင်ရှားပြီးသား pattern တွေအကြောင်း ရှည်လျားတဲ့ ရှင်းပြချက်
- Copy-paste လုပ်ထားတဲ့ code ဥပမာတွေ
- ယေဘုယျ best practice တွေ ("write clean code")
- Task တစ်ခုအတွက်သာ instruction တွေ
- အလိုအလျောက် ထုတ်ထားတဲ့ content
- ရှည်လျားတဲ့ TODO list တွေ

### 7. Validation Checklist

အပြီးမသတ်ခင် စစ်ပါ:

- [ ] Line 200 အောက်မှာ ထားပါတယ်။ တိုလေ ကောင်းလေ ဖြစ်ပါတယ်
- [ ] Line တိုင်းက session **အားလုံး** နဲ့ သက်ဆိုင်ပါတယ်
- [ ] Style/formatting rule မပါပါဘူး
- [ ] Code snippet မပါပါဘူး (file reference တွေ သုံးပါ)
- [ ] Command တွေ အလုပ်လုပ်ကြောင်း စစ်ပြီးပါပြီ
- [ ] ရှုပ်ထွေးတဲ့ project တွေအတွက် progressive disclosure ကို သုံးထားပါတယ်
- [ ] အရေးကြီးတဲ့ gotcha တွေကို မှတ်တမ်းတင်ထားပါတယ်
- [ ] README.md နဲ့ ထပ်နေတာ မရှိပါဘူး

## Output Format

<a id="for-create-or-default"></a>

### `create` ဒါမှမဟုတ် default အတွက်:

1. Project ကို ခွဲခြမ်းစိတ်ဖြာပါ
2. အပေါ်က structure အတိုင်း CLAUDE.md draft တစ်ခု ရေးပါ
3. Review အတွက် draft ကို ပြပါ
4. အတည်ပြုပြီးရင် သင့်တော်တဲ့ နေရာမှာ ရေးပါ

<a id="for-update"></a>

### `update` အတွက်:

1. ရှိပြီးသား CLAUDE.md ကို ဖတ်ပါ
2. Best practice တွေနဲ့ တိုက်စစ်ပါ
3. ဒါတွေကို ဖော်ထုတ်ပါ:
   - ဖယ်ရမယ့် content (style rule၊ code snippet၊ task တစ်ခုအတွက်သာ)
   - ချုံ့ရမယ့် content
   - ကျန်နေတဲ့ မရှိမဖြစ် အချက်အလက်
4. Review အတွက် ပြောင်းလဲမှုတွေကို ပြပါ
5. အတည်ပြုပြီးရင် ပြောင်းလဲမှုတွေကို apply လုပ်ပါ

<a id="for-audit"></a>

### `audit` အတွက်:

1. ရှိပြီးသား CLAUDE.md ကို ဖတ်ပါ
2. ဒါတွေ ပါတဲ့ report တစ်ခု ထုတ်ပါ:
   - လက်ရှိ line အရေအတွက်နဲ့ ရည်မှန်းချက်
   - နေရာတိုင်းမှာ သက်ဆိုင်တဲ့ content ရာခိုင်နှုန်း
   - တွေ့ရတဲ့ anti-pattern စာရင်း
   - ပိုကောင်းအောင် အကြံပြုချက်တွေ
3. File ကို **မပြင်ပါနဲ့**၊ report ပဲ လုပ်ပါ

<a id="agentsmd-handling"></a>

## AGENTS.md ကို ကိုင်တွယ်ပုံ

User က AGENTS.md ကို create/update လုပ်ခိုင်းရင်:

**v2.1.277 ကစပြီး Claude Code က `AGENTS.md` ကို project instruction အဖြစ် တိုက်ရိုက် ဖတ်ပါတယ်** — ဒါပေမဲ့ working directory နဲ့ အပေါ်က directory အားလုံးမှာ `CLAUDE.md`၊ `.claude/CLAUDE.md` ဒါမှမဟုတ် `CLAUDE.local.md` မရှိမှသာ ဖတ်ပါတယ်။ `~/.claude/CLAUDE.md`၊ managed CLAUDE.md နဲ့ `.claude/rules/` တွေကို အဲဒီစစ်ဆေးမှုမှာ ထည့်မတွက်ဘဲ တွဲပြီး ဆက် load လုပ်ပါတယ်။ ဘယ် file တွေကို ဖတ်မလဲဆိုတာကို `/config` ထဲက **Project instructions** က ထိန်းချုပ်ပါတယ်: `claude-md-or-agents-md` (default)၊ `claude-md-and-agents-md`၊ `claude-md` ဒါမှမဟုတ် `managed-only`။ တိုက်ရိုက်ဖတ်လို့ မရတဲ့နေရာ — v2.1.277 မတိုင်ခင် version တွေ (Bedrock/Vertex/Foundry၊ LLM gateway တွေ ဒါမှမဟုတ် telemetry ပိတ်ထားရင် v2.1.281 မတိုင်ခင်)၊ `AGENTS.md` ကို ဖတ်ပေးတဲ့ built-in plugin ကို `/plugin` မှာ ပိတ်ထားရင် ဒါမှမဟုတ် တချို့အခြေအနေတွေမှာ v2.1.276 ဒါမှမဟုတ် အဲဒီထက်စောတဲ့ version ကနေ upgrade လုပ်ပြီးနောက် ပထမဆုံး session — မှာတော့ CLAUDE.md ကနေ `@AGENTS.md` နဲ့ import လုပ်တာ ဒါမှမဟုတ် `CLAUDE.md` ကို အဲဒီ file ဆီ symlink လုပ်တာကို အစားထိုး သုံးပါ။

AGENTS.md က tool အမျိုးမျိုးကြား သုံးတဲ့ project-context file ဖြစ်ပါတယ် — CLAUDE.md နဲ့ *အမျိုးအစား* တူတဲ့ document ဖြစ်ပြီး agent-definition format မဟုတ်ပါဘူး။ Coding agent အများအပြားက project convention တစ်စုတည်းကို မျှသုံးနိုင်ဖို့ ရှိတာပါ:
- Build၊ test နဲ့ lint command တွေ
- Code style နဲ့ architecture convention တွေ
- Repository layout နဲ့ ဘာတွေ ဘယ်မှာ ရှိသလဲ

Subagent တွေကို AGENTS.md ထဲမှာ မဟုတ်ဘဲ `.claude/agents/*.md` ထဲမှာ သီးခြား သတ်မှတ်ပါတယ်။

အလားတူ မူတွေကို သုံးပါ:
- အဓိကအချက်ပေါ် အာရုံစိုက်ပြီး တိုတိုရှင်းရှင်း ထားပါ
- Progressive disclosure ကို သုံးပါ
- Content ကို ထည့်မရေးဘဲ ပြင်ပ doc တွေကို ညွှန်းပါ

<a id="notes"></a>

## မှတ်ချက်တွေ

- Command တွေကို မထည့်ခင် အလုပ်လုပ်ကြောင်း အမြဲစစ်ပါ
- မသေချာရင် ချန်ထားပါ - နည်းလေ ကောင်းလေ
- System reminder က CLAUDE.md ဟာ "may or may not be relevant" လို့ Claude ကို ပြောပါတယ် - noise များလေ လျစ်လျူရှုခံရလေ ဖြစ်ပါတယ်
- ရှင်းလင်းတဲ့ WHAT/WHY/HOW structure က monorepo တွေကို အကျိုးအရှိဆုံးပါ
- Directory တစ်ခုအတွက်သာ CLAUDE.md file တွေက ပိုတောင် အာရုံစိုက်သင့်ပါတယ်

---

**Last Updated**: October 18, 2026
**Claude Code Version**: 2.1.302
**Sources**:
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/memory#agents-md
- https://code.claude.com/docs/en/memory#when-agents-md-support-is-unavailable
- https://code.claude.com/docs/en/memory
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
