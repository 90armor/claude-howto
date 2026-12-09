<!-- i18n-source: 01-slash-commands/README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="slash-commands"></a>

# Slash Command တွေ

<a id="overview"></a>

## အကျဉ်းချုပ်

Slash command တွေဆိုတာ interactive session အတွင်းမှာ Claude ရဲ့ အပြုအမူကို ထိန်းချုပ်ပေးတဲ့ shortcut တွေ ဖြစ်ပါတယ်။ အမျိုးအစား အများအပြား ရှိပါတယ်:

- **Built-in command တွေ**: Claude Code က ပေးထားတာပါ (`/help`, `/clear`, `/model`)
- **Skill တွေ**: `SKILL.md` file အဖြစ် user ကိုယ်တိုင် ဖန်တီးထားတဲ့ command တွေ (`/optimize`, `/pr`)
- **Plugin command တွေ**: Install လုပ်ထားတဲ့ plugin တွေက လာတဲ့ command တွေ (`/frontend-design:frontend-design`)
- **MCP prompt တွေ**: MCP server တွေက လာတဲ့ command တွေ (`/mcp__github__list_prs`)

> **မှတ်ချက်**: Custom slash command တွေကို skill တွေထဲ ပေါင်းထည့်လိုက်ပါပြီ။ `.claude/commands/` ထဲက file တွေ အလုပ်လုပ်ဆဲပါ၊ ဒါပေမဲ့ အခု အကြံပြုထားတဲ့နည်းက skill (`.claude/skills/`) တွေ ဖြစ်ပါတယ်။ နှစ်မျိုးလုံးက `/command-name` shortcut တွေကို ဖန်တီးပေးပါတယ်။ Reference အပြည့်အစုံအတွက် [Skills Guide](../../03-skills/) ကို ကြည့်ပါ။

<a id="built-in-commands-reference"></a>

## Built-in command တွေရဲ့ reference

Built-in command တွေဆိုတာ အသုံးများတဲ့ လုပ်ဆောင်ချက်တွေအတွက် shortcut တွေ ဖြစ်ပါတယ်။ **Built-in command 60+** နဲ့ **bundled skill 20 ခုလောက်** (တချို့က feature-gated) သုံးလို့ရပါတယ်။ စာရင်းအပြည့်အစုံ ကြည့်ဖို့ Claude Code မှာ `/` ကို ရိုက်ပါ၊ ဒါမှမဟုတ် filter လုပ်ဖို့ `/` နောက်မှာ စာလုံးတချို့ ဆက်ရိုက်ပါ။

> **မှတ်ချက်**: v2.1.236 ကစပြီး စာလုံးပေါင်းမှားနေတဲ့ slash command ပေါ်မှာ — ဒါမှမဟုတ် လက်ရှိ session မှာ မရနိုင်တဲ့ command ပေါ်မှာ — Enter နှိပ်ရင် အနီးစပ်ဆုံး fuzzy match ကို တိတ်တိတ်လေး run မပေးတော့ဘဲ error ပြပါတယ်။ အဓိပ္ပာယ် တစ်မျိုးတည်းထွက်တဲ့ prefix တွေနဲ့ သတ်မှတ်ထားတဲ့ alias တွေကတော့ အရင်လိုပဲ run ပါတယ်။

