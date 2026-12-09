<!-- i18n-source: 03-skills/refactor/references/code-smells.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Code Smells Catalog

Martin Fowler ရဲ့ *Refactoring* (2nd Edition) ကို အခြေခံထားတဲ့ code smell တွေရဲ့ ပြည့်စုံတဲ့ ကိုးကားချက် ဖြစ်ပါတယ်။ Code smell တွေဆိုတာ ပိုနက်ရှိုင်းတဲ့ ပြဿနာတွေရဲ့ လက္ခဏာတွေ ဖြစ်ပါတယ်။ သင့် code ရဲ့ design မှာ တစ်ခုခု မှားနေနိုင်ကြောင်း ပြပါတယ်။

> "Code smell ဆိုတာ များသောအားဖြင့် system ထဲက ပိုနက်ရှိုင်းတဲ့ ပြဿနာတစ်ခုနဲ့ ဆက်စပ်နေတဲ့ အပေါ်ယံ လက္ခဏာတစ်ခု ဖြစ်ပါတယ်။" — Martin Fowler

---

## Bloaters

ထိရောက်စွာ ကိုင်တွယ်ဖို့ မဖြစ်နိုင်လောက်အောင် အရမ်းကြီးလာတဲ့ အရာတွေကို ကိုယ်စားပြုတဲ့ code smell တွေ ဖြစ်ပါတယ်။

### Long Method

**လက္ခဏာတွေ:**
- Method က line 30-50 ထက် ကျော်နေတယ်
- Method တစ်ခုလုံးကို မြင်ဖို့ scroll လုပ်ရတယ်
- Nesting အဆင့်တွေ အများကြီး ရှိတယ်
- အပိုင်းတွေက ဘာလုပ်လဲ ရှင်းပြတဲ့ comment တွေ ပါတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- နားလည်ရ ခက်တယ်
- သီးခြား test လုပ်ရ ခက်တယ်
- ပြောင်းလဲမှုတွေက မရည်ရွယ်ထားတဲ့ အကျိုးဆက်တွေ ဖြစ်စေတယ်
- ထပ်နေတဲ့ logic တွေ အထဲမှာ ပုန်းနေတယ်

**Refactoring တွေ:**
- Extract Method
- Replace Temp with Query
- Introduce Parameter Object
- Replace Method with Method Object
- Decompose Conditional

**နမူနာ (မပြောင်းခင်):**
```javascript
function processOrder(order) {
  // Order ကို validate လုပ်ပါ (line 20)
  if (!order.items) throw new Error('No items');
  if (order.items.length === 0) throw new Error('Empty order');
  // ... နောက်ထပ် validation တွေ

  // စုစုပေါင်းတွေကို တွက်ပါ (line 30)
  let subtotal = 0;
  for (const item of order.items) {
    subtotal += item.price * item.quantity;
  }
  // ... tax၊ shipping၊ discount တွေ

  // Notification တွေ ပို့ပါ (line 20)
  // ... email logic
}
```

**နမူနာ (ပြောင်းပြီးနောက်):**
```javascript
function processOrder(order) {
  validateOrder(order);
  const totals = calculateOrderTotals(order);
  sendOrderNotifications(order, totals);
  return { order, totals };
}
```

---

### Large Class

**လက္ခဏာတွေ:**
- Class မှာ instance variable တွေ အများကြီး ရှိတယ် (>7-10)
- Class မှာ method တွေ အများကြီး ရှိတယ် (>15-20)
- Class နာမည်က မရှင်းဘူး (Manager, Handler, Processor)
- Method တွေက instance variable အားလုံးကို မသုံးဘူး

**ဘာကြောင့် မကောင်းလဲ:**
- Single Responsibility Principle ကို ချိုးဖောက်တယ်
- Test လုပ်ရ ခက်တယ်
- ပြောင်းလဲမှုတွေက မဆိုင်တဲ့ feature တွေဆီ ပျံ့နှံ့သွားတယ်
- အစိတ်အပိုင်းတွေကို ပြန်သုံးရ ခက်တယ်

