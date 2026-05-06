---
layout: default
title: Support — Trading Simulator 3R
permalink: /support/
---

<style>
.lang-toggle {
  text-align: center;
  margin: 0 -30px 32px;
  padding: 14px 0;
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  z-index: 100;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}
.lang-toggle button {
  background: linear-gradient(135deg, #4FC3F7 0%, #10B981 100%);
  color: white;
  border: none;
  padding: 10px 32px;
  border-radius: 24px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.4px;
  box-shadow: 0 2px 12px rgba(79, 195, 247, 0.35);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.lang-toggle button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(79, 195, 247, 0.5);
}
.lang-toggle button:active {
  transform: translateY(0);
}
.lang-section { display: block; }
.lang-section.hidden { display: none; }
</style>

<div class="lang-toggle">
  <button id="langBtn" onclick="toggleLang()">English</button>
</div>

<div id="ar" class="lang-section" dir="rtl" markdown="1">

# الدعم الفني — Trading Simulator 3R

نحن سعداء لمساعدتك. اختر إحدى الطرق التالية للتواصل:

## 📧 تواصل معنا مباشرة

- **البريد الإلكتروني**: [abdullahalorynan@gmail.com](mailto:abdullahalorynan@gmail.com?subject=Trading%20Simulator%203R%20—%20Support)

نرد عادةً خلال **٢٤–٤٨ ساعة**.

## 🐛 الإبلاغ عن مشكلة

عند مراسلتنا بخصوص مشكلة، يفيدنا إرفاق التفاصيل التالية إن أمكن:
- نوع الجهاز ونظام التشغيل (مثال: iPhone 15, iOS 17.4)
- إصدار التطبيق
- وصف الخطوات التي أدّت للمشكلة
- لقطة شاشة للخطأ (إن وجد)

---

## ❓ أسئلة شائعة

### هل التطبيق يستخدم أموالاً حقيقية؟
**لا.** التطبيق محاكاة تعليمية بالكامل. كل المال افتراضي ولا يوجد تداول فعلي.

### هل البيانات حقيقية؟
**نعم.** نستخدم أسعاراً تاريخية حقيقية من الأسواق المالية، لكن الصفقات افتراضية.

### كيف أبدأ؟
ثبّت التطبيق، اختر السوق (أسهم سعودية، أمريكية، عملات رقمية، أو فوركس)، وابدأ بالمرحلة الأولى.

### نسيت تقدّمي بعد إعادة تثبيت التطبيق
حالياً البيانات محفوظة محلياً على الجهاز فقط. إعادة التثبيت تمسحها. نعمل على إضافة المزامنة السحابية في تحديث قادم.

### كيف أُغيّر اللغة؟
من شاشة الإعدادات داخل التطبيق.

### التطبيق يُظهر إعلانات — هل يمكن إزالتها؟
الإعلانات تساعدنا في تطوير التطبيق وإبقائه مجانياً. نسخة بدون إعلانات قد تُتاح في تحديثات قادمة.

</div>

<div id="en" class="lang-section hidden" dir="ltr" markdown="1">

# Support — Trading Simulator 3R

We're happy to help. Reach out through any of the following:

## 📧 Contact Us

- **Email**: [abdullahalorynan@gmail.com](mailto:abdullahalorynan@gmail.com?subject=Trading%20Simulator%203R%20—%20Support)

We typically respond within **24–48 hours**.

## 🐛 Report a Bug

When emailing us about an issue, please include:
- Device and OS version (e.g., iPhone 15, iOS 17.4)
- App version
- Steps to reproduce
- Screenshot if applicable

---

## ❓ FAQ

### Does the app use real money?
**No.** It's a fully educational simulation. All money is virtual; no real trading occurs.

### Is the price data real?
**Yes** — we use real historical market data, but trades are simulated.

### How do I get started?
Install the app, pick a market (Saudi/US stocks, crypto, or forex), and begin with Stage 1.

### My progress was lost after reinstalling the app.
Data is stored locally only. Reinstalling clears it. Cloud sync is on our roadmap.

### How do I change the language?
From the Settings screen inside the app.

### Can I remove ads?
Ads keep the app free. An ad-free option may be added in future updates.

</div>

<script>
function toggleLang() {
  var ar = document.getElementById('ar');
  var en = document.getElementById('en');
  var btn = document.getElementById('langBtn');

  if (ar.classList.contains('hidden')) {
    ar.classList.remove('hidden');
    en.classList.add('hidden');
    btn.textContent = 'English';
    try { localStorage.setItem('preferred_lang', 'ar'); } catch (e) {}
  } else {
    ar.classList.add('hidden');
    en.classList.remove('hidden');
    btn.textContent = 'عربي';
    try { localStorage.setItem('preferred_lang', 'en'); } catch (e) {}
  }
}

(function() {
  try {
    var lang = localStorage.getItem('preferred_lang');
    if (lang === 'en') {
      document.getElementById('ar').classList.add('hidden');
      document.getElementById('en').classList.remove('hidden');
      document.getElementById('langBtn').textContent = 'عربي';
    }
  } catch (e) {}
})();
</script>
