<!-- i18n-source: 08-checkpoints/README.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../resources/logos/claude-howto-logo.svg">
</picture>

<a id="checkpoints-and-rewind"></a>

# Checkpoint နဲ့ Rewind

Checkpoint တွေက conversation state ကို သိမ်းထားပြီး Claude Code session ထဲက အရင်အချိန်တွေဆီ rewind လုပ်နိုင်အောင် ကူညီပေးပါတယ်။ နည်းလမ်းအမျိုးမျိုးကို စမ်းကြည့်တဲ့အခါ၊ အမှားတွေကနေ ပြန်ကောင်းအောင်လုပ်တဲ့အခါ ဒါမှမဟုတ် တခြား solution တွေကို နှိုင်းယှဉ်တဲ့အခါ အလွန်အသုံးဝင်ပါတယ်။

<a id="overview"></a>

## အကျဉ်းချုပ်

Checkpoint တွေက conversation state ကို သိမ်းထားပြီး အရင်အချိန်တွေဆီ rewind လုပ်နိုင်အောင် ကူညီပေးလို့ နည်းလမ်းအမျိုးမျိုးကို ဘေးကင်းကင်း စမ်းသပ်ရှာဖွေနိုင်ပါတယ်။ Checkpoint တွေဆိုတာ conversation state ရဲ့ snapshot တွေ ဖြစ်ပြီး အောက်ပါတွေ ပါဝင်ပါတယ်:
- အပြန်အလှန် ပို့ခဲ့တဲ့ message အားလုံး
- ပြင်ဆင်ခဲ့တဲ့ file တွေ
- Tool အသုံးပြုမှု မှတ်တမ်း
- Session context

Checkpoint တွေက နည်းလမ်းအမျိုးမျိုးကို စမ်းကြည့်တဲ့အခါ၊ အမှားတွေကနေ ပြန်ကောင်းအောင်လုပ်တဲ့အခါ ဒါမှမဟုတ် တခြား solution တွေကို နှိုင်းယှဉ်တဲ့အခါ အလွန်အသုံးဝင်ပါတယ်။

<a id="key-concepts"></a>

## အဓိက Concept တွေ

| Concept | ဖော်ပြချက် |
|---------|-------------|
| **Checkpoint** | Message၊ file နဲ့ context အပါအဝင် conversation state ရဲ့ snapshot |
| **Rewind** | အရင် checkpoint တစ်ခုဆီ ပြန်သွားပြီး နောက်ပိုင်း ပြောင်းလဲမှုတွေကို ပယ်ဖျက်ခြင်း |
| **Branch Point** | နည်းလမ်းအမျိုးမျိုးကို စမ်းကြည့်ဖို့ စတင်တဲ့ checkpoint |

<a id="accessing-checkpoints"></a>

## Checkpoint တွေကို ဝင်ကြည့်ခြင်း

Checkpoint တွေကို အဓိကနည်းလမ်း နှစ်မျိုးနဲ့ ဝင်ကြည့်ပြီး စီမံနိုင်ပါတယ်:

<a id="using-keyboard-shortcut"></a>

### Keyboard Shortcut သုံးခြင်း
`Esc` ကို နှစ်ခါ (`Esc` + `Esc`) နှိပ်ပြီး checkpoint interface ကို ဖွင့်ကာ သိမ်းထားတဲ့ checkpoint တွေကို ကြည့်ပါ။

<a id="using-slash-command"></a>

### Slash Command သုံးခြင်း
အမြန်ဝင်ကြည့်ဖို့ `/rewind` command (alias: `/checkpoint`၊ `/undo`) ကို သုံးပါ:

```bash
# Rewind interface ကို ဖွင့်ပါ
/rewind

# ဒါမှမဟုတ် alias ကို သုံးပါ
/checkpoint
```

<a id="rewind-options"></a>

## Rewind Option တွေ

Rewind လုပ်တဲ့အခါ option အများဆုံး ခြောက်ခုပါတဲ့ menu တစ်ခု ပေါ်လာပါတယ်:

1. **Restore code and conversation** -- File တွေရော message တွေရော အဲဒီ checkpoint အတိုင်း ပြန်ထားပါတယ်
2. **Restore conversation** -- Message တွေကိုပဲ rewind လုပ်ပြီး လက်ရှိ code ကို ဒီအတိုင်း ထားပါတယ်
3. **Restore code** -- File ပြောင်းလဲမှုတွေကိုပဲ ပြန်ထားပြီး conversation history အပြည့်အစုံကို ထားပါတယ်
4. **Summarize from here** -- ဒီနေရာကနေ ရှေ့ဆက် conversation ကို AI က ထုတ်ပေးတဲ့ summary အဖြစ် ချုံ့ပြီး context window နေရာကို လွတ်စေပါတယ်။ ရွေးထားတဲ့နေရာ မတိုင်ခင်က message တွေကတော့ မပြောင်းပါဘူး။ Disk ပေါ်က file တွေကို ဘာမှ မပြောင်းပါဘူး။ မူရင်း message တွေကို session transcript ထဲမှာ ဆက်သိမ်းထားပါတယ်။ Summary ကို သတ်မှတ်ထားတဲ့ topic တွေပေါ် အာရုံစိုက်စေဖို့ instruction တွေကိုလည်း ထည့်ပေးနိုင်ပါတယ်။
5. **Summarize up to here** -- နောက်ပြန်ဘက်က တွဲဖက်ဖြစ်ပါတယ်: ရွေးထားတဲ့နေရာ *မတိုင်ခင်* အရာအားလုံးကို AI က ထုတ်ပေးတဲ့ summary အဖြစ် ချုံ့ပြီး ဒီနေရာကနေ ရှေ့ဆက် message တွေကို ဒီအတိုင်း ထားပါတယ်။ "Summarize from here" နဲ့ တွဲသုံးရင် context window ကို နှစ်ဘက်လုံးကနေ ပစ်မှတ်ထားပြီး compact လုပ်နိုင်ပါတယ်။ Disk ပေါ်က file တွေကို ဘာမှ မပြောင်းဘဲ မူရင်း message တွေကို session transcript ထဲမှာ ဆက်သိမ်းထားပါတယ်။
6. **Never mind** -- Cancel လုပ်ပြီး လက်ရှိ state ကို ပြန်သွားပါတယ်

Code restore option နှစ်ခုက ရွေးထားတဲ့ checkpoint မှာ ပြန်ထားစရာ file ပြောင်းလဲမှု ရှိမှပဲ ပေါ်ပါတယ်။ `DISABLE_COMPACT` ကို set လုပ်ထားရင် Summarize option နှစ်ခုကို ဖျောက်ထားပါတယ် (v2.1.311+)။

> **မှတ်ချက်**: Conversation ကို restore လုပ်ပြီးတဲ့အခါ ဒါမှမဟုတ် **Summarize from here** ကို ရွေးပြီးတဲ့အခါ ရွေးထားတဲ့ message ရဲ့ မူရင်း prompt ကို input field ထဲ ပြန်ထည့်ပေးလို့ ပြန်ပို့တာ ဒါမှမဟုတ် ပြင်တာ လုပ်နိုင်ပါတယ်။ **Summarize up to here** ကို ရွေးရင်တော့ conversation ရဲ့ အဆုံးမှာ input အလွတ်နဲ့ ရှိနေပါမယ်။

> **အကြံပြုချက်**: Rewind လုပ်ပြီးနောက် exit မလုပ်ခင် Claude ဆီ prompt တစ်ခု ပို့ပါ။ Claude Code က rewind လုပ်ထားတဲ့ conversation ကို အဲဒီ prompt နဲ့ အတူ သိမ်းတာ ဖြစ်လို့ အရင် exit လုပ်လိုက်ရင် rewind လုပ်ထားတဲ့ message တွေ ပြန်ပေါ်လာနိုင်ပါတယ်။ အဲဒါတွေကို ပြန်ဖယ်ဖို့ `/rewind` ကို run ပြီး prompt တူတူကို ရွေးကာ **Restore conversation** ကို ရွေးပါ။ Restore လုပ်ထားတဲ့ file တွေကတော့ rewind လုပ်ခဲ့တဲ့အတိုင်း ရှိနေပါမယ်။

