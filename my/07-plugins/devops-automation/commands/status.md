---
description: Check overall system health and status
---
<!-- i18n-source: 07-plugins/devops-automation/commands/status.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="system-status-check"></a>

# System Status စစ်ခြင်း

Service အားလုံးမှာ system health ကို စစ်ပါ:

1. Kubernetes pod status ကို query လုပ်ပါ
2. Database connection တွေကို စစ်ပါ
3. API response time တွေကို စောင့်ကြည့်ပါ
4. Error rate တွေကို ပြန်သုံးသပ်ပါ
5. Resource အသုံးပြုမှုကို စစ်ပါ
6. အလုံးစုံ health ကို report လုပ်ပါ

---

**Last Updated**: October 15, 2026
**Claude Code Version**: 2.1.300
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
