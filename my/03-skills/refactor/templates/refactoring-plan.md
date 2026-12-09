<!-- i18n-source: 03-skills/refactor/templates/refactoring-plan.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Refactoring Plan Template

သင့်ရဲ့ refactoring လုပ်ငန်းကို မှတ်တမ်းတင်ပြီး ခြေရာခံဖို့ ဒီ template ကို သုံးပါ။

---

<a id="project-information"></a>

## Project အချက်အလက်

| Field | Value |
|-------|-------|
| **Project/Module** | [Project နာမည်] |
| **Target File တွေ** | [Refactor လုပ်မယ့် file စာရင်း] |
| **ဖန်တီးတဲ့ရက်** | [ရက်စွဲ] |
| **ရေးသူ** | [နာမည်] |
| **အခြေအနေ** | Draft / Review လုပ်နေဆဲ / ခွင့်ပြုပြီး / လုပ်ဆောင်နေဆဲ / ပြီးဆုံးပြီ |

---

<a id="executive-summary"></a>

## အနှစ်ချုပ်

<a id="goals"></a>

### ရည်မှန်းချက်တွေ
- [ ] [အဓိက ရည်မှန်းချက်: ဥပမာ payment processing ကို ဖတ်ရလွယ်အောင် လုပ်ပါ]
- [ ] [ဒုတိယ ရည်မှန်းချက်: ဥပမာ code duplication ကို လျှော့ပါ]
- [ ] [တတိယ ရည်မှန်းချက်: ဥပမာ test လုပ်ရလွယ်အောင် လုပ်ပါ]

<a id="constraints"></a>

### ကန့်သတ်ချက်တွေ
- [ ] [ကန့်သတ်ချက် 1: ဥပမာ public API ကို မပြောင်းရပါ]
- [ ] [ကန့်သတ်ချက် 2: ဥပမာ backward compatibility ကို မဖြစ်မနေ ထိန်းထားရပါမယ်]
- [ ] [ကန့်သတ်ချက် 3: ဥပမာ database schema ကို မပြောင်းရပါ]

<a id="risk-level"></a>

### အန္တရာယ်အဆင့်
- [ ] Low - ပြောင်းလဲမှု အနည်းငယ်၊ test ကောင်းကောင်း ရှိပြီးသား code
- [ ] Medium - ပြောင်းလဲမှု အလယ်အလတ်၊ အန္တရာယ် အနည်းငယ်
- [ ] High - ပြောင်းလဲမှု သိသိသာသာ၊ ဂရုတစိုက် အာရုံစိုက်ဖို့ လိုတယ်

---

<a id="pre-refactoring-checklist"></a>

## Refactoring မလုပ်ခင် Checklist

<a id="test-coverage-assessment"></a>

### Test Coverage အကဲဖြတ်ခြင်း

| Metric | လက်ရှိ | Target | အခြေအနေ |
|--------|---------|--------|--------|
| Unit Test Coverage | __%  | ≥80% | |
| Integration Test တွေ | ရှိ/မရှိ | ရှိ | |
| Test အားလုံး Pass ဖြစ်ခြင်း | ဟုတ်/မဟုတ် | ဟုတ် | |

<a id="required-before-starting"></a>

### မစခင် လိုအပ်တာတွေ
- [ ] Test အားလုံး pass ဖြစ်တယ်
- [ ] Code ကို review လုပ်ပြီး နားလည်ပြီ
- [ ] Backup/version control ရှိပြီ
- [ ] User ခွင့်ပြုချက် ရပြီ

---

<a id="identified-code-smells"></a>

## တွေ့ရှိထားတဲ့ Code Smell တွေ

<a id="summary"></a>

### အနှစ်ချုပ်

| # | Smell | တည်နေရာ | ပြင်းထန်မှု | ဦးစားပေးအဆင့် |
|---|-------|----------|----------|----------|
| 1 | [ဥပမာ Long Method] | [file:line] | High | P1 |
| 2 | [ဥပမာ Duplicate Code] | [file:line] | Medium | P2 |
| 3 | [ဥပမာ Feature Envy] | [file:line] | Low | P3 |

<a id="detailed-analysis"></a>

### အသေးစိတ် ခွဲခြမ်းစိတ်ဖြာချက်

<a id="smell-1-name"></a>

#### Smell #1: [နာမည်]

**တည်နေရာ**: `path/to/file.js:45-120`

**ဖော်ပြချက်**: [ပြဿနာရဲ့ အသေးစိတ် ဖော်ပြချက်]

**အကျိုးသက်ရောက်မှု**:
- [အကျိုးသက်ရောက်မှု 1]
- [အကျိုးသက်ရောက်မှု 2]

**အဆိုပြုထားတဲ့ ဖြေရှင်းနည်း**: [ဘယ်လိုပြင်မလဲ အကျဉ်းချုပ်]

---

<a id="refactoring-phases"></a>

## Refactoring Phase တွေ

<a id="phase-a-quick-wins-low-risk"></a>

### Phase A: Quick Win တွေ (အန္တရာယ်နည်း)

