# မြန်မာဘာသာပြန် Glossary နဲ့ ရေးဟန်လမ်းညွှန်

# Burmese Translation Glossary & Style Guide

> **အရေးကြီး:** ဒီစာတမ်းမှာ Claude How To ကို မြန်မာလို ဘာသာပြန်တဲ့အခါ လိုက်နာရမယ့် စည်းမျဉ်းတွေ ပါပါတယ်။ ဘာသာပြန်မစခင် အရင်ဖတ်ပါ။

## အခြေခံမူ

- **မူရင်း:** English ဖိုင်ကနေပဲ ဘာသာပြန်ပါ။ `fa/`၊ `ja/`၊ `ko/`၊ `uk/`၊ `vi/`၊ `zh/` စတဲ့ တခြား locale တွေကနေ မပြန်ပါနဲ့။
- **မထည့်ရ၊ မကျော်ရ:** English မှာ မပါတဲ့ စာ၊ ထင်မြင်ချက်၊ ရှင်းပြချက်တွေကို မထည့်ပါနဲ့ (#216)။ စာပိုဒ်၊ ဇယား row နဲ့ list item တွေကိုလည်း မကျော်ပါနဲ့။
- **Encoding:** Unicode ပဲ သုံးပါ။ Zawgyi ကို မသုံးရပါဘူး။ မသေချာရင် [myanmar-tools Zawgyi detector](https://github.com/google/myanmar-tools) နဲ့ စစ်ပါ။
- **Space:** မြန်မာစာကြားထဲမှာပါတဲ့ English စကားလုံး၊ inline code နဲ့ link တွေရဲ့ ရှေ့နဲ့နောက်မှာ space ခြားပါ။ ✅ `skill ကို ဦးစားပေးပါတယ်` ❌ `skillကို ဦးစားပေးပါတယ်`
- **ဂဏန်း:** စာကြောင်း၊ ဇယား၊ version နဲ့ ရက်စွဲ အားလုံးမှာ ASCII `0-9` ပဲ သုံးပါ။ မြန်မာဂဏန်း (`၀`-`၉`) ကို မသုံးပါနဲ့။
- **ရက်စွဲ:** စာကြောင်းထဲက ရက်စွဲကို English format အတိုင်း ထားပါ။ ✅ `November 30, 2026 မှာ ဖယ်ရှားပါမယ်` ❌ `2026 ခုနှစ် နိုဝင်ဘာလ 30 ရက်နေ့မှာ ဖယ်ရှားပါမယ်`
- **List:** Line အစမှာ list marker ကို `1.`၊ `2.` ပဲ သုံးပါ။ `၁.` နဲ့ရေးရင် Markdown က list အဖြစ် မသိပါဘူး။
- **ခြားတဲ့ သင်္ကေတ:** စာကြောင်းထဲက စာရင်းကို ကော်မာအစား `၊` နဲ့ ခြားပါ။ Inline code စာရင်းမှာလည်း ဒီအတိုင်းပါပဲ။ ✅ `` `feat`၊ `fix`၊ `docs` ``
- **ISO ရက်စွဲ:** Version history လို မှတ်တမ်းထဲက `2025-01-15` ပုံစံ ရက်စွဲကို မပြောင်းပါနဲ့။ English format ပြောင်းတာက စာကြောင်းထဲက ရက်စွဲအတွက်ပဲ ဖြစ်ပါတယ်။
- **ZWSP:** Heading ထဲမှာ U+200B (zero-width space) ကို မသုံးပါနဲ့။ မမြင်ရတဲ့ character ဖြစ်လို့ anchor ရေးတဲ့အခါ မှားလွယ်ပါတယ်။ `scripts/check_cross_references.py` ကလည်း ဒီ character ကို ဖယ်ထုတ်ပါတယ်။

---

## ရေးဟန်

ယဉ်ကျေးတဲ့ ပြောဟန် (`ပါတယ်`၊ `ရဲ့`၊ `တွေ`၊ `နဲ့`) ကို သုံးပါ။ စာပေဟန် (`သည်`၊ `၏`၊ `များ`၊ `နှင့်`) ကို မသုံးပါနဲ့။

- **EN:** Hooks are automated scripts that execute in response to specific events during Claude Code sessions.
  - ✅ Hook တွေဆိုတာ Claude Code session တွေအတွင်းမှာ သတ်မှတ်ထားတဲ့ event တွေဖြစ်လာတဲ့အခါ အလိုအလျောက် အလုပ်လုပ်ပေးတဲ့ script တွေ ဖြစ်ပါတယ်။
  - ❌ Hook များသည် Claude Code session များအတွင်း သတ်မှတ်ထားသော event များ ဖြစ်ပေါ်သည့်အခါ အလိုအလျောက် အလုပ်လုပ်သည့် script များ ဖြစ်သည်။
- **EN:** If a skill and a command share the same name, the **skill takes precedence**.
  - ✅ Skill တစ်ခုနဲ့ command တစ်ခုရဲ့ နာမည်တူနေရင် **skill ကို ဦးစားပေးပါတယ်**။
  - ❌ Skill တစ်ခုနှင့် command တစ်ခုတို့၏ အမည်တူနေပါက **skill ကို ဦးစားပေးသည်**။

English noun အများကိန်းကို `-s` မထည့်ဘဲ `တွေ` နဲ့ ပြပါ။ ✅ `hook တွေ` ❌ `hooks တွေ`

စာကြောင်းအစမှာ English စကားလုံး လာရင် အကြီးနဲ့ စပါ။ ✅ `Hook တွေဆိုတာ...` ❌ `hook တွေဆိုတာ...`။ Code၊ command နဲ့ path ကတော့ မူရင်းအတိုင်း ထားပါ။

### သတ်မှတ်ထားတဲ့ အသုံးအနှုန်းတွေ

| English | မြန်မာ | မှတ်ချက် |
|---|---|---|
| MUST | **မဖြစ်မနေ** | စာလုံးကြီး MUST ကိုပဲ bold ထားပါ။ စာလုံးသေး must ဆိုရင် bold မထားပါနဲ့ |
| optional | မထည့်လည်း ရပါတယ် | **မဖြစ်မနေ** နဲ့ မရောအောင်ပါ |
| Step N | အဆင့် N | Heading နဲ့ အဲဒီ heading ကို ညွှန်းတဲ့ နေရာတွေမှာပါ |
| Example N | နမူနာ N | |
| Workaround | ဖြေရှင်းနည်း | |

Agent ဖိုင်ရဲ့ body က system prompt ဖြစ်ပါတယ်။ "You are…" ကို "သင်က … ဖြစ်ပါတယ်" လို့ ပြန်ပါ။

---

## ဘာသာမပြန်ရတာတွေ

- Code block ထဲက code (comment ကိုပဲ ပြန်ပါ)
- Command၊ flag၊ path၊ environment variable နာမည်၊ JSON/YAML key နဲ့ config value (`deny`၊ `allow`၊ `default` စတာတွေ)
- Link path နဲ့ `#anchor` ([Link နဲ့ anchor](#link-နဲ့-anchor) ကို ကြည့်ပါ)
- Frontmatter key နဲ့ value အားလုံး (`name`၊ `description` အပါအဝင်)
- CLI output နမူနာနဲ့ commit message နမူနာ
- Mermaid keyword နဲ့ node ID (`graph`၊ `flowchart`၊ `sequenceDiagram`၊ `participant`၊ `-->`)။ Label ကိုပဲ ပြန်ပါ။
- Product နာမည်: Claude, Claude Code, Anthropic, MCP, CLAUDE.md, SKILL.md, model နာမည် (Opus, Sonnet, Haiku, Fable), GitHub, VS Code
- Footer label နဲ့ value အားလုံး ([Footer](#footer) ကို ကြည့်ပါ)
- Code fence မပါတဲ့ (untagged) အဆင့်ပြ diagram တွေ (`1. ...`၊ `├──` နဲ့ ရေးထားတဲ့ step တွေ)
- Transcript block တွေ (`User:`/`Claude:` စာသား၊ example workflow)။ ကွင်းထဲက ရှင်းပြချက် (`[User presses Esc+Esc ...]`) နဲ့ UI option နာမည်တွေလည်း အပါအဝင်ပါ
- English စာရေးပုံကို ပြတဲ့ နမူနာ စာသား (ဥပမာ brand-voice ရဲ့ good/bad နမူနာ)။ Heading နဲ့ ရှင်းပြချက်ကိုတော့ ပြန်ပါ
- Code fence ထဲက Markdown template တွေ။ Fence ပြင်ပက template တွေကိုတော့ placeholder အပါအဝင် အပြည့်ပြန်ပါ
- Agent output ပုံစံထဲက bold field label (`**Severity**`၊ `**Location**` စတာတွေ)။ နောက်က ရှင်းပြချက်ကိုပဲ ပြန်ပါ
- နည်းပညာ နာမည်တွေ: code smell နဲ့ refactoring နည်း (Long Method၊ Extract Method)၊ severity (Low/Medium/High/Critical)၊ ADR status တန်ဖိုး၊ "Phase N"၊ heading ထဲက နည်းပညာ ခေါင်းစဉ် (Database Migration၊ Performance Optimization)

```bash
# ✅ comment ကိုပဲ ပြန်ပါ
# ဒီ command က project ကို build လုပ်ပါတယ်
npm run build
```

---

## Glossary

Developer တွေ နေ့စဉ် English အတိုင်း ပြောနေကျ ဖြစ်လို့ term အားလုံးကို English အတိုင်းပဲ ထားပါ။ မှတ်ချက် column က အဓိပ္ပာယ်ရှင်းပြချက်ပဲ ဖြစ်ပါတယ်။ ဘာသာပြန်ထဲမှာ အဲဒီစကားလုံးကို အစားမထိုးပါနဲ့။ ဇယားကို English ဖိုင်တွေထဲမှာ အသုံးများတဲ့ အစဉ်အတိုင်း စီထားပါတယ်။

| English | မြန်မာ | မှတ်ချက် |
|---------|--------|----------|
| plugin | plugin | Claude Code feature နာမည် |
| skill | skill | Feature နာမည်။ "ကျွမ်းကျင်မှု" လို့ မပြန်ပါနဲ့ |
| hook | hook | Feature နာမည် |
| session | session | Claude Code နဲ့ အလုပ်လုပ်နေတဲ့ တစ်ကြိမ် |
| agent | agent | |
| subagent | subagent | |
| tool | tool | `Read`၊ `Bash` စတဲ့ tool နာမည်တွေ မပြန်ရ |
| memory | memory | CLAUDE.md memory feature |
| project | project | |
| model | model | AI model |
| command | command | |
| file / directory / folder | file / directory / folder | |
| prompt | prompt | |
| context / context window | context / context window | |
| settings | settings | `settings.json` key တွေ မပြန်ရ |
| permission / permission mode | permission / permission mode | ခွင့်ပြုချက် |
| test | test | စမ်းသပ်ခြင်း |
| input / output | input / output | |
| checkpoint | checkpoint | Feature နာမည် |
| MCP server | MCP server | |
| pull request / PR | pull request / PR | |
| install | install | ထည့်သွင်းခြင်း |
| workflow | workflow | လုပ်ငန်းစဉ် |
| background | background | `run_in_background` key မပြန်ရ |
| task | task | |
| issue | issue | GitHub issue |
| commit | commit | git command |
| marketplace | marketplace | Plugin marketplace |
| configuration | configuration | |
| feature | feature | လုပ်ဆောင်ချက် |
| slash command | slash command | `/` နဲ့ စတဲ့ command |
| refactor | refactor | |
| event | event | Event နာမည် (`PreToolUse` စတာတွေ) မပြန်ရ |
| token | token | |
| deploy | deploy | |
| template | template | |
| flag | flag | CLI flag (`--verbose` စတာတွေ) |
| worktree | worktree | git worktree |
| scope | scope | |
| rewind | rewind | `/rewind` command |
| frontmatter | frontmatter | |
| fork | fork | |
| branch | branch | git branch |
| terminal | terminal | |
| integration | integration | ပေါင်းစပ်မှု |
| sandbox | sandbox | |
| environment variable | environment variable | |
| repository | repository / repo | |
| argument | argument | |
| cache | cache | |

ဇယားထဲမှာ မပါတဲ့ term တွေ (matcher, auto mode, plan mode, agent team, headless, status line, output style စတာတွေ) ကိုလည်း English အတိုင်းပဲ ထားပါ။ အောက်က စကားလုံးတွေကိုလည်း English အတိုင်း ထားပါ: conversation, user, alias, error, dialog, picker, diff, effort level, renderer, overlay

---

## Link နဲ့ anchor

- Link text ကိုပဲ ပြန်ပါ။ Link path ကို မပြောင်းပါနဲ့။
- `my/` ထဲမှာ မရှိသေးတဲ့ဖိုင် (ဥပမာ `resources/` ထဲက ပုံ ဒါမှမဟုတ် ဘာသာမပြန်ရသေးတဲ့ module) ကို ညွှန်းရင် English ဖိုင်ကို ညွှန်းဖို့ `../` တစ်ဆင့် ထပ်ထည့်ပါ (`ja/README.md` ပုံစံ)။
- Module တစ်ခုကို `my/` ထဲ ဘာသာပြန်ပြီးတဲ့အခါ အဲဒီ module ရဲ့ English ဖိုင်ကို ညွှန်းထားတဲ့ `my/` ထဲက link တွေကို `my/` ဖိုင်ဆီ ပြန်ညွှန်းပါ။ ထပ်ထည့်ခဲ့တဲ့ `../` တစ်ဆင့်ကို ပြန်ဖြုတ်ရုံပါပဲ။ ဥပမာ `03-skills` ကို ဘာသာပြန်ပြီးရင် `my/01-slash-commands/README.md` ထဲက `[Skills](../../03-skills/)` ကို `[Skills](../03-skills/)` လို့ ပြင်ပါ။ ပြင်ရမယ့် link တွေကို ဒီလို ရှာပါ:

```bash
# ဥပမာ: 03-skills ကို ဘာသာပြန်ပြီးတဲ့အခါ English ဖိုင်ဆီ ညွှန်းနေဆဲ link တွေကို ရှာပါ
grep -rn '\.\./\.\./03-skills' my/
```
- English anchor ကို မပြောင်းပါနဲ့။ မြန်မာ heading ရဲ့ အပေါ်မှာ `<a id>` နဲ့ English anchor ကို ထည့်ပြီး link ထဲမှာလည်း English anchor ကိုပဲ သုံးပါ (`zh/LEARNING-ROADMAP.md` ပုံစံ)။

```markdown
<a id="hook-types"></a>

## Hook အမျိုးအစားတွေ

[Hook အမျိုးအစားတွေ](#hook-types) ကို ကြည့်ပါ။
```

`scripts/check_cross_references.py` က heading ကနေ ထွက်တဲ့ anchor ရော code block အပြင်ဘက်က `<a id>` ရော နှစ်မျိုးလုံးကို လက်ခံပါတယ်။

---

## i18n-source header

ဘာသာပြန်ထားတဲ့ ဖိုင်တိုင်းမှာ English မူရင်းဖိုင်၊ ဘာသာပြန်တုန်းက English commit နဲ့ ရက်စွဲကို မှတ်ထားပါ။

```markdown
<!-- i18n-source: 03-skills/brand-voice/SKILL.md -->
<!-- i18n-source-sha: a6380d8 -->
<!-- i18n-date: 2026-12-09 -->
```

- `i18n-source`: repo root ကနေ English ဖိုင်ရဲ့ path
- `i18n-source-sha`: `git log -1 --format=%h main -- <English ဖိုင် path>` ရဲ့ ရလဒ်
- `i18n-date`: `YYYY-MM-DD`

**ထည့်ရမယ့်နေရာ:**

- ပုံမှန်ဖိုင်: ဖိုင်ရဲ့ ပထမဆုံး line တွေမှာ ထည့်ပါ။
- Frontmatter ပါတဲ့ ဖိုင် (`SKILL.md`၊ `04-subagents/` ထဲက agent ဖိုင်၊ frontmatter ပါတဲ့ command ဖိုင်): ပိတ်တဲ့ `---` ရဲ့ **အောက်မှာ** ထည့်ပါ။ Claude Code က `---` ကို ပထမဆုံး line မှာ တွေ့မှ frontmatter အဖြစ် ဖတ်ပါတယ်။ Comment ကို ရှေ့မှာထည့်ရင် skill ပျက်သွားပါတယ် (#162၊ #202)။

✅ မှန်တယ် (`ko/` ပုံစံ):

```markdown
---
name: brand-voice
description: ...
---
<!-- i18n-source: 03-skills/brand-voice/SKILL.md -->
<!-- i18n-source-sha: a6380d8 -->
<!-- i18n-date: 2026-12-09 -->

# Brand Voice Skill
```

❌ မှားတယ်:

```markdown
<!-- i18n-source: 03-skills/brand-voice/SKILL.md -->
<!-- i18n-source-sha: a6380d8 -->
<!-- i18n-date: 2026-12-09 -->

---
name: brand-voice
---
```

> **သတိ:** `ja/03-skills/*/SKILL.md` နဲ့ `ja/04-subagents/*.md` တွေမှာ header ကို `---` ရှေ့မှာ ထည့်ထားဆဲ ဖြစ်ပါတယ်။ `ja/` ကို နမူနာ မယူပါနဲ့။

---

## Footer

Footer label ၄ ခု (`**Last Updated**`၊ `**Claude Code Version**`၊ `**Sources**`၊ `**Compatible Models**`) နဲ့ value (version၊ date၊ URL၊ model နာမည်) အားလုံးကို English အတိုင်း ထားပါ။ English မူရင်းထဲက footer ကို ဘာမှမပြောင်းဘဲ ကူးထည့်ပါ။

```markdown
**Last Updated**: November 13, 2026
**Claude Code Version**: 2.1.323
**Sources**:
- https://code.claude.com/docs/en/hooks
**Compatible Models**: Claude Fable 5.2, Claude Opus 5.5, ...
```

---

## English နဲ့ sync လုပ်ပုံ

```bash
# ဘာသာပြန်တုန်းက commit ကနေ အခုထိ English ဖိုင်မှာ ပြောင်းသွားတာတွေကို ကြည့်ပါ
git diff <i18n-source-sha> main -- 06-hooks/README.md
```

ပြောင်းသွားတဲ့ အပိုင်းကို `my/` ဖိုင်ထဲမှာ ပြန်ဘာသာပြန်ပြီး `i18n-source-sha` နဲ့ `i18n-date` ကို update လုပ်ပါ။ `scripts/sync_translations.py` က အလုပ်မလုပ်လို့ (#283) အားမကိုးပါနဲ့။

---

## Commit မလုပ်ခင် checklist

- [ ] Heading၊ code block နဲ့ Mermaid diagram အရေအတွက်က English မူရင်းနဲ့ တူပါတယ်
- [ ] Code၊ command နဲ့ config key တွေက မူရင်းအတိုင်း ဖြစ်ပါတယ်
- [ ] Zawgyi မပါပါဘူး
- [ ] Line အစမှာ `၁.` မပါပါဘူး
- [ ] i18n-source header ရှိပြီး frontmatter ပါတဲ့ဖိုင်မှာ `---` အောက်မှာ ရှိပါတယ်
- [ ] ဘာသာပြန်ပြီးသား module ဆီ link တွေက `my/` ဖိုင်ကို ညွှန်းပါတယ်။ Module အသစ်တစ်ခု ဘာသာပြန်ပြီးရင် အဲဒီ module ကို English ဖိုင်ဆီ ညွှန်းနေတဲ့ link တွေကိုလည်း ပြန်ပြင်ပါ။
- [ ] `python scripts/check_cross_references.py` pass ဖြစ်ပါတယ်