**Refactoring တွေ:**
- Extract Class
- Extract Subclass
- Extract Interface

**ရှာဖွေနည်း:**
```
Lines of code > 300
Number of methods > 15
Number of fields > 10
```

---

### Primitive Obsession

**လက္ခဏာတွေ:**
- Domain concept တွေအတွက် primitive တွေကို သုံးတယ် (email အတွက် string၊ ငွေအတွက် int)
- Object တွေအစား primitive array တွေ
- Type code တွေအတွက် string constant တွေ
- Magic number/string တွေ

**ဘာကြောင့် မကောင်းလဲ:**
- Type အဆင့်မှာ validation မရှိဘူး
- Logic တွေက codebase တစ်ခုလုံးမှာ ပြန့်ကျဲနေတယ်
- မှားတဲ့ value တွေ ပို့မိဖို့ လွယ်တယ်
- Domain concept တွေ ပျောက်နေတယ်

**Refactoring တွေ:**
- Replace Primitive with Object
- Replace Type Code with Class
- Replace Type Code with Subclasses
- Replace Type Code with State/Strategy

**နမူနာ (မပြောင်းခင်):**
```javascript
const user = {
  email: 'john@example.com',     // string သက်သက်
  phone: '1234567890',           // string သက်သက်
  status: 'active',              // Magic string
  balance: 10050                 // Cent ကို integer အဖြစ်
};
```

**နမူနာ (ပြောင်းပြီးနောက်):**
```javascript
const user = {
  email: new Email('john@example.com'),
  phone: new PhoneNumber('1234567890'),
  status: UserStatus.ACTIVE,
  balance: Money.cents(10050)
};
```

---

### Long Parameter List

**လက္ခဏာတွေ:**
- Parameter 4 ခု ဒါမှမဟုတ် ပိုများတဲ့ method တွေ
- အမြဲအတူတူ ပါလာတဲ့ parameter တွေ
- Method ရဲ့ behavior ကို ပြောင်းတဲ့ boolean flag တွေ
- Null/undefined ကို မကြာခဏ ပို့တယ်

**ဘာကြောင့် မကောင်းလဲ:**
- မှန်မှန်ကန်ကန် ခေါ်ရ ခက်တယ်
- Parameter အစီအစဉ်ကို ရောထွေးတတ်တယ်
- Method က အလုပ်အရမ်းများနေကြောင်း ပြတယ်
- Parameter အသစ်ထည့်ရ ခက်တယ်

**Refactoring တွေ:**
- Introduce Parameter Object
- Preserve Whole Object
- Replace Parameter with Method Call
- Remove Flag Argument

**နမူနာ (မပြောင်းခင်):**
```javascript
function createUser(firstName, lastName, email, phone,
                    street, city, state, zip,
                    isAdmin, isActive, createdBy) {
  // ...
}
```

**နမူနာ (ပြောင်းပြီးနောက်):**
```javascript
function createUser(personalInfo, address, options) {
  // personalInfo: { firstName, lastName, email, phone }
  // address: { street, city, state, zip }
  // options: { isAdmin, isActive, createdBy }
}
```

---

### Data Clumps

**လက္ခဏာတွေ:**
- Field 3 ခု ဒါမှမဟုတ် ပိုများတာတွေက အတူတူ ထပ်ခါထပ်ခါ ပေါ်နေတယ်
- အမြဲအတူတူ သွားတဲ့ parameter တွေ
- အတူတူ ရှိသင့်တဲ့ field အစုလေးတွေ ပါတဲ့ class တွေ

**ဘာကြောင့် မကောင်းလဲ:**
- ကိုင်တွယ်တဲ့ logic တွေ ထပ်နေတယ်
- Abstraction ပျောက်နေတယ်
- ချဲ့ထွင်ရ ပိုခက်တယ်
- ပုန်းနေတဲ့ class တစ်ခု ရှိကြောင်း ပြတယ်

