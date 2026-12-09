---
name: refactor
description: Systematic code refactoring based on Martin Fowler's methodology. Use when users ask to refactor code, improve code structure, reduce technical debt, clean up legacy code, eliminate code smells, or improve code maintainability. This skill guides through a phased approach with research, planning, and safe incremental implementation.
---
<!-- i18n-source: 03-skills/refactor/SKILL.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Code Refactoring Skill

Martin Fowler ရဲ့ *Refactoring: Improving the Design of Existing Code* (2nd Edition) ကို အခြေခံထားတဲ့ စနစ်တကျ code refactor လုပ်နည်း ဖြစ်ပါတယ်။ ဒီ skill က test တွေ ကျောထောက်နောက်ခံပေးထားတဲ့ ဘေးကင်းပြီး တစ်ဆင့်ချင်း လုပ်တဲ့ ပြောင်းလဲမှုတွေကို အလေးထားပါတယ်။

> "Refactoring ဆိုတာ code ရဲ့ ပြင်ပ behavior ကို မပြောင်းဘဲ အတွင်းပိုင်းဖွဲ့စည်းပုံကို ပိုကောင်းအောင် software system တစ်ခုကို ပြောင်းလဲတဲ့ လုပ်ငန်းစဉ် ဖြစ်ပါတယ်။" — Martin Fowler

<a id="core-principles"></a>

## အခြေခံမူတွေ

1. **Behavior ကို ထိန်းထားခြင်း**: ပြင်ပ behavior မပြောင်းရပါဘူး
2. **အဆင့်သေးသေးလေးတွေ**: Test လုပ်လို့ရတဲ့ ပြောင်းလဲမှု သေးသေးလေးတွေပဲ လုပ်ပါ
3. **Test-Driven**: Test တွေက ဘေးကင်းရေး ပိုက်ကွန် ဖြစ်ပါတယ်
4. **အဆက်မပြတ်**: Refactoring က တစ်ကြိမ်တည်း လုပ်တာ မဟုတ်ဘဲ အမြဲဆက်လုပ်နေရတာ ဖြစ်ပါတယ်
5. **ပူးပေါင်းဆောင်ရွက်ခြင်း**: Phase တိုင်းမှာ user ရဲ့ ခွင့်ပြုချက် လိုပါတယ်

<a id="workflow-overview"></a>

## Workflow အကျဉ်းချုပ်

```
Phase 1: Research & Analysis
    ↓
Phase 2: Test Coverage Assessment
    ↓
Phase 3: Code Smell Identification
    ↓
Phase 4: Refactoring Plan Creation
    ↓
Phase 5: Incremental Implementation
    ↓
Phase 6: Review & Iteration
```

---

<a id="phase-1-research--analysis"></a>

## Phase 1: သုတေသနနဲ့ ခွဲခြမ်းစိတ်ဖြာခြင်း

<a id="objectives"></a>

### ရည်မှန်းချက်တွေ
- Codebase ရဲ့ ဖွဲ့စည်းပုံနဲ့ ရည်ရွယ်ချက်ကို နားလည်ပါ
- Refactoring ရဲ့ scope ကို သတ်မှတ်ပါ
- Business requirement တွေနဲ့ ပတ်သက်တဲ့ context ကို စုဆောင်းပါ

<a id="questions-to-ask-user"></a>

### User ကို မေးရမယ့် မေးခွန်းတွေ
မစခင် ဒါတွေကို ရှင်းအောင်မေးပါ:

1. **Scope**: ဘယ် file/module/function တွေကို refactor လုပ်ဖို့ လိုသလဲ?
2. **ရည်မှန်းချက်**: ဘယ်ပြဿနာတွေကို ဖြေရှင်းချင်တာလဲ? (ဖတ်ရလွယ်မှု၊ performance၊ ထိန်းသိမ်းရလွယ်မှု)
3. **ကန့်သတ်ချက်**: မပြောင်းရမယ့် နေရာတွေ ရှိသလား?
4. **အချိန်ဖိအား**: ဒါက တခြားအလုပ်တွေကို ပိတ်ဆို့နေသလား?
5. **Test အခြေအနေ**: Test တွေ ရှိသလား? Pass ဖြစ်နေသလား?

