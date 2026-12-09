<!-- i18n-source: 07-plugins/pr-review/README.md -->
<!-- i18n-source-sha: 64a30cd -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../../resources/logos/claude-howto-logo.svg">
</picture>

# PR Review Plugin

Security၊ testing နဲ့ documentation စစ်ဆေးမှုတွေ ပါဝင်တဲ့ ပြည့်စုံတဲ့ PR review workflow ပါ။

<a id="features"></a>

## Feature တွေ

✅ Security ခွဲခြမ်းစိတ်ဖြာခြင်း
✅ Test coverage စစ်ခြင်း
✅ Documentation စစ်ဆေးခြင်း
✅ Code quality အကဲဖြတ်ခြင်း
✅ Performance အပေါ် သက်ရောက်မှု ခွဲခြမ်းစိတ်ဖြာခြင်း

<a id="installation"></a>

## Install လုပ်ခြင်း

```bash
claude --plugin-dir ./07-plugins/pr-review
```

Load မလုပ်ခင် plugin ကို စစ်ပါ:

```bash
claude plugin validate ./07-plugins/pr-review
```

<a id="whats-included"></a>

## ပါဝင်တာတွေ

```text
pr-review/
├── .claude-plugin/
│   └── plugin.json      # "name": "pr-review" က command prefix ကို သတ်မှတ်ပါတယ်
├── commands/            # file တစ်ခုချင်းစီက /pr-review:<file> ဖြစ်လာပါတယ်
├── agents/
├── hooks/
│   ├── hooks.json       # pre-review.js ကို register လုပ်ပါတယ်
│   └── pre-review.js
└── .mcp.json            # GitHub MCP server
```

<a id="slash-commands"></a>

### Slash Command တွေ

Plugin command တွေကို `plugin.json` ထဲက plugin `name` နဲ့ namespace ခွဲထားပါတယ်:

- `/pr-review:review-pr` - ပြည့်စုံတဲ့ PR review
- `/pr-review:check-security` - Security ကို အဓိကထားတဲ့ review
- `/pr-review:check-tests` - Test coverage ခွဲခြမ်းစိတ်ဖြာခြင်း

<a id="subagents"></a>

### Subagent တွေ
- `security-reviewer` - Security vulnerability တွေ ရှာဖွေခြင်း
- `test-checker` - Test coverage ခွဲခြမ်းစိတ်ဖြာခြင်း
- `performance-analyzer` - Performance အပေါ် သက်ရောက်မှု အကဲဖြတ်ခြင်း

<a id="mcp-servers"></a>

### MCP Server တွေ

`.mcp.json` က server တစ်ခု `github` ကို ကြေညာထားပါတယ်: ဒါက GitHub ရဲ့ တရားဝင် MCP server (`ghcr.io/github/github-mcp-server`) ဖြစ်ပြီး Docker နဲ့ read-only mode မှာ run ပါတယ်။ Image ကို [v2.1.0 release](https://github.com/github/github-mcp-server/releases/tag/v2.1.0) မှာ pin လုပ်ထားပါတယ်။ Upgrade လုပ်ချင်ရင် `.mcp.json` ထဲက tag ကို ပြောင်းပါ။ `/mcp` ထဲမှာ `plugin:pr-review:github` အဖြစ် ပေါ်ပါတယ်။

<a id="hooks"></a>

### Hook တွေ

`hooks/hooks.json` က `pre-review.js` ကို `UserPromptExpansion` event ပေါ်မှာ အပေါ်က command သုံးခုအတွက် matcher နဲ့ register လုပ်ထားပါတယ်။ Matcher က `pr-review:review-pr` (plugin command အတွက် Claude Code 2.1.322 ပို့တဲ့ `command_name`) ရော `review-pr` သက်သက် ရော နှစ်မျိုးလုံးကို လက်ခံပါတယ်။ အဲဒီ command တစ်ခုခုကို ရိုက်လိုက်တဲ့အခါ hook က:

- လက်ရှိ directory က git repository မဟုတ်ရင် command ကို block လုပ်ပါတယ် (exit code 2)
- မဟုတ်ရင် လက်ရှိ branch (ဒါမှမဟုတ် HEAD detached ဖြစ်နေတယ်၊ repository မှာ commit မရှိသေးဘူး ဆိုတဲ့ မှတ်ချက်) နဲ့ commit မလုပ်ရသေးတဲ့ ပြောင်းလဲမှုတွေအကြောင်း မှတ်ချက်ကို Claude ရဲ့ context ထဲ ထည့်ပေးပါတယ်
- Bare repository ထဲ (ဒါမှမဟုတ် `.git` ထဲ) မှာဆိုရင် review လုပ်စရာ working tree မရှိဘူး ဆိုတဲ့ မှတ်ချက်ကိုပဲ ထည့်ပါတယ်

<a id="usage"></a>

## အသုံးပြုပုံ

<a id="basic-pr-review"></a>

### အခြေခံ PR Review
```text
/pr-review:review-pr
```

<a id="security-check-only"></a>

### Security စစ်ဆေးမှုသက်သက်
```text
/pr-review:check-security
```

<a id="test-coverage-check"></a>

### Test Coverage စစ်ခြင်း
```text
/pr-review:check-tests
```

<a id="requirements"></a>

## လိုအပ်ချက်တွေ

- Claude Code 2.1+
- Node.js (hook script ကို run ပါတယ်)
- Docker (GitHub MCP server ကို run ပါတယ်)
- GitHub personal access token
- Git repository

## Configuration

Claude Code ကို မစခင် GitHub token ကို set လုပ်ပါ:
```bash
export GITHUB_TOKEN="your_github_token"
```

`.mcp.json` က အဲဒီ token ကို server ဖတ်တဲ့ variable ဖြစ်တဲ့ `GITHUB_PERSONAL_ACCESS_TOKEN` အဖြစ် server ဆီ ပေးပို့ပါတယ်။ `plugin:pr-review:github` ချိတ်ဆက်ထားပြီလား စစ်ဖို့ `/mcp` ကို run ပါ။

<a id="example-workflow"></a>

## Workflow နမူနာ

```text
User: /pr-review:review-pr

Claude:
1. pre-review hook checks the git repository and adds the branch to context
2. Fetches PR data via GitHub MCP
3. Delegates security review to security-reviewer subagent
4. Delegates testing to test-checker subagent
5. Delegates performance to performance-analyzer subagent
6. Synthesizes all findings
7. Provides comprehensive review report

Result:
✅ Security: No critical issues found
⚠️  Testing: Coverage is 65%, recommend 80%+
✅ Performance: No significant impact
📝 Recommendations: Add tests for edge cases
```

---

**Last Updated**: October 18, 2026
**Claude Code Version**: 2.1.302
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/plugins/cli-reference
- https://code.claude.com/docs/en/plugins/install
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