> **`/clear` က အပြီးသတ် နယ်နိမိတ် မဟုတ်တော့ပါဘူး (v2.1.191+)**: `/rewind` က `/clear` ကို run *မတိုင်ခင်* ယူထားတဲ့ checkpoint ကနေ ပြန်စနိုင်ပါတယ်။ Conversation ကို clear လုပ်တာက အရင်ရှိခဲ့တဲ့ state ကို အပြီးအပိုင် မပယ်ဖျက်တော့ပါဘူး — အရင်က code ဒါမှမဟုတ် context ကို ပြန်လိုရင် clear ကို ကျော်ပြီး rewind ပြန်လုပ်နိုင်ပါတယ်။

<a id="automatic-checkpoints"></a>

## အလိုအလျောက် Checkpoint တွေ

Claude Code က checkpoint တွေကို အလိုအလျောက် ဖန်တီးပေးပါတယ်:

- **User prompt တိုင်း** - User input တစ်ခုစီနဲ့ checkpoint အသစ်တစ်ခု ဖန်တီးပါတယ်
- **Persistent** - Checkpoint တွေကို conversation နဲ့ အတူ သိမ်းထားလို့ session ကို resume လုပ်ပြီးနောက်မှာလည်း `/rewind` အလုပ်လုပ်ပါတယ်
- **အလိုအလျောက် ရှင်းလင်း** - Checkpoint တွေကို 30 ရက်ကြာရင် အလိုအလျောက် ရှင်းလင်းပါတယ်

ဒါကြောင့် conversation ထဲက အရင်အချိန် ဘယ်နေရာကိုမဆို — မိနစ်အနည်းငယ်အရင်ကနေ ရက်အတော်ကြာအရင်အထိ — အမြဲ rewind လုပ်နိုင်ပါတယ်။

<a id="use-cases"></a>

## အသုံးပြုပုံ ဥပမာတွေ

| အခြေအနေ | Workflow |
|----------|----------|
| **နည်းလမ်းတွေ စမ်းကြည့်ခြင်း** | Save → Try A → Save → Rewind → Try B → Compare |
| **ဘေးကင်းတဲ့ Refactoring** | Save → Refactor → Test → If fail: Rewind |
| **A/B Testing** | Save → Design A → Save → Rewind → Design B → Compare |
| **အမှားကနေ ပြန်ကောင်းအောင်လုပ်ခြင်း** | Notice issue → Rewind to last good state |

<a id="using-checkpoints"></a>

## Checkpoint တွေကို အသုံးပြုခြင်း

<a id="viewing-and-rewinding"></a>

### ကြည့်ခြင်းနဲ့ Rewind လုပ်ခြင်း

`Esc` ကို နှစ်ခါနှိပ်ပါ ဒါမှမဟုတ် `/rewind` ကို သုံးပြီး checkpoint browser ကို ဖွင့်ပါ။ Timestamp တွေနဲ့ ရနိုင်တဲ့ checkpoint အားလုံးရဲ့ စာရင်းကို မြင်ရပါမယ်။ ဘယ် checkpoint ကိုမဆို ရွေးပြီး အဲဒီ state ဆီ rewind လုပ်နိုင်ပါတယ်။

<a id="checkpoint-details"></a>

### Checkpoint အသေးစိတ်

Checkpoint တစ်ခုစီမှာ အောက်ပါတွေကို ပြပါတယ်:
- ဖန်တီးခဲ့တဲ့ timestamp
- ပြင်ဆင်ခဲ့တဲ့ file တွေ
- Conversation ထဲက message အရေအတွက်
- အသုံးပြုခဲ့တဲ့ tool တွေ

<a id="practical-examples"></a>

## လက်တွေ့ နမူနာတွေ

<a id="example-1-exploring-different-approaches"></a>

### နမူနာ 1: နည်းလမ်းအမျိုးမျိုး စမ်းကြည့်ခြင်း

```
User: Let's add a caching layer to the API

Claude: I'll add Redis caching to your API endpoints...
[Makes changes at checkpoint A]

User: Actually, let's try in-memory caching instead

Claude: I'll rewind to explore a different approach...
[User presses Esc+Esc and rewinds to checkpoint A]
[Implements in-memory caching at checkpoint B]

User: Now I can compare both approaches
```

<a id="example-2-recovering-from-mistakes"></a>

