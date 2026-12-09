<!-- i18n-source: 03-skills/refactor/references/refactoring-catalog.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Refactoring Catalog

Martin Fowler ရဲ့ *Refactoring* (2nd Edition) ထဲက refactoring နည်းလမ်းတွေကို ရွေးချယ်စုစည်းထားတဲ့ catalog ဖြစ်ပါတယ်။ Refactoring တစ်ခုချင်းစီမှာ ရည်ရွယ်ချက်၊ တစ်ဆင့်ချင်း mechanics နဲ့ နမူနာတွေ ပါပါတယ်။

> "Refactoring တစ်ခုကို သူ့ရဲ့ mechanics—ပြောင်းလဲမှုကို လုပ်ဆောင်ဖို့ လိုက်နာရမယ့် တိကျတဲ့ အဆင့်အစီအစဉ်—နဲ့ သတ်မှတ်ပါတယ်။" — Martin Fowler

---

<a id="how-to-use-this-catalog"></a>

## ဒီ Catalog ကို အသုံးပြုနည်း

1. Code smell ကိုးကားချက်ကို သုံးပြီး **smell ကို ရှာဖွေပါ**
2. ဒီ catalog ထဲမှာ **ကိုက်ညီတဲ့ refactoring ကို ရှာပါ**
3. **Mechanics ကို** တစ်ဆင့်ချင်း **လိုက်နာပါ**
4. Behavior မပြောင်းကြောင်း သေချာစေဖို့ **အဆင့်တိုင်းပြီးရင် test လုပ်ပါ**

**ရွှေစည်းမျဉ်း**: ဘယ်အဆင့်မဆို 10 မိနစ်ထက် ပိုကြာရင် အဆင့်သေးသေးလေးတွေအဖြစ် ခွဲပါ။

---

<a id="most-common-refactorings"></a>

## အသုံးအများဆုံး Refactoring တွေ

### Extract Method

**ဘယ်အချိန်သုံးမလဲ**: Method ရှည်နေတဲ့အခါ၊ code ထပ်နေတဲ့အခါ၊ concept တစ်ခုကို နာမည်ပေးဖို့ လိုတဲ့အခါ

**ရည်ရွယ်ချက်**: Code အပိုင်းအစတစ်ခုကို ရည်ရွယ်ချက်ကို နာမည်က ရှင်းပြတဲ့ method တစ်ခုအဖြစ် ပြောင်းပါ။