**ရည်မှန်းချက်**: ချက်ချင်း တန်ဖိုးရတဲ့ ရိုးရှင်းတဲ့ တိုးတက်မှုတွေ

**ခန့်မှန်း ပြောင်းလဲမှု**: [File X ခု၊ method Y ခု]

**User ခွင့်ပြုချက် လိုသလား**: လို / မလို

| # | Task | File | Refactoring | အခြေအနေ |
|---|------|------|-------------|--------|
| A1 | Variable `x` ကို `userCount` လို့ နာမည်ပြောင်းပါ | utils.js:15 | Rename Variable | [ ] |
| A2 | မသုံးတဲ့ `oldHandler()` ကို ဖယ်ရှားပါ | api.js:89 | Remove Dead Code | [ ] |
| A3 | ထပ်နေတဲ့ validation ကို extract လုပ်ပါ | form.js:23,67 | Extract Method | [ ] |

**Rollback Plan**: Commit A1-A3 ကို revert လုပ်ပါ

---

<a id="phase-b-structural-improvements-medium-risk"></a>

### Phase B: ဖွဲ့စည်းပုံ တိုးတက်မှုတွေ (အန္တရာယ် အလယ်အလတ်)

**ရည်မှန်းချက်**: Code ရဲ့ စီစဉ်ပုံနဲ့ ရှင်းလင်းမှုကို တိုးတက်အောင် လုပ်ပါ

**ခန့်မှန်း ပြောင်းလဲမှု**: [File X ခု၊ method Y ခု]

**User ခွင့်ပြုချက် လိုသလား**: လို

**Dependency တွေ**: Phase A ပြီးဆုံးထားဖို့ မဖြစ်မနေ လိုပါတယ်

| # | Task | File | Refactoring | အခြေအနေ |
|---|------|------|-------------|--------|
| B1 | ရှည်လျားတဲ့ method ကနေ `calculatePrice()` ကို extract လုပ်ပါ | order.js:45 | Extract Method | [ ] |
| B2 | `OrderDetails` parameter object ကို မိတ်ဆက်ပါ | order.js:12 | Introduce Parameter Object | [ ] |
| B3 | `formatAddress()` ကို Address class ဆီ ရွှေ့ပါ | customer.js:78 | Move Method | [ ] |

**Rollback Plan**: Phase A ပြီးပြီးချင်း commit ကို ပြန်သွားပါ

---

<a id="phase-c-architectural-changes-higher-risk"></a>

### Phase C: Architecture ပြောင်းလဲမှုတွေ (အန္တရာယ် ပိုမြင့်)

**ရည်မှန်းချက်**: ပိုနက်ရှိုင်းတဲ့ ဖွဲ့စည်းပုံ ပြဿနာတွေကို ဖြေရှင်းပါ

**ခန့်မှန်း ပြောင်းလဲမှု**: [File X ခု၊ method Y ခု]

**User ခွင့်ပြုချက် လိုသလား**: လို

**Dependency တွေ**: Phase A နဲ့ B ပြီးဆုံးထားဖို့ မဖြစ်မနေ လိုပါတယ်

| # | Task | File | Refactoring | အခြေအနေ |
|---|------|------|-------------|--------|
| C1 | Price switch ကို polymorphism နဲ့ အစားထိုးပါ | pricing.js:30 | Replace Conditional with Polymorphism | [ ] |
| C2 | `NotificationService` class ကို extract လုပ်ပါ | user.js:100 | Extract Class | [ ] |

**Rollback Plan**: Phase B ပြီးပြီးချင်း commit ကို ပြန်သွားပါ

---

<a id="detailed-refactoring-steps"></a>

## အသေးစိတ် Refactoring အဆင့်တွေ

<a id="task-id-task-name"></a>

### Task [ID]: [Task နာမည်]

**ဖြေရှင်းမယ့် Smell**: [Smell နာမည်]

**Refactoring နည်းလမ်း**: [နည်းလမ်း နာမည်]

**အန္တရာယ်အဆင့်**: Low / Medium / High

#### Context

**မပြောင်းခင်** (လက်ရှိ အခြေအနေ):
```javascript
// လက်ရှိ code ကို ဒီမှာ paste လုပ်ပါ
```

**ပြောင်းပြီးနောက်** (မျှော်မှန်းထားတဲ့ အခြေအနေ):
```javascript
// မျှော်မှန်းထားတဲ့ code ကို ဒီမှာ paste လုပ်ပါ
```

<a id="step-by-step-mechanics"></a>

#### တစ်ဆင့်ချင်း Mechanics

1. [ ] **အဆင့် 1**: [ဖော်ပြချက်]
   - Test: ဒီအဆင့်ပြီးရင် test တွေကို run ပါ
   - မျှော်မှန်းချက်: Test အားလုံး pass ဖြစ်ရပါမယ်

2. [ ] **အဆင့် 2**: [ဖော်ပြချက်]
   - Test: ဒီအဆင့်ပြီးရင် test တွေကို run ပါ
   - မျှော်မှန်းချက်: Test အားလုံး pass ဖြစ်ရပါမယ်

