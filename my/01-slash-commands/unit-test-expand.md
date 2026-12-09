---
name: unit-test-expand
description: Increase test coverage by targeting untested branches and edge cases
---
<!-- i18n-source: 01-slash-commands/unit-test-expand.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="expand-unit-tests"></a>

# Unit Test တွေကို ချဲ့ထွင်ခြင်း

ရှိပြီးသား unit test တွေကို project ရဲ့ testing framework နဲ့ ကိုက်ညီအောင် ချဲ့ထွင်ပါ:

1. **Coverage ကို ခွဲခြမ်းစိတ်ဖြာပါ**: Test မလုပ်ရသေးတဲ့ branch တွေ၊ edge case တွေနဲ့ coverage နည်းတဲ့ နေရာတွေကို ရှာဖို့ coverage report ကို run ပါ
2. **လိုအပ်ချက်တွေကို ရှာပါ**: Logical branch တွေ၊ error path တွေ၊ boundary condition တွေနဲ့ null/empty input တွေအတွက် code ကို review လုပ်ပါ
3. Project ရဲ့ framework ကို သုံးပြီး **test တွေ ရေးပါ**:
   - Jest/Vitest/Mocha (JavaScript/TypeScript)
   - pytest/unittest (Python)
   - Go testing/testify (Go)
   - Rust test framework (Rust)
4. **သတ်မှတ်ထားတဲ့ scenario တွေကို ဦးတည်ပါ**:
   - Error handling နဲ့ exception တွေ
   - Boundary value တွေ (min/max၊ empty၊ null)
   - Edge case နဲ့ corner case တွေ
   - State transition နဲ့ side effect တွေ
5. **တိုးတက်မှုကို စစ်ဆေးပါ**: Coverage ကို ထပ် run ပြီး တိုင်းတာလို့ရတဲ့ တိုးတက်မှု ရှိကြောင်း အတည်ပြုပါ

Test code block အသစ်တွေကိုပဲ ပြပါ။ ရှိပြီးသား test pattern တွေနဲ့ naming convention တွေကို လိုက်နာပါ။

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
