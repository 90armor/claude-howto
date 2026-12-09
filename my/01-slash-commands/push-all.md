---
description: Stage all changes, create commit, and push to remote (use with caution)
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git push:*), Bash(git diff:*), Bash(git log:*), Bash(git pull:*)
---
<!-- i18n-source: 01-slash-commands/push-all.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<a id="commit-and-push-everything"></a>

# အားလုံးကို Commit လုပ်ပြီး Push လုပ်ခြင်း

⚠️ **သတိ**: ပြောင်းလဲမှု အားလုံးကို stage လုပ်၊ commit လုပ်ပြီး remote ကို push လုပ်ပါတယ်။ ပြောင်းလဲမှုတွေ အားလုံး အတူတူ ပါသင့်တယ်လို့ သေချာမှပဲ သုံးပါ။

## Workflow

<a id="1-analyze-changes"></a>

### 1. ပြောင်းလဲမှုတွေကို ခွဲခြမ်းစိတ်ဖြာပါ
အပြိုင် run ပါ:
- `git status` - ပြင်ထား/ထည့်ထား/ဖျက်ထားတဲ့ ဖိုင်တွေနဲ့ untracked ဖိုင်တွေကို ပြပါ
- `git diff --stat` - ပြောင်းလဲမှု စာရင်းအင်းတွေကို ပြပါ
- `git log -1 --oneline` - Message ပုံစံ ကြည့်ဖို့ နောက်ဆုံး commit ကို ပြပါ

<a id="2-safety-checks"></a>

### 2. Safety Check တွေ

**❌ ဒါတွေ တွေ့ရင် ရပ်ပြီး သတိပေးပါ:**
- Secret တွေ: `.env*`၊ `*.key`၊ `*.pem`၊ `credentials.json`၊ `secrets.yaml`၊ `id_rsa`၊ `*.p12`၊ `*.pfx`၊ `*.cer`
- API Key တွေ: တကယ့် value ပါနေတဲ့ `*_API_KEY`၊ `*_SECRET`၊ `*_TOKEN` variable မှန်သမျှ (`your-api-key`၊ `xxx`၊ `placeholder` လို placeholder တွေ မဟုတ်တာ)
- Large file တွေ: Git LFS မသုံးဘဲ `>10MB` ရှိတဲ့ ဖိုင်
- Build artifact တွေ: `node_modules/`၊ `dist/`၊ `build/`၊ `__pycache__/`၊ `*.pyc`၊ `.venv/`
- Temp file တွေ: `.DS_Store`၊ `thumbs.db`၊ `*.swp`၊ `*.tmp`

**API Key စစ်ဆေးခြင်း:**
ပြင်ထားတဲ့ ဖိုင်တွေထဲမှာ ဒီလို pattern တွေ ရှိမရှိ စစ်ပါ:
```bash
OPENAI_API_KEY=sk-proj-xxxxx  # ❌ တကယ့် key ကို တွေ့ပါတယ်!
AWS_SECRET_KEY=AKIA...         # ❌ တကယ့် key ကို တွေ့ပါတယ်!
STRIPE_API_KEY=sk_live_...    # ❌ တကယ့် key ကို တွေ့ပါတယ်!

# ✅ လက်ခံနိုင်တဲ့ placeholder တွေ:
API_KEY=your-api-key-here
SECRET_KEY=placeholder
TOKEN=xxx
API_KEY=<your-key>
SECRET=${YOUR_SECRET}
```

**✅ စစ်ဆေးပါ:**
- `.gitignore` ကို မှန်မှန်ကန်ကန် configure လုပ်ထားတယ်
- Merge conflict မရှိဘူး
- Branch မှန်တယ် (main/master ဖြစ်နေရင် သတိပေးပါ)
- API key တွေက placeholder တွေပဲ ဖြစ်တယ်

<a id="3-request-confirmation"></a>

### 3. အတည်ပြုချက် တောင်းပါ

အကျဉ်းချုပ်ကို ပြပါ:
```
📊 Changes Summary:
- X files modified, Y added, Z deleted
- Total: +AAA insertions, -BBB deletions

🔒 Safety: ✅ No secrets | ✅ No large files | ⚠️ [warnings]
🌿 Branch: [name] → origin/[name]

I will: git add . → commit → push

Type 'yes' to proceed or 'no' to cancel.
```

