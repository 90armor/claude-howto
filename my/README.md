<!-- i18n-source: README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-10 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../resources/logos/claude-howto-logo.svg">
</picture>

<p align="center">
  <a href="https://github.com/trending">
    <img src="https://img.shields.io/badge/GitHub-🔥%20%231%20Trending-purple?style=for-the-badge&logo=github"/>
  </a>
</p>

[![GitHub Stars](https://img.shields.io/github/stars/luongnv89/claude-howto?style=flat&color=gold)](https://github.com/luongnv89/claude-howto/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/luongnv89/claude-howto?style=flat)](https://github.com/luongnv89/claude-howto/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../LICENSE)
[![Version](https://img.shields.io/badge/version-2.1.325-brightgreen)](../CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-2.1+-purple)](https://code.claude.com)

🌐 **Language / Ngôn ngữ / 语言 / Мова / 언어:** [English](../README.md) | [Tiếng Việt](../vi/README.md) | [中文](../zh/README.md) | [Українська](../uk/README.md) | [日本語](../ja/README.md) | [한국어](../ko/README.md) | [فارسی](../fa/README.md) | [မြန်မာ](README.md)

<a id="master-claude-code-in-a-weekend"></a>

# Weekend တစ်ခုအတွင်း Claude Code ကို ကျွမ်းကျင်အောင် လေ့လာပါ

`claude` လို့ ရိုက်တတ်ရုံကနေ agent၊ hook၊ skill နဲ့ MCP server တွေကို ပေါင်းစပ်ခိုင်းစေနိုင်တဲ့အထိ ရောက်အောင် လေ့လာပါ။ ပုံနဲ့ရှင်းပြထားတဲ့ tutorial တွေ၊ copy-paste လုပ်လို့ရတဲ့ template တွေနဲ့ လမ်းညွှန်ပေးထားတဲ့ learning path တစ်ခု ပါပါတယ်။

**[15 မိနစ်အတွင်း စတင်ပါ](#get-started-in-15-minutes)** | **[ကိုယ့်အဆင့်ကို ရှာပါ](#not-sure-where-to-start)** | **[Feature Catalog ကို ကြည့်ပါ](../CATALOG.md)**

---

<a id="table-of-contents"></a>

## မာတိကာ

- [ပြဿနာ](#the-problem)
- [Claude How To က ဒီပြဿနာကို ဘယ်လိုဖြေရှင်းလဲ](#how-claude-how-to-fixes-this)
- [ဘယ်လို အလုပ်လုပ်လဲ](#how-it-works)
- [ဘယ်ကစရမလဲ မသေချာဘူးလား](#not-sure-where-to-start)
- [15 မိနစ်အတွင်း စတင်ပါ](#get-started-in-15-minutes)
- [ဒါနဲ့ ဘာတွေ တည်ဆောက်နိုင်လဲ](#what-can-you-build-with-this)
- [FAQ](#faq)
- [ပါဝင်ကူညီခြင်း](#contributing)
- [License](#license)

---

<a id="the-problem"></a>

## ပြဿနာ

Claude Code ကို install လုပ်ပြီးပါပြီ။ Prompt အနည်းငယ်လည်း run ကြည့်ပြီးပါပြီ။ အခု ဘာဆက်လုပ်ရမလဲ။

- **တရားဝင် docs က feature တွေကို ရှင်းပြပေမဲ့ အဲဒါတွေကို ဘယ်လိုပေါင်းသုံးရမလဲဆိုတာ မပြပါဘူး။** Slash command တွေ ရှိမှန်း သိပေမဲ့ အဲဒါတွေကို hook၊ memory နဲ့ subagent တွေနဲ့ ဆက်ပြီး တကယ် နာရီချီ သက်သာစေမယ့် workflow တစ်ခု ဘယ်လိုဖြစ်အောင် လုပ်ရမလဲဆိုတာ မသိပါဘူး။
- **ရှင်းလင်းတဲ့ learning path မရှိပါဘူး။** Hook မတိုင်ခင် MCP ကို လေ့လာသင့်လား။ Subagent မတိုင်ခင် skill ကို လေ့လာသင့်လား။ နောက်ဆုံး အရာအားလုံးကို ကျော်ဖတ်ပြီး ဘာတစ်ခုမှ မကျွမ်းကျင်ဖြစ်သွားပါတယ်။
- **နမူနာတွေက အခြေခံလွန်းပါတယ်။** "hello world" slash command တစ်ခုက memory ကိုသုံးတဲ့၊ အထူးပြု agent တွေဆီ အလုပ်လွှဲပေးတဲ့၊ security scan တွေကို အလိုအလျောက် run ပေးတဲ့ production code review pipeline တစ်ခု တည်ဆောက်ဖို့ မကူညီပါဘူး။

Claude Code ရဲ့ စွမ်းရည် 90% ကို အသုံးမချဘဲ ချန်ထားခဲ့ပါတယ်။ ပြီးတော့ ကိုယ်ဘာမသိသေးလဲဆိုတာကိုတောင် မသိပါဘူး။

---

<a id="how-claude-how-to-fixes-this"></a>

## Claude How To က ဒီပြဿနာကို ဘယ်လိုဖြေရှင်းလဲ

ဒါက feature reference နောက်တစ်ခု မဟုတ်ပါဘူး။ ဒါက **စနစ်တကျ စီထားတဲ့၊ ပုံနဲ့ရှင်းပြထားတဲ့၊ နမူနာအခြေခံ guide** တစ်ခု ဖြစ်ပါတယ်။ Claude Code feature တိုင်းကို ဘယ်လိုသုံးရမလဲဆိုတာ ဒီနေ့ပဲ ကိုယ့် project ထဲ ကူးထည့်လို့ရတဲ့ လက်တွေ့ template တွေနဲ့ သင်ပေးပါတယ်။

| | တရားဝင် Docs | ဒီ Guide |
|--|---------------|------------|
| **ပုံစံ** | Reference documentation | Mermaid diagram တွေနဲ့ ပုံနဲ့ရှင်းပြထားတဲ့ tutorial တွေ |
| **အနက်** | Feature ရှင်းပြချက်တွေ | နောက်ကွယ်မှာ ဘယ်လိုအလုပ်လုပ်လဲ |
| **နမူနာ** | အခြေခံ snippet တွေ | ချက်ချင်းသုံးလို့ရတဲ့ production-ready template တွေ |
| **ဖွဲ့စည်းပုံ** | Feature အလိုက် စီထားတယ် | တဖြည်းဖြည်း မြင့်တက်သွားတဲ့ learning path (အစပြုကနေ အဆင့်မြင့်အထိ) |
| **စတင်လေ့လာခြင်း** | ကိုယ့်ဘာသာ ရှာဖွေရတယ် | အချိန်ခန့်မှန်းချက်ပါတဲ့ လမ်းညွှန် roadmap |
| **ကိုယ့်ကိုယ်ကို အကဲဖြတ်ခြင်း** | မရှိပါ | ကိုယ့်အားနည်းချက်ကို ရှာပြီး ကိုယ်ပိုင် path ဆောက်ပေးမယ့် interactive quiz တွေ |

<a id="what-you-get"></a>

### ရရှိမယ့်အရာတွေ:

- **Tutorial module 10 ခု**: Slash command ကနေ custom agent team အထိ Claude Code feature တိုင်းကို လွှမ်းခြုံထားပါတယ်
- **Copy-paste config တွေ**: Slash command၊ CLAUDE.md template၊ hook script၊ MCP config၊ subagent definition နဲ့ plugin bundle အပြည့်အစုံ
- **Mermaid diagram တွေ**: Feature တစ်ခုချင်းစီ အတွင်းမှာ ဘယ်လိုအလုပ်လုပ်လဲ ပြထားလို့ *ဘယ်လို* ဆိုတာတင်မကဘဲ *ဘာကြောင့်* ဆိုတာပါ နားလည်စေပါတယ်
- **လမ်းညွှန် learning path**: အစပြုကနေ power user အထိ 11-13 နာရီအတွင်း ခေါ်သွားပေးပါတယ်
- **Built-in self-assessment**: ကိုယ့်အားနည်းချက်တွေကို သိဖို့ Claude Code ထဲမှာ `/self-assessment` ဒါမှမဟုတ် `/lesson-quiz hooks` ကို တိုက်ရိုက် run ပါ

**[Learning Path ကို စပါ  ->](../LEARNING-ROADMAP.md)**

---

<a id="how-it-works"></a>

## ဘယ်လို အလုပ်လုပ်လဲ

<a id="1-find-your-level"></a>

### 1. ကိုယ့်အဆင့်ကို ရှာပါ

[Self-assessment quiz](../LEARNING-ROADMAP.md#-find-your-level) ကို ဖြေပါ၊ ဒါမှမဟုတ် Claude Code ထဲမှာ `/self-assessment` ကို run ပါ။ ကိုယ်သိပြီးသားအပေါ် မူတည်ပြီး ကိုယ်ပိုင် roadmap တစ်ခု ရပါမယ်။

<a id="2-follow-the-guided-path"></a>

### 2. လမ်းညွှန် path အတိုင်း လိုက်ပါ

Module 10 ခုကို အစဉ်လိုက် လေ့လာပါ။ Module တစ်ခုချင်းစီက အရင် module ပေါ်မှာ အခြေခံပါတယ်။ လေ့လာရင်းနဲ့ template တွေကို ကိုယ့် project ထဲ တိုက်ရိုက် ကူးထည့်ပါ။

<a id="3-combine-features-into-workflows"></a>

### 3. Feature တွေကို workflow အဖြစ် ပေါင်းစပ်ပါ

တကယ့်စွမ်းအားက feature တွေကို ပေါင်းသုံးတဲ့နေရာမှာ ရှိပါတယ်။ Slash command + memory + subagent + hook တွေကို ချိတ်ဆက်ပြီး code review၊ deployment နဲ့ documentation ထုတ်တာတွေကို ကိုင်တွယ်ပေးမယ့် automated pipeline တွေ ဆောက်နည်းကို လေ့လာပါ။

<a id="4-test-your-understanding"></a>

### 4. ကိုယ့်နားလည်မှုကို စစ်ဆေးပါ

Module တစ်ခုပြီးတိုင်း `/lesson-quiz [topic]` ကို run ပါ။ Quiz က ကိုယ်လွတ်သွားတာတွေကို တိတိကျကျ ပြပေးလို့ အားနည်းချက်တွေကို မြန်မြန် ဖြည့်နိုင်ပါတယ်။

**[15 မိနစ်အတွင်း စတင်ပါ](#get-started-in-15-minutes)**

---

<a id="trusted-by-developers"></a>

## Developer တွေ ယုံကြည်အားထားကြပါတယ်

- Claude Code ကို နေ့စဉ်သုံးတဲ့ developer တွေဆီက **GitHub star တွေ**
- ဒီ guide ကို ကိုယ့် workflow နဲ့ ကိုက်အောင် ပြင်သုံးနေတဲ့ team တွေဆီက **Fork တွေ**
- **အမြဲ update လုပ်နေပါတယ်**: Claude Code release တိုင်းနဲ့ sync လုပ်ထားပါတယ် (နောက်ဆုံး: v2.1.325၊ November 2026)
- **Community က မောင်းနှင်ပါတယ်**: ကိုယ့်လက်တွေ့ configuration တွေကို မျှဝေတဲ့ developer တွေဆီက ပါဝင်ကူညီမှုတွေ

[![Star History Chart](https://api.star-history.com/svg?repos=luongnv89/claude-howto&type=Date)](https://star-history.com/#luongnv89/claude-howto&Date)

---

<a id="not-sure-where-to-start"></a>

## ဘယ်ကစရမလဲ မသေချာဘူးလား

Self-assessment ကို ဖြေပါ၊ ဒါမှမဟုတ် ကိုယ့်အဆင့်ကို ရွေးပါ:

| အဆင့် | ကိုယ်လုပ်နိုင်တာ... | ဒီကစပါ | အချိန် |
|-------|-----------|------------|------|
| **အစပြု** | Claude Code ကို ဖွင့်ပြီး chat လုပ်တတ်တယ် | [Slash Commands](01-slash-commands/) | ~2.5 နာရီ |
| **အလယ်အလတ်** | CLAUDE.md နဲ့ custom command တွေ သုံးတတ်တယ် | [Skills](03-skills/) | ~3.5 နာရီ |
| **အဆင့်မြင့်** | MCP server နဲ့ hook တွေကို configure လုပ်တတ်တယ် | [Advanced Features](09-advanced-features/) | ~5 နာရီ |

**Module 10 ခုလုံး ပါဝင်တဲ့ learning path အပြည့်အစုံ:**

| အစဉ် | Module | အဆင့် | အချိန် |
|-------|--------|-------|------|
| 1 | [Slash Commands](01-slash-commands/) | အစပြု | 30 မိနစ် |
| 2 | [Memory](02-memory/) | အစပြု+ | 45 မိနစ် |
| 3 | [Checkpoints](08-checkpoints/) | အလယ်အလတ် | 45 မိနစ် |
| 4 | [CLI Basics](10-cli/) | အစပြု+ | 30 မိနစ် |
| 5 | [Skills](03-skills/) | အလယ်အလတ် | 1 နာရီ |
| 6 | [Hooks](06-hooks/) | အလယ်အလတ် | 1 နာရီ |
| 7 | [MCP](05-mcp/) | အလယ်အလတ်+ | 1 နာရီ |
| 8 | [Subagents](04-subagents/) | အလယ်အလတ်+ | 1.5 နာရီ |
| 9 | [Advanced Features](09-advanced-features/) | အဆင့်မြင့် | 2-3 နာရီ |
| 10 | [Plugins](07-plugins/) | အဆင့်မြင့် | 2 နာရီ |

**[Learning Roadmap အပြည့်အစုံ ->](../LEARNING-ROADMAP.md)**

---

<a id="get-started-in-15-minutes"></a>

## 15 မိနစ်အတွင်း စတင်ပါ

> **Install လုပ်ခြင်းဆိုင်ရာ မှတ်ချက်**: v2.1.113 ကစပြီး Claude Code ကို platform တစ်ခုချင်းအတွက် native binary (macOS/Linux/Windows) အဖြစ် ထုတ်ပေးပါတယ်။ အကြံပြုထားတဲ့ install နည်းက native installer (`curl -fsSL https://claude.ai/install.sh | bash`) ဖြစ်ပါတယ်။ တရားဝင် README မှာ npm နဲ့ install လုပ်တာကို deprecated လုပ်ထားလို့ native installer၊ Homebrew (`brew install --cask claude-code`) ဒါမှမဟုတ် WinGet (`winget install Anthropic.ClaudeCode`) ကို ဦးစားပေးသုံးပါ။ သိထားဖို့အနေနဲ့ `npm install -g @anthropic-ai/claude-code` က install လုပ်တဲ့အချိန်မှာ platform အလိုက် optional dependency ကနေတစ်ဆင့် တူညီတဲ့ native binary ကိုပဲ ဆွဲယူပါတယ်။ Claude Code ရဲ့ postinstall အဆင့်ကို default အနေနဲ့ ကျော်သွားတဲ့ npm 12 မှာတော့ အဲဒီ install က `Error: claude native binary not installed.` နဲ့ ပြီးသွားပါတယ်။ Native installer ကို ပြောင်းသုံးပါ၊ ဒါမှမဟုတ် [npm 12 install ကို ပြင်နည်း](https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install) အတိုင်း လုပ်ပါ။ v2.1.116 ကစပြီး download တွေက `https://downloads.claude.ai/claude-code-releases` ကနေ လာပါတယ်။ Corporate proxy တွေမှာ ဒီ host ကို allowlist ထဲ မဖြစ်မနေ ထည့်ရပါမယ်။

```bash
# 1. Guide ကို clone လုပ်ပါ
git clone https://github.com/luongnv89/claude-howto.git
cd claude-howto

# 2. ပထမဆုံး slash command ကို ကူးထည့်ပါ
mkdir -p /path/to/your-project/.claude/commands
cp 01-slash-commands/optimize.md /path/to/your-project/.claude/commands/

# 3. စမ်းကြည့်ပါ။ Claude Code ထဲမှာ ဒီလို ရိုက်ပါ:
# /optimize

# 4. ထပ်လေ့လာချင်ပြီလား။ Project memory ကို set up လုပ်ပါ:
cp 02-memory/project-CLAUDE.md /path/to/your-project/CLAUDE.md

# 5. Skill တစ်ခု install လုပ်ပါ:
cp -r 03-skills/code-review-specialist ~/.claude/skills/
```

Setup အပြည့်အစုံ လိုချင်လား။ ဒါက **1 နာရီ essential setup** ပါ:

```bash
# Slash command တွေ (15 မိနစ်)
cp 01-slash-commands/*.md .claude/commands/

# Project memory (15 မိနစ်)
cp 02-memory/project-CLAUDE.md ./CLAUDE.md

# Skill တစ်ခု install လုပ်ပါ (15 မိနစ်)
cp -r 03-skills/code-review-specialist ~/.claude/skills/

# Weekend ပန်းတိုင်: hook၊ subagent၊ MCP နဲ့ plugin တွေ ထပ်ထည့်ပါ
# လမ်းညွှန်ထားတဲ့ setup အတွက် learning path အတိုင်း လိုက်ပါ
```

**[Installation Reference အပြည့်အစုံကို ကြည့်ပါ](#get-started-in-15-minutes)**

---

<a id="what-can-you-build-with-this"></a>

## ဒါနဲ့ ဘာတွေ တည်ဆောက်နိုင်လဲ

| Use Case | ပေါင်းသုံးရမယ့် Feature တွေ |
|----------|------------------------|
| **Automated Code Review** | Slash Commands + Subagents + Memory + MCP |
| **Team Onboarding** | Memory + Slash Commands + Plugins |
| **CI/CD Automation** | CLI Reference + Hooks + Background Tasks |
| **Documentation Generation** | Skills + Subagents + Plugins |
| **Security Audits** | Subagents + Skills + Hooks (read-only mode) |
| **DevOps Pipelines** | Plugins + MCP + Hooks + Background Tasks |
| **Complex Refactoring** | Checkpoints + Planning Mode + Hooks |

---

## FAQ

**ဒါက အခမဲ့လား။**
ဟုတ်ပါတယ်။ MIT license နဲ့ ထာဝရ အခမဲ့ပါ။ ကိုယ်ပိုင် project၊ အလုပ်ထဲ၊ team ထဲမှာ သုံးနိုင်ပါတယ်။ License notice ထည့်ပေးဖို့ကလွဲရင် ဘာကန့်သတ်ချက်မှ မရှိပါဘူး။

**ဒါကို update လုပ်နေဆဲလား။**
အမြဲ update လုပ်နေပါတယ်။ Guide ကို Claude Code release တိုင်းနဲ့ sync လုပ်ထားပါတယ်။ လက်ရှိ version: v2.1.325 (November 2026)၊ Claude Code 2.1+ နဲ့ အဆင်ပြေပါတယ်။

**တရားဝင် docs နဲ့ ဘာကွာလဲ။**
တရားဝင် docs က feature reference ဖြစ်ပါတယ်။ ဒီ guide ကတော့ diagram တွေ၊ production-ready template တွေနဲ့ တဖြည်းဖြည်း မြင့်တက်သွားတဲ့ learning path ပါတဲ့ tutorial ဖြစ်ပါတယ်။ နှစ်ခုက တစ်ခုနဲ့တစ်ခု ဖြည့်စွက်ပေးပါတယ်။ လေ့လာဖို့ ဒီကစပြီး အသေးစိတ် လိုတဲ့အခါ docs ကို ကြည့်ပါ။

**အားလုံးကို ပြီးအောင် လေ့လာဖို့ ဘယ်လောက်ကြာလဲ။**
Path အပြည့်အစုံအတွက် 11-13 နာရီ ကြာပါတယ်။ ဒါပေမဲ့ 15 မိနစ်အတွင်းမှာတင် အကျိုးကျေးဇူး ချက်ချင်းရပါမယ်။ Slash command template တစ်ခုကို ကူးပြီး စမ်းကြည့်ရုံပါပဲ။

**ဒါကို Claude Sonnet / Haiku / Opus နဲ့ သုံးလို့ရလား။**
ရပါတယ်။ Template အားလုံးက Claude Fable 5.2၊ Claude Fable 5.1၊ Claude Fable 5၊ Claude Opus 5.5၊ Claude Opus 5၊ Claude Sonnet 5.5၊ Claude Sonnet 5၊ Claude Sonnet 4.6၊ Claude Opus 4.8၊ Claude Haiku 5.5 နဲ့ Claude Haiku 4.5 တို့မှာ အလုပ်လုပ်ပါတယ်။

**ပါဝင်ကူညီလို့ ရလား။**
ရတာပေါ့။ လမ်းညွှန်ချက်တွေအတွက် [CONTRIBUTING.md](../CONTRIBUTING.md) ကို ကြည့်ပါ။ နမူနာအသစ်၊ bug fix၊ documentation ပိုကောင်းအောင် ပြင်တာနဲ့ community template တွေကို ကြိုဆိုပါတယ်။

**ဒါကို offline ဖတ်လို့ရလား။**
ရပါတယ်။ Content အားလုံးနဲ့ render လုပ်ထားတဲ့ diagram တွေပါတဲ့ EPUB ebook ထုတ်ဖို့ `uv run scripts/build_epub.py` ကို run ပါ။

---

<a id="start-mastering-claude-code-today"></a>

## Claude Code ကို ဒီနေ့ပဲ စပြီး ကျွမ်းကျင်အောင် လေ့လာပါ

Claude Code ကို install လုပ်ပြီးသားပါ။ ကိုယ်နဲ့ productivity 10 ဆ ကြားမှာ ခြားနေတာ တစ်ခုတည်းက ဘယ်လိုသုံးရမလဲ သိဖို့ပါပဲ။ ဒီ guide က အဲဒီကို ရောက်ဖို့ စနစ်တကျ path၊ ပုံနဲ့ရှင်းပြချက်တွေနဲ့ copy-paste template တွေကို ပေးပါတယ်။

MIT license ပါ။ ထာဝရ အခမဲ့ပါ။ Clone လုပ်ပါ၊ fork လုပ်ပါ၊ ကိုယ်ပိုင်ဖြစ်အောင် ပြင်ပါ။

**[Learning Path ကို စပါ ->](../LEARNING-ROADMAP.md)** | **[Feature Catalog ကို ကြည့်ပါ](../CATALOG.md)** | **[15 မိနစ်အတွင်း စတင်ပါ](#get-started-in-15-minutes)**

---

<details>
<summary>အမြန်သွားရန် — Feature အားလုံး</summary>

| Feature | ရှင်းပြချက် | Folder |
|---------|-------------|--------|
| **Feature Catalog** | Installation command တွေပါတဲ့ reference အပြည့်အစုံ | [CATALOG.md](../CATALOG.md) |
| **Slash Commands** | User ကိုယ်တိုင် ခေါ်သုံးတဲ့ shortcut တွေ | [01-slash-commands/](01-slash-commands/) |
| **Memory** | Session တွေကြား ဆက်ရှိနေတဲ့ context | [02-memory/](02-memory/) |
| **Skills** | ပြန်သုံးလို့ရတဲ့ capability တွေ | [03-skills/](03-skills/) |
| **Subagents** | အထူးပြု AI assistant တွေ | [04-subagents/](04-subagents/) |
| **MCP Protocol** | ပြင်ပ tool တွေကို သုံးခွင့် | [05-mcp/](05-mcp/) |
| **Hooks** | Event အပေါ်မူတည်တဲ့ automation | [06-hooks/](06-hooks/) |
| **Plugins** | စုစည်းထားတဲ့ feature တွေ | [07-plugins/](07-plugins/) |
| **Checkpoints** | Session snapshot နဲ့ rewind | [08-checkpoints/](08-checkpoints/) |
| **Advanced Features** | Planning၊ thinking၊ background task တွေ | [09-advanced-features/](09-advanced-features/) |
| **CLI Reference** | Command၊ flag နဲ့ option တွေ | [10-cli/](10-cli/) |
| **Blog Posts** | လက်တွေ့အသုံးပြုပုံ နမူနာတွေ | [Blog Posts](https://medium.com/@luongnv89) |

</details>

<details>
<summary>Feature နှိုင်းယှဉ်ချက်</summary>

| Feature | ခေါ်သုံးပုံ | ဘယ်လောက်ကြာကြာ ရှိနေလဲ | အသင့်တော်ဆုံး |
|---------|-----------|------------|----------|
| **Slash Commands** | Manual (`/cmd`) | Session အတွင်းပဲ | အမြန် shortcut တွေ |
| **Memory** | အလိုအလျောက် load လုပ်တယ် | Session တွေကြား | ရေရှည် လေ့လာမှတ်သားခြင်း |
| **Skills** | အလိုအလျောက် invoke လုပ်တယ် | Filesystem | Automated workflow တွေ |
| **Subagents** | အလိုအလျောက် အလုပ်လွှဲတယ် | သီးခြား context | Task ခွဲဝေခြင်း |
| **MCP Protocol** | အလိုအလျောက် query လုပ်တယ် | Real-time | Live data ကို သုံးခြင်း |
| **Hooks** | Event က trigger လုပ်တယ် | Configure လုပ်ထားသလောက် | Automation နဲ့ validation |
| **Plugins** | Command တစ်ခုတည်း | Feature အားလုံး | ပြည့်စုံတဲ့ solution တွေ |
| **Checkpoints** | Manual/Auto | Session အလိုက် | ဘေးကင်းကင်း စမ်းသပ်ခြင်း |
| **Planning Mode** | Manual/Auto | Plan အဆင့် | ရှုပ်ထွေးတဲ့ implementation တွေ |
| **Background Tasks** | Manual | Task ကြာသလောက် | အချိန်ကြာတဲ့ operation တွေ |
| **CLI Reference** | Terminal command တွေ | Session/Script | Automation နဲ့ scripting |

</details>

<details>
<summary>Installation အမြန် Reference</summary>

```bash
# Slash Commands
cp 01-slash-commands/*.md .claude/commands/

# Memory
cp 02-memory/project-CLAUDE.md ./CLAUDE.md

# Skills
cp -r 03-skills/code-review-specialist ~/.claude/skills/

# Subagents
cp 04-subagents/*.md .claude/agents/

# MCP
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"

# Hooks
mkdir -p ~/.claude/hooks
cp 06-hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh

# Plugins (repo root ကနေ local plugin တစ်ခုကို load လုပ်ပါ)
claude --plugin-dir ./07-plugins/pr-review

# Checkpoints (အလိုအလျောက် ဖွင့်ထားပြီးသား၊ settings ထဲမှာ configure လုပ်ပါ)
# 08-checkpoints/README.md ကို ကြည့်ပါ

# Advanced Features (settings ထဲမှာ configure လုပ်ပါ)
# 09-advanced-features/config-examples.json ကို ကြည့်ပါ

# CLI Reference (install လုပ်စရာ မလိုပါ)
# အသုံးပြုပုံ နမူနာတွေအတွက် 10-cli/README.md ကို ကြည့်ပါ
```

</details>

<details>
<summary>01. Slash Commands</summary>

**တည်နေရာ**: [01-slash-commands/](01-slash-commands/)

**ဘာလဲ**: Markdown ဖိုင်အဖြစ် သိမ်းထားတဲ့၊ user ကိုယ်တိုင် ခေါ်သုံးတဲ့ shortcut တွေ

**နမူနာ**:
- `optimize.md` - Code optimization ခွဲခြမ်းစိတ်ဖြာခြင်း
- `pr.md` - Pull request ပြင်ဆင်ခြင်း
- `generate-api-docs.md` - API documentation ထုတ်ပေးတဲ့ tool

**Installation**:
```bash
cp 01-slash-commands/*.md /path/to/project/.claude/commands/
```

**အသုံးပြုပုံ**:
```
/optimize
/pr
/generate-api-docs
```

**ထပ်လေ့လာရန်**: [Discovering Claude Code Slash Commands](https://medium.com/@luongnv89/discovering-claude-code-slash-commands-cdc17f0dfb29)

</details>

<details>
<summary>02. Memory</summary>

**တည်နေရာ**: [02-memory/](02-memory/)

**ဘာလဲ**: Session တွေကြား ဆက်ရှိနေတဲ့ context

**နမူနာ**:
- `project-CLAUDE.md` - Team တစ်ခုလုံးသုံးတဲ့ project standard တွေ
- `directory-api-CLAUDE.md` - Directory တစ်ခုအတွက်ပဲ သုံးတဲ့ rule တွေ
- `personal-CLAUDE.md` - ကိုယ်ပိုင် preference တွေ

**Installation**:
```bash
# Project memory
cp 02-memory/project-CLAUDE.md /path/to/project/CLAUDE.md

# Directory memory
cp 02-memory/directory-api-CLAUDE.md /path/to/project/src/api/CLAUDE.md

# Personal memory
cp 02-memory/personal-CLAUDE.md ~/.claude/CLAUDE.md
```

**အသုံးပြုပုံ**: Claude က အလိုအလျောက် load လုပ်ပါတယ်

</details>

<details>
<summary>03. Skills</summary>

**တည်နေရာ**: [03-skills/](03-skills/)

**ဘာလဲ**: Instruction နဲ့ script တွေပါတဲ့၊ ပြန်သုံးလို့ရပြီး အလိုအလျောက် invoke ဖြစ်တဲ့ capability တွေ

**နမူနာ**:
- `code-review-specialist/` - Script တွေပါတဲ့ code review အပြည့်အစုံ
- `brand-voice/` - Brand voice တသမတ်တည်း ရှိမရှိ စစ်ပေးတဲ့ tool
- `doc-generator/` - API documentation ထုတ်ပေးတဲ့ tool

**Installation**:
```bash
# Personal skill တွေ
cp -r 03-skills/code-review-specialist ~/.claude/skills/

# Project skill တွေ
cp -r 03-skills/code-review-specialist /path/to/project/.claude/skills/
```

**အသုံးပြုပုံ**: သက်ဆိုင်တဲ့အခါ အလိုအလျောက် invoke ဖြစ်ပါတယ်

</details>

<details>
<summary>04. Subagents</summary>

**တည်နေရာ**: [04-subagents/](04-subagents/)

**ဘာလဲ**: သီးခြား context နဲ့ custom prompt တွေပါတဲ့ အထူးပြု AI assistant တွေ

**နမူနာ**:
- `code-reviewer.md` - Code quality ကို အပြည့်အစုံ ခွဲခြမ်းစိတ်ဖြာခြင်း
- `test-engineer.md` - Test strategy နဲ့ coverage
- `documentation-writer.md` - Technical documentation
- `secure-reviewer.md` - Security ကို အဓိကထားတဲ့ review (read-only)
- `implementation-agent.md` - Feature တစ်ခုလုံးကို implement လုပ်ခြင်း

**Installation**:
```bash
cp 04-subagents/*.md /path/to/project/.claude/agents/
```

**အသုံးပြုပုံ**: Main agent က အလိုအလျောက် အလုပ်လွှဲပေးပါတယ်

</details>

<details>
<summary>05. MCP Protocol</summary>

**တည်နေရာ**: [05-mcp/](05-mcp/)

**ဘာလဲ**: ပြင်ပ tool နဲ့ API တွေကို သုံးဖို့ Model Context Protocol

**နမူနာ**:
- `github-mcp.json` - GitHub integration
- `database-mcp.json` - Database query တွေ (`DATABASE_URL` ကို SELECT ပဲ လုပ်ခွင့်ရှိတဲ့ user ဆီ ညွှန်းပါ။ [read-only setup](05-mcp/README.md#example-2-database-mcp-setup) ကို ကြည့်ပါ)
- `filesystem-mcp.json` - File operation တွေ
- `multi-mcp.json` - MCP server အများအပြား

**Installation**:
```bash
# Environment variable တွေကို set လုပ်ပါ
export DATABASE_URL="postgresql://..."

# CLI ကနေ MCP server ထည့်ပါ
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"

# ဒါမှမဟုတ် project ရဲ့ .mcp.json ထဲ ကိုယ်တိုင်ထည့်ပါ (နမူနာတွေအတွက် 05-mcp/ ကို ကြည့်ပါ)
```

**အသုံးပြုပုံ**: Configure လုပ်ပြီးတာနဲ့ MCP tool တွေကို Claude က အလိုအလျောက် သုံးနိုင်ပါတယ်

</details>

<details>
<summary>06. Hooks</summary>

**တည်နေရာ**: [06-hooks/](06-hooks/)

**ဘာလဲ**: Claude Code event တွေ ဖြစ်လာတဲ့အခါ အလိုအလျောက် run တဲ့ event-driven shell command တွေ

**နမူနာ**:
- `format-code.sh` - ရေးပြီးတာနဲ့ code ကို အလိုအလျောက် format လုပ်ခြင်း
- `pre-commit.sh` - Commit မလုပ်ခင် test တွေ run ခြင်း
- `security-scan.sh` - Security ပြဿနာတွေကို scan လုပ်ခြင်း
- `log-bash.sh` - Bash command အားလုံးကို log မှတ်ခြင်း
- `validate-prompt.sh` - User prompt တွေကို validate လုပ်ခြင်း
- `notify-team.sh` - Event တွေဖြစ်တဲ့အခါ notification ပို့ခြင်း

**Installation**:
```bash
mkdir -p ~/.claude/hooks
cp 06-hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh
```

Hook တွေကို `~/.claude/settings.json` ထဲမှာ configure လုပ်ပါ:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          { "type": "command", "command": "~/.claude/hooks/format-code.sh" },
          { "type": "command", "command": "~/.claude/hooks/security-scan.sh" }
        ]
      }
    ]
  }
}
```

**အသုံးပြုပုံ**: Event တွေ ဖြစ်တဲ့အခါ hook တွေ အလိုအလျောက် run ပါတယ်

**Hook Types** (5): `command`၊ `http`၊ `prompt`၊ `mcp_tool`၊ `agent`။ Hook က ဘယ်လို run လဲ ဆိုတာပါ။

**Hook Events** (33 ခု၊ အမျိုးအစား 4 ခု): Hook က ဘယ်အချိန် run လဲ ဆိုတာပါ။
- **Tool Hooks**: `PreToolUse`၊ `PostToolUse`၊ `PostToolUseFailure`၊ `PostToolBatch`၊ `PermissionRequest`၊ `PermissionDenied`
- **Session Hooks**: `SessionStart`၊ `Setup`၊ `SessionEnd`၊ `Stop`၊ `StopFailure`၊ `SubagentStart`၊ `SubagentStop`
- **Task Hooks**: `UserPromptSubmit`၊ `UserPromptExpansion`၊ `MessageDisplay`၊ `TaskCompleted`၊ `TaskCreated`၊ `TeammateIdle`။ `TaskCompleted` နဲ့ `TaskCreated` က todo tool တွေ ဖွင့်ထားမှပဲ fire ဖြစ်ပါတယ်။ Todo tool တွေကို Claude 3.x model တွေ၊ Opus 4 ကနေ 4.7 အထိ၊ Sonnet 4 ကနေ 4.6 အထိနဲ့ Haiku 4.5 မှာပဲ default အနေနဲ့ ရနိုင်ပါတယ် (`CLAUDE_CODE_ENABLE_TODO_TOOLS=1` နဲ့ ပြန်ဖွင့်နိုင်ပါတယ်)
- **Lifecycle Hooks**: `ConfigChange`၊ `CwdChanged`၊ `DirectoryAdded`၊ `FileChanged`၊ `PreCompact`၊ `PostCompact`၊ `PreModelSwitch`၊ `PostModelSwitch`၊ `WorktreeCreate`၊ `WorktreeRemove`၊ `Notification`၊ `InstructionsLoaded`၊ `Elicitation`၊ `ElicitationResult`

</details>

<details>
<summary>07. Plugins</summary>

**တည်နေရာ**: [07-plugins/](07-plugins/)

**ဘာလဲ**: Command၊ agent၊ MCP နဲ့ hook တွေကို စုစည်းထားတဲ့ bundle တွေ

**နမူနာ**:
- `pr-review/` - PR review workflow အပြည့်အစုံ
- `devops-automation/` - Deployment နဲ့ monitoring
- `documentation/` - Documentation ထုတ်ခြင်း

**Installation**:
```bash
# Repo root ကနေ run ပါ (ဒီ repo မှာ marketplace မပါလို့ /plugin install က မသက်ဆိုင်ပါ)
claude --plugin-dir ./07-plugins/pr-review
claude --plugin-dir ./07-plugins/devops-automation
claude --plugin-dir ./07-plugins/documentation
```

**အသုံးပြုပုံ**: Bundle ထဲပါတဲ့ slash command နဲ့ feature တွေကို သုံးပါ

</details>

<details>
<summary>08. Checkpoint နဲ့ Rewind</summary>

**တည်နေရာ**: [08-checkpoints/](08-checkpoints/)

**ဘာလဲ**: Conversation state ကို သိမ်းပြီး မတူတဲ့နည်းလမ်းတွေ စမ်းဖို့ အရင်အမှတ်တွေဆီ rewind ပြန်လုပ်ခြင်း

**အဓိက သဘောတရားတွေ**:
- **Checkpoint**: Conversation state ရဲ့ snapshot
- **Rewind**: အရင် checkpoint ဆီ ပြန်သွားခြင်း
- **Branch Point**: Checkpoint တစ်ခုတည်းကနေ နည်းလမ်းအမျိုးမျိုးကို စမ်းကြည့်ခြင်း

**အသုံးပြုပုံ**:
```
# User prompt တိုင်းမှာ checkpoint တွေ အလိုအလျောက် ဖန်တီးပါတယ်
# Rewind လုပ်ဖို့ Esc ကို နှစ်ခါနှိပ်ပါ၊ ဒါမှမဟုတ် ဒါကို သုံးပါ:
/rewind

# ပြီးရင် option ခြောက်ခုထဲက ရွေးပါ:
# 1. Restore code and conversation
# 2. Restore conversation
# 3. Restore code
# 4. Summarize from here
# 5. Summarize up to here
# 6. Never mind
```

**Use Case တွေ**:
- မတူတဲ့ implementation နည်းလမ်းတွေကို စမ်းကြည့်ခြင်း
- အမှားတွေကနေ ပြန်ပြင်ခြင်း
- ဘေးကင်းကင်း စမ်းသပ်ခြင်း
- အခြား solution တွေကို နှိုင်းယှဉ်ခြင်း
- မတူတဲ့ design တွေကို A/B testing လုပ်ခြင်း

</details>

<details>
<summary>09. Advanced Features</summary>

**တည်နေရာ**: [09-advanced-features/](09-advanced-features/)

**ဘာလဲ**: ရှုပ်ထွေးတဲ့ workflow နဲ့ automation တွေအတွက် အဆင့်မြင့် capability တွေ

**ပါဝင်တာတွေ**:
- **Planning Mode**: Code မရေးခင် အသေးစိတ် implementation plan တွေ ဖန်တီးပါ
- **Extended Thinking**: ရှုပ်ထွေးတဲ့ ပြဿနာတွေအတွက် နက်နက်နဲနဲ စဉ်းစားခြင်း (`Alt+T` / `Option+T` နဲ့ အဖွင့်အပိတ်လုပ်ပါ)
- **Background Tasks**: အချိန်ကြာတဲ့ operation တွေကို ပိတ်မဆို့ဘဲ run ပါ
- **Permission Modes**: `manual` (config value `default`)၊ `acceptEdits`၊ `plan`၊ `auto`၊ `dontAsk`၊ `bypassPermissions`
- **Headless Mode**: Claude Code ကို CI/CD ထဲမှာ run ပါ: `claude -p "Run tests and generate report" --permission-mode auto`
- **Session Management**: `/resume`၊ `/rename`၊ `/fork`၊ `/branch`၊ `claude -c`၊ `claude -r`
- **Configuration**: `~/.claude/settings.json` ထဲမှာ behavior ကို စိတ်ကြိုက်ပြင်ပါ

Configuration အပြည့်အစုံအတွက် [config-examples.json](../09-advanced-features/config-examples.json) ကို ကြည့်ပါ။

</details>

<details>
<summary>10. CLI Reference</summary>

**တည်နေရာ**: [10-cli/](10-cli/)

**ဘာလဲ**: Claude Code အတွက် command-line interface reference အပြည့်အစုံ

**အမြန် နမူနာ**:
```bash
# Interactive mode
claude "explain this project"

# Print mode (non-interactive)
claude -p "review this code"

# File content ကို process လုပ်ပါ
cat error.log | claude -p "explain this error"

# Script တွေအတွက် JSON output
claude -p --output-format json "list functions"

# Session ကို resume လုပ်ပါ
claude -r "feature-auth" "continue implementation"
```

**Use Case တွေ**: CI/CD pipeline integration၊ script automation၊ batch processing၊ multi-session workflow တွေ၊ custom agent configuration တွေ

</details>

<details>
<summary>Workflow နမူနာတွေ</summary>

<a id="complete-code-review-workflow"></a>

### Code Review Workflow အပြည့်အစုံ

```markdown
# Uses: Slash Commands + Subagents + Memory + MCP

User: /review-pr

Claude:
1. Loads project memory (coding standards)
2. Fetches PR via GitHub MCP
3. Delegates to code-reviewer subagent
4. Delegates to test-engineer subagent
5. Synthesizes findings
6. Provides comprehensive review
```

<a id="automated-documentation"></a>

### Documentation ကို အလိုအလျောက် ထုတ်ခြင်း

```markdown
# Uses: Skills + Subagents + Memory

User: "Generate API documentation for the auth module"

Claude:
1. Loads project memory (doc standards)
2. Detects doc generation request
3. Auto-invokes doc-generator skill
4. Delegates to api-documenter subagent
5. Creates comprehensive docs with examples
```

<a id="devops-deployment"></a>

### DevOps Deployment

```markdown
# Uses: Plugins + Subagents + Hooks

User: /devops-automation:deploy production

Claude:
1. Runs pre-deploy hook (validates environment)
2. Delegates to deployment-specialist subagent
3. Runs the deploy script (kubectl)
4. Monitors progress
5. Runs post-deploy hook (health checks)
6. Reports status
```

</details>

<details>
<summary>Directory ဖွဲ့စည်းပုံ</summary>

```
├── 01-slash-commands/
│   ├── optimize.md
│   ├── pr.md
│   ├── generate-api-docs.md
│   └── README.md
├── 02-memory/
│   ├── project-CLAUDE.md
│   ├── directory-api-CLAUDE.md
│   ├── personal-CLAUDE.md
│   └── README.md
├── 03-skills/
│   ├── code-review-specialist/
│   │   ├── SKILL.md
│   │   ├── scripts/
│   │   └── templates/
│   ├── brand-voice/
│   │   ├── SKILL.md
│   │   └── templates/
│   ├── doc-generator/
│   │   ├── SKILL.md
│   │   └── generate-docs.py
│   └── README.md
├── 04-subagents/
│   ├── code-reviewer.md
│   ├── test-engineer.md
│   ├── documentation-writer.md
│   ├── secure-reviewer.md
│   ├── implementation-agent.md
│   └── README.md
├── 05-mcp/
│   ├── github-mcp.json
│   ├── database-mcp.json
│   ├── filesystem-mcp.json
│   ├── multi-mcp.json
│   └── README.md
├── 06-hooks/
│   ├── format-code.sh
│   ├── pre-commit.sh
│   ├── security-scan.sh
│   ├── log-bash.sh
│   ├── validate-prompt.sh
│   ├── notify-team.sh
│   └── README.md
├── 07-plugins/
│   ├── pr-review/
│   ├── devops-automation/
│   ├── documentation/
│   └── README.md
├── 08-checkpoints/
│   ├── checkpoint-examples.md
│   └── README.md
├── 09-advanced-features/
│   ├── config-examples.json
│   ├── planning-mode-examples.md
│   └── README.md
├── 10-cli/
│   └── README.md
└── README.md (this file)
```

</details>

<details>
<summary>Best Practice တွေ</summary>

<a id="dos"></a>

### လုပ်သင့်တာတွေ
- Slash command တွေနဲ့ ရိုးရိုးရှင်းရှင်း စပါ
- Feature တွေကို တဖြည်းဖြည်း ထပ်ထည့်ပါ
- Team standard တွေအတွက် memory ကို သုံးပါ
- Configuration တွေကို local မှာ အရင် test လုပ်ပါ
- Custom implementation တွေကို document လုပ်ထားပါ
- Project configuration တွေကို version control ထဲ ထည့်ပါ
- Plugin တွေကို team နဲ့ မျှဝေပါ

<a id="donts"></a>

### မလုပ်သင့်တာတွေ
- ထပ်နေတဲ့ feature တွေ မဖန်တီးပါနဲ့
- Credential တွေကို hardcode မလုပ်ပါနဲ့
- Documentation ကို မကျော်ပါနဲ့
- ရိုးရှင်းတဲ့ task တွေကို ရှုပ်ထွေးအောင် မလုပ်ပါနဲ့
- Security best practice တွေကို လျစ်လျူမရှုပါနဲ့
- အရေးကြီးတဲ့ data တွေကို commit မလုပ်ပါနဲ့

</details>

<details>
<summary>Troubleshooting</summary>

<a id="feature-not-loading"></a>

### Feature က load မဖြစ်ဘူး
1. File တည်နေရာနဲ့ နာမည်ပေးပုံကို စစ်ပါ
2. YAML frontmatter syntax ကို စစ်ပါ
3. File permission တွေကို စစ်ပါ
4. Claude Code version နဲ့ ကိုက်ညီမှုကို ပြန်ကြည့်ပါ

<a id="mcp-connection-failed"></a>

### MCP ချိတ်ဆက်မှု မအောင်မြင်ဘူး
1. Environment variable တွေကို စစ်ပါ
2. MCP server installation ကို စစ်ပါ
3. Credential တွေကို test လုပ်ပါ
4. Network ချိတ်ဆက်မှုကို ပြန်ကြည့်ပါ

<a id="subagent-not-delegating"></a>

### Subagent ဆီ အလုပ်မလွှဲဘူး
1. Tool permission တွေကို စစ်ပါ
2. Agent description ရှင်းလင်းမှုကို စစ်ပါ
3. Task ရဲ့ ရှုပ်ထွေးမှုကို ပြန်ကြည့်ပါ
4. Agent ကို သီးသန့် test လုပ်ကြည့်ပါ

</details>

<details>
<summary>Testing</summary>

ဒီ project မှာ ပြည့်စုံတဲ့ automated testing တွေ ပါပါတယ်:

- **Unit Tests**: pytest သုံးထားတဲ့ Python test တွေ (Python 3.10၊ 3.11၊ 3.12)
- **Code Quality**: Ruff နဲ့ linting နဲ့ formatting
- **Security**: Bandit နဲ့ vulnerability scanning
- **Type Checking**: mypy နဲ့ static type analysis
- **Build Verification**: EPUB generation testing
- **Coverage Tracking**: Codecov integration

```bash
# Development dependency တွေကို install လုပ်ပါ
uv pip install -r scripts/requirements-dev.txt

# Unit test အားလုံးကို run ပါ
pytest scripts/tests/ -v

# Coverage report နဲ့ test တွေ run ပါ
pytest scripts/tests/ -v --cov=scripts --cov-report=html

# Code quality check တွေ run ပါ
ruff check scripts/
ruff format --check scripts/

# Security scan run ပါ
bandit -c scripts/pyproject.toml -r scripts/ --exclude scripts/tests/

# Type checking run ပါ
mypy scripts/ --ignore-missing-imports
```

`main`/`develop` ကို push လုပ်တိုင်းနဲ့ `main` ဆီ PR တင်တိုင်း test တွေ အလိုအလျောက် run ပါတယ်။ အသေးစိတ်အတွက် [TESTING.md](../.github/TESTING.md) ကို ကြည့်ပါ။

</details>

<details>
<summary>EPUB ထုတ်ခြင်း</summary>

ဒီ guide ကို offline ဖတ်ချင်လား။ EPUB ebook တစ်ခု ထုတ်ပါ:

```bash
uv run scripts/build_epub.py
```

ဒါက render လုပ်ထားတဲ့ Mermaid diagram တွေ အပါအဝင် content အားလုံးပါတဲ့ `claude-howto-guide.epub` ကို ဖန်တီးပေးပါတယ်။

နောက်ထပ် option တွေအတွက် [scripts/README.md](../scripts/README.md) ကို ကြည့်ပါ။

</details>

<details>
<summary>ပါဝင်ကူညီခြင်း</summary>

ပြဿနာတစ်ခု တွေ့ထားလား၊ ဒါမှမဟုတ် နမူနာတစ်ခု ထည့်ပေးချင်လား။ ကူညီပေးရင် ဝမ်းသာပါတယ်။

**အောက်ပါအကြောင်းအရာတွေရဲ့ အသေးစိတ် လမ်းညွှန်ချက်အတွက် [CONTRIBUTING.md](../CONTRIBUTING.md) ကို ဖတ်ပါ:**
- ပါဝင်ကူညီမှု အမျိုးအစားတွေ (နမူနာ၊ docs၊ feature၊ bug၊ feedback)
- Development environment ကို set up လုပ်နည်း
- Directory ဖွဲ့စည်းပုံနဲ့ content ထည့်နည်း
- ရေးသားမှု လမ်းညွှန်ချက်နဲ့ best practice တွေ
- Commit နဲ့ PR လုပ်ငန်းစဉ်

**ကျွန်တော်တို့ရဲ့ Community Standard တွေ:**
- [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) - တစ်ယောက်နဲ့တစ်ယောက် ဆက်ဆံပုံ
- [SECURITY.md](../SECURITY.md) - Security policy နဲ့ vulnerability report လုပ်ပုံ

<a id="reporting-security-issues"></a>

### Security ပြဿနာတွေကို report လုပ်ခြင်း

Security vulnerability တစ်ခု တွေ့ရင် တာဝန်သိသိ report လုပ်ပေးပါ:

1. **GitHub Private Vulnerability Reporting ကို သုံးပါ**: https://github.com/luongnv89/claude-howto/security/advisories
2. **ဒါမှမဟုတ်** အသေးစိတ် လမ်းညွှန်ချက်အတွက် [.github/SECURITY_REPORTING.md](../.github/SECURITY_REPORTING.md) ကို ဖတ်ပါ
3. Security vulnerability တွေအတွက် public issue **မဖွင့်ပါနဲ့**

အမြန်စတင်ရန်:
1. Repository ကို fork လုပ်ပြီး clone လုပ်ပါ
2. အဓိပ္ပာယ်ပေါ်တဲ့ branch တစ်ခု ဖန်တီးပါ (`add/feature-name`၊ `fix/bug`၊ `docs/improvement`)
3. လမ်းညွှန်ချက်တွေအတိုင်း ပြင်ဆင်ပါ
4. ရှင်းလင်းတဲ့ description နဲ့ pull request တင်ပါ

**အကူအညီ လိုလား။** Issue ဒါမှမဟုတ် discussion တစ်ခု ဖွင့်ပါ။ လုပ်ငန်းစဉ်တစ်လျှောက် လမ်းညွှန်ပေးပါမယ်။

</details>

<details>
<summary>နောက်ထပ် Resource တွေ</summary>

- [Claude Code Documentation](https://code.claude.com/docs/en/overview)
- [MCP Protocol Specification](https://modelcontextprotocol.io)
- [Skills Repository](https://github.com/luongnv89/skills) - အသင့်သုံးလို့ရတဲ့ skill တွေ စုစည်းထားတာ
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)
- [Boris Cherny's Claude Code Workflow](https://x.com/bcherny/status/2007179832300581177) - Claude Code ကို ဖန်တီးသူက သူ့ရဲ့ စနစ်တကျ workflow ကို မျှဝေထားပါတယ်: အချိန်ကြာကြာ ကိုယ့်ဘာသာ run နေတဲ့ session တွေအတွက် parallel agent တွေ၊ မျှဝေသုံးတဲ့ CLAUDE.md၊ Plan mode၊ slash command တွေ၊ subagent တွေနဲ့ verification hook တွေ။

</details>

---

<a id="contributing"></a>

## ပါဝင်ကူညီခြင်း

ပါဝင်ကူညီမှုတွေကို ကြိုဆိုပါတယ်။ ဘယ်လိုစရမလဲဆိုတဲ့ အသေးစိတ်အတွက် [Contributing Guide](../CONTRIBUTING.md) ကို ကြည့်ပါ။

---

## License

MIT License - [LICENSE](../LICENSE) ကို ကြည့်ပါ။ အခမဲ့ သုံးနိုင်၊ ပြင်နိုင်၊ ဖြန့်ဝေနိုင်ပါတယ်။ လိုအပ်ချက်တစ်ခုတည်းက license notice ကို ထည့်ပေးဖို့ပါပဲ။

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/overview
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/permission-modes
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://github.com/anthropics/claude-code/releases
- https://github.com/anthropics/claude-code/releases/tag/v2.1.154
- https://code.claude.com/docs/en/model-config
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.296
- https://code.claude.com/docs/en/setup
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/plugins/install
- https://code.claude.com/docs/en/checkpointing
- https://github.com/anthropics/claude-code
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/changelog#2-1-310
- https://code.claude.com/docs/en/headless#auto-approve-tools
- https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in
- https://code.claude.com/docs/en/mcp#example-query-your-postgresql-database
- https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install
- https://code.claude.com/docs/en/model-config#work-with-fable
- https://www.npmjs.com/package/@anthropic-ai/claude-code
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/changelog#2-1-325
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