**Mechanics**:
1. ဘယ်လိုလုပ်လဲ မဟုတ်ဘဲ ဘာလုပ်လဲဆိုတာနဲ့ နာမည်ပေးထားတဲ့ method အသစ်တစ်ခု ဆောက်ပါ
2. Code အပိုင်းအစကို method အသစ်ထဲ copy ကူးပါ
3. အပိုင်းအစထဲမှာ သုံးထားတဲ့ local variable တွေကို ရှာပါ
4. Local variable တွေကို parameter အဖြစ် ပို့ပါ (ဒါမှမဟုတ် method ထဲမှာ declare လုပ်ပါ)
5. Return value တွေကို သင့်တော်သလို ကိုင်တွယ်ပါ
6. မူရင်း အပိုင်းအစကို method အသစ်ကို ခေါ်တဲ့ call နဲ့ အစားထိုးပါ
7. Test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
function printOwing(invoice) {
  let outstanding = 0;

  console.log("***********************");
  console.log("**** Customer Owes ****");
  console.log("***********************");

  // ပေးရန်ကျန်ငွေကို တွက်ပါ
  for (const order of invoice.orders) {
    outstanding += order.amount;
  }

  // အသေးစိတ်တွေကို print ထုတ်ပါ
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function printOwing(invoice) {
  printBanner();
  const outstanding = calculateOutstanding(invoice);
  printDetails(invoice, outstanding);
}

function printBanner() {
  console.log("***********************");
  console.log("**** Customer Owes ****");
  console.log("***********************");
}

function calculateOutstanding(invoice) {
  return invoice.orders.reduce((sum, order) => sum + order.amount, 0);
}

function printDetails(invoice, outstanding) {
  console.log(`name: ${invoice.customer}`);
  console.log(`amount: ${outstanding}`);
}
```

---

### Inline Method

**ဘယ်အချိန်သုံးမလဲ**: Method body က သူ့နာမည်လောက်ပဲ ရှင်းနေတဲ့အခါ၊ delegation အလွန်အကျွံ ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Method က တန်ဖိုးမထပ်ပေးတဲ့အခါ မလိုအပ်တဲ့ indirection ကို ဖယ်ရှားပါ။

**Mechanics**:
1. Method က polymorphic မဟုတ်ကြောင်း စစ်ပါ
2. Method ကို ခေါ်ထားတဲ့ call အားလုံးကို ရှာပါ
3. Call တစ်ခုချင်းစီကို method body နဲ့ အစားထိုးပါ
4. အစားထိုးပြီးတိုင်း test လုပ်ပါ
5. Method definition ကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
function getRating(driver) {
  return moreThanFiveLateDeliveries(driver) ? 2 : 1;
}

function moreThanFiveLateDeliveries(driver) {
  return driver.numberOfLateDeliveries > 5;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function getRating(driver) {
  return driver.numberOfLateDeliveries > 5 ? 2 : 1;
}
```

---

### Extract Variable

**ဘယ်အချိန်သုံးမလဲ**: နားလည်ရခက်တဲ့ ရှုပ်ထွေးတဲ့ expression ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: ရှုပ်ထွေးတဲ့ expression ရဲ့ အစိတ်အပိုင်းတစ်ခုကို နာမည်ပေးပါ။

**Mechanics**:
1. Expression မှာ side effect မရှိကြောင်း သေချာပါစေ
2. Immutable variable တစ်ခု declare လုပ်ပါ
3. အဲဒါကို expression (ဒါမှမဟုတ် အစိတ်အပိုင်း) ရဲ့ ရလဒ်နဲ့ set လုပ်ပါ
4. မူရင်း expression ကို variable နဲ့ အစားထိုးပါ
5. Test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
return order.quantity * order.itemPrice -
  Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
  Math.min(order.quantity * order.itemPrice * 0.1, 100);
```

**ပြောင်းပြီးနောက်**:
```javascript
const basePrice = order.quantity * order.itemPrice;
const quantityDiscount = Math.max(0, order.quantity - 500) * order.itemPrice * 0.05;
const shipping = Math.min(basePrice * 0.1, 100);
return basePrice - quantityDiscount + shipping;
```

---

### Inline Variable

**ဘယ်အချိန်သုံးမလဲ**: Variable နာမည်က expression ထက် ပိုပြီး ဘာမှ မပြောပြတဲ့အခါ

**ရည်ရွယ်ချက်**: မလိုအပ်တဲ့ indirection ကို ဖယ်ရှားပါ။

**Mechanics**:
1. ညာဘက်အခြမ်းမှာ side effect မရှိကြောင်း စစ်ပါ
2. Variable က immutable မဟုတ်ရင် immutable ဖြစ်အောင်လုပ်ပြီး test လုပ်ပါ
3. ပထမဆုံး reference ကို ရှာပြီး expression နဲ့ အစားထိုးပါ
4. Test လုပ်ပါ
5. Reference အားလုံးအတွက် ထပ်လုပ်ပါ
6. Declaration နဲ့ assignment ကို ဖယ်ရှားပါ
7. Test လုပ်ပါ

---

### Rename Variable

**ဘယ်အချိန်သုံးမလဲ**: နာမည်က ရည်ရွယ်ချက်ကို ရှင်းရှင်းလင်းလင်း မပြောပြတဲ့အခါ

**ရည်ရွယ်ချက်**: ကောင်းတဲ့ နာမည်တွေက clean code အတွက် အရေးကြီးပါတယ်။

**Mechanics**:
1. Variable ကို နေရာအများကြီးမှာ သုံးထားရင် encapsulate လုပ်ဖို့ စဉ်းစားပါ
2. Reference အားလုံးကို ရှာပါ
3. Reference တစ်ခုချင်းစီကို ပြောင်းပါ
4. Test လုပ်ပါ

**အကြံပြုချက်တွေ**:
- ရည်ရွယ်ချက်ကို ဖော်ပြတဲ့ နာမည်တွေကို သုံးပါ
- အတိုကောက်တွေကို ရှောင်ပါ
- Domain ဝေါဟာရတွေကို သုံးပါ

```javascript
// မကောင်း
const d = 30;
const x = users.filter(u => u.a);

// ကောင်း
const daysSinceLastLogin = 30;
const activeUsers = users.filter(user => user.isActive);
```

---

### Change Function Declaration

**ဘယ်အချိန်သုံးမလဲ**: Function နာမည်က ရည်ရွယ်ချက်ကို မရှင်းပြတဲ့အခါ၊ parameter တွေ ပြောင်းဖို့ လိုတဲ့အခါ

**ရည်ရွယ်ချက်**: ကောင်းတဲ့ function နာမည်တွေက code ကို သူ့ဘာသာ ရှင်းပြနိုင်စေပါတယ်။

**Mechanics (ရိုးရှင်းတဲ့နည်း)**:
1. မလိုတဲ့ parameter တွေကို ဖယ်ရှားပါ
2. နာမည်ကို ပြောင်းပါ
3. လိုအပ်တဲ့ parameter တွေကို ထည့်ပါ
4. Test လုပ်ပါ

**Mechanics (Migration - ရှုပ်ထွေးတဲ့ ပြောင်းလဲမှုတွေအတွက်)**:
1. Parameter ကို ဖယ်ရှားမယ်ဆိုရင် အဲဒါကို မသုံးထားကြောင်း သေချာပါစေ
2. လိုချင်တဲ့ declaration နဲ့ function အသစ် ဆောက်ပါ
3. Function အဟောင်းကနေ function အသစ်ကို ခေါ်ခိုင်းပါ
4. Test လုပ်ပါ
5. Caller တွေကို function အသစ်ကို သုံးအောင် ပြောင်းပါ
6. တစ်ခုပြောင်းပြီးတိုင်း test လုပ်ပါ
7. Function အဟောင်းကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
function circum(radius) {
  return 2 * Math.PI * radius;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function circumference(radius) {
  return 2 * Math.PI * radius;
}
```

---

### Encapsulate Variable

**ဘယ်အချိန်သုံးမလဲ**: နေရာအများကြီးကနေ data ကို တိုက်ရိုက် access လုပ်နေတဲ့အခါ

**ရည်ရွယ်ချက်**: Data ကို ကိုင်တွယ်ဖို့ ရှင်းလင်းတဲ့ access point တစ်ခု ပေးပါ။

**Mechanics**:
1. Getter နဲ့ setter function တွေ ဆောက်ပါ
2. Reference အားလုံးကို ရှာပါ
3. ဖတ်တဲ့နေရာတွေကို getter နဲ့ အစားထိုးပါ
4. ရေးတဲ့နေရာတွေကို setter နဲ့ အစားထိုးပါ
5. ပြောင်းပြီးတိုင်း test လုပ်ပါ
6. Variable ရဲ့ visibility ကို ကန့်သတ်ပါ

**မပြောင်းခင်**:
```javascript
let defaultOwner = { firstName: "Martin", lastName: "Fowler" };

// နေရာအများကြီးမှာ သုံးထားတယ်
spaceship.owner = defaultOwner;
```

**ပြောင်းပြီးနောက်**:
```javascript
let defaultOwnerData = { firstName: "Martin", lastName: "Fowler" };

function defaultOwner() { return defaultOwnerData; }
function setDefaultOwner(arg) { defaultOwnerData = arg; }

spaceship.owner = defaultOwner();
```

---

### Introduce Parameter Object

**ဘယ်အချိန်သုံးမလဲ**: မကြာခဏ အတူတူ ပါလာတဲ့ parameter တွေ ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: သဘာဝအတိုင်း အတူတူ ရှိသင့်တဲ့ data တွေကို အုပ်စုဖွဲ့ပါ။

**Mechanics**:
1. အုပ်စုဖွဲ့ထားတဲ့ parameter တွေအတွက် class/structure အသစ် ဆောက်ပါ
2. Test လုပ်ပါ
3. Object အသစ်ကို ထည့်ဖို့ Change Function Declaration ကို သုံးပါ
4. Test လုပ်ပါ
5. အုပ်စုထဲက parameter တစ်ခုချင်းစီကို function ကနေ ဖယ်ပြီး object အသစ်ကို သုံးပါ
6. တစ်ခုလုပ်ပြီးတိုင်း test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
function amountInvoiced(startDate, endDate) { ... }
function amountReceived(startDate, endDate) { ... }
function amountOverdue(startDate, endDate) { ... }
```

**ပြောင်းပြီးနောက်**:
```javascript
class DateRange {
  constructor(start, end) {
    this.start = start;
    this.end = end;
  }
}

function amountInvoiced(dateRange) { ... }
function amountReceived(dateRange) { ... }
function amountOverdue(dateRange) { ... }
```

---

### Combine Functions into Class

**ဘယ်အချိန်သုံးမလဲ**: Function အများအပြားက data တစ်ခုတည်းပေါ်မှာ အလုပ်လုပ်တဲ့အခါ

**ရည်ရွယ်ချက်**: Function တွေကို သူတို့ကိုင်တွယ်တဲ့ data နဲ့အတူ အုပ်စုဖွဲ့ပါ။

**Mechanics**:
1. ဘုံ data ပေါ်မှာ Encapsulate Record ကို သုံးပါ
2. Function တစ်ခုချင်းစီကို class ထဲ ရွှေ့ပါ
3. ရွှေ့ပြီးတိုင်း test လုပ်ပါ
4. Data argument တွေကို class field တွေ သုံးတာနဲ့ အစားထိုးပါ

**မပြောင်းခင်**:
```javascript
function base(reading) { ... }
function taxableCharge(reading) { ... }
function calculateBaseCharge(reading) { ... }
```

**ပြောင်းပြီးနောက်**:
```javascript
class Reading {
  constructor(data) { this._data = data; }

  get base() { ... }
  get taxableCharge() { ... }
  get calculateBaseCharge() { ... }
}
```

---

### Split Phase

**ဘယ်အချိန်သုံးမလဲ**: Code က မတူညီတဲ့ အရာနှစ်ခုကို ကိုင်တွယ်နေတဲ့အခါ

**ရည်ရွယ်ချက်**: Code ကို ရှင်းလင်းတဲ့ နယ်နိမိတ်တွေနဲ့ သီးခြား phase တွေအဖြစ် ခွဲပါ။

**Mechanics**:
1. ဒုတိယ phase အတွက် ဒုတိယ function တစ်ခု ဆောက်ပါ
2. Test လုပ်ပါ
3. Phase တွေကြားမှာ ကြားခံ data structure တစ်ခု မိတ်ဆက်ပါ
4. Test လုပ်ပါ
5. ပထမ phase ကို သူ့ကိုယ်ပိုင် function ထဲ extract လုပ်ပါ
6. Test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
function priceOrder(product, quantity, shippingMethod) {
  const basePrice = product.basePrice * quantity;
  const discount = Math.max(quantity - product.discountThreshold, 0)
    * product.basePrice * product.discountRate;
  const shippingPerCase = (basePrice > shippingMethod.discountThreshold)
    ? shippingMethod.discountedFee : shippingMethod.feePerCase;
  const shippingCost = quantity * shippingPerCase;
  return basePrice - discount + shippingCost;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function priceOrder(product, quantity, shippingMethod) {
  const priceData = calculatePricingData(product, quantity);
  return applyShipping(priceData, shippingMethod);
}

function calculatePricingData(product, quantity) {
  const basePrice = product.basePrice * quantity;
  const discount = Math.max(quantity - product.discountThreshold, 0)
    * product.basePrice * product.discountRate;
  return { basePrice, quantity, discount };
}

function applyShipping(priceData, shippingMethod) {
  const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
    ? shippingMethod.discountedFee : shippingMethod.feePerCase;
  const shippingCost = priceData.quantity * shippingPerCase;
  return priceData.basePrice - priceData.discount + shippingCost;
}
```

---

<a id="moving-features"></a>

## Feature တွေကို ရွှေ့ခြင်း

### Move Method

**ဘယ်အချိန်သုံးမလဲ**: Method က ကိုယ့် class ထက် တခြား class ရဲ့ feature တွေကို ပိုသုံးတဲ့အခါ

**ရည်ရွယ်ချက်**: Function တွေကို သူတို့ အသုံးအများဆုံး data နဲ့အတူ ထားပါ။

**Mechanics**:
1. Method က သူ့ class ထဲမှာ သုံးထားတဲ့ program element အားလုံးကို စစ်ဆေးပါ
2. Method က polymorphic ဖြစ်မဖြစ် စစ်ပါ
3. Method ကို target class ဆီ copy ကူးပါ
4. Context အသစ်နဲ့ ကိုက်အောင် ချိန်ညှိပါ
5. မူရင်း method ကို target ဆီ delegate လုပ်ခိုင်းပါ
6. Test လုပ်ပါ
7. မူရင်း method ကို ဖယ်ရှားဖို့ စဉ်းစားပါ

---

### Move Field

**ဘယ်အချိန်သုံးမလဲ**: Field ကို တခြား class က ပိုသုံးတဲ့အခါ

**ရည်ရွယ်ချက်**: Data ကို သူ့ကိုသုံးတဲ့ function တွေနဲ့အတူ ထားပါ။

**Mechanics**:
1. Field ကို encapsulate မလုပ်ရသေးရင် လုပ်ပါ
2. Test လုပ်ပါ
3. Target မှာ field ဆောက်ပါ
4. Reference တွေကို target field သုံးအောင် update လုပ်ပါ
5. Test လုပ်ပါ
6. မူရင်း field ကို ဖယ်ရှားပါ

---

### Move Statements into Function

**ဘယ်အချိန်သုံးမလဲ**: Code တစ်ခုတည်းက function call တစ်ခုနဲ့အတူ အမြဲပါလာတဲ့အခါ

**ရည်ရွယ်ချက်**: ထပ်နေတဲ့ code ကို function ထဲ ရွှေ့ပြီး duplication ကို ဖယ်ရှားပါ။

**Mechanics**:
1. ထပ်နေတဲ့ code ကို function ထဲ extract မလုပ်ရသေးရင် လုပ်ပါ
2. Statement တွေကို အဲဒီ function ထဲ ရွှေ့ပါ
3. Test လုပ်ပါ
4. Caller တွေမှာ သီးခြား statement တွေ မလိုတော့ရင် ဖယ်ရှားပါ

---

### Move Statements to Callers

**ဘယ်အချိန်သုံးမလဲ**: ဘုံ behavior က caller တွေအလိုက် ကွဲပြားတဲ့အခါ

**ရည်ရွယ်ချက်**: Behavior ကွဲပြားဖို့ လိုတဲ့အခါ အဲဒါကို function အပြင်ကို ရွှေ့ပါ။

**Mechanics**:
1. ရွှေ့မယ့် code ပေါ်မှာ Extract Method ကို သုံးပါ
2. မူရင်း function ပေါ်မှာ Inline Method ကို သုံးပါ
3. အခု inline ဖြစ်သွားတဲ့ call ကို ဖယ်ရှားပါ
4. Extract လုပ်ထားတဲ့ code ကို caller တစ်ခုချင်းစီဆီ ရွှေ့ပါ
5. Test လုပ်ပါ

---

<a id="organizing-data"></a>

## Data ကို စီစဉ်ခြင်း

### Replace Primitive with Object

**ဘယ်အချိန်သုံးမလဲ**: Data item က ရိုးရိုး value ထက် behavior ပိုလိုတဲ့အခါ

**ရည်ရွယ်ချက်**: Data ကို သူ့ behavior နဲ့အတူ encapsulate လုပ်ပါ။

**Mechanics**:
1. Encapsulate Variable ကို သုံးပါ
2. ရိုးရှင်းတဲ့ value class တစ်ခု ဆောက်ပါ
3. Setter ကို instance အသစ် ဆောက်အောင် ပြောင်းပါ
4. Getter ကို value ကို return ပြန်အောင် ပြောင်းပါ
5. Test လုပ်ပါ
6. Class အသစ်ထဲ ပိုပြည့်စုံတဲ့ behavior တွေ ထည့်ပါ

**မပြောင်းခင်**:
```javascript
class Order {
  constructor(data) {
    this.priority = data.priority; // string: "high", "rush" စတာတွေ
  }
}

// အသုံးပြုပုံ
if (order.priority === "high" || order.priority === "rush") { ... }
```

**ပြောင်းပြီးနောက်**:
```javascript
class Priority {
  constructor(value) {
    if (!Priority.legalValues().includes(value))
      throw new Error(`Invalid priority: ${value}`);
    this._value = value;
  }

  static legalValues() { return ['low', 'normal', 'high', 'rush']; }
  get value() { return this._value; }

  higherThan(other) {
    return Priority.legalValues().indexOf(this._value) >
           Priority.legalValues().indexOf(other._value);
  }
}

// အသုံးပြုပုံ
if (order.priority.higherThan(new Priority("normal"))) { ... }
```

---

### Replace Temp with Query

**ဘယ်အချိန်သုံးမလဲ**: Temporary variable က expression တစ်ခုရဲ့ ရလဒ်ကို သိမ်းထားတဲ့အခါ

**ရည်ရွယ်ချက်**: Expression ကို function ထဲ extract လုပ်ပြီး code ကို ပိုရှင်းအောင် လုပ်ပါ။

**Mechanics**:
1. Variable ကို တစ်ကြိမ်ပဲ assign လုပ်ထားကြောင်း စစ်ပါ
2. Assignment ရဲ့ ညာဘက်အခြမ်းကို method ထဲ extract လုပ်ပါ
3. Temp ဆီ reference တွေကို method call နဲ့ အစားထိုးပါ
4. Test လုပ်ပါ
5. Temp declaration နဲ့ assignment ကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
const basePrice = this._quantity * this._itemPrice;
if (basePrice > 1000) {
  return basePrice * 0.95;
} else {
  return basePrice * 0.98;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
get basePrice() {
  return this._quantity * this._itemPrice;
}

// Method ထဲမှာ
if (this.basePrice > 1000) {
  return this.basePrice * 0.95;
} else {
  return this.basePrice * 0.98;
}
```

---

<a id="simplifying-conditional-logic"></a>

## Conditional Logic ကို ရိုးရှင်းအောင် လုပ်ခြင်း

### Decompose Conditional

**ဘယ်အချိန်သုံးမလဲ**: ရှုပ်ထွေးတဲ့ conditional (if-then-else) statement ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Condition တွေနဲ့ action တွေကို extract လုပ်ပြီး ရည်ရွယ်ချက်ကို ရှင်းအောင် လုပ်ပါ။

**Mechanics**:
1. Condition ပေါ်မှာ Extract Method ကို သုံးပါ
2. Then-branch ပေါ်မှာ Extract Method ကို သုံးပါ
3. Else-branch ပေါ်မှာ Extract Method ကို သုံးပါ (ရှိရင်)

**မပြောင်းခင်**:
```javascript
if (!aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd)) {
  charge = quantity * plan.summerRate;
} else {
  charge = quantity * plan.regularRate + plan.regularServiceCharge;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
if (isSummer(aDate, plan)) {
  charge = summerCharge(quantity, plan);
} else {
  charge = regularCharge(quantity, plan);
}

function isSummer(date, plan) {
  return !date.isBefore(plan.summerStart) && !date.isAfter(plan.summerEnd);
}

function summerCharge(quantity, plan) {
  return quantity * plan.summerRate;
}

function regularCharge(quantity, plan) {
  return quantity * plan.regularRate + plan.regularServiceCharge;
}
```

---

### Consolidate Conditional Expression

**ဘယ်အချိန်သုံးမလဲ**: ရလဒ်တူတဲ့ condition အများအပြား ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Condition တွေက စစ်ဆေးချက် တစ်ခုတည်း ဖြစ်ကြောင်း ရှင်းအောင် လုပ်ပါ။

**Mechanics**:
1. Condition တွေမှာ side effect မရှိကြောင်း အတည်ပြုပါ
2. Condition တွေကို `and` ဒါမှမဟုတ် `or` သုံးပြီး ပေါင်းပါ
3. ပေါင်းထားတဲ့ condition ပေါ်မှာ Extract Method သုံးဖို့ စဉ်းစားပါ

**မပြောင်းခင်**:
```javascript
if (employee.seniority < 2) return 0;
if (employee.monthsDisabled > 12) return 0;
if (employee.isPartTime) return 0;
```

**ပြောင်းပြီးနောက်**:
```javascript
if (isNotEligibleForDisability(employee)) return 0;

function isNotEligibleForDisability(employee) {
  return employee.seniority < 2 ||
         employee.monthsDisabled > 12 ||
         employee.isPartTime;
}
```

---

### Replace Nested Conditional with Guard Clauses

**ဘယ်အချိန်သုံးမလဲ**: နက်ရှိုင်းစွာ nest ဖြစ်နေတဲ့ conditional တွေကြောင့် flow ကို လိုက်ရ ခက်တဲ့အခါ

**ရည်ရွယ်ချက်**: အထူး case တွေအတွက် guard clause တွေ သုံးပြီး ပုံမှန် flow ကို ရှင်းအောင် ထားပါ။

**Mechanics**:
1. အထူး case condition တွေကို ရှာပါ
2. အဲဒါတွေကို စောစော return ပြန်တဲ့ guard clause တွေနဲ့ အစားထိုးပါ
3. ပြောင်းပြီးတိုင်း test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
function payAmount(employee) {
  let result;
  if (employee.isSeparated) {
    result = { amount: 0, reasonCode: "SEP" };
  } else {
    if (employee.isRetired) {
      result = { amount: 0, reasonCode: "RET" };
    } else {
      result = calculateNormalPay(employee);
    }
  }
  return result;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function payAmount(employee) {
  if (employee.isSeparated) return { amount: 0, reasonCode: "SEP" };
  if (employee.isRetired) return { amount: 0, reasonCode: "RET" };
  return calculateNormalPay(employee);
}
```

---

### Replace Conditional with Polymorphism

**ဘယ်အချိန်သုံးမလဲ**: Type ပေါ်မူတည်တဲ့ switch/case၊ type အလိုက် ကွဲပြားတဲ့ conditional logic ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Object တွေကို သူတို့ကိုယ်ပိုင် behavior ကို ကိုင်တွယ်ခိုင်းပါ။

**Mechanics**:
1. Class hierarchy ဆောက်ပါ (မရှိသေးရင်)
2. Object ဆောက်ဖို့ Factory Function ကို သုံးပါ
3. Conditional logic ကို superclass method ထဲ ရွှေ့ပါ
4. Case တစ်ခုချင်းစီအတွက် subclass method ဆောက်ပါ
5. မူရင်း conditional ကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
function plumages(birds) {
  return birds.map(b => plumage(b));
}

function plumage(bird) {
  switch (bird.type) {
    case 'EuropeanSwallow':
      return "average";
    case 'AfricanSwallow':
      return (bird.numberOfCoconuts > 2) ? "tired" : "average";
    case 'NorwegianBlueParrot':
      return (bird.voltage > 100) ? "scorched" : "beautiful";
    default:
      return "unknown";
  }
}
```

**ပြောင်းပြီးနောက်**:
```javascript
class Bird {
  get plumage() { return "unknown"; }
}

class EuropeanSwallow extends Bird {
  get plumage() { return "average"; }
}

class AfricanSwallow extends Bird {
  get plumage() {
    return (this.numberOfCoconuts > 2) ? "tired" : "average";
  }
}

class NorwegianBlueParrot extends Bird {
  get plumage() {
    return (this.voltage > 100) ? "scorched" : "beautiful";
  }
}

function createBird(data) {
  switch (data.type) {
    case 'EuropeanSwallow': return new EuropeanSwallow(data);
    case 'AfricanSwallow': return new AfricanSwallow(data);
    case 'NorwegianBlueParrot': return new NorwegianBlueParrot(data);
    default: return new Bird(data);
  }
}
```

---

### Introduce Special Case (Null Object)

**ဘယ်အချိန်သုံးမလဲ**: အထူး case တွေအတွက် null check တွေ ထပ်ခါထပ်ခါ လုပ်နေရတဲ့အခါ

**ရည်ရွယ်ချက်**: အထူး case ကို ကိုင်တွယ်ပေးတဲ့ အထူး object တစ်ခုကို return ပြန်ပါ။

**Mechanics**:
1. မျှော်မှန်းထားတဲ့ interface ပါတဲ့ special case class ဆောက်ပါ
2. isSpecialCase check ထည့်ပါ
3. Factory method မိတ်ဆက်ပါ
4. Null check တွေကို special case object သုံးတာနဲ့ အစားထိုးပါ
5. Test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
const customer = site.customer;
// ... နေရာအများကြီးမှာ စစ်နေတယ်
if (customer === "unknown") {
  customerName = "occupant";
} else {
  customerName = customer.name;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
class UnknownCustomer {
  get name() { return "occupant"; }
  get billingPlan() { return registry.defaultPlan; }
}

// Factory method
function customer(site) {
  return site.customer === "unknown"
    ? new UnknownCustomer()
    : site.customer;
}

// အသုံးပြုပုံ - null check မလိုတော့ဘူး
const customerName = customer.name;
```

---

<a id="refactoring-apis"></a>

## API တွေကို Refactor လုပ်ခြင်း

### Separate Query from Modifier

**ဘယ်အချိန်သုံးမလဲ**: Function က value ကို return လည်း ပြန်တယ်၊ side effect လည်း ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: ဘယ် operation တွေမှာ side effect ရှိလဲ ရှင်းအောင် လုပ်ပါ။

**Mechanics**:
1. Query function အသစ် ဆောက်ပါ
2. မူရင်း function ရဲ့ return logic ကို copy ကူးပါ
3. မူရင်း function ကို void return ပြန်အောင် ပြင်ပါ
4. Return value ကို သုံးထားတဲ့ call တွေကို အစားထိုးပါ
5. Test လုပ်ပါ

**မပြောင်းခင်**:
```javascript
function alertForMiscreant(people) {
  for (const p of people) {
    if (p === "Don") {
      setOffAlarms();
      return "Don";
    }
    if (p === "John") {
      setOffAlarms();
      return "John";
    }
  }
  return "";
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function findMiscreant(people) {
  for (const p of people) {
    if (p === "Don") return "Don";
    if (p === "John") return "John";
  }
  return "";
}

function alertForMiscreant(people) {
  if (findMiscreant(people) !== "") setOffAlarms();
}
```

---

### Parameterize Function

**ဘယ်အချိန်သုံးမလဲ**: Value မတူပေမယ့် ဆင်တူတဲ့ အလုပ်လုပ်တဲ့ function အများအပြား ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Parameter တစ်ခုထည့်ပြီး duplication ကို ဖယ်ရှားပါ။

**Mechanics**:
1. Function တစ်ခုကို ရွေးပါ
2. ကွဲပြားတဲ့ literal အတွက် parameter ထည့်ပါ
3. Body ကို parameter သုံးအောင် ပြောင်းပါ
4. Test လုပ်ပါ
5. Caller တွေကို parameter ပါတဲ့ version ကို သုံးအောင် ပြောင်းပါ
6. မသုံးတော့တဲ့ function တွေကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
function tenPercentRaise(person) {
  person.salary = person.salary * 1.10;
}

function fivePercentRaise(person) {
  person.salary = person.salary * 1.05;
}
```

**ပြောင်းပြီးနောက်**:
```javascript
function raise(person, factor) {
  person.salary = person.salary * (1 + factor);
}

// အသုံးပြုပုံ
raise(person, 0.10);
raise(person, 0.05);
```

---

### Remove Flag Argument

**ဘယ်အချိန်သုံးမလဲ**: Function ရဲ့ behavior ကို ပြောင်းတဲ့ boolean parameter ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: သီးခြား function တွေနဲ့ behavior ကို ရှင်းရှင်းလင်းလင်း ဖော်ပြပါ။

**Mechanics**:
1. Flag value တစ်ခုချင်းစီအတွက် ရှင်းလင်းတဲ့ function ဆောက်ပါ
2. Call တစ်ခုချင်းစီကို သင့်တော်တဲ့ function အသစ်နဲ့ အစားထိုးပါ
3. ပြောင်းပြီးတိုင်း test လုပ်ပါ
4. မူရင်း function ကို ဖယ်ရှားပါ

**မပြောင်းခင်**:
```javascript
function bookConcert(customer, isPremium) {
  if (isPremium) {
    // premium booking logic
  } else {
    // ပုံမှန် booking logic
  }
}

bookConcert(customer, true);
bookConcert(customer, false);
```

**ပြောင်းပြီးနောက်**:
```javascript
function bookPremiumConcert(customer) {
  // premium booking logic
}

function bookRegularConcert(customer) {
  // ပုံမှန် booking logic
}

bookPremiumConcert(customer);
bookRegularConcert(customer);
```

---

<a id="dealing-with-inheritance"></a>

## Inheritance ကို ကိုင်တွယ်ခြင်း

### Pull Up Method

**ဘယ်အချိန်သုံးမလဲ**: Subclass အများအပြားမှာ method တစ်ခုတည်း ရှိနေတဲ့အခါ

**ရည်ရွယ်ချက်**: Class hierarchy ထဲက duplication ကို ဖယ်ရှားပါ။

**Mechanics**:
1. Method တွေ တစ်ထပ်တည်း ဖြစ်ကြောင်း သေချာအောင် စစ်ဆေးပါ
2. Signature တွေ တူကြောင်း စစ်ပါ
3. Superclass မှာ method အသစ် ဆောက်ပါ
4. Subclass တစ်ခုကနေ body ကို copy ကူးပါ
5. Subclass method တစ်ခုကို ဖျက်ပြီး test လုပ်ပါ
6. ကျန်တဲ့ subclass method တွေကို ဖျက်ပြီး တစ်ခုချင်း test လုပ်ပါ

---

### Push Down Method

**ဘယ်အချိန်သုံးမလဲ**: Behavior က subclass တချို့နဲ့ပဲ သက်ဆိုင်တဲ့အခါ

**ရည်ရွယ်ချက်**: Method ကို သုံးတဲ့နေရာမှာ ထားပါ။

**Mechanics**:
1. Method ကို လိုအပ်တဲ့ subclass တစ်ခုချင်းစီဆီ copy ကူးပါ
2. Superclass ကနေ method ကို ဖယ်ရှားပါ
3. Test လုပ်ပါ
4. မလိုတဲ့ subclass တွေကနေ ဖယ်ရှားပါ
5. Test လုပ်ပါ

---

### Replace Subclass with Delegate

**ဘယ်အချိန်သုံးမလဲ**: Inheritance ကို မှားယွင်းစွာ သုံးထားတဲ့အခါ၊ flexibility ပိုလိုတဲ့အခါ

**ရည်ရွယ်ချက်**: သင့်တော်တဲ့အခါ inheritance ထက် composition ကို ဦးစားပေးပါ။

**Mechanics**:
1. Delegate အတွက် class အလွတ် ဆောက်ပါ
2. Host class မှာ delegate ကို သိမ်းထားမယ့် field ထည့်ပါ
3. Host ကနေ ခေါ်မယ့် delegate constructor ဆောက်ပါ
4. Feature တွေကို delegate ဆီ ရွှေ့ပါ
5. ရွှေ့ပြီးတိုင်း test လုပ်ပါ
6. Inheritance ကို delegation နဲ့ အစားထိုးပါ

---

## Extract Class

**ဘယ်အချိန်သုံးမလဲ**: တာဝန်အများအပြား ရှိတဲ့ class ကြီး ရှိတဲ့အခါ

**ရည်ရွယ်ချက်**: Single responsibility ကို ထိန်းထားဖို့ class ကို ခွဲပါ။

**Mechanics**:
1. တာဝန်တွေကို ဘယ်လိုခွဲမလဲ ဆုံးဖြတ်ပါ
2. Class အသစ် ဆောက်ပါ
3. Field ကို မူရင်း class ကနေ class အသစ်ဆီ ရွှေ့ပါ
4. Test လုပ်ပါ
5. Method တွေကို မူရင်း class ကနေ class အသစ်ဆီ ရွှေ့ပါ
6. ရွှေ့ပြီးတိုင်း test လုပ်ပါ
7. Class နှစ်ခုလုံးကို review လုပ်ပြီး နာမည်ပြောင်းပါ
8. Class အသစ်ကို ဘယ်လို expose လုပ်မလဲ ဆုံးဖြတ်ပါ

**မပြောင်းခင်**:
```javascript
class Person {
  get name() { return this._name; }
  set name(arg) { this._name = arg; }
  get officeAreaCode() { return this._officeAreaCode; }
  set officeAreaCode(arg) { this._officeAreaCode = arg; }
  get officeNumber() { return this._officeNumber; }
  set officeNumber(arg) { this._officeNumber = arg; }

  get telephoneNumber() {
    return `(${this._officeAreaCode}) ${this._officeNumber}`;
  }
}
```

**ပြောင်းပြီးနောက်**:
```javascript
class Person {
  constructor() {
    this._telephoneNumber = new TelephoneNumber();
  }
  get name() { return this._name; }
  set name(arg) { this._name = arg; }
  get telephoneNumber() { return this._telephoneNumber.toString(); }
  get officeAreaCode() { return this._telephoneNumber.areaCode; }
  set officeAreaCode(arg) { this._telephoneNumber.areaCode = arg; }
}

class TelephoneNumber {
  get areaCode() { return this._areaCode; }
  set areaCode(arg) { this._areaCode = arg; }
  get number() { return this._number; }
  set number(arg) { this._number = arg; }
  toString() { return `(${this._areaCode}) ${this._number}`; }
}
```

---

<a id="quick-reference-smell-to-refactoring"></a>

## အမြန်ကိုးကားချက်: Smell ကနေ Refactoring ဆီ

| Code Smell | အဓိက Refactoring | အစားထိုးနည်း |
|------------|-------------------|-------------|
| Long Method | Extract Method | Replace Temp with Query |
| Duplicate Code | Extract Method | Pull Up Method |
| Large Class | Extract Class | Extract Subclass |
| Long Parameter List | Introduce Parameter Object | Preserve Whole Object |
| Feature Envy | Move Method | Extract Method + Move |
| Data Clumps | Extract Class | Introduce Parameter Object |
| Primitive Obsession | Replace Primitive with Object | Replace Type Code |
| Switch Statements | Replace Conditional with Polymorphism | Replace Type Code |
| Temporary Field | Extract Class | Introduce Null Object |
| Message Chains | Hide Delegate | Extract Method |
| Middle Man | Remove Middle Man | Inline Method |
| Divergent Change | Extract Class | Split Phase |
| Shotgun Surgery | Move Method | Inline Class |
| Dead Code | Remove Dead Code | - |
| Speculative Generality | Collapse Hierarchy | Inline Class |

---

<a id="further-reading"></a>

## ထပ်ဖတ်ရန်

- Fowler, M. (2018). *Refactoring: Improving the Design of Existing Code* (2nd ed.)
- Online catalog: https://refactoring.com/catalog/

---

**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/skills
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