<a id="actions"></a>

### လုပ်ရမယ့်အရာတွေ
- [ ] Target code ကို ဖတ်ပြီး နားလည်ပါ
- [ ] Dependency နဲ့ integration တွေကို ရှာဖွေပါ
- [ ] လက်ရှိ architecture ကို မှတ်တမ်းတင်ပါ
- [ ] ရှိနေပြီးသား technical debt အမှတ်အသား (TODO၊ FIXME) တွေကို မှတ်ထားပါ

### Output
တွေ့ရှိချက်တွေကို user ကို တင်ပြပါ:
- Code ဖွဲ့စည်းပုံ အနှစ်ချုပ်
- တွေ့ရှိထားတဲ့ ပြဿနာရှိတဲ့ နေရာတွေ
- ကနဦး အကြံပြုချက်တွေ
- **ဆက်လုပ်ဖို့ ခွင့်ပြုချက် တောင်းပါ**

---

<a id="phase-2-test-coverage-assessment"></a>

## Phase 2: Test Coverage အကဲဖြတ်ခြင်း

<a id="why-tests-matter"></a>

### Test တွေ ဘာကြောင့် အရေးကြီးသလဲ
> "Test မရှိဘဲ refactor လုပ်တာက ထိုင်ခုံခါးပတ် မပတ်ဘဲ ကားမောင်းတာနဲ့ တူပါတယ်။" — Martin Fowler

Test တွေက ဘေးကင်းတဲ့ refactoring ကို ဖြစ်နိုင်စေတဲ့ **အဓိကအချက်** ဖြစ်ပါတယ်။ Test မရှိရင် bug တွေ ဝင်လာနိုင်ပါတယ်။

<a id="assessment-steps"></a>

### အကဲဖြတ်တဲ့ အဆင့်တွေ

1. **ရှိနေပြီးသား test တွေကို စစ်ပါ**
   ```bash
   # Test file တွေကို ရှာပါ
   find . -name "*test*" -o -name "*spec*" | head -20
   ```

2. **ရှိနေပြီးသား test တွေကို run ပါ**
   ```bash
   # JavaScript/TypeScript
   npm test

   # Python
   pytest -v

   # Java
   mvn test
   ```

3. **Coverage ကို စစ်ပါ (ရနိုင်ရင်)**
   ```bash
   # JavaScript
   npm run test:coverage

   # Python
   pytest --cov=.
   ```

<a id="decision-point-ask-user"></a>

### ဆုံးဖြတ်ရမယ့်နေရာ: User ကို မေးပါ

**Test တွေ ရှိပြီး pass ဖြစ်ရင်:**
- Phase 3 ကို ဆက်သွားပါ

**Test တွေ မရှိရင် ဒါမှမဟုတ် မပြည့်စုံရင်:**
ရွေးချယ်စရာတွေကို တင်ပြပါ:
1. Test တွေကို အရင်ရေးပါ (အကြံပြုပါတယ်)
2. Refactor လုပ်ရင်း test တွေကို တဖြည်းဖြည်း ထည့်ပါ
3. Test မပါဘဲ ဆက်လုပ်ပါ (အန္တရာယ်ရှိပါတယ် - user က သိကြောင်း အတည်ပြုဖို့ လိုပါတယ်)

**Test တွေ fail နေရင်:**
- ရပ်ပါ။ Refactor မလုပ်ခင် fail နေတဲ့ test တွေကို ပြင်ပါ
- User ကို မေးပါ: Test တွေကို အရင်ပြင်ရမလား?

<a id="test-writing-guidelines-if-needed"></a>

### Test ရေးတဲ့ လမ်းညွှန်ချက်တွေ (လိုအပ်ရင်)