**Refactoring တွေ:**
- Extract Class
- Introduce Parameter Object
- Preserve Whole Object

**နမူနာ:**
```javascript
// Data clump: (x, y, z) coordinate တွေ
function movePoint(x, y, z, dx, dy, dz) { }
function scalePoint(x, y, z, factor) { }
function distanceBetween(x1, y1, z1, x2, y2, z2) { }

// Point3D class ကို extract လုပ်ပါ
class Point3D {
  constructor(x, y, z) { }
  move(delta) { }
  scale(factor) { }
  distanceTo(other) { }
}
```

---

## Object-Orientation Abusers

OOP principle တွေကို မပြည့်စုံဘဲ ဒါမှမဟုတ် မှားယွင်းစွာ သုံးထားကြောင်း ပြတဲ့ smell တွေ ဖြစ်ပါတယ်။

### Switch Statements

**လက္ခဏာတွေ:**
- ရှည်လျားတဲ့ switch/case ဒါမှမဟုတ် if/else ဆက်တွေ
- Switch တစ်ခုတည်းက နေရာအများကြီးမှာ ရှိနေတယ်
- Type code တွေပေါ်မှာ switch လုပ်တယ်
- Case အသစ်ထည့်ရင် နေရာတိုင်းမှာ ပြောင်းရတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Open/Closed Principle ကို ချိုးဖောက်တယ်
- ပြောင်းလဲမှုတွေက switch ရှိတဲ့ နေရာအားလုံးဆီ ပျံ့နှံ့တယ်
- ချဲ့ထွင်ရ ခက်တယ်
- Polymorphism ပျောက်နေကြောင်း မကြာခဏ ပြတယ်

**Refactoring တွေ:**
- Replace Conditional with Polymorphism
- Replace Type Code with Subclasses
- Replace Type Code with State/Strategy

**နမူနာ (မပြောင်းခင်):**
```javascript
function calculatePay(employee) {
  switch (employee.type) {
    case 'hourly':
      return employee.hours * employee.rate;
    case 'salaried':
      return employee.salary / 12;
    case 'commissioned':
      return employee.sales * employee.commission;
  }
}
```

**နမူနာ (ပြောင်းပြီးနောက်):**
```javascript
class HourlyEmployee {
  calculatePay() {
    return this.hours * this.rate;
  }
}

class SalariedEmployee {
  calculatePay() {
    return this.salary / 12;
  }
}
```

---

### Temporary Field

**လက္ခဏာတွေ:**
- Method တချို့မှာပဲ သုံးတဲ့ instance variable တွေ
- အခြေအနေအရ set လုပ်တဲ့ field တွေ
- အချို့ case တွေအတွက် ရှုပ်ထွေးတဲ့ initialization

**ဘာကြောင့် မကောင်းလဲ:**
- ရှုပ်ထွေးစေတယ်—field ရှိပေမယ့် null ဖြစ်နေနိုင်တယ်
- Object ရဲ့ state ကို နားလည်ရ ခက်တယ်
- Conditional logic ပုန်းနေကြောင်း ပြတယ်

**Refactoring တွေ:**
- Extract Class
- Introduce Null Object
- Replace Temp Field with Local

---

### Refused Bequest

**လက္ခဏာတွေ:**
- Subclass က အမွေဆက်ခံထားတဲ့ method/data တွေကို မသုံးဘူး
- Subclass က ဘာမှမလုပ်အောင် override လုပ်ထားတယ်
- Inheritance ကို IS-A relationship အတွက် မဟုတ်ဘဲ code ပြန်သုံးဖို့ သုံးထားတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Abstraction မှားနေတယ်
- Liskov Substitution Principle ကို ချိုးဖောက်တယ်
- Hierarchy က လမ်းလွဲစေတယ်