**ရှေ့ဆက်မလုပ်ခင် "yes" လို့ ရှင်းရှင်းလင်းလင်း ပြောတာကို စောင့်ပါ။**

<a id="4-execute-after-confirmation"></a>

### 4. လုပ်ဆောင်ပါ (အတည်ပြုပြီးနောက်)

အစဉ်လိုက် run ပါ:
```bash
git add .
git status  # Staging ကို စစ်ဆေးပါ
```

<a id="5-generate-commit-message"></a>

### 5. Commit Message ထုတ်ပါ

ပြောင်းလဲမှုတွေကို ခွဲခြမ်းစိတ်ဖြာပြီး conventional commit တစ်ခု ဖန်တီးပါ:

**Format:**
```
[type]: Brief summary (max 72 characters)

- Key change 1
- Key change 2
- Key change 3
```

**Type တွေ:** `feat`၊ `fix`၊ `docs`၊ `style`၊ `refactor`၊ `test`၊ `chore`၊ `perf`၊ `build`၊ `ci`

**ဥပမာ:**
```
docs: Update concept README files with comprehensive documentation

- Add architecture diagrams and tables
- Include practical examples
- Expand best practices sections
```

<a id="6-commit-and-push"></a>

### 6. Commit လုပ်ပြီး Push လုပ်ပါ

```bash
git commit -m "$(cat <<'EOF'
[Generated commit message]
EOF
)"
git push  # မအောင်မြင်ရင်: git pull --rebase && git push
git log -1 --oneline --decorate  # စစ်ဆေးပါ
```

<a id="7-confirm-success"></a>

### 7. အောင်မြင်ကြောင်း အတည်ပြုပါ

```
✅ Successfully pushed to remote!

Commit: [hash] [message]
Branch: [branch] → origin/[branch]
Files changed: X (+insertions, -deletions)
```

<a id="error-handling"></a>

## Error ကိုင်တွယ်ခြင်း

- **git add မအောင်မြင်ရင်**: Permission တွေ၊ lock ဖြစ်နေတဲ့ ဖိုင်တွေကို စစ်ပြီး repo ကို initialize လုပ်ထားလား စစ်ပါ
- **git commit မအောင်မြင်ရင်**: Pre-commit hook တွေကို ပြင်ပြီး git config (user.name/email) ကို စစ်ပါ
- **git push မအောင်မြင်ရင်**:
  - Non-fast-forward: `git pull --rebase && git push`
  - Remote branch မရှိရင်: `git push -u origin [branch]`
  - Protected branch: PR workflow ကို အစားသုံးပါ

<a id="when-to-use"></a>

## ဘယ်အချိန် သုံးမလဲ

✅ **သင့်တော်တာ:**
- ဖိုင်အများအပြားမှာ documentation update လုပ်တာ
- Test နဲ့ doc တွေ ပါတဲ့ feature
- ဖိုင်အများအပြားမှာ bug fix လုပ်တာ
- Project တစ်ခုလုံးမှာ formatting/refactoring လုပ်တာ
- Configuration ပြောင်းလဲမှုတွေ

❌ **ရှောင်ပါ:**
- ဘာတွေ commit လုပ်မလဲ မသေချာရင်
- Secret/sensitive data ပါနေရင်
- Review မလုပ်ရသေးတဲ့ protected branch တွေ
- Merge conflict ရှိနေရင်
- Commit history ကို အသေးစိတ် ခွဲထားချင်ရင်
- Pre-commit hook တွေ fail ဖြစ်နေရင်

<a id="alternatives"></a>

## အခြားနည်းလမ်းတွေ

User က ကိုယ်တိုင် ထိန်းချုပ်ချင်ရင် ဒါတွေကို အကြံပြုပါ:
1. **Selective staging**: သတ်မှတ်ထားတဲ့ ဖိုင်တွေကိုပဲ review/stage လုပ်ပါ
2. **Interactive staging**: Patch ရွေးဖို့ `git add -p` ကို သုံးပါ
3. **PR workflow**: Branch ဖန်တီး → push → PR (`/pr` command ကို သုံးပါ)

**⚠️ မှတ်ထားပါ**: Push မလုပ်ခင် ပြောင်းလဲမှုတွေကို အမြဲ review လုပ်ပါ။ မသေချာရင် ပိုထိန်းချုပ်နိုင်ဖို့ git command တွေကို တစ်ခုချင်း သုံးပါ။

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/commands
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