### နမူနာ 2: အမှားကနေ ပြန်ကောင်းအောင်လုပ်ခြင်း

```
User: Refactor the authentication module to use JWT

Claude: I'll refactor the authentication module...
[Makes extensive changes]

User: Wait, that broke the OAuth integration. Let's go back.

Claude: I'll help you rewind to before the refactoring...
[User presses Esc+Esc and selects the checkpoint before the refactor]

User: Let's try a more conservative approach this time
```

<a id="example-3-safe-experimentation"></a>

### နမူနာ 3: ဘေးကင်းတဲ့ စမ်းသပ်မှု

```
User: Let's try rewriting this in a functional style
[Creates checkpoint before experiment]

Claude: [Makes experimental changes]

User: The tests are failing. Let's rewind.
[User presses Esc+Esc and rewinds to the checkpoint]

Claude: I've rewound the changes. Let's try a different approach.
```

<a id="example-4-branching-approaches"></a>

### နမူနာ 4: နည်းလမ်းတွေကို ခွဲစမ်းခြင်း

```
User: I want to compare two database designs
[Takes note of checkpoint - call it "Start"]

Claude: I'll create the first design...
[Implements Schema A]

User: Now let me go back and try the second approach
[User presses Esc+Esc and rewinds to "Start"]

Claude: Now I'll implement Schema B...
[Implements Schema B]

User: Great! Now I have both schemas to choose from
```

<a id="checkpoint-retention"></a>

## Checkpoint သိမ်းဆည်းထားမှု

Claude Code က checkpoint တွေကို အလိုအလျောက် စီမံပေးပါတယ်:

- User prompt တိုင်းနဲ့ checkpoint တွေကို အလိုအလျောက် ဖန်တီးပါတယ်
- အဟောင်း checkpoint တွေကို 30 ရက်အထိ သိမ်းထားပါတယ်
- Storage အကန့်အသတ်မရှိ မကြီးလာအောင် checkpoint တွေကို အလိုအလျောက် ရှင်းလင်းပါတယ်

<a id="workflow-patterns"></a>

## Workflow ပုံစံတွေ

<a id="branching-strategy-for-exploration"></a>

### စမ်းသပ်ရှာဖွေဖို့ Branching Strategy

နည်းလမ်းအများအပြားကို စမ်းကြည့်တဲ့အခါ:

```
1. ကနဦး implementation နဲ့ စပါ → Checkpoint A
2. Approach 1 ကို စမ်းပါ → Checkpoint B
3. Checkpoint A ဆီ rewind လုပ်ပါ
4. Approach 2 ကို စမ်းပါ → Checkpoint C
5. B နဲ့ C ရဲ့ ရလဒ်တွေကို နှိုင်းယှဉ်ပါ
6. အကောင်းဆုံး approach ကို ရွေးပြီး ဆက်လုပ်ပါ
```

<a id="safe-refactoring-pattern"></a>

### ဘေးကင်းတဲ့ Refactoring ပုံစံ

အရေးကြီးတဲ့ ပြောင်းလဲမှုတွေ လုပ်တဲ့အခါ:

```
1. လက်ရှိ state → Checkpoint (auto)
2. Refactoring စလုပ်ပါ
3. Test တွေကို run ပါ
4. Test တွေ pass ရင် → ဆက်လုပ်ပါ
5. Test တွေ fail ရင် → Rewind လုပ်ပြီး တခြား approach ကို စမ်းပါ
```

<a id="best-practices"></a>

## Best Practice တွေ

Checkpoint တွေကို အလိုအလျောက် ဖန်တီးပေးလို့ state ကို ကိုယ်တိုင် save လုပ်ဖို့ မပူပန်ဘဲ အလုပ်ပေါ် အာရုံစိုက်နိုင်ပါတယ်။ ဒါပေမဲ့ အောက်ပါ practice တွေကို သတိထားပါ:

<a id="using-checkpoints-effectively"></a>

### Checkpoint တွေကို ထိထိရောက်ရောက် သုံးခြင်း