Refactor လုပ်မယ့် function တစ်ခုချင်းစီအတွက် test တွေက ဒါတွေကို cover လုပ်ကြောင်း သေချာပါစေ:
- Happy path (ပုံမှန်လုပ်ဆောင်ပုံ)
- Edge case တွေ (input အလွတ်၊ null၊ boundary တွေ)
- Error ဖြစ်နိုင်တဲ့ အခြေအနေတွေ (မမှန်တဲ့ input၊ exception တွေ)

"red-green-refactor" cycle ကို သုံးပါ:
1. Fail ဖြစ်တဲ့ test ကို ရေးပါ (red)
2. Pass ဖြစ်အောင် လုပ်ပါ (green)
3. Refactor လုပ်ပါ

---

<a id="phase-3-code-smell-identification"></a>

## Phase 3: Code Smell တွေကို ရှာဖွေခြင်း

<a id="what-are-code-smells"></a>

### Code Smell ဆိုတာ ဘာလဲ?
Code ထဲက ပိုနက်ရှိုင်းတဲ့ ပြဿနာတွေရဲ့ လက္ခဏာတွေ ဖြစ်ပါတယ်။ Bug တွေ မဟုတ်ပေမယ့် code ကို ပိုကောင်းအောင် လုပ်လို့ရကြောင်း ပြတဲ့ အချက်ပြတွေ ဖြစ်ပါတယ်။

<a id="common-code-smells-to-check"></a>

### စစ်ဆေးရမယ့် အဖြစ်များတဲ့ Code Smell တွေ

အပြည့်အစုံ catalog ကို [references/code-smells.md](references/code-smells.md) မှာ ကြည့်ပါ။

<a id="quick-reference"></a>

#### အမြန်ကိုးကားချက်

| Smell | လက္ခဏာ | အကျိုးသက်ရောက်မှု |
|-------|-------|--------|
| **Long Method** | Method တွေက line 30-50 ထက် ကျော်နေတယ် | နားလည်ရ၊ test လုပ်ရ၊ ထိန်းသိမ်းရ ခက်တယ် |
| **Duplicated Code** | Logic တစ်ခုတည်းက နေရာအများကြီးမှာ ရှိနေတယ် | Bug ပြင်ရင် နေရာအများကြီးမှာ ပြင်ရတယ် |
| **Large Class** | တာဝန်အရမ်းများတဲ့ class | Single Responsibility ကို ချိုးဖောက်တယ် |
| **Feature Envy** | Method က တခြား class ရဲ့ data ကို ပိုသုံးတယ် | Encapsulation ညံ့တယ် |
| **Primitive Obsession** | Object အစား primitive တွေကို အလွန်အကျွံ သုံးတယ် | Domain concept တွေ ပျောက်နေတယ် |
| **Long Parameter List** | Parameter 4 ခု ဒါမှမဟုတ် ပိုများတဲ့ method တွေ | မှန်မှန်ကန်ကန် ခေါ်ရ ခက်တယ် |
| **Data Clumps** | Data item တွေက အမြဲအတူတူ ပေါ်နေတယ် | Abstraction ပျောက်နေတယ် |
| **Switch Statements** | ရှုပ်ထွေးတဲ့ switch/if-else ဆက်တွေ | ချဲ့ထွင်ရ ခက်တယ် |
| **Speculative Generality** | "လိုလာရင်" ဆိုပြီး ရေးထားတဲ့ code | မလိုအပ်တဲ့ ရှုပ်ထွေးမှု |
| **Dead Code** | မသုံးတော့တဲ့ code | ရှုပ်ထွေးစေတယ်၊ ထိန်းသိမ်းရတာ ဝန်ပိတယ် |

<a id="analysis-steps"></a>

### ခွဲခြမ်းစိတ်ဖြာတဲ့ အဆင့်တွေ

1. **အလိုအလျောက် ခွဲခြမ်းစိတ်ဖြာခြင်း** (script တွေ ရှိရင်)
   ```bash
   python scripts/detect-smells.py <file>
   ```

2. **လက်နဲ့ Review လုပ်ခြင်း**
   - Code ကို စနစ်တကျ တစ်ဆင့်ချင်း ဖြတ်ကြည့်ပါ
   - Smell တစ်ခုချင်းစီကို တည်နေရာနဲ့ ပြင်းထန်မှုနဲ့အတူ မှတ်ထားပါ
   - အကျိုးသက်ရောက်မှုအလိုက် အမျိုးအစားခွဲပါ (Critical/High/Medium/Low)