| Command | ရည်ရွယ်ချက် |
|---------|---------|
| `/add-dir <path>` | Working directory ထည့်ပါတယ် |
| `/advisor [model\|off]` | Advisor ကို configure လုပ်ပါတယ်။ Interactive dialog အဖြစ် ပွင့်လာပါတယ်။ Desktop app၊ Remote Control နဲ့ headless (`-p` / Agent SDK) session တွေမှာတော့ text ပုံစံကို လက်ခံပါတယ် — `/advisor` တစ်ခုတည်း၊ `/advisor <model>` ဒါမှမဟုတ် `/advisor off` (v2.1.260+) |
| `/agents` | အလုပ်လုပ်တဲ့ command မဟုတ်တော့ပါဘူး: interactive wizard ကို v2.1.198 မှာ ဖယ်ရှားခဲ့ပြီး v2.1.281 ကစပြီး `/agents` က `/` menu နဲ့ `/help` မှာ မပေါ်တော့ပါဘူး — ရိုက်ထည့်ရင် wizard ဘယ်ရောက်သွားလဲဆိုတာကိုပဲ ရှင်းပြပါတယ်။ Subagent တွေကို ဖန်တီးဖို့ ဒါမှမဟုတ် စီမံဖို့ Claude ကို ပြောပါ၊ ဒါမှမဟုတ် `.claude/agents/` file တွေကို တိုက်ရိုက် ပြင်ပါ |
| `/artifacts` | ကိုယ်ပိုင်တဲ့ ဒါမှမဟုတ် ကိုယ့်ကို share ထားတဲ့ artifact တွေကို စာရင်းပြပြီး တစ်ခုကို session ထဲ ချိတ်ထည့်တာ၊ browser မှာ ဖွင့်တာ ဒါမှမဟုတ် link ကို copy ကူးတာ လုပ်နိုင်ပါတယ် (v2.1.208+)။ `d` နဲ့ ဖျက်ရင် အတည်ပြုခိုင်းပါတယ်: 1 ဒါမှမဟုတ် Enter က ဆက်ထားပြီး 2 က ဖျက်ပါတယ်၊ Esc က cancel လုပ်ပါတယ် (v2.1.305) |
| `/auto-mode-setup` | Project နဲ့ မကြာသေးခင်က session တွေကနေ `autoMode.environment` entry တွေကို draft လုပ်ပေးပါတယ်၊ draft ကို review လုပ်ပြီး user settings ထဲ save လုပ်ပါ။ Pro/Max/Ultra/Team: v2.1.228+ (native Windows မှာ v2.1.233+)၊ Enterprise ဒါမှမဟုတ် Console API key: v2.1.283+။ v2.1.304 ကစပြီး Bedrock၊ Vertex၊ Foundry၊ Claude apps gateway နဲ့ telemetry-off session တွေမှာလည်း သုံးလို့ရပါတယ် |
| `/branch [name]` | ဒီအချိန်အထိ conversation ရဲ့ copy တစ်ခုထဲကို ပြောင်းဝင်ပြီး မူရင်းကို ထိန်းထားပါတယ် (`/resume` နဲ့ မူရင်းကို ပြန်သွားပါ) |
| `/fork [prompt]` | လက်ရှိ conversation ကို **background session** အသစ်တစ်ခုထဲ copy ကူးပြီး ဒီမှာ ဆက်အလုပ်လုပ်ပါတယ်။ အဲဒီအချိန်ကစပြီး နှစ်ခုက တစ်ခုနဲ့တစ်ခု မသက်ဆိုင်တော့ဘဲ copy က `claude agents` ထဲမှာ ကိုယ်ပိုင် row ရပါတယ် (v2.1.212+)။ Copy က နေရာမှာတင် တိုက်ရိုက်ပြင်တဲ့အခါကလွဲရင် code မပြောင်းခင် ကိုယ်ပိုင် worktree တစ်ခု ဖန်တီးဖို့ Claude Code က ညွှန်ကြားပါတယ် (isolation instruction အတွက် v2.1.221+ လိုပါတယ်) |
| `/subtask <task>` | Conversation တစ်ခုလုံးကို အမွေဆက်ခံတဲ့ **forked subagent** တစ်ခုကို spawn လုပ်ပြီး ကိုယ်ဆက်အလုပ်လုပ်နေချိန်မှာ task ကို လုပ်ခိုင်းပါတယ်။ ပြီးသွားတဲ့အခါ ရလဒ်က ဒီ conversation ဆီ ပြန်ရောက်လာပါတယ် (v2.1.212+) |
| `/btw [question]` | Claude က main task ကို လုပ်နေတုန်း ခဏတာ ဘေးမေးခွန်း မေးပါတယ်၊ main conversation context ကို မရှုပ်စေပါဘူး။ `/btw` တစ်ခုတည်းဆိုရင် နောက်ဆုံးမေးခဲ့တဲ့ ဘေးမေးခွန်းကို ပြန်ဖွင့်ပါတယ် (v2.1.212+) |
| `/cd <path>` | Prompt cache မပျက်စေဘဲ session ကို working directory အသစ်ဆီ ရွှေ့ပါတယ် (v2.1.169 မှာ ထည့်ခဲ့) |
| `/chrome` | Chrome browser integration ကို configure လုပ်ပါတယ် |
| `/clear` | Conversation ကို ရှင်းလင်းပါတယ် (alias: `/reset`, `/new`) |
| `/color [color\|default]` | Prompt bar အရောင်ကို သတ်မှတ်ပါတယ်။ `/color` တစ်ခုတည်း (argument မပါ) ဆိုရင် session အရောင်ကို ကျပန်းရွေးပေးပါတယ် (v2.1.128+)၊ တိတိကျကျ သတ်မှတ်ချင်ရင် အရောင်နာမည် ဒါမှမဟုတ် hex ကို ထည့်ပါ။ |
| `/compact [instructions]` | ထည့်ချင်မှထည့်ရတဲ့ focus instruction တွေနဲ့ conversation ကို compact လုပ်ပါတယ်။ Compact မအောင်မြင်ရင် ဘာမှမလုပ်ဘဲ တိတ်နေတာမျိုး မဟုတ်တော့ဘဲ UI မှာ error အဖြစ် ပြပါတယ် (v2.1.216) |
| `/config` | Settings ကို ဖွင့်ပါတယ် (alias: `/settings`) |
| `/context` | Context usage ကို အရောင်ပါတဲ့ grid အဖြစ် မြင်သာအောင် ပြပါတယ်။ Usage က context window limit ကို ကျော်နေရင် သတိပေးချက်ကို ရှင်းရှင်းလင်းလင်း ပြပါတယ် (v2.1.216)။ v2.1.319 ကစပြီး Claude က grid ကို မဖတ်ဘဲ ဇယားကိုပဲ ဖတ်ပြီး terminal မှာ အဲဒီဇယားက တိုတိုပဲ ရှိနေပါတယ်: list တစ်ခုချင်းစီမှာ အကြီးဆုံး row 10 ခုပဲ ထားပြီး on demand load လုပ်တဲ့ MCP tool တွေက မခေါ်သုံးမချင်း server တစ်ခုကို row တစ်ခုပဲ မျှသုံးပါတယ်။ |
| `/copy [N]` | Assistant ရဲ့ အဖြေကို clipboard ထဲ copy ကူးပါတယ်၊ `w` က file ထဲ ရေးပါတယ် |
| `/cost` | `/usage` အတွက် typing-shortcut alias — cost tab ကို ဖွင့်ပါတယ် (v2.1.118+) |
| `/desktop` | Desktop app မှာ ဆက်လုပ်ပါတယ် (alias: `/app`) |
| `/diff` | Commit မလုပ်ရသေးတဲ့ ပြောင်းလဲမှုတွေအတွက် interactive diff viewer ပါ။ Fullscreen rendering မှာတော့ conversation ဘေးမှာ diff panel တစ်ခု ဖွင့်ပေးပြီး ကိုယ်ဆက်အလုပ်လုပ်နေချိန်မှာ ပွင့်နေပါတယ် — ပြောင်းထားတဲ့ file တွေကို ထည့်/ဖယ်ထားတဲ့ line အရေအတွက်နဲ့ စာရင်းပြပြီး Claude က file ပြင်တိုင်း ဒါမှမဟုတ် shell command run တိုင်း refresh လုပ်ပါတယ်၊ ပိတ်ဖို့ `/diff` ကို ထပ် run ပါ ဒါမှမဟုတ် `✕` ကို နှိပ်ပါ (v2.1.260+)။ Classic renderer ကတော့ prompt နေရာမှာ viewer ကို ဖွင့်ပါတယ် |
| `/doctor` | Installation ကျန်းမာရေးကို စစ်ဆေးပါတယ် — Claude အဖြေပြန်နေတုန်းမှာလည်း ဖွင့်လို့ရပါတယ်။ Bundled skill တစ်ခုဖြစ်ပြီး Claude က setup ကို စစ်ကာ ကိုယ်အတည်ပြုပြီးမှ apply လုပ်မယ့် fix တွေကို အကြံပြုပါတယ် (`claude doctor` က read-only diagnostics ကို run ပါတယ်)။ Pro၊ Max၊ Ultra၊ Team နဲ့ Enterprise plan တွေမှာ checkup က `/usage` အကြံပြုတဲ့ ပြောင်းလဲမှုတွေကိုလည်း အကြံပြုပါတယ် (v2.1.305၊ Remote Control ချိတ်ထားချိန်မှာ ကျော်ပါတယ်)။ `/doctor prompt-audit` (`/checkup prompt-audit` လည်း ရပါတယ်) က CLAUDE.md file တွေ၊ skill တွေ၊ agent တွေနဲ့ command တွေမှာ model အဟောင်းတွေအတွက် ရေးထားတဲ့ prompting pattern တွေကို audit လုပ်ပါတယ် (v2.1.283) |
| `/effort [low\|medium\|high\|xhigh\|max\|auto\|ultracode [on\|off]]` | Interactive arrow-key slider နဲ့ effort level ကို သတ်မှတ်ပါတယ်။ Level တွေ: `low` → `medium` → `high` → `xhigh` (v2.1.111 မှာ အသစ်) → `max`။ Default က Opus 5.5 (v2.1.280 ကစပြီး default model)၊ Sonnet 5.5၊ Haiku 5.5 နဲ့ Fable 5.2 မှာ `medium`၊ Fable 5.1၊ Fable 5၊ Opus 5၊ Sonnet 5 နဲ့ Opus 4.8 မှာ `high`၊ Opus 4.7 မှာ `xhigh` ဖြစ်ပါတယ်။ `xhigh` အတွက် Fable 5.2၊ Fable 5.1၊ Fable 5၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 ဒါမှမဟုတ် Opus 4.7 လိုပါတယ်။ `max` က Fable 5.2၊ Fable 5.1၊ Fable 5၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7/4.6 နဲ့ Sonnet 4.6 မှာ အလုပ်လုပ်ပါတယ်။ `/effort` က model အလိုက် မဖြစ်ခင်က save ထားခဲ့တဲ့ level ဟာ Opus 5.5 လို အသစ်ထွက်တဲ့ model တွေမှာ မသက်ရောက်ပါဘူး (v2.1.280)။ Slider မှာ **Ultracode** toggle လည်း ပါပါတယ် (Tab ဒါမှမဟုတ် `/effort ultracode [on\|off]`) — ဒါက model effort level မဟုတ်ပါဘူး: session run နေတဲ့ effort level ဘာပဲဖြစ်ဖြစ် Claude က dynamic workflow တွေကို စီစဉ်ဆောင်ရွက်စေပါတယ်။ v2.1.284 ကစပြီး `xhigh` ကို အတင်းမသတ်မှတ်တော့ဘဲ level ပြောင်းရင်လည်း ဖွင့်ထားဆဲ ဖြစ်ပါတယ်။ `/effort ultracode` က session တစ်ခုလုံး ခံပြီး `ultracode` setting က အမြဲတမ်း ဖြစ်စေပါတယ်။ Claude အလုပ်လုပ်နေတုန်း run ရင် level အသစ်က နောက် message ကစပြီး သက်ရောက်ပါတယ်။ လက်ရှိ turn အတွင်းမှာပဲ ပြောင်းချင်ရင် Claude က tool call တွေ run နေတုန်း message တစ်ခု (ဥပမာ `keep going`) ကို queue ထည့်ပါ |
| `/exit` | REPL ကနေ ထွက်ပါတယ် (alias: `/quit`) |
| `/export [filename]` | လက်ရှိ conversation ကို file ဒါမှမဟုတ် clipboard ထဲ export လုပ်ပါတယ် |
| `/usage-credits` | Rate limit တွေအတွက် extra usage ကို configure လုပ်ပါတယ် (v2.1.144 မှာ `/extra-usage` ကနေ နာမည်ပြောင်းခဲ့ပြီး `/extra-usage` က alias အဖြစ် အလုပ်လုပ်ဆဲပါ) |
| `/fast [on\|off]` | Fast mode ကို အဖွင့်အပိတ်လုပ်ပါတယ်။ Fable 5.2 (v2.1.321+)၊ Opus 5.5 (v2.1.280 ကစပြီး fast-mode default)၊ Opus 5 နဲ့ Opus 4.8 တွေမှာ သက်ရောက်ပါတယ်။ Opus 4.8 ပေါ်က fast mode ကို October 30, 2026 ကစပြီး deprecate လုပ်ထားပြီး November 30, 2026 မှာ ဖယ်ရှားပါမယ်။ အဲဒီနောက်မှာ Opus 4.8 ပေါ်က fast request တွေဟာ standard speed ကို ပြန်မပြောင်းတော့ဘဲ error ပြန်ပေးမှာမို့ မြန်နှုန်းကို ဆက်ရချင်ရင် Opus 5.5 ကို ပြောင်းပါ (v2.1.316) |
| `/feedback` | Feedback ပေးပို့ပါတယ်။ v2.1.141 ကစပြီး မကြာသေးခင်က session တွေ (နောက်ဆုံး 24h ဒါမှမဟုတ် 7d) ကို ပူးတွဲနိုင်တာမို့ session တစ်ခုထက်ပိုတဲ့ report တွေမှာ context ပါလာပါတယ်။ v2.1.178 အရ `/bug` ကို မပို့ခင် description ထည့်ဖို့ လိုပါတယ်။ |
| `/focus` | Focus view ကို အဖွင့်အပိတ်လုပ်ပါတယ် (v2.1.110 မှာ ထည့်ခဲ့ပြီး focus toggle အတွက် `Ctrl+O` ကို အစားထိုးပါတယ်) |
| `/goal <statement>` | Session အဆင့် ပြီးဆုံးမှု condition တစ်ခုကို register လုပ်ပါတယ်၊ goal ပြည့်တဲ့အထိ Claude က ဆက်အလုပ်လုပ်ပါတယ်။ `/goal clear` က အဲဒါကို ဖယ်ရှားပါတယ်။ Active goal က status line မှာ ပေါ်ပြီး ကုန်သွားတဲ့အချိန်၊ turn အရေအတွက်နဲ့ token usage ကို ပြတဲ့ live overlay panel ပါပါတယ် (v2.1.139 မှာ ထည့်ခဲ့)။ |
| `/help` | Help ကို ပြပါတယ် |
| `/hooks` | Hook configuration တွေကို ကြည့်ပါတယ် |
| `/ide` | IDE integration တွေကို စီမံပါတယ်။ v2.1.318 ကစပြီး IDE ရဲ့ integrated terminal ထဲမှာ `claude` ကို စတင်ရင် IDE extension ကို install ဒါမှမဟုတ် update မလုပ်တော့ပါဘူး: editor ရဲ့ extensions view ကနေ install လုပ်ပါ (ဒါမှမဟုတ် အပြင်က terminal ကနေ `/ide` ကို run ပါ)။ Install မလုပ်ရသေးခင်မှာ `/ide` က "No available IDEs detected" လို့ report လုပ်ပါတယ်။ |
| `/init` | `CLAUDE.md` ကို initialize လုပ်ပါတယ်။ Interactive flow အတွက် `CLAUDE_CODE_NEW_INIT=1` ကို set လုပ်ပါ |
| `/insights` | Session analysis report ကို ထုတ်ပေးပါတယ် |
| `/install-github-app` | GitHub Actions app ကို setup လုပ်ပါတယ် |
| `/install-slack-app` | Slack app ကို install လုပ်ပါတယ် |
| `/keybindings` | Keybindings configuration ကို ဖွင့်ပါတယ် |
| `/fewer-permission-prompts` | မကြာသေးခင်က Bash/MCP tool call တွေကို analyze လုပ်ပြီး permission prompt တွေ လျှော့ချဖို့ ဦးစားပေးအစီအစဉ်နဲ့ allowlist ကို `.claude/settings.json` ထဲ ထည့်ပါတယ် (v2.1.111 မှာ ထည့်ခဲ့) |
| `/login` | Anthropic account ပြောင်းပါတယ် |
| `/logout` | Anthropic account ကနေ sign out လုပ်ပါတယ် |
| `/mcp` | MCP server တွေနဲ့ OAuth ကို စီမံပါတယ် |
| `/memory` | `CLAUDE.md` ကို ပြင်ပြီး auto-memory ကို အဖွင့်အပိတ်လုပ်ပါတယ် |
| `/mobile` | Mobile app အတွက် QR code (alias: `/ios`, `/android`) |
| `/model [model]` | Model ကို ရွေးပြီး effort အတွက် ဘယ်/ညာ arrow ကို သုံးပါတယ်။ v2.1.153 ကစပြီး ရွေးချယ်မှုကို session အသစ်တွေအတွက် **default အဖြစ် save လုပ်ပါတယ်** (IDE နဲ့ ကိုက်ညီအောင်)၊ လက်ရှိ session မှာပဲ သုံးချင်ရင် ရွေးပြီးနောက် `s` ကို နှိပ်ပါ။ (Keybinding `modelPicker:setAsDefault` ကို `modelPicker:thisSessionOnly` လို့ နာမည်ပြောင်းခဲ့ပြီး `d` action အဟောင်းက အခု `s` ဖြစ်သွားပါပြီ။) v2.1.219 ကစပြီး picker က ပေါင်းထားတဲ့ Opus row ကို "Opus (1M context)" လို့ ပြခဲ့ပါတယ်။ v2.1.283 မှာ Opus က 1M window ရှိပြီးသား Opus row နဲ့ Default row တွေကနေ အဲဒီ label ကို ဖြုတ်လိုက်ပါတယ် (window က မပြောင်းပါဘူး)။ v2.1.319 ကစပြီး model အဟောင်းတွေကို **More models** row အောက်မှာ စုထားပါတယ်။ v2.1.321 ကစပြီး အဲဒါက တခြား row အားလုံးရဲ့ အောက်မှာ နံပါတ်မပါတဲ့ row ဖြစ်လို့ ဖွင့်လိုက်ရင် ကျန်တဲ့ row တွေ နံပါတ်ပြန်မစီပါဘူး။ |
| `/output-style [name]` | Output style တွေကို စာရင်းပြပြီး ပြောင်းပါတယ် (v2.1.91 မှာ ဖယ်ရှားခဲ့ပြီးနောက် v2.1.269 မှာ ပြန်ထည့်ခဲ့)။ Argument မပါရင် style တွေကို စာရင်းပြပြီး လက်ရှိ style ကို အမှတ်အသားပြပါတယ်။ Headless နဲ့ Remote Control session တွေမှာ အလုပ်လုပ်ပြီး ရွေးချယ်မှုကို `.claude/settings.local.json` ထဲ save လုပ်ပါတယ် |
| `/passes` | Claude Code ကို အခမဲ့ တစ်ပတ် share လုပ်ပါတယ် |
| `/permissions` | Permission တွေကို ကြည့်/update လုပ်ပါတယ် (alias: `/allowed-tools`) |
| `/plan [description]` | Plan mode ထဲ ဝင်ပါတယ် |
| `/plugin` | Plugin တွေကို စီမံပါတယ် |
| `/proactive` | `/loop` အတွက် alias (v2.1.105 မှာ ထည့်ခဲ့) |
| `/powerup` | Animated demo ပါတဲ့ interactive lesson တွေကနေ feature တွေကို လေ့လာပါတယ် |
| `/privacy-settings` | Privacy settings (Pro/Max/Ultra ပဲ) |
| `/release-notes` | Changelog ကို ကြည့်ပါတယ် |
| `/recap` | Session ဆီ ပြန်လာတဲ့အခါ session recap / အနှစ်ချုပ်ကို ပြပါတယ် (v2.1.108 မှာ ထည့်ခဲ့) |
| `/reload-plugins` | Active plugin တွေကို reload လုပ်ပါတယ်။ v2.1.221 ကစပြီး install အများစုက ချက်ချင်း activate ဖြစ်တာမို့ install summary က `Run /reload-plugins to activate.` လို့ ပြောမှပဲ ဒါကို လိုပါတယ်။ v2.1.260 ကစပြီး headless session တွေမှာ သုံးလို့ရတာမို့ Claude Code Desktop နဲ့ SDK command list တွေမှာလည်း ပေါ်ပါတယ် |
| `/reload-skills` | Session ကို restart မလုပ်ဘဲ skill directory တွေကို ပြန် scan လုပ်ပါတယ် (v2.1.152 မှာ ထည့်ခဲ့)။ v2.1.304 ကစပြီး skill အသစ် ဒါမှမဟုတ် ပြောင်းထားတဲ့ skill တွေကိုပဲ Claude ဆီ ပို့ပါတယ်။ Compaction က skill list ကို ကိုယ်တိုင် ပြန်ပို့ပေးတာမို့ compact လုပ်ပြီးနောက် `/reload-skills` မလိုတော့ပါဘူး |
| `/remote-control` | claude.ai ကနေ remote control လုပ်ပါတယ် (alias: `/rc`) |
| `/remote-env` | Default remote environment ကို configure လုပ်ပါတယ် |
| `/rename [name]` | Session ကို နာမည်ပြောင်းပါတယ် |
| `/restart` | Install လုပ်ထားတဲ့ update ကို apply လုပ်ဖို့ Claude Code ကို restart လုပ်ပြီး ဒီ session ကို resume လုပ်ပါတယ်။ Update install ပြီးနောက် footer မှာ ပေါ်လာတဲ့အခါ run ပါ။ Pro၊ Max ဒါမှမဟုတ် Ultra plan နဲ့ macOS ဒါမှမဟုတ် Linux ပေါ်က native install (WSL မဟုတ်) လိုပါတယ်။ v2.1.288+ (alias: `/update`) |
| `/resume [session]` | Conversation ကို resume လုပ်ပါတယ် (alias: `/continue`) |
| `/review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [pr#\|branch\|path]` | `/code-review` ရဲ့ alias (v2.1.223): လက်ရှိ diff ကို ဒါမှမဟုတ် ကိုယ်ထည့်ပေးတဲ့ PR နံပါတ်၊ branch ဒါမှမဟုတ် path ကို review လုပ်ပါတယ် — ဥပမာ `/review 1234`။ Effort level နဲ့ flag တွေကို အတူတူပဲ လက်ခံပါတယ်။ Level မပေးရင် နောက်ဆုံးရိုက်ခဲ့တဲ့ `low`–`max` level ကို ပြန်သုံးပါတယ် |
| `/rewind` | Conversation နဲ့/ဒါမှမဟုတ် code ကို rewind လုပ်ပါတယ် (alias: `/checkpoint`, `/undo`) |
| `/sandbox` | Sandbox mode ကို အဖွင့်အပိတ်လုပ်ပါတယ် |
| `/schedule [description]` | Cloud scheduled task တွေ (အရင်က routines) ကို ဖန်တီး၊ update၊ စာရင်းပြ ဒါမှမဟုတ် run ပါတယ်။ Alias: `/routines` |
| `/scroll-speed` | Fullscreen mode မှာ mouse-wheel scroll speed ကို ချိန်ညှိဖို့ interactive dialog ကို ဖွင့်ပါတယ်: ←/→ နဲ့ ချိန်ညှိပါ၊ `r` နဲ့ reset လုပ်ပါ၊ Enter နဲ့ save ပါ။ `~/.claude/settings.json` ထဲ save လုပ်ပါတယ် (v2.1.139 မှာ ထည့်ခဲ့)။ |
| `/security-review` | Branch ကို security vulnerability တွေအတွက် analyze လုပ်ပါတယ် |
| `/skill-doctor` | Load လုပ်ထားတဲ့ skill တွေထဲက ဘယ်ဟာတွေ မသုံးဖြစ်လဲ၊ တစ်ခုချင်းစီက context ဘယ်လောက်ကုန်လဲ ပြပေးတာမို့ ဘယ်ဟာတွေ ပိတ်မလဲ ဆုံးဖြတ်နိုင်ပါတယ်။ Report က `/plugin` manager ရဲ့ **Stats** tab မှာ ပွင့်ပါတယ်၊ non-interactive `-p` mode မှာတော့ text အဖြစ် print ထုတ်ပါတယ်။ Remote Control ကနေဆိုရင် `Skill usage reports are not available on this connection.` လို့ ပြန်ဖြေပါတယ် — session ကို host လုပ်ထားတဲ့ စက်ပေါ်က terminal မှာ run ပါ (v2.1.252+ လိုပါတယ်) |
| `/skills` | သုံးလို့ရတဲ့ skill တွေကို စာရင်းပြပါတယ် |
| `/stats` | `/usage` အတွက် typing-shortcut alias — stats tab (နေ့စဉ် usage၊ session တွေ၊ streak တွေ) ကို ဖွင့်ပါတယ် (v2.1.118+) |
| `/stickers` | Claude Code sticker ရနိုင်မလား စစ်ပါတယ် |
| `/status` | Version၊ model၊ account နဲ့ `background job · attached`၊ `background job · unattended` ဒါမှမဟုတ် `interactive` လို့ ပြတဲ့ `Session kind` row ကို ပြပါတယ် (row ကို v2.1.221 မှာ ထည့်ခဲ့)။ Claude အဖြေပြန်နေတုန်းမှာလည်း ဖွင့်လို့ရပါတယ် |
| `/statusline` | Status line ကို configure လုပ်ပါတယ် |
| `/tasks` | Background task တွေကို စာရင်းပြ/စီမံပါတယ်။ v2.1.319 ကစပြီး **Earlier in this session** row က ပြီးသွားတဲ့ subagent တွေကို စာရင်းပြတာမို့ list ကနေ ထွက်သွားပြီးနောက် ဒါမှမဟုတ် restart လုပ်ပြီးနောက်မှာတောင် တစ်ခုကို ပြန်ဖွင့်ပြီး message ပို့နိုင်ပါတယ်။ |
| `/team-onboarding` | နောက်ဆုံး 30 ရက်အတွင်းက Claude Code session တွေ၊ command တွေနဲ့ MCP usage ကနေ teammate ramp-up guide ကို ထုတ်ပေးပါတယ်။ Team နဲ့ Enterprise plan တွေမှာ share link လည်း ပြန်ပေးပါတယ် (v2.1.101 မှာ အသစ်) |
| `/teleport` | Claude Code on the web session ကို ဒီ terminal မှာ resume လုပ်ပါတယ်၊ web session တွေရဲ့ picker ကို ဖွင့်ပါတယ် (alias: `/tp`)။ claude.ai subscription လိုပါတယ် |
| `/terminal-setup` | Terminal keybinding တွေကို configure လုပ်ပါတယ် |
| `/theme` | Theme picker ကို ဖွင့်ပါတယ် / custom theme တွေကို စီမံပါတယ် (v2.1.118)။ Custom theme တွေကို `~/.claude/themes/<name>.json` ထဲမှာ JSON နဲ့ သတ်မှတ်ပါ |
| `/tui [default\|fullscreen]` | Terminal UI renderer ကို သတ်မှတ်ပြီး (`fullscreen` က flicker မရှိတဲ့ rendering ပေးပါတယ်) အဲဒီ renderer နဲ့ ပြန်ဖွင့်ပါတယ်။ `/tui` တစ်ခုတည်းဆိုရင် လက်ရှိ renderer ကို print ထုတ်ပါတယ် (v2.1.110 မှာ ထည့်ခဲ့) |
| `/ultrareview` | Cloud-based multi-agent code review အပြည့်အစုံ (v2.1.111 မှာ ထည့်ခဲ့)။ အခု ပိုသုံးစေချင်တဲ့ ခေါ်ပုံက `/code-review ultra` ဖြစ်ပြီး `/ultrareview` က alias အဖြစ် ကျန်နေပါတယ်။ Pro၊ Max နဲ့ Ultra မှာ အခမဲ့ run 3 ကြိမ် ပါပြီး အဲဒီနောက် usage credit လိုပါတယ် |
| `/upgrade` | ပိုမြင့်တဲ့ plan tier အတွက် upgrade page ကို ဖွင့်ပါတယ် |
| `/usage` | Canonical usage dashboard (v2.1.118) — plan usage limit၊ rate limit၊ cost နဲ့ နေ့စဉ် session stats တွေကို ပေါင်းပြပါတယ်။ `/cost` နဲ့ `/stats` က သီးခြား tab တွေကို ဖွင့်ပေးတဲ့ typing-shortcut alias တွေ ဖြစ်ပါတယ်။ Max effort၊ workflow တွေ၊ always-on context နဲ့ ကြီးမားတဲ့ tool result တွေအကြောင်း သတိပေးပါတယ် (v2.1.299)။ v2.1.305 ကစပြီး သတိပေးချက်တိုင်းက line တစ်ကြောင်းတည်းနဲ့ ပြင်လို့ရတဲ့ fix ဖြစ်ပြီး `f` ကို နှိပ်ရင် Claude Code လုပ်ပေးနိုင်တဲ့ fix တွေကို apply လုပ်ပါတယ် |
| `/voice` | Push-to-talk voice dictation ကို အဖွင့်အပိတ်လုပ်ပါတယ် |
| `/workflows` | Run နေတဲ့ dynamic workflow run တွေနဲ့ ပြီးသွားတဲ့ run တွေကို ကြည့်ပါတယ် (v2.1.154 မှာ ထည့်ခဲ့)။ [Dynamic Workflows](../../09-advanced-features/README.md#dynamic-workflows) ကို ကြည့်ပါ |

> **`/cd` ဘာကြောင့် အရေးကြီးလဲ:** အရင်က directory ပြောင်းရင် cache warmth ပျောက်သွားခဲ့ပါတယ် (နောက် turn ကို ပိုနှေးပြီး ပိုကုန်ကျစေပါတယ်)၊ `/cd` ကတော့ ပြောင်းတဲ့အခါ prompt cache ကို ထိန်းထားပေးပါတယ်။

<a id="bundled-skills"></a>

### Bundled skill တွေ

ဒီ skill တွေက Claude Code နဲ့အတူ ပါလာပြီး slash command တွေလိုပဲ ခေါ်သုံးပါတယ်:

| Skill | ရည်ရွယ်ချက် |
|-------|---------|
| `/batch <instruction>` | Worktree တွေကို သုံးပြီး အကြီးစား parallel ပြောင်းလဲမှုတွေကို စီစဉ်ဆောင်ရွက်ပါတယ် |
| `/claude-api` | Project language အတွက် Claude API reference ကို load လုပ်ပါတယ်။ Subcommand တွေထဲမှာ `api-version` (code ကို API version အသစ်ဆီ ရွှေ့ပါတယ်၊ v2.1.307+)၊ `managed-agents-secure` (Managed Agent တစ်ခုရဲ့ settings ကို audit လုပ်ပါတယ်၊ v2.1.304+) နဲ့ `latency-optimize` (Claude API code က လူတွေကို ဘယ်နေရာမှာ စောင့်ခိုင်းနေလဲ ရှာပြီး ပိုမြန်တဲ့ settings တွေကို eval နဲ့ စမ်းကြည့်ပါတယ်၊ v2.1.319+) ပါပါတယ် |
| `/dataviz` | Run လို့ရတဲ့ color-palette validator ပါတဲ့ chart နဲ့ dashboard design လမ်းညွှန် (v2.1.198) |
| `/debug [description]` | Debug logging ကို ဖွင့်ပါတယ် |
| `/design [description]` | **Design canvas** တစ်ခု ဖန်တီးပါတယ် — artifact အဖြစ် publish လုပ်ပြီး code နဲ့မဟုတ်ဘဲ မြင်သာအောင် ပြုပြင်ရတဲ့ multi-artboard visual design (UI mockup၊ screen flow၊ landing page၊ poster)။ ထပ်ခါထပ်ခါ ပြင်ချင်တာက layout ဆိုရင် HTML ကို လက်နဲ့ရေးမယ့်အစား ဒါကို သုံးပါ။ v2.1.265+၊ artifact သုံးလို့ရတဲ့ session နဲ့ Design template ပါတဲ့ account လိုပါတယ်။ Bedrock၊ Vertex၊ Foundry ဒါမှမဟုတ် Claude Platform on AWS မှာ မရပါဘူး။ သီးသန့် Claude Design (claude.ai/design) ကို December 14, 2026 နောက်ဆုံးထားပြီး ပိတ်ပါမယ်။ `/design consent` နဲ့ `/design revoke` က Claude Design ကို Claude ဝင်သုံးခွင့် ပေးတာ ဒါမှမဟုတ် ပြန်ရုပ်သိမ်းတာ လုပ်ပါတယ်။ Claude က `/design consent` ကို run ခိုင်းရင် prompt မှာ ကိုယ်တိုင် ရိုက်ထည့်ပါ။ |
| `/loop [interval] [prompt]` | Prompt ကို interval အလိုက် ထပ်ခါထပ်ခါ run ပါတယ် |
| `/code-review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [--max-findings n\|all\|default] [pr#\|branch\|path]` | လက်ရှိ diff ကို — ဒါမှမဟုတ် ကိုယ်ထည့်ပေးတဲ့ PR နံပါတ်၊ branch ဒါမှမဟုတ် path ကို — correctness bug တွေအတွက် review လုပ်ပါတယ်။ Finding တွေကို apply လုပ်ဖို့ `--fix`၊ inline GitHub PR comment အဖြစ် post လုပ်ဖို့ `--comment`၊ ဒါမှမဟုတ် နက်နက်ရှိုင်းရှိုင်း cloud review run ဖို့ `ultra` ကို ထည့်ပါ။ `github.com` PR target ပေါ်မှာ `ultra` နဲ့ဆိုရင် `--post` က finding တွေကို PR ဆီ post လုပ်ဖို့ ကြိုရွေးထားပေးပါတယ်။ Effort level မပေးရင် review က နောက်ဆုံးရိုက်ခဲ့တဲ့ level ကို ပြန်သုံးပါတယ် (v2.1.223)။ မူလက v2.1.147 မှာ `/simplify` ကို ပေါင်းထည့်ခဲ့ပေမဲ့ `/simplify` က v2.1.154 မှာ သီးခြား command အဖြစ် ပြန်ရောက်လာပါတယ်။ ပုံမှန် limit ထက် finding ပိုများများ ဒါမှမဟုတ် ပိုနည်းနည်း report လုပ်ဖို့ `--max-findings <n>\|all` ကို ထည့်ပါ။ `--max-findings default` မထည့်မချင်း အဲဒီရွေးချယ်မှုကို ပြန်သုံးပါတယ် (v2.1.288) |
| `/simplify` | Cleanup သီးသန့် review (reuse / simplification / efficiency / altitude) ကို run ပြီး fix တွေကို apply လုပ်ပါတယ်။ Bug တွေကို **မရှာပါဘူး** — အဲဒါအတွက် `/code-review` ကို သုံးပါ။ ခဏတာ `/code-review --fix` ရဲ့ alias ဖြစ်ခဲ့ပြီး (v2.1.152) v2.1.154 မှာ cleanup သီးသန့် ဖြစ်လာပါတယ် |

<a id="deprecated-commands"></a>

### Deprecated command တွေ

| Command | အခြေအနေ |
|---------|--------|
| `/pr-comments` | v2.1.91 မှာ ဖယ်ရှားခဲ့ — PR comment တွေကြည့်ဖို့ Claude ကို တိုက်ရိုက်မေးပါ |
| `/vim` | v2.1.92 မှာ ဖယ်ရှားခဲ့ — /config → Editor mode ကို သုံးပါ |

<a id="recent-changes"></a>

### မကြာသေးခင်က ပြောင်းလဲမှုတွေ

- `/fork` နဲ့ `/subtask` က **v2.1.212** မှာ အခန်းကဏ္ဍ အပြန်အလှန် လဲလိုက်ပါတယ်။ `/fork` က အခု conversation ကို သီးခြား background session အသစ်ထဲ copy ကူးပါတယ်၊ အရင်က သူ့မှာရှိခဲ့တဲ့ forked-subagent အပြုအမူက `/subtask` command အသစ်ဆီ ရွှေ့သွားပါတယ်။ သမိုင်း: `/fork` က v2.1.77 ကနေ v2.1.161 အထိ `/branch` ရဲ့ alias ဖြစ်ခဲ့ပြီး v2.1.161 ကနေ v2.1.211 အထိ forked subagent ကို စတင်ခဲ့ပါတယ် (အခု `/subtask` လုပ်တဲ့အရာ)။ Agent view ကို ပိတ်ထားရင် `/subtask` ကို မသုံးနိုင်ဘဲ `/fork` က forked-subagent အပြုအမူကို ဆက်ထိန်းထားပါတယ်
- `/resume` (argument မပါ) က အရင် session တွေရဲ့ picker ကို ဖွင့်ပြီး — မြင်ရတဲ့ list ကနေ ဖယ်ထားတာတွေပါ အပါအဝင် — ရွေးလိုက်တဲ့ session ကို background session အဖြစ် resume လုပ်ပါတယ် (v2.1.212)
- Background မှာ run နေတဲ့ session ပေါ်မှာ `/resume` နဲ့ `claude --resume` ကို သုံးရင် ငြင်းမယ့်အစား အဲဒီ session ကို ဖွင့်ပေးပြီး `claude --resume <id> "prompt"` က prompt ကို နောက် turn အဖြစ် ပို့ပါတယ် (v2.1.285)
- `/output-style` ကို deprecate လုပ်ခဲ့ပြီး (v2.1.73) ဖယ်ရှားခဲ့ပါတယ် (v2.1.91)၊ ပြီးတော့ **v2.1.269 မှာ ပြန်ထည့်ခဲ့ပါတယ်** — v2.1.278 မှာ ပြန်အလုပ်လုပ်တဲ့ command ဖြစ်ပြီး headless နဲ့ Remote Control session တွေမှာ အလုပ်လုပ်ပါတယ်။ Output style တွေကို `/config` → Output style ဒါမှမဟုတ် `outputStyle` setting ကနေလည်း ဆက်သုံးလို့ရပါတယ်။ Built-in style တွေက Default၊ Proactive၊ Explanatory၊ Learning နဲ့ Concise (v2.1.237 မှာ ထည့်ခဲ့) ဖြစ်ပါတယ်
- `/review` က `/code-review` ရဲ့ alias အပြည့်အဝ ဖြစ်လာပါတယ် — target၊ effort level နဲ့ flag တွေ အတူတူပါပဲ (v2.1.223)။ သမိုင်း: PR သီးသန့်အဖြစ် ရှိနေဆဲမှာ v2.1.186 မှာ `/code-review medium` engine ပေါ်ကို ပထမဆုံး ရွှေ့ခဲ့ပါတယ်
- `/effort` command ထည့်ခဲ့ပါတယ်၊ `max` level ကို Opus 4.6+ မှာ သုံးလို့ရပါတယ် (မူလက Opus 4.6 သီးသန့်)
- Push-to-talk voice dictation အတွက် `/voice` command ထည့်ခဲ့ပါတယ်
- Scheduled task တွေ ဖန်တီး/စီမံဖို့ `/schedule` command ထည့်ခဲ့ပါတယ်
- Prompt bar ကို စိတ်ကြိုက်ပြင်ဖို့ `/color` command ထည့်ခဲ့ပါတယ်
- /pr-comments ကို v2.1.91 မှာ ဖယ်ရှားခဲ့ပါတယ် — PR comment တွေကြည့်ဖို့ Claude ကို တိုက်ရိုက်မေးပါ
- /vim ကို v2.1.92 မှာ ဖယ်ရှားခဲ့ပါတယ် — အစား /config → Editor mode ကို သုံးပါ
- `/ultraplan` ကို v2.1.222 မှာ ဖယ်ရှားခဲ့ပါတယ် — အစား plan mode ကို သုံးပါ
- Interactive feature lesson တွေအတွက် /powerup ထည့်ခဲ့ပါတယ်
- Sandbox mode ကို အဖွင့်အပိတ်လုပ်ဖို့ /sandbox ထည့်ခဲ့ပါတယ်
- `/model` picker က raw model ID တွေအစား လူဖတ်လို့လွယ်တဲ့ label တွေ (ဥပမာ "Sonnet 4.6") ကို အခု ပြပါတယ်
- `/resume` က `/continue` alias ကို ထောက်ပံ့ပါတယ်
- MCP prompt တွေကို `/mcp__<server>__<prompt>` command တွေအဖြစ် သုံးလို့ရပါတယ် ([Command အဖြစ် MCP prompt တွေ](#mcp-prompts-as-commands) ကို ကြည့်ပါ)
- Teammate ramp-up guide တွေကို အလိုအလျောက် ထုတ်ဖို့ `/team-onboarding` ထည့်ခဲ့ပါတယ် (v2.1.101)
- Flicker မရှိတဲ့ fullscreen TUI rendering အတွက် `/tui` command ထည့်ခဲ့ပါတယ် (v2.1.110)
- Focus view ကို အဖွင့်အပိတ်လုပ်ဖို့ `/focus` command ထည့်ခဲ့ပါတယ်၊ `Ctrl+O` က အခု verbose transcript ကိုပဲ အဖွင့်အပိတ်လုပ်ပါတယ် (v2.1.110)
- Session context recap ကို ကိုယ်တိုင် trigger လုပ်ဖို့ `/recap` command ထည့်ခဲ့ပါတယ် (v2.1.108)
- `/rewind` အတွက် alias အဖြစ် `/undo` ကို ထည့်ခဲ့ပါတယ် (v2.1.108)၊ `/checkpoint` နဲ့အတူ `/rewind` ရဲ့ alias အဖြစ် ဆက်ရှိနေပါတယ်
- `/loop` အတွက် alias အဖြစ် `/proactive` ကို ထည့်ခဲ့ပါတယ် (v2.1.105)
- `/effort` မှာ interactive arrow-key slider နဲ့ `high` နဲ့ `max` ကြားမှာ `xhigh` level အသစ် ပါလာပါတယ်၊ Opus 4.7 plan တွေအတွက် default effort ကို `xhigh` အထိ မြှင့်ခဲ့ပါတယ် (v2.1.111)။ Opus 4.8 မှာ default က `high` (v2.1.154)၊ Opus 5 ကလည်း default `high` ပါ (v2.1.219)
- Cloud-based multi-agent code review အပြည့်အစုံအတွက် `/ultrareview` ထည့်ခဲ့ပါတယ် (v2.1.111)
- Bash/MCP tool call တွေကို analyze လုပ်ပြီး `.claude/settings.json` ထဲက allowlist နဲ့ permission prompt တွေ လျှော့ချဖို့ `/fewer-permission-prompts` ထည့်ခဲ့ပါတယ် (v2.1.111)
- Opus 4.7 ပေါ်က Max subscriber တွေအတွက် auto mode က `--enable-auto-mode` flag ကို မလိုတော့ပါဘူး (v2.1.112)
- `/goal` ထည့်ခဲ့ပါတယ် — turn တွေတစ်လျှောက် Claude လုပ်ဆောင်သွားမယ့် session အဆင့် ပြီးဆုံးမှု condition ပါ၊ live overlay က ကုန်သွားတဲ့အချိန်၊ turn အရေအတွက်နဲ့ token usage ကို ပြပါတယ် (v2.1.139)
- `/scroll-speed` ထည့်ခဲ့ပါတယ် — TUI live-preview pane ရဲ့ mouse-wheel scroll speed ကို ချိန်ညှိပါတယ်၊ စက်တစ်လုံးချင်းစီအလိုက် သိမ်းထားပါတယ် (v2.1.139)
- `/reload-skills` ထည့်ခဲ့ပါတယ် — session ကို restart မလုပ်ဘဲ skill directory တွေကို ပြန် scan လုပ်ပါတယ် (v2.1.152)
- `/model` က ရွေးထားတဲ့ model ကို session အသစ်တွေအတွက် default အဖြစ် အခု save လုပ်ပါတယ်၊ session သီးသန့်အတွက် `s` ကို နှိပ်ပါ (keybinding `modelPicker:setAsDefault` → `modelPicker:thisSessionOnly`) (v2.1.153)
- `/workflows` ထည့်ခဲ့ပါတယ် — run နေတဲ့ dynamic workflow run တွေနဲ့ ပြီးသွားတဲ့ run တွေကို ကြည့်ပါတယ် (v2.1.154)
- `/simplify` က `/code-review` ရဲ့ bug ရှာတာနဲ့ သီးခြားဖြစ်တဲ့ cleanup သီးသန့် review command (reuse / simplification / efficiency / altitude) အဖြစ် ပြန်ရောက်လာပါတယ် (v2.1.154)
- `/status` မှာ attached နဲ့ unattended background job တွေကို interactive session တွေနဲ့ ခွဲခြားပြတဲ့ `Session kind` row ပါလာပါတယ် (v2.1.221)
- Plugin install တွေက လုံခြုံတဲ့အခါ ချက်ချင်း activate ဖြစ်ပါတယ်၊ install summary က တောင်းမှပဲ `/reload-plugins` လိုပါတယ် (v2.1.221)
- `/ultraplan` ကို ဖယ်ရှားခဲ့ပါတယ် — plan mode ကို သုံးပါ (v2.1.222)
- Effort level မထည့်ရင် `/code-review` နဲ့ `/review` က နောက်ဆုံးရိုက်ခဲ့တဲ့ level ကို မှတ်ထားပါတယ် (v2.1.223)
- `/code-review ultra` က cloud multi-agent review အတွက် ပိုသုံးစေချင်တဲ့ ဝင်ပေါက် ဖြစ်လာပြီး `/ultrareview` က alias အဖြစ် ကျန်ပါတယ် (v2.1.223)
- `high`၊ `xhigh` နဲ့ `max` effort မှာ `/code-review` က တခြား level တွေလိုပဲ background agent ထဲမှာ အခု run ပါတယ် (v2.1.232)
- Custom subagent တွေ ဖန်တီးဖို့ အကြံပြုတဲ့ startup tip နဲ့ `/powerup` tour ထဲက သက်ဆိုင်တဲ့ nudge ကို ဖယ်ရှားခဲ့ပါတယ် (v2.1.232)
- `/permissions` ကို Claude အလုပ်လုပ်နေတုန်း အခု ဖွင့်လို့ရပါတယ် — rule ပြောင်းလဲမှုတွေက လက်ရှိ turn ရဲ့ ကျန်တဲ့အပိုင်းမှာ သက်ရောက်ပါတယ် (v2.1.234)
- `/add-dir <path>` ကို Claude အလုပ်လုပ်နေတုန်း အခု သုံးလို့ရပါတယ်။ `/add-dir`၊ `/autocompact`၊ `/theme`၊ `/help`၊ `/config` နဲ့ `/advisor` dialog တွေက Claude အဖြေပြန်ပြီးတဲ့အထိ queue မစောင့်တော့ဘဲ **fullscreen TUI မှာ** turn အလယ်မှာ ပွင့်ပါတယ် (`/bug` ကတော့ v2.1.232 ကတည်းက ချက်ချင်း ပွင့်ခဲ့ပြီးသားပါ) (v2.1.234)

<a id="goal--session-level-completion-condition"></a>

### `/goal` — Session အဆင့် ပြီးဆုံးမှု condition

> **v2.1.139 မှာ အသစ်**

လက်ရှိ session အတွက် ပြီးဆုံးမှု condition တစ်ခု register လုပ်ဖို့ `/goal` ကို သုံးပါ။ Claude က turn တွေတစ်လျှောက် အဲဒီဆီ ဦးတည်အလုပ်လုပ်ပြီး overlay panel က ကုန်သွားတဲ့အချိန်၊ turn အရေအတွက်နဲ့ သုံးထားတဲ့ token တွေကို ပြပါတယ်။ `/goal clear` နဲ့ ရှင်းပါ။ Interactive mode၊ `claude -p` နဲ့ Remote Control မှာ အလုပ်လုပ်ပါတယ်။

```
User: /goal Migrate the payments service from REST to gRPC and get the integration tests passing.
Claude: Goal registered. I'll work toward this until you clear it.
[Goal panel: ⏱ 0s · turns 0 · tokens 0]

User: start by listing the REST endpoints
Claude: [does the work, panel updates]
```

**ရပ်နေတဲ့ background task တွေအတွက် check-in (v2.1.234):** goal active ဖြစ်နေတုန်း background task တစ်ခုက 30+ မိနစ် ဘာမှမတိုးတက်ရင် Claude က တိတ်တိတ်လေး ဆက်မလုပ်ဘဲ status update နဲ့ check in လုပ်ပါတယ်။ Threshold (မိနစ်) ကို `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` environment variable နဲ့ ချိန်ညှိပါ၊ ဒါမှမဟုတ် check-in တွေကို လုံးဝပိတ်ဖို့ `0` ထားပါ။

<a id="team-onboarding--teammate-ramp-up-guide"></a>

### `/team-onboarding` — Teammate တွေအတွက် ramp-up guide

> **v2.1.101 မှာ အသစ်**

Project ရဲ့ local Claude Code usage ကနေ teammate ramp-up guide တစ်ခု ထုတ်ဖို့ `/team-onboarding` ကို သုံးပါ။ Claude က လွန်ခဲ့တဲ့ 30 ရက်အတွင်းက session တွေ၊ command တွေနဲ့ MCP server usage ကို analyze လုပ်ပြီး developer အသစ်တွေ မြန်မြန် အလုပ်ဖြစ်အောင် ကူညီပေးတဲ့ onboarding guide ကို ထုတ်ပေးပါတယ်။ Team နဲ့ Enterprise plan တွေက claude.ai subscriber တွေအတွက်တော့ teammate တွေ Claude Code ထဲမှာ တိုက်ရိုက်ဖွင့်လို့ရတဲ့ share link လည်း ပြန်ပေးပါတယ်။

Built-in command ဖြစ်လို့ ဘာမှ install လုပ်စရာ မလိုပါဘူး။

**အသုံးပြုပုံ:**

```bash
claude /team-onboarding
```

ထုတ်ပေးတဲ့ guide က ဒါတွေကို အခြေခံပါတယ်:

- မကြာသေးခင်က session တွေမှာ ထပ်ခါထပ်ခါ ပေါ်တဲ့ workflow တွေ
- အသုံးအများဆုံး run တဲ့ command တွေ
- ကိုယ်သုံးတဲ့ [MCP server တွေ](../../05-mcp/README.md)

**ရနိုင်မှု:** Claude Code v2.1.101 (April 11, 2026) မှာ ထည့်သွင်းခဲ့ပါတယ်။

<a id="custom-commands-now-skills"></a>

## Custom command တွေ (အခု skill တွေ)

Custom slash command တွေကို **skill တွေထဲ ပေါင်းထည့်လိုက်ပါပြီ**။ နည်းနှစ်မျိုးလုံးက `/command-name` နဲ့ ခေါ်သုံးလို့ရတဲ့ command တွေကို ဖန်တီးပေးပါတယ်:

| နည်းလမ်း | တည်နေရာ | အခြေအနေ |
|----------|----------|--------|
| **Skill (အကြံပြု)** | `.claude/skills/<name>/SKILL.md` | လက်ရှိ standard |
| **Legacy command** | `.claude/commands/<name>.md` | အလုပ်လုပ်ဆဲ |

Skill တစ်ခုနဲ့ command တစ်ခုရဲ့ နာမည်တူနေရင် **skill ကို ဦးစားပေးပါတယ်**။ ဥပမာ `.claude/commands/review.md` နဲ့ `.claude/skills/review/SKILL.md` နှစ်ခုလုံး ရှိနေရင် skill version ကို သုံးပါတယ်။

<a id="migration-path"></a>

### Migrate လုပ်ပုံ

ရှိပြီးသား `.claude/commands/` file တွေက ဘာမှမပြောင်းဘဲ ဆက်အလုပ်လုပ်ပါတယ်။ Skill တွေဆီ migrate လုပ်ဖို့:

**အရင် (Command):**
```
.claude/commands/optimize.md
```

**ပြီးနောက် (Skill):**
```
.claude/skills/optimize/SKILL.md
```

<a id="why-skills"></a>

### Skill တွေကို ဘာကြောင့် သုံးသင့်လဲ?

Skill တွေမှာ legacy command တွေထက် feature အပိုတွေ ပါပါတယ်:

- **Directory structure**: Script တွေ၊ template တွေနဲ့ reference file တွေကို အတူစုထားနိုင်ပါတယ်
- **Auto-invocation**: သက်ဆိုင်တဲ့အခါ Claude က skill တွေကို အလိုအလျောက် trigger လုပ်နိုင်ပါတယ်
- **Invocation control**: User၊ Claude ဒါမှမဟုတ် နှစ်ဦးလုံး ခေါ်သုံးနိုင်မလား ရွေးနိုင်ပါတယ်
- **Subagent execution**: `context: fork` နဲ့ skill တွေကို သီးခြား context ထဲမှာ run နိုင်ပါတယ်
- **Progressive disclosure**: လိုအပ်တဲ့အခါမှ file အပိုတွေကို load လုပ်ပါတယ်

<a id="creating-a-custom-command-as-a-skill"></a>

### Custom command ကို skill အဖြစ် ဖန်တီးပုံ

`SKILL.md` file ပါတဲ့ directory တစ်ခု ဖန်တီးပါ:

```bash
mkdir -p .claude/skills/my-command
```

**File:** `.claude/skills/my-command/SKILL.md`

```yaml
---
name: my-command
description: What this command does and when to use it
---

# My Command

Instructions for Claude to follow when this command is invoked.

1. First step
2. Second step
3. Third step
```

<a id="frontmatter-reference"></a>

### Frontmatter field တွေ

| Field | ရည်ရွယ်ချက် | Default |
|-------|---------|---------|
| `name` | Command နာမည် (`/name` ဖြစ်လာပါတယ်) | Directory နာမည် |
| `description` | အကျဉ်းချုပ် ဖော်ပြချက် (ဘယ်အချိန် သုံးရမလဲဆိုတာ Claude သိအောင် ကူညီပါတယ်) | ပထမဆုံး ဗလာမဟုတ်တဲ့ line |
| `argument-hint` | Auto-completion အတွက် မျှော်လင့်ထားတဲ့ argument တွေ | မရှိ |
| `allowed-tools` | Command က permission မတောင်းဘဲ သုံးနိုင်တဲ့ tool တွေ | Inherit လုပ်ပါတယ် |
| `model` | သုံးမယ့် model အတိအကျ | Inherit လုပ်ပါတယ် |
| `disable-model-invocation` | `true` ဆိုရင် user ပဲ ခေါ်သုံးနိုင်ပါတယ် (Claude မရ) | `false` |
| `user-invocable` | `false` ဆိုရင် `/` menu ကနေ ဖျောက်ထားပါတယ် | `true` |
| `context` | သီးခြား subagent ထဲမှာ run ဖို့ `fork` ကို set လုပ်ပါ | မရှိ |
| `agent` | `context: fork` သုံးတဲ့အခါ agent type | `general-purpose` |
| `hooks` | Skill run တဲ့အခါ register လုပ်တဲ့ hook တွေ (ဘယ် hook event မဆို ရပြီး session ရဲ့ ကျန်တဲ့အချိန်တစ်လျှောက် active ဖြစ်နေပါတယ်) | မရှိ |

<a id="arguments"></a>

### Argument တွေ

Command တွေက argument တွေကို လက်ခံနိုင်ပါတယ်:

**`$ARGUMENTS` နဲ့ argument အားလုံး:**

```yaml
---
name: fix-issue
description: Fix a GitHub issue by number
---

Fix issue #$ARGUMENTS following our coding standards
```

အသုံးပြုပုံ: `/fix-issue 123` → `$ARGUMENTS` က "123" ဖြစ်လာပါတယ်

**`$0`, `$1` စတာတွေနဲ့ argument တစ်ခုချင်း:**

```yaml
---
name: review-pr
description: Review a PR with priority
---

Review PR #$0 with priority $1
```

အသုံးပြုပုံ: `/review-pr 456 high` → `$0`="456", `$1`="high"

`${CLAUDE_PROJECT_DIR}` က project root ရဲ့ absolute path ကို resolve လုပ်ပေးပါတယ် (v2.1.196)။

<a id="dynamic-context-with-shell-commands"></a>

### Shell command တွေနဲ့ dynamic context

Prompt မတိုင်ခင် bash command တွေကို `` !`command` `` နဲ့ run ပါ:

> **မှတ်ချက် (v2.1.299)**: Command expand မဖြစ်ခင် `UserPromptSubmit` hook တွေ run တာမို့ prompt ကို block လုပ်တဲ့ hook က ဒီ `!` command တွေ run တာကိုပါ ရပ်ပစ်ပါတယ်။

```yaml
---
name: commit
description: Create a git commit with context
allowed-tools: Bash(git *)
---

## Context

- Current git status: !`git status`
- Current git diff: !`git diff HEAD`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -5`

## Your task

Based on the above changes, create a single git commit.
```

<a id="file-references"></a>

### File reference တွေ

`@` ကို သုံးပြီး file content တွေကို ထည့်ပါ:

```markdown
Review the implementation in @src/utils/helpers.js
Compare @src/old-version.js with @src/new-version.js
```

<a id="plugin-commands"></a>

## Plugin command တွေ

Plugin တွေက custom command တွေကို ပေးနိုင်ပါတယ်:

```
/plugin-name:command-name
```

ဒါမှမဟုတ် နာမည်ချင်း မတိုက်ရင် `/command-name` လို့ပဲ ရိုးရိုးလေး သုံးနိုင်ပါတယ်။

**ဥပမာ:**
```bash
/frontend-design:frontend-design
/commit-commands:commit
```

<a id="mcp-prompts-as-commands"></a>

## Command အဖြစ် MCP prompt တွေ

MCP server တွေက prompt တွေကို slash command အဖြစ် ထုတ်ပေးနိုင်ပါတယ်:

```
/mcp__<server-name>__<prompt-name> [arguments]
```

**ဥပမာ:**
```bash
/mcp__github__list_prs
/mcp__github__pr_review 456
/mcp__jira__create_issue "Bug title" high
```

<a id="mcp-permission-syntax"></a>

### MCP permission ရေးထုံး

Permission တွေထဲမှာ MCP server access ကို ထိန်းချုပ်ပါ:

- `mcp__github` - GitHub MCP server တစ်ခုလုံးကို access လုပ်ပါတယ်
- `mcp__github__*` - Tool အားလုံးကို wildcard နဲ့ access လုပ်ပါတယ်
- `mcp__github__get_issue` - Tool တစ်ခုကိုပဲ သီးသန့် access လုပ်ပါတယ်

> **v2.1.299+:** Rule တစ်ခုက သူ နာမည်တပ်ထားတဲ့ server ကိုပဲ သက်ရောက်ပါတယ် — `mcp__github` က `github__x` ဒါမှမဟုတ် `github_` လို နာမည်ရှိတဲ့ server ကို match မလုပ်တော့ပါဘူး။ Normalize လုပ်ထားတဲ့ နာမည်ထဲမှာ `__` ပါတဲ့ server အတွက် `mcp__<whole normalized name>__*` လို့ ရေးပါ (subagent `tools:` list တွေမှာလည်း အလားတူပါပဲ)။

<a id="command-architecture"></a>

## Command ဖွဲ့စည်းပုံ

```mermaid
graph TD
    A["User ရိုက်ထည့်တာ: /command-name"] --> B{"Command type ဘာလဲ?"}
    B -->|Built-in| C["Built-in ကို run"]
    B -->|Skill| D["SKILL.md ကို load"]
    B -->|Plugin| E["Plugin command ကို load"]
    B -->|MCP| F["MCP prompt ကို run"]

    D --> G["Frontmatter ကို parse"]
    G --> H["Variable တွေကို အစားထိုး"]
    H --> I["Shell command တွေကို run"]
    I --> J["Claude ဆီ ပို့"]
    J --> K["ရလဒ်တွေ ပြန်ပေး"]
```

<a id="command-lifecycle"></a>

## Command ရဲ့ lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Claude as Claude Code
    participant FS as File System
    participant CLI as Shell/Bash

    User->>Claude: /optimize လို့ ရိုက်ပါတယ်
    Claude->>FS: .claude/skills/ နဲ့ .claude/commands/ ထဲမှာ ရှာပါတယ်
    FS-->>Claude: optimize/SKILL.md ကို ပြန်ပေးပါတယ်
    Claude->>Claude: Frontmatter ကို parse လုပ်ပါတယ်
    Claude->>CLI: !`command` substitution တွေကို run ပါတယ်
    CLI-->>Claude: Command output တွေ
    Claude->>Claude: $ARGUMENTS ကို အစားထိုးပါတယ်
    Claude->>User: Prompt ကို process လုပ်ပါတယ်
    Claude->>User: ရလဒ်တွေ ပြန်ပေးပါတယ်
```

<a id="available-commands-in-this-folder"></a>

## ဒီ folder ထဲမှာ ရှိတဲ့ command တွေ

ဒီ ဥပမာ command တွေကို skill ဒါမှမဟုတ် legacy command အဖြစ် install လုပ်နိုင်ပါတယ်။

<a id="1-optimize---code-optimization"></a>

### 1. `/optimize` - Code ကို optimize လုပ်ခြင်း

Performance ပြဿနာတွေ၊ memory leak တွေနဲ့ optimize လုပ်နိုင်တဲ့ နေရာတွေအတွက် code ကို analyze လုပ်ပါတယ်။

**အသုံးပြုပုံ:**
```
/optimize
[Paste your code]
```

<a id="2-pr---pull-request-preparation"></a>

### 2. `/pr` - Pull request ပြင်ဆင်ခြင်း

Linting၊ testing နဲ့ commit formatting အပါအဝင် PR ပြင်ဆင်မှု checklist ကို အဆင့်ဆင့် လမ်းညွှန်ပေးပါတယ်။

**အသုံးပြုပုံ:**
```
/pr
```

**Screenshot:**
![/pr](../../01-slash-commands/pr-slash-command.png)

<a id="3-generate-api-docs---api-documentation-generator"></a>

### 3. `/generate-api-docs` - API documentation ထုတ်ပေးခြင်း

Source code ကနေ API documentation အပြည့်အစုံကို ထုတ်ပေးပါတယ်။

**အသုံးပြုပုံ:**
```
/generate-api-docs
```

<a id="4-commit---git-commit-with-context"></a>

### 4. `/commit` - Context ပါတဲ့ git commit

Repository ကနေ dynamic context နဲ့ git commit တစ်ခု ဖန်တီးပါတယ်။

**အသုံးပြုပုံ:**
```
/commit [optional message]
```

<a id="5-push-all---stage-commit-and-push"></a>

### 5. `/push-all` - Stage၊ commit နဲ့ push

ပြောင်းလဲမှု အားလုံးကို stage လုပ်၊ commit တစ်ခု ဖန်တီးပြီး safety check တွေနဲ့ remote ဆီ push လုပ်ပါတယ်။

**အသုံးပြုပုံ:**
```
/push-all
```

**Safety check တွေ:**
- Secret တွေ: `.env*`, `*.key`, `*.pem`, `credentials.json`
- API key တွေ: တကယ့် key နဲ့ placeholder ကို ခွဲခြားပါတယ်
- ကြီးမားတဲ့ file တွေ: Git LFS မပါတဲ့ `>10MB`
- Build artifact တွေ: `node_modules/`, `dist/`, `__pycache__/`

<a id="6-doc-refactor---documentation-restructuring"></a>

### 6. `/doc-refactor` - Documentation ကို ပြန်ဖွဲ့စည်းခြင်း

ရှင်းလင်းပြီး လွယ်လွယ်ကူကူ သုံးနိုင်အောင် project documentation ကို ပြန်ဖွဲ့စည်းပါတယ်။

**အသုံးပြုပုံ:**
```
/doc-refactor
```

<a id="7-setup-ci-cd---cicd-pipeline-setup"></a>

### 7. `/setup-ci-cd` - CI/CD pipeline ကို setup လုပ်ခြင်း

Quality assurance အတွက် pre-commit hook တွေနဲ့ GitHub Actions ကို ထည့်သွင်းပေးပါတယ်။

**အသုံးပြုပုံ:**
```
/setup-ci-cd
```

<a id="8-unit-test-expand---test-coverage-expansion"></a>

### 8. `/unit-test-expand` - Test coverage ကို ချဲ့ခြင်း

Test မလုပ်ရသေးတဲ့ branch တွေနဲ့ edge case တွေကို ပစ်မှတ်ထားပြီး test coverage ကို တိုးပေးပါတယ်။

**အသုံးပြုပုံ:**
```
/unit-test-expand
```

<a id="installation"></a>

## Install လုပ်ပုံ

<a id="as-skills-recommended"></a>

### Skill အဖြစ် (အကြံပြု)

Skills directory ထဲ copy ကူးပါ:

```bash
# Skills directory ဖန်တီးပါ
mkdir -p .claude/skills

# Command file တစ်ခုချင်းစီအတွက် skill directory တစ်ခု ဖန်တီးပါ
for cmd in optimize pr commit; do
  mkdir -p .claude/skills/$cmd
  cp 01-slash-commands/$cmd.md .claude/skills/$cmd/SKILL.md
done
```

<a id="as-legacy-commands"></a>

### Legacy command အဖြစ်

Commands directory ထဲ copy ကူးပါ:

```bash
# Project တစ်ခုလုံးအတွက် (team)
mkdir -p .claude/commands
cp 01-slash-commands/*.md .claude/commands/ && rm .claude/commands/README.md

# ကိုယ်ပိုင်သုံးဖို့
mkdir -p ~/.claude/commands
cp 01-slash-commands/*.md ~/.claude/commands/ && rm ~/.claude/commands/README.md
```

<a id="creating-your-own-commands"></a>

## ကိုယ်ပိုင် command တွေ ဖန်တီးပုံ

<a id="skill-template-recommended"></a>

### Skill template (အကြံပြု)

`.claude/skills/my-command/SKILL.md` ကို ဖန်တီးပါ:

```yaml
---
name: my-command
description: What this command does. Use when [trigger conditions].
argument-hint: [optional-args]
allowed-tools: Bash(npm *), Read, Grep
---

# Command Title

## Context

- Current branch: !`git branch --show-current`
- Related files: @package.json

## Instructions

1. First step
2. Second step with argument: $ARGUMENTS
3. Third step

## Output Format

- How to format the response
- What to include
```

<a id="user-only-command-no-auto-invocation"></a>

### User သီးသန့် command (auto-invocation မပါ)

Claude က အလိုအလျောက် trigger မလုပ်သင့်တဲ့ side effect ပါတဲ့ command တွေအတွက်:

```yaml
---
name: deploy
description: Deploy to production
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *)
---

Deploy the application to production:

1. Run tests
2. Build application
3. Push to deployment target
4. Verify deployment
```

<a id="best-practices"></a>

## Best practice တွေ

| လုပ်သင့်တာ | မလုပ်သင့်တာ |
|------|---------|
| ရှင်းလင်းပြီး action-oriented ဖြစ်တဲ့ နာမည်တွေ သုံးပါ | တစ်ကြိမ်တည်းလုပ်မယ့် task တွေအတွက် command မဖန်တီးပါနဲ့ |
| Trigger condition တွေပါတဲ့ `description` ထည့်ပါ | Command တွေထဲမှာ ရှုပ်ထွေးတဲ့ logic မတည်ဆောက်ပါနဲ့ |
| Command တစ်ခုကို task တစ်ခုတည်းပေါ် အာရုံစိုက်ထားပါ | အရေးကြီးတဲ့ အချက်အလက်တွေကို hardcode မလုပ်ပါနဲ့ |
| Side effect တွေအတွက် `disable-model-invocation` သုံးပါ | Description field ကို မကျော်ပါနဲ့ |
| Dynamic context အတွက် `!` prefix သုံးပါ | Claude က လက်ရှိအခြေအနေကို သိတယ်လို့ မယူဆပါနဲ့ |
| သက်ဆိုင်တဲ့ file တွေကို skill directory တွေထဲ စုထားပါ | အားလုံးကို file တစ်ခုတည်းထဲ မထည့်ပါနဲ့ |

<a id="troubleshooting"></a>

## ပြဿနာဖြေရှင်းခြင်း

<a id="command-not-found"></a>

### Command ကို ရှာမတွေ့ဘူး

**ဖြေရှင်းနည်းတွေ:**
- File က `.claude/skills/<name>/SKILL.md` ဒါမှမဟုတ် `.claude/commands/<name>.md` ထဲမှာ ရှိလား စစ်ပါ
- Frontmatter ထဲက `name` field က မျှော်လင့်ထားတဲ့ command နာမည်နဲ့ ကိုက်လား စစ်ပါ
- Claude Code session ကို restart လုပ်ပါ
- သုံးလို့ရတဲ့ command တွေကြည့်ဖို့ `/help` ကို run ပါ

<a id="command-not-executing-as-expected"></a>

### Command က မျှော်လင့်သလို အလုပ်မလုပ်ဘူး

**ဖြေရှင်းနည်းတွေ:**
- ပိုတိကျတဲ့ instruction တွေ ထည့်ပါ
- Skill file ထဲမှာ ဥပမာတွေ ထည့်ပါ
- Bash command တွေ သုံးရင် `allowed-tools` ကို စစ်ပါ
- ရိုးရှင်းတဲ့ input တွေနဲ့ အရင် test လုပ်ပါ

<a id="skill-vs-command-conflict"></a>

### Skill နဲ့ command နာမည်တိုက်တာ

နာမည်တူ နှစ်ခုလုံး ရှိနေရင် **skill ကို ဦးစားပေးပါတယ်**။ တစ်ခုကို ဖယ်ရှားပါ ဒါမှမဟုတ် နာမည်ပြောင်းပါ။

<a id="related-guides"></a>

## ဆက်စပ် guide တွေ

- **[Skills](../../03-skills/)** - Skill တွေအတွက် reference အပြည့်အစုံ (auto-invoke လုပ်တဲ့ capability တွေ)
- **[Memory](../../02-memory/)** - CLAUDE.md နဲ့ persistent context
- **[Subagents](../../04-subagents/)** - တာဝန်လွှဲပေးထားတဲ့ AI agent တွေ
- **[Plugins](../../07-plugins/)** - စုစည်းထားတဲ့ command collection တွေ
- **[Hooks](../../06-hooks/)** - Event-driven automation

<a id="additional-resources"></a>

## နောက်ထပ် resource တွေ

- [Interactive mode တရားဝင် documentation](https://code.claude.com/docs/en/interactive-mode) - Built-in command reference
- [Skills တရားဝင် documentation](https://code.claude.com/docs/en/skills) - Skill reference အပြည့်အစုံ
- [CLI Reference](https://code.claude.com/docs/en/cli-reference) - Command-line option တွေ

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/output-styles
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/slash-commands
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/interactive-mode#review-changes-with-diff
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/whats-new/2026-w34
- https://code.claude.com/docs/en/model-config
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.144
- https://github.com/anthropics/claude-code/releases/tag/v2.1.152
- https://github.com/anthropics/claude-code/releases/tag/v2.1.153
- https://github.com/anthropics/claude-code/releases/tag/v2.1.154
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://code.claude.com/docs/en/fast-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/workflows#let-claude-decide-with-ultracode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents
- https://code.claude.com/docs/en/permissions#mcp
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/fullscreen
- https://support.claude.com/en/articles/17440474-migrate-from-standalone-claude-design-to-claude
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/commands#all-commands
- https://code.claude.com/docs/en/context-window#what-survives-compaction
- https://code.claude.com/docs/en/changelog#2-1-305
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/skills#work-on-claude-api-projects
- https://code.claude.com/docs/en/costs#apply-recommendations-with-the-fix-shortcut
- https://code.claude.com/docs/en/skills#check-your-setup-with-/doctor
- https://code.claude.com/docs/en/routines#where-the-name-routines-still-appears
- https://code.claude.com/docs/en/artifacts#find-an-artifact-again
- https://code.claude.com/docs/en/auto-mode-config#generate-environment-entries-with-auto-mode-setup
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/model-config#when-a-new-effort-level-starts
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/vs-code#run-cli-in-vs-code
- https://code.claude.com/docs/en/changelog#2-1-318
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5

*[Claude How To](../../) guide series ရဲ့ အစိတ်အပိုင်းတစ်ခု ဖြစ်ပါတယ်*