✅ **လုပ်ပါ:**
- Rewind မလုပ်ခင် ရနိုင်တဲ့ checkpoint တွေကို ပြန်စစ်ပါ
- လမ်းကြောင်းအမျိုးမျိုး စမ်းချင်တဲ့အခါ rewind ကို သုံးပါ
- နည်းလမ်းအမျိုးမျိုးကို နှိုင်းယှဉ်ဖို့ checkpoint တွေကို ထားပါ
- Rewind option တစ်ခုစီ (restore code and conversation၊ restore conversation၊ restore code ဒါမှမဟုတ် summarize) ဘာလုပ်လဲ နားလည်ထားပါ

❌ **မလုပ်ပါနဲ့:**
- Code ကို ထိန်းသိမ်းဖို့ checkpoint တွေကိုပဲ အားမကိုးပါနဲ့
- ပြင်ပ file system ပြောင်းလဲမှုတွေကို checkpoint တွေက track လုပ်မယ်လို့ မမျှော်လင့်ပါနဲ့
- Checkpoint တွေကို git commit အစား မသုံးပါနဲ့

<a id="configuration"></a>

## Configuration

Checkpoint တွေက Claude Code ထဲမှာ default အနေနဲ့ ပါဝင်ပြီးသား behavior ဖြစ်လို့ ဖွင့်ဖို့ configuration ဘာမှ မလိုပါဘူး။ User prompt တိုင်းက checkpoint တစ်ခုကို အလိုအလျောက် ဖန်တီးပါတယ်။

Checkpoint behavior ကို setting နှစ်ခုက ထိန်းချုပ်ပါတယ် — snapshot တွေကို ယူမယူနဲ့ ဘယ်လောက်ကြာကြာ သိမ်းထားမလဲ:

```json
{
  "fileCheckpointingEnabled": true,
  "cleanupPeriodDays": 30
}
```

| Setting | Default | အကျိုးသက်ရောက်မှု |
|---------|---------|--------|
| `fileCheckpointingEnabled` | `true` | `/rewind` က restore လုပ်နိုင်အောင် edit တစ်ခုစီမလုပ်ခင် file တွေကို snapshot ယူပါတယ်။ v2.1.119+ လိုပါတယ်။ `/config` မှာ **Rewind code (checkpoints)** အဖြစ် ပေါ်ပါတယ်။ တူညီတဲ့ env: `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` |
| `cleanupPeriodDays` | `30` | Session history နဲ့ checkpoint တွေကို သိမ်းထားမယ့် ရက်အရေအတွက် |

Claude Code က **နောက်ဆုံး checkpoint 100 ခု** အတွက်ပဲ snapshot တွေကို သိမ်းထားပါတယ်။ ပိုဟောင်းတဲ့ checkpoint တွေကို retention window အတွင်းမှာတောင် ဖယ်ထုတ်ပါတယ်။

> **v2.1.117 update**: `cleanupPeriodDays` က အခု checkpoint တွေတင်မကဘဲ disk ပေါ်က cache အများအပြားရဲ့ retention ကိုပါ ထိန်းချုပ်ပါတယ် (အောက်မှာ တချို့ကို ရွေးပြထားတာပါ။ Session transcript၊ `file-history/`၊ `plans/`၊ `debug/`၊ `paste-cache/` နဲ့ တခြားဟာတွေလည်း ပါဝင်ပါတယ်):
>
> - Session checkpoint တွေ
> - `~/.claude/tasks/` — persistent task list တွေ
> - `~/.claude/shell-snapshots/` — ဖမ်းယူထားတဲ့ shell-environment snapshot တွေ
> - `~/.claude/backups/` — `~/.claude.json` ရဲ့ အရင် version တွေ (အသစ်ဆုံး ငါးခုကို ထားပါတယ်)
>
> Setting တစ်ခုတည်းက အခု ဒီ directory တွေကို ရက်အရေအတွက်တူတူ ကြာပြီးရင် တပြေးညီ ရှင်းလင်းပါတယ်။

<a id="limitations"></a>

## ကန့်သတ်ချက်တွေ

Checkpoint တွေမှာ အောက်ပါ ကန့်သတ်ချက်တွေ ရှိပါတယ်:

- **Bash နဲ့ပဲ ပြောင်းထားတဲ့ file တွေကို track မလုပ်ပါ** - Claude က သူ့ရဲ့ file editing tool တွေနဲ့ file တစ်ခုကို edit လုပ်ပြီးသွားရင် နောက်ပိုင်း Bash command တွေက အဲဒီ file ကို ပြောင်းတာကိုလည်း `/rewind` က undo လုပ်ပေးပါတယ်။ Bash command တွေနဲ့ပဲ ပြောင်းထားတဲ့ file ကိုတော့ track မလုပ်ပါဘူး။ v2.1.309 ကစပြီး `sed -i` ကို တခြား Bash edit တွေလိုပဲ သဘောထားပါတယ်
- **ပြင်ပ ပြောင်းလဲမှုတွေကို track မလုပ်ပါ** - Claude Code ရဲ့ အပြင်ဘက် (editor၊ terminal၊ တခြား session စတာတွေ) မှာ လုပ်ထားတဲ့ ပြောင်းလဲမှုတွေကို ပုံမှန်အားဖြင့် မဖမ်းယူပါဘူး။ ဒါပေမဲ့ ဒီ session မှာ Claude edit လုပ်ထားတဲ့ file တွေကို ထိရင်တော့ code restore က အဲဒါတွေကို overwrite လုပ်နိုင်ပါတယ် (v2.1.311 ကစပြီး /rewind warning က ဒါကို ပြောပြပါတယ်)
- **Version control အစား မဟုတ်ပါ** - Codebase ကို အမြဲတမ်း၊ စစ်ဆေးလို့ရတဲ့ ပြောင်းလဲမှုတွေအတွက် git ကို သုံးပါ
- **Subagent edit တွေကို restore မလုပ်ပါ** - Conversation ထဲမှာ Claude edit မလုပ်ရသေးတဲ့ file တွေကို subagent က edit လုပ်ရင် track မလုပ်ထားလို့ `/rewind` က အဲဒါတွေကို ဒီအတိုင်း ထားခဲ့ပါတယ် (git နဲ့ ပြန်ထားပါ)။ ခြွင်းချက်က foreground `context: fork` skill ဖြစ်ပြီး သူ့ edit တွေကို main session ရဲ့ edit တွေလိုပဲ restore လုပ်ပါတယ်

> **v2.1.216 update**: `/rewind` က track လုပ်ထားတဲ့ path တွေမှာရှိတဲ့ symlink ဒါမှမဟုတ် hard link တွေကနေတဆင့် file တွေကို restore ဒါမှမဟုတ် delete မလုပ်တော့ပါဘူး။ Track လုပ်ထားတဲ့ path တစ်ခုက symlink ဒါမှမဟုတ် hard link ကနေတဆင့် resolve ဖြစ်ရင် rewind က link ကို မလိုက်ဘဲ ကျော်သွားပါတယ် (v2.1.319 ကစပြီး directory symlink တွေကို မလိုက်တော့ပါဘူး)။ ဒီအကြောင်းကြောင့် path ဘယ်နှခု ကျော်ခဲ့လဲဆိုတာကိုလည်း report လုပ်ပါတယ်။

<a id="troubleshooting"></a>

## Troubleshooting

<a id="missing-checkpoints"></a>

### Checkpoint တွေ ပျောက်နေခြင်း

**ပြဿနာ**: မျှော်လင့်ထားတဲ့ checkpoint ကို ရှာမတွေ့ပါ

**ဖြေရှင်းနည်း**:
- Checkpoint တွေကို ရှင်းလင်းလိုက်ပြီလား စစ်ပါ
- Disk space ကို စစ်ပါ
- `cleanupPeriodDays` ကို လုံလောက်အောင် မြင့်မြင့် set လုပ်ထားကြောင်း သေချာပါစေ (default: 30 ရက်)

<a id="rewind-failed"></a>

### Rewind မအောင်မြင်ခြင်း

**ပြဿနာ**: Checkpoint ဆီ rewind မလုပ်နိုင်ပါ

**ဖြေရှင်းနည်း**:
- Commit မလုပ်ရသေးတဲ့ ပြောင်းလဲမှုတွေ conflict မဖြစ်ကြောင်း သေချာပါစေ
- Checkpoint ပျက်နေလား စစ်ပါ
- တခြား checkpoint တစ်ခုဆီ rewind လုပ်ကြည့်ပါ
- `/branch` မတိုင်ခင်က checkpoint ဆီ code ကို restore လုပ်တဲ့အခါ `No files were restored` ပေါ်ရင်: v2.1.319 မှာ ပြင်ပြီးပါပြီ၊ ဒါကြောင့် Claude Code ကို update လုပ်ပါ