**Refactoring တွေ:**
- Push Down Method/Field
- Replace Subclass with Delegate
- Replace Inheritance with Delegation

---

### Alternative Classes with Different Interfaces

**လက္ခဏာတွေ:**
- ဆင်တူတဲ့ အလုပ်တွေ လုပ်တဲ့ class နှစ်ခု
- Concept တစ်ခုတည်းအတွက် method နာမည် မတူတာတွေ
- တစ်ခုနေရာမှာ တစ်ခု အစားထိုး သုံးလို့ရနိုင်တယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Implementation တွေ ထပ်နေတယ်
- ဘုံ interface မရှိဘူး
- တစ်ခုကနေ တစ်ခုကို ပြောင်းသုံးရ ခက်တယ်

**Refactoring တွေ:**
- Rename Method
- Move Method
- Extract Superclass
- Extract Interface

---

## Change Preventers

ပြောင်းလဲမှုတွေကို ခက်ခဲစေတဲ့ smell တွေ ဖြစ်ပါတယ်—တစ်ခုကို ပြောင်းရင် တခြားအများကြီးကို ပြောင်းရပါတယ်။

### Divergent Change

**လက္ခဏာတွေ:**
- Class တစ်ခုကို မတူညီတဲ့ အကြောင်းရင်း အများကြီးကြောင့် ပြောင်းရတယ်
- မတူတဲ့ နေရာတွေက ပြောင်းလဲမှုတွေကြောင့် class တစ်ခုတည်းကို ပြင်ရတယ်
- Class က "God class" ဖြစ်နေတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Single Responsibility ကို ချိုးဖောက်တယ်
- ပြောင်းလဲရတဲ့ အကြိမ်ရေ များတယ်
- Merge conflict တွေ ဖြစ်တယ်

**Refactoring တွေ:**
- Extract Class
- Extract Superclass
- Extract Subclass

**နမူနာ:**
`User` class ကို ဒီအကြောင်းတွေကြောင့် ပြောင်းရပါတယ်:
- Authentication ပြောင်းလဲမှုတွေ
- Profile ပြောင်းလဲမှုတွေ
- Billing ပြောင်းလဲမှုတွေ
- Notification ပြောင်းလဲမှုတွေ

→ Extract: `AuthService`, `ProfileService`, `BillingService`, `NotificationService`

---

### Shotgun Surgery

**လက္ခဏာတွေ:**
- ပြောင်းလဲမှု တစ်ခုအတွက် class အများကြီးကို ပြင်ရတယ်
- Feature သေးသေးလေးအတွက် file 10 ခုကျော်ကို ထိရတယ်
- ပြောင်းလဲမှုတွေက ပြန့်ကျဲနေလို့ အားလုံးကို ရှာရ ခက်တယ်

**ဘာကြောင့် မကောင်းလဲ:**
- နေရာတစ်ခုခု လွတ်သွားဖို့ လွယ်တယ်
- Coupling မြင့်တယ်
- ပြောင်းလဲမှုတွေမှာ error ဖြစ်လွယ်တယ်

**Refactoring တွေ:**
- Move Method
- Move Field
- Inline Class

**ရှာဖွေနည်း:**
Field တစ်ခုထည့်ရင် file 5 ခုကျော်မှာ ပြောင်းရတာမျိုးကို ရှာပါ။

---

### Parallel Inheritance Hierarchies

**လက္ခဏာတွေ:**
- Hierarchy တစ်ခုမှာ subclass ဆောက်ရင် နောက် hierarchy တစ်ခုမှာလည်း subclass ဆောက်ရတယ်
- Class prefix တွေ တူနေတယ် (ဥပမာ `DatabaseOrder`, `DatabaseProduct`)

**ဘာကြောင့် မကောင်းလဲ:**
- ထိန်းသိမ်းရတာ နှစ်ဆ ဖြစ်တယ်
- Hierarchy တွေကြား coupling ရှိတယ်
- တစ်ဖက်ကို မေ့သွားဖို့ လွယ်တယ်

