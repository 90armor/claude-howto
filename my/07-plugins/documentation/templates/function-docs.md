<!-- i18n-source: 07-plugins/documentation/templates/function-docs.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Function: `functionName`

<a id="description"></a>

## ဖော်ပြချက်
Function က ဘာလုပ်လဲ ဆိုတာ အတိုချုပ် ဖော်ပြချက်။

## Signature
```typescript
function functionName(param1: Type1, param2: Type2): ReturnType
```

<a id="parameters"></a>

## Parameter တွေ

| Parameter | Type | လိုအပ် | ဖော်ပြချက် |
|-----------|------|----------|-------------|
| param1 | Type1 | လို | param1 ရဲ့ ဖော်ပြချက် |
| param2 | Type2 | မလို | param2 ရဲ့ ဖော်ပြချက် |

<a id="returns"></a>

## ပြန်ပေးတဲ့ Value
**Type**: `ReturnType`

ပြန်ပေးတဲ့ value ရဲ့ ဖော်ပြချက်။

<a id="throws"></a>

## Throw လုပ်တဲ့ Error တွေ
- `Error`: မမှန်တဲ့ input ပေးတဲ့အခါ
- `TypeError`: Type မှားပြီး ပေးတဲ့အခါ

<a id="examples"></a>

## နမူနာတွေ

<a id="basic-usage"></a>

### အခြေခံ အသုံးပြုပုံ
```typescript
const result = functionName('value1', 'value2');
console.log(result);
```

<a id="advanced-usage"></a>

### အဆင့်မြင့် အသုံးပြုပုံ
```typescript
const result = functionName(
  complexParam1,
  { option: true }
);
```

<a id="notes"></a>

## မှတ်ချက်တွေ
- နောက်ထပ် မှတ်ချက် ဒါမှမဟုတ် သတိပေးချက်တွေ
- Performance ဆိုင်ရာ ထည့်စဉ်းစားရမယ့်အချက်တွေ
- Best practice တွေ

<a id="see-also"></a>

## ဆက်ကြည့်ရန်
- [ဆက်စပ် Function](#)
- [API Documentation](#)

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/plugins
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
