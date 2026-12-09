---
description: Analyze code for performance issues and suggest optimizations
---
<!-- i18n-source: 01-slash-commands/optimize.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="code-optimization"></a>

# Code ကို Optimize လုပ်ခြင်း

ပေးထားတဲ့ code ကို အောက်က ပြဿနာတွေအတွက် ဦးစားပေး အစဉ်အတိုင်း review လုပ်ပါ:

1. **Performance bottleneck တွေ** - O(n²) operation တွေ၊ ထိရောက်မှုမရှိတဲ့ loop တွေကို ရှာပါ
2. **Memory leak တွေ** - Release မလုပ်ရသေးတဲ့ resource တွေ၊ circular reference တွေကို ရှာပါ
3. **Algorithm တိုးတက်မှုတွေ** - ပိုကောင်းတဲ့ algorithm ဒါမှမဟုတ် data structure တွေကို အကြံပြုပါ
4. **Caching အခွင့်အလမ်းတွေ** - ထပ်ခါထပ်ခါ တွက်ချက်နေတာတွေကို ရှာပါ
5. **Concurrency ပြဿနာတွေ** - Race condition ဒါမှမဟုတ် threading ပြဿနာတွေကို ရှာပါ

Response ကို ဒီ format နဲ့ ရေးပါ:
- ပြဿနာရဲ့ ပြင်းထန်မှု (Critical/High/Medium/Low)
- Code ထဲက တည်နေရာ
- ရှင်းပြချက်
- Code နမူနာနဲ့ အကြံပြုထားတဲ့ ပြင်ဆင်ချက်

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