<a id="integration-with-git"></a>

## Git နဲ့ ပေါင်းစပ်ခြင်း

Checkpoint တွေက git ကို ဖြည့်စွက်ပေးပါတယ် (ဒါပေမဲ့ အစားမထိုးပါဘူး):

| Feature | Git | Checkpoints |
|---------|-----|-------------|
| Scope | File system | Conversation + file တွေ |
| Persistence | အမြဲတမ်း | Session အခြေခံ |
| Granularity | Commit တွေ | ဘယ်နေရာမဆို |
| Speed | ပိုနှေး | ချက်ချင်း |
| Sharing | ရပါတယ် | အကန့်အသတ်ရှိ |

နှစ်ခုလုံးကို တွဲသုံးပါ:
1. မြန်မြန်ဆန်ဆန် စမ်းသပ်ဖို့ checkpoint တွေကို သုံးပါ
2. အပြီးသတ် ပြောင်းလဲမှုတွေအတွက် git commit တွေကို သုံးပါ
3. Git operation တွေ မလုပ်ခင် checkpoint ဖန်တီးပါ
4. အောင်မြင်တဲ့ checkpoint state တွေကို git ထဲ commit လုပ်ပါ

<a id="quick-start-guide"></a>

## အမြန်စတင်ရန် လမ်းညွှန်

<a id="basic-workflow"></a>

### အခြေခံ Workflow

1. **ပုံမှန်အတိုင်း အလုပ်လုပ်ပါ** - Claude Code က checkpoint တွေကို အလိုအလျောက် ဖန်တီးပါတယ်
2. **ပြန်သွားချင်လား?** - `Esc` ကို နှစ်ခါနှိပ်ပါ ဒါမှမဟုတ် `/rewind` ကို သုံးပါ
3. **Checkpoint ကို ရွေးပါ** - Rewind လုပ်ဖို့ စာရင်းထဲကနေ ရွေးပါ
4. **ဘာကို restore လုပ်မလဲ ရွေးပါ** - Restore code and conversation၊ restore conversation၊ restore code၊ summarize from here၊ summarize up to here ဒါမှမဟုတ် cancel ထဲကနေ ရွေးပါ
5. **ဆက်လုပ်ပါ** - အဲဒီနေရာကို ပြန်ရောက်နေပါပြီ

<a id="keyboard-shortcuts"></a>

### Keyboard Shortcut တွေ

- **`Esc` + `Esc`** - Checkpoint browser ကို ဖွင့်ပါတယ်
- **`/rewind`** - Checkpoint တွေကို ဝင်ကြည့်တဲ့ နောက်ထပ်နည်းလမ်း
- **`/checkpoint`**, **`/undo`** - `/rewind` ရဲ့ alias တွေ

<a id="knowing-when-to-rewind-context-monitoring"></a>

## ဘယ်အချိန် Rewind လုပ်ရမလဲ သိခြင်း: Context Monitoring

Checkpoint တွေက နောက်ပြန်သွားနိုင်အောင် လုပ်ပေးပါတယ် — ဒါပေမဲ့ *ဘယ်အချိန်* ပြန်သွားသင့်လဲ ဘယ်လိုသိမလဲ? Conversation ကြီးလာတာနဲ့အမျှ Claude ရဲ့ context window ပြည့်လာပြီး model quality က တိတ်တဆိတ် ကျဆင်းလာပါတယ်။ သတိမထားမိဘဲ တစ်ဝက်တစ်ပျက် မျက်စိမမြင်တဲ့ model ဆီကရတဲ့ code ကို ship လုပ်နေမိနိုင်ပါတယ်။

