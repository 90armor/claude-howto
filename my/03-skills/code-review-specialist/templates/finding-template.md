<!-- i18n-source: 03-skills/code-review-specialist/templates/finding-template.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Code Review Finding Template

Code review လုပ်နေစဉ် တွေ့တဲ့ issue တစ်ခုချင်းစီကို မှတ်တမ်းတင်တဲ့အခါ ဒီ template ကို သုံးပါ။

---

<a id="issue-title"></a>

## Issue: [ခေါင်းစဉ်]

### Severity
- [ ] Critical (deploy လုပ်လို့ မရအောင် ပိတ်ဆို့ပါတယ်)
- [ ] High (merge မလုပ်ခင် ပြင်သင့်ပါတယ်)
- [ ] Medium (မကြာခင် ပြင်သင့်ပါတယ်)
- [ ] Low (ရှိရင် ကောင်းပါတယ်)

### Category
- [ ] Security
- [ ] Performance
- [ ] Code Quality
- [ ] Maintainability
- [ ] Testing
- [ ] Design Pattern
- [ ] Documentation

### Location
**File:** `src/components/UserCard.tsx`

**Lines:** 45-52

**Function/Method:** `renderUserDetails()`

<a id="issue-description"></a>

### Issue ဖော်ပြချက်

**ဘာလဲ:** Issue က ဘာလဲဆိုတာ ဖော်ပြပါ။

**ဘာကြောင့် အရေးကြီးသလဲ:** Impact နဲ့ ဒါကို ဘာကြောင့် ပြင်ဖို့ လိုသလဲဆိုတာ ရှင်းပြပါ။

**လက်ရှိ behavior:** ပြဿနာရှိတဲ့ code ဒါမှမဟုတ် behavior ကို ပြပါ။

**မျှော်လင့်ထားတဲ့ behavior:** အဲဒီအစား ဘာဖြစ်သင့်လဲဆိုတာ ဖော်ပြပါ။

<a id="code-example"></a>

### Code ဥပမာ

<a id="current-problematic"></a>

#### လက်ရှိ (ပြဿနာရှိ)

```typescript
// N+1 query ပြဿနာကို ပြပါတယ်
const users = fetchUsers();
users.forEach(user => {
  const posts = fetchUserPosts(user.id); // User တစ်ယောက်ချင်းစီအတွက် query တစ်ခု!
  renderUserPosts(posts);
});
```

<a id="suggested-fix"></a>

#### အကြံပြု Fix

```typescript
// JOIN query နဲ့ optimize လုပ်ထားပါတယ်
const usersWithPosts = fetchUsersWithPosts();
usersWithPosts.forEach(({ user, posts }) => {
  renderUserPosts(posts);
});
```

<a id="impact-analysis"></a>

### Impact ခွဲခြမ်းစိတ်ဖြာချက်

| ရှုထောင့် | Impact | Severity |
|--------|--------|----------|
| Performance | User 20 ယောက်အတွက် query 100+ | High |
| User Experience | Page load နှေးပါတယ် | High |
| Scalability | Scale ကြီးလာရင် ပျက်ပါတယ် | Critical |
| Maintainability | Debug လုပ်ရ ခက်ပါတယ် | Medium |

<a id="related-issues"></a>

### ဆက်စပ် Issue တွေ

- `AdminUserList.tsx` line 120 မှာ အလားတူ issue
- ဆက်စပ် PR: #456
- ဆက်စပ် issue: #789

<a id="additional-resources"></a>

### ထပ်ဆောင်း Resource တွေ

- [N+1 Query Problem](https://en.wikipedia.org/wiki/N%2B1_problem)
- [Database Join Documentation](https://docs.example.com/joins)

<a id="reviewer-notes"></a>

### Reviewer မှတ်ချက်တွေ

- ဒါက ဒီ codebase မှာ အဖြစ်များတဲ့ pattern ဖြစ်ပါတယ်
- Code style guide ထဲ ထည့်ဖို့ စဉ်းစားပါ
- Helper function တစ်ခု ဖန်တီးတာ တန်နိုင်ပါတယ်

<a id="author-response-for-feedback"></a>

### Author ရဲ့ တုံ့ပြန်ချက် (feedback အတွက်)

*Code author က ဖြည့်ရန်:*

- [ ] Fix ကို ဒီ commit မှာ လုပ်ပြီးပါပြီ: `abc123`
- [ ] Fix အခြေအနေ: Complete / In Progress / Needs Discussion
- [ ] မေးခွန်း ဒါမှမဟုတ် စိုးရိမ်ချက်တွေ: (ဖော်ပြပါ)

---

<a id="finding-statistics-for-reviewer"></a>

## Finding စာရင်းအင်း (Reviewer အတွက်)

Finding အများအပြားကို review လုပ်တဲ့အခါ ဒါတွေကို မှတ်ထားပါ:

- **တွေ့ရတဲ့ Issue စုစုပေါင်း:** X
- **Critical:** X
- **High:** X
- **Medium:** X
- **Low:** X

**အကြံပြုချက်:** ✅ Approve / ⚠️ Request Changes / 🔄 Needs Discussion

**ယေဘုယျ Code Quality:** 1-5 stars

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
