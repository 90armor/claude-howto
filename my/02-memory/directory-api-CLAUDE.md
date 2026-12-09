<!-- i18n-source: 02-memory/directory-api-CLAUDE.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="api-module-standards"></a>

# API Module စံနှုန်းတွေ

ဒီဖိုင်က /src/api/ အောက်က အရာအားလုံးအတွက် root CLAUDE.md ကို ဖြည့်စွက်ပေးပါတယ်။ Memory ဖိုင်တွေကို
override မလုပ်ဘဲ ဆက်ပေါင်းပါတယ် — root CLAUDE.md က ဆက်အကျုံးဝင်နေပြီး Claude Code က
ဒီ subtree ထဲက ဖိုင်တွေကို ဖတ်တာ၊ ရေးတာ ဒါမှမဟုတ် ပြင်တာ လုပ်တဲ့အခါ ဒီဖိုင်ကို လိုအပ်မှ load လုပ်ပါတယ်။

<a id="api-specific-standards"></a>

## API အတွက် သီးသန့် စံနှုန်းတွေ

### Request Validation
- Schema validation အတွက် Zod ကို သုံးပါ
- Input ကို အမြဲ validate လုပ်ပါ
- Validation error တွေနဲ့အတူ 400 ကို ပြန်ပေးပါ
- Field တစ်ခုချင်းစီအလိုက် error အသေးစိတ်ကို ထည့်ပါ

### Authentication
- Endpoint အားလုံးမှာ JWT token လိုအပ်ပါတယ်
- Token ကို Authorization header ထဲမှာ ထည့်ပါ
- Token က 24 နာရီကြာရင် သက်တမ်းကုန်ပါတယ်
- Refresh token mechanism ကို implement လုပ်ပါ

### Response Format

Response အားလုံးက ဒီ structure အတိုင်း ဖြစ်ရပါမယ်:

```json
{
  "success": true,
  "data": { /* တကယ့် data */ },
  "timestamp": "2025-11-06T10:30:00Z",
  "version": "1.0"
}
```

Error response တွေ:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "User message",
    "details": { /* field error တွေ */ }
  },
  "timestamp": "2025-11-06T10:30:00Z"
}
```

### Pagination
- Cursor-based pagination ကို သုံးပါ (offset မသုံးပါနဲ့)
- `hasMore` boolean ကို ထည့်ပါ
- Page size အများဆုံးကို 100 အထိ ကန့်သတ်ပါ
- Default page size: 20

### Rate Limiting
- Authenticate လုပ်ထားတဲ့ user တွေအတွက် တစ်နာရီကို request 1000
- Public endpoint တွေအတွက် တစ်နာရီကို request 100
- ကျော်သွားရင် 429 ကို ပြန်ပေးပါ
- Retry-after header ကို ထည့်ပါ

### Caching
- Session caching အတွက် Redis ကို သုံးပါ
- Cache ကြာချိန်: default 5 မိနစ်
- Write operation တွေမှာ cache ကို invalidate လုပ်ပါ
- Cache key တွေကို resource type နဲ့ tag လုပ်ပါ

---
**Last Updated**: October 10, 2026
**Claude Code Version**: 2.1.296
**Sources**:
- https://code.claude.com/docs/en/memory
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
