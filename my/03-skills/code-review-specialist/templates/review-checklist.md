<!-- i18n-source: 03-skills/code-review-specialist/templates/review-checklist.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Code Review Checklist

## Security Checklist
- [ ] Hardcode လုပ်ထားတဲ့ credential ဒါမှမဟုတ် secret မရှိပါဘူး
- [ ] User input အားလုံးမှာ input validation လုပ်ထားပါတယ်
- [ ] SQL injection ကို ကာကွယ်ထားပါတယ် (parameterized query)
- [ ] State ပြောင်းတဲ့ operation တွေမှာ CSRF protection ရှိပါတယ်
- [ ] သင့်တော်တဲ့ escaping နဲ့ XSS ကို ကာကွယ်ထားပါတယ်
- [ ] Protected endpoint တွေမှာ authentication စစ်ပါတယ်
- [ ] Resource တွေမှာ authorization စစ်ပါတယ်
- [ ] Password ကို လုံခြုံစွာ hash လုပ်ထားပါတယ် (bcrypt၊ argon2)
- [ ] Log ထဲမှာ sensitive data မပါပါဘူး
- [ ] HTTPS ကို မဖြစ်မနေ သုံးခိုင်းထားပါတယ်

## Performance Checklist
- [ ] N+1 query မရှိပါဘူး
- [ ] Index တွေကို သင့်တော်သလို သုံးထားပါတယ်
- [ ] အကျိုးရှိတဲ့နေရာမှာ caching ထည့်ထားပါတယ်
- [ ] Main thread ပေါ်မှာ blocking operation မရှိပါဘူး
- [ ] Async/await ကို မှန်မှန်ကန်ကန် သုံးထားပါတယ်
- [ ] Dataset အကြီးတွေကို paginate လုပ်ထားပါတယ်
- [ ] Database connection တွေကို pool လုပ်ထားပါတယ်
- [ ] Regular expression တွေကို optimize လုပ်ထားပါတယ်
- [ ] မလိုအပ်ဘဲ object ဖန်တီးတာ မရှိပါဘူး
- [ ] Memory leak တွေကို ကာကွယ်ထားပါတယ်

## Quality Checklist
- [ ] Function တွေက line 50 အောက် ဖြစ်ပါတယ်
- [ ] Variable နာမည်တွေ ရှင်းလင်းပါတယ်
- [ ] ထပ်နေတဲ့ code မရှိပါဘူး
- [ ] Error handling မှန်ကန်ပါတယ်
- [ ] Comment တွေက WHAT ကို မဟုတ်ဘဲ WHY ကို ရှင်းပြပါတယ်
- [ ] Production မှာ console.log မရှိပါဘူး
- [ ] Type checking (TypeScript/JSDoc)
- [ ] SOLID principle တွေကို လိုက်နာထားပါတယ်
- [ ] Design pattern တွေကို မှန်မှန်ကန်ကန် သုံးထားပါတယ်
- [ ] Code ကိုယ်တိုင်က သူ့အလုပ်ကို ရှင်းပြနေပါတယ် (self-documenting)

## Testing Checklist
- [ ] Unit test တွေ ရေးထားပါတယ်
- [ ] Edge case တွေကို cover လုပ်ထားပါတယ်
- [ ] Error ဖြစ်တဲ့ အခြေအနေတွေကို test လုပ်ထားပါတယ်
- [ ] Integration test တွေ ရှိပါတယ်
- [ ] Coverage > 80%
- [ ] Flaky test မရှိပါဘူး
- [ ] ပြင်ပ dependency တွေကို mock လုပ်ထားပါတယ်
- [ ] Test နာမည်တွေ ရှင်းလင်းပါတယ်

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