**[cc-context-stats](https://github.com/luongnv89/cc-context-stats)** က Claude Code status bar မှာ real-time **context zone** တွေကို ထည့်ပေးပြီး ဒီပြဿနာကို ဖြေရှင်းပါတယ်။ Context window ထဲမှာ ဘယ်နေရာရောက်နေလဲဆိုတာကို **Plan** (အစိမ်း၊ plan ဆွဲပြီး code ရေးဖို့ ဘေးကင်း) ကနေ **Code** (အဝါ၊ plan အသစ် မစပါနဲ့) ကိုဖြတ်ပြီး **Dump** (လိမ္မော်၊ အလုပ်သိမ်းပြီး rewind လုပ်ပါ) အထိ track လုပ်ပါတယ်။ Zone ပြောင်းသွားတာကို မြင်ရင် ကျဆင်းနေတဲ့ output နဲ့ ဆက်မတွန်းဘဲ checkpoint လုပ်ပြီး အသစ်ပြန်စဖို့ အချိန်ရောက်ပြီဆိုတာ သိနိုင်ပါတယ်။

<a id="related-concepts"></a>

## ဆက်စပ် Concept တွေ

- **[Advanced Features](../09-advanced-features/)** - Planning mode နဲ့ တခြား advanced capability တွေ
- **[Memory Management](../02-memory/)** - Conversation history နဲ့ context ကို စီမံခြင်း
- **[Slash Commands](../01-slash-commands/)** - User က ခေါ်သုံးတဲ့ shortcut တွေ
- **[Hooks](../06-hooks/)** - Event အခြေခံ automation
- **[Plugins](../07-plugins/)** - စုစည်းထားတဲ့ extension package တွေ

<a id="additional-resources"></a>

## ထပ်ဆောင်း Resource တွေ

- [တရားဝင် Checkpointing Documentation](https://code.claude.com/docs/en/checkpointing)
- [Advanced Features လမ်းညွှန်](../09-advanced-features/) - Extended thinking နဲ့ တခြား capability တွေ

<a id="summary"></a>

## အနှစ်ချုပ်

Checkpoint တွေဆိုတာ အလုပ်ပျောက်မှာ မကြောက်ဘဲ နည်းလမ်းအမျိုးမျိုးကို ဘေးကင်းကင်း စမ်းကြည့်နိုင်အောင် လုပ်ပေးတဲ့ Claude Code ရဲ့ အလိုအလျောက် feature တစ်ခု ဖြစ်ပါတယ်။ User prompt တိုင်းက checkpoint အသစ်တစ်ခုကို အလိုအလျောက် ဖန်တီးလို့ session ထဲက အရင်အချိန် ဘယ်နေရာကိုမဆို rewind လုပ်နိုင်ပါတယ်။

အဓိက အကျိုးကျေးဇူးတွေ:
- နည်းလမ်းအမျိုးမျိုးကို မကြောက်မရွံ့ စမ်းသပ်နိုင်ပါတယ်
- အမှားတွေကနေ မြန်မြန် ပြန်ကောင်းအောင် လုပ်နိုင်ပါတယ်
- Solution အမျိုးမျိုးကို ဘေးချင်းယှဉ် နှိုင်းယှဉ်နိုင်ပါတယ်
- Version control system တွေနဲ့ ဘေးကင်းကင်း ပေါင်းစပ်နိုင်ပါတယ်

မှတ်ထားပါ: checkpoint တွေက git အစား မဟုတ်ပါဘူး။ မြန်မြန်ဆန်ဆန် စမ်းသပ်ဖို့ checkpoint တွေကို သုံးပြီး အမြဲတမ်း code ပြောင်းလဲမှုတွေအတွက် git ကို သုံးပါ။

---

**Last Updated**: November 12, 2026
**Claude Code Version**: 2.1.322
**Sources**:
- https://code.claude.com/docs/en/checkpointing
- https://code.claude.com/docs/en/settings
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/claude-directory
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/checkpointing#bash-command-changes-not-tracked
- https://code.claude.com/docs/en/checkpointing#subagent-edits-not-restored
- https://code.claude.com/docs/en/checkpointing#rewound-messages-can-return-if-you-exit-before-your-next-prompt
- https://code.claude.com/docs/en/checkpointing#external-changes-not-tracked
- https://code.claude.com/docs/en/changelog#2-1-311
- https://code.claude.com/docs/en/checkpointing#rewind-and-summarize
- https://code.claude.com/docs/en/errors#no-files-were-restored
- https://code.claude.com/docs/en/changelog#2-1-319
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