3. **ဦးစားပေးအစီအစဉ် သတ်မှတ်ခြင်း**
   ဒီလို smell တွေကို အဓိကထားပါ:
   - လက်ရှိ development ကို ပိတ်ဆို့နေတာတွေ
   - Bug ဒါမှမဟုတ် ရှုပ်ထွေးမှု ဖြစ်စေတာတွေ
   - အပြောင်းအလဲ အများဆုံးဖြစ်တဲ့ code path တွေကို ထိခိုက်တာတွေ

### Output: Smell Report

User ကို တင်ပြပါ:
- တွေ့ရှိထားတဲ့ smell တွေရဲ့ စာရင်းနဲ့ တည်နေရာတွေ
- တစ်ခုချင်းစီရဲ့ ပြင်းထန်မှု အကဲဖြတ်ချက်
- အကြံပြုထားတဲ့ ဦးစားပေးအစီအစဉ်
- **ဦးစားပေးအစီအစဉ်အတွက် ခွင့်ပြုချက် တောင်းပါ**

---

<a id="phase-4-refactoring-plan-creation"></a>

## Phase 4: Refactoring Plan ရေးဆွဲခြင်း

<a id="selecting-refactorings"></a>

### Refactoring တွေကို ရွေးချယ်ခြင်း

Smell တစ်ခုချင်းစီအတွက် catalog ထဲကနေ သင့်တော်တဲ့ refactoring ကို ရွေးပါ။

စာရင်းအပြည့်အစုံကို [references/refactoring-catalog.md](references/refactoring-catalog.md) မှာ ကြည့်ပါ။

<a id="smell-to-refactoring-mapping"></a>

#### Smell နဲ့ Refactoring ချိတ်ဆက်ပုံ

| Code Smell | အကြံပြုထားတဲ့ Refactoring(s) |
|------------|---------------------------|
| Long Method | Extract Method, Replace Temp with Query |
| Duplicated Code | Extract Method, Pull Up Method, Form Template Method |
| Large Class | Extract Class, Extract Subclass |
| Feature Envy | Move Method, Move Field |
| Primitive Obsession | Replace Primitive with Object, Replace Type Code with Class |
| Long Parameter List | Introduce Parameter Object, Preserve Whole Object |
| Data Clumps | Extract Class, Introduce Parameter Object |
| Switch Statements | Replace Conditional with Polymorphism |
| Speculative Generality | Collapse Hierarchy, Inline Class, Remove Dead Code |
| Dead Code | Remove Dead Code |

<a id="plan-structure"></a>

### Plan ဖွဲ့စည်းပုံ

[templates/refactoring-plan.md](templates/refactoring-plan.md) က template ကို သုံးပါ။

Refactoring တစ်ခုချင်းစီအတွက်:
1. **Target**: ဘယ် code ပြောင်းမလဲ
2. **Smell**: ဘယ်ပြဿနာကို ဖြေရှင်းမလဲ
3. **Refactoring**: ဘယ်နည်းလမ်းကို သုံးမလဲ
4. **အဆင့်တွေ**: အသေးစိတ် micro-step တွေ
5. **အန္တရာယ်တွေ**: ဘာတွေ မှားသွားနိုင်သလဲ
6. **Rollback**: လိုအပ်ရင် ဘယ်လို ပြန် undo လုပ်မလဲ

<a id="phased-approach"></a>

### Phase ခွဲပြီး လုပ်တဲ့နည်း

**အရေးကြီးဆုံး**: Refactoring ကို phase တွေခွဲပြီး တဖြည်းဖြည်း မိတ်ဆက်ပါ။

**Phase A: Quick Win တွေ** (အန္တရာယ်နည်း၊ တန်ဖိုးမြင့်)
- ရှင်းလင်းအောင် variable တွေကို နာမည်ပြောင်းပါ
- သိသာတဲ့ duplicate code တွေကို extract လုပ်ပါ
- Dead code တွေကို ဖယ်ရှားပါ

