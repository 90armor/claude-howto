---
name: doc-refactor
description: Restructure project documentation for clarity and accessibility
---
<!-- i18n-source: 01-slash-commands/doc-refactor.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="documentation-refactor"></a>

# Documentation ကို Refactor လုပ်ခြင်း

Project documentation ရဲ့ ဖွဲ့စည်းပုံကို project အမျိုးအစားနဲ့ ကိုက်ညီအောင် refactor လုပ်ပါ:

1. **Project ကို ခွဲခြမ်းစိတ်ဖြာပါ**: အမျိုးအစား (library/API/web app/CLI/microservices)၊ architecture နဲ့ user persona တွေကို ဖော်ထုတ်ပါ
2. **Doc တွေကို တစ်နေရာတည်းမှာ စုပါ**: Technical documentation တွေကို သင့်တော်တဲ့ cross-reference တွေနဲ့အတူ `docs/` ထဲကို ရွှေ့ပါ
3. **Root README.md**: Overview၊ quickstart၊ module/component အကျဉ်းချုပ်၊ license နဲ့ ဆက်သွယ်ရန် အချက်အလက်တွေ ပါတဲ့ entry point အဖြစ် ရိုးရှင်းအောင် ပြင်ပါ
4. **Component doc တွေ**: Setup နဲ့ testing ညွှန်ကြားချက်တွေ ပါတဲ့ module/package/service အဆင့် README ဖိုင်တွေ ထည့်ပါ
5. **`docs/` ကို** သက်ဆိုင်တဲ့ အမျိုးအစားတွေအလိုက် **စီစဉ်ပါ**:
   - Architecture၊ API Reference၊ Database၊ Design၊ Troubleshooting၊ Deployment၊ Contributing (project လိုအပ်ချက်နဲ့ ကိုက်အောင် ပြင်ပါ)
6. **Guide တွေ ဖန်တီးပါ** (သက်ဆိုင်တာကို ရွေးပါ):
   - User Guide: Application တွေအတွက် end-user documentation
   - API Documentation: API တွေအတွက် endpoint၊ authentication နဲ့ နမူနာတွေ
   - Development Guide: Setup၊ testing နဲ့ contribution workflow
   - Deployment Guide: Service/app တွေအတွက် production deployment
7. Diagram အားလုံး (architecture၊ flow၊ schema) အတွက် **Mermaid ကို သုံးပါ**

Doc တွေကို တိုတိုရှင်းရှင်း၊ အလွယ်တကူ ဖတ်ကြည့်နိုင်အောင်နဲ့ project အမျိုးအစားနဲ့ ကိုက်ညီအောင် ထားပါ။

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
