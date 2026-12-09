<!-- i18n-source: 09-advanced-features/README.md -->
<!-- i18n-source-sha: 5609e68 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="advanced-features"></a>

# Advanced Feature တွေ

Planning mode၊ extended thinking၊ auto mode၊ background task၊ permission mode၊ print mode (non-interactive)၊ session management၊ interactive feature၊ channel၊ voice dictation၊ remote control၊ web session၊ desktop app၊ task list၊ prompt suggestion၊ git worktree၊ sandboxing၊ managed settings နဲ့ configuration အပါအဝင် Claude Code ရဲ့ advanced capability တွေအတွက် လမ်းညွှန် အပြည့်အစုံ ဖြစ်ပါတယ်။

<a id="table-of-contents"></a>

## မာတိကာ

1. [အကျဉ်းချုပ်](#overview)
2. [Planning Mode](#planning-mode)
3. [Extended Thinking](#extended-thinking)
4. [Auto Mode](#auto-mode)
5. [Background Task တွေ](#background-tasks)
6. [Monitor Tool (Event-Driven Stream တွေ)](#monitor-tool-event-driven-streams)
7. [Dynamic Workflow တွေ](#dynamic-workflows)
8. [Scheduled Task တွေ](#scheduled-tasks)
9. [Permission Mode တွေ](#permission-modes)
10. [Headless Mode](#headless-mode)
11. [Session Management](#session-management)
12. [Session အချင်းချင်း Message ပို့ခြင်း](#cross-session-messaging)
13. [Interactive Feature တွေ](#interactive-features)
14. [Output Style တွေ](#output-styles)
15. [Status Line](#status-line)
16. [TUI Mode (Fullscreen)](#tui-mode-fullscreen)
17. [Voice Dictation](#voice-dictation)
18. [Channel တွေ](#channels)
19. [Chrome Integration](#chrome-integration)
20. [Remote Control](#remote-control)
21. [Web Session တွေ](#web-sessions)
22. [Desktop App](#desktop-app)
23. [Task List](#task-list)
24. [Prompt Suggestion တွေ](#prompt-suggestions)
25. [Git Worktree တွေ](#git-worktrees)
26. [Sandboxing](#sandboxing)
27. [Managed Settings (Enterprise)](#managed-settings-enterprise)
28. [Configuration နဲ့ Settings](#configuration-and-settings)
29. [Trust နဲ့ Permission Scope သတ်မှတ်ခြင်း](#trust-and-permission-scoping)
30. [Agent Team တွေ](#agent-teams)
31. [Best Practice တွေ](#best-practices)
32. [ထပ်ဆောင်း Resource တွေ](#additional-resources)

---

<a id="overview"></a>

## အကျဉ်းချုပ်

Claude Code ရဲ့ advanced feature တွေက planning၊ reasoning၊ automation နဲ့ control နည်းလမ်းတွေနဲ့ အခြေခံ capability တွေကို ချဲ့ထွင်ပေးပါတယ်။ ဒီ feature တွေက ရှုပ်ထွေးတဲ့ development task၊ code review၊ automation နဲ့ session အများအပြား စီမံခြင်းအတွက် အဆင့်မြင့် workflow တွေကို ဖြစ်နိုင်စေပါတယ်။

**အဓိက advanced feature တွေ:**
- **Planning Mode**: Code မရေးခင် အသေးစိတ် implementation plan တွေ ဖန်တီးပါတယ်
- **Extended Thinking**: ရှုပ်ထွေးတဲ့ ပြဿနာတွေအတွက် နက်နက်နဲနဲ reasoning လုပ်ပါတယ်
- **Auto Mode**: Background safety classifier က action တစ်ခုစီကို မလုပ်ခင် စစ်ဆေးပါတယ်
- **Background Tasks**: Conversation ကို မပိတ်ဆို့ဘဲ ကြာရှည်တဲ့ operation တွေကို run ပါတယ်
- **Permission Modes**: Claude ဘာလုပ်နိုင်လဲ ထိန်းချုပ်ပါတယ် (`manual` — အရင်က `default`၊ `acceptEdits`၊ `plan`၊ `auto`၊ `dontAsk`၊ `bypassPermissions`)
- **Print Mode**: Automation နဲ့ CI/CD အတွက် Claude Code ကို non-interactive အနေနဲ့ run ပါတယ် (`claude -p`)
- **Session Management**: Work session အများအပြားကို စီမံပါတယ်
- **Interactive Features**: Keyboard shortcut၊ multi-line input နဲ့ command history
- **Voice Dictation**: ဘာသာစကား 20 ခု STT support ပါတဲ့ push-to-talk voice input
- **Channels**: MCP server တွေက run နေတဲ့ session တွေထဲ message တွေ push လုပ်ပါတယ် (Research Preview)
- **Remote Control**: Claude.ai ဒါမှမဟုတ် Claude app ကနေ Claude Code ကို ထိန်းချုပ်ပါတယ်
- **Web Sessions**: claude.ai/code မှာ browser ထဲ Claude Code ကို run ပါတယ်
- **Desktop App**: Visual diff review နဲ့ session အများအပြားအတွက် သီးသန့် app
- **Task List**: Context compaction တွေကို ဖြတ်ပြီး ဆက်ရှိနေတဲ့ task tracking
- **Prompt Suggestions**: Context ပေါ်အခြေခံတဲ့ smart command suggestion တွေ
- **Git Worktrees**: အပြိုင်အလုပ်လုပ်ဖို့ သီးခြား worktree branch တွေ
- **Sandboxing**: OS အဆင့် filesystem နဲ့ network isolation
- **Managed Settings**: plist၊ Registry ဒါမှမဟုတ် managed file တွေနဲ့ enterprise deployment
- **Configuration**: JSON configuration file တွေနဲ့ behavior ကို customize လုပ်ပါတယ်

---

<a id="planning-mode"></a>

## Planning Mode

Planning mode က ရှုပ်ထွေးတဲ့ task တွေကို implement မလုပ်ခင် Claude ကို စဉ်းစားခွင့်ပေးပြီး review လုပ်ကာ approve လုပ်နိုင်တဲ့ အသေးစိတ် plan တစ်ခုကို ဖန်တီးပေးပါတယ်။

<a id="what-is-planning-mode"></a>

### Planning Mode ဆိုတာ ဘာလဲ?

Planning mode က အဆင့်နှစ်ဆင့်ပါတဲ့ နည်းလမ်း ဖြစ်ပါတယ်:
1. **Planning Phase**: Claude က task ကို ခွဲခြမ်းစိတ်ဖြာပြီး အသေးစိတ် implementation plan တစ်ခု ဖန်တီးပါတယ်
2. **Implementation Phase**: Approve လုပ်ပြီးနောက် Claude က plan ကို လုပ်ဆောင်ပါတယ်

<a id="when-to-use-planning-mode"></a>

### Planning Mode ကို ဘယ်အချိန် သုံးမလဲ

✅ Planning mode ကို ဒီအတွက် သုံးပါ:
- File အများအပြားပါတဲ့ ရှုပ်ထွေးတဲ့ refactoring
- Feature အသစ် implementation တွေ
- Architecture ပြောင်းလဲမှုတွေ
- Database migration တွေ
- အဓိက API redesign တွေ

❌ Planning mode ကို ဒီအတွက် မသုံးပါနဲ့:
- ရိုးရှင်းတဲ့ bug fix တွေ
- Formatting ပြောင်းလဲမှုတွေ
- File တစ်ခုတည်း edit တွေ
- အမြန်မေးခွန်းတွေ

<a id="activating-planning-mode"></a>

### Planning Mode ကို ဖွင့်ခြင်း

**Slash command**:
```bash
/plan Implement user authentication system
```

**CLI flag**:
```bash
claude --permission-mode plan
```

**Default အဖြစ် သတ်မှတ်ခြင်း**:
```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

**Keyboard shortcut**:
- `Shift + Tab` - Permission mode တွေကို ပြောင်းပါတယ် (plan အပါအဝင်)
- `Alt + M` - Permission mode တွေကို ပြောင်းပါတယ် (Windows မှာပဲ၊ runtime က VT input mode ကို မဖွင့်တဲ့အခါ)

<a id="benefits-of-planning-mode"></a>

### Planning Mode ရဲ့ အကျိုးကျေးဇူးတွေ

- **စနစ်တကျ implementation နည်းလမ်း**: Implementation အဆင့်တွေကို အသေးစိတ် ခွဲပြပါတယ်
- **Review နဲ့ approval**: မလုပ်ဆောင်ခင် plan ကို approve ဒါမှမဟုတ် ပြင်ဆင်နိုင်ပါတယ်
- **Risk ဖော်ထုတ်ခြင်း**: Implement မလုပ်ခင် ဖြစ်နိုင်တဲ့ ပြဿနာတွေကို ဖော်ထုတ်ပါတယ်
- **ရှင်းလင်းတဲ့ phase တွေ**: စနစ်တကျ စီထားတဲ့ implementation phase နဲ့ milestone တွေ

<a id="example-feature-implementation"></a>

### နမူနာ: Feature Implementation

```
User: /plan Add a real-time notification system

Claude: I'll create a plan for implementing real-time notifications.

## Implementation Plan

### Phase 1: Infrastructure Setup
1. Install WebSocket libraries (socket.io)
2. Set up WebSocket server
3. Configure connection management

### Phase 2: Backend Implementation
4. Create notification service
5. Implement notification queue
6. Add database schema for notifications
7. Create API endpoints

### Phase 3: Frontend Integration
8. Set up WebSocket client
9. Create notification UI components
10. Implement notification state management
11. Add notification permissions

### Phase 4: Testing & Deployment
12. Write unit tests
13. Write integration tests
14. Update documentation
15. Deploy to staging

Estimated time: 3-4 hours
Files to modify: 12
New files to create: 8

Ready to proceed? (yes/no/modify plan)

User: yes

Claude: [Begins implementation following the plan]
```

<a id="plan-modifications"></a>

### Plan ကို ပြင်ဆင်ခြင်း

```
User: Modify the plan - skip the queue for now, we'll add it later

Claude: Updated plan:
[Shows modified plan with queue removed]

User: Looks good, proceed

Claude: [Implements modified plan]
```

<a id="planning-mode-configuration"></a>

### Planning Mode Configuration

Planning mode ကို CLI flag ဒါမှမဟုတ် slash command နဲ့ ဖွင့်ပါတယ်:

```bash
# CLI ကနေ plan mode ကို ဖွင့်ပါ
claude --permission-mode plan

# ဒါမှမဟုတ် REPL ထဲမှာ /plan slash command ကို သုံးပါ
/plan Implement user authentication system
```

**Planning အတွက် model alias**: Planning အတွက် Opus နဲ့ execution အတွက် Sonnet ကို သုံးဖို့ `opusplan` ကို model alias အဖြစ် သုံးပါ:

```bash
claude --model opusplan "design and implement the new API"
```

**Plan ကို အပြင်ဘက်မှာ edit လုပ်ခြင်း**: အသေးစိတ် ပြင်ဆင်ဖို့ လက်ရှိ plan ကို external editor ထဲ ဖွင့်ရန် `Ctrl+G` ကို နှိပ်ပါ။

> **v2.1.111 update**: Plan file တွေကို ကျပန်းစကားလုံးတွေနဲ့ချည်းပဲ မဟုတ်တော့ဘဲ `fix-auth-race-snug-otter.md` လိုမျိုး ထုတ်ပေးခဲ့တဲ့ prompt အလိုက် နာမည်ပေးလို့ ရှာဖွေရတာနဲ့ ပြန်သုံးရတာ ပိုလွယ်ပါတယ်။

> **v2.1.136 update — plan-mode write block တွေက ခြွင်းချက်မရှိ ဖြစ်ပါပြီ**: Plan mode က အခု `permissions.allow` ထဲမှာ ကိုက်ညီတဲ့ `Edit(...)` rule ရှိနေရင်တောင် file write အားလုံးကို block လုပ်ပါတယ်။ အရင်က ခွင့်ပြုတဲ့ `Edit(...)` rule တစ်ခုက plan mode ထဲမှာ write တွေကို ဖြတ်သွားခွင့်ပေးနိုင်ခဲ့ပါတယ်။ အဲဒီ bypass ကို ပိတ်လိုက်ပါပြီ။ Workflow တစ်ခုက အဟောင်း behavior ကို မှီခိုနေခဲ့ရင် edit မလုပ်ခင် plan mode ကနေ ထွက်ပါ (`Shift+Tab`)။

---

<a id="extended-thinking"></a>

## Extended Thinking

Extended thinking က solution မပေးခင် ရှုပ်ထွေးတဲ့ ပြဿနာတွေအကြောင်း Claude ကို ပိုကြာကြာ reasoning လုပ်ခွင့်ပေးပါတယ်။

<a id="what-is-extended-thinking"></a>

### Extended Thinking ဆိုတာ ဘာလဲ?

Extended thinking ဆိုတာ Claude က အောက်ပါတွေကို လုပ်တဲ့ ရည်ရွယ်ချက်ရှိရှိ၊ အဆင့်ဆင့် reasoning လုပ်ငန်းစဉ် ဖြစ်ပါတယ်:
- ရှုပ်ထွေးတဲ့ ပြဿနာတွေကို ခွဲခြမ်းပါတယ်
- နည်းလမ်းအမျိုးမျိုးကို ထည့်သွင်းစဉ်းစားပါတယ်
- Trade-off တွေကို အကဲဖြတ်ပါတယ်
- Edge case တွေကို ဆင်ခြင်ပါတယ်

<a id="activating-extended-thinking"></a>

### Extended Thinking ကို ဖွင့်ခြင်း

**Keyboard shortcut**:
- `Option + T` (macOS) / `Alt + T` (Windows/Linux) - Extended thinking ကို ဖွင့်/ပိတ် လုပ်ပါတယ်။ Opus 5.5 (v2.1.280 ကစပြီး default model)၊ Sonnet 5.5၊ Haiku 5.5 နဲ့ Fable model တွေမှာ thinking ကို ပိတ်လို့ မရပါဘူး — toggle၊ `alwaysThinkingEnabled` နဲ့ `MAX_THINKING_TOKENS=0` တို့က အဲဒီမှာ အကျိုးသက်ရောက်မှု မရှိပါဘူး။

**အလိုအလျောက် ဖွင့်ခြင်း**:
- Model အားလုံးအတွက် default အနေနဲ့ ဖွင့်ထားပါတယ် (Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Fable model တွေ၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Opus 4.7၊ Sonnet 4.6၊ Haiku 4.5)
- Opus 5 / Opus 4.8: Effort level တွေနဲ့ adaptive reasoning: `low` (○)၊ `medium` (◐)၊ `high` (●)၊ `xhigh`၊ `max`။ Default က Fable 5.2၊ Opus 5.5 (v2.1.280 ကစပြီး default model)၊ Sonnet 5.5 နဲ့ Haiku 5.5 မှာ `medium`၊ Fable 5.1၊ Fable 5၊ Opus 5 (v2.1.219)၊ Sonnet 5၊ Opus 4.8 (v2.1.154)၊ Opus 4.6 နဲ့ Sonnet 4.6 မှာ `high`၊ Opus 4.7 မှာ `xhigh` ဖြစ်ပါတယ်။ `xhigh` ကို Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 နဲ့ Opus 4.7 မှာ သုံးနိုင်ပါတယ် (Opus 4.6 / Sonnet 4.6 မှာ `high` ကို ပြန်ကျပါတယ်)။ `max` က Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5 နဲ့ Opus 4.8/4.7/4.6 နဲ့ Sonnet 4.6 မှာ အလုပ်လုပ်ပါတယ် (session အတွက်ပဲ)။ Haiku 4.5 မှာ effort level မရှိပါဘူး။ Opus 5၊ Opus 4.8 နဲ့ Opus 4.7 မှာ 1M-token native context window ရှိပါတယ် (1M context fix က v2.1.117 မှာ ရောက်လာပါတယ် — အဲဒီမတိုင်ခင်က `/context` က Opus 4.7 ကို 200K window နဲ့ မှားရေတွက်ပြီး autocompact ကို စောစောစီးစီး trigger လုပ်ခဲ့ပါတယ်)။ v2.1.129 ကစပြီး `/context` က visualization ကို UI ထဲမှာပဲ ပြပါတယ်။ ASCII viz က conversation context ထဲ မယိုစိမ့်တော့ပါဘူး (call တစ်ခုကို ~1.6k token သက်သာပါတယ်)၊ ဒါကြောင့် `/context` ကို လွတ်လွတ်လပ်လပ် ခေါ်သုံးလို့ ရပါတယ်။
- Opus 4.6 / Sonnet 4.6 ပေါ်က Pro/Max subscriber တွေ: v2.1.117 မှာ default effort ကို `medium` ကနေ `high` ကို မြှင့်ခဲ့ပါတယ်။
- တခြား model တွေ: 31,999 token အထိ fixed budget

**Configuration နည်းလမ်းတွေ**:
- Toggle: `Alt+T` / `Option+T` ဒါမှမဟုတ် `/config` ကနေ
- Reasoning ကို ကြည့်ခြင်း: `Ctrl+O` (verbose mode)
- Effort သတ်မှတ်ခြင်း: `/effort` command ဒါမှမဟုတ် `--effort` flag

**Custom budget**:
```bash
export MAX_THINKING_TOKENS=1024
```

**Effort level** (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Opus 4.7၊ Opus 4.6 နဲ့ Sonnet 4.6 မှာ support လုပ်ပါတယ် — Haiku 4.5 မှာ မရပါ):
```bash
export CLAUDE_CODE_EFFORT_LEVEL=high   # low (○)၊ medium (◐)၊ high (●)၊ xhigh (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7) ဒါမှမဟုတ် max — Opus 5 နဲ့ Opus 4.8 မှာ default က high
```

**CLI flag**:
```bash
claude --effort high "complex architectural review"
```

**Slash command**:
```
/effort high
```

> **မှတ်ချက်:** Prompt ထဲက "ultrathink" keyword က deep reasoning mode ကို ဖွင့်ပါတယ်။ v2.1.311 ကစပြီး interactive terminal ထဲမှာ ရိုက်ရင် Anthropic ရဲ့ API ကနေ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Fable 5.2 (v2.1.321+) နဲ့ Fable 5.1 မှာ အဲဒီ turn ကို `xhigh` effort နဲ့ပါ run ပါတယ် (ဖြစ်နိုင်တဲ့အခါ စကားလုံးက သက်တံ့ရောင် ပြောင်းပါတယ်၊ Claude အလုပ်လုပ်နေတုန်း ရိုက်ရင် အဲဒီ turn ရဲ့ ကျန်တဲ့အပိုင်းကို မြှင့်ပါတယ်၊ VS Code မှာ v2.1.316 ကစပြီး)။ Bedrock ဒါမှမဟုတ် တခြား model တွေမှာ effort level ကို သတ်မှတ်ပါ။ `CLAUDE_CODE_DISABLE_ULTRATHINK=1` (v2.1.316) က keyword ကို ပိတ်ပါတယ်။ Effort level `low`၊ `medium`၊ `high` နဲ့ `max` တို့ကို Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Opus 4.7၊ Opus 4.6 နဲ့ Sonnet 4.6 မှာ support လုပ်ပါတယ် (Haiku 4.5 မှာ မရှိပါ)။ `xhigh` ကို Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 နဲ့ Opus 4.7 မှာ သုံးနိုင်ပါတယ်။ Default effort က Fable 5.2၊ Opus 5.5၊ Sonnet 5.5 နဲ့ Haiku 5.5 မှာ `medium`၊ Fable 5.1၊ Fable 5၊ Opus 5၊ Sonnet 5၊ Opus 4.8 (နဲ့ Opus 4.6 / Sonnet 4.6) မှာ `high`၊ Opus 4.7 မှာ `xhigh` ဖြစ်ပါတယ်။ ပထမဆုံး run တဲ့အခါ default effort ကို ပုံသေထားတဲ့ Opus 4.8 နဲ့ Opus 4.7 နဲ့ မတူဘဲ Opus 5 မှာ အဲဒီလို ထိန်းထားခြင်း မရှိပါဘူး — အရင်က သတ်မှတ်ခဲ့တဲ့ level က ဆက်ပါလာပါတယ်။ `/effort` slider မှာ **Ultracode** toggle (Tab ဒါမှမဟုတ် `/effort ultracode [on|off]`) လည်း ပါပါတယ်။ ဒါက model effort level **မဟုတ်ပါဘူး** — session run နေတဲ့ effort level အတိုင်း Claude ကို dynamic workflow တွေ orchestrate လုပ်စေပါတယ်။ v2.1.284 ကစပြီး `xhigh` ကို အတင်းမသတ်မှတ်တော့ဘဲ level ပြောင်းရင်လည်း ဖွင့်လျက် ရှိနေပါတယ်။ `--effort ultracode` နဲ့ Agent SDK ရဲ့ `effortLevel: "ultracode"` ကတော့ `xhigh` ကို သတ်မှတ်ဆဲ ဖြစ်ပါတယ်။

<a id="safety-classifier-fallback-on-opus-5"></a>

### Opus 5 ပေါ်က Safety-Classifier Fallback

([Overload နဲ့ unavailability ကို ကိုင်တွယ်တဲ့) `fallbackModel` setting](#fallback-models-fallbackmodel) နဲ့ သီးခြားအနေနဲ့ safety classifier က request တစ်ခုကို flag လုပ်တဲ့အခါ Claude Code က **category အခြေခံ fallback** ကို အသုံးပြုပါတယ်။ Claude Code v2.1.219 ဒါမှမဟုတ် နောက်ပိုင်း version လိုပါတယ်။

- **Opus 5**: Cybersecurity အတွက် flag ခံရတဲ့ request တွေကို Opus 4.8 ပေါ်မှာ ပြန် run ပါတယ်။ Biology အတွက် flag ခံရတဲ့ request တွေကတော့ refusal နဲ့ ပြီးဆုံးပါတယ်၊ ဘာလို့လဲဆိုတော့ Opus 5 က fallback model မပါတဲ့ သူ့ကိုယ်ပိုင် biology classifier တွေကို run လို့ပါ။ ပထမဆုံး flag ခံရတဲ့ request ကစပြီး အဲဒီ refusal တွေကို ရပါတယ်။
- Offensive security ဒါမှမဟုတ် biology ပိုင်းက workload တွေ — penetration testing၊ Capture the Flag (CTF) လေ့ကျင့်ခန်းတွေ နဲ့ biology နဲ့ နီးစပ်တဲ့ codebase တွေ — က fallback ကို မကြာခဏ trigger လုပ်ပြီး ပထမဆုံး request မှာတင် ဖြစ်တတ်ပါတယ်။

ဒီမှာ ဘာကြောင့် အရေးကြီးလဲ: [security-review subagent တွေ](../04-subagents/README.md) ဒါမှမဟုတ် CTF/pentest အလုပ်တွေကို Opus 5 ပေါ်မှာ run ရင် cybersecurity prompt တွေအတွက် Opus 4.8 ပေါ်မှာ တိတ်တဆိတ် ပြန် run တာ (effort ceiling နဲ့ context window မတူပါ)၊ biology နဲ့ နီးစပ်တဲ့ prompt တွေအတွက် တိုက်ရိုက် refusal တွေကို မျှော်လင့်ထားပါ။ ဒီ behavior က အနှောင့်အယှက်ဖြစ်ရင် တခြား model တစ်ခုကို တိတိကျကျ pin လုပ်ပါ။

**Switch ကို ထိန်းချုပ်ခြင်း** — `switchModelsOnFlag` setting (v2.1.170+၊ default `true`) က fallback ကို တိတ်တဆိတ် လုပ်မလုပ် ဆုံးဖြတ်ပါတယ်။ `false` လို့ သတ်မှတ်ရင် Claude Code က ရပ်ပြီး model ပြောင်းမလား prompt ကို edit လုပ်မလား ရွေးခွင့်ပေးပါတယ်။ ဒီရပ်တာက main conversation အတွက်ပဲ ဖြစ်ပါတယ်: subagent က ဘယ်တော့မှ မရပ်ပါဘူး၊ ဒါကြောင့် **Ask each time** (`false`) နဲ့ဆိုရင် flag ခံရတဲ့ subagent request က model မပြောင်းဘဲ fail ဖြစ်ပါတယ် (v2.1.318၊ အရင် version တွေမှာ fallback model ပေါ်မှာ ပြန် run ခဲ့ပါတယ်)။ `/config` မှာ **Switch models when a message is flagged** အဖြစ် ပေါ်ပါတယ်။

```json
{
  "switchModelsOnFlag": false
}
```

<a id="benefits-of-extended-thinking"></a>

### Extended Thinking ရဲ့ အကျိုးကျေးဇူးတွေ

- **နက်နဲတဲ့ reasoning**: ရှုပ်ထွေးတဲ့ ပြဿနာတွေအကြောင်း ပိုကြာကြာ စဉ်းစားပါတယ်
- **ပိုကောင်းတဲ့ architecture ဆုံးဖြတ်ချက်တွေ**: ပြည့်စုံတဲ့ အကဲဖြတ်မှုနဲ့ သိရှိနားလည်ပြီး ရွေးချယ်ပါတယ်
- **Edge case တွေကို ထည့်စဉ်းစားခြင်း**: ဖြစ်နိုင်တဲ့ ပြဿနာနဲ့ အခြေအနေတွေကို ဆင်ခြင်ပါတယ်
- **သေချာတဲ့ ခွဲခြမ်းစိတ်ဖြာမှု**: ရှုပ်ထွေးတဲ့ ပြဿနာဖြေရှင်းမှုအတွက် စနစ်တကျ နည်းလမ်း

<a id="example-architectural-decision"></a>

### နမူနာ: Architecture ဆုံးဖြတ်ချက်

```
User: ultrathink Should we use microservices or a monolith for our e-commerce platform?

Claude: Let me think through this architectural decision carefully...

<extended_thinking>
## Context Analysis
- Team size: 5 developers
- Expected traffic: 10k daily users initially
- Need to scale to 100k+ users
- Limited DevOps resources
- 6-month timeline to MVP

## Approach 1: Microservices
Pros:
+ Independent scaling
+ Technology flexibility
+ Team independence
+ Fault isolation

Cons:
- Operational complexity
- Network overhead
- Distributed tracing needed
- Requires DevOps expertise
- Slower initial development

## Approach 2: Monolith
Pros:
+ Simpler deployment
+ Faster initial development
+ Easier debugging
+ Lower operational overhead
+ Single codebase

Cons:
- Scaling challenges later
- All-or-nothing deployments
- Technology lock-in
- Potential for tight coupling

## Decision Factors
1. Team size (5 devs) → Favors monolith
2. DevOps resources (limited) → Favors monolith
3. Timeline (6 months) → Favors monolith
4. Future scale (100k users) → Achievable with monolith + caching
5. Complexity budget → Limited

## Recommendation
Start with a **modular monolith**:
- Single deployment unit
- Clear module boundaries
- Clean interfaces between modules
- Prepare for future extraction to microservices if needed

This gives you:
✓ Fast initial development
✓ Low operational complexity
✓ Option to extract services later
✓ Clear architecture

Migration path: When you reach 50k+ users or specific modules need independent scaling, extract those modules into microservices.
</extended_thinking>

**Recommendation**: Implement a modular monolith with clean module boundaries.

This approach balances your current constraints (team size, timeline, DevOps resources) with future scalability needs. You can migrate specific modules to microservices later when there's a clear business need.
```

<a id="extended-thinking-configuration"></a>

### Extended Thinking Configuration

Extended thinking ကို environment variable၊ keyboard shortcut နဲ့ CLI flag တွေနဲ့ ထိန်းချုပ်ပါတယ်:

```bash
# Thinking token budget ကို သတ်မှတ်ပါ
export MAX_THINKING_TOKENS=16000

# Effort level ကို သတ်မှတ်ပါ (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Opus 4.7၊ Opus 4.6၊ Sonnet 4.6): low (○)၊ medium (◐)၊ high (●)၊ xhigh (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7) ဒါမှမဟုတ် max — Opus 5 နဲ့ Opus 4.8 မှာ default က high
export CLAUDE_CODE_EFFORT_LEVEL=high
```

Session အတွင်းမှာ `Alt+T` / `Option+T` နဲ့ toggle လုပ်ပါ၊ `/effort` နဲ့ effort ကို သတ်မှတ်ပါ ဒါမှမဟုတ် `/config` ကနေ configure လုပ်ပါ။

> **Lean system prompt (v2.1.154):** Lean system prompt က အခု Haiku 4.5၊ Sonnet 5၊ Opus 4.7 နဲ့ အဲဒီ family တွေထဲက အရင် model တွေကလွဲပြီး model အားလုံးအတွက် **default** ဖြစ်ပါပြီ (Haiku 5.5 နဲ့ Sonnet 5.5 ကလည်း သုံးပါတယ်)။ Opus 5 နဲ့ Opus 4.8 ပေါ်က အခြေခံ token overhead ကို လျှော့ချပေးပါတယ်။

---

<a id="auto-mode"></a>

## Auto Mode

Auto Mode ဆိုတာ action တစ်ခုစီကို မလုပ်ခင် background safety classifier နဲ့ စစ်ဆေးတဲ့ permission mode တစ်ခု ဖြစ်ပါတယ်။ အန္တရာယ်ရှိတဲ့ operation တွေကို block လုပ်ရင်း Claude ကို ကိုယ်တိုင် အလုပ်လုပ်ခွင့်ပေးပါတယ်။ Plan အားလုံးမှာ ရနိုင်ပေမဲ့ သင့်လျော်တဲ့ model တစ်ခု လိုပါတယ် (Anthropic API နဲ့ Claude Platform on AWS မှာ Claude Opus 4.6 ဒါမှမဟုတ် နောက်ပိုင်း၊ Sonnet 4.6 ဒါမှမဟုတ် နောက်ပိုင်း၊ Haiku 5.5 ဒါမှမဟုတ် Fable model တစ်ခု၊ Bedrock၊ Vertex၊ Foundry နဲ့ sign in ဝင်ထားတဲ့ Claude apps gateway session တွေမှာ Sonnet 5 ဒါမှမဟုတ် နောက်ပိုင်း၊ Opus 4.7 ဒါမှမဟုတ် နောက်ပိုင်း၊ Haiku 5.5 ဒါမှမဟုတ် Fable model တစ်ခု)။ `ANTHROPIC_BASE_URL` မှာရှိတဲ့ gateway နောက်ကွယ်မှာ auto mode က Haiku 4.5 ကို ငြင်းသလိုပဲ gateway နာမည်ထဲမှာ "haiku" ပါတဲ့ model ကို (`claude-haiku-5-5` ကလွဲပြီး) ငြင်းပါတယ် (v2.1.323)။ Team နဲ့ Enterprise မှာ default အနေနဲ့ ဖွင့်ထားပါတယ် — administrator တွေက managed settings ထဲမှာ organization အတွက် ပိတ်နိုင်ပါတယ်။

<a id="requirements"></a>

### လိုအပ်ချက်တွေ

သင့် account က အောက်ပါ လိုအပ်ချက်အားလုံးနဲ့ ကိုက်ညီမှပဲ auto mode ကို ရနိုင်ပါတယ်:

- **Plan**: Plan အားလုံး။
- **Organization**: Team နဲ့ Enterprise မှာ auto mode ကို default အနေနဲ့ ရနိုင်ပါတယ်။ Administrator တွေက managed settings ထဲမှာ `permissions.disableAutoMode` ကို `"disable"` လို့ သတ်မှတ်ပြီး organization အတွက် ပိတ်နိုင်ပါတယ်။
- **Model**: Anthropic API နဲ့ Claude Platform on AWS မှာ — Claude Opus 4.6 ဒါမှမဟုတ် နောက်ပိုင်း၊ Sonnet 4.6 ဒါမှမဟုတ် နောက်ပိုင်း၊ Haiku 5.5 ဒါမှမဟုတ် Fable model တစ်ခု။ Amazon Bedrock၊ Google Cloud's Agent Platform (Vertex AI)၊ Microsoft Foundry နဲ့ sign in ဝင်ထားတဲ့ Claude apps gateway session တွေမှာ — Claude Sonnet 5 ဒါမှမဟုတ် နောက်ပိုင်း၊ Opus 4.7 ဒါမှမဟုတ် နောက်ပိုင်း၊ Haiku 5.5 (v2.1.293+) နဲ့ Fable model တွေပဲ ရပါတယ်။ Model အဟောင်းတွေ — Sonnet 4.5၊ Opus 4.5၊ Haiku 4.5 နဲ့ claude-3 model တွေ — ကို ဘယ် provider မှာမှ support မလုပ်ပါဘူး။
- **Provider**: Anthropic API၊ Claude Platform on AWS၊ Amazon Bedrock၊ Google Cloud's Agent Platform (Vertex AI)၊ Microsoft Foundry နဲ့ sign in ဝင်ထားတဲ့ Claude apps gateway session တွေမှာ default အနေနဲ့ ရနိုင်ပါတယ်။ v2.1.158 ကနေ v2.1.206 အထိ Anthropic API နဲ့ Claude Platform on AWS ကလွဲပြီး ကျန်တာအားလုံးမှာ `CLAUDE_CODE_ENABLE_AUTO_MODE=1` ကို မသတ်မှတ်မချင်း auto mode ပိတ်ထားခဲ့ပါတယ်။ v2.1.207 က အဲဒီလိုအပ်ချက်ကို ဖယ်ရှားခဲ့ပါတယ်။ Variable ကို compatibility အတွက် လက်ခံဆဲဖြစ်ပေမဲ့ v2.1.207 ကစပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။
- **Classifier**: Token ကုန်ကျစရိတ် ထပ်တိုးပါတယ်၊ Enterprise plan နဲ့ Claude API account တွေကလွဲပြီး ပါ။ အဲဒီမှာတော့ v2.1.278+ က စစ်ဆေးမှုကို server-side မှာ အခမဲ့ run ပါတယ်

<a id="enabling-auto-mode"></a>

### Auto Mode ကို ဖွင့်ခြင်း

```bash
# Permission mode မသတ်မှတ်ထားရင် interactive session တွေက auto mode နဲ့ စပါတယ် (v2.1.284+)
# တိတိကျကျ ရွေးဖို့၊ ဥပမာ သင့် settings က တခြား mode ကို default ထားတဲ့အခါ:
claude --permission-mode auto

# ဒါမှမဟုတ် REPL ထဲမှာ Shift+Tab နဲ့ လှည့်ပြောင်းပါ
```

> **v2.1.111 update**: Auto mode က `--enable-auto-mode` flag ကို မလိုတော့ပါဘူး။ Max subscriber တွေက Opus 4.7 ပေါ်မှာ တိုက်ရိုက် သုံးနိုင်ပါတယ်။

> **v2.1.158 update**: Auto mode ကို Opus 4.7/4.8 အတွက် Bedrock၊ Vertex နဲ့ Foundry မှာ `CLAUDE_CODE_ENABLE_AUTO_MODE=1` နောက်ကွယ်ကနေ ရနိုင်လာပါတယ်။
>
> **v2.1.207 update**: အဲဒီ opt-in လိုအပ်ချက်ကို ဖယ်ရှားခဲ့ပါတယ်။ Auto mode ကို အခု Bedrock၊ Vertex AI၊ Microsoft Foundry နဲ့ sign in ဝင်ထားတဲ့ Claude apps gateway session တွေမှာ Claude Sonnet 5၊ Opus 4.7၊ Opus 4.8 နဲ့ Fable 5 (နဲ့ v2.1.219 ကစပြီး Opus 5) အတွက် default အနေနဲ့ ရနိုင်ပါတယ် — flag ဒါမှမဟုတ် env var မလိုပါဘူး။ Administrator တွေက managed settings ထဲက `disableAutoMode` နဲ့ ပိတ်နိုင်ပါတယ်။ `CLAUDE_CODE_ENABLE_AUTO_MODE` ကို compatibility အတွက် လက်ခံဆဲဖြစ်ပေမဲ့ v2.1.207 ကစပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။

ဒါမှမဟုတ် default permission mode အဖြစ် သတ်မှတ်ပါ:

```bash
claude --permission-mode auto
```

Config ကနေ သတ်မှတ်ခြင်း:
```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```

<a id="how-the-classifier-works"></a>

### Classifier အလုပ်လုပ်ပုံ

Background classifier က action တစ်ခုစီကို အောက်ပါ ဆုံးဖြတ်ချက်အစဉ်အတိုင်း အကဲဖြတ်ပါတယ်:

1. **Allow/deny rule တွေ** -- တိတိကျကျ သတ်မှတ်ထားတဲ့ permission rule တွေကို အရင်စစ်ပါတယ်
2. **Read-only/edit တွေကို အလိုအလျောက် approve** -- File read နဲ့ edit တွေက အလိုအလျောက် ဖြတ်သွားပါတယ်
3. **Classifier** -- Background classifier က action ကို စစ်ဆေးပါတယ်
4. **Fallback** -- ဆက်တိုက် 3 ကြိမ် ဒါမှမဟုတ် စုစုပေါင်း 20 ကြိမ် block ခံရပြီးနောက် prompt ပြန်မေးတဲ့ပုံစံကို ပြန်သွားပါတယ်

<a id="default-blocked-actions"></a>

### Default အနေနဲ့ Block လုပ်တဲ့ Action တွေ

Auto mode က default အနေနဲ့ အောက်ပါတွေကို block လုပ်ပါတယ်:

| Block လုပ်တဲ့ Action | နမူနာ |
|----------------|---------|
| Shell ဆီ pipe လုပ်တဲ့ install တွေ | `curl \| bash` |
| အရေးကြီး data ကို အပြင်ပို့ခြင်း | API key၊ credential တွေကို network ကနေ |
| Production deploy တွေ | Production ကို ပစ်မှတ်ထားတဲ့ deploy command တွေ |
| အစုလိုက် ဖျက်ခြင်း | Directory ကြီးတွေပေါ် `rm -rf` |
| IAM ပြောင်းလဲမှုတွေ | Permission နဲ့ role ပြင်ဆင်မှုတွေ |
| Main ကို force push လုပ်ခြင်း | `git push --force origin main` |

> **ဆုံးဖြတ်ချက် ပိုများများ classifier ဆီ ရွှေ့ခဲ့ (v2.1.218)**: Classifier က `rm -rf /` နဲ့ `rm -rf ~` လိုမျိုး filesystem root ဒါမှမဟုတ် home directory ကို ပစ်မှတ်ထားတဲ့ ဖျက်မှုတွေကိုလည်း ဆုံးဖြတ်ပါတယ်၊ ဖျက်မှုက command ဒါမှမဟုတ် process substitution ထဲမှာ ရှိနေရင်လည်း အပါအဝင်ပါ။ v2.1.218 မတိုင်ခင်က ရိုးရိုးပုံစံတွေက approval မေးခဲ့ပြီး substitution ပုံစံတွေက v2.1.208 ကနေ v2.1.217 အထိ မေးခဲ့ပါတယ်။ Background-`&` နဲ့ သံသယဖြစ်ဖွယ် Windows path စစ်ဆေးမှုတွေကလည်း permission dialog တွေ မဖွင့်တော့ပါဘူး — classifier က ဆုံးဖြတ်ပါတယ်။ v2.1.281 ကစပြီး ဒီလို အသိအမှတ်ပြုထားတဲ့ critical-path ဖျက်မှုတွေက auto mode မှာ ပြန်မေးပါတယ်၊ terminal ထဲမှာ 2 မိနစ် countdown နဲ့၊ တခြားနေရာမှာ ချက်ချင်း ငြင်းပါတယ်။ `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` ရှိမှပဲ classifier က ဆုံးဖြတ်ပါတယ်။

<a id="default-allowed-actions"></a>

### Default အနေနဲ့ ခွင့်ပြုတဲ့ Action တွေ

| ခွင့်ပြုတဲ့ Action | နမူနာ |
|-------------------|---------|
| Local file operation တွေ | Project file တွေကို read၊ write၊ edit |
| ကြေညာထားတဲ့ dependency install တွေ | Manifest ကနေ `npm install`၊ `pip install` |
| Read-only HTTP | Documentation ယူဖို့ `curl` |
| လက်ရှိ branch ကို push လုပ်ခြင်း | `git push origin feature-branch` |

<a id="configuring-auto-mode"></a>

### Auto Mode ကို Configure လုပ်ခြင်း

**Default rule တွေကို JSON အဖြစ် print လုပ်ခြင်း**:
```bash
claude auto-mode defaults
```

**Default auto-mode configuration ကို ပြန်ထားခြင်း** (v2.1.212)၊ confirmation prompt နဲ့ (`--yes` နဲ့ ကျော်နိုင်):
```bash
claude auto-mode reset
claude auto-mode reset --yes
```

Enterprise deployment တွေအတွက် `autoMode.environment` managed setting နဲ့ **ယုံကြည်ရတဲ့ infrastructure ကို configure လုပ်ပါ**။ ဒါက administrator တွေကို ယုံကြည်ရတဲ့ CI/CD environment၊ deployment target နဲ့ infrastructure pattern တွေကို သတ်မှတ်ခွင့်ပေးပါတယ်။

**`/auto-mode-setup` နဲ့ environment entry တွေကို မူကြမ်းရေးခြင်း**: လမ်းညွှန်ပေးတဲ့ ဒီ command က project နဲ့ မကြာသေးခင်က session တွေကို ဖတ်ပြီး `autoMode.environment` (တခါတလေ rule) entry တွေကို အဆိုပြုပါတယ်၊ လက်ခံရင် `~/.claude/settings.json` ထဲ ရေးပါတယ်။ Pro၊ Max၊ Ultra နဲ့ Team မှာ v2.1.228+ (native Windows မှာ v2.1.233+) လိုပါတယ်။ Enterprise နဲ့ Claude Console API key တွေမှာ v2.1.283+ လိုပါတယ်။ v2.1.304 ကစပြီး Bedrock၊ Vertex၊ Foundry မှာနဲ့ telemetry ပိတ်ထားရင်လည်း အလုပ်လုပ်ပါတယ်။

<a id="extending-defaults-with-defaults-v21118"></a>

#### `"$defaults"` နဲ့ default တွေကို ချဲ့ထွင်ခြင်း (v2.1.118)

v2.1.118 ကစပြီး `autoMode.allow`၊ `autoMode.soft_deny` နဲ့ `autoMode.environment` တို့က built-in list ကို အစားမထိုးဘဲ သင့် rule တွေကို **ထပ်ဖြည့်ပေးတဲ့** `"$defaults"` token ကို လက်ခံပါတယ်။ v2.1.118 မတိုင်ခင်က user သတ်မှတ်တဲ့ array တိုင်းက built-in တွေကို တိတ်တဆိတ် overwrite လုပ်ခဲ့ပါတယ်။ `"$defaults"` မပါတဲ့ array က အဲဒီ section ရဲ့ built-in တွေကို အစားထိုးဆဲ ဖြစ်ပါတယ်၊ ဒါပေမဲ့ v2.1.316 ကစပြီး အဲဒါမပါတဲ့ `allow` list က scheduled-task prompt တွေအတွက် built-in rule ကို ထိန်းထားပါတယ်။

<a id="unconditional-blocks-with-automodehard_deny-v21136"></a>

#### `autoMode.hard_deny` နဲ့ ခြွင်းချက်မရှိ block လုပ်ခြင်း (v2.1.136)

`autoMode.hard_deny` (v2.1.136+) ဆိုတာ **user ရည်ရွယ်ချက်ကို ဘယ်လိုခန့်မှန်းခန့်မှန်း** action အမျိုးအစားတစ်ခုကို block လုပ်တဲ့ classifier rule array တစ်ခု ဖြစ်ပါတယ်။ Auto mode မှာ ဘယ်တော့မှ မ run ရမယ့် action တွေအတွက် သုံးပါ — ဥပမာ root path တွေပေါ် `rm -rf` ဒါမှမဟုတ် protected branch တွေပေါ် `git push --force`။ `soft_deny` နဲ့ မတူဘဲ hard-deny rule တွေကို classifier က ညှိနှိုင်းလို့ မရပါဘူး။

```json
{
  "autoMode": {
    "hard_deny": ["Bash(rm -rf /:*)", "Bash(git push --force*)"]
  }
}
```

**`"$defaults"` မပါရင် (အဲဒီ section ရဲ့ built-in တွေကို အစားထိုးပါတယ် — v2.1.118 မတိုင်ခင်က တစ်ခုတည်းသော behavior):**

```json
{
  "autoMode": {
    "allow": ["Bash(gh pr list:*)"]
  }
}
```

**နောက်ပိုင်း (built-in တွေကို ချဲ့ထွင်ပါတယ် — v2.1.118+):**

```json
{
  "autoMode": {
    "allow": ["$defaults", "Bash(gh pr list:*)"],
    "soft_deny": ["$defaults", "Bash(kubectl delete:*)"],
    "environment": ["$defaults", "trusted-ci.internal"]
  }
}
```

ပါလာတဲ့ အခြေခံ rule တွေကို ထိန်းထားရင်း organization ဒါမှမဟုတ် project အလိုက် ထပ်ဖြည့်ချက်တွေကို အပေါ်က ထပ်ဆင့်ဖို့ `"$defaults"` ကို သုံးပါ။

<a id="classifying-every-shell-command-with-automodeclassifyallshell-v21193"></a>

#### `autoMode.classifyAllShell` နဲ့ shell command တိုင်းကို classify လုပ်ခြင်း (v2.1.193)

`autoMode.classifyAllShell` (boolean၊ v2.1.193+) က Bash/PowerShell command **အားလုံး** ကို auto-mode classifier ကနေ ဖြတ်စေပါတယ်။ Session ထဲက shell command တိုင်းကို classifier က စစ်ဆေးစေချင်ရင် ဖွင့်ပါ။

```json
{
  "autoMode": {
    "classifyAllShell": true
  }
}
```

အဲဒီ release မှာပဲ auto mode က action တစ်ခုကို block လုပ်တဲ့အခါ **ငြင်းရတဲ့ အကြောင်းရင်း** ကို ပြပါတယ် — transcript၊ denial toast နဲ့ `/permissions` အောက်က **Recently blocked** tab (v2.1.314 မတိုင်ခင်က Recently denied လို့ ခေါ်ခဲ့) မှာ မြင်ရပါတယ် (v2.1.193+)။

<a id="built-in-intent-based-protection-v21183"></a>

#### Built-in ရည်ရွယ်ချက်အခြေခံ ကာကွယ်မှု (v2.1.183)

User configure လုပ်တဲ့ `hard_deny` နဲ့ သီးခြားအနေနဲ့ ဒီ session မှာ သင်ကိုယ်တိုင် တိတိကျကျ မတောင်းဆိုခဲ့ရင် auto mode က အောက်ပါ အဖျက်အဆီး command တွေကို default အနေနဲ့ block လုပ်ပါတယ်:

- `git reset --hard`၊ `git checkout -- .`၊ `git clean -fd`၊ `git stash drop`
- `git commit --amend` (ဒီ session မှာ agent က commit ကို မလုပ်ခဲ့တဲ့အခါ)
- `terraform destroy`၊ `pulumi destroy`၊ `cdk destroy` (သတ်မှတ်ထားတဲ့ stack ကို တောင်းဆိုထားခြင်း မရှိရင်)

ဒါက ခန့်မှန်းထားတဲ့ ရည်ရွယ်ချက်ပေါ် အခြေခံတဲ့ built-in default ကာကွယ်မှု ဖြစ်ပါတယ် — ဒါတွေကို `hard_deny` ထဲ ကိုယ်တိုင် ထည့်စရာ မလိုပါဘူး။

<a id="fallback-behavior"></a>

### Fallback Behavior

Classifier က မသေချာတဲ့အခါ auto mode က user ကို prompt မေးတဲ့ပုံစံ ပြန်သွားပါတယ်:
- Classifier block **ဆက်တိုက် 3 ကြိမ်** ပြီးနောက်
- Session တစ်ခုမှာ classifier block **စုစုပေါင်း 20 ကြိမ်** ပြီးနောက်

ဒါက classifier က action တစ်ခုကို ယုံကြည်စိတ်ချစွာ approve မလုပ်နိုင်တဲ့အခါ user က ထိန်းချုပ်မှုကို အမြဲရှိနေစေပါတယ်။

<a id="seeding-auto-mode-equivalent-permissions"></a>

### Auto Mode နဲ့ တူညီတဲ့ Permission တွေကို ကြိုထည့်ခြင်း

Background classifier မပါတဲ့ ပိုရိုးရှင်းတဲ့ နည်းလမ်း လိုချင်ရင် `~/.claude/settings.json` ထဲကို ဘေးကင်းတဲ့ permission rule တွေရဲ့ conservative baseline တစ်ခု ကြိုထည့်နိုင်ပါတယ်။ Script က read-only နဲ့ local-inspection rule တွေနဲ့ စပြီး edit၊ test၊ local git write၊ package install နဲ့ GitHub write action တွေကို လိုချင်မှပဲ opt in လုပ်ခွင့်ပေးပါတယ်။

**File:** `09-advanced-features/setup-auto-mode-permissions.py`

```bash
# ဘာတွေ ထည့်မလဲ preview ကြည့်ပါ (ပြောင်းလဲမှု မရေးပါ)
python3 09-advanced-features/setup-auto-mode-permissions.py --dry-run

# Conservative baseline ကို apply လုပ်ပါ
python3 09-advanced-features/setup-auto-mode-permissions.py

# လိုအပ်မှပဲ capability ထပ်ထည့်ပါ
python3 09-advanced-features/setup-auto-mode-permissions.py --include-edits --include-tests
python3 09-advanced-features/setup-auto-mode-permissions.py --include-git-write --include-packages
```

Script က အောက်ပါ category တွေမှာ rule တွေ ထည့်ပါတယ်:

| Category | နမူနာ |
|----------|---------|
| Core read-only tool တွေ | `Read(*)`၊ `Grep(*)`၊ `Agent(*)`၊ `WebSearch(*)`၊ `WebFetch(*)` |
| Local inspection | `Bash(git status:*)`၊ `Bash(git log:*)`၊ `Bash(git diff:*)`၊ `Bash(cat:*)` |
| ရွေးချယ်နိုင်တဲ့ edit တွေ | `Edit(*)` |
| ရွေးချယ်နိုင်တဲ့ test/build | `Bash(pytest:*)`၊ `Bash(python3 -m pytest:*)`၊ `Bash(cargo test:*)` |
| ရွေးချယ်နိုင်တဲ့ git write တွေ | `Bash(git add:*)`၊ `Bash(git commit:*)`၊ `Bash(git checkout:*)`၊ `Bash(git switch:*)`၊ `Bash(git stash:*)`၊ `Bash(git tag:*)` |
| Package manager တွေ | `Bash(npm ci:*)`၊ `Bash(npm install:*)`၊ `Bash(pip install:*)`၊ `Bash(pip3 install:*)` |
| Build & test | `Bash(make:*)`၊ `Bash(pytest:*)`၊ `Bash(go test:*)` |
| အသုံးများ shell | `Bash(ls:*)`၊ `Bash(cat:*)`၊ `Bash(wc:*)` |
| GitHub CLI | `Bash(gh pr view:*)`၊ `Bash(gh pr create:*)`၊ `Bash(gh issue list:*)` |

အန္တရာယ်ရှိတဲ့ operation တွေ (`rm -rf`၊ `sudo`၊ force push၊ `DROP TABLE`၊ `terraform destroy` စတာတွေ) ကို ရည်ရွယ်ချက်ရှိရှိ ချန်ထားပါတယ်။ Script က idempotent ဖြစ်ပါတယ် — နှစ်ခါ run ရင်လည်း rule တွေ ထပ်မနေပါဘူး။

---

<a id="background-tasks"></a>

## Background Task တွေ

Background task တွေက ကြာရှည်တဲ့ operation တွေကို conversation ကို မပိတ်ဆို့ဘဲ run ခွင့်ပေးပါတယ်။

<a id="what-are-background-tasks"></a>

### Background Task တွေ ဆိုတာ ဘာလဲ?

Background task တွေက သင် ဆက်အလုပ်လုပ်နေတုန်း asynchronous အနေနဲ့ run ပါတယ်:
- ကြာရှည်တဲ့ test suite တွေ
- Build process တွေ
- Database migration တွေ
- Deployment script တွေ
- Analysis tool တွေ

**အခြေခံ အသုံးပြုပုံ:**
```bash
User: Run tests in background

Claude: Started task bg-1234

/tasks    # Background အလုပ် (shell နဲ့ subagent) တွေကို ကြည့်ပြီး စီမံပါ၊ ဒီကနေ task ကို ရပ်နိုင်ပါတယ်
Ctrl+B    # Run နေတဲ့ Bash command ဒါမှမဟုတ် agent ကို background ဆီ ရွှေ့ပါ
```

<a id="starting-background-tasks"></a>

### Background Task တွေကို စတင်ခြင်း

```
User: Run the full test suite in the background

Claude: Starting tests in background (task-id: bg-1234)
You can continue working while tests run.

[You can continue the conversation]

User: Meanwhile, let's refactor the auth module

Claude: [Works on auth module while tests run in background]

[Later, when tests complete]

Claude: 📢 Background task bg-1234 completed:
✅ 245 tests passed
❌ 3 tests failed
View results: /tasks
```

<a id="managing-background-tasks"></a>

### Background Task တွေကို စီမံခြင်း

Run နေတဲ့ shell နဲ့ subagent တွေကို စာရင်းပြဖို့၊ တစ်ခုကို ဖွင့်ပြီး output ကြည့်ဖို့ ဒါမှမဟုတ် ရပ်ဖို့ `/tasks` (alias `/bashes`) ကို run ပါ။ v2.1.319 ကစပြီး **Earlier in this session** row က ပြီးသွားတဲ့ subagent တွေကို စာရင်းပြပြီး restart လုပ်ပြီးနောက်မှာတောင် ပြန်ဖွင့်ကာ message ပို့နိုင်ပါတယ်။ v2.1.321 ကစပြီး character 1,000 ကျော်တဲ့ command အတွက် background command notification နဲ့ `TaskStop` ရလဒ်တွေက Claude ကို command ရဲ့ အစနဲ့ အဆုံးကိုပဲ ပြလို့ context သက်သာပါတယ်။ `/task` subcommand တွေ မရှိပါဘူး။

```text
User: /tasks

[Opens the background-work view: running shells and subagents,
 including subagents that have finished. Select one to see its
 output, or stop it from here.]
```

<a id="example-parallel-development"></a>

### နမူနာ: အပြိုင် Development

```
User: Run the build in the background

Claude: Starting build... (task-id: bg-5001)

User: Also run the linter in background

Claude: Starting linter... (task-id: bg-5002)

User: While those run, let's implement the new API endpoint

Claude: [Implements API endpoint while build and linter run]

[10 minutes later]

Claude: 📢 Build completed successfully (bg-5001)
📢 Linter found 12 issues (bg-5002)

User: Show me the linter issues

Claude: [Shows linter output from bg-5002]
```

<a id="configuration"></a>

### Configuration

Background task တွေအတွက် `settings.json` block မရှိပါဘူး။ Feature ကို environment variable တစ်ခုနဲ့ ထိန်းချုပ်ပါတယ်:

```bash
# Background Bash/subagent run တွေနဲ့ Ctrl+B ကို ပိတ်ပါ (MCP task တွေနဲ့ Monitor tool ကတော့ background မှာ ဆက် run ပါတယ်)
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
```

Concurrency ကလည်း background-task setting မဟုတ်ပါဘူး — agent ဘယ်နှခု တစ်ပြိုင်နက် run မလဲဆိုတာကို `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (default `20`) က ထိန်းချုပ်ပါတယ်။

Background Bash နဲ့ PowerShell command တွေမှာ ကြီးကြပ်သူမရှိတဲ့ session တွေမှာပဲ အချိန်ကန့်သတ်ချက် ရှိပါတယ် (v2.1.288): `-p` run၊ Agent SDK session၊ CI ဒါမှမဟုတ် cloud session မှာ `run_in_background` နဲ့ စတင်ခဲ့တဲ့ command က သူ့ `timeout` ပြီးရင် ရပ်ပါတယ် — default 30 မိနစ် (prompt ကို `--input-format stream-json` နဲ့ မဟုတ်ဘဲ text အဖြစ် ပေးတဲ့ `-p` run မှာ 10 မိနစ်)၊ အများဆုံး 2 နာရီ — ရပ်လိုက်တဲ့အခါ Claude ကို အကြောင်းကြားပါတယ်။ Terminal၊ desktop app ဒါမှမဟုတ် VS Code session ထဲက background command တွေမှာ အချိန်ကန့်သတ်ချက် မရှိပါဘူး (v2.1.285–v2.1.287 မှာ session တိုင်းကို ကန့်သတ်ခဲ့ပါတယ်)။

---

<a id="monitor-tool-event-driven-streams"></a>

## Monitor Tool (Event-Driven Stream တွေ)

> **v2.1.98 မှာ အသစ်**: Monitor tool က Claude ကို background command တစ်ခုရဲ့ stdout ကို စောင့်ကြည့်ပြီး ကိုက်ညီတဲ့ event ပေါ်လာတာနဲ့ ချက်ချင်း တုံ့ပြန်ခွင့်ပေးပါတယ် — ကြာရှည်တဲ့ process တွေကို စောင့်ဖို့ polling loop နဲ့ `sleep` ကို အစားထိုးပါတယ်။

Monitor က stdout ကို ရေးတဲ့ ဘယ် shell command နဲ့မဆို ချိတ်ဆက်ပါတယ်။ Command ရဲ့ stdout line တစ်ကြောင်းစီက session ကို နိုးစေတဲ့ notification တစ်ခု ဖြစ်လာပါတယ်။ Claude က command ကို သတ်မှတ်ပြီး harness က output ကို stream လုပ်ကာ event တွေ ဖြစ်လာတာနဲ့ ပို့ပေးပါတယ်။ နောက်ကွယ်က process တွေကို စတင်ဖို့ ဆက်စပ် [Background Task တွေ](#background-tasks) section ကို ကြည့်ပါ။

Monitor က WebSocket တစ်ခုကို ဖွင့်ပြီး ဝင်လာတဲ့ message တစ်ခုစီကို event အဖြစ်လည်း သဘောထားနိုင်ပါတယ်။ v2.1.319 ကစပြီး Bash command တိုင်းပေါ်က deny rule (`Bash` ဒါမှမဟုတ် `Bash(*)`) က ဒီ watch တွေကို ငြင်းပြီး အဲဒီလို ask rule အောက်မှာ အမြဲမေးပါတယ် — Monitor allow rule၊ `bypassPermissions` mode ဒါမှမဟုတ် auto mode classifier က သင့်ကိုယ်စား approve မလုပ်နိုင်ပါဘူး။ Proxy နောက်ကွယ်က watch တစ်ခုက `could not resolve <host>` နဲ့ fail ဖြစ်ရင် `CLAUDE_CODE_PROXY_RESOLVES_HOSTS=1` နဲ့ restart လုပ်ပါ။

> **Deadline တွေ (v2.1.271)**: Monitor watch တိုင်းမှာ အခု deadline ပါပါတယ် — အများဆုံး 30 မိနစ်၊ ဒါမှမဟုတ် single-prompt `-p` run တွေမှာ 10 မိနစ်။ Deadline ကျော်သွားရင် watch ကို ပြန်တပ်ဆင်နိုင်အောင် Claude ကို အကြောင်းကြားပါတယ်။ ဘယ်တော့မှ timeout မဖြစ်တဲ့ watch တစ်ခုကို တပ်ဆင်ဖို့ နည်းလမ်း မရှိတော့ပါဘူး။

> **ရနိုင်မှု (v2.1.310)**: Amazon Bedrock၊ Claude Platform on AWS၊ Google Cloud's Agent Platform ဒါမှမဟုတ် Microsoft Foundry ပေါ်မှာ၊ ဒါမှမဟုတ် `DISABLE_TELEMETRY` ဒါမှမဟုတ် `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` set လုပ်ထားရင် Monitor က Claude Code v2.1.310 ဒါမှမဟုတ် နောက်ပိုင်း လိုပါတယ်။ Windows မှာ Git Bash လိုပါတယ်။

> **Hook တွေ (v2.1.314)**: `Bash` နဲ့ ကိုက်ညီတဲ့ hook တွေက အခု Monitor tool စတင်တဲ့ shell command တွေပေါ်မှာလည်း run ပါတယ် — block ဒါမှမဟုတ် ask လုပ်နိုင်ပေမဲ့ approve ဒါမှမဟုတ် rewrite မလုပ်နိုင်ပါဘူး — ပြီးတော့ `Monitor(tail *)` လိုမျိုး hook `if` condition က `Bash(tail *)` က Bash ရဲ့ command တွေနဲ့ ကိုက်ညီသလိုပဲ Monitor ရဲ့ command တွေနဲ့ ကိုက်ညီပါတယ်။

<a id="why-it-matters"></a>

### ဘာကြောင့် အရေးကြီးလဲ

`/loop` ဒါမှမဟုတ် `sleep` နဲ့ poll လုပ်တာက ဘာမှ ပြောင်းသည်ဖြစ်စေ မပြောင်းသည်ဖြစ်စေ cycle တိုင်းမှာ API round-trip အပြည့် ကုန်ပါတယ်။ Monitor ကတော့ event မဖြစ်မချင်း တိတ်ဆိတ်နေပြီး command တိတ်နေတုန်း **token သုည** ပဲ သုံးပါတယ်။ Event ဖြစ်လာတဲ့အခါ Claude က ချက်ချင်း တုံ့ပြန်ပါတယ် — နောက် poll tick ကို စောင့်ရတဲ့ နောက်ကျမှု မရှိပါဘူး။ မိနစ်အနည်းငယ်ထက် ကြာကြာ run တဲ့ ဘာမဆိုအတွက် ဒါက poll loop တွေထက် ပိုသက်သာပြီး ပိုမြန်ပါတယ်။

<a id="two-common-patterns"></a>

### အသုံးများတဲ့ ပုံစံ နှစ်မျိုး

**Stream filter တွေ** က ကြာရှည် run နေတဲ့ source ကနေ ဆက်တိုက်ထွက်တဲ့ output ကို စောင့်ကြည့်ပါတယ်။ Command က အဆုံးမရှိ run ပြီး ကိုက်ညီတဲ့ line တိုင်းက event တစ်ခု ဖြစ်ပါတယ်။

```bash
tail -f /var/log/app.log | grep --line-buffered "ERROR"
```

**Poll-and-emit filter တွေ** က source ကို အချိန်အပိုင်းအခြားနဲ့ စစ်ပြီး တစ်ခုခု ပြောင်းမှပဲ emit လုပ်ပါတယ်။ API၊ database ဒါမှမဟုတ် native stream မရှိတဲ့ ဘာမဆိုအတွက် သုံးပါ။

```bash
last=$(date -u +%Y-%m-%dT%H:%M:%SZ)
while true; do
  gh api "repos/owner/repo/issues/123/comments?since=$last" || true
  last=$(date -u +%Y-%m-%dT%H:%M:%SZ)
  sleep 30
done
```

<a id="concrete-example"></a>

### လက်တွေ့ နမူနာ

"Dev server ကို စပြီး error တွေအတွက် monitor လုပ်ပါ။" Claude က server ကို background task အဖြစ် စတင်ပြီး Monitor filter (`tail -F server.log | grep --line-buffered -E "ERROR|FATAL"`) ကို ချိတ်ကာ session က တိတ်သွားပါတယ်။ Log ထဲမှာ error line ပေါ်လာတာနဲ့ Claude က နိုးလာပြီး error ကို ဖတ်ကာ တုံ့ပြန်နိုင်ပါတယ် — server ကို restart လုပ်တာ၊ bug ကို ပြင်တာ ဒါမှမဟုတ် သင့်ကို အကြောင်းကြားတာ — သင်ကိုယ်တိုင် စစ်ကြည့်စရာ မလိုပါဘူး။

> **သတိ**: `grep` ထဲ pipe လုပ်တဲ့အခါ `grep --line-buffered` ကို **အမြဲ** သုံးပါ။ မပါရင် grep က stdout ကို 4KB chunk တွေနဲ့ buffer လုပ်လို့ traffic နည်းတဲ့ stream တွေမှာ event တွေကို မိနစ်ပိုင်းအထိ နောက်ကျစေနိုင်ပါတယ်။ ဒါက လက်တွေ့မှာ Monitor ပျက်တဲ့ နံပါတ် 1 အကြောင်းရင်း ဖြစ်ပါတယ် — filter က တိတ်မနေသင့်ဘဲ တိတ်နေပုံရရင် `--line-buffered` flag ကို အရင်စစ်ပါ။

---

<a id="dynamic-workflows"></a>

## Dynamic Workflow တွေ

> **v2.1.154 မှာ အသစ်**

Dynamic workflow တွေက Claude ကို background [subagent](../04-subagents/README.md) ဆယ်ချီကနေ ရာချီအထိ **deterministic** အနေနဲ့ orchestrate လုပ်ခွင့်ပေးပါတယ် — fan-out၊ pipeline နဲ့ အပြိုင် stage တွေကို model ရဲ့ ချက်ချင်းတီထွင်မှုအပေါ် မထားဘဲ script ထဲမှာ ရေးထားပါတယ်။ Agent တစ်ခုက context window တစ်ခုကိုပဲ ကိုင်ထားနိုင်တဲ့နေရာမှာ workflow က task တစ်ခုကို agent အများအပြားဆီ ခွဲဝေပြီး ရလဒ်တွေကို ပြန်ပေါင်းပါတယ်။

v2.1.219 အရ dynamic workflow တွေက **medium size guideline (agent 10 ခုအောက် ရည်မှန်းပါ)** ကို default ထားပါတယ် — ဒါမှမဟုတ် v2.1.271 ကစပြီး Pro plan နဲ့ sign in ဝင်ထားရင် **small** ကို default ထားပါတယ်။ တခြား size — ဒါမှမဟုတ် ကန့်သတ်ချက်မရှိ — ကို `/config` ထဲက **Dynamic workflow size** ကနေ ရွေးပါ ဒါမှမဟုတ် settings file ထဲမှာ `workflowSizeGuideline` key ကို သတ်မှတ်ပါ။ Run နေတဲ့ workflow ရဲ့ status line က လက်ရှိ size ကို ပြပြီး ပြောင်းဖို့ `/config` ကို ညွှန်ပြပါတယ်။

<a id="when-to-use-them"></a>

### ဘယ်အချိန် သုံးမလဲ

- **ပြည့်စုံတဲ့ coverage** — file/dimension အများအပြားကို အပြိုင် audit ဒါမှမဟုတ် review လုပ်ခြင်း။
- **ယုံကြည်မှု** — သီးခြားရှုထောင့်တွေ ထုတ်ပြီး commit မလုပ်ခင် တွေ့ရှိချက်တွေကို ဆန့်ကျင်ဘက်ကနေ verify လုပ်ခြင်း။
- **Context တစ်ခုထက် ကျော်လွန်တဲ့ scale** — context တစ်ခုတည်းက မဆံ့နိုင်တဲ့ migration ကြီးတွေ၊ ကျယ်ပြန့်တဲ့ sweep တွေ ဒါမှမဟုတ် research။

နားလည်ပြီးသား တစ်ကြိမ်တည်း task အတွက်ဆိုရင် agent တစ်ခု (ဒါမှမဟုတ် တိုက်ရိုက် edit) က မှန်ကန်တဲ့ tool ဖြစ်ဆဲပါ — အလုပ်က fan out ဖြစ်တဲ့အခါ workflow တွေက အကျိုးရှိပါတယ်။

<a id="launching-and-viewing"></a>

### စတင်ခြင်းနဲ့ ကြည့်ခြင်း

- **စတင်ခြင်း**: Task အတွက် workflow တစ်ခု ဖန်တီးဖို့ Claude ကို တောင်းဆိုပါ (ဥပမာ "`src/` ထဲက file တိုင်းကို review လုပ်ဖို့ workflow တစ်ခု run ပါ")။ Claude က orchestration script ကို ရေးပြီး background မှာ run ပါတယ်။
- **ကြည့်ခြင်း**: `/workflows` command က run နေတဲ့နဲ့ ပြီးသွားတဲ့ workflow run တွေကို live progress နဲ့ ပြပါတယ်။
- **`ultracode`**: `/effort` slider (Tab) ထဲက Ultracode toggle ဒါမှမဟုတ် `/effort ultracode [on|off]` နဲ့ ဖွင့်ပါ — ပြီးရင် Claude က session run နေတဲ့ effort level အတိုင်း dynamic workflow တွေကို default အနေနဲ့ orchestrate လုပ်ပါတယ်။ v2.1.284 ကစပြီး toggle က effort level ကို မပြောင်းပါဘူး (အရင်က `xhigh` ကို အတင်းသတ်မှတ်ခဲ့ပါတယ်)။ `--effort ultracode` နဲ့ Agent SDK ရဲ့ `effortLevel: "ultracode"` ကတော့ `xhigh` ကို သတ်မှတ်ဆဲပါ။ `/effort ultracode` က session အတွက်ပဲ တည်ပါတယ်။ Session တိုင်းကို အဲဒါနဲ့ စချင်ရင် settings ထဲမှာ `ultracode` key ကို သတ်မှတ်ပါ (`effortLevel` နဲ့ `CLAUDE_CODE_EFFORT_LEVEL` က `ultracode` ကို လက်မခံပါ)။ (v2.1.160 အရ trigger keyword က `ultracode` ဖြစ်ပါတယ်၊ "workflow" စကားလုံးချည်းသက်သက်က run ကို trigger မလုပ်တော့ပါဘူး။)

Workflow တွေက subagent model ပေါ်မှာ တည်ဆောက်ထားပါတယ် — agent တစ်ခုချင်းစီကို ဘယ်လို သတ်မှတ်ပြီး scope လုပ်လဲဆိုတာ [Subagents](../04-subagents/README.md) မှာ ကြည့်ပါ။

---

<a id="scheduled-tasks"></a>

## Scheduled Task တွေ

Scheduled Task တွေက prompt တွေကို ထပ်ခါထပ်ခါ schedule နဲ့ ဒါမှမဟုတ် တစ်ကြိမ်တည်း reminder အဖြစ် အလိုအလျောက် run ခွင့်ပေးပါတယ်။ Task တွေက session-scoped ဖြစ်ပါတယ် — Claude Code run နေတုန်းမှာပဲ fire ဖြစ်ပါတယ်။ `--resume` ဒါမှမဟုတ် `--continue` နဲ့ ပြန်စတဲ့အခါ Claude Code က သက်တမ်းမကုန်သေးတဲ့ task တွေကို ပြန်ယူပါတယ်၊ အချိန်ကျော်သွားပြီဖြစ်တဲ့ one-shot task တွေနဲ့ self-paced `/loop` ကလွဲပြီးပါ (ပြန်စဖို့ `/loop` ကို ထပ် run ပါ)။ v2.1.72+ ကစပြီး ရနိုင်ပါတယ်။

> **"Routines" က အခု "cloud scheduled tasks" ဖြစ်ပါပြီ (October 2026)**: Anthropic ရဲ့ docs က `/schedule` (alias `/routines`၊ အောက်မှာ ကြည့်ပါ) နဲ့ ဖန်တီးတဲ့ cloud task တွေဖြစ်တဲ့ Routines ကို **cloud scheduled tasks (formerly routines)** လို့ နာမည်ပြောင်းခဲ့ပြီး ဒီစာမျက်နှာက `/loop` နဲ့ cron task တွေကို **session-scoped scheduled tasks** လို့ ခေါ်ပါတယ်။ နာမည်အဟောင်းက `claude.ai/code/routines` URL၊ `/fire` API နဲ့ admin toggle **Scheduled tasks (Was Routines)** မှာ ကျန်နေဆဲပါ။

<a id="the-loop-command"></a>

### `/loop` command

```bash
# တိတိကျကျ သတ်မှတ်ထားတဲ့ interval
/loop 5m check if the deployment finished

# သဘာဝဘာသာစကား
/loop check build status every 30 minutes
```

တိကျတဲ့ scheduling အတွက် standard 5-field cron expression တွေကိုလည်း support လုပ်ပါတယ်။

<a id="one-time-reminders"></a>

### တစ်ကြိမ်တည်း reminder တွေ

သတ်မှတ်ထားတဲ့ အချိန်မှာ တစ်ကြိမ်တည်း fire ဖြစ်မယ့် reminder တွေ သတ်မှတ်ပါ:

```
remind me at 3pm to push the release branch
in 45 minutes, run the integration tests
```

<a id="managing-scheduled-tasks"></a>

### Scheduled task တွေကို စီမံခြင်း

| Tool | ဖော်ပြချက် |
|------|-------------|
| `CronCreate` | Scheduled task အသစ်တစ်ခု ဖန်တီးပါတယ် |
| `CronList` | Active scheduled task အားလုံးကို စာရင်းပြပါတယ်။ v2.1.136 ကစပြီး output မှာ qualifier တွေနဲ့ scheduled prompt body ပါ ပါဝင်လို့ cron တစ်ခုစီ ဘာ run မလဲဆိုတာကို မဖွင့်ဘဲ audit လုပ်နိုင်ပါတယ်။ |
| `CronDelete` | Scheduled task တစ်ခုကို ဖယ်ရှားပါတယ် |

**ကန့်သတ်ချက်နဲ့ behavior**:
- Session တစ်ခုမှာ **scheduled task 50 ခု** အထိ
- Session-scoped — သက်တမ်းမကုန်သေးရင် `--resume`/`--continue` မှာ ပြန်ယူပါတယ်
- ထပ်ခါထပ်ခါ task တွေက ဖန်တီးပြီး **7 ရက်** ကြာရင် အလိုအလျောက် သက်တမ်းကုန်ပါတယ် (နောက်ဆုံးတစ်ကြိမ် fire ဖြစ်ပြီး ကိုယ့်ကိုယ်ကို ဖျက်ပါတယ်)
- Task တွေက Claude Code run နေတုန်းမှာပဲ fire ဖြစ်ပါတယ် — လွတ်သွားတဲ့ fire တွေကို နောက်မှ မလိုက်လုပ်ပါဘူး

> **`allowed-tools` ဒါမှမဟုတ် hook ကြေညာထားတဲ့ skill တွေက အရင်မေးပါတယ် (v2.1.325)**: Changelog က scheduled task တွေနဲ့ `/loop` က `allowed-tools` ဒါမှမဟုတ် hook ကြေညာထားတဲ့ skill တစ်ခုကို run မလုပ်ခင် အခု မေးတယ်လို့ ထပ်ဖြည့်ထားပါတယ်။ ကြီးကြပ်သူမရှိဘဲ run ဖို့ `Skill(name)` ကို `permissions.allow` ထဲ ထည့်ပါ။ Desktop၊ IDE နဲ့ SDK host တွေထဲက "Always allow" က အခု rule ကို သိမ်းလိုက်ရင် အဲဒီ command ကို ထပ်ခွင့်ပြုမှပဲ rule တစ်ခုတည်းကို ကမ်းလှမ်းပါတယ်၊ ဒါကြောင့် အဲဒါကို မှီခိုခဲ့တဲ့ scheduled task တစ်ခုက အခု သင့်ကို စောင့်နိုင်ပါတယ်။ Scheduled tasks docs မှာ ဒီပြောင်းလဲမှု နှစ်ခုလုံးကို မဖော်ပြရသေးပါဘူး။

<a id="behavior-details"></a>

### Behavior အသေးစိတ်

| ရှုထောင့် | အသေးစိတ် |
|--------|--------|
| **Recurring jitter** | နောက် run အထိ ကွာဟချက်ရဲ့ တစ်ဝက်အထိ၊ အများဆုံး 30 မိနစ် နောက်ကျ run ပါတယ်။ `*/5 * * * *` task (`/loop 5m` ဖန်တီးတဲ့ဟာ) က နောက်မကျဘဲ 15 စက္ကန့် စောစပါတယ် |
| **One-shot jitter** | `:00` ဒါမှမဟုတ် `:30` အတွက် schedule လုပ်ထားရင် 90 စက္ကန့်အထိ စောပါတယ် |
| **လွတ်သွားတဲ့ fire တွေ** | နောက်မှ မလိုက်လုပ်ပါ — Claude Code မ run ခဲ့ရင် ကျော်သွားပါတယ် |
| **Persistence** | `--resume`/`--continue` မှာ ပြန်ယူပါတယ်၊ သက်တမ်းကုန်တဲ့ task တွေ၊ အချိန်ကျော်သွားတဲ့ one-shot task တွေနဲ့ self-paced `/loop` ကလွဲပြီးပါ။ လွတ်သွားတဲ့ run တွေကို နောက်မှ မလိုက်လုပ်ပါဘူး |

<a id="cloud-scheduled-tasks"></a>

### Cloud Scheduled Task တွေ

Anthropic infrastructure ပေါ်မှာ run တဲ့ Cloud scheduled task တွေ ဖန်တီးဖို့ `/schedule` ကို သုံးပါ:

```
/schedule daily at 9am run the test suite and report failures
```

Cloud scheduled task တွေက restart တွေကို ဖြတ်ပြီး ဆက်ရှိနေပြီး Claude Code ကို local မှာ run ထားဖို့ မလိုပါဘူး။ Run တစ်ခုစီက auto mode မရနိုင်ရင်ကလွဲပြီး auto mode နဲ့ စလို့ classifier က action တွေကို approve ဒါမှမဟုတ် block လုပ်ပါတယ်။ Ask rule တစ်ခု ကိုက်ညီတဲ့အခါ ဒါမှမဟုတ် block တွေက auto mode ရဲ့ repeated-block threshold ကို ရောက်တဲ့အခါ run က ရပ်ပြီး သူ့ session ထဲမှာ အဖြေကို စောင့်ပါတယ်။ Custom role သုံးတဲ့ Enterprise plan တွေမှာ scheduled tasks permission ပါတဲ့ role လည်း လိုပါတယ်။

<a id="disabling-scheduled-tasks"></a>

### Scheduled task တွေကို ပိတ်ခြင်း

```bash
export CLAUDE_CODE_DISABLE_CRON=1
```

> **API-key tier တွေကြောင့် `/schedule` အလိုအလျောက် ပိတ်ခြင်း (v2.1.139)**: `ANTHROPIC_API_KEY`၊ `ANTHROPIC_AUTH_TOKEN` ဒါမှမဟုတ် `apiKeyHelper` ထဲက တစ်ခုခုကို set လုပ်ထားရင် claude.ai နဲ့ login ဝင်ထားရင်တောင် Cloud `/schedule` က တိတ်တဆိတ် မရနိုင်ပါဘူး။ အဲဒီ အခြေအနေကပဲ [Remote Control](#disabling-remote-control-disableremotecontrol-v21128)၊ claude.ai MCP connector တွေနဲ့ notification preference တွေကို ပိတ်ပါတယ်။ `/schedule` ကို သုံးဖို့ API key ကို unset လုပ်ပါ (ဒါမှမဟုတ် Pro/Max/Ultra OAuth tier ပေါ်မှာ run ပါ)။ Local `CronCreate` ကို မထိခိုက်ပါဘူး။

<a id="example-monitoring-a-deployment"></a>

### နမူနာ: deployment ကို monitor လုပ်ခြင်း

```
/loop 5m check the deployment status of the staging environment.
        If the deploy succeeded, notify me and stop looping.
        If it failed, show the error logs.
```

> **အကြံပြုချက်**: Scheduled task တွေက session-scoped ဖြစ်ပါတယ်။ Restart တွေကို ဖြတ်ပြီး ဆက်ရှိနေတဲ့ persistent automation အတွက် CI/CD pipeline၊ GitHub Actions ဒါမှမဟုတ် Desktop App scheduled task တွေကို သုံးပါ။

---

<a id="permission-modes"></a>

## Permission Mode တွေ

Permission mode တွေက Claude က တိတိကျကျ approval မလိုဘဲ ဘယ် action တွေ လုပ်နိုင်လဲ ထိန်းချုပ်ပါတယ်။

<a id="available-permission-modes"></a>

### ရနိုင်တဲ့ Permission Mode တွေ

| Mode | Behavior |
|---|---|
| `manual` | File တွေကိုပဲ read လုပ်ပါတယ်၊ တခြား action အားလုံးအတွက် prompt မေးပါတယ်။ v2.1.200 မှာ `default` ကနေ နာမည်ပြောင်းခဲ့ပါတယ် — `default` ကို alias အဖြစ် လက်ခံဆဲပါ |
| `acceptEdits` | File တွေကို read နဲ့ edit လုပ်ပါတယ်၊ command တွေအတွက် prompt မေးပါတယ် |
| `plan` | File တွေကိုပဲ read လုပ်ပါတယ် (research mode၊ edit မလုပ်ပါ) |
| `auto` | Background safety classifier စစ်ဆေးမှုနဲ့ action အားလုံး။ သင့်လျော်တဲ့ model (provider တိုင်းမှာ Sonnet 5 ဒါမှမဟုတ် နောက်ပိုင်း၊ Opus 4.7 ဒါမှမဟုတ် နောက်ပိုင်း၊ Haiku 5.5 ဒါမှမဟုတ် Fable model တစ်ခု၊ Anthropic API နဲ့ Claude Platform on AWS မှာ Opus 4.6 နဲ့ Sonnet 4.6 လည်း ရပါတယ်) နဲ့ provider လိုပါတယ် — plan အားလုံးမှာ ရနိုင်ပါတယ်၊ [Auto Mode](#auto-mode) ကို ကြည့်ပါ |
| `bypassPermissions` | Critical-path `rm` ဖျက်မှုတွေလိုမျိုး ဘယ် mode ကမှ အလိုအလျောက် approve မလုပ်တဲ့ action တွေကလွဲပြီး action အားလုံးကို prompt မမေးဘဲ လုပ်ပါတယ် (အန္တရာယ်ရှိ) |
| `dontAsk` | ကြိုတင် approve လုပ်ထားတဲ့ tool တွေပဲ run ပါတယ်၊ ကျန်တာအားလုံး ငြင်းပါတယ် |

> **မှတ်ချက်**: `default` permission mode ကို v2.1.200 မှာ **Manual** လို့ နာမည်ပြောင်းခဲ့ပြီး (CLI၊ `--help`၊ VS Code နဲ့ JetBrains တစ်လျှောက်) ဖွင့်ထားတုန်း footer မှာ မီးခိုးရောင် ⏸ badge ပေါ်ပါတယ် (v2.1.203)။ `--permission-mode manual` ရော `--permission-mode default` ရော အလုပ်လုပ်သလို settings ထဲက `"defaultMode": "manual"` နဲ့ `"defaultMode": "default"` လည်း အလုပ်လုပ်ပါတယ်။ Settings key က `permissions.defaultMode` ဖြစ်တယ်ဆိုတာ သတိပြုပါ — `permissions.mode` key မရှိလို့ အောက်က နမူနာတွေမှာ canonical စာလုံးပေါင်းကို သုံးထားပါတယ်။

CLI ထဲမှာ `Shift+Tab` နဲ့ mode တွေကို လှည့်ပြောင်းပါ။ `--permission-mode` flag ဒါမှမဟုတ် `permissions.defaultMode` setting နဲ့ default ကို သတ်မှတ်ပါ။ Permission mode မသတ်မှတ်ထားရင် v2.1.284 ကစပြီး interactive terminal နဲ့ VS Code session တွေက plan နဲ့ provider တိုင်းမှာ auto mode နဲ့ စပါတယ် (v2.1.283 က Bedrock၊ Google Cloud's Agent Platform နဲ့ Foundry လို third-party provider တွေမှာ ဒါမှမဟုတ် telemetry ပိတ်ထားမှပဲ ဒီလိုလုပ်ခဲ့ပါတယ်)။ `permissions.defaultMode` က override လုပ်ဆဲပါ။ `--permission-mode` flag၊ settings file ဒါမှမဟုတ် ဒီ default က `auto` ကို ရွေးပေမဲ့ session မှာ auto mode မရနိုင်ရင် session က အရင်မေးတဲ့ Manual mode နဲ့ စပါတယ်။ v2.1.323 က `--permission-mode auto` နဲ့ settings `defaultMode: auto` က အဲဒီလို session ကို ပိုခွင့်ပြုနိုင်တဲ့ mode နဲ့ စတာကို ပြင်ခဲ့ပါတယ်။ v2.1.302 ကစပြီး permission mode မသတ်မှတ်ထားတဲ့ `claude -p` ဒါမှမဟုတ် Agent SDK run က Manual mode (config value `default`) နဲ့ စပြီး approval လိုတဲ့ tool call တွေကို ငြင်းပါတယ်။ `--permission-mode` (ဥပမာ `auto` ဒါမှမဟုတ် `acceptEdits`) ဒါမှမဟုတ် `--allowedTools` ကို ပေးပါ။

> **Plan mode က shell command တွေကို classifier ဆီ လွှဲပေးပါတယ် (v2.1.218)**: [Auto mode](#auto-mode) ရနိုင်ပြီး `useAutoModeDuringPlan` setting ဖွင့်ထားရင် — default အနေနဲ့ ဖွင့်ထားပါတယ် — planning လုပ်နေတုန်း classifier က သင့်ကို prompt မမေးဘဲ shell command တွေကို စစ်ဆေးပါတယ်။ Approve လုပ်တဲ့ command တွေ run ပြီး ငြင်းတဲ့ဟာတွေကို block လုပ်ပါတယ်။ Plan mode က file write တွေကိုတော့ ခြွင်းချက်မရှိ block လုပ်ဆဲပါ။

v2.1.160 အရ `acceptEdits` တောင်မှ shell-startup file တွေ (`.zshenv`၊ `.zlogin`၊ `.bash_login`၊ `~/.config/git/`) နဲ့ code execute လုပ်တဲ့ build config တွေ (`.npmrc`၊ `.yarnrc*`၊ `bunfig.toml`၊ `.bazelrc`၊ `.pre-commit-config.yaml`၊ `.devcontainer/`၊ …) ကို မရေးခင် prompt မေးပါတယ်၊ မဟုတ်ရင် မရည်ရွယ်ဘဲ command execute ဖြစ်စေနိုင်လို့ပါ။

> **`--dangerously-skip-permissions` ရဲ့ path coverage ချဲ့ထွင်မှု (v2.1.121၊ v2.1.126)**: `--dangerously-skip-permissions` CLI flag (နဲ့ တူညီတဲ့ `bypassPermissions` mode) က အခု ပိုကျယ်ပြန့်တဲ့ allowlist — `.claude/skills/`၊ `.claude/agents/`၊ `.claude/commands/`၊ `.claude/`၊ `.git/`၊ `.vscode/` နဲ့ shell config file တွေ — ကို ရေးတာအတွက် prompt တွေကို ကျော်ပါတယ်။ ကပ်ဘေးဆိုက်စေနိုင်တဲ့ ဖျက်မှု command တွေ (`rm -rf /` စတာတွေ) က ဒီ mode မှာ prompt မေးဆဲပါ — v2.1.281 ကစပြီး terminal prompt က 2 မိနစ် စောင့်ပြီး ကြီးကြပ်သူမရှိတဲ့ session တွေ ဆက်သွားနိုင်အောင် rewrite hint နဲ့ command ကို ငြင်းပါတယ်။ v2.1.309 ကစပြီး Desktop app နဲ့ VS Code က `PermissionRequest` hook က ခွင့်မပြုရင် အဲဒီ hint နဲ့ ချက်ချင်း ငြင်းပါတယ် (`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` က terminal timeout ကို ပိတ်ပြီး VS Code panel ကို မေးစေပါတယ်)။ Auto mode ကလည်း ဒီ critical-path ဖျက်မှုတွေကို အတူတူ ကိုင်တွယ်ပါတယ် — terminal မှာ 2 မိနစ် prompt၊ တခြားနေရာမှာ ချက်ချင်း ငြင်းခြင်း — အဲဒီ variable set လုပ်ထားမှပဲ classifier ဆီ ပို့ပါတယ်။ `Dangerous rm operation not ruled out` လို့ flag ခံရတဲ့ command တွေ (shell က parse လုပ်ထားတာနဲ့ မတူဘဲ ဖတ်နိုင်တဲ့ဟာတွေ) ကလည်း အတူတူ ကိုင်တွယ်ခံရပြီး `Bash(*)` allow rule၊ sandbox auto-allow ဒါမှမဟုတ် `PreToolUse` `"allow"` က approve မလုပ်နိုင်ပါဘူး။ v2.1.311 ကစပြီး launch environment ထဲမှာ `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1` နဲ့ Claude Code ကို စရင် (settings `env` block ထဲမှာဆို လျစ်လျူရှုပါတယ်) `bypassPermissions` mode ကိုယ်တိုင်မှာ ဒီဖျက်မှုတွေကို prompt မမေးဘဲ run ခွင့်ပေးပါတယ် — plan mode၊ VS Code panel ဒါမှမဟုတ် Desktop မှာ မဟုတ်ပါဘူး၊ `PermissionRequest` hook၊ Bash၊ Edit ဒါမှမဟုတ် Read ပေါ်က deny ဒါမှမဟုတ် ask rule ဒါမှမဟုတ် `--permission-prompt-tool` သက်ရောက်နေတုန်းလည်း မဟုတ်ပါဘူး။ v2.1.304 ကစပြီး `/Volumes/USB` ဒါမှမဟုတ် WSL ရဲ့ `/mnt/c/Users` လို mounted drive path ကို recursive `rm` လုပ်တာက `rm` allow rule ရှိရင်တောင် အတူတူ ကိုင်တွယ်ခံရပါတယ်။ အဲဒီ prompt ကို ပိတ်ဖို့ `CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1` နဲ့ Claude Code ကို စပါ (settings `env` block ကို လျစ်လျူရှုပါတယ်)။ Flag ကို အရင်ကထက် ပိုထက်တဲ့ tool အဖြစ် သဘောထားပြီး လွှင့်ပစ်မယ့် sandbox တွေမှာပဲ သုံးပါ။

> **Windows shell detection (v2.1.120၊ v2.1.126)**: Git for Windows / Git Bash ကို မလိုတော့ပါဘူး။ Git Bash မရှိရင် Claude Code က PowerShell ကို shell tool အဖြစ် သုံးပါတယ်။ v2.1.126 ကစပြီး PowerShell tool ဖွင့်ထားရင် PowerShell က *အဓိက* shell ဖြစ်ပြီး detection က Microsoft Store၊ PATH မပါတဲ့ MSI ဒါမှမဟုတ် `.NET global tool` အဖြစ် install လုပ်ထားတဲ့ PowerShell 7 ကို ပါ ရှာပါတယ်။

> **Bedrock/Vertex/Foundry အတွက် Windows မှာ PowerShell tool ကို default ဖွင့်ထားခြင်း (v2.1.143)**: v2.1.143 အရ Bedrock၊ Vertex နဲ့ Foundry user တွေအတွက် PowerShell tool ကို **Windows မှာ default ဖွင့်ထားပါတယ်**။ System policy က `Restricted` ဖြစ်နေရင်တောင် script တွေ run နိုင်အောင် Claude Code က PowerShell ကို `-ExecutionPolicy Bypass` နဲ့ ခေါ်ပါတယ်။ Claude Code ကို system execution policy အတိုင်း လိုက်နာစေဖို့ `CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1` ကို set လုပ်ပါ။ PowerShell tool ကို လုံးဝပိတ်ဖို့ `CLAUDE_CODE_USE_POWERSHELL_TOOL=0` ကို set လုပ်ပါ။

<a id="activation-methods"></a>

### ဖွင့်တဲ့ နည်းလမ်းတွေ

**Keyboard shortcut**:
```bash
Shift + Tab  # default → acceptEdits → plan၊ ပြီးရင် ရနိုင်တဲ့အခါ bypassPermissions/auto ကို လှည့်ပြောင်းပါတယ် (dontAsk က cycle ထဲမှာ ဘယ်တော့မှ မပေါ်ပါ)
```

**Slash command**:
```bash
/plan                  # Plan mode ထဲ ဝင်ပါ
```

**CLI flag**:
```bash
claude --permission-mode plan
claude --permission-mode auto
```

**Setting**:
```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```

<a id="permission-mode-examples"></a>

### Permission Mode နမူနာတွေ

<a id="default-mode"></a>

#### Default Mode
Claude က အရေးကြီးတဲ့ action တွေအတွက် အတည်ပြုချက် တောင်းပါတယ်:

```
User: Fix the bug in auth.ts

Claude: I need to modify src/auth.ts to fix the bug.
The change will update the password validation logic.

Approve this change? (yes/no/show)
```

<a id="plan-mode"></a>

#### Plan Mode
မလုပ်ဆောင်ခင် implementation plan ကို review လုပ်ပါ:

```
User: /plan Implement user authentication system

Claude: I'll create a plan for implementing authentication.

## Implementation Plan
[Detailed plan with phases and steps]

Ready to proceed? (yes/no/modify)
```

<a id="accept-edits-mode"></a>

#### Accept Edits Mode
File ပြင်ဆင်မှုတွေကို အလိုအလျောက် လက်ခံပါတယ်:

```
User: acceptEdits
User: Fix the bug in auth.ts

Claude: [Makes changes without asking]
```

<a id="use-cases"></a>

### အသုံးပြုပုံ ဥပမာတွေ

**Code Review**:
```
User: claude --permission-mode plan
User: Review this PR and suggest improvements

Claude: [Reads code, provides feedback, but cannot modify]
```

**Pair Programming**:
```
User: claude --permission-mode default
User: Let's implement the feature together

Claude: [Asks for approval before each change]
```

**Automated Task တွေ**:
```
User: claude --permission-mode acceptEdits
User: Fix all linting issues in the codebase

Claude: [Auto-accepts file edits without asking]
```

---

<a id="headless-mode"></a>

## Headless Mode

Print mode (`claude -p`) က Claude Code ကို interactive input မလိုဘဲ run ခွင့်ပေးလို့ automation နဲ့ CI/CD အတွက် အကောင်းဆုံး ဖြစ်ပါတယ်။ ဒါက non-interactive mode ဖြစ်ပြီး အဟောင်း `--headless` flag ကို အစားထိုးပါတယ်။

<a id="what-is-print-mode"></a>

### Print Mode ဆိုတာ ဘာလဲ?

Print mode က အောက်ပါတွေကို ဖြစ်နိုင်စေပါတယ်:
- အလိုအလျောက် script execution
- CI/CD integration
- Batch processing
- Scheduled task တွေ

<a id="running-in-print-mode-non-interactive"></a>

### Print Mode (Non-Interactive) နဲ့ Run ခြင်း

```bash
# သတ်မှတ်ထားတဲ့ task ကို run ပါ
claude -p "Run all tests" --permission-mode auto

# Pipe လုပ်ထားတဲ့ content ကို process လုပ်ပါ
cat error.log | claude -p "Analyze these errors"

# CI/CD integration (GitHub Actions)
- name: AI Code Review
  run: claude -p "Review PR"
```

v2.1.319 ကစပြီး safety check မရနိုင်လို့ action တွေ ငြင်းခံရတဲ့ auto mode ထဲက `-p` run က 0 အစား code 1 နဲ့ exit လုပ်ပါတယ် (text နဲ့ JSON output)။

<a id="additional-print-mode-usage-examples"></a>

### ထပ်ဆောင်း Print Mode အသုံးပြုပုံ နမူနာတွေ

```bash
# Output ဖမ်းယူပြီး သတ်မှတ်ထားတဲ့ task ကို run ပါ
claude -p "Run all tests and generate coverage report" --permission-mode auto

# Structured output နဲ့
claude -p --output-format json "Analyze code quality"

# stdin ကနေ input နဲ့
echo "Analyze code quality" | claude -p "explain this"
```

<a id="example-cicd-integration"></a>

### နမူနာ: CI/CD Integration

**GitHub Actions**:
```yaml
# .github/workflows/code-review.yml
name: AI Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Claude Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p --output-format json \
            --max-turns 3 \
            "Review this PR for:
            - Code quality issues
            - Security vulnerabilities
            - Performance concerns
            - Test coverage
            Output results as JSON" > review.json

      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: JSON.stringify(review, null, 2)
            });
```

<a id="print-mode-configuration"></a>

### Print Mode Configuration

Print mode (`claude -p`) က automation အတွက် flag အများအပြားကို support လုပ်ပါတယ်:

```bash
# ကိုယ်တိုင်လုပ်ဆောင်တဲ့ turn တွေကို ကန့်သတ်ပါ
claude -p --max-turns 5 "refactor this module"

# Structured JSON output
claude -p --output-format json "analyze this codebase"

# Schema validation နဲ့
claude -p --json-schema '{"type":"object","properties":{"issues":{"type":"array"}}}' \
  "find bugs in this code"

# Session persistence ကို ပိတ်ပါ
claude -p --no-session-persistence "one-off analysis"
```

<a id="safe-mode-troubleshooting"></a>

### Safe Mode (troubleshooting)

`--safe-mode` (နဲ့ `CLAUDE_CODE_SAFE_MODE` environment variable၊ ဥပမာ `CLAUDE_CODE_SAFE_MODE=1`) က Claude Code ကို **customization အားလုံး ပိတ်ပြီး** စတင်ပါတယ် — CLAUDE.md၊ plugin၊ skill၊ hook နဲ့ MCP server အားလုံးကို ပိတ်ထားပါတယ်။

```bash
# Customization အားလုံး ပိတ်ပြီး launch လုပ်ပါ
claude --safe-mode

# Environment variable နဲ့ တူညီတဲ့ပုံစံ
CLAUDE_CODE_SAFE_MODE=1 claude
```

ဒါက troubleshooting tool တစ်ခု ဖြစ်ပါတယ်: custom config က ပြဿနာဖြစ်စေတဲ့အခါ ပြဿနာက သင့် setup ထဲမှာလား Claude Code ကိုယ်တိုင်မှာလား ခွဲခြားဖို့ safe mode နဲ့ launch လုပ်ပါ။

---

<a id="session-management"></a>

## Session Management

Claude Code session အများအပြားကို ထိထိရောက်ရောက် စီမံပါ။

<a id="session-management-commands"></a>

### Session Management Command တွေ

| Command | ဖော်ပြချက် |
|---------|-------------|
| `/resume` | ID ဒါမှမဟုတ် နာမည်နဲ့ conversation ကို ပြန်စပါတယ် |
| `/rename` | လက်ရှိ session ကို နာမည်ပေးပါတယ် |
| `/fork [prompt]` | Conversation ကို သီးခြား background session အသစ်တစ်ခုထဲ ကူးပြီး ဒီမှာ ဆက်အလုပ်လုပ်ပါတယ် (v2.1.212+) |
| `/subtask <task>` | Conversation အပြည့်အစုံကို အမွေဆက်ခံပြီး ရလဒ်ကို ဒီကို ပြန် report လုပ်တဲ့ forked subagent တစ်ခုကို spawn လုပ်ပါတယ် (v2.1.212+) |
| `/branch [name]` | မူရင်းကို ထိန်းထားရင်း ဒီနေရာမှာ conversation ရဲ့ copy တစ်ခုထဲ ပြောင်းဝင်ပါတယ် |
| `claude -c` | နောက်ဆုံး conversation ကို ဆက်လုပ်ပါတယ် |
| `claude -r "session"` | နာမည် ဒါမှမဟုတ် ID နဲ့ session ကို ပြန်စပါတယ် |

<a id="resuming-sessions"></a>

### Session တွေကို ပြန်စခြင်း

**နောက်ဆုံး conversation ကို ဆက်လုပ်ခြင်း**:
```bash
claude -c
```

**နာမည်ပေးထားတဲ့ session ကို ပြန်စခြင်း**:
```bash
claude -r "auth-refactor" "finish this PR"
```

**လက်ရှိ session ကို နာမည်ပြောင်းခြင်း** (REPL ထဲမှာ):
```
/rename auth-refactor
```

> **v2.1.212 update**: Agent view ထဲမှာ `/resume` (argument မပါဘဲ) ကို ရိုက်ရင် အခု အရင် session တွေရဲ့ picker တစ်ခုကို ဖွင့်ပါတယ် — မြင်ရတဲ့ list ကနေ ဖယ်ထားတဲ့ session တွေ အပါအဝင် — ပြီးတော့ ရွေးထားတဲ့ session ကို background session အဖြစ် ပြန်စပါတယ်။

> **v2.1.304 update**: Pro၊ Max နဲ့ Ultra plan တွေမှာ 5 နာရီ usage limit ရဲ့ သိသာတဲ့ အစိတ်အပိုင်းကို သုံးမယ့် ကြာရှည်စွာ မသုံးဖြစ်တဲ့ conversation ကို ပြန်စရင် **Resume this conversation?** dialog ပေါ်ပါတယ်: ဘာပဲဖြစ်ဖြစ် ပြန်စမလား၊ ဒါမှမဟုတ် conversation အသစ် စမလား (ညွှန်းဆိုရင် Claude က အရင်ဟာကို ရှာကြည့်နိုင်ဆဲပါ)။

<a id="forking-and-branching-sessions"></a>

### Session တွေကို Fork နဲ့ Branch လုပ်ခြင်း

Command သုံးခုက conversation ရဲ့ copy တွေကို ဖန်တီးပြီး *copy ဘယ်မှာ run လဲ* ဆိုတာမှာ ကွာပါတယ်:

`/subtask <task>` က conversation အပြည့်အစုံကို အမွေဆက်ခံပြီး သင် ဆက်အလုပ်လုပ်နေတုန်း task ပေါ်မှာ အလုပ်လုပ်တဲ့ forked subagent တစ်ခုကို spawn လုပ်ပါတယ် — `claude agents` ထဲမှာ သူ့ကိုယ်ပိုင် row ရှိပြီး ပြီးတဲ့အခါ ရလဒ်ကို သင့် conversation ဆီ ပြန်ပို့ပါတယ်:

```
/subtask Investigate why the auth tests are flaky
```

`/fork [prompt]` ကတော့ conversation ကို **background session** အသစ်တစ်ခုထဲ ကူးပါတယ်။ Copy က အခုအထိ ရှိသမျှနဲ့ စပြီး သီးခြား run ပါတယ် — ဒီ conversation ဆီ ဘာမှ ပြန်မလာပါဘူး:

```
/fork Try the OAuth approach end to end
```

လုံးဝ လွှဲမပေးဘဲ copy တစ်ခုထဲ ကိုယ်တိုင် ပြောင်းဝင်ဖို့ `/branch [name]` ကို သုံးပါ၊ ဒါက မူရင်းကို ထိန်းထားပြီး `/resume` နဲ့ ပြန်သွားခွင့်ပေးပါတယ်:

```
/branch try-oauth-instead
```

> **မှတ်ချက်**: `/fork` နဲ့ `/subtask` က **v2.1.212** မှာ အခန်းကဏ္ဍ အပြန်အလှန် လဲခဲ့ပါတယ်။ v2.1.161 မတိုင်ခင်က `/fork` က `/branch` ရဲ့ alias ဖြစ်ခဲ့ပါတယ်။ v2.1.161 ကနေ v2.1.211 အထိ forked subagent တစ်ခုကို စတင်ခဲ့ပါတယ် — အခု `/subtask` က ယူထားတဲ့ behavior ပါ။ Agent view ပိတ်ထားရင် `/subtask` ကို မရနိုင်ဘဲ `/fork` က forked-subagent behavior ကို ထိန်းထားပါတယ်။

ဒါမှမဟုတ် CLI ကနေ fork လုပ်ပါ:
```bash
claude --resume auth-refactor --fork-session "try OAuth instead"
```

<a id="session-persistence"></a>

### Session Persistence

Session တွေကို အလိုအလျောက် သိမ်းထားပြီး ပြန်စနိုင်ပါတယ်:

```bash
# နောက်ဆုံး conversation ကို ဆက်လုပ်ပါ
claude -c

# နာမည် ဒါမှမဟုတ် ID နဲ့ သတ်မှတ်ထားတဲ့ session ကို ပြန်စပါ
claude -r "auth-refactor"

# စမ်းသပ်ဖို့ ပြန်စပြီး fork လုပ်ပါ
claude --resume auth-refactor --fork-session "alternative approach"
```

<a id="usage-limit-auto-continue-v21234"></a>

### Usage-Limit Auto-Continue (v2.1.234)

**v2.1.234** အရ claude.ai usage limit ကြောင့် ပိတ်ဆို့ခံရတဲ့ session က အဲဒီ limit reset ဖြစ်တာနဲ့ အလိုအလျောက် ဆက်လုပ်ပါတယ် — ကိုယ်တိုင် prompt ပြန်ပို့စရာ မလိုပါဘူး။ `/config` အောက်က "Continue automatically at usage limit" ကနေ toggle လုပ်ပါ။

<a id="session-recap-v21108"></a>

### Session Recap (v2.1.108)

ခဏထွက်သွားပြီးနောက် session ကို ပြန်လာတဲ့အခါ Claude က ပြီးမြောက်ခဲ့တာတွေရဲ့ အကျဉ်းချုပ် recap ကို ပြနိုင်ပါတယ်။ ဒါကို plan နဲ့ provider တိုင်းအတွက် default ဖွင့်ထားပါတယ်။ `/config` → **Session recap** ကနေ ပိတ်ပါ။

> **OTEL telemetry — feedback survey ကို ပြန်ဖွင့်ခြင်း (v2.1.136+)**: OpenTelemetry data ကို ဖမ်းယူတဲ့ organization တွေက `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` ကို set လုပ်ပြီး Anthropic ရဲ့ session-quality survey ကို ပြန်ဖွင့်နိုင်ပါတယ်။ အရင်က telemetry pipeline တွေကနေ လမ်းလွှဲထားခဲ့လို့ OTEL deployment တွေမှာ survey ကို default ပိတ်ထားပါတယ်။

> **OTEL telemetry — `assistant_response` log event (v2.1.193+)**: Claude Code က model ရဲ့ response text ပါတဲ့ `claude_code.assistant_response` OpenTelemetry log event ကို ထုတ်ပေးလို့ OTEL pipeline တွေက ရှိပြီးသား tool/event telemetry နဲ့ အတူ Claude ဘာပြောခဲ့လဲ ဖမ်းယူနိုင်ပါတယ်။

> **OTEL telemetry — cache နဲ့ GenAI attribute တွေ (v2.1.300)**: `api_request` event တွေမှာ `cache_creation_5m_tokens`/`cache_creation_1h_tokens` ထပ်ပါပြီး span တွေမှာ `gen_ai.provider.name` လို GenAI semantic-convention attribute တွေ ပါပါတယ်။

> **OTEL telemetry — `tool_decision` attribute တွေ (v2.1.301)**: `tool_decision` event တွေမှာ `classifier_verdict` နဲ့ `permission_mode` ထပ်ပါပါတယ်။

> **OTEL telemetry — `safety_event` (v2.1.307၊ v2.1.312 ကစပြီး မပို့တော့ပါ)**: Permission rule၊ auto mode၊ safety check၊ hook ဒါမှမဟုတ် sandbox က ငြင်းခဲ့၊ prompt မေးခဲ့ ဒါမှမဟုတ် ပြန်ပို့ခဲ့တဲ့ tool call တစ်ခုစီအတွက် `category`၊ `decision` (`accept`/`reject`/`sent_back`) နဲ့ `decision_source` attribute တွေပါတဲ့ `claude_code.safety_event` log event တစ်ခု fire ဖြစ်ခဲ့ပါတယ်။ Command text၊ file path ဒါမှမဟုတ် host နာမည် မပါပါဘူး။ v2.1.312 changelog အရ monitoring docs မှာ ဖော်ပြထားဆဲဖြစ်ပေမဲ့ Claude Code က ဒီ event ကို မပို့တော့ပါဘူး။

> **OTEL telemetry — join attribute တွေ (v2.1.310)**: `tool_decision` နဲ့ `tool_result` event တွေမှာ call ကို သူ့ API response နဲ့ ချိတ်ဖို့ `request_id` ထပ်ပါပြီး subagent event တွေမှာ `parent_agent_id` ပါပါတယ်။

> **OTEL telemetry — plan နဲ့ provider attribute တွေ (v2.1.317)**: Metric၊ event နဲ့ span တွေမှာ အခု `anthropic.plan`၊ `anthropic.seat_type`၊ `anthropic.provider` နဲ့ `anthropic.custom_base_url` ပါပါတယ်။

**Recap behavior ကို ထိန်းချုပ်ခြင်း:**

```bash
/recap                                 # recap ကို ကိုယ်တိုင် trigger လုပ်ပါ
/config                                # auto-recap ကို ဖွင့်/ပိတ် လုပ်ပါ
```

ဒါမှမဟုတ် environment variable နဲ့:
```bash
CLAUDE_CODE_ENABLE_AWAY_SUMMARY=0 claude   # recap ကို ပိတ်ပါ
CLAUDE_CODE_ENABLE_AWAY_SUMMARY=1 claude   # recap ကို အတင်းဖွင့်ပါ
```

---

<a id="cross-session-messaging"></a>

## Session အချင်းချင်း Message ပို့ခြင်း

> **v2.1.224 မှာ ထည့်ခဲ့ပြီး** v2.1.239 အထိ ချဲ့ထွင်ခဲ့ပါတယ်။ **macOS၊ Linux နဲ့ (v2.1.239 ကစပြီး) Windows** မှာ ရနိုင်ပါတယ်။

Session တွေက အရင်က သီးခြားကျွန်းတွေလို ဖြစ်ခဲ့ပါတယ်။ Cross-session messaging က Claude Code session တစ်ခုကို
တခြားတစ်ခုနဲ့ စကားပြောခွင့်ပေးပါတယ် — သင့်ရဲ့ တခြားစက်တွေပေါ်က session တွေနဲ့ cloud session တွေ အပါအဝင် — ဒါကြောင့်
မေးခွန်းတစ်ခုကို ပြန်ရှင်းပြနေမယ့်အစား မှန်ကန်တဲ့ context ကို load လုပ်ထားပြီးသား session ဆီ
လွှဲပေးနိုင်ပါတယ်။

<a id="discovering-sessions"></a>

### Session တွေကို ရှာဖွေခြင်း

`ListAgents` က သင် address လုပ်နိုင်တဲ့ အရာအားလုံးကို စာရင်းပြပါတယ်: သင် spawn လုပ်ခဲ့တဲ့ subagent တွေ၊ ဒီစက်ပေါ်က တခြား local session တွေ၊
သင့် cloud session တွေနဲ့ (Remote Control ချိတ်ထားရင်) သင့်ရဲ့ တခြားစက်တွေပေါ်က session တွေ။ Row တစ်ခုစီကို အမျိုးအစားအလိုက် label တပ်ထားပြီး v2.1.229 ကစပြီး row တွေမှာ
`offline` နဲ့ `cloud` label တွေလည်း ပါလို့ ဆက်သွယ်နိုင်တဲ့ session ကို အိပ်နေတဲ့ session ကနေ ခွဲခြားနိုင်ပါတယ်။

**Row တစ်ခုစီက နာမည်က address ဖြစ်ပါတယ်** — အဲဒါကို ပို့ရမှာပါ။

<a id="sending-a-message"></a>

### Message ပို့ခြင်း

`SendMessage` က target နဲ့ message ကို ယူပါတယ်:

```text
SendMessage({ to: "<session name>", message: "What did you conclude about the retry logic?" })
```

v2.1.232 ကစပြီး နာမည်ချည်းသက်သက်ဆို လုံလောက်ပါတယ် — row နှစ်ခုက တကယ်ပဲ နာမည်တူနေမှပဲ ခွဲခြားဖို့ ref
ထပ်တွဲစရာ လိုပါတယ်။

<a id="waiting-for-a-session-to-go-idle-notify_when_idle-v21236"></a>

### Session တစ်ခု Idle ဖြစ်တာကို စောင့်ခြင်း (`notify_when_idle`၊ v2.1.236)

Message ပို့နေတဲ့ session က task လုပ်နေတုန်းဆိုရင် poll လုပ်နေမယ့်အစား ဘယ်တော့ပြီးလဲ
သိချင်တာ များပါတယ်။ `SendMessage` က အဲဒီအတွက် `notify_when_idle` input ကို ယူပါတယ်:

```text
SendMessage({
  to: "auth-refactor",
  message: "ping me when the migration finishes",
  notify_when_idle: true
})
```

ဒါက **opt-in ဖြစ်ပြီး တစ်ကြိမ်တည်း** ပါ — target session က နောက်တစ်ကြိမ် idle ဖြစ်တဲ့အခါ အကြောင်းကြားချက် တစ်ခုတည်း
ပို့ပြီး subscription ပြီးဆုံးပါတယ်။ Polling loop မရှိသလို session က busy ပြန်ဖြစ်ပြီး idle ပြန်ဖြစ်ရင်လည်း
notification ထပ်မပို့ပါဘူး။

ဆက်စပ်တဲ့ v2.1.239 ပြောင်းလဲမှု နှစ်ခု: `ListAgents` က အခု live teammate တွေနဲ့ အတူ **session ရဲ့ ကိုယ်ပိုင်နာမည်** ကိုလည်း report လုပ်ပါတယ် (ဒါကြောင့်
session တစ်ခုက တခြားသူတွေကို သူ့ကို ဘယ်လို address လုပ်ရမလဲ ပြောပြနိုင်ပါတယ်)၊ ပြီးတော့ cross-session
messaging ကို **Windows** မှာ ရနိုင်လာပါတယ်။

<a id="-mention-shorthand-v21232"></a>

### `@`-Mention အတိုကောက် (v2.1.232)

Tool ကို တိတိကျကျ ခေါ်မယ့်အစား session တစ်ခုကို ရောက်ဖို့ prompt ထဲမှာ တိုက်ရိုက်
`@`-mention လုပ်နိုင်ပါတယ်:

```text
@auth-refactor did the migration tests pass?
```

<a id="controlling-what-arrives-crosssessioninbound"></a>

### ဘာဝင်လာမလဲ ထိန်းချုပ်ခြင်း: `crossSessionInbound`

ဝင်လာတဲ့ message တွေကို `crossSessionInbound` setting (v2.1.224+) က ထိန်းချုပ်ပါတယ်:

| Value | Behavior |
|---|---|
| `"accept"` | ဝင်လာတဲ့ message တွေကို ဒီ session ထဲက Claude ဆီ ပို့ပါတယ် |
| `"hold"` | Message ရောက်လာကြောင်း အကြောင်းကြားချက်ကို မြင်ရပေမဲ့ ပို့မပေးပါဘူး |
| `"refuse"` | ဝင်လာတဲ့ message တွေကို ပစ်ချပါတယ် |

Value တွေက လှေကားထစ်တစ်ခု ဖြစ်ပါတယ် — `accept < hold < refuse` — ပြီးတော့ **project နဲ့ local settings
တွေက user-scope value ထက် ပိုတင်းကျပ်မှပဲ သက်ရောက်ပါတယ်**။ Project တစ်ခုက inbound delivery ကို
တင်းကျပ်စေနိုင်ပေမဲ့ ဘယ်တော့မှ လျှော့ချလို့ မရပါဘူး။ v2.1.232 ကစပြီး setting မှာ `/config` row
"Messages from your other sessions" လည်း ရှိပါတယ်။

<a id="reach-and-limits"></a>

### ရောက်နိုင်မှုနဲ့ ကန့်သတ်ချက်တွေ

- စက်တစ်လုံးတည်းပေါ်က local session တွေနဲ့ သင့် cloud session တွေ။
- သင့်ရဲ့ တခြားစက်တွေပေါ်က Remote Control session တွေကို နာမည်နဲ့ address လုပ်နိုင်ပါတယ် (v2.1.225)။
- Cloud session က သင့် message ကို **လက်ခံပေမဲ့** local session ဆီ ပြန် message မပို့နိုင်သေးပါဘူး —
  သူ့အဖြေကို သူ့ကိုယ်ပိုင် transcript ထဲမှာ ဖတ်ပါ။
- v2.1.224 ကစပြီး macOS နဲ့ Linux၊ v2.1.239 ကစပြီး Windows။

---

<a id="interactive-features"></a>

## Interactive Feature တွေ

<a id="keyboard-shortcuts"></a>

### Keyboard Shortcut တွေ

Claude Code က ထိရောက်မှုအတွက် keyboard shortcut တွေကို support လုပ်ပါတယ်။ တရားဝင် docs ကနေ reference အပြည့်အစုံ ဖြစ်ပါတယ်:

| Shortcut | ဖော်ပြချက် |
|----------|-------------|
| `Ctrl+C` | လက်ရှိ input/generation ကို cancel လုပ်ပါတယ် |
| `Ctrl+D` | Claude Code ကနေ ထွက်ပါတယ် |
| `Ctrl+G` | Plan ကို external editor ထဲမှာ edit လုပ်ပါတယ် |
| `Ctrl+L` | Screen ကို ပြန်ဆွဲပါတယ် (repaint ပဲ — နှစ်ခါနှိပ်တဲ့ `/clear` shortcut ကို v2.1.238 မှာ ဖယ်ရှားခဲ့ပါတယ်) |
| `Ctrl+O` | Verbose output ကို toggle လုပ်ပါတယ် (reasoning ကို ကြည့်ပါ) |
| `Ctrl+R` | History ကို နောက်ပြန် ရှာပါတယ်။ Default က **project အားလုံးက prompt အားလုံး** (v2.1.129+) ဖြစ်ပါတယ်၊ လက်ရှိ project ကိုပဲ ကျဉ်းဖို့ picker ထဲမှာ `Ctrl+S` ကို နှိပ်ပါ။ အရင် version တွေမှာ project-only ကို default ထားခဲ့ပါတယ်။ |
| `Ctrl+T` | Task list view ကို toggle လုပ်ပါတယ် |
| `Ctrl+B` | Run နေတဲ့ task တွေကို background ပို့ပါတယ် |
| `Esc+Esc` | Code/conversation ကို rewind လုပ်ပါတယ် |
| `Shift+Tab` / `Alt+M` | Permission mode တွေကို toggle လုပ်ပါတယ် |
| `Option+P` / `Alt+P` | Model ပြောင်းပါတယ် |
| `Option+T` / `Alt+T` | Extended thinking ကို toggle လုပ်ပါတယ် |
| `Option+O` / `Alt+O` | Fast mode (`/fast`) ကို toggle လုပ်ပါတယ် |
| `Ctrl+X` `Ctrl+K` | Background subagent အားလုံးကို ရပ်ပါတယ် |
| `Ctrl+Enter` (ဒါမှမဟုတ် `Ctrl+X` `Ctrl+S`) | အခုပို့ပါ — queue ထဲက message အားလုံးကို တစ်ပြိုင်နက် ပို့ပါတယ်။ v2.1.281 ကစပြီး turn ကို cancel မလုပ်ဘဲ run နေတဲ့ tool နဲ့ subagent တွေကို background ဆီ ရွှေ့ပါတယ်။ ပို့ပြီးနဲ့ queue ထဲက message တွေက model လက်ခံရရှိတဲ့အထိ မီးခိုးရောင်နဲ့ ရှိနေပါတယ် (v2.1.275) |
| `Ctrl+S` | လက်ရှိ prompt ကို stash လုပ်ပါတယ်၊ ပြန်ယူဖို့ ထပ်နှိပ်ပါ |
| `Ctrl+_` | Prompt input ရဲ့ နောက်ဆုံး edit ကို undo လုပ်ပါတယ် |
| `:` | Emoji shortcode completion ကို ဖွင့်ဖို့ စကားလုံးအစမှာ `:` ကို ရိုက်ပါ၊ ဥပမာ `:heart:` (v2.1.217+) |

**Line Editing (standard readline shortcut တွေ):**

| Shortcut | Action |
|----------|--------|
| `Ctrl + A` | Line အစကို ရွှေ့ပါတယ် |
| `Ctrl + E` | Line အဆုံးကို ရွှေ့ပါတယ် |
| `Ctrl + K` | Line အဆုံးအထိ cut လုပ်ပါတယ် |
| `Ctrl + U` | Line အစအထိ cut လုပ်ပါတယ် |
| `Ctrl + W` | နောက်ဘက် စကားလုံးကို ဖျက်ပါတယ် |
| `Ctrl + Y` | Paste (yank) |
| `Tab` | Autocomplete |
| `↑ / ↓` | Command history |

<a id="accessibility"></a>

### Accessibility

Screen reader mode (v2.1.208+) က CLI ကို screen reader တွေအတွက် ဒီဇိုင်းထုတ်ထားတဲ့ plain-text rendering mode ကို ပြောင်းပါတယ်။ CLI flag၊ environment variable ဒါမှမဟုတ် user settings (`~/.claude/settings.json`)၊ managed settings ဒါမှမဟုတ် `--settings` နဲ့ ပေးတဲ့ file ထဲက `axScreenReader` key နဲ့ ဖွင့်ပါ — v2.1.305 ကစပြီး Claude Code က project နဲ့ local settings ထဲက key ကိုရော `env` block ထဲက `CLAUDE_AX_*` variable တွေကိုရော လျစ်လျူရှုပါတယ်:

```bash
claude --ax-screen-reader
```

```bash
export CLAUDE_AX_SCREEN_READER=1
```

```json
{
  "axScreenReader": true
}
```

<a id="customizing-keybindings"></a>

### Keybinding တွေကို customize လုပ်ခြင်း

`/keybindings` ကို run ပြီး custom keyboard shortcut တွေ ဖန်တီးပါ။ ဒါက `~/.claude/keybindings.json` ကို edit လုပ်ဖို့ ဖွင့်ပေးပါတယ် (v2.1.18+)။

**Configuration format**:

```json
{
  "$schema": "https://www.schemastore.org/claude-code-keybindings.json",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "ctrl+u": null,
        "ctrl+k ctrl+s": "chat:stash"
      }
    },
    {
      "context": "Confirmation",
      "bindings": {
        "ctrl+a": "confirmation:yes"
      }
    }
  ]
}
```

Default shortcut တစ်ခုကို unbind လုပ်ဖို့ binding ကို `null` လို့ သတ်မှတ်ပါ။

<a id="available-contexts"></a>

### ရနိုင်တဲ့ context တွေ

Keybinding တွေကို သတ်မှတ်ထားတဲ့ UI context တွေအလိုက် scope လုပ်ထားပါတယ်:

| Context | အဓိက Action တွေ |
|---------|-------------|
| **Chat** | `submit`၊ `cancel`၊ `cycleMode`၊ `modelPicker`၊ `thinkingToggle`၊ `undo`၊ `externalEditor`၊ `stash`၊ `imagePaste` |
| **Confirmation** | `yes`၊ `no`၊ `previous`၊ `next`၊ `nextField`၊ `cycleMode`၊ `toggleExplanation` |
| **Global** | `interrupt`၊ `exit`၊ `toggleTodos`၊ `toggleTranscript` |
| **Autocomplete** | `accept`၊ `dismiss`၊ `next`၊ `previous` |
| **HistorySearch** | `search`၊ `previous`၊ `next` |
| **Settings** | Context အလိုက် settings navigation |
| **Tabs** | Tab ပြောင်းခြင်းနဲ့ စီမံခြင်း |
| **Help** | Help panel navigation |

`Transcript`၊ `Task`၊ `ThemePicker`၊ `Attachments`၊ `Footer`၊ `MessageSelector`၊ `DiffDialog`၊ `ModelPicker` နဲ့ `Select` အပါအဝင် context စုစုပေါင်း 18 ခု ရှိပါတယ်။

<a id="chord-support"></a>

### Chord support

Keybinding တွေက chord sequence (key အများအပြား ပေါင်းစပ်မှု) တွေကို support လုပ်ပါတယ်:

```
"ctrl+k ctrl+s"   → Two-key sequence: press ctrl+k, then ctrl+s
"ctrl+shift+p"    → Simultaneous modifier keys
```

**Keystroke syntax**:
- **Modifier တွေ**: `ctrl` (ဒါမှမဟုတ် `control`)၊ `alt` (ဒါမှမဟုတ် `opt`၊ `option`၊ `meta`)၊ `shift` နဲ့ `cmd` (ဒါမှမဟုတ် `command`၊ `super`၊ `win`) — `cmd` က `meta` ရဲ့ alias မဟုတ်ဘဲ သီးခြား modifier ဖြစ်ပြီး Super key ကို report လုပ်တဲ့ terminal တွေမှာပဲ detect လုပ်ပါတယ်
- **စာလုံးအကြီးက Shift ကို ဆိုလိုပါတယ်**: `K` က `shift+k` နဲ့ တူပါတယ်
- **Special key တွေ**: `escape`၊ `enter`၊ `return`၊ `tab`၊ `space`၊ `backspace`၊ `delete`၊ arrow key တွေ

<a id="reserved-and-conflicting-keys"></a>

### Reserved နဲ့ conflict ဖြစ်တဲ့ key တွေ

| Key | Status | မှတ်ချက် |
|-----|--------|-------|
| `Ctrl+C` | Reserved | ပြန် bind လုပ်လို့ မရပါ (interrupt) |
| `Ctrl+D` | Reserved | ပြန် bind လုပ်လို့ မရပါ (exit) |
| `Ctrl+B` | Terminal conflict | tmux prefix key |
| `Ctrl+A` | Terminal conflict | GNU Screen prefix key |
| `Ctrl+Z` | Terminal conflict | Process suspend |

> **အကြံပြုချက်**: Shortcut တစ်ခု အလုပ်မလုပ်ရင် terminal emulator ဒါမှမဟုတ် multiplexer နဲ့ conflict ဖြစ်နေလား စစ်ပါ။

<a id="tab-completion"></a>

### Tab Completion

Claude Code က ဉာဏ်ရှိတဲ့ tab completion ကို ပေးပါတယ်:

```
User: /rew<TAB>
→ /rewind

User: /plu<TAB>
→ /plugin

User: /plugin <TAB>
→ /plugin install
→ /plugin enable
→ /plugin disable
```

<a id="command-history"></a>

### Command History

အရင် command တွေကို ဝင်ကြည့်ပါ:

```
User: <↑>  # Previous command
User: <↓>  # Next command
User: Ctrl+R  # Search history

(reverse-i-search)`test': run all tests
```

<a id="multi-line-input"></a>

### Multi-line Input

ရှုပ်ထွေးတဲ့ query တွေအတွက် `\` + Enter၊ Option+Enter (macOS)၊ Shift+Enter ဒါမှမဟုတ် Ctrl+J နဲ့ line အသစ် စပါ။ `\end` terminator မရှိပါဘူး — ပို့ဖို့ Enter ကို နှိပ်ပါ:

```bash
User: Long complex prompt \
spanning multiple lines
```

**နမူနာ:**

```
User: Implement a user authentication system \
with the following requirements: \
- JWT tokens \
- Email verification \
- Password reset \
- 2FA support

Claude: [Processes the multi-line request]
```

<a id="inline-editing"></a>

### Inline Editing

မပို့ခင် command တွေကို edit လုပ်ပါ:

```
User: Deploy to prodcution<Backspace><Backspace>uction

[Edit in-place before sending]
```

<a id="vim-mode"></a>

### Vim Mode

Text editing အတွက် Vi/Vim keybinding တွေကို ဖွင့်ပါ:

**ဖွင့်ခြင်း**:
- `/config` ("Editor / Vim mode" ကို toggle လုပ်ပါ) ကနေ ဒါမှမဟုတ် `~/.claude/settings.json` ထဲမှာ `editorMode: "vim"` အောက်မှာ ဖွင့်ပါ။ သီးသန့် `/vim` slash command ကို ဖယ်ရှားခဲ့ပါတယ် ([issue #43370](https://github.com/anthropics/claude-code/issues/43370) ကို ကြည့်ပါ)။ Vim mode က အခု configuration နဲ့ ထိန်းချုပ်ပါတယ်။
- Mode ပြောင်းခြင်း: NORMAL အတွက် `Esc`၊ INSERT အတွက် `i/a/o`၊ VISUAL အတွက် `v`၊ VISUAL-LINE အတွက် `V` (v2.1.118+)

**Navigation key တွေ**:
- `h` / `l` - ဘယ်/ညာ ရွှေ့ပါတယ်
- `j` / `k` - အောက်/အပေါ် ရွှေ့ပါတယ်
- `w` / `b` / `e` - စကားလုံးအလိုက် ရွှေ့ပါတယ်
- `0` / `$` - Line အစ/အဆုံးကို ရွှေ့ပါတယ်
- `gg` / `G` - Text ရဲ့ အစ/အဆုံးကို ခုန်ပါတယ်
- `%` - ကိုက်ညီတဲ့ bracket ဆီ ခုန်ပါတယ်၊ `d`၊ `c`၊ `y` နဲ့ ပေါင်းသုံးနိုင်ပါတယ် (v2.1.301)

**Text object တွေ**:
- `iw` / `aw` - စကားလုံး အတွင်း/အပါအဝင်
- `i"` / `a"` - Quote ထဲက string အတွင်း/အပါအဝင်
- `i(` / `a(` - ကွင်း အတွင်း/အပါအဝင်

**Visual mode တွေ (v2.1.118+)**:

| Key | Mode | Behavior |
|-----|------|----------|
| `v` | Visual | Visual feedback နဲ့ character အလိုက် ရွေးချယ်ခြင်း၊ motion key တွေနဲ့ ချဲ့ပါ |
| `V` | Visual-line | Line အလိုက် ရွေးချယ်ခြင်း၊ line တစ်ကြောင်းလုံးကို အမြဲရွေးပါတယ် |
| `y` | Yank | လက်ရှိ visual selection ကို copy လုပ်ပါတယ် |
| `d` / `x` | Delete | လက်ရှိ visual selection ကို ဖျက်ပါတယ် |
| `c` | Change | Selection ကို ဖျက်ပြီး INSERT mode ထဲ ဝင်ပါတယ် |
| `Esc` | Exit | NORMAL mode ကို ပြန်သွားပါတယ် |

Operator ကို commit မလုပ်ခင် ဘာကို yank၊ delete ဒါမှမဟုတ် change လုပ်မလဲ တိတိကျကျ မြင်နိုင်အောင် visual selection တွေကို input field ထဲမှာ highlight လုပ်ပြပါတယ်။

<a id="bash-mode"></a>

### Bash Mode

`!` prefix နဲ့ shell command တွေကို တိုက်ရိုက် execute လုပ်ပါ:

```bash
! npm test
! git status
! cat src/index.js
```

Context မပြောင်းဘဲ command တွေကို အမြန် execute လုပ်ဖို့ ဒါကို သုံးပါ။

**v2.1.193 ကစပြီး:** bash mode (`!`) မှာ live file-path autocomplete ပါလို့ prompt ကနေ မထွက်ဘဲ shell command ရိုက်နေတုန်း path တွေ complete ဖြစ်ပါတယ်။

**v2.1.186 ကစပြီး:** `!` command ရဲ့ output ကို အခု Claude ဆီ အလိုအလျောက် ပို့ပြီး Claude က တုံ့ပြန်ပါတယ်။ Response မပါဘဲ output ကို context ထဲပဲ ထည့်တဲ့ အရင် behavior ကို ထိန်းထားချင်ရင် `settings.json` ထဲမှာ `"respondToBashCommands": false` ကို set လုပ်ပါ။

---

<a id="output-styles"></a>

## Output Style တွေ

Output style တွေက Claude သိတာကို မဟုတ်ဘဲ Claude **ဘယ်လို** တုံ့ပြန်လဲဆိုတာကို ပြောင်းပါတယ်။ Role၊ tone နဲ့ default response format ကို သတ်မှတ်ဖို့ system prompt ကို ပြင်ဆင်ပါတယ်။ Turn တိုင်းမှာ အသံနေအသံထား တူတူအတွက် prompt ပြန်ပြန်ပေးနေရတဲ့အခါ ဒါမှမဟုတ် Claude ကို software engineer မဟုတ်တဲ့ တခြားတစ်ခုအဖြစ် ပြုမူစေချင်တဲ့အခါ သုံးပါ။

Project ဒါမှမဟုတ် codebase အကြောင်း instruction တွေအတွက်ဆိုရင် [CLAUDE.md](../02-memory/) ကို သုံးပါ — အဲဒါက trade-off မတူတဲ့ သီးခြား mechanism တစ်ခု ဖြစ်ပါတယ်။

<a id="built-in-styles"></a>

### Built-in style တွေ

| Style | Behavior |
|-------|----------|
| **Default** | Software engineering task တွေကို ထိထိရောက်ရောက် ပြီးမြောက်ဖို့ ချိန်ညှိထားတဲ့ standard system prompt |
| **Proactive** | Claude က ပုံမှန်ဆုံးဖြတ်ချက်တွေအတွက် ရပ်မနေဘဲ ချက်ချင်း execute လုပ်ပြီး သင့်လျော်တဲ့ ယူဆချက်တွေ ချပါတယ်။ Auto mode ထက် ပိုအားကောင်းတဲ့ autonomous-execution guidance ဖြစ်ပေမဲ့ permission mode ကို **မပြောင်းပါဘူး** — permission prompt တွေကို မြင်ရဆဲပါ |
| **Explanatory** | အဆင့်တွေကြားမှာ implementation ရွေးချယ်မှုနဲ့ codebase pattern တွေကို ရှင်းပြတဲ့ ပညာပေး "Insights" တွေ ထည့်ပါတယ် |
| **Learning** | လက်တွေ့လုပ်ရင်း အတူလေ့လာခြင်း။ Claude က insight တွေ မျှဝေပြီး သေးငယ်ပြီး မဟာဗျူဟာကျတဲ့ အပိုင်းတွေကို ကိုယ်တိုင် implement လုပ်ဖို့ `TODO(human)` marker တွေကို *လည်း* ချန်ထားပါတယ် |
| **Concise** (v2.1.237) | Claude က ရလဒ်နဲ့ စပြီး နိဒါန်းနဲ့ ဇာတ်ကြောင်းပြောတာတွေကို ကျော်ပါတယ်။ သေချာမှုက မပြောင်းပါဘူး — အဖြေပတ်လည်က framing ကိုပဲ ဖြုတ်ပါတယ်။ `/config` → Output style မှာ ရွေးပါ ဒါမှမဟုတ် `"outputStyle": "Concise"` ကို set လုပ်ပါ |

<a id="selecting-a-style"></a>

### Style ရွေးခြင်း

`/config` ကို run ပြီး **Output style** ကို ရွေးပါ ဒါမှမဟုတ် တိုက်ရိုက်ပြောင်းဖို့ `/output-style <style>` ကို run ပါ — argument မပါရင် ရနိုင်တဲ့ style တွေကို စာရင်းပြပြီး လက်ရှိဟာကို အမှတ်အသားပြပါတယ်။ ဘယ်နည်းနဲ့ပဲဖြစ်ဖြစ် ရွေးချယ်မှုကို `.claude/settings.local.json` ထဲ သိမ်းပါတယ်။ Menu မသုံးဘဲ သတ်မှတ်ဖို့ setting ကို တိုက်ရိုက် edit လုပ်ပါ:

```json
{
  "outputStyle": "Explanatory"
}
```

> **မှတ်ချက်**: သီးသန့် `/output-style` command ကို v2.1.73 မှာ deprecate လုပ်ပြီး v2.1.91 မှာ ဖယ်ရှားခဲ့ပေမဲ့ **v2.1.269 မှာ ပြန်ရောက်လာပြီး** v2.1.278 မှာ အသုံးပြုနိုင်ပါတယ်။ Headless နဲ့ Remote Control session တွေမှာ အလုပ်လုပ်ပါတယ်။ `/config` နဲ့ `outputStyle` setting ကလည်း အလုပ်လုပ်ဆဲပါ။

v2.1.251 ကစပြီး session အလယ်မှာ style ပြောင်းရင် နောက် message မှာ သက်ရောက်ပါတယ်။ Claude Code က style အသစ်ရဲ့ instruction တွေကို conversation ထဲ message တစ်ခုအဖြစ် ပို့ပါတယ်။ အရင် version တွေမှာ style အသစ်ကို `/clear` ပြီးမှ ဒါမှမဟုတ် session အသစ်မှာမှ apply လုပ်ခဲ့ပါတယ်။ Terminal မှာ style file တွေကို startup မှာ ဖတ်လို့ ဖန်တီးပြီး ဒါမှမဟုတ် edit လုပ်ပြီးရင် Claude Code ကို restart လုပ်ပါ။

<a id="custom-output-styles"></a>

### Custom output style တွေ

Custom style ဆိုတာ frontmatter ပါတဲ့ Markdown file တစ်ခု ဖြစ်ပြီး အဆင့်သုံးဆင့်ထဲက တစ်ခုမှာ သိမ်းပါတယ်:

- User: `~/.claude/output-styles/`
- Project: `.claude/output-styles/`
- Managed policy: managed settings directory ထဲက `.claude/output-styles/`

Project style တွေကို working directory နဲ့ repo root ကြားက `.claude/output-styles/` တိုင်းကနေ load လုပ်ပါတယ်။ v2.1.178 အရ nested directory တွေက style နာမည်တူကို သတ်မှတ်ထားရင် working directory နဲ့ အနီးဆုံးဟာက နိုင်ပါတယ်။

```markdown
---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---

When explaining code, architecture, or data flow, start with a Mermaid diagram
showing the structure, then explain in prose.
```

| Frontmatter | ရည်ရွယ်ချက် | Default |
|-------------|---------|---------|
| `name` | File နာမည် မဟုတ်ရင် style နာမည် | File နာမည်ကနေ ယူပါတယ် |
| `description` | `/config` picker မှာ ပြပါတယ် | မရှိ |
| `keep-coding-instructions` | Claude Code ရဲ့ built-in software engineering instruction တွေကို ထိန်းထားပါတယ် | `false` |
| `force-for-plugin` | Plugin style တွေအတွက်ပဲ: plugin ဖွင့်ထားတိုင်း user ရဲ့ `outputStyle` ကို override လုပ်ပြီး အလိုအလျောက် apply လုပ်ပါတယ် | `false` |

Claude ဆက်သွယ်ပုံကို ပြောင်းနေပေမဲ့ code ကိုတော့ အရင်အတိုင်း ရေးစေချင်တဲ့အခါ **`keep-coding-instructions: true` ကို set လုပ်ပါ**။ Claude က software engineering လုံးဝ မလုပ်တဲ့အခါ — writing assistant ဒါမှမဟုတ် data analyst — ချန်ထားပါ။

<a id="scope-and-cost"></a>

### Scope နဲ့ ကုန်ကျစရိတ်

Output style တွေက **main conversation မှာပဲ** သက်ရောက်ပါတယ်။ Subagent က သူ့ကိုယ်ပိုင် system prompt ကို run လို့ style တွေက subagent တွေ တုံ့ပြန်ပုံကို မပြောင်းပါဘူး။ Fork ကတော့ ခြွင်းချက်ဖြစ်ပြီး parent ရဲ့ system prompt အပြည့်အစုံကို အမွေဆက်ခံပါတယ်။

Instruction တွေ ထည့်တာက input token တွေကို တိုးစေပေမဲ့ ပထမ request ပြီးနောက် အများစုကို prompt caching က စုပ်ယူပါတယ်။ Explanatory နဲ့ Learning က ဒီဇိုင်းအရ ပိုရှည်တဲ့ response တွေ ထုတ်လို့ output token တွေ တိုးပါတယ်။

<a id="how-it-compares"></a>

### နှိုင်းယှဉ်ချက်

| Feature | အလုပ်လုပ်ပုံ | ဘယ်အချိန် သုံးမလဲ |
|---------|--------------|-------------|
| Output style တွေ | System prompt ကို ပြင်ဆင်ပါတယ် | Turn တိုင်းမှာ role၊ tone ဒါမှမဟုတ် format တစ်မျိုး လိုချင်တဲ့အခါ |
| [CLAUDE.md](../02-memory/) | System prompt နောက်မှာ user message တစ်ခု ထည့်ပါတယ် | Claude က project convention တွေကို အမြဲသိနေသင့်တဲ့အခါ |
| `--append-system-prompt` | ဘာမှ မဖယ်ဘဲ system prompt နောက်မှာ ထပ်ဖြည့်ပါတယ် | ခေါ်သုံးမှု တစ်ကြိမ်အတွက် တစ်ခါတည်း ထပ်ဖြည့်ချက် |
| [Subagents](../04-subagents/) | ကိုယ်ပိုင် system prompt၊ model နဲ့ tool တွေနဲ့ run ပါတယ် | သီးခြား scope လုပ်ထားတဲ့ helper လိုချင်တဲ့အခါ |
| [Skills](../03-skills/) | ခေါ်သုံးတဲ့အခါ task အလိုက် instruction တွေကို load လုပ်ပါတယ် | ပြန်သုံးလို့ရတဲ့ workflow ရှိတဲ့အခါ |

---

<a id="status-line"></a>

## Status Line

Status line ဆိုတာ output ကို session ရဲ့ အောက်ခြေမှာ render လုပ်တဲ့ custom command တစ်ခု ဖြစ်ပါတယ်။ `/statusline` နဲ့ configure လုပ်ပါ ဒါမှမဟုတ် တိုက်ရိုက် သတ်မှတ်ပါ:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 0
  }
}
```

`padding` ရဲ့ default က `0` ဖြစ်ပါတယ်။ Claude Code က JSON object တစ်ခုကို stdin ကနေ command ဆီ pipe လုပ်လို့ ဘာပြမလဲဆိုတာ script က ဆုံးဖြတ်ပါတယ်။

<a id="available-input-fields"></a>

### ရနိုင်တဲ့ input field တွေ

| Group | Field တွေ |
|-------|--------|
| Session | `session_id`၊ `session_name`၊ `prompt_id`၊ `transcript_path`၊ `cwd`၊ `version` |
| Model | `model.id`၊ `output_style.name`၊ `effort.level`၊ `fast_mode`၊ `thinking.enabled` |
| Agent | `agent.name`၊ `vim.mode` |
| Cost | `cost.total_cost_usd`၊ `cost.total_duration_ms`၊ `cost.total_api_duration_ms`၊ `cost.total_lines_added` |
| Context | `context_window.context_window_size`၊ `.current_usage`၊ `.remaining_percentage`၊ `.total_input_tokens`၊ `.used_percentage` |
| Limits | `rate_limits.five_hour.used_percentage`၊ `.resets_at` |
| Repo | `pr.number`၊ `pr.review_state`၊ `workspace.project_dir`၊ `workspace.added_dirs`၊ `workspace.git_worktree`၊ `workspace.repo.host` |
| Worktree | `worktree.name`၊ `.branch`၊ `.path`၊ `.original_branch`၊ `.original_cwd` |

<a id="example"></a>

### နမူနာ

```bash
#!/bin/bash
# ~/.claude/statusline.sh — model၊ context အသုံးပြုမှုနဲ့ ကုန်ကျစရိတ်
input=$(cat)
model=$(echo "$input" | jq -r '.model.id')
used=$(echo "$input" | jq -r '.context_window.used_percentage')
cost=$(echo "$input" | jq -r '.cost.total_cost_usd')
printf '%s | ctx %.0f%% | $%.2f' "$model" "$used" "$cost"
```

> **မှတ်ချက်**: `statusLine` က workspace trust လိုပါတယ်။ Status-line script တွေက terminal အရွယ်အစားနဲ့ output ကို ညှိနိုင်အောင် environment ထဲမှာ `COLUMNS` နဲ့ `LINES` ကိုလည်း လက်ခံရရှိပါတယ် (v2.1.153+)။

---

<a id="tui-mode-fullscreen"></a>

## TUI Mode (Fullscreen)

> **v2.1.110 မှာ အသစ်**

TUI (Text User Interface) mode က Claude Code ကို fullscreen မှာ flicker မရှိတဲ့ output နဲ့ render လုပ်ပါတယ် — tmux ဒါမှမဟုတ် iTerm2 split pane လို terminal multiplexer တွေအတွက် အကောင်းဆုံး ဖြစ်ပါတယ်။

<a id="enabling-tui-mode"></a>

### TUI Mode ကို ဖွင့်ခြင်း

`/tui` command နဲ့ renderer ကို ပြောင်းပါ ဒါမှမဟုတ် launch မလုပ်ခင် `CLAUDE_CODE_NO_FLICKER=1` ကို set လုပ်ပါ:

```bash
/tui fullscreen               # session ထဲကနေ fullscreen ကို ပြောင်းပါ
/tui default                  # classic renderer ကို ပြန်ပြောင်းပါ
CLAUDE_CODE_NO_FLICKER=1 claude  # fullscreen နဲ့ တိုက်ရိုက် စပါ
```

<a id="configuration-1"></a>

### Configuration

| Setting | ဖော်ပြချက် | Default |
|---------|-------------|---------|
| `autoScrollEnabled` | နောက်ဆုံး message ဆီ အလိုအလျောက် scroll လုပ်ပါတယ် | `true` |

`/config` ဒါမှမဟုတ် `settings.json` ကနေ auto-scroll ကို ပိတ်ပါ:

```json
{
  "autoScrollEnabled": false
}
```

<a id="focus-view"></a>

### Focus View

`/focus` command က focus view ကို toggle လုပ်ပါတယ် — အရေးအကြီးဆုံး output ကိုပဲ ပြတဲ့ အာရုံမပျံ့စေတဲ့ display ဖြစ်ပါတယ်။ `Ctrl+O` က အခု normal နဲ့ verbose transcript ကြားမှာပဲ toggle လုပ်ပါတယ် (focus view က `/focus` ဖြစ်ပါတယ်)။

---

<a id="voice-dictation"></a>

## Voice Dictation

Voice Dictation က Claude Code အတွက် push-to-talk voice input ကို ပေးလို့ prompt တွေကို ရိုက်မယ့်အစား ပြောနိုင်ပါတယ်။

<a id="activating-voice-dictation"></a>

### Voice Dictation ကို ဖွင့်ခြင်း

```
/voice
```

<a id="features"></a>

### Feature တွေ

| Feature | ဖော်ပြချက် |
|---------|-------------|
| **Push-to-talk** | Record လုပ်ဖို့ key ကို ဖိထားပြီး ပို့ဖို့ လွှတ်ပါ |
| **ဘာသာစကား 20 ခု** | Speech-to-text က ဘာသာစကား 20 ခုကို support လုပ်ပါတယ် |
| **Custom keybinding** | `/keybindings` ကနေ push-to-talk key ကို configure လုပ်ပါ |
| **Account လိုအပ်ချက်** | STT processing အတွက် Claude.ai account လိုပါတယ် |

<a id="configuration-2"></a>

### Configuration

Keybindings file (`/keybindings`) ထဲမှာ push-to-talk keybinding ကို customize လုပ်ပါ။ Voice dictation က speech-to-text processing အတွက် သင့် Claude.ai account ကို သုံးပါတယ်။

---

<a id="channels"></a>

## Channel တွေ

Channels ဆိုတာ ပြင်ပ service တွေကနေ event တွေကို MCP server တွေကနေတဆင့် run နေတဲ့ Claude Code session ထဲ push လုပ်ပေးတဲ့ Research Preview feature တစ်ခု ဖြစ်ပါတယ်။ Source တွေမှာ Telegram၊ Discord၊ iMessage နဲ့ ကြိုက်တဲ့ webhook တွေ ပါဝင်ပြီး Claude ကို poll မလုပ်ဘဲ real-time notification တွေကို တုံ့ပြန်ခွင့်ပေးပါတယ်။

> **Auth (v2.1.128+)**: `--channels` က အခု Pro/Max/Ultra OAuth **ရော** API-key (console) authentication **ရော** နဲ့ အလုပ်လုပ်ပါတယ်။ အရင် release တွေမှာ OAuth လိုခဲ့ပါတယ်။

<a id="subscribing-to-channels"></a>

### Channel တွေကို Subscribe လုပ်ခြင်း

```bash
# Startup မှာ channel plugin တစ်ခုကို subscribe လုပ်ပါ
claude --channels plugin:telegram@claude-plugins-official

# Source အများအပြားကို subscribe လုပ်ပါ (space ခြားပါ)
claude --channels plugin:discord@claude-plugins-official plugin:telegram@claude-plugins-official
```

<a id="supported-integrations"></a>

### Support လုပ်တဲ့ Integration တွေ

| Integration | ဖော်ပြချက် |
|-------------|-------------|
| **Discord** | Session ထဲမှာ Discord message တွေကို လက်ခံပြီး တုံ့ပြန်ပါတယ် |
| **Telegram** | Session ထဲမှာ Telegram message တွေကို လက်ခံပြီး တုံ့ပြန်ပါတယ် |
| **iMessage** | Session ထဲမှာ iMessage notification တွေကို လက်ခံပါတယ် |
| **Webhooks** | ကြိုက်တဲ့ webhook source တွေကနေ event တွေကို လက်ခံပါတယ် |

<a id="configuration-3"></a>

### Configuration

Startup မှာ `--channels` flag နဲ့ channel တွေကို configure လုပ်ပါ။ Enterprise deployment တွေအတွက် ဘယ် channel plugin တွေကို ခွင့်ပြုမလဲ ထိန်းချုပ်ဖို့ managed setting ကို သုံးပါ:

```json
{
  "channelsEnabled": true,
  "allowedChannelPlugins": [
    { "marketplace": "claude-plugins-official", "plugin": "discord" },
    { "marketplace": "claude-plugins-official", "plugin": "telegram" }
  ]
}
```

`allowedChannelPlugins` managed setting က organization တစ်ခုလုံးမှာ ဘယ် channel plugin တွေကို ခွင့်ပြုမလဲ ထိန်းချုပ်ပါတယ်။ Anthropic ထိန်းသိမ်းတဲ့ allowlist ကို အစားထိုးပြီး `channelsEnabled: true` လိုပါတယ်။

<a id="how-it-works"></a>

### အလုပ်လုပ်ပုံ

1. MCP server တွေက ပြင်ပ service တွေနဲ့ ချိတ်ဆက်တဲ့ channel plugin တွေအဖြစ် လုပ်ဆောင်ပါတယ်
2. ဝင်လာတဲ့ message နဲ့ event တွေကို active Claude Code session ထဲ push လုပ်ပါတယ်
3. Claude က session context အတွင်းမှာ message တွေကို ဖတ်ပြီး တုံ့ပြန်နိုင်ပါတယ်
4. Channel plugin တွေက Anthropic ထိန်းသိမ်းတဲ့ allowlist ပေါ်မှာ ရှိရမယ်၊ ဒါမှမဟုတ် admin က သတ်မှတ်ထားရင် organization ရဲ့ `allowedChannelPlugins` list ပေါ်မှာ ရှိရပါမယ်
5. Poll လုပ်စရာ မလိုပါ — event တွေကို real time မှာ push လုပ်ပါတယ်

---

<a id="chrome-integration"></a>

## Chrome Integration

Chrome Integration က live web automation နဲ့ debugging အတွက် Claude Code ကို သင့် Chrome ဒါမှမဟုတ် Microsoft Edge browser နဲ့ ချိတ်ဆက်ပေးပါတယ်။ ဒါက v2.0.73+ ကစပြီး ရနိုင်တဲ့ beta feature ဖြစ်ပါတယ် (Claude in Chrome extension v1.0.36+ လိုပါတယ်)။

<a id="enabling-chrome-integration"></a>

### Chrome Integration ကို ဖွင့်ခြင်း

**Startup မှာ**:

```bash
claude --chrome      # Chrome connection ကို ဖွင့်ပါ
claude --no-chrome   # Chrome connection ကို ပိတ်ပါ
```

**Session အတွင်းမှာ**:

```
/chrome
```

နောက်ပိုင်း session အားလုံးအတွက် Chrome Integration ကို ဖွင့်ဖို့ "Enabled by default" ကို ရွေးပါ။ Claude Code က browser ရဲ့ login state ကို မျှဝေသုံးလို့ authenticate လုပ်ထားတဲ့ web app တွေနဲ့ အပြန်အလှန် လုပ်ဆောင်နိုင်ပါတယ်။

> **မှတ်ချက်**: v2.1.290 ကစပြီး project ရဲ့ settings file တွေက Chrome integration ကို ဖွင့်လို့ မရပါဘူး — `--chrome`၊ `/chrome` ဒါမှမဟုတ် user settings ကို သုံးပါ။

<a id="capabilities"></a>

### Capability တွေ

| Capability | ဖော်ပြချက် |
|------------|-------------|
| **Live debugging** | Console log တွေကို ဖတ်ခြင်း၊ DOM element တွေကို စစ်ဆေးခြင်း၊ JavaScript ကို real time မှာ debug လုပ်ခြင်း |
| **Design verification** | Render လုပ်ထားတဲ့ page တွေကို design mockup တွေနဲ့ နှိုင်းယှဉ်ခြင်း |
| **Form validation** | Form submission၊ input validation နဲ့ error handling ကို test လုပ်ခြင်း |
| **Web app testing** | Authenticate လုပ်ထားတဲ့ app တွေ (Gmail၊ Google Docs၊ Notion စတာတွေ) နဲ့ အပြန်အလှန် လုပ်ဆောင်ခြင်း |
| **Data extraction** | Web page တွေကနေ content ကို scrape လုပ်ပြီး process လုပ်ခြင်း |
| **Session recording** | Browser interaction တွေကို GIF file အဖြစ် record လုပ်ခြင်း |

<a id="site-level-permissions"></a>

### Site အဆင့် permission တွေ

Chrome extension က site အလိုက် access ကို စီမံပါတယ်။ Extension popup ကနေ သတ်မှတ်ထားတဲ့ site တွေအတွက် access ကို ဘယ်အချိန်မဆို ပေးနိုင် ဒါမှမဟုတ် ရုပ်သိမ်းနိုင်ပါတယ်။ Claude Code က သင် တိတိကျကျ ခွင့်ပြုထားတဲ့ site တွေနဲ့ပဲ အပြန်အလှန် လုပ်ဆောင်ပါတယ်။

<a id="how-it-works-1"></a>

### အလုပ်လုပ်ပုံ

Claude Code က browser ကို မြင်ရတဲ့ window ထဲမှာ ထိန်းချုပ်ပါတယ် — action တွေ ဖြစ်နေတာကို real time မှာ ကြည့်နိုင်ပါတယ်။ Browser က login page ဒါမှမဟုတ် CAPTCHA ကို ကြုံရတဲ့အခါ Claude က ရပ်ပြီး ဆက်မလုပ်ခင် သင်ကိုယ်တိုင် ကိုင်တွယ်တာကို စောင့်ပါတယ်။

<a id="known-limitations"></a>

### သိထားတဲ့ ကန့်သတ်ချက်တွေ

- **Browser support**: Chrome နဲ့ Edge။ Claude Code က Brave၊ Arc၊ Vivaldi နဲ့ Opera လို တခြား Chromium-based browser တွေမှာလည်း ချိတ်ဆက်ပါတယ်
- **WSL**: Windows Subsystem for Linux မှာ မရနိုင်ပါ
- **Third-party provider တွေ**: Bedrock၊ Vertex ဒါမှမဟုတ် Foundry API provider တွေနဲ့ support မလုပ်ပါ
- **Service worker idle**: ကြာရှည်တဲ့ session တွေအတွင်း Chrome extension service worker က idle ဖြစ်သွားနိုင်ပါတယ်

> **အကြံပြုချက်**: Chrome Integration က beta feature ဖြစ်ပါတယ်။ နောက် release တွေမှာ browser support ချဲ့ထွင်နိုင်ပါတယ်။

---

<a id="remote-control"></a>

## Remote Control

Remote Control က local မှာ run နေတဲ့ Claude Code session ကို ဖုန်း၊ tablet ဒါမှမဟုတ် ဘယ် browser ကမဆို ဆက်လုပ်ခွင့်ပေးပါတယ်။ Local session က သင့်စက်ပေါ်မှာ ဆက် run နေပါတယ် — cloud ဆီ ဘာမှ မရွှေ့ပါဘူး။ Pro၊ Max၊ Ultra၊ Team နဲ့ Enterprise plan တွေမှာ ရနိုင်ပါတယ် (v2.1.51+)။ Enterprise custom role တွေက သင့် access ကို ထိန်းချုပ်ထားရင် cloud sessions permission နဲ့ **Claude Code remote control** permission နှစ်ခုလုံးပါတဲ့ role လိုပါတယ်။

Remote Control က **research preview မဟုတ်တော့ပါဘူး** — 2026 ရဲ့ week 34 မှာ label ကို ဖြုတ်ခဲ့ပါတယ်။ `claude remote-control` run နေတဲ့ ဘယ်စက်မဆို အခု Claude app ရဲ့ Code tab မှာ **device card** အဖြစ် ပေါ်လို့ အဲဒီစက်ပေါ်မှာ session တစ်ခုကို အရင်စပြီးမှ ချိတ်ဆက်စရာ မလိုဘဲ ဖုန်းကနေ တိုက်ရိုက် စနိုင်ပါတယ်။

<a id="starting-remote-control"></a>

### Remote Control ကို စတင်ခြင်း

**CLI ကနေ**:

```bash
# Default session နာမည်နဲ့ စပါ
claude remote-control

# Custom နာမည်နဲ့ စပါ
claude remote-control --name "Auth Refactor"
```

**Session အတွင်းကနေ**:

```
/remote-control
/remote-control "Auth Refactor"
```

**ရနိုင်တဲ့ flag တွေ**:

| Flag | ဖော်ပြချက် |
|------|-------------|
| `--name "title"` | လွယ်လွယ်ကူကူ ခွဲခြားနိုင်ဖို့ custom session title |
| `--verbose` | အသေးစိတ် connection log တွေကို ပြပါတယ် |
| `--settings <file>` | Server စတင်တဲ့ session တိုင်းမှာ settings file တစ်ခုကို apply လုပ်ပါတယ် (v2.1.321)။ File ပြောင်းသွားရင် `claude remote-control` ကို restart မလုပ်မချင်း session အသစ် မစပါဘူး။ `remote-control` နောက်မှာ ထားပါ: verb ရှေ့မှာ `--settings` ထားရင် Remote Control က စဖို့ ငြင်းပါတယ် |

> **မှတ်ချက် (v2.1.300)**: `claude remote-control` က `--sandbox` ဒါမှမဟုတ် `--no-sandbox` ကို လက်မခံတော့ပါဘူး (ဘယ်တော့မှ အကျိုးသက်ရောက်မှု မရှိခဲ့ပါဘူး၊ တစ်ခုခုကို ပေးရင် အခု error နဲ့ exit လုပ်ပါတယ်)။ Remote Control session တွေကို sandbox လုပ်ဖို့ settings file ထဲမှာ `sandbox.enabled` ကို set လုပ်ပါ။

> **Exit status နဲ့ share link တွေ (v2.1.325)**: Changelog က `claude remote-control` က ကိုယ့်ဘာသာ ရပ်တဲ့အခါ status 4 နဲ့ (single-session run တွေကတော့ 0 နဲ့ exit ဆဲ) register မလုပ်နိုင်တဲ့အခါ 69 နဲ့ အခု exit လုပ်တယ်လို့ ထပ်ဖြည့်ထားလို့ service manager က ပြန်စနိုင်ပါတယ်။ Remote Control docs မှာ ဒီ code တွေကို မဖော်ပြရသေးပါဘူး။ ချိတ်ထားတဲ့ session မှာ share link ရှိရင် ဒါမှမဟုတ် Claude Code က စစ်လို့ မရရင် `/resume` နဲ့ `/teleport` က တခြား conversation တစ်ခုကို ဖွင့်တဲ့အခါ Remote Control ကို ဖြတ်ပါတယ်၊ မဟုတ်ရင် link ရှိသူတွေက မြင်သွားမှာ ဖြစ်လို့ပါ။ Conversation အသစ်ကို ချိတ်ဖို့ `/remote-control` ကို run ပါ။ Remote Control docs က share-link စစ်ဆေးမှုကို v2.1.324 လို့ ရက်စွဲတပ်ထားပြီး changelog က v2.1.325 မှာ ဖော်ပြထားပါတယ်။

<a id="connecting-to-a-session"></a>

### Session တစ်ခုနဲ့ ချိတ်ဆက်ခြင်း

တခြား device ကနေ ချိတ်ဆက်ဖို့ နည်းလမ်း သုံးမျိုး:

1. **Session URL** — Session စတင်တဲ့အခါ terminal မှာ print လုပ်ပါတယ်၊ ဘယ် browser မှာမဆို ဖွင့်ပါ
2. **QR code** — စတင်ပြီးနောက် scan လုပ်လို့ရတဲ့ QR code ကို ပြဖို့ `spacebar` ကို နှိပ်ပါ
3. **နာမည်နဲ့ ရှာခြင်း** — claude.ai/code ဒါမှမဟုတ် Claude mobile app (iOS/Android) မှာ session တွေကို ရှာကြည့်ပါ

<a id="security"></a>

### လုံခြုံရေး

- သင့်စက်ပေါ်မှာ **inbound port မဖွင့်ပါ**
- TLS ကနေ **outbound HTTPS ပဲ**
- **Scope သတ်မှတ်ထားတဲ့ credential တွေ** — သက်တမ်းတို၊ scope ကျဉ်းတဲ့ token အများအပြား
- **Session isolation** — remote session တစ်ခုစီက သီးခြားဖြစ်ပါတယ်

<a id="remote-control-vs-claude-code-on-the-web"></a>

### Remote Control နဲ့ web ပေါ်က Claude Code နှိုင်းယှဉ်ချက်

| ရှုထောင့် | Remote Control | Web ပေါ်က Claude Code |
|--------|---------------|-------------------|
| **Execution** | သင့်စက်ပေါ်မှာ run ပါတယ် | Anthropic cloud ပေါ်မှာ run ပါတယ် |
| **Local tool တွေ** | Local MCP server၊ file နဲ့ CLI ကို အပြည့်အဝ access ရပါတယ် | Local dependency မရှိပါ |
| **အသုံးပြုပုံ** | Local အလုပ်ကို တခြား device ကနေ ဆက်လုပ်ခြင်း | ဘယ် browser ကမဆို အသစ်စခြင်း |

<a id="limitations"></a>

### ကန့်သတ်ချက်တွေ

- Interactive Claude Code process တစ်ခုမှာ remote session တစ်ခု — server mode (`claude remote-control`) က တစ်ပြိုင်နက် အများအပြားကို serve လုပ်ပါတယ် (`--capacity`၊ default 32)
- Host စက်ပေါ်မှာ terminal ကို ဖွင့်ထားရပါမယ်
- Network ချိတ်မရရင် server mode က ~10 မိနစ်ကြာရင် exit လုပ်ပါတယ်။ Interactive session ကတော့ ဆက်ကြိုးစားပြီး network ပြန်ရလာရင် ပြန်ချိတ်ပါတယ်
- Session က စတင်ခဲ့တဲ့ folder ထဲမှာပဲ နေပါတယ်။ ချိတ်ထားတဲ့ client က တခြား folder ကို ရွှေ့လို့ မရပါဘူး (v2.1.321)

<a id="use-cases-1"></a>

### အသုံးပြုပုံ ဥပမာတွေ

- စားပွဲနဲ့ ဝေးနေတုန်း mobile device ဒါမှမဟုတ် tablet ကနေ Claude Code ကို ထိန်းချုပ်ခြင်း
- Local tool execution ကို ထိန်းထားရင်း ပိုကြွယ်ဝတဲ့ claude.ai UI ကို သုံးခြင်း
- Local development environment အပြည့်အစုံနဲ့ ခရီးသွားရင်း code review အမြန်လုပ်ခြင်း

<a id="push-notifications-v21110"></a>

### Push Notification တွေ (v2.1.110)

Remote Control active ဖြစ်ပြီး `/config` ထဲမှာ "Push when Claude decides" ကို ဖွင့်ထားရင် Claude က သင့်ဖုန်းဆီ mobile push notification တွေ ပို့နိုင်ပါတယ် — ဥပမာ ကြာရှည်တဲ့ task ပြီးတဲ့အခါ ဒါမှမဟုတ် သင့် input လိုတဲ့အခါ။

ဖွင့်ဖို့:
1. Remote Control ကို ဖွင့်ပါ: `/remote-control` ဒါမှမဟုတ် `claude --rc`
2. `/config` ကို ဖွင့်ပြီး **Push when Claude decides** ကို ဖွင့်ပါ

Push notification တွေက Claude subscription နဲ့ Claude mobile app လိုပါတယ်။

<a id="disabling-remote-control-disableremotecontrol-v21128"></a>

### Remote Control ကို ပိတ်ခြင်း (`disableRemoteControl`၊ v2.1.128+)

Team ဒါမှမဟုတ် Enterprise plan တွေက admin တွေက `disableRemoteControl` setting နဲ့ Remote Control ကို လုံးဝ block လုပ်နိုင်ပါတယ်။ `true` ဖြစ်ရင် `claude remote-control` ရော `/remote-control` ရော စဖို့ ငြင်းပါတယ်။

```json
{
  "disableRemoteControl": true
}
```

User တစ်ဦးချင်းက override မလုပ်နိုင်အောင် setting ကို **managed/policy** scope မှာ လိုက်နာပါတယ် (ဥပမာ macOS မှာ `/Library/Application Support/ClaudeCode/managed-settings.json`)။ Organization တစ်ခုလုံးမှာ local-only execution ကို အတင်းကျင့်သုံးရမယ့်အခါ အသုံးဝင်ပါတယ်။

> **API-key tier တွေကြောင့် Remote Control အလိုအလျောက် ပိတ်တဲ့အခါ (v2.1.139)**: အောက်ပါထဲက တစ်ခုခုကို set လုပ်ထားတိုင်း claude.ai နဲ့ တစ်ပြိုင်နက် login ဝင်ထားရင်တောင် Remote Control ကို **တိတ်တဆိတ် ပိတ်ပါတယ်**:
>
> - `ANTHROPIC_API_KEY`
> - `ANTHROPIC_AUTH_TOKEN`
> - `apiKeyHelper` (settings.json)
>
> အဲဒီ အခြေအနေကပဲ [`/schedule`](#scheduled-tasks)၊ claude.ai MCP connector တွေနဲ့ notification preference တွေကို ပိတ်ပါတယ် — claude.ai နဲ့ ချိတ်ထားတဲ့ surface လေးခုလုံးက OAuth login က active credential ဖြစ်မှ ရပါတယ်။ ဒီ feature တွေကို သုံးဖို့ API key ကို unset လုပ်ပါ (ဒါမှမဟုတ် Pro/Max/Ultra OAuth tier ပေါ်မှာ run ပါ)။

---

<a id="web-sessions"></a>

## Web Session တွေ

Web Session တွေက claude.ai/code မှာ browser ထဲ Claude Code ကို တိုက်ရိုက် run ခွင့်ပေးပါတယ်၊ ဒါမှမဟုတ် CLI ကနေ web session တွေ ဖန်တီးနိုင်ပါတယ်။

<a id="creating-a-web-session"></a>

### Web Session တစ်ခု ဖန်တီးခြင်း

```bash
# CLI ကနေ web session အသစ်တစ်ခု ဖန်တီးပါ
claude --cloud "implement the new API endpoints"   # --remote က deprecated alias ဖြစ်ပါတယ်
```

ဒါက ဘယ် browser ကမဆို ဝင်ကြည့်နိုင်တဲ့ claude.ai ပေါ်က Claude Code session တစ်ခုကို စတင်ပါတယ်။

<a id="resuming-web-sessions-locally"></a>

### Web Session တွေကို Local မှာ ပြန်စခြင်း

Web ပေါ်မှာ session တစ်ခု စခဲ့ပြီး local မှာ ဆက်လုပ်ချင်ရင်:

```bash
# Local terminal မှာ web session ကို ပြန်စပါ — web session တွေရဲ့ picker တစ်ခုကို ဖွင့်ပါတယ်
claude --teleport
```

ဒါမှမဟုတ် interactive REPL အတွင်းကနေ:

```text
/teleport
```

`/tp` က `/teleport` ရဲ့ alias ဖြစ်ပါတယ်။ နှစ်ခုလုံးက claude.ai subscription လိုပါတယ်။ Cloud session တွေက
local မှာ ဘယ်လို ဆက်လုပ်ရမလဲ ရှင်းပြတဲ့ `/teleport` hint ကို ပြပါတယ် (v2.1.223)။ Cloud session ကို compact လုပ်ထားရင် summary ပဲ ပါလာပါတယ် — summary လုပ်ထားတဲ့ အရင် message တွေကို terminal ဆီ မကူးပါဘူး (v2.1.311 ကစပြီး Claude Code က ဒီအကြောင်း သတိပေးပါတယ်)။

> **Changelog ကနေ ယူထားတာ**: v2.1.223 changelog မှာ သိပြီးသား session တစ်ခုဆီ တိုက်ရိုက် ခုန်သွားတဲ့
> argument ပုံစံ `claude --teleport <session id>` ကို ပြထားပါတယ်။ CLI
> reference မှာ picker ပုံစံချည်းသက်သက်ကိုပဲ မှတ်တမ်းတင်ထားလို့ session ID လက်ထဲ
> မရှိရင် `claude --teleport` ကို ဦးစားပေးပါ။

<a id="use-cases-2"></a>

### အသုံးပြုပုံ ဥပမာတွေ

- စက်တစ်လုံးမှာ အလုပ်စပြီး တခြားတစ်လုံးမှာ ဆက်လုပ်ခြင်း
- Team member တွေနဲ့ session URL ကို မျှဝေခြင်း
- Visual diff review အတွက် web UI ကို သုံးပြီး execution အတွက် terminal ကို ပြောင်းခြင်း

---

<a id="desktop-app"></a>

## Desktop App

Claude Code Desktop App က visual diff review၊ အပြိုင် session တွေနဲ့ ပေါင်းစပ်ထားတဲ့ connector တွေပါတဲ့ သီးသန့် application တစ်ခုကို ပေးပါတယ်။ macOS နဲ့ Windows အတွက် ရနိုင်ပါတယ် (Pro၊ Max၊ Ultra၊ Team နဲ့ Enterprise plan တွေ)။

<a id="installation"></a>

### Install လုပ်ခြင်း

သင့် platform အတွက် [claude.ai](https://claude.ai) ကနေ download လုပ်ပါ:
- **macOS**: Universal build (Apple Silicon နဲ့ Intel)
- **Windows**: x64 နဲ့ ARM64 installer တွေ ရနိုင်ပါတယ်

Setup instruction တွေအတွက် [Desktop Quickstart](https://code.claude.com/docs/en/desktop-quickstart) ကို ကြည့်ပါ။

<a id="handing-off-from-cli"></a>

### CLI ကနေ လွှဲပြောင်းခြင်း

လက်ရှိ CLI session ကို Desktop App ဆီ လွှဲပြောင်းပါ:

```
/desktop
```

<a id="core-features"></a>

### အဓိက feature တွေ

| Feature | ဖော်ပြချက် |
|---------|-------------|
| **Diff view** | Inline comment တွေနဲ့ file အလိုက် visual review၊ Claude က comment တွေကို ဖတ်ပြီး ပြင်ဆင်ပါတယ် |
| **App preview** | Live verification အတွက် embedded browser နဲ့ dev server တွေကို အလိုအလျောက် စပါတယ် |
| **PR monitoring** | **Auto-fix** က fail ဖြစ်နေတဲ့ CI check တွေနဲ့ review comment တွေကို Claude ကို ပြင်စေပါတယ်။ **Merge when ready** က GitHub auto-merge ကို ဖွင့်ပါတယ် (base branch က merge queue မသုံးရင် local session တွေမှာ squash)။ နှစ်ခုလုံးက session ရဲ့ **Changes** card ထဲက pull request ရဲ့ **⋮** menu မှာ ရှိပါတယ် |
| **အပြိုင် session တွေ** | Sidebar ထဲမှာ session အများအပြား။ Session တစ်ခုကို ကိုယ်ပိုင် Git worktree ပေးဖို့ prompt box အောက်က **Worktree** button ကို ဖွင့်ပါ (default ပိတ်ထားပါတယ်) |
| **Scheduled task တွေ** | App ဖွင့်ထားတုန်း run တဲ့ ထပ်ခါထပ်ခါ task တွေ (နာရီတိုင်း၊ နေ့တိုင်း၊ ရုံးဖွင့်ရက်၊ အပတ်တိုင်း) |
| **Rich rendering** | Syntax highlighting နဲ့ code၊ markdown နဲ့ diagram rendering။ GitHub-Flavored-Markdown task-list checkbox တွေ (`- [ ]` / `- [x]`) က checkbox အဖြစ် render ဖြစ်ပါတယ် (v2.1.149+) |

<a id="app-preview-configuration"></a>

### App preview configuration

`.claude/launch.json` ထဲမှာ dev server behavior ကို configure လုပ်ပါ:

```json
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

<a id="connectors"></a>

### Connector တွေ

ပိုကြွယ်ဝတဲ့ context အတွက် ပြင်ပ service တွေကို ချိတ်ဆက်ပါ:

| Connector | Capability |
|-----------|------------|
| **GitHub** | PR monitoring၊ issue tracking၊ code review |
| **Slack** | Notification တွေ၊ channel context |
| **Linear** | Issue tracking၊ sprint management |
| **Notion** | Documentation၊ knowledge base access |
| **Asana** | Task management၊ project tracking |
| **Calendar** | Schedule သိရှိမှု၊ meeting context |

> **မှတ်ချက်**: Remote (cloud) session တွေအတွက် connector တွေ မရနိုင်ပါဘူး။

<a id="remote-and-ssh-sessions"></a>

### Remote နဲ့ SSH session တွေ

- **Remote session တွေ**: Anthropic cloud infrastructure ပေါ်မှာ run ပါတယ်၊ app ပိတ်ထားရင်တောင် ဆက်လုပ်ပါတယ်။ claude.ai/code ဒါမှမဟုတ် Claude mobile app ကနေ ဝင်ကြည့်နိုင်ပါတယ်
- **SSH session တွေ**: Remote filesystem နဲ့ tool တွေကို အပြည့်အဝ access ရပြီး SSH ကနေ remote စက်တွေနဲ့ ချိတ်ဆက်ပါတယ်။ Remote စက်ပေါ်မှာ Claude Code ကို install လုပ်ထားရပါမယ်

<a id="permission-modes-in-desktop"></a>

### Desktop ထဲက permission mode တွေ

Desktop App က CLI နဲ့ တူတဲ့ permission mode တွေကို support လုပ်ပါတယ်:

| Mode | Behavior |
|------|----------|
| **Manual** (default) | Edit နဲ့ command တိုင်းကို review လုပ်ပြီး approve လုပ်ပါ |
| **Accept edits** | File edit တွေကို အလိုအလျောက် approve လုပ်ပါတယ်၊ command တွေက ကိုယ်တိုင် approve လိုပါတယ် |
| **Plan** | ပြောင်းလဲမှု မလုပ်ခင် နည်းလမ်းကို review လုပ်ပါ |
| **Auto** | ပုံမှန် prompt တွေ မပါဘဲ run ပါတယ်၊ background classifier က action တွေကို အရင်စစ်ပါတယ် |
| **Bypass permissions** | အလိုအလျောက် execution (sandbox-only၊ admin က ထိန်းချုပ်) |

<a id="enterprise-features"></a>

### Enterprise feature တွေ

- **Admin console**: Organization အတွက် Code tab access နဲ့ permission settings ကို ထိန်းချုပ်ပါ
- **MDM deployment**: macOS မှာ MDM ဒါမှမဟုတ် Windows မှာ MSIX နဲ့ deploy လုပ်ပါ
- **SSO integration**: Organization member တွေအတွက် single sign-on ကို မဖြစ်မနေ သတ်မှတ်ပါ
- **Managed settings**: Team configuration နဲ့ model ရနိုင်မှုကို ဗဟိုကနေ စီမံပါ

---

<a id="task-list"></a>

## Task List

Task List feature က context compaction တွေ (conversation history ကို context window နဲ့ ကိုက်အောင် ဖြတ်တောက်တဲ့အခါ) ကို ကျော်လွန်ပြီး ဆက်ရှိနေတဲ့ persistent task tracking ကို ပေးပါတယ်။

<a id="toggling-the-task-list"></a>

### Task List ကို Toggle လုပ်ခြင်း

Session အတွင်းမှာ task list view ကို ဖွင့်/ပိတ် လုပ်ဖို့ `Ctrl+T` ကို နှိပ်ပါ။

<a id="persistent-tasks"></a>

### Persistent Task တွေ

Task တွေက context compaction တွေကို ဖြတ်ပြီး ဆက်ရှိနေလို့ conversation context ကို ဖြတ်တောက်တဲ့အခါ ကြာရှည်တဲ့ work item တွေ မပျောက်ပါဘူး။ ဒါက ရှုပ်ထွေးပြီး အဆင့်များတဲ့ implementation တွေအတွက် အထူးအသုံးဝင်ပါတယ်။

<a id="named-task-directories"></a>

### နာမည်ပေးထားတဲ့ Task Directory တွေ

Session တွေကြား မျှဝေထားတဲ့ နာမည်ပေးထားတဲ့ task directory တွေ ဖန်တီးဖို့ `CLAUDE_CODE_TASK_LIST_ID` environment variable ကို သုံးပါ:

```bash
export CLAUDE_CODE_TASK_LIST_ID=my-project-sprint-3
```

ဒါက session အများအပြားကို task list တူတူ မျှဝေခွင့်ပေးလို့ team workflow တွေ ဒါမှမဟုတ် session အများအပြားပါတဲ့ project တွေအတွက် အသုံးဝင်ပါတယ်။

---

<a id="prompt-suggestions"></a>

## Prompt Suggestion တွေ

Prompt Suggestion တွေက git history နဲ့ လက်ရှိ conversation context ပေါ်အခြေခံပြီး မီးခိုးရောင်ဖျော့ နမူနာ command တွေကို ပြပါတယ်။

<a id="how-it-works-2"></a>

### အလုပ်လုပ်ပုံ

- Suggestion တွေက input prompt အောက်မှာ မီးခိုးရောင်ဖျော့ text အဖြစ် ပေါ်ပါတယ်
- Suggestion ကို prompt input ထဲ ထည့်ဖို့ `Tab` ဒါမှမဟုတ် `Right arrow` ကို နှိပ်ပြီး submit လုပ်ဖို့ `Enter` ကို နှိပ်ပါ
- ပယ်ဖို့ စရိုက်ပါ
- Suggestion တွေက context ကို သိပြီး git history နဲ့ conversation state ကနေ ယူပါတယ်
- **VS Code (v2.1.325)**: Claude ပြန်ဖြေပြီးနောက် extension panel က နောက် prompt အကြံပြုချက်တစ်ခုကို prompt box အလွတ်ထဲမှာ မီးခိုးရောင် စာလုံးစောင်းနဲ့ ပြနိုင်ပါတယ်။ Edit လုပ်လို့ရတဲ့ text ပြောင်းဖို့ `Tab` ကို နှိပ်ပြီး ပို့ပါ။ လက်မခံခင် `Enter` နှိပ်ရင် suggestion ကို မပို့ပါဘူး။ Suggestion တစ်ခုစီက plan ရဲ့ usage limit ဒါမှမဟုတ် API ကုန်ကျစရိတ်ထဲ ထည့်တွက်တဲ့ background request တိုတစ်ခုကို သုံးပါတယ်

<a id="disabling-prompt-suggestions"></a>

### Prompt Suggestion တွေကို ပိတ်ခြင်း

```bash
export CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false
```

ဒါမှမဟုတ် settings file ထဲမှာ `promptSuggestionEnabled` ကို `false` လို့ set လုပ်ပါ ဒါမှမဟုတ် `/config` ထဲက **Prompt suggestions** ကို ပိတ်ပါ။ VS Code မှာ `~/.claude/settings.json` ထဲမှာ set လုပ်ပါ: conversation အသစ်တွေက suggestion တွေ ပြတာ ရပ်ပြီး ဖွင့်ထားတဲ့ဟာတွေက **Developer: Reload Window** ကို run ပြီးမှ ရပ်ပါတယ်။ `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` က setting ထက် ဦးစားပေးခံရလို့ `true` လို့ set လုပ်ထားရင် set လုပ်ခဲ့တဲ့နေရာမှာ `false` လို့ ပြောင်းပါ။

---

<a id="git-worktrees"></a>

## Git Worktree တွေ

Git Worktree တွေက Claude Code ကို သီးခြား worktree တစ်ခုထဲမှာ စခွင့်ပေးလို့ stash ဒါမှမဟုတ် switch မလုပ်ဘဲ branch အမျိုးမျိုးပေါ်မှာ အပြိုင်အလုပ်လုပ်နိုင်ပါတယ်။

<a id="starting-in-a-worktree"></a>

### Worktree တစ်ခုထဲမှာ စခြင်း

```bash
# သီးခြား worktree တစ်ခုထဲမှာ Claude Code ကို စပါ
claude --worktree
# ဒါမှမဟုတ်
claude -w
```

<a id="worktree-location"></a>

### Worktree တည်နေရာ

Worktree တွေကို ဒီမှာ ဖန်တီးပါတယ်:
```
<repo>/.claude/worktrees/<name>
```

<a id="sparse-checkout-for-monorepos"></a>

### Monorepo တွေအတွက် Sparse Checkout

Disk အသုံးပြုမှုနဲ့ clone အချိန်ကို လျှော့ချဖို့ monorepo တွေမှာ sparse-checkout လုပ်ရန် `worktree.sparsePaths` setting ကို သုံးပါ:

```json
{
  "worktree": {
    "sparsePaths": [".claude", "packages/my-package", "shared/"]
  }
}
```

Worktree တစ်ခုစီက repository ရဲ့ `.claude/settings.json` နဲ့ `.claude/rules/` ကိုပါ ရအောင် `.claude` ကို ထည့်ပါ။

<a id="base-branch-reference-worktreebaseref"></a>

### Base Branch Reference (`worktree.baseRef`)

**`worktree.baseRef`** (v2.1.133 မှာ ထည့်ခဲ့) — `claude --worktree` က `origin/<default>` ကနေ branch ခွဲမလား local `HEAD` ကနေ ခွဲမလား ထိန်းချုပ်ပါတယ်။

- `"fresh"` (default) — local unpushed commit တွေကို လျစ်လျူရှုပြီး `origin/<default-branch>` ကနေ branch ခွဲပါတယ်။ **ဒါက v2.1.128 မှာ မိတ်ဆက်ခဲ့တဲ့ behavior ကို ပြန်ပြောင်းတာ ဖြစ်လို့** v2.1.128 နောက်ပိုင်း local-HEAD branching ကို မှီခိုခဲ့တဲ့ user တွေက ပြန် opt in လုပ်ရပါမယ်။
- `"head"` — unpushed commit တွေကို ထိန်းထားပြီး local `HEAD` ကနေ branch ခွဲပါတယ်။

`~/.claude/settings.json` ထဲမှာ set လုပ်ပါ:

```json
{ "worktree": { "baseRef": "head" } }
```

<a id="background-session-isolation-worktreebgisolation"></a>

### Background-Session Isolation (`worktree.bgIsolation`)

**`worktree.bgIsolation`** (v2.1.143 မှာ ထည့်ခဲ့) — background session တွေ (ဥပမာ `/bg`၊ `claude --bg` ဒါမှမဟုတ် Agent View ကနေ) က ကိုယ်ပိုင် worktree ရမလား foreground working copy ကို တိုက်ရိုက် edit လုပ်မလား ထိန်းချုပ်ပါတယ်။

- *(default)* — background session တွေက `--worktree` လုပ်သလိုပဲ `<repo>/.claude/worktrees/` အောက်မှာ သီးခြား worktree တစ်ခု ဖန်တီးပါတယ်။
- `"none"` — background session တွေက လက်ရှိ working copy ကို တိုက်ရိုက် edit လုပ်ပါတယ်။ Worktree တွေက လက်တွေ့မကျတဲ့အခါ (ဥပမာ လေးလံတဲ့ native-build artifact တွေ) ဒါမှမဟုတ် background agent က foreground session နဲ့ edit တွေကို ညှိနှိုင်းရမယ့်အခါ သုံးပါ။

```json
{ "worktree": { "bgIsolation": "none" } }
```

Trade-off: `"none"` က worktree isolation ရဲ့ ဘေးကင်းရေးပိုက်ကွန်ကို ဖယ်ရှားပါတယ် — background နဲ့ foreground session တွေကနေ တစ်ပြိုင်နက် edit လုပ်တာက live working copy ထဲမှာ merge conflict တွေ ဖြစ်စေနိုင်ပါတယ်။

<a id="worktree-tools-and-hooks"></a>

### Worktree Tool နဲ့ Hook တွေ

| Item | ဖော်ပြချက် |
|------|-------------|
| `EnterWorktree` | Worktree တစ်ခုထဲ ဝင်တဲ့ tool။ v2.1.157 အရ session အလယ်မှာ Claude စီမံတဲ့ worktree တွေကြား ပြောင်းနိုင်ပါတယ် |
| `ExitWorktree` | လက်ရှိ worktree ကနေ ထွက်ပြီး ရှင်းလင်းတဲ့ tool |
| `WorktreeCreate` | Worktree တစ်ခု ဖန်တီးတဲ့အခါ fire ဖြစ်တဲ့ hook event။ Hook ကို တကယ့် path ကို print ထုတ်စေပါ: Claude Code က repository root အောက်က symlink ကို ဖြတ်သွားတဲ့ path ကို ငြင်းပြီး v2.1.325 ကစပြီး `EnterWorktree` ကလည်း ငြင်းပါတယ် |
| `WorktreeRemove` | Worktree တစ်ခု ဖယ်ရှားတဲ့အခါ fire ဖြစ်တဲ့ hook event |

v2.1.157 အရ Claude စီမံတဲ့ worktree တွေကို agent ပြီးတဲ့အခါ unlock လုပ်ထားခဲ့လို့ `git worktree remove`/`prune` က ရှင်းလင်းနိုင်ပါတယ်။ `-p` နဲ့ non-interactive run တွေအတွက် [worktree docs](https://code.claude.com/docs/en/worktrees#clean-up-worktrees) က Claude က သူတို့ရဲ့ worktree တွေကို မရှင်းလင်းဘူးလို့ ဆိုပြီး Claude Code က ဖန်တီးတုန်းက worktree တစ်ခုစီပေါ် ယူထားတဲ့ lock ကို နောက် session တစ်ခုရဲ့ stale-lock sweep က လွှတ်ပေးတဲ့အထိ ထားခဲ့ပါတယ်။

> **သီးခြား worktree တွေက git command တချို့ကို ငြင်းပါတယ် (v2.1.325)**: Changelog က သီးခြား worktree session ဒါမှမဟုတ် agent ကို `git bisect run`၊ `git maintenance register|start` နဲ့ `scalar` ရဲ့ set-up command တွေကို အခု ငြင်းပြီး ဘာတွေ အလုပ်လုပ်ဆဲလဲ ပြောပြတယ်လို့ ထပ်ဖြည့်ထားပါတယ်။ Worktree docs မှာ ဒါကို မဖော်ပြရသေးပါဘူး။

<a id="auto-cleanup"></a>

### Auto-Cleanup

Interactive worktree session ကနေ ထွက်တဲ့အခါ worktree မှာ ပြောင်းလဲမှု မရှိရင် Claude က worktree နဲ့ သူ့ branch ကို အလိုအလျောက် ဖယ်ရှားပါတယ် (နာမည်ပေးထားတဲ့ session က အရင်မေးပါတယ်)။ ပြောင်းလဲမှု ဒါမှမဟုတ် commit အသစ်တွေ ရှိရင်၊ ဒါမှမဟုတ် commit အသစ်ပါတဲ့ တခြား branch တစ်ခုကို အဲဒီထဲမှာ check out လုပ်ထားရင် (v2.1.304 ကစပြီး) Claude က ထားမလား ဖယ်မလား မေးပါတယ်။ Non-interactive `-p` run တွေက worktree တွေကို ဒီအတိုင်း ထားခဲ့ပါတယ်။

<a id="use-cases-3"></a>

### အသုံးပြုပုံ ဥပမာတွေ

- Main branch ကို မထိဘဲ feature branch ပေါ်မှာ အလုပ်လုပ်ခြင်း
- Working directory ကို မထိခိုက်ဘဲ test တွေကို သီးခြား run ခြင်း
- လွှင့်ပစ်လို့ရတဲ့ environment ထဲမှာ စမ်းသပ်ပြောင်းလဲမှုတွေ လုပ်ကြည့်ခြင်း
- ပိုမြန်တဲ့ startup အတွက် monorepo တွေထဲက သတ်မှတ်ထားတဲ့ package တွေကို sparse-checkout လုပ်ခြင်း

---

<a id="sandboxing"></a>

## Sandboxing

Sandboxing က Claude Code execute လုပ်တဲ့ Bash command တွေအတွက် OS အဆင့် filesystem နဲ့ network isolation ကို ပေးပါတယ်။ ဒါက permission rule တွေကို ဖြည့်စွက်ပေးပြီး နောက်ထပ် လုံခြုံရေး အလွှာတစ်ခု ပေးပါတယ်။

<a id="enabling-sandboxing"></a>

### Sandboxing ကို ဖွင့်ခြင်း

**Slash command** (သူ့ရဲ့ **Mode** tab မှာ auto-allow ဒါမှမဟုတ် regular permissions ကို ရွေးပါ၊ ဒီ project အတွက် ရွေးချယ်မှုကို `.claude/settings.local.json` ထဲ သိမ်းပါတယ်):
```text
/sandbox
```

**Settings file** (project အားလုံး): `~/.claude/settings.json` ထဲမှာ `"sandbox": { "enabled": true }` ကို set လုပ်ပါ။

**Session အလိုက်**၊ settings file မရေးဘဲ:
```bash
claude --settings '{"sandbox": {"enabled": true}}'
```

> `claude --sandbox` / `--no-sandbox` flag မရှိပါဘူး။ v2.1.300 ကစပြီး `claude remote-control` ဆီ ပေးရင် error နဲ့ exit လုပ်ပါတယ်။

> **Sandbox ကို ဖွင့်တာက prompt တွေကို မကျော်တော့ပါဘူး (settings reference အရ v2.1.324 ကစပြီး၊ changelog က v2.1.325 မှာ ဖော်ပြထားပါတယ်)**: `sandbox.autoAllowBashIfSandboxed` ရဲ့ default က အခု `false` ဖြစ်လို့ sandbox လုပ်ထားတဲ့ Bash command တွေက ပုံမှန် permission flow ကို ဖြတ်ပြီး သင့် allow rule တွေနဲ့ permission mode က ဆုံးဖြတ်ပါတယ်။ `/sandbox` **Mode** tab က ဒါကို regular permissions mode လို့ ခေါ်ပါတယ်။ အပေါ်က settings-file နဲ့ session အလိုက် နမူနာတွေက အဲဒီ mode နဲ့ စပါတယ်။ Sandbox လုပ်ထားတဲ့ command တွေကို permission prompt မပါဘဲ run ဖို့ (auto-allow mode) `sandbox` block ထဲမှာ `"autoAllowBashIfSandboxed": true` ကိုလည်း set လုပ်ပါ၊ ဥပမာ `claude --settings '{"sandbox": {"enabled": true, "autoAllowBashIfSandboxed": true}}'`။ Managed settings မှာ အဆင့်အမြင့်ဆုံး managed source ရဲ့ `sandbox` block ထဲ ထည့်ပါ။
>
> Auto-allow မှာ ကန့်သတ်ချက်တွေ ရှိဆဲပါ: sandbox ထဲမှာ run လို့ မရတဲ့ command တွေက ပုံမှန် permission flow ကို ဖြတ်ပါတယ်။ `deny` rule တွေနဲ့ `Bash(git push *)` လို content-scoped `ask` rule တွေက သက်ရောက်ဆဲဖြစ်ပေမဲ့ `Bash` ask rule ချည်းသက်သက်ကိုတော့ plan mode ကလွဲပြီး sandbox လုပ်ထားတဲ့ command တွေအတွက် ကျော်ပါတယ်။ Critical path ကို ပစ်မှတ်ထားတဲ့ `rm` ဒါမှမဟုတ် `rmdir` က ပုံမှန် permission flow ကို ဖြတ်ပါတယ်။ Monitor tool command တွေကို အလိုအလျောက် approve မလုပ်ပါဘူး။ `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` က auto-allow ကို ပိတ်ပါတယ်။ `FOO=bar npm test`၊ `make CC=clang` ဒါမှမဟုတ် `eval "ls"` လို sandbox လုပ်ထားတဲ့ command တချို့ကလည်း သင့် allow rule တွေနဲ့ permission mode က ဆုံးဖြတ်တဲ့ ပုံမှန် permission flow ကို ဖြတ်ပါတယ်။ Plan mode မှာ auto-allow က approval တွေကို မချဲ့ပါဘူး။ [Auto-allow mode](https://code.claude.com/docs/en/sandboxing#auto-allow-mode) မှာ စာရင်းအပြည့်အစုံ ရှိပါတယ်။

<a id="configuration-settings"></a>

### Configuration Setting တွေ

| Setting | ဖော်ပြချက် |
|---------|-------------|
| `sandbox.enabled` | Sandboxing ကို ဖွင့် ဒါမှမဟုတ် ပိတ်ပါတယ် |
| `sandbox.failIfUnavailable` | Sandboxing ကို ဖွင့်လို့ မရရင် fail ဖြစ်ပါတယ်။ Web ပေါ်က Claude Code၊ cloud scheduled task တွေနဲ့ Cowork cloud session တွေကတော့ ဒါရှိရင်တောင် စပါတယ် (v2.1.325): host လုပ်ထားတဲ့ container မှာ command sandbox မရှိလို့ပါ။ Changelog က ဒါကို ထပ်ဖြည့်ထားပြီး settings reference မှာ မဖော်ပြရသေးပါဘူး |
| `sandbox.autoAllowBashIfSandboxed` | Sandbox လုပ်ထားတဲ့ Bash command တွေကို permission prompt မပါဘဲ run ပါတယ် (auto-allow mode)။ Settings reference အရ v2.1.324 ကစပြီး default `false` (changelog က v2.1.325 မှာ ဖော်ပြထားပါတယ်) ဖြစ်လို့ sandbox လုပ်ထားတဲ့ command တွေက သင့် allow rule တွေနဲ့ permission mode ကို ဖြတ်ပါတယ်။ `true` နဲ့ ဘာတွေ မေးဆဲလဲ အပေါ်က မှတ်ချက်မှာ ကြည့်ပါ |
| `sandbox.filesystem.allowWrite` | Write access ခွင့်ပြုထားတဲ့ path တွေ |
| `sandbox.filesystem.allowRead` | Read access ခွင့်ပြုထားတဲ့ path တွေ |
| `sandbox.filesystem.denyRead` | Read access ငြင်းထားတဲ့ path တွေ |
| `sandbox.network.allowedDomains` | Bash က launch လုပ်တဲ့ process တွေ ရောက်ခွင့်ရှိတဲ့ domain တွေ (`*.` wildcard ကို support လုပ်ပါတယ်) |
| `sandbox.network.deniedDomains` | `allowedDomains` wildcard က ခွင့်ပြုမယ့်အခါမှာတောင် block လုပ်မယ့် domain တွေ (v2.1.113+) |
| `sandbox.network.strictAllowlist` | (v2.1.219) Sandbox လုပ်ထားတဲ့ command တွေအတွက် allowlist မှာ မပါတဲ့ host တွေကို prompt မမေးဘဲ ငြင်းပါတယ် |
| `sandbox.enableWeakerNetworkIsolation` | macOS မှာ ပိုအားနည်းတဲ့ network isolation ကို ဖွင့်ပါတယ် |
| `sandbox.bwrapPath` | (v2.1.133+၊ Linux/WSL) `bubblewrap` binary ရဲ့ path။ Default: `$PATH` lookup။ |
| `sandbox.socatPath` | (v2.1.133+၊ Linux/WSL) `socat` binary ရဲ့ path။ Default: `$PATH` lookup။ |
| `sandbox.credentials` | (v2.1.187+) Sandbox လုပ်ထားတဲ့ command တွေကို credential file နဲ့ secret environment variable တွေ ဖတ်တာကနေ block လုပ်ပါတယ်။ |
| `sandbox.allowAppleEvents` | (v2.1.181+၊ macOS) Sandbox လုပ်ထားတဲ့ command တွေကို Apple Event ပို့ခွင့်ပေးဖို့ opt in လုပ်ပါတယ်။ |
| `sandbox.filesystem.disabled` | (v2.1.216+) Network isolation ကို ဆက်ကျင့်သုံးထားရင်း filesystem isolation ကို လုံးဝ ကျော်ပါတယ် — file sandboxing က tooling ကို ပျက်စေပေမဲ့ network egress control ကို ဆက်ဖွင့်ထားရမယ့်အခါ အသုံးဝင်ပါတယ်။ User settings၊ managed settings ဒါမှမဟုတ် `--settings` ကနေပဲ လိုက်နာပါတယ်။ Project settings က set လုပ်လို့ မရပါဘူး။ |
| `sandbox.excludedCommands` | `"docker compose *"` လို `Bash(...)` rule syntax နဲ့ command pattern တွေ ဖြစ်ပြီး sandbox အပြင်ဘက်မှာ run ကာ ပုံမှန် permission flow ကို ဖြတ်ပါတယ် — ဒါပေမဲ့ သင့် entry တွေက Bash call ထဲက command တိုင်းကို cover လုပ်မှပဲ ဖြစ်ပါတယ် (`docker compose *` entry တစ်ခုတည်းက `npm ci && docker compose build` ကို sandbox လုပ်ထားဆဲပါ)၊ ပြီးတော့ `sudo`၊ `cd`၊ redirection ဒါမှမဟုတ် heredoc လို ပုံစံတချို့က အဲဒီအခါမှာတောင် sandbox ထဲမှာ ရှိနေဆဲပါ (v2.1.314 က setting ရဲ့ ဖော်ပြချက်ကို ပြင်ခဲ့ပါတယ်)။ v2.1.309 ကစပြီး sandbox ဖွင့်ထားပေမဲ့ run လို့ မရတုန်း sandbox ရဲ့ write-list path တွေကို မရေးခင် မေးပါတယ် |
| `sandbox.allowNestedUserNamespaces` | (v2.1.305+၊ Linux/WSL2) Sandbox လုပ်ထားတဲ့ command တွေကို user namespace တွေ (Chromium/Electron sandbox၊ nested bubblewrap၊ `unshare`) ဖန်တီးခွင့်ပေးပါတယ်။ ဒါက လုံခြုံရေး နယ်နိမိတ်တစ်ခုကို ပိတ်တာဖြစ်ပြီး user ဒါမှမဟုတ် managed settings ဒါမှမဟုတ် `--settings` ကနေပဲ လိုက်နာပါတယ်။ Rootless Podman အတွက် `excludedCommands` ကို သုံးပါ |

**Linux/WSL binary path တွေ** (v2.1.133+) — Claude Code ကို standard မဟုတ်တဲ့ install တည်နေရာတွေဆီ ညွှန်ပါ:

```json
{
  "sandbox": {
    "bwrapPath": "/opt/bubblewrap/bin/bwrap",
    "socatPath": "/opt/socat/bin/socat"
  }
}
```

ကျယ်ပြန့်တဲ့ wildcard ကို `deniedDomains` က override လုပ်တဲ့ နမူနာ (v2.1.113+):

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["*.example.com"],
      "deniedDomains": ["evil.example.com"]
    }
  }
}
```

Wildcard က `example.com` ပေါ်က အရာအားလုံးကို ဖြတ်ခွင့်ပေးပေမဲ့ `deniedDomains` က နာမည်တပ်ထားတဲ့ host ကို block လုပ်ဆဲပါ။

> **မှတ်ချက်** (v2.1.243): Sandbox လုပ်ထားတဲ့ Bash tool ရဲ့ permission prompt က **ခွင့်ပြုထားတဲ့ network host တွေကို မပြတော့ပါဘူး**။ Claude က request ကို ကြိုးစားလိုက်ရုံပဲ ဖြစ်ပြီး host အသစ်တစ်ခုစီ ပေါ်လာတိုင်း သင် approve လုပ်ပါတယ် — ဒါကြောင့် prompt က allowlist ကို ကြိုတင်ပြမယ်လို့ မမျှော်လင့်ပါနဲ့။ အဲဒီ release မှာပဲ block ခံရတဲ့ command က `0` နဲ့ exit ဖြစ်သွားတဲ့အခါ network-violation အသေးစိတ်တွေကို ပစ်ချတာကို ရပ်ခဲ့လို့ တိတ်ဆိတ်ပုံရတဲ့ success ကလည်း ဘာ block ခံရလဲ report လုပ်ဆဲပါ။

<a id="credential-masking-v21221-v21224"></a>

### Credential Masking (v2.1.221၊ v2.1.224)

> **Changelog ကနေ ယူထားတာ**: ဒီ `sandbox.credentials` option တွေက v2.1.221 နဲ့
> v2.1.224 changelog entry တွေကနေ လာတာဖြစ်ပြီး settings reference မှာ အသေးစိတ် မဖော်ပြရသေးပါဘူး။

v2.1.221 မတိုင်ခင်က `sandbox.credentials` က credential file တစ်ခုကို `deny` ပဲ လုပ်နိုင်ခဲ့ပါတယ် — credential လိုတဲ့ sandbox လုပ်ထားတဲ့
command က fail ဖြစ်ရုံပါပဲ။ `mode: "mask"` က secret ကို မထုတ်ပြဘဲ command ကို ဆက်အလုပ်လုပ်စေပါတယ်:
sandbox လုပ်ထားတဲ့ process က file ရဲ့ **sentinel** copy ကို ဖတ်ပြီး
network ဆီ ထွက်သွားတဲ့လမ်းမှာ sandbox proxy က တကယ့် value ကို အစားထိုးပါတယ်။

```json
{
  "sandbox": {
    "network": { "tlsTerminate": true },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "mask" }
      ]
    }
  }
}
```

| Capability | စတင်ချိန် | ဘာလုပ်လဲ |
|---|---|---|
| Credential **file** တွေအတွက် `mode: "mask"` | v2.1.221 | Sandbox လုပ်ထားတဲ့ command တွေက sentinel ကို ဖတ်ပြီး egress မှာ proxy က တကယ့် value နဲ့ လဲပါတယ်။ **Linux နဲ့ WSL မှာပဲ** — macOS မှာ file masking က `deny` ကို ပြန်ကျပါတယ်။ |
| `extract` / `onExtractNoMatch` | v2.1.224 | Variable တစ်ခုလုံးအစား structured environment value ထဲက field တစ်ခုကို mask လုပ်ပြီး pattern မကိုက်ရင် ဘာဖြစ်မလဲ ဆုံးဖြတ်ပါတယ်။ |
| `maskClaims` နဲ့ `decode: "jwt"` | v2.1.224 | JWT တစ်ခုကို decode လုပ်ပြီး နာမည်ပေးထားတဲ့ claim တွေကိုပဲ mask လုပ်ကာ ကျန်တာကို ဖတ်လို့ရအောင် ထားပါတယ်။ |
| `awsPairs` / `sigv4` | v2.1.224 | တကယ့် access key ကို အစားထိုးပြီးနောက် proxy မှာ AWS SigV4 request တွေကို ပြန် sign လုပ်ပါတယ်။ |

**လွတ်သွားလွယ်တဲ့ ကန့်သတ်ချက် နှစ်ခု:**

- Masking အားလုံးက `network.tlsTerminate` လိုပါတယ် — value ကို အစားထိုးဖို့ proxy က request
  အတွင်းကို မြင်ရပါမယ်။
- ဒီ option တွေကို user settings၊ managed settings ဒါမှမဟုတ် `--settings` ကနေ **ပဲ** လိုက်နာပါတယ်။
  Project settings က masking ကို ဖွင့်လို့ ဒါမှမဟုတ် ဘာကို mask လုပ်မလဲ ပြောင်းလို့ မရပါဘူး။

<a id="example-configuration"></a>

### Configuration နမူနာ

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "filesystem": {
      "allowWrite": ["/Users/me/project"],
      "allowRead": ["/Users/me/project", "/usr/local/lib"],
      "denyRead": ["/Users/me/.ssh", "/Users/me/.aws"]
    }
  }
}
```

<a id="how-it-works-3"></a>

### အလုပ်လုပ်ပုံ

- Bash command တွေက filesystem access ကန့်သတ်ထားတဲ့ sandbox environment ထဲမှာ run ပါတယ်
- မရည်ရွယ်ဘဲ ပြင်ပနဲ့ ချိတ်ဆက်တာကို ကာကွယ်ဖို့ network access ကို သီးခြားထားနိုင်ပါတယ်
- အလွှာလိုက် ကာကွယ်မှု (defense in depth) အတွက် permission rule တွေနဲ့ တွဲပြီး အလုပ်လုပ်ပါတယ်
- `.claude` settings၊ skill၊ agent၊ command နဲ့ hook တွေကို sandbox ကနေ ရေးတာကို launch folder မှာလိုပဲ ထပ်ထည့်ထားတဲ့ directory တွေမှာလည်း ငြင်းပါတယ် (v2.1.325၊ changelog က ဒါကို ထပ်ဖြည့်ထားပြီး sandboxing docs ရဲ့ protected-paths list မှာ ထပ်ထည့်ထားတဲ့ directory တွေကို မဖော်ပြရသေးပါဘူး)
- macOS မှာ Seatbelt က sandbox proxy ဆီ ချိတ်ဆက်မှုကလွဲပြီး network connection အားလုံးကို block လုပ်ပါတယ်။ `sandbox.enableWeakerNetworkIsolation` က အဲဒီ isolation ကို **အားနည်းစေပြီး** MITM `httpProxyPort` proxy နောက်ကွယ်က Go CLI လို tool တွေအတွက်ပဲ ဖြစ်ပါတယ်

<a id="use-cases-4"></a>

### အသုံးပြုပုံ ဥပမာတွေ

- မယုံကြည်ရတဲ့ ဒါမှမဟုတ် generate လုပ်ထားတဲ့ code ကို ဘေးကင်းကင်း run ခြင်း
- Project အပြင်ဘက်က file တွေကို မတော်တဆ ပြင်ဆင်မိတာကို ကာကွယ်ခြင်း
- Automated task တွေအတွင်း network access ကို ကန့်သတ်ခြင်း

---

<a id="managed-settings-enterprise"></a>

## Managed Settings (Enterprise)

Managed Settings က enterprise administrator တွေကို platform-native management tool တွေနဲ့ organization တစ်ခုလုံးမှာ Claude Code configuration ကို deploy လုပ်ခွင့်ပေးပါတယ်။

<a id="deployment-methods"></a>

### Deployment နည်းလမ်းတွေ

| Platform | နည်းလမ်း | စတင်ချိန် |
|----------|--------|-------|
| macOS | Managed plist file တွေ (MDM) | v2.1.51+ |
| Windows | Windows Registry | v2.1.51+ |
| Cross-platform | Managed configuration file တွေ | v2.1.51+ |
| Cross-platform | Managed drop-in တွေ (`managed-settings.d/` directory) | v2.1.83+ |

<a id="managed-drop-ins"></a>

### Managed Drop-in တွေ

v2.1.83 ကစပြီး administrator တွေက managed settings file အများအပြားကို `managed-settings.d/` directory ထဲ deploy လုပ်နိုင်ပါတယ်။ File တွေကို အက္ခရာစဉ်အတိုင်း merge လုပ်လို့ team တွေကြား module ခွဲထားတဲ့ configuration ကို ဖြစ်နိုင်စေပါတယ်။ Directory က system directory (macOS မှာ `/Library/Application Support/ClaudeCode/`၊ Linux မှာ `/etc/claude-code/`၊ Windows မှာ `C:\Program Files\ClaudeCode\`) ထဲက `managed-settings.json` ဘေးမှာ ရှိပါတယ်:

```
/etc/claude-code/managed-settings.d/
  00-org-defaults.json
  10-team-policies.json
  20-project-overrides.json
```

<a id="available-managed-settings"></a>

### ရနိုင်တဲ့ Managed Settings တွေ

| Setting | ဖော်ပြချက် |
|---------|-------------|
| `permissions.disableBypassPermissionsMode` | User တွေ bypass permissions ကို မဖွင့်နိုင်အောင် `"disable"` လို့ set လုပ်ပါ |
| `availableModels` | User တွေ ဘယ် model တွေ ရွေးနိုင်လဲ ကန့်သတ်ပါတယ် |
| `enforceAvailableModels` | (v2.1.175) `true` ဖြစ်ရင် `availableModels` allowlist က **Default** model ကို*လည်း* ကန့်သတ်ပါတယ် — configure လုပ်ထားတဲ့ default က list ထဲမှာ မပါရင် Claude Code က ပထမဆုံး ခွင့်ပြုထားတဲ့ model ကို ပြန်ကျပါတယ်။ User နဲ့ project settings က managed `availableModels` list ကို မချဲ့နိုင်တော့ပါဘူး။ |
| `allowedChannelPlugins` | ဘယ် channel plugin တွေကို ခွင့်ပြုမလဲ ထိန်းချုပ်ပါတယ် |
| `autoMode.environment` | Auto mode အတွက် ယုံကြည်ရတဲ့ infrastructure ကို configure လုပ်ပါတယ် |
| `workflowSizeGuideline` | (v2.1.219) အကြံပြုချက်သဘော [dynamic workflow size guideline](#dynamic-workflows) ကို သတ်မှတ်ပါတယ်။ Managed settings တင်မကဘဲ ဘယ် settings file ကမဆို ဖတ်နိုင်ပါတယ်။ တစ်ခုက set လုပ်ထားတုန်း `/config` ကနေ **Dynamic workflow size** row ကို ဖျောက်ထားပါတယ် |
| `wslInheritsWindowsSettings` | Windows/WSL မှာပဲ (v2.1.118+): `true` ဖြစ်ရင် WSL ထဲမှာ run နေတဲ့ Claude Code က Windows host ကနေ managed settings တွေကို အမွေဆက်ခံလို့ Registry/MDM နဲ့ deploy လုပ်ထားတဲ့ enterprise policy တွေက Windows နဲ့ WSL shell တွေမှာ တပြေးညီ သက်ရောက်ပါတယ် |
| `parentSettingsBehavior` | (v2.1.133+၊ admin-tier) SDK ရဲ့ `managedSettings` က parent-process settings နဲ့ ဘယ်လို merge လုပ်လဲ ထိန်းချုပ်ပါတယ်။ `"first-wins"` က ရှိပြီးသား precedence ကို ထိန်းထားပါတယ် (conflict ဖြစ်ရင် အရင် setting က နိုင်ပါတယ်)၊ `"merge"` က value တွေကို deep-merge လုပ်ပါတယ်။ |
| Custom policy တွေ | Organization အလိုက် permission နဲ့ tool policy တွေ |

<a id="example-macos-plist"></a>

### နမူနာ: macOS Plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>permissions</key>
  <dict>
    <key>disableBypassPermissionsMode</key>
    <string>disable</string>
  </dict>
  <key>availableModels</key>
  <array>
    <string>claude-sonnet-4-6</string>
    <string>claude-haiku-4-5</string>
  </array>
</dict>
</plist>
```

---

<a id="configuration-and-settings"></a>

## Configuration နဲ့ Settings

<a id="configuration-file-locations"></a>

### Configuration File တည်နေရာတွေ

1. **User settings**: `~/.claude/settings.json`
2. **Project settings**: `.claude/settings.json` (check in လုပ်ထား)
3. **Local project settings**: `.claude/settings.local.json` (check in မလုပ်ထား)
4. **Managed settings**: system directory ထဲက `managed-settings.json` ([Managed Settings](#managed-settings-enterprise) ကို ကြည့်ပါ)

<a id="complete-configuration-example"></a>

### Configuration နမူနာ အပြည့်အစုံ

**အဓိက advanced feature configuration** (`.claude/settings.json`):

```json
{
  "permissions": {
    "defaultMode": "manual"
  },
  "hooks": {
    "PreToolUse": [
      { "matcher": "Edit", "hooks": [{ "type": "command", "command": "~/.claude/hooks/eslint-fix.sh" }] }
    ],
    "PostToolUse": [
      { "matcher": "Write", "hooks": [{ "type": "command", "command": "~/.claude/hooks/security-scan.sh" }] }
    ]
  }
}
```

Hook script တွေက tool input ကို stdin ကနေ JSON အဖြစ် လက်ခံရရှိပါတယ် (ဥပမာ `tool_input.file_path`)။ `${file_path}` substitution မရှိပါဘူး။ MCP server တွေက settings key မဟုတ်ပါဘူး — project root မှာ `.mcp.json` ထဲ သတ်မှတ်ပါ:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}" }
    }
  }
}
```

**ချဲ့ထွင်ထားတဲ့ configuration နမူနာ:**

```json
{
  "permissions": {
    "defaultMode": "manual",
    "allow": ["Bash(git log:*)", "Read"],
    "deny": ["Bash(rm -rf:*)"]
  },

  "hooks": {
    "PreToolUse": [{ "matcher": "Edit", "hooks": [{ "type": "command", "command": "~/.claude/hooks/eslint-fix.sh" }] }],
    "PostToolUse": [{ "matcher": "Write", "hooks": [{ "type": "command", "command": "~/.claude/hooks/security-scan.sh" }] }],
    "Stop": [{ "hooks": [{ "type": "command", "command": "~/.claude/hooks/notify.sh" }] }]
  }
}
```

ဒီ setup အတွက် GitHub MCP server ကို အပေါ်မှာ ပြထားသလို `.mcp.json` ထဲ ထည့်ပါ။

<a id="additional-per-user-settings"></a>

### User အလိုက် ထပ်ဆောင်း Settings တွေ

ဒီ key တွေကို `~/.claude/settings.json` (ဒါမှမဟုတ် project `.claude/settings.json`) ထဲ ထည့်ပြီး user တစ်ဦးချင်းအတွက် interactive behavior ကို ထိန်းချုပ်ပါတယ်:

| Setting | ဖော်ပြချက် |
|---------|-------------|
| `askUserQuestionTimeout` | မဖြေရသေးတဲ့ `AskUserQuestion` dialog ကို idle interval တစ်ခုပြီးရင် အလိုအလျောက် ဆက်လုပ်ပါတယ်။ **v2.1.200** အရ dialog တွေက default အနေနဲ့ အလိုအလျောက် မဆက်တော့ပါဘူး — အချိန်သတ်မှတ်ထားတဲ့ auto-continue ကို ပြန် opt in လုပ်ဖို့ ဒါကို set လုပ်ပါ။ |
| `enableArtifact` | User အလိုက် Artifact tool ကို ဖွင့်/ပိတ် (v2.1.196)။ |
| `crossSessionInbound` | (v2.1.224) ဝင်လာတဲ့ [cross-session message](#cross-session-messaging) တွေကို ဘယ်လို ကိုင်တွယ်မလဲ — `"accept"`၊ `"hold"` ဒါမှမဟုတ် `"refuse"`။ Project နဲ့ local value တွေက `accept < hold < refuse` လှေကားထစ်ပေါ်မှာ *ပိုတင်းကျပ်* မှပဲ သက်ရောက်ပါတယ်။ v2.1.232 ကစပြီး `/config` မှာ "Messages from your other sessions" အဖြစ် ပေါ်ပါတယ်။ |
| `dialogExpiry` | (v2.1.224) မဖြေရသေးတဲ့ dialog ဘယ်လောက်ကြာကြာ ဖွင့်ထားမလဲ။ Default `"5m"`၊ `"60s"`၊ `"5m"`၊ `"10m"` ဒါမှမဟုတ် `"never"` ကို လက်ခံပါတယ်။ `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS` က override လုပ်ပါတယ်။ v2.1.232 ကစပြီး `/config` မှာ "Dialog expiry" အဖြစ် ပေါ်ပါတယ်။ |
| `modelPicker` | (v2.1.243) `/model` picker က ဘယ် model တွေကို ကိုယ်ပိုင်အစဉ်နဲ့ ကိုယ်ပိုင် label တွေနဲ့ ပြမလဲ ရွေးပါတယ်။ Settings layer တွေကြား **merge မလုပ်ဘဲ အစားထိုးတဲ့** setting အနည်းငယ်ထဲက တစ်ခု ဖြစ်ပါတယ် — အနီးဆုံး scope ရဲ့ value က လုံးဝ နိုင်ပါတယ်။ |
| `promptCacheTtl` | (v2.1.243) Main conversation အတွက် prompt cache သက်တမ်းကို ရွေးပါတယ်။ |
| `subagentPromptCacheTtl` | (v2.1.243) Subagent တွေနဲ့ main conversation အပြင်ဘက်က တခြား request တွေအတွက် အဲဒီ ရွေးချယ်မှုပဲ ဖြစ်ပါတယ်။ |
| `modelPricing` | (v2.1.243) **Managed setting။** `/cost`၊ status line နဲ့ telemetry က list price အစား organization ရဲ့ စာချုပ်နှုန်းထားတွေကို report လုပ်အောင် ပေးပါတယ်။ |
| `keybindingFlavor` | **v2.1.261 ကစပြီး deprecated ဖြစ်ပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။** Prompt ရဲ့ word-editing key တွေက Bash လိုပဲ readline convention တွေကို အမြဲလိုက်နာပါတယ်: `Ctrl+W` က whitespace အထိ နောက်ပြန်ဖျက်ပြီး `Alt+F` နဲ့ `Alt+D` က စကားလုံးအဆုံးမှာ ရပ်ကာ punctuation က စကားလုံးတွေကို ခွဲပါတယ်။ Claude Code က key ကို လက်ခံဆဲဖြစ်လို့ set လုပ်ထားတဲ့ settings file က valid ဖြစ်နေဆဲပါ။ (v2.1.238–v2.1.260 မှာ `"classic"` နဲ့ `"readline"` ကြား ရွေးခဲ့ပါတယ်။) |
| `spellcheck` | (v2.1.235) `PATH` ပေါ်မှာရှိတဲ့ `aspell`၊ `hunspell` ဒါမှမဟုတ် `ispell` ထဲက တစ်ခုကို အဲဒီအစဉ်အတိုင်း စမ်းပြီး prompt input ထဲက စာလုံးပေါင်းမှားတဲ့ စကားလုံးတွေကို မျဉ်းသားပါတယ်။ Object-valued — `{"enabled": true, "language": "en_GB"}` — ဖြစ်ပြီး default ပိတ်ထားပါတယ်။ **User settings၊ `--settings` flag နဲ့ managed settings ကနေပဲ ဖတ်ပါတယ်**: project `.claude/settings.json` ဒါမှမဟုတ် `.claude/settings.local.json` ထဲက `spellcheck` block ကို လျစ်လျူရှုပါတယ်။ |
| `bashOutputMaxChars` | (v2.1.261) **အောင်မြင်တဲ့** Bash ဒါမှမဟုတ် PowerShell command ရဲ့ output ကို Claude က inline အနေနဲ့ character ဘယ်နှလုံး လက်ခံမလဲ၊ 128K အထိ။ Limit ကျော်ရင် Claude Code က output ကို file ထဲ သိမ်းပြီး Claude က preview တိုနဲ့ path ကို ရပါတယ်။ ဒါကို set လုပ်ရင် Claude Code က `BASH_MAX_OUTPUT_LENGTH` ကို လျစ်လျူရှုပါတယ်။ |
| `taskOutputMaxChars` | (v2.1.261) **v2.1.278 မှာ အစားထိုးခံရပြီး အကျိုးသက်ရောက်မှု မရှိပါဘူး။** အရင်က `TaskOutput` tool နဲ့ ဖတ်တဲ့အခါ **background task** ရဲ့ output ကို Claude က inline အနေနဲ့ character ဘယ်နှလုံး လက်ခံမလဲ ကန့်သတ်ခဲ့ပါတယ်။ v2.1.278 က `TaskOutput` tool ကို ဖယ်ရှားခဲ့ပါတယ် — Claude က အခု background task ရဲ့ output file ကို `Read` နဲ့ ဖတ်ပါတယ် — ဒါကြောင့် ဒီ key နဲ့ `TASK_MAX_OUTPUT_LENGTH` နှစ်ခုလုံး အလုပ်မလုပ်တော့ပါဘူး။ Claude Code က key ကို လက်ခံဆဲဖြစ်လို့ set လုပ်ထားတဲ့ settings file က valid ဖြစ်နေဆဲပါ။ |
| `maxEffortLevel` | (v2.1.267) Bedrock၊ Vertex နဲ့ Foundry အပါအဝင် provider တိုင်းမှာ Claude Code သုံးနိုင်တဲ့ effort level ကို ကန့်သတ်ပါတယ်။ Top-level ဒါမှမဟုတ် `modelSettings` အောက်မှာ model အလိုက် set လုပ်ပါ။ User တွေက ပိုနိမ့်တဲ့ level ကို ရွေးနိုင်ဆဲပါ။ |
| `bashEditDiffEnabled` | (v2.1.269) Bash tool ရလဒ်တွေမှာ command က ပြောင်းခဲ့တဲ့ file တွေရဲ့ diff ပါပါတယ်။ |
| `syncClaudeAiSkills` / `syncClaudeAiPlugins` | (v2.1.275) claude.ai account မှာ ဖွင့်ထားတဲ့ skill ဒါမှမဟုတ် plugin တွေကို terminal session တွေထဲ sync မလုပ်ချင်ရင် တစ်ခုခုကို `false` လို့ set လုပ်ပါ။ |

<a id="fallback-models-fallbackmodel"></a>

### Fallback Model တွေ (`fallbackModel`)

`fallbackModel` setting က primary model overload ဖြစ်တဲ့အခါ ဒါမှမဟုတ် မရနိုင်တဲ့အခါ အစဉ်လိုက် စမ်းမယ့် fallback model **သုံးခုအထိ** configure လုပ်ခွင့်ပေးပါတယ်။

```json
{
  "fallbackModel": ["claude-opus-4-8", "claude-sonnet-4-6", "claude-haiku-4-5"]
}
```

**v2.1.166** အရ `--fallback-model` flag က interactive session တွေမှာလည်း သက်ရောက်ပါတယ် (headless တင် မဟုတ်ပါ)။ Fallback ဖြစ်တဲ့အခါ Claude Code က မမျှော်လင့်ထားတဲ့ non-retryable error ကို တစ်ကြိမ် ပြန်ကြိုးစားပါတယ်။ Auth၊ rate-limit၊ request-size နဲ့ transport error တွေကတော့ ချက်ချင်း fail ဖြစ်ဆဲပါ။

<a id="environment-variables"></a>

### Environment Variable တွေ

Environment variable တွေနဲ့ config ကို override လုပ်ပါ:

```bash
# Model ရွေးချယ်ခြင်း
export ANTHROPIC_MODEL=claude-opus-4-8
export ANTHROPIC_DEFAULT_MODEL=claude-opus-4-8   # (v2.1.236) Session အသစ်တွေ စတင်မယ့် model။ ANTHROPIC_MODEL နဲ့ မတူဘဲ /model ရွေးချယ်မှုက override လုပ်ဆဲဖြစ်ပြီး အဲဒီ ရွေးချယ်မှုက restart တွေကို ဖြတ်ပြီး ဆက်ရှိနေပါတယ်
export ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-8
export ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-6
export ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5

# API configuration
export ANTHROPIC_API_KEY=sk-ant-...

# Thinking configuration
export MAX_THINKING_TOKENS=16000
export CLAUDE_CODE_EFFORT_LEVEL=high   # low၊ medium၊ high၊ xhigh (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8/4.7) ဒါမှမဟုတ် max — Opus 5 နဲ့ Opus 4.8 မှာ default က high (Fable model တွေ၊ Opus 5.5၊ Sonnet 5.5၊ Haiku 5.5၊ Opus 5၊ Sonnet 5၊ Opus 4.8၊ Opus 4.7၊ Opus 4.6၊ Sonnet 4.6 မှာ support လုပ်ပါတယ်)

# Feature toggle တွေ
export CLAUDE_CODE_DISABLE_AUTO_MEMORY=1    # Auto memory ကို ပိတ်ပါ (auto memory file တွေကို မဖန်တီး၊ load မလုပ်ပါ)
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=true
export CLAUDE_CODE_DISABLE_CRON=1
export CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=true
export CLAUDE_CODE_DISABLE_TERMINAL_TITLE=true
export CLAUDE_CODE_DISABLE_1M_CONTEXT=true
export CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=true
export CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false
export CLAUDE_CODE_ENABLE_TASKS=0          # Task tool တွေက default ဖြစ်ပါတယ်၊ 0 က legacy TodoWrite tool ကို ပြန်သုံးပါတယ်
export CLAUDE_CODE_SIMPLE=true              # --bare flag က set လုပ်ပါတယ်

# MCP configuration
export MAX_MCP_OUTPUT_TOKENS=50000
export ENABLE_TOOL_SEARCH=true

# Prompt caching
export ENABLE_PROMPT_CACHING_1H=1      # Request အားလုံးအတွက် 1 နာရီ cache TTL တောင်းပါ (default: subscription ပေါ်က main conversation အတွက် 1h၊ API key / cloud provider တွေမှာ 5 မိနစ်)

# Task management
export CLAUDE_CODE_TASK_LIST_ID=my-project-tasks

# Agent team တွေ (experimental)
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# Subagent နဲ့ plugin configuration
export CLAUDE_CODE_SUBAGENT_MODEL=sonnet
export CLAUDE_CODE_PLUGIN_SEED_DIR=./my-plugins
export CLAUDE_CODE_NEW_INIT=1

# Subprocess နဲ့ streaming
export CLAUDE_CODE_SUBPROCESS_ENV_SCRUB="SECRET_KEY,DB_PASSWORD"
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80
export CLAUDE_STREAM_IDLE_TIMEOUT_MS=30000
export ANTHROPIC_CUSTOM_MODEL_OPTION=my-custom-model
export SLASH_COMMAND_TOOL_CHAR_BUDGET=50000

# Output နဲ့ package manager (v2.1.129+)
export CLAUDE_CODE_FORCE_SYNC_OUTPUT=1                      # Auto-detect က လွတ်သွားတဲ့ terminal တွေ (Emacs eat စတာတွေ) အတွက် synchronous output ကို အတင်းသုံးပါ
export CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1            # Homebrew/WinGet install တွေအတွက် background upgrade ကို ဖွင့်ပါ
export CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1         # ANTHROPIC_BASE_URL set လုပ်ထားရင် /v1/models gateway discovery ကို opt in လုပ်ပါ

# Windows PowerShell tool (v2.1.143+) — Windows ပေါ်က Bedrock/Vertex/Foundry အတွက် default ဖွင့်ထား
export CLAUDE_CODE_USE_POWERSHELL_TOOL=0                    # PowerShell tool ကို လုံးဝ ပိတ်ပါ
export CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1    # `-ExecutionPolicy Bypass` အစား system ExecutionPolicy ကို လိုက်နာပါ

# Workload identity federation (v2.1.141+)
export ANTHROPIC_WORKSPACE_ID=ws_abc123                     # Rule က workspace အများအပြားကို cover လုပ်ရင် federated token ကို သတ်မှတ်ထားတဲ့ workspace တစ်ခုအတွက် scope လုပ်ပါ

# Stop hook ဘေးကင်းရေး ကန့်သတ်ချက် (v2.1.143+)
export CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=8                    # Session က warning နဲ့ မပြီးခင် ဆက်တိုက် Stop-hook block အများဆုံး အရေအတွက်။ ကန့်သတ်ချက် ပိတ်ဖို့ 0 ကို set လုပ်ပါ။

# Session တစ်ခုလုံးအတွက် spawn ကန့်သတ်ချက်တွေ (v2.1.212)
export CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION=200         # ထိန်းမရတဲ့ search loop တွေကို ရပ်ဖို့ session တစ်ခုမှာ WebSearch tool call ကန့်သတ်ချက်။ Default 200။
export CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR=100       # (v2.1.290) အဲဒီ budget ရဲ့ refill နှုန်း၊ call/နာရီ။ Default က interactive မှာ 100၊ -p နဲ့ 0 (refill မရှိ)။

# Accessibility (v2.1.208)
export CLAUDE_AX_SCREEN_READER=1                            # Plain-text screen reader rendering mode ကို ဖွင့်ပါ။ --ax-screen-reader ဒါမှမဟုတ် user/managed settings ထဲက "axScreenReader": true နဲ့ အကျိုးသက်ရောက်မှု တူပါတယ် (v2.1.305 ကစပြီး project/local settings မှာ လျစ်လျူရှုပါတယ်)။

# Variable အသစ်တွေ (v2.1.221–v2.1.234) — changelog ကနေ ယူထားတာ၊ CLI reference မှာ env-var section မရှိပါ
export CLAUDE_CODE_ENABLE_TODO_TOOLS=1                      # (v2.1.233) Claude 3.x model တွေ၊ Opus 4 ကနေ 4.7၊ Sonnet 4 ကနေ 4.6 နဲ့ Haiku 4.5 မှာပဲ default ရနိုင်တဲ့ todo/task-tracking tool တွေ (TaskCreate/Get/Update/List၊ TodoWrite) ကို ပြန်ယူပါ (v2.1.268)
export CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS=900000             # (v2.1.233) WebFetch URL cache TTL။ Default 15 မိနစ်။
export CLAUDE_CODE_TOOL_MEMORY_LIMIT=2G                     # (v2.1.233၊ Linux) Bash command တွေမှာ apply လုပ်တဲ့ opt-in memory cgroup
export ANTHROPIC_BEDROCK_REGION_PREFIX=us                   # (v2.1.224) သတ်မှတ်ထားတဲ့ Bedrock cross-region inference profile ကို ဦးစားပေးပါ
export CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1  # (v2.1.223) မသိတဲ့ model ID တွေပေါ်မှာ v2.1.223 မတိုင်ခင်က auto-compact behavior ကို ပြန်ယူပါ
export CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS=0             # (v2.1.229) Dynamic-workflow fan-out မှာ prefix staggering ကို ပိတ်ပါ
export CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS=300000            # (v2.1.224) dialogExpiry setting ကို override လုပ်ပါတယ်
export CLAUDE_CODE_PROJECT_DIR_NAME=my-app                  # (v2.1.234) Session တစ်ခုစီကို ကိုယ်ပိုင် config directory ပေးတဲ့ host တွေအတွက် project အလိုက် transcript directory ရဲ့ နာမည်တို
export CLAUDE_CODE_GOAL_CHECKIN_MINUTES=30                  # (v2.1.234) /goal active ဖြစ်နေတုန်း Claude မစစ်ခင် background task က ရပ်တန့်နေနိုင်တဲ့ မိနစ်။ Check-in တွေ ပိတ်ဖို့ 0 ကို set လုပ်ပါ။

# Variable အသစ်တွေ (v2.1.268-v2.1.278) - changelog ကနေ ယူထားတာ
export CLAUDE_CODE_MCP_STARTUP_WAIT_MS=5000                 # (v2.1.274) ပထမဆုံး non-interactive turn က ချိတ်ဆက်နေဆဲ MCP server တွေကို ဘယ်လောက်ကြာ စောင့်မလဲ။ 0 = မစောင့်ပါ၊ --allowedTools ဒါမှမဟုတ် mcp_tool hook က နာမည်တပ်ထားတဲ့ server တွေကလွဲပြီး (2s အထိ စောင့်ဆဲ၊ v2.1.284+)။
export CLAUDE_CODE_WEBFETCH_DEADLINE_MS=300000              # (v2.1.268) WebFetch ရဲ့ 300 စက္ကန့် deadline အသစ်ကို override လုပ်ပါတယ်။ 0 က deadline ကို ပိတ်ပါတယ်။
export CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS=32        # (v2.1.269) Workflow tool ရဲ့ run တစ်ခုချင်း concurrent agent ကန့်သတ်ချက်ကို မြှင့်ပါတယ်။ 1-256 လက်ခံပါတယ်။
export CLAUDE_CODE_AUTO_MODE_SERVER=0                       # (v2.1.278၊ v2.1.281 ကစပြီး direct Anthropic API) Server-side auto-mode classifier review ကနေ opt out လုပ်ပါ

# Variable အသစ်တွေ (v2.1.299-v2.1.300)
export CLAUDE_CODE_DISABLE_FILE_MENTIONS=1                  # (v2.1.299) @ file/directory mention တွေကို မချဲ့ပါနဲ့၊ Claude က path တွေကို ရပြီး file tool တွေနဲ့ ဖတ်ပါတယ်။ Project/local settings မှာ လျစ်လျူရှုပါတယ်။
export CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS=200000           # (v2.1.299၊ v2.1.290+ လို) Idle compaction သက်ရောက်မယ့် context size။ Default 200000၊ အနည်းဆုံး 100000။ "idleCompaction": false က ပိတ်ပါတယ်။
export CLAUDE_CODE_GZIP_REQUEST_BODIES=0                    # (v2.1.300) api.anthropic.com ဆီ ပို့တဲ့ ကြီးမားတဲ့ request body တွေကို gzip လုပ်တာ ပိတ်ပါ (TLS-inspecting proxy က မှားကိုင်တွယ်ရင် သုံးပါ)။
export CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS=0                 # (v2.1.300) Publish အတွင်း edit လုပ်မယ့်အစား artifact file တွေကို file tool တွေနဲ့ edit လုပ်ပြီး သီးခြားအဆင့်အဖြစ် publish လုပ်ပါ။

# Variable အသစ်တွေ (v2.1.301-v2.1.302)
export CLAUDE_CODE_AUTO_MODE_MODEL=claude-sonnet-4-6  # client-side auto mode classifier model (v2.1.302)၊ Opus 5၊ Sonnet 5.5၊ Opus 5.5 ဒါမှမဟုတ် policy က ဖယ်ထားတဲ့ model အတွက် လျစ်လျူရှုပါတယ်၊ v2.1.323 ကစပြီး third-party provider ပေါ်က Claude Desktop session တွေအတွက် managed settings မှာ အလုပ်လုပ်ပါတယ် (Claude Desktop မှာ အဲဒီ version ပါလာမှ သက်ရောက်ပါတယ်)
export CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS=3600000  # ဝေးလွန်းတဲ့ usage-limit reset တွေကို စောင့်တာ ရပ်ပါ (v2.1.301)

# Variable အသစ်တွေ (v2.1.304-v2.1.310) — launch လုပ်တဲ့ shell ထဲမှာ set လုပ်ပါ
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=200k                 # (v2.1.304) Auto-compact window၊ 100000-1000000 token။ k/M suffix တွေက v2.1.304+ လိုပြီး ဂဏန်းချည်းသက်သက်ကို token အဖြစ် ဖတ်ပါတယ်
export CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1        # (v2.1.304) /Volumes/USB ဒါမှမဟုတ် /mnt/c လို mounted drive တွေအတွက် recursive-rm prompt ကို ပိတ်ပါ၊ settings env block ထဲမှာ လျစ်လျူရှုပါတယ်
export CLAUDE_CODE_WARN_DISK_FREE_GIB=10                    # (v2.1.304) Working directory ရဲ့ filesystem ပေါ်က free disk space က N GiB အောက် ကျသွားရင် Claude ကို သတိပေးပါ
export CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1            # (v2.1.304) Interactive session မှာ MCP task ရဲ့ ရလဒ်ကို Claude ကို စောင့်စေပါ
export CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS=600000  # (v2.1.305) CLAUDE_CODE_RETRY_WATCHDOG နဲ့ usage limit ကို ဒီလောက်ခဏခဏ (60000-10800000 ms) ပြန်စစ်လို့ ဖယ်ရှားလိုက်တဲ့ limit က စောစော ပြန်စပါတယ်
export CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1        # (v2.1.309) မေးလို့မရတဲ့ untrusted folder (CI) ထဲမှာ `claude ultrareview` ကို run ခွင့်ပေးပါ၊ checkout ကို ယုံကြည်တဲ့နေရာမှာပဲ
```

> **v2.1.223 — `CLAUDE_CODE_DISABLE_1M_CONTEXT` ချဲ့ထွင်ခဲ့**: Variable က အခု model ID စာရင်း ပုံသေတစ်ခုတည်းကို မဟုတ်တော့ဘဲ
> native 1M-token window ရှိတဲ့ Claude model **တိုင်း** ကို auto-compaction နဲ့ 200K အထိ
> ထိန်းထားပါတယ်။

> **v2.1.108**: `ENABLE_PROMPT_CACHING_1H=1` — main conversation နဲ့ တခြား request တွေအတွက် 1 နာရီ prompt cache TTL ကို တောင်းပါတယ်။ ဒါမပါရင် main conversation က plan usage အတွင်း Claude subscription မှာ 1 နာရီ ရပြီး API key၊ usage credit ဒါမှမဟုတ် cloud provider မှာ 5 မိနစ် ရပါတယ်။ `FORCE_PROMPT_CACHING_5M=1` က 5 မိနစ်ကို အတင်းသတ်မှတ်ပါတယ်။ (v2.1.129 က 1 နာရီ TTL ကို တိတ်တဆိတ် 5 မိနစ်အထိ လျှော့ချခဲ့တဲ့ regression ကို ပြင်ပါတယ်။)

> **v2.1.129**: `CLAUDE_CODE_FORCE_SYNC_OUTPUT=1` က capability auto-detection fail ဖြစ်တဲ့ terminal တွေ (ဥပမာ Emacs `eat`) အတွက် synchronous output ကို အတင်းသုံးပါတယ်။ `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1` က မဟုတ်ရင် ဘယ်တော့မှ auto-update မလုပ်တဲ့ Homebrew/WinGet install တွေမှာ background upgrade ကို ဖွင့်ပါတယ်။

<a id="configuration-management-commands"></a>

### Configuration Management Command တွေ

```
User: /config
[Opens interactive configuration menu]
```

`/config` command က အောက်ပါလို setting တွေကို toggle လုပ်ဖို့ interactive menu တစ်ခု ပေးပါတယ်:
- Extended thinking ဖွင့်/ပိတ်
- Verbose output
- Permission mode
- Model ရွေးချယ်ခြင်း
- Dynamic workflow size (v2.1.219) — settings file ထဲမှာ `workflowSizeGuideline` set လုပ်ထားရင် ဖျောက်ထားပါတယ်၊ [Dynamic Workflow တွေ](#dynamic-workflows) ကို ကြည့်ပါ
- Idle compaction (v2.1.302)

Interactive menu ထဲမှာ ရွေးထားတဲ့ setting ကို ပြောင်းဖို့ Enter ဒါမှမဟုတ် Space ကို နှိပ်ပြီး သိမ်းကာ ပိတ်ဖို့ Esc ကို နှိပ်ပါ (v2.1.183+)။

Menu မဖွင့်ဘဲ prompt ကနေ setting တစ်ခုကို တိုက်ရိုက် set လုပ်နိုင်ပါတယ်:

```bash
/config thinking=false      # setting တစ်ခုကို inline set လုပ်ပါ (v2.1.181+)
/config --help              # ရနိုင်တဲ့ shorthand key တွေကို စာရင်းပြပါ (v2.1.183+)
```

`key=value` shorthand က interactive session တွေ၊ `-p` နဲ့ Remote Control မှာ အလုပ်လုပ်ပါတယ်။

<a id="per-project-configuration"></a>

### Project အလိုက် Configuration

Project ထဲမှာ `.claude/settings.json` ကို ဖန်တီးပါ:

```json
{
  "hooks": {
    "PreToolUse": [{ "matcher": "Bash", "hooks": [{ "type": "command", "command": "npm test && npm run lint" }] }]
  },
  "permissions": {
    "defaultMode": "manual"
  }
}
```

Project ရဲ့ MCP server တွေကို project root မှာ `.mcp.json` ထဲ ထည့်ပါ:

```json
{
  "mcpServers": {
    "project-db": {
      "command": "mcp-postgres",
      "env": {
        "DATABASE_URL": "${PROJECT_DB_URL}"
      }
    }
  }
}
```

`PROJECT_DB_URL` အတွက် read-only database user ကို သုံးပါ။ [MCP → Database နမူနာ](../05-mcp/README.md) ထဲက read-only setup ကို ကြည့်ပါ။

---

<a id="trust-and-permission-scoping"></a>

## Trust နဲ့ Permission Scope သတ်မှတ်ခြင်း

> **Changelog ကနေ ယူထားတာ (v2.1.222၊ v2.1.232)**: ဒီတင်းကျပ်မှုတွေက changelog ကနေ လာတာဖြစ်ပြီး
> settings reference မှာ အသေးစိတ် မဖော်ပြရသေးပါဘူး။

မကြာသေးခင် release တွေမှာ ထပ်ခါထပ်ခါ တွေ့ရတဲ့ အကြောင်းအရာ: လုံခြုံရေးနဲ့ ဆိုင်တဲ့ setting တွေကို clone လုပ်ထားတဲ့
repository က မချဲ့နိုင်တော့ပါဘူး။ သိထားရမယ့် ပြောင်းလဲမှု ခြောက်ခု။

**Nested repository တွေက ကိုယ်ပိုင် trust confirmation လိုပါတယ် (v2.1.232)။** ယုံကြည်ထားတဲ့ parent directory
အတွင်းက git repository က အဲဒီ trust ကို အမွေမဆက်ခံတော့ပါဘူး။ `~/work/monorepo` ကို ယုံကြည်ထားပြီး
အဲဒီထဲမှာ vendored submodule တစ်ခု ပါနေရင် Claude Code က အဲဒီထဲမှာ ပထမဆုံးအကြိမ် အလုပ်လုပ်တဲ့အခါ
submodule ကို သီးခြား trust လုပ်ဖို့ မေးပါလိမ့်မယ်။

**`sandbox.ripgrep` က user-scope မှာပဲ (v2.1.232)။** Sandbox သုံးတဲ့ ripgrep
binary ကို နာမည်ပေးတဲ့ setting ကို user settings၊ managed settings ဒါမှမဟုတ်
`--settings` ကနေပဲ လိုက်နာပါတယ်။ Project settings က sandbox ကို တခြား binary ဆီ မညွှန်နိုင်တော့ပါဘူး။

**Remote Control auto-start က user-scope မှာပဲ (v2.1.222)။** Repo-local settings က
Remote Control auto-start ကို မဖွင့်နိုင်ပါဘူး။ User scope မှာ `/config` ကနေပဲ ဖွင့်နိုင်ပါတယ်။

**`--add-dir` marketplace တွေက အဲဒီ directory ရဲ့ trust လိုပါတယ် (v2.1.319)။** `--add-dir` နဲ့ ထပ်ထည့်ထားတဲ့
directory တွေက အဲဒီ directory ရဲ့ ကိုယ်ပိုင် trust
dialog ကို လက်ခံပြီးမှပဲ plugin marketplace တွေကို register လုပ်ပါတယ်။

**Auto mode ရဲ့ server-side check က ပိတ်လျက် ရှိနေပါတယ် (v2.1.319)။** Project ရဲ့ settings file တွေ ဒါမှမဟုတ်
plugin တစ်ခုက project အပြင်ဘက်မှာ ပိတ်ပြီးသွားတဲ့ auto mode ရဲ့ server-side check ကို
ပြန်ဖွင့်လို့ မရတော့ပါဘူး။

**Managed network တွေမှာ `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` က environment-only ဖြစ်ပါတယ် (v2.1.319)။**
Host က network ကို စီမံတဲ့နေရာမှာ settings file တွေက `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` ကို set မလုပ်နိုင်တော့ပါဘူး
— process environment ထဲမှာ set လုပ်ပါ။

မှတ်သားထားရမယ့် pattern: check in လုပ်ထားတဲ့ file တစ်ခုက သင့်စက်ပေါ်မှာ Claude
Code လုပ်ခွင့်ရှိတာကို ချဲ့ထွင်ခွင့်ပေးမယ့် setting ဖြစ်ရင် အခု user-scope မှာပဲ ရတယ်လို့ ယူဆပါ။

---

<a id="agent-teams"></a>

## Agent Team တွေ

Agent Teams ဆိုတာ Claude Code instance အများအပြားကို task တစ်ခုပေါ်မှာ ပူးပေါင်းဆောင်ရွက်ခွင့်ပေးတဲ့ experimental feature တစ်ခု ဖြစ်ပါတယ်။ Default အနေနဲ့ ပိတ်ထားပါတယ်။

<a id="enabling-agent-teams"></a>

### Agent Team တွေကို ဖွင့်ခြင်း

Environment variable ဒါမှမဟုတ် settings ကနေ ဖွင့်ပါ:

```bash
# Environment variable
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

ဒါမှမဟုတ် settings JSON ထဲ ထည့်ပါ:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

<a id="how-agent-teams-work"></a>

### Agent Team တွေ အလုပ်လုပ်ပုံ

- **Team lead** က task တစ်ခုလုံးကို ညှိနှိုင်းပြီး subtask တွေကို teammate တွေဆီ လွှဲပေးပါတယ်
- **Teammate တွေ** က တစ်ယောက်ချင်းစီ ကိုယ်ပိုင် context window နဲ့ သီးခြား အလုပ်လုပ်ပါတယ်
- **မျှဝေထားတဲ့ task list** က team member တွေကြား ကိုယ်တိုင်ညှိနှိုင်းမှုကို ဖြစ်နိုင်စေပါတယ်
- Teammate role နဲ့ အထူးပြုမှုတွေကို သတ်မှတ်ဖို့ subagent definition တွေ (`.claude/agents/` ဒါမှမဟုတ် `--agents` flag) ကို သုံးပါ

<a id="display-modes"></a>

### Display Mode တွေ

Agent Team တွေက `--teammate-mode` flag နဲ့ configure လုပ်တဲ့ display mode နှစ်မျိုးကို support လုပ်ပါတယ်:

| Mode | ဖော်ပြချက် |
|------|-------------|
| `in-process` (default) | Teammate တွေက terminal process တစ်ခုတည်းအတွင်းမှာ run ပါတယ် |
| `tmux` | Teammate တစ်ယောက်စီက သီးသန့် split pane ရပါတယ် (tmux ဒါမှမဟုတ် iTerm2 လိုပါတယ်) |
| `auto` | အကောင်းဆုံး display mode ကို အလိုအလျောက် ရွေးပါတယ် |

```bash
# Teammate display အတွက် tmux split pane တွေကို သုံးပါ
claude --teammate-mode tmux

# In-process mode ကို တိတိကျကျ သုံးပါ
claude --teammate-mode in-process
```

<a id="use-cases-5"></a>

### အသုံးပြုပုံ ဥပမာတွေ

- Teammate အသီးသီးက module အသီးသီးကို ကိုင်တွယ်တဲ့ refactoring task ကြီးတွေ
- အပြိုင် code review နဲ့ implementation
- Codebase တစ်လျှောက် ညှိနှိုင်းထားတဲ့ file အများအပြား ပြောင်းလဲမှုတွေ

> **မှတ်ချက်**: Agent Teams က experimental ဖြစ်ပြီး နောက် release တွေမှာ ပြောင်းလဲနိုင်ပါတယ်။ Reference အပြည့်အစုံအတွက် [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams) ကို ကြည့်ပါ။

---

<a id="best-practices"></a>

## Best Practice တွေ

<a id="planning-mode-1"></a>

### Planning Mode
- ✅ ရှုပ်ထွေးပြီး အဆင့်များတဲ့ task တွေအတွက် သုံးပါ
- ✅ Approve မလုပ်ခင် plan တွေကို review လုပ်ပါ
- ✅ လိုအပ်ရင် plan တွေကို ပြင်ဆင်ပါ
- ❌ ရိုးရှင်းတဲ့ task တွေအတွက် မသုံးပါနဲ့

<a id="extended-thinking-1"></a>

### Extended Thinking
- ✅ Architecture ဆုံးဖြတ်ချက်တွေအတွက် သုံးပါ
- ✅ ရှုပ်ထွေးတဲ့ ပြဿနာဖြေရှင်းမှုအတွက် သုံးပါ
- ✅ Thinking process ကို review လုပ်ပါ
- ❌ ရိုးရှင်းတဲ့ query တွေအတွက် မသုံးပါနဲ့

<a id="background-tasks-1"></a>

### Background Task တွေ
- ✅ ကြာရှည်တဲ့ operation တွေအတွက် သုံးပါ
- ✅ Task progress ကို monitor လုပ်ပါ
- ✅ Task failure တွေကို သေသေချာချာ ကိုင်တွယ်ပါ
- ❌ Concurrent task အများကြီး မစပါနဲ့

<a id="permissions"></a>

### Permission တွေ
- ✅ Code review (read-only) အတွက် `plan` ကို သုံးပါ
- ✅ Interactive development အတွက် `default` ကို သုံးပါ
- ✅ Automation workflow တွေအတွက် `acceptEdits` ကို သုံးပါ
- ✅ ဘေးကင်းရေး guardrail တွေနဲ့ ကိုယ်တိုင်လုပ်ဆောင်တဲ့ အလုပ်အတွက် `auto` ကို သုံးပါ
- ❌ မဖြစ်မနေ မလိုအပ်ရင် `bypassPermissions` ကို မသုံးပါနဲ့

<a id="sessions"></a>

### Session တွေ
- ✅ Task အသီးသီးအတွက် သီးခြား session တွေ သုံးပါ
- ✅ အရေးကြီးတဲ့ session state တွေကို သိမ်းပါ
- ✅ Session အဟောင်းတွေကို ရှင်းလင်းပါ
- ❌ မဆက်စပ်တဲ့ အလုပ်တွေကို session တစ်ခုထဲ မရောပါနဲ့

---

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

Claude Code နဲ့ ဆက်စပ် feature တွေအကြောင်း ပိုသိချင်ရင်:

- [တရားဝင် Interactive Mode Documentation](https://code.claude.com/docs/en/interactive-mode)
- [တရားဝင် Headless Mode Documentation](https://code.claude.com/docs/en/headless)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference)
- [Checkpoints လမ်းညွှန်](../08-checkpoints/) - Session management နဲ့ rewind လုပ်ခြင်း
- [Slash Commands](../01-slash-commands/) - Command reference
- [Memory လမ်းညွှန်](../02-memory/) - Persistent context
- [Skills လမ်းညွှန်](../03-skills/) - ကိုယ်တိုင်လုပ်ဆောင်နိုင်တဲ့ capability တွေ
- [Subagents လမ်းညွှန်](../04-subagents/) - လွှဲပေးထားတဲ့ task execution
- [MCP လမ်းညွှန်](../05-mcp/) - ပြင်ပ data access
- [Hooks လမ်းညွှန်](../06-hooks/) - Event အခြေခံ automation
- [Plugins လမ်းညွှန်](../07-plugins/) - စုစည်းထားတဲ့ extension တွေ
- [တရားဝင် Scheduled Tasks Documentation](https://code.claude.com/docs/en/scheduled-tasks)
- [တရားဝင် Chrome Integration Documentation](https://code.claude.com/docs/en/chrome)
- [တရားဝင် Remote Control Documentation](https://code.claude.com/docs/en/remote-control)
- [တရားဝင် Keybindings Documentation](https://code.claude.com/docs/en/keybindings)
- [တရားဝင် Desktop App Documentation](https://code.claude.com/docs/en/desktop)
- [တရားဝင် Agent Teams Documentation](https://code.claude.com/docs/en/agent-teams)

---

**Last Updated**: November 14, 2026
**Claude Code Version**: 2.1.325
**Sources**:
- https://code.claude.com/docs/en/permission-modes#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.314
- https://code.claude.com/docs/en/desktop#run-a-session-in-its-own-worktree
- https://code.claude.com/docs/en/settings-reference#worktree-sparsepaths
- https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules
- https://code.claude.com/docs/en/changelog#2-1-314
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/claude-code-on-the-web#continue-a-cloud-session-in-your-terminal
- https://code.claude.com/docs/en/output-styles
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/workflows#set-a-size-guideline
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/auto-mode-classifier-billing
- https://code.claude.com/docs/en/env-vars
- https://code.claude.com/docs/en/settings
- https://code.claude.com/docs/en/sandboxing
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/cli-reference
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/whats-new/2026-w34
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/keybindings#modifiers
- https://code.claude.com/docs/en/model-config#extended-thinking
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/permission-modes#critical-paths
- https://code.claude.com/docs/en/settings-reference#ultracode
- https://code.claude.com/docs/en/permission-modes#which-mode-a-session-starts-in
- https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/tools-reference
- https://code.claude.com/docs/en/chrome
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.290
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/remote-control
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/settings-reference#sandbox-enabled
- https://code.claude.com/docs/en/prompt-caching
- https://code.claude.com/docs/en/agent-teams
- https://code.claude.com/docs/en/monitoring-usage
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/managed-settings
- https://code.claude.com/docs/en/channels
- https://code.claude.com/docs/en/desktop
- https://code.claude.com/docs/en/fullscreen
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in
- https://code.claude.com/docs/en/permission-modes#choose-the-classifier-model
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/permission-modes#critical-path-removals-in-each-permission-mode
- https://code.claude.com/docs/en/permission-modes#the-mounted-drive-prompt
- https://code.claude.com/docs/en/permission-modes#time-limits-and-denials-in-auto-and-bypasspermissions-modes
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/settings-reference#axscreenreader
- https://code.claude.com/docs/en/routines#where-the-name-routines-still-appears
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/desktop#monitor-pull-request-status
- https://code.claude.com/docs/en/changelog#2-1-281
- https://code.claude.com/docs/en/mcp#example-query-your-postgresql-database
- https://code.claude.com/docs/en/routines#permission-prompts-during-a-run
- https://code.claude.com/docs/en/changelog#2-1-310
- https://code.claude.com/docs/en/tools-reference#monitor-tool
- https://code.claude.com/docs/en/monitoring-usage#safety-event
- https://code.claude.com/docs/en/monitoring-usage#standard-attributes
- https://code.claude.com/docs/en/monitoring-usage#tool-decision-event
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/sessions#the-resume-this-conversation-dialog
- https://code.claude.com/docs/en/worktrees#clean-up-worktrees
- https://code.claude.com/docs/en/sandboxing#run-commands-outside-the-sandbox-with-excludedcommands
- https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/model-config#values-and-warnings-for-claude_code_auto_compact_window
- https://code.claude.com/docs/en/auto-mode-config#generate-environment-entries-with-auto-mode-setup
- https://code.claude.com/docs/en/remote-control#requirements
- https://code.claude.com/docs/en/cli-reference#cli-flags
- https://code.claude.com/docs/en/scheduled-tasks#seven-day-expiry
- https://code.claude.com/docs/en/scheduled-tasks#jitter
- https://code.claude.com/docs/en/scheduled-tasks#limitations
- https://code.claude.com/docs/en/model-config#subagents-switch-or-fail-without-asking
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/tools-reference#time-limit-for-background-commands
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/errors#not-carried-over-to-the-sessions-remote-control-starts
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/tools-reference#bash-rules-that-deny-or-prompt-for-websocket-watches
- https://code.claude.com/docs/en/tools-reference#addresses-and-hosts-denied-to-websocket-watches
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed
- https://code.claude.com/docs/en/sandboxing#auto-allow-mode
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/interactive-mode#prompt-suggestions
- https://code.claude.com/docs/en/vs-code#use-or-turn-off-suggested-prompts
- https://code.claude.com/docs/en/settings-reference#promptsuggestionenabled
- https://code.claude.com/docs/en/remote-control#what-connected-devices-see
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
