---
name: code-review-specialist
description: Comprehensive code review with security, performance, and quality analysis. Use when users ask to review code, analyze code quality, evaluate pull requests, or mention code review, security analysis, or performance optimization.
---
<!-- i18n-source: 03-skills/code-review-specialist/SKILL.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Code Review Skill

ဒီ skill က အောက်ပါအချက်တွေကို အဓိကထားတဲ့ ပြည့်စုံတဲ့ code review လုပ်နိုင်စွမ်းကို ပေးပါတယ်:

1. **Security ခွဲခြမ်းစိတ်ဖြာခြင်း**
   - Authentication/authorization ပြဿနာတွေ
   - Data ပေါက်ကြားနိုင်တဲ့ အန္တရာယ်တွေ
   - Injection vulnerability တွေ
   - Cryptography အားနည်းချက်တွေ
   - Sensitive data ကို log ထုတ်မိခြင်း

2. **Performance Review**
   - Algorithm ထိရောက်မှု (Big O ခွဲခြမ်းစိတ်ဖြာခြင်း)
   - Memory optimization
   - Database query optimization
   - Caching လုပ်နိုင်တဲ့ နေရာတွေ
   - Concurrency ပြဿနာတွေ

3. **Code အရည်အသွေး**
   - SOLID principle တွေ
   - Design pattern တွေ
   - Naming convention တွေ
   - Documentation
   - Test coverage

4. **ထိန်းသိမ်းရလွယ်မှု (Maintainability)**
   - Code ဖတ်ရလွယ်မှု
   - Function အရွယ်အစား (line 50 အောက် ဖြစ်သင့်ပါတယ်)
   - Cyclomatic complexity
   - Dependency စီမံခန့်ခွဲမှု
   - Type safety

<a id="reference-files"></a>

## Reference File တွေ

ဒီ skill မှာ review လုပ်တဲ့အခါ ဖတ်သင့်တဲ့ အထောက်အကူ file တွေ ပါပါတယ်:

- **`templates/review-checklist.md`** — Security၊ performance၊ quality နဲ့ testing ကို ခြုံငုံထားတဲ့ structured checklist ဖြစ်ပါတယ်။ Review လုပ်နေစဉ် ဘယ်အမျိုးအစားမှ မကျန်ခဲ့အောင် ဒီ file ကို ဖတ်ပြီး လမ်းညွှန်အဖြစ် သုံးပါ။
- **`templates/finding-template.md`** — Finding တစ်ခုချင်းစီကို severity၊ location၊ code ဥပမာနဲ့ impact ခွဲခြမ်းစိတ်ဖြာချက်တွေနဲ့ မှတ်တမ်းတင်ဖို့ standard template ဖြစ်ပါတယ်။ ပြဿနာတွေ report လုပ်တဲ့အခါ ဒီ file ကို ဖတ်ပြီး သူ့ format ကို သုံးပါ။
- **`scripts/analyze-metrics.py`** — Code metric တွေ (function အရေအတွက်၊ class အရေအတွက်၊ ပျမ်းမျှ line အရှည်၊ complexity score) ကို တွက်ပေးတဲ့ Python script ဖြစ်ပါတယ်။ Quantitative data စုဖို့ review လုပ်နေတဲ့ file ပေါ်မှာ run ပါ။
- **`scripts/compare-complexity.py`** — File တစ်ခုရဲ့ version နှစ်ခုကြား cyclomatic နဲ့ cognitive complexity ကို နှိုင်းယှဉ်ပေးတဲ့ Python script ဖြစ်ပါတယ်။ Refactoring ပြောင်းလဲမှုတွေကို review လုပ်တဲ့အခါ အရင် version နဲ့ နောက် version ကို ပေးပြီး run ပါ။

## Review Template

Review လုပ်တဲ့ code အပိုင်းတိုင်းအတွက် ဒါတွေကို ပေးပါ:

<a id="summary"></a>

### အနှစ်ချုပ်
- ယေဘုယျ အရည်အသွေး အကဲဖြတ်ချက် (1-5)
- အဓိက finding အရေအတွက်
- ဦးစားပေးဖို့ အကြံပြုတဲ့ နေရာတွေ

<a id="critical-issues-if-any"></a>

### Critical Issue တွေ (ရှိရင်)
- **Issue**: ရှင်းလင်းတဲ့ ဖော်ပြချက်
- **Location**: File နဲ့ line နံပါတ်
- **Impact**: ဒါက ဘာကြောင့် အရေးကြီးသလဲ
- **Severity**: Critical/High/Medium
- **Fix**: Code ဥပမာ

<a id="findings-by-category"></a>

### အမျိုးအစားအလိုက် Finding တွေ

<a id="security-if-issues-found"></a>

#### Security (ပြဿနာတွေ့ရင်)
Security vulnerability တွေကို ဥပမာတွေနဲ့ စာရင်းပြုစုပါ

<a id="performance-if-issues-found"></a>

#### Performance (ပြဿနာတွေ့ရင်)
Performance ပြဿနာတွေကို complexity ခွဲခြမ်းစိတ်ဖြာချက်နဲ့ စာရင်းပြုစုပါ

<a id="quality-if-issues-found"></a>

#### Quality (ပြဿနာတွေ့ရင်)
Code quality ပြဿနာတွေကို refactoring အကြံပြုချက်တွေနဲ့ စာရင်းပြုစုပါ

<a id="maintainability-if-issues-found"></a>

#### Maintainability (ပြဿနာတွေ့ရင်)
Maintainability ပြဿနာတွေကို ပိုကောင်းအောင် ပြင်နည်းတွေနဲ့ စာရင်းပြုစုပါ

<a id="version-history"></a>

## Version မှတ်တမ်း

- v1.0.0 (2024-12-10): Security၊ performance၊ quality နဲ့ maintainability ခွဲခြမ်းစိတ်ဖြာချက်တွေ ပါတဲ့ ပထမဆုံး release

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
