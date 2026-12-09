---
name: blog-draft
description: Draft a blog post from ideas and resources. Use when users want to write a blog post, create content from research, or draft articles. Guides through research, brainstorming, outlining, and iterative drafting with version control.
---
<!-- i18n-source: 03-skills/blog-draft/SKILL.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

## User Input

```text
$ARGUMENTS
```

ရှေ့မဆက်ခင် user input ကို **မဖြစ်မနေ** ထည့်စဉ်းစားရပါမယ်။ User က အောက်ပါတွေကို ပေးသင့်ပါတယ်:
- **Idea/Topic**: Blog post ရဲ့ အဓိက concept ဒါမှမဟုတ် theme
- **Resources**: သုတေသနလုပ်ဖို့ URL၊ file ဒါမှမဟုတ် reference တွေ (မထည့်လည်းရပေမယ့် ထည့်ဖို့ အကြံပြုပါတယ်)
- **Target audience**: Blog post က ဘယ်သူတွေအတွက်လဲ (မထည့်လည်းရပါတယ်)
- **Tone/Style**: Formal၊ casual၊ technical စသဖြင့် (မထည့်လည်းရပါတယ်)

**အရေးကြီး**: User က **ရှိပြီးသား blog post** တစ်ခုကို update လုပ်ခိုင်းနေတာဆိုရင် အဆင့် 0-8 ကို ကျော်ပြီး **အဆင့် 9** ကနေ တိုက်ရိုက် စပါ။ ရှိပြီးသား draft file(s) ကို အရင်ဖတ်ပြီးမှ iteration လုပ်ငန်းစဉ်ကို ဆက်လုပ်ပါ။

<a id="execution-flow"></a>

## လုပ်ဆောင်ပုံ အဆင့်ဆင့်

ဒီအဆင့်တွေကို အစဉ်လိုက် လုပ်ပါ။ **အဆင့်တွေကို မကျော်ပါနဲ့။ User ခွင့်ပြုချက် လိုတယ်လို့ ဖော်ပြထားတဲ့နေရာမှာ ခွင့်ပြုချက်မရဘဲ ရှေ့မဆက်ပါနဲ့။**

<a id="step-0-create-project-folder"></a>

### အဆင့် 0: Project Folder ဖန်တီးပါ

1. `YYYY-MM-DD-short-topic-name` format နဲ့ folder နာမည်တစ်ခု ထုတ်ပါ
   - ဒီနေ့ရက်စွဲကို သုံးပါ
   - Topic ကနေ URL-friendly ဖြစ်တဲ့ slug တိုတိုတစ်ခု ဖန်တီးပါ (စာလုံးအသေး၊ hyphen၊ အများဆုံး စကားလုံး 5 လုံး)

2. Folder structure ကို ဖန်တီးပါ:
   ```
   blog-posts/
   └── YYYY-MM-DD-short-topic-name/
       └── resources/
   ```

3. ရှေ့မဆက်ခင် folder ဖန်တီးပြီးကြောင်း user ကို အတည်ပြုပါ။

<a id="step-1-research--resource-collection"></a>

### အဆင့် 1: သုတေသနနဲ့ Resource စုဆောင်းခြင်း

1. Blog post directory ထဲမှာ `resources/` subfolder ကို ဖန်တီးပါ

2. ပေးထားတဲ့ resource တစ်ခုချင်းစီအတွက်:
   - **URL တွေ**: Fetch လုပ်ပြီး အဓိက အချက်အလက်တွေကို `resources/` ထဲမှာ markdown file အဖြစ် သိမ်းပါ
   - **File တွေ**: ဖတ်ပြီး `resources/` ထဲမှာ အနှစ်ချုပ်ပါ
   - **Topic တွေ**: နောက်ဆုံးရ အချက်အလက်တွေ စုဖို့ web search ကို သုံးပါ

3. Resource တစ်ခုချင်းစီအတွက် `resources/` ထဲမှာ summary file တစ်ခု ဖန်တီးပါ:
   - `resources/source-1-[short-name].md`
   - `resources/source-2-[short-name].md`
   - စသဖြင့်

4. Summary တစ်ခုချင်းစီမှာ ဒါတွေ ပါသင့်ပါတယ်:
   ```markdown
   # Source: [Title/URL]

   ## Key Points
   - Point 1
   - Point 2

   ## Relevant Quotes/Data
   - Quote or statistic 1
   - Quote or statistic 2

   ## How This Relates to Topic
   Brief explanation of relevance
   ```