3. [ ] **အဆင့် 3**: [ဖော်ပြချက်]
   - Test: ဒီအဆင့်ပြီးရင် test တွေကို run ပါ
   - မျှော်မှန်းချက်: Test အားလုံး pass ဖြစ်ရပါမယ်

<a id="verification"></a>

#### စစ်ဆေးခြင်း

- [ ] Test အားလုံး pass ဖြစ်တယ်
- [ ] Behavior မပြောင်းဘူး
- [ ] Code က compile ဖြစ်တယ်
- [ ] Warning အသစ် မရှိဘူး

#### Commit Message
```
refactor: [Describe the refactoring]
```

---

<a id="progress-tracking"></a>

## တိုးတက်မှု ခြေရာခံခြင်း

<a id="phase-status"></a>

### Phase အခြေအနေ

| Phase | အခြေအနေ | စတဲ့ရက် | ပြီးတဲ့ရက် | Test တွေ Pass ဖြစ်လား |
|-------|--------|---------|-----------|---------------|
| A | မစရသေး / လုပ်ဆောင်နေဆဲ / ပြီးပြီ | | | |
| B | မစရသေး / လုပ်ဆောင်နေဆဲ / ပြီးပြီ | | | |
| C | မစရသေး / လုပ်ဆောင်နေဆဲ / ပြီးပြီ | | | |

<a id="issues-encountered"></a>

### ကြုံတွေ့ခဲ့တဲ့ ပြဿနာတွေ

| # | ပြဿနာ | ဖြေရှင်းချက် | အခြေအနေ |
|---|-------|------------|--------|
| 1 | [ဖော်ပြချက်] | [ဘယ်လို ဖြေရှင်းခဲ့လဲ] | ဖွင့်ထားဆဲ / ဖြေရှင်းပြီး |

---

<a id="metrics-comparison"></a>

## Metric နှိုင်းယှဉ်ခြင်း

<a id="before-refactoring"></a>

### Refactoring မလုပ်ခင်

| Metric | File 1 | File 2 | စုစုပေါင်း |
|--------|--------|--------|-------|
| Code Line အရေအတွက် | | | |
| Cyclomatic Complexity | | | |
| Maintainability Index | | | |
| Method အရေအတွက် | | | |
| ပျမ်းမျှ Method အရှည် | | | |

<a id="after-refactoring"></a>

### Refactoring လုပ်ပြီးနောက်

| Metric | File 1 | File 2 | စုစုပေါင်း | ပြောင်းလဲမှု |
|--------|--------|--------|-------|--------|
| Code Line အရေအတွက် | | | | |
| Cyclomatic Complexity | | | | |
| Maintainability Index | | | | |
| Method အရေအတွက် | | | | |
| ပျမ်းမျှ Method အရှည် | | | | |

---

<a id="post-refactoring-checklist"></a>

## Refactoring ပြီးနောက် Checklist

- [ ] Test အားလုံး pass ဖြစ်တယ်
- [ ] Warning ဒါမှမဟုတ် error အသစ် မရှိဘူး
- [ ] Code က အောင်မြင်စွာ compile ဖြစ်တယ်
- [ ] လက်နဲ့ စစ်ဆေးမှု ပြီးပြီ
- [ ] Documentation ကို update လုပ်ပြီး (လိုအပ်ရင်)
- [ ] Code ကို review လုပ်ပြီး
- [ ] Metric တွေ တိုးတက်လာတယ်
- [ ] User ရဲ့ နောက်ဆုံး အတည်ပြုချက် ရပြီ

---

<a id="lessons-learned"></a>

## သင်ခန်းစာတွေ

<a id="what-went-well"></a>

### ကောင်းကောင်း အဆင်ပြေခဲ့တာတွေ
- [အချက် 1]
- [အချက် 2]

<a id="what-could-be-improved"></a>

### ပိုကောင်းအောင် လုပ်နိုင်တာတွေ
- [အချက် 1]
- [အချက် 2]

<a id="recommendations-for-future"></a>

### နောင်အတွက် အကြံပြုချက်တွေ
- [အချက် 1]
- [အချက် 2]

---

<a id="approvals"></a>

## ခွင့်ပြုချက်တွေ

| တာဝန် | နာမည် | ရက်စွဲ | လက်မှတ် |
|------|------|------|-----------|
| Plan ရေးသူ | | | |
| Technical Lead | | | |
| Product Owner | | | |

---

<a id="appendix"></a>

## နောက်ဆက်တွဲ

<a id="a-related-documentation"></a>

### A. ဆက်စပ် Documentation
- [ဆက်စပ် doc တွေဆီ link]

<a id="b-reference-materials"></a>

### B. ကိုးကားစရာ
- [Code smells catalog ဆီ link]
- [Refactoring catalog ဆီ link]

<a id="c-tools-used"></a>

### C. သုံးခဲ့တဲ့ Tool တွေ
- [Testing framework]
- [Linting tool တွေ]
- [Complexity analysis tool တွေ]

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