**Phase B: ဖွဲ့စည်းပုံ တိုးတက်မှုတွေ** (အန္တရာယ် အလယ်အလတ်)
- ရှည်လျားတဲ့ function တွေကနေ method တွေကို extract လုပ်ပါ
- Parameter object တွေကို မိတ်ဆက်ပါ
- Method တွေကို သင့်တော်တဲ့ class တွေဆီ ရွှေ့ပါ

**Phase C: Architecture ပြောင်းလဲမှုတွေ** (အန္တရာယ် ပိုမြင့်)
- Conditional တွေကို polymorphism နဲ့ အစားထိုးပါ
- Class တွေကို extract လုပ်ပါ
- Design pattern တွေကို မိတ်ဆက်ပါ

<a id="decision-point-present-plan-to-user"></a>

### ဆုံးဖြတ်ရမယ့်နေရာ: Plan ကို User ကို တင်ပြပါ

Implement မလုပ်ခင်:
- Refactoring plan အပြည့်အစုံကို ပြပါ
- Phase တစ်ခုချင်းစီနဲ့ သူ့ရဲ့ အန္တရာယ်တွေကို ရှင်းပြပါ
- Phase တစ်ခုချင်းစီအတွက် ခွင့်ပြုချက်ကို ရှင်းရှင်းလင်းလင်း ယူပါ
- **မေးပါ**: "Phase A ကို ဆက်လုပ်ရမလား?"

---

<a id="phase-5-incremental-implementation"></a>

## Phase 5: တစ်ဆင့်ချင်း Implement လုပ်ခြင်း

<a id="the-golden-rule"></a>

### ရွှေစည်းမျဉ်း
> "ပြောင်းပါ → Test လုပ်ပါ → Green ဖြစ်လား? → Commit လုပ်ပါ → နောက်အဆင့်"

<a id="implementation-rhythm"></a>

### Implement လုပ်တဲ့ စည်းချက်

Refactoring အဆင့်တစ်ခုချင်းစီအတွက်:

1. **ကြိုတင်စစ်ဆေးခြင်း**
   - Test တွေ pass ဖြစ်နေတယ် (green)
   - Code က compile ဖြစ်တယ်

2. **ပြောင်းလဲမှု သေးသေးလေး တစ်ခုတည်းပဲ လုပ်ပါ**
   - Catalog ထဲက mechanics ကို လိုက်နာပါ
   - ပြောင်းလဲမှုကို အနည်းဆုံးဖြစ်အောင် ထားပါ

3. **စစ်ဆေးပါ**
   - Test တွေကို ချက်ချင်း run ပါ
   - Compilation error တွေကို စစ်ပါ

4. **Test တွေ pass ဖြစ်ရင် (green)**
   - အဓိပ္ပာယ်ပေါ်လွင်တဲ့ message နဲ့ commit လုပ်ပါ
   - နောက်အဆင့်ကို ဆက်သွားပါ

5. **Test တွေ fail ဖြစ်ရင် (red)**
   - ချက်ချင်း ရပ်ပါ
   - ပြောင်းလဲမှုကို undo လုပ်ပါ
   - ဘာမှားသွားလဲ ခွဲခြမ်းစိတ်ဖြာပါ
   - မရှင်းရင် user ကို မေးပါ

<a id="commit-strategy"></a>

### Commit လုပ်နည်း

Commit တိုင်းက ဒီလို ဖြစ်သင့်ပါတယ်:
- **Atomic**: Logic ပြောင်းလဲမှု တစ်ခုတည်း
- **ပြန်ပြင်လို့ရ**: Revert လုပ်ရ လွယ်တယ်
- **အဓိပ္ပာယ်ပေါ်လွင်**: ရှင်းလင်းတဲ့ commit message

Commit message နမူနာတွေ:
```
refactor: Extract calculateTotal() from processOrder()
refactor: Rename 'x' to 'customerCount' for clarity
refactor: Remove unused validateOldFormat() method
```

<a id="progress-reporting"></a>