5. သုတေသန အနှစ်ချုပ်ကို user ကို ပြပါ။

<a id="step-2-brainstorm--clarify"></a>

### အဆင့် 2: Brainstorm လုပ်ပြီး ရှင်းအောင်မေးပါ

1. Idea နဲ့ သုတေသနလုပ်ထားတဲ့ resource တွေအပေါ် အခြေခံပြီး ဒါတွေကို ပြပါ:
   - သုတေသနကနေ တွေ့ရတဲ့ **အဓိက theme တွေ**
   - Blog post အတွက် **ဖြစ်နိုင်တဲ့ ရှုထောင့်တွေ**
   - ထည့်ရေးသင့်တဲ့ **အဓိက အချက်တွေ**
   - ရှင်းအောင် မေးဖို့လိုတဲ့ အချက်အလက် **ကွက်လပ်တွေ**

2. ရှင်းအောင် မေးခွန်းတွေ မေးပါ:
   - စာဖတ်သူတွေ အဓိက ဘာကို မှတ်သွားစေချင်လဲ?
   - သုတေသနထဲက ဘယ်အချက်တွေကို အထူးအလေးပေးချင်လဲ?
   - ရည်မှန်းထားတဲ့ အရှည်က ဘယ်လောက်လဲ? (တို: စကားလုံး 500-800၊ အလယ်အလတ်: 1000-1500၊ ရှည်: 2000+)
   - ချန်ထားချင်တဲ့ အချက်တွေ ရှိလား?

3. **ရှေ့မဆက်ခင် user ရဲ့ အဖြေကို စောင့်ပါ။**

<a id="step-3-propose-outline"></a>

### အဆင့် 3: Outline အဆိုပြုပါ

1. အောက်ပါတွေ ပါတဲ့ structured outline တစ်ခု ဖန်တီးပါ:

   ```markdown
   # Blog Post Outline: [Title]

   ## Meta Information
   - **Target Audience**: [who]
   - **Tone**: [style]
   - **Target Length**: [word count]
   - **Main Takeaway**: [key message]

   ## Proposed Structure

   ### Hook/Introduction
   - Opening hook idea
   - Context setting
   - Thesis statement

   ### Section 1: [Title]
   - Key point A
   - Key point B
   - Supporting evidence from [source]

   ### Section 2: [Title]
   - Key point A
   - Key point B

   [Continue for all sections...]

   ### Conclusion
   - Summary of key points
   - Call to action or final thought

   ## Sources to Cite
   - Source 1
   - Source 2
   ```

2. Outline ကို user ကို ပြပြီး **အတည်ပြုချက် ဒါမှမဟုတ် ပြင်ဆင်ချက်ကို မေးပါ**။

<a id="step-4-save-approved-outline"></a>

### အဆင့် 4: အတည်ပြုထားတဲ့ Outline ကို သိမ်းပါ

1. User က outline ကို အတည်ပြုပြီးတာနဲ့ blog post folder ထဲမှာ `OUTLINE.md` အဖြစ် သိမ်းပါ။

2. Outline ကို သိမ်းပြီးကြောင်း အတည်ပြုပါ။

<a id="step-5-commit-outline-if-in-git-repo"></a>

### အဆင့် 5: Outline ကို Commit လုပ်ပါ (git repo ထဲမှာဆိုရင်)

1. လက်ရှိ directory က git repository ဟုတ်မဟုတ် စစ်ပါ။

2. ဟုတ်ရင်:
   - File အသစ်တွေကို stage လုပ်ပါ: blog post folder၊ resources နဲ့ OUTLINE.md
   - ဒီ message နဲ့ commit လုပ်ပါ: `docs: Add outline for blog post - [topic-name]`
   - Remote ကို push လုပ်ပါ

3. Git repo မဟုတ်ရင် ဒီအဆင့်ကို ကျော်ပြီး user ကို အသိပေးပါ။

<a id="step-6-write-draft"></a>

### အဆင့် 6: Draft ရေးပါ

1. အတည်ပြုထားတဲ့ outline အပေါ် အခြေခံပြီး blog post draft အပြည့်အစုံကို ရေးပါ။

2. OUTLINE.md ထဲက structure ကို အတိအကျ လိုက်နာပါ။

