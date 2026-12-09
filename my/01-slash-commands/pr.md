---
description: Clean up code, stage changes, and prepare a pull request
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git diff:*), Bash(npm test:*), Bash(npm run lint:*)
---
<!-- i18n-source: 01-slash-commands/pr.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="pull-request-preparation-checklist"></a>

# Pull Request ပြင်ဆင်ခြင်း Checklist

PR မဖန်တီးခင် ဒီအဆင့်တွေကို လုပ်ဆောင်ပါ:

1. Linting run ပါ: `prettier --write .`
2. Test တွေ run ပါ: `npm test`
3. Git diff ကို review လုပ်ပါ: `git diff HEAD`
4. ပြောင်းလဲမှုတွေကို stage လုပ်ပါ: `git add .`
5. Conventional commits အတိုင်း commit message ဖန်တီးပါ:
   - `fix:` bug fix တွေအတွက်
   - `feat:` feature အသစ်တွေအတွက်
   - `docs:` documentation အတွက်
   - `refactor:` code ကို ပြန်လည်ဖွဲ့စည်းတာအတွက်
   - `test:` test ထပ်ထည့်တာအတွက်
   - `chore:` maintenance အတွက်

6. ဒါတွေ ပါတဲ့ PR summary ကို ထုတ်ပါ:
   - ဘာပြောင်းလဲသွားလဲ
   - ဘာကြောင့် ပြောင်းလဲသွားလဲ
   - လုပ်ဆောင်ခဲ့တဲ့ testing
   - ဖြစ်နိုင်တဲ့ အကျိုးသက်ရောက်မှုတွေ

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