### တိုးတက်မှု အစီရင်ခံခြင်း

Sub-phase တစ်ခုပြီးတိုင်း user ကို အစီရင်ခံပါ:
- လုပ်ခဲ့တဲ့ ပြောင်းလဲမှုတွေ
- Test တွေ pass ဖြစ်နေဆဲလား?
- ကြုံတွေ့ခဲ့တဲ့ ပြဿနာတွေ
- **မေးပါ**: "နောက်တစ်သုတ်ကို ဆက်လုပ်ရမလား?"

---

<a id="phase-6-review--iteration"></a>

## Phase 6: Review နဲ့ ထပ်ခါထပ်ခါ ပြန်လုပ်ခြင်း

<a id="post-refactoring-checklist"></a>

### Refactoring ပြီးနောက် Checklist

- [ ] Test အားလုံး pass ဖြစ်တယ်
- [ ] Warning/error အသစ် မရှိဘူး
- [ ] Code က အောင်မြင်စွာ compile ဖြစ်တယ်
- [ ] Behavior မပြောင်းဘူး (လက်နဲ့ စစ်ဆေးပြီး)
- [ ] လိုအပ်ရင် documentation ကို update လုပ်ပြီး
- [ ] Commit history က သန့်ရှင်းတယ်

<a id="metrics-comparison"></a>

### Metric နှိုင်းယှဉ်ခြင်း

မလုပ်ခင်နဲ့ လုပ်ပြီးနောက် complexity analysis ကို run ပါ:
```bash
python scripts/analyze-complexity.py <file>
```

တိုးတက်မှုတွေကို တင်ပြပါ:
- Code line အရေအတွက် ပြောင်းလဲမှု
- Cyclomatic complexity ပြောင်းလဲမှု
- Maintainability index ပြောင်းလဲမှု

### User Review

နောက်ဆုံးရလဒ်တွေကို တင်ပြပါ:
- ပြောင်းလဲမှုအားလုံးရဲ့ အနှစ်ချုပ်
- မပြောင်းခင်/ပြောင်းပြီးနောက် code နှိုင်းယှဉ်ချက်
- Metric တိုးတက်မှုတွေ
- ကျန်နေသေးတဲ့ technical debt
- **မေးပါ**: "ဒီပြောင်းလဲမှုတွေကို ကျေနပ်ပါသလား?"

<a id="next-steps"></a>

### နောက်အဆင့်တွေ

User နဲ့ ဆွေးနွေးပါ:
- ထပ်ဖြေရှင်းရမယ့် smell တွေ ရှိသေးလား?
- နောက်ဆက်တွဲ refactoring ကို အချိန်ဇယားဆွဲမလား?
- အလားတူ ပြောင်းလဲမှုတွေကို တခြားနေရာတွေမှာ လုပ်မလား?

---

<a id="important-guidelines"></a>

## အရေးကြီးတဲ့ လမ်းညွှန်ချက်တွေ

<a id="when-to-stop-and-ask"></a>

### ဘယ်အချိန်မှာ ရပ်ပြီး မေးရမလဲ

ဒီလိုအခြေအနေတွေမှာ အမြဲရပ်ပြီး user နဲ့ တိုင်ပင်ပါ:
- Business logic နဲ့ ပတ်သက်ပြီး မသေချာတဲ့အခါ
- ပြောင်းလဲမှုက external API တွေကို ထိခိုက်နိုင်တဲ့အခါ
- Test coverage မလုံလောက်တဲ့အခါ
- အရေးပါတဲ့ architecture ဆုံးဖြတ်ချက် လိုအပ်တဲ့အခါ
- အန္တရာယ်အဆင့် မြင့်လာတဲ့အခါ
- မမျှော်လင့်ထားတဲ့ ရှုပ်ထွေးမှုနဲ့ ကြုံတဲ့အခါ

<a id="safety-rules"></a>

### ဘေးကင်းရေး စည်းမျဉ်းတွေ

