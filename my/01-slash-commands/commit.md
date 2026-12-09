---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git diff:*)
argument-hint: [message]
description: Create a git commit with context
---
<!-- i18n-source: 01-slash-commands/commit.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

## Context

- လက်ရှိ git status: !`git status`
- လက်ရှိ git diff: !`git diff HEAD`
- လက်ရှိ branch: !`git branch --show-current`
- နောက်ဆုံး commit တွေ: !`git log --oneline -10`

<a id="your-task"></a>

## သင့် Task

အပေါ်က ပြောင်းလဲမှုတွေကို အခြေခံပြီး git commit တစ်ခုတည်း ဖန်တီးပါ။

Argument ကနေ message ပေးထားရင် အဲဒါကို သုံးပါ: $ARGUMENTS

မဟုတ်ရင် ပြောင်းလဲမှုတွေကို ခွဲခြမ်းစိတ်ဖြာပြီး conventional commits format အတိုင်း သင့်တော်တဲ့ commit message တစ်ခု ဖန်တီးပါ:
- `feat:` feature အသစ်တွေအတွက်
- `fix:` bug fix တွေအတွက်
- `docs:` documentation ပြောင်းလဲမှုတွေအတွက်
- `refactor:` code refactor လုပ်တာအတွက်
- `test:` test ထည့်တာအတွက်
- `chore:` maintenance task တွေအတွက်

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