**Refactoring တွေ:**
- Move Method
- Move Field
- Hierarchy တစ်ခုကို ဖယ်ရှားပါ

---

## Dispensables

ဖယ်ရှားသင့်တဲ့ မလိုအပ်တဲ့ အရာတွေ ဖြစ်ပါတယ်။

### Comments (Excessive)

**လက္ခဏာတွေ:**
- Code က ဘာလုပ်လဲ ရှင်းပြတဲ့ comment တွေ
- Comment ပိတ်ထားတဲ့ code
- အမြဲတမ်း ကျန်နေတဲ့ TODO/FIXME တွေ
- Comment ထဲမှာ တောင်းပန်စကားတွေ

**ဘာကြောင့် မကောင်းလဲ:**
- Comment တွေက လိမ်တတ်တယ် (code နဲ့ မကိုက်တော့ဘူး)
- Code က သူ့ဘာသာ ရှင်းပြနိုင်သင့်တယ်
- Dead code က ရှုပ်ထွေးစေတယ်

**Refactoring တွေ:**
- Extract Method (နာမည်က ဘာလုပ်လဲ ရှင်းပြတယ်)
- Rename (comment မလိုဘဲ ရှင်းလင်းတယ်)
- Comment ပိတ်ထားတဲ့ code ကို ဖယ်ရှားပါ
- Introduce Assertion

**ကောင်းတဲ့ Comment နဲ့ မကောင်းတဲ့ Comment:**
```javascript
// မကောင်း: ဘာလုပ်လဲ ရှင်းပြတယ်
// User တွေကို loop ပတ်ပြီး active ဖြစ်မဖြစ် စစ်ပါ
for (const user of users) {
  if (user.status === 'active') { }
}

// ကောင်း: ဘာကြောင့်လဲ ရှင်းပြတယ်
// Active user တွေပဲ - inactive တွေကို cleanup job က ကိုင်တွယ်ပါတယ်
const activeUsers = users.filter(u => u.isActive);
```

---

### Duplicate Code

**လက္ခဏာတွေ:**
- Code တစ်ခုတည်းက နေရာအများကြီးမှာ ရှိနေတယ်
- အနည်းငယ်ပဲ ကွာတဲ့ ဆင်တူ code တွေ
- Copy-paste pattern တွေ

**ဘာကြောင့် မကောင်းလဲ:**
- Bug ပြင်ရင် နေရာအများကြီးမှာ ပြင်ရတယ်
- မကိုက်ညီမှု ဖြစ်နိုင်တယ်
- Codebase ဖောင်းပွလာတယ်

**Refactoring တွေ:**
- Extract Method
- Extract Class
- Pull Up Method (hierarchy တွေထဲမှာ)
- Form Template Method

**ရှာဖွေရေး စည်းမျဉ်း:**
3 ကြိမ် ဒါမှမဟုတ် ပိုပြီး ထပ်နေတဲ့ code မှန်သမျှကို extract လုပ်သင့်ပါတယ်။

---

### Lazy Class

**လက္ခဏာတွေ:**
- Class က ရှိနေသင့်လောက်အောင် အလုပ်မလုပ်ဘူး
- ဘာတန်ဖိုးမှ မထပ်ပေးတဲ့ wrapper
- Over-engineering ရဲ့ ရလဒ်

**ဘာကြောင့် မကောင်းလဲ:**
- ထိန်းသိမ်းရတဲ့ ဝန်ပိုတယ်
- မလိုအပ်တဲ့ indirection
- အကျိုးမရှိဘဲ ရှုပ်ထွေးမှု ဖြစ်စေတယ်

**Refactoring တွေ:**
- Inline Class
- Collapse Hierarchy

---

### Dead Code

**လက္ခဏာတွေ:**
- ဘယ်တော့မှ မရောက်နိုင်တဲ့ code
- မသုံးတဲ့ variable/method/class တွေ
- Comment ပိတ်ထားတဲ့ code
- ဖြစ်မလာနိုင်တဲ့ condition နောက်က code

