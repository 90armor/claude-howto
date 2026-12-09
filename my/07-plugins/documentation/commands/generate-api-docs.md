---
description: Generate comprehensive API documentation from source code
---
<!-- i18n-source: 07-plugins/documentation/commands/generate-api-docs.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="api-documentation-generator"></a>

# API Documentation ထုတ်ပေးခြင်း

API documentation အပြည့်အစုံကို ထုတ်ပါ:

1. API endpoint တွေကို scan လုပ်ပါ
2. Function signature တွေနဲ့ JSDoc ကို ထုတ်ယူပါ
3. Module/endpoint အလိုက် စီပါ
4. နမူနာတွေပါတဲ့ markdown ကို ဖန်တီးပါ
5. Request/response schema တွေကို ထည့်ပါ
6. Error documentation ကို ထည့်ပါ

---

**Last Updated**: October 15, 2026
**Claude Code Version**: 2.1.300
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
