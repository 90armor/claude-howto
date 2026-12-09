---
description: Handle production incidents with structured response
---
<!-- i18n-source: 07-plugins/devops-automation/commands/incident.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="incident-response"></a>

# Incident ကိုင်တွယ်ခြင်း

စနစ်တကျ incident ကိုင်တွယ်တဲ့ workflow:

1. Incident record ကို ဖန်တီးပါ
2. Severity နဲ့ သက်ရောက်မှုကို အကဲဖြတ်ပါ
3. On-call team ကို အကြောင်းကြားပါ
4. Diagnostic အချက်အလက်တွေကို စုဆောင်းပါ
5. ကိုင်တွယ်ဖြေရှင်းမှုတွေကို ညှိနှိုင်းပါ
6. ဖြေရှင်းပုံကို မှတ်တမ်းတင်ပါ
7. Post-mortem ကို အချိန်ဇယား သတ်မှတ်ပါ

---

**Last Updated**: October 15, 2026
**Claude Code Version**: 2.1.300
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