3. ဒါတွေ ထည့်ပါ:
   - Hook ပါတဲ့ စိတ်ဝင်စားစရာ နိဒါန်း
   - ရှင်းလင်းတဲ့ section header တွေ
   - သုတေသနကနေ ထောက်ခံချက်နဲ့ ဥပမာတွေ
   - Section တွေကြား ချောချောမွေ့မွေ့ ကူးပြောင်းမှု
   - Takeaway ပါတဲ့ ခိုင်မာတဲ့ နိဂုံး
   - **Citation တွေ**: နှိုင်းယှဉ်ချက်၊ စာရင်းအင်း၊ data point နဲ့ အချက်အလက်ဆိုင်ရာ ပြောဆိုချက် အားလုံးမှာ မူရင်း source ကို **မဖြစ်မနေ** ကိုးကားရပါမယ်

4. Draft ကို blog post folder ထဲမှာ `draft-v0.1.md` အဖြစ် သိမ်းပါ။

5. Format:
   ```markdown
   # [Blog Post Title]

   *[Optional: subtitle or tagline]*

   [Full content with inline citations...]

   ---

   ## References
   - [1] Source 1 Title - URL or Citation
   - [2] Source 2 Title - URL or Citation
   - [3] Source 3 Title - URL or Citation
   ```

6. **Citation လိုအပ်ချက်တွေ**:
   - Data point၊ စာရင်းအင်း ဒါမှမဟုတ် နှိုင်းယှဉ်ချက်တိုင်းမှာ inline citation **မဖြစ်မနေ** ပါရပါမယ်
   - [1]၊ [2] စတဲ့ နံပါတ်တပ် reference ဒါမှမဟုတ် [Source Name] လို နာမည်တပ် citation တွေကို သုံးပါ
   - Citation တွေကို အဆုံးက References section နဲ့ ချိတ်ပါ
   - ဥပမာ: "Studies show that 65% of developers prefer TypeScript [1]"
   - ဥပမာ: "React outperforms Vue in rendering speed by 20% [React Benchmarks 2024]"

<a id="step-7-commit-draft-if-in-git-repo"></a>

### အဆင့် 7: Draft ကို Commit လုပ်ပါ (git repo ထဲမှာဆိုရင်)

1. Git repository ထဲမှာ ဟုတ်မဟုတ် စစ်ပါ။

2. ဟုတ်ရင်:
   - Draft file ကို stage လုပ်ပါ
   - ဒီ message နဲ့ commit လုပ်ပါ: `docs: Add draft v0.1 for blog post - [topic-name]`
   - Remote ကို push လုပ်ပါ

3. Git repo မဟုတ်ရင် ကျော်ပြီး user ကို အသိပေးပါ။

<a id="step-8-present-draft-for-review"></a>

### အဆင့် 8: Review အတွက် Draft ကို ပြပါ

1. Draft content ကို user ကို ပြပါ။

2. Feedback မေးပါ:
   - ယေဘုယျ သဘောထား ဘယ်လိုလဲ?
   - ချဲ့ဖို့ ဒါမှမဟုတ် လျှော့ဖို့ လိုတဲ့ section တွေ ရှိလား?
   - Tone ညှိဖို့ လိုလား?
   - ကျန်နေတဲ့ အချက်အလက် ရှိလား?
   - တိကျတဲ့ ပြင်ဆင်ချက် ဒါမှမဟုတ် ပြန်ရေးစရာ ရှိလား?

3. **User ရဲ့ အဖြေကို စောင့်ပါ။**

<a id="step-9-iterate-or-finalize"></a>

### အဆင့် 9: ထပ်ပြင်ပါ ဒါမှမဟုတ် အပြီးသတ်ပါ

**User က ပြောင်းလဲမှုတွေ တောင်းရင်:**
1. တောင်းထားတဲ့ ပြင်ဆင်ချက် အားလုံးကို မှတ်ထားပါ
2. အောက်ပါ ညှိချက်တွေနဲ့ အဆင့် 6 ကို ပြန်သွားပါ:
   - Version နံပါတ်ကို တိုးပါ (v0.2၊ v0.3 စသဖြင့်)
   - Feedback အားလုံးကို ထည့်သွင်းပါ
   - `draft-v[X.Y].md` အဖြစ် သိမ်းပါ
   - အဆင့် 7-8 ကို ထပ်လုပ်ပါ

