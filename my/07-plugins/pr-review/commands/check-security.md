---
description: Run security-focused code review
---
<!-- i18n-source: 07-plugins/pr-review/commands/check-security.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="security-check"></a>

# Security စစ်ဆေးခြင်း

Code ပြောင်းလဲမှုတွေပေါ်မှာ security ကို အဓိကထားတဲ့ ခွဲခြမ်းစိတ်ဖြာမှု လုပ်ပါ:

1. Authentication/authorization စစ်ဆေးမှုတွေ
2. Data ပေါက်ကြားနိုင်တဲ့ အန္တရာယ်တွေ
3. Injection vulnerability တွေ
4. Cryptographic အားနည်းချက်တွေ
5. Log ထဲက sensitive data

---

**Last Updated**: October 15, 2026
**Claude Code Version**: 2.1.300
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
