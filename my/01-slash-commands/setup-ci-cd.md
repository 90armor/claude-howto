---
name: setup-ci-cd
description: Implement pre-commit hooks and GitHub Actions for quality assurance
---
<!-- i18n-source: 01-slash-commands/setup-ci-cd.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="setup-cicd-pipeline"></a>

# CI/CD Pipeline ကို Setup လုပ်ခြင်း

Project အမျိုးအစားနဲ့ ကိုက်ညီတဲ့ ပြည့်စုံတဲ့ DevOps quality gate တွေကို အကောင်အထည်ဖော်ပါ:

1. **Project ကို ခွဲခြမ်းစိတ်ဖြာပါ**: Language(s)၊ framework၊ build system နဲ့ ရှိပြီးသား tooling တွေကို ရှာဖွေပါ
2. Language အလိုက် tool တွေနဲ့ **pre-commit hook တွေကို configure လုပ်ပါ**:
   - Formatting: Prettier/Black/gofmt/rustfmt/etc.
   - Linting: ESLint/Ruff/golangci-lint/Clippy/etc.
   - Security: Bandit/gosec/cargo-audit/npm audit/etc.
   - Type checking: TypeScript/mypy/flow (သက်ဆိုင်ရင်)
   - Test တွေ: သက်ဆိုင်တဲ့ test suite တွေကို run ပါ
3. **GitHub Actions workflow တွေ ဖန်တီးပါ** (.github/workflows/):
   - Push/PR မှာ pre-commit check တွေကို အတူတူ run ပါ
   - Multi-version/platform matrix (သက်ဆိုင်ရင်)
   - Build နဲ့ test စစ်ဆေးခြင်း
   - Deployment အဆင့်တွေ (လိုအပ်ရင်)
4. **Pipeline ကို စစ်ဆေးပါ**: Local မှာ test လုပ်၊ test PR တစ်ခု ဖန်တီးပြီး check အားလုံး pass ဖြစ်ကြောင်း အတည်ပြုပါ

Free/open-source tool တွေကို သုံးပါ။ ရှိပြီးသား config တွေကို ထိန်းသိမ်းပါ။ Execution ကို မြန်မြန် ထားပါ။

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
