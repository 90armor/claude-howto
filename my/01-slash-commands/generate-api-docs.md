---
description: Create comprehensive API documentation from source code
---
<!-- i18n-source: 01-slash-commands/generate-api-docs.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="api-documentation-generator"></a>

# API Documentation ထုတ်ပေးခြင်း

API documentation ကို ဒီလို ထုတ်ပါ:

1. `/src/api/` ထဲက ဖိုင်အားလုံးကို scan လုပ်ပါ
2. Function signature တွေနဲ့ JSDoc comment တွေကို ထုတ်ယူပါ
3. Endpoint/module အလိုက် စီစဉ်ပါ
4. နမူနာတွေ ပါတဲ့ markdown ဖန်တီးပါ
5. Request/response schema တွေ ထည့်ပါ
6. Error documentation ထည့်ပါ

Output ပုံစံ:
- `/docs/api.md` ထဲမှာ Markdown ဖိုင်
- Endpoint အားလုံးအတွက် curl နမူနာတွေ ထည့်ပါ
- TypeScript type တွေ ထည့်ပါ

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
