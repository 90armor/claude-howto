<!-- i18n-source: 07-plugins/documentation/README.md -->
<!-- i18n-source-sha: 64a30cd -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../../resources/logos/claude-howto-logo.svg">
</picture>

# Documentation Plugin

Project အတွက် documentation တွေကို ပြည့်ပြည့်စုံစုံ ထုတ်ပေးပြီး ထိန်းသိမ်းပေးပါတယ်။

<a id="features"></a>

## Feature တွေ

✅ API documentation ထုတ်ပေးခြင်း
✅ README ဖန်တီးခြင်းနဲ့ update လုပ်ခြင်း
✅ Documentation ကို sync လုပ်ခြင်း
✅ Code comment တွေကို ပိုကောင်းအောင် ပြင်ခြင်း
✅ နမူနာတွေ ထုတ်ပေးခြင်း

<a id="installation"></a>

## Install လုပ်ခြင်း

```bash
claude --plugin-dir ./07-plugins/documentation
```

Load မလုပ်ခင် plugin ကို စစ်ပါ:

```bash
claude plugin validate ./07-plugins/documentation
```

<a id="whats-included"></a>

## ပါဝင်တာတွေ

<a id="slash-commands"></a>

### Slash Command တွေ

Plugin command တွေကို `plugin.json` ထဲက plugin `name` နဲ့ namespace ခွဲထားပါတယ်:

- `/documentation:generate-api-docs` - API documentation ထုတ်ပေးပါတယ်
- `/documentation:generate-readme` - README ကို ဖန်တီးတာ ဒါမှမဟုတ် update လုပ်တာ လုပ်ပေးပါတယ်
- `/documentation:sync-docs` - Code ပြောင်းလဲမှုတွေနဲ့ doc တွေကို sync လုပ်ပေးပါတယ်
- `/documentation:validate-docs` - Documentation ကို validate လုပ်ပေးပါတယ်

<a id="subagents"></a>

### Subagent တွေ
- `api-documenter` - API documentation အထူးပြု
- `code-commentator` - Code comment တွေကို ပိုကောင်းအောင် ပြင်ပေးပါတယ်
- `example-generator` - Code နမူနာတွေ ဖန်တီးပေးပါတယ်

<a id="templates"></a>

### Template တွေ
- `api-endpoint.md` - API endpoint documentation template
- `function-docs.md` - Function documentation template
- `adr-template.md` - Architecture Decision Record template

<a id="mcp-servers"></a>

### MCP Server တွေ

`.mcp.json` က server တစ်ခု `github` ကို ကြေညာထားပါတယ်: ဒါက GitHub ရဲ့ တရားဝင် MCP server (`ghcr.io/github/github-mcp-server`) ဖြစ်ပြီး Docker နဲ့ read-only mode မှာ run ပါတယ်။ Image ကို [v2.1.0 release](https://github.com/github/github-mcp-server/releases/tag/v2.1.0) မှာ pin လုပ်ထားပါတယ်။ Upgrade လုပ်ချင်ရင် `.mcp.json` ထဲက tag ကို ပြောင်းပါ။ `/mcp` ထဲမှာ `plugin:documentation:github` အဖြစ် ပေါ်ပါတယ်။

<a id="usage"></a>

## အသုံးပြုပုံ

<a id="generate-api-documentation"></a>

### API Documentation ထုတ်ခြင်း
```text
/documentation:generate-api-docs
```

<a id="create-readme"></a>

### README ဖန်တီးခြင်း
```text
/documentation:generate-readme
```

<a id="sync-documentation"></a>

### Documentation Sync လုပ်ခြင်း
```text
/documentation:sync-docs
```

<a id="validate-documentation"></a>

### Documentation Validate လုပ်ခြင်း
```text
/documentation:validate-docs
```

<a id="requirements"></a>

## လိုအပ်ချက်တွေ

- Claude Code 2.1+
- Docker နဲ့ GitHub personal access token (GitHub MCP server အတွက်ပါ၊ မထည့်လည်း ရပါတယ်)

<a id="example-workflow"></a>

## Workflow နမူနာ

```text
User: /documentation:generate-api-docs

Claude:
1. Scans all API endpoints in /src/api/
2. Delegates to api-documenter subagent
3. Extracts function signatures and JSDoc
4. Organizes by module/endpoint
5. Uses api-endpoint.md template
6. Generates comprehensive markdown docs
7. Includes curl, JavaScript, and Python examples

Result:
✅ API documentation generated
📄 Files created:
   - docs/api/users.md
   - docs/api/auth.md
   - docs/api/products.md
📊 Coverage: 23/23 endpoints documented
```

<a id="templates-usage"></a>

## Template အသုံးပြုပုံ

### API Endpoint Template
REST API endpoint တွေကို နမူနာအပြည့်အစုံနဲ့ document လုပ်ဖို့ သုံးပါ။

### Function Documentation Template
Function/method တစ်ခုချင်းစီကို document လုပ်ဖို့ သုံးပါ။

### ADR Template
Architecture ဆိုင်ရာ ဆုံးဖြတ်ချက်တွေကို document လုပ်ဖို့ သုံးပါ။

## Configuration

Documentation sync လုပ်ဖို့ GitHub token ကို setup လုပ်ပါ:
```bash
export GITHUB_TOKEN="your_github_token"
```

`.mcp.json` က အဲဒီ token ကို server ဖတ်တဲ့ variable ဖြစ်တဲ့ `GITHUB_PERSONAL_ACCESS_TOKEN` အဖြစ် server ဆီ ပေးပို့ပါတယ်။ `plugin:documentation:github` ချိတ်ဆက်ထားပြီလား စစ်ဖို့ `/mcp` ကို run ပါ။ Token မရှိရင်လည်း command တွေက local file တွေပေါ်မှာ အလုပ်လုပ်ပါသေးတယ်။

<a id="best-practices"></a>

## Best Practice တွေ

- Documentation ကို code နားမှာ ထားပါ
- Code ပြောင်းတိုင်း doc တွေကို update လုပ်ပါ
- လက်တွေ့သုံးလို့ရတဲ့ နမူနာတွေ ထည့်ပါ
- ပုံမှန် validate လုပ်ပါ
- တစ်ပုံစံတည်း ဖြစ်အောင် template တွေကို သုံးပါ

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