**ဘာကြောင့် မကောင်းလဲ:**
- ရှုပ်ထွေးစေတယ်
- ထိန်းသိမ်းရတာ ဝန်ပိတယ်
- နားလည်တာကို နှေးစေတယ်

**Refactoring တွေ:**
- Remove Dead Code
- Safe Delete

**ရှာဖွေနည်း:**
```bash
# မသုံးတဲ့ export တွေကို ရှာပါ
# ဘယ်နေရာကမှ မညွှန်းတဲ့ function တွေကို ရှာပါ
# IDE ရဲ့ "unused" warning တွေ
```

---

### Speculative Generality

**လက္ခဏာတွေ:**
- Subclass တစ်ခုတည်းပဲ ရှိတဲ့ abstract class တွေ
- "နောင်သုံးဖို့" ဆိုပြီး ထားတဲ့ မသုံးတဲ့ parameter တွေ
- Delegate လုပ်ရုံပဲ လုပ်တဲ့ method တွေ
- Use case တစ်ခုတည်းအတွက် "Framework"

**ဘာကြောင့် မကောင်းလဲ:**
- အကျိုးမရှိဘဲ ရှုပ်ထွေးမှု ဖြစ်စေတယ်
- YAGNI (You Ain't Gonna Need It)
- နားလည်ရ ပိုခက်တယ်

**Refactoring တွေ:**
- Collapse Hierarchy
- Inline Class
- Remove Parameter
- Rename Method

---

## Couplers

Class တွေကြား coupling အလွန်အကျွံ ရှိကြောင်း ကိုယ်စားပြုတဲ့ smell တွေ ဖြစ်ပါတယ်။

### Feature Envy

**လက္ခဏာတွေ:**
- Method က ကိုယ့် class ထက် တခြား class ရဲ့ data ကို ပိုသုံးတယ်
- တခြား object ဆီ getter call တွေ အများကြီး
- Data နဲ့ behavior ကွဲနေတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Behavior က နေရာမှားမှာ ရှိနေတယ်
- Encapsulation ညံ့တယ်
- ထိန်းသိမ်းရ ခက်တယ်

**Refactoring တွေ:**
- Move Method
- Move Field
- Extract Method (ပြီးမှ ရွှေ့ပါ)

**နမူနာ (မပြောင်းခင်):**
```javascript
class Order {
  getDiscountedPrice(customer) {
    // Customer data ကို အများကြီး သုံးတယ်
    if (customer.loyaltyYears > 5) {
      return this.price * customer.discountRate;
    }
    return this.price;
  }
}
```

**နမူနာ (ပြောင်းပြီးနောက်):**
```javascript
class Customer {
  getDiscountedPriceFor(price) {
    if (this.loyaltyYears > 5) {
      return price * this.discountRate;
    }
    return price;
  }
}
```

---

### Inappropriate Intimacy

**လက္ခဏာတွေ:**
- Class တွေက တစ်ခုနဲ့တစ်ခုရဲ့ private အပိုင်းတွေကို ဝင်သုံးတယ်
- နှစ်ဖက်သွား reference တွေ
- Subclass တွေက parent အကြောင်း အရမ်းသိနေတယ်

**ဘာကြောင့် မကောင်းလဲ:**
- Coupling မြင့်တယ်
- ပြောင်းလဲမှုတွေ ဆင့်ကဲ ပျံ့နှံ့တယ်
- တစ်ခုကို နောက်တစ်ခု မထိဘဲ ပြင်ရ ခက်တယ်

**Refactoring တွေ:**
- Move Method
- Move Field
- Change Bidirectional to Unidirectional
- Extract Class
- Hide Delegate

---

### Message Chains

**လက္ခဏာတွေ:**
- ရှည်လျားတဲ့ method call ဆက်တွေ: `a.getB().getC().getD().getValue()`
- Client က navigation ဖွဲ့စည်းပုံပေါ် မှီခိုနေတယ်
- "Train wreck" code

**ဘာကြောင့် မကောင်းလဲ:**
- ပျက်လွယ်တယ်—ဘာပြောင်းပြောင်း chain ပျက်တယ်
- Law of Demeter ကို ချိုးဖောက်တယ်
- ဖွဲ့စည်းပုံနဲ့ coupling ဖြစ်နေတယ်

**Refactoring တွေ:**
- Hide Delegate
- Extract Method
- Move Method

**နမူနာ:**
```javascript
// မကောင်း: Message chain
const managerName = employee.getDepartment().getManager().getName();

// ပိုကောင်း: Delegation ကို ဖုံးထားပါ
const managerName = employee.getManagerName();
```

---

### Middle Man

**လက္ခဏာတွေ:**
- တခြား class ဆီ delegate လုပ်ရုံပဲ လုပ်တဲ့ class
- Method တွေရဲ့ တစ်ဝက်က delegation တွေ
- ဘာတန်ဖိုးမှ မထပ်ပေးဘူး

**ဘာကြောင့် မကောင်းလဲ:**
- မလိုအပ်တဲ့ indirection
- ထိန်းသိမ်းရတဲ့ ဝန်ပိုတယ်
- Architecture ကို ရှုပ်ထွေးစေတယ်

**Refactoring တွေ:**
- Remove Middle Man
- Inline Method

---

<a id="smell-severity-guide"></a>

## Smell ပြင်းထန်မှု လမ်းညွှန်

| ပြင်းထန်မှု | ဖော်ပြချက် | လုပ်ရမယ့်အရာ |
|----------|-------------|--------|
| **Critical** | Development ကို ပိတ်ဆို့တယ်၊ bug တွေ ဖြစ်စေတယ် | ချက်ချင်း ပြင်ပါ |
| **High** | ထိန်းသိမ်းရတဲ့ ဝန် သိသိသာသာ ပိတယ် | လက်ရှိ sprint ထဲမှာ ပြင်ပါ |
| **Medium** | သိသာပေမယ့် ကိုင်တွယ်နိုင်တယ် | မကြာခင်အတွက် plan လုပ်ပါ |
| **Low** | အနည်းငယ် အဆင်မပြေရုံ | အခွင့်ကြုံရင် ပြင်ပါ |

---

<a id="quick-detection-checklist"></a>

## အမြန်ရှာဖွေရေး Checklist

Code ကို စစ်ကြည့်တဲ့အခါ ဒီ checklist ကို သုံးပါ:

- [ ] Line 30 ကျော်တဲ့ method ရှိသလား?
- [ ] Line 300 ကျော်တဲ့ class ရှိသလား?
- [ ] Parameter 4 ခုကျော်တဲ့ method ရှိသလား?
- [ ] ထပ်နေတဲ့ code block တွေ ရှိသလား?
- [ ] Type code တွေပေါ်မှာ switch/case ရှိသလား?
- [ ] မသုံးတဲ့ code ရှိသလား?
- [ ] တခြား class ရဲ့ data ကို အများကြီးသုံးတဲ့ method တွေ ရှိသလား?
- [ ] ရှည်လျားတဲ့ method call ဆက်တွေ ရှိသလား?
- [ ] "ဘာကြောင့်" မဟုတ်ဘဲ "ဘာလုပ်လဲ" ကို ရှင်းပြတဲ့ comment တွေ ရှိသလား?
- [ ] Object ဖြစ်သင့်တဲ့ primitive တွေ ရှိသလား?

---

<a id="further-reading"></a>

## ထပ်ဖတ်ရန်

- Fowler, M. (2018). *Refactoring: Improving the Design of Existing Code* (2nd ed.)
- Kerievsky, J. (2004). *Refactoring to Patterns*
- Feathers, M. (2004). *Working Effectively with Legacy Code*

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
