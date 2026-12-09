---
description: Deploy application to production or staging
---
<!-- i18n-source: 07-plugins/devops-automation/commands/deploy.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="deploy-application"></a>

# Application ကို Deploy လုပ်ခြင်း

Deploy workflow ကို run ပါ:

1. Deploy မလုပ်ခင် စစ်ဆေးမှုတွေကို run ပါ
2. Application ကို build လုပ်ပါ
3. Test တွေကို run ပါ
4. ရည်ရွယ်ထားတဲ့ environment ကို deploy လုပ်ပါ
5. Health check တွေကို run ပါ
6. Slack မှာ team ကို အကြောင်းကြားပါ

---

**Last Updated**: October 15, 2026
**Claude Code Version**: 2.1.300
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