**User က အတည်ပြုရင်:**
1. နောက်ဆုံး draft version ကို အတည်ပြုပါ
2. User က တောင်းရင် `final.md` လို့ နာမည်ပြောင်းပါ (မလုပ်လည်းရပါတယ်)
3. Blog post ဖန်တီးခဲ့တဲ့ လုပ်ငန်းစဉ်ကို အနှစ်ချုပ်ပါ:
   - ဖန်တီးခဲ့တဲ့ version စုစုပေါင်း
   - Version တွေကြား အဓိက ပြောင်းလဲမှုတွေ
   - နောက်ဆုံး စကားလုံးအရေအတွက်
   - ဖန်တီးခဲ့တဲ့ file တွေ

<a id="version-tracking"></a>

## Version ခြေရာခံခြင်း

Draft အားလုံးကို version တိုးပြီး သိမ်းထားပါတယ်:
- `draft-v0.1.md` - ပထမ draft
- `draft-v0.2.md` - ပထမအကြိမ် feedback ပြီးနောက်
- `draft-v0.3.md` - ဒုတိယအကြိမ် feedback ပြီးနောက်
- စသဖြင့်

ဒါကြောင့် blog post ဘယ်လို ပြောင်းလဲလာလဲ ခြေရာခံနိုင်ပြီး လိုအပ်ရင် ပြန်ပြောင်းနိုင်ပါတယ်။

<a id="output-files-structure"></a>

## Output File Structure

```
blog-posts/
└── YYYY-MM-DD-topic-name/
    ├── resources/
    │   ├── source-1-name.md
    │   ├── source-2-name.md
    │   └── ...
    ├── OUTLINE.md
    ├── draft-v0.1.md
    ├── draft-v0.2.md (if iterations)
    └── draft-v0.3.md (if more iterations)
```

<a id="tips-for-quality"></a>

## အရည်အသွေးအတွက် အကြံပြုချက်တွေ

- **Hook**: မေးခွန်း၊ အံ့ဩစရာ အချက်အလက် ဒါမှမဟုတ် ကိုယ်ချင်းစာနိုင်တဲ့ အခြေအနေနဲ့ စပါ
- **Flow**: စာပိုဒ်တစ်ခုချင်းစီက နောက်စာပိုဒ်နဲ့ ဆက်စပ်နေသင့်ပါတယ်
- **Evidence**: ပြောဆိုချက်တွေကို သုတေသနက data နဲ့ ထောက်ခံပါ
- **Citation တွေ**: ဒါတွေအတွက် source ကို **အမြဲ** ကိုးကားပါ:
  - စာရင်းအင်းနဲ့ data point အားလုံး (ဥပမာ "According to [Source], 75% of...")
  - Product၊ service ဒါမှမဟုတ် ချဉ်းကပ်ပုံတွေကြား နှိုင်းယှဉ်ချက် (ဥပမာ "X performs 2x faster than Y [Source]")
  - Market trend၊ သုတေသနတွေ့ရှိချက် ဒါမှမဟုတ် benchmark တွေအကြောင်း အချက်အလက်ဆိုင်ရာ ပြောဆိုချက်
  - [Source Name] ဒါမှမဟုတ် [Author, Year] format နဲ့ inline citation တွေ သုံးပါ
- **Voice**: အစအဆုံး tone ကို တစ်သမတ်တည်း ထိန်းပါ
- **Length**: ရည်မှန်းထားတဲ့ စကားလုံးအရေအတွက်ကို လိုက်နာပါ
- **Readability**: စာပိုဒ်တိုတိုတွေ သုံးပြီး သင့်တော်တဲ့နေရာမှာ bullet point တွေ သုံးပါ
- **CTA**: ရှင်းလင်းတဲ့ call-to-action ဒါမှမဟုတ် တွေးစရာ မေးခွန်းတစ်ခုနဲ့ အဆုံးသတ်ပါ

<a id="notes"></a>

## မှတ်ချက်တွေ

- သတ်မှတ်ထားတဲ့ checkpoint တွေမှာ user ခွင့်ပြုချက်ကို အမြဲစောင့်ပါ
- မှတ်တမ်းအတွက် draft version အားလုံးကို ထိန်းသိမ်းထားပါ
- URL တွေ ပေးထားရင် နောက်ဆုံးရ အချက်အလက်အတွက် web search ကို သုံးပါ
- Resource မလုံလောက်ရင် user ဆီက ထပ်တောင်းပါ ဒါမှမဟုတ် ထပ်ဆောင်း သုတေသန အကြံပြုပါ
- Target audience (technical၊ general၊ business စသဖြင့်) ပေါ်မူတည်ပြီး tone ကို ညှိပါ

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
