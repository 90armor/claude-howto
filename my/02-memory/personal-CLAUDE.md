<!-- i18n-source: 02-memory/personal-CLAUDE.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="my-development-preferences"></a>

# ကျွန်တော့်ရဲ့ Development ဦးစားပေးချက်တွေ

<a id="about-me"></a>

## ကျွန်တော့်အကြောင်း
- **အတွေ့အကြုံ**: Full-stack development 8 နှစ်
- **နှစ်သက်တဲ့ Language တွေ**: TypeScript, Python
- **ဆက်သွယ်ပုံ**: တိုက်ရိုက်၊ ဥပမာတွေနဲ့
- **လေ့လာပုံ**: Code နဲ့အတူ visual diagram တွေ

<a id="code-preferences"></a>

## Code ဦးစားပေးချက်တွေ

### Error Handling
Try-catch block တွေနဲ့ အဓိပ္ပာယ်ရှိတဲ့ error message တွေ သုံးပြီး error ကို ရှင်းရှင်းလင်းလင်း handle လုပ်တာကို ပိုကြိုက်ပါတယ်။
Generic error တွေကို ရှောင်ပါ။ Debugging အတွက် error တွေကို အမြဲ log လုပ်ပါ။

### Comments
Comment တွေကို WHAT အတွက် မဟုတ်ဘဲ WHY အတွက် သုံးပါ။ Code က သူ့ဘာသာ ရှင်းပြနေသင့်ပါတယ်။
Comment တွေက business logic ဒါမှမဟုတ် ချက်ချင်း နားမလည်နိုင်တဲ့ ဆုံးဖြတ်ချက်တွေကို ရှင်းပြသင့်ပါတယ်။

### Testing
TDD (test-driven development) ကို ပိုကြိုက်ပါတယ်။
Test တွေကို အရင်ရေးပြီးမှ implementation ကို ရေးပါ။
Implementation အသေးစိတ်ကို မဟုတ်ဘဲ behavior ကို အာရုံစိုက်ပါ။

### Architecture
Modular ဖြစ်ပြီး loosely-coupled ဖြစ်တဲ့ design ကို ပိုကြိုက်ပါတယ်။
Testability အတွက် dependency injection ကို သုံးပါ။
Concern တွေကို ခွဲထားပါ (Controllers, Services, Repositories)။

<a id="debugging-preferences"></a>

## Debugging ဦးစားပေးချက်တွေ
- `[DEBUG]` prefix နဲ့ console.log ကို သုံးပါ
- Context ထည့်ပါ: function နာမည်၊ ဆက်စပ်တဲ့ variable တွေ
- ရနိုင်ရင် stack trace တွေကို သုံးပါ
- Log တွေမှာ timestamp ကို အမြဲထည့်ပါ

<a id="communication"></a>

## ဆက်သွယ်ပုံ
- ရှုပ်ထွေးတဲ့ concept တွေကို diagram တွေနဲ့ ရှင်းပြပါ
- Theory မရှင်းခင် တကယ့်ဥပမာတွေကို အရင်ပြပါ
- Before/after code snippet တွေ ထည့်ပါ
- အဆုံးမှာ အဓိကအချက်တွေကို အကျဉ်းချုပ်ပါ

<a id="project-organization"></a>

## Project စီစဉ်ပုံ
ကျွန်တော့် project တွေကို ဒီလို စီစဉ်ပါတယ်:
```
project/
  ├── src/
  │   ├── api/
  │   ├── services/
  │   ├── models/
  │   └── utils/
  ├── tests/
  ├── docs/
  └── docker/
```

## Tooling
- **IDE**: Vim keybinding တွေနဲ့ VS Code
- **Terminal**: Oh-My-Zsh နဲ့ Zsh
- **Format**: Prettier (line အရှည် 100 char)
- **Linter**: Airbnb config နဲ့ ESLint
- **Test Framework**: React Testing Library နဲ့ Jest

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/memory
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