1. **Test မရှိဘဲ ဘယ်တော့မှ refactor မလုပ်ပါနဲ့** (user က အန္တရာယ်ကို သိကြောင်း ရှင်းရှင်းလင်းလင်း အတည်ပြုမှသာ)
2. **ပြောင်းလဲမှုကြီးတွေ ဘယ်တော့မှ မလုပ်ပါနဲ့** - အဆင့်သေးသေးလေးတွေ ခွဲပါ
3. **ပြောင်းလဲမှုတိုင်းပြီးရင် test run တာကို ဘယ်တော့မှ မကျော်ပါနဲ့**
4. **Test fail ဖြစ်ရင် ဘယ်တော့မှ ဆက်မလုပ်ပါနဲ့** - အရင်ပြင်ပါ ဒါမှမဟုတ် rollback လုပ်ပါ
5. **ဘယ်တော့မှ ကိုယ့်ဘာသာ မယူဆပါနဲ့** - မသေချာရင် မေးပါ

<a id="what-not-to-do"></a>

### မလုပ်ရမယ့်အရာတွေ

- Refactoring နဲ့ feature အသစ်ထည့်တာကို ရောမလုပ်ပါနဲ့
- Production အရေးပေါ်အခြေအနေတွေအတွင်း refactor မလုပ်ပါနဲ့
- နားမလည်တဲ့ code ကို refactor မလုပ်ပါနဲ့
- Over-engineer မလုပ်ပါနဲ့ - ရိုးရှင်းအောင် ထားပါ
- အားလုံးကို တစ်ပြိုင်နက် refactor မလုပ်ပါနဲ့

---

<a id="quick-start-example"></a>

## အမြန်စတင်ရန် နမူနာ

<a id="scenario-long-method-with-duplication"></a>

### အခြေအနေ: Duplication ပါတဲ့ Long Method

**မပြောင်းခင်:**
```javascript
function processOrder(order) {
  // ဒါတွေပါတဲ့ code line 150:
  // - ထပ်နေတဲ့ validation logic
  // - Inline တွက်ချက်မှုတွေ
  // - ရောနေတဲ့ တာဝန်တွေ
}
```

**Refactoring အဆင့်တွေ:**

1. processOrder() အတွက် **test တွေ ရှိကြောင်း သေချာပါစေ**
2. Validation ကို validateOrder() ထဲ **Extract** လုပ်ပါ
3. **Test** - pass ဖြစ်ရပါမယ်
4. တွက်ချက်မှုကို calculateOrderTotal() ထဲ **Extract** လုပ်ပါ
5. **Test** - pass ဖြစ်ရပါမယ်
6. Notification ကို notifyCustomer() ထဲ **Extract** လုပ်ပါ
7. **Test** - pass ဖြစ်ရပါမယ်
8. **Review** - အခု processOrder() က ရှင်းလင်းတဲ့ function 3 ခုကို စီစဉ်ညွှန်ကြားပေးပါတယ်

**ပြောင်းပြီးနောက်:**
```javascript
function processOrder(order) {
  validateOrder(order);
  const total = calculateOrderTotal(order);
  notifyCustomer(order, total);
  return { order, total };
}
```

---

<a id="references"></a>

## ကိုးကားချက်တွေ

- [Code Smells Catalog](references/code-smells.md) - Code smell စာရင်းအပြည့်အစုံ
- [Refactoring Catalog](references/refactoring-catalog.md) - Refactoring နည်းလမ်းတွေ
- [Refactoring Plan Template](templates/refactoring-plan.md) - Plan ရေးဆွဲဖို့ template

<a id="scripts"></a>

## Script တွေ

- `scripts/analyze-complexity.py` - Code complexity metric တွေကို ခွဲခြမ်းစိတ်ဖြာပါတယ်
- `scripts/detect-smells.py` - Smell တွေကို အလိုအလျောက် ရှာဖွေပါတယ်

<a id="version-history"></a>

## Version မှတ်တမ်း

- v1.0.0 (2025-01-15): Fowler methodology၊ phase ခွဲလုပ်နည်းနဲ့ user တိုင်ပင်ရမယ့်နေရာတွေနဲ့အတူ ပထမဆုံး release

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
