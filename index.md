---
layout: default
title: Trading Simulator 3R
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

# Trading Simulator 3R

**تدرّب على التداول الحقيقي بدون مخاطرة.**

تجربة تداول واقعية بالكامل على بيانات تاريخية حقيقية — بدون أي أموال حقيقية.

---

## ✨ المميزات

- 📈 **٧٧ رمزاً** — أسهم سعودية وأمريكية، عملات رقمية، أزواج فوركس
- 🎯 **٤٠٠ مرحلة** (١٠٠ مرحلة لكل سوق)
- 🕯️ مخططات شموع يابانية احترافية
- 📊 مؤشرات تقنية: المتوسطات المتحركة، RSI، MACD، بولينجر باند، SuperTrend
- ⚡ رافعة مالية حتى ١٠× رأس المال الافتراضي
- 🛑 أوامر إيقاف الخسارة وجني الأرباح والأوامر المعلّقة
- 🏆 ٣٠ مستوى من Rookie إلى Legend
- 🎖️ ١١ إنجازاً للاحتفاء بتقدّمك

---

## 👥 مثالي لـ

- المبتدئين الذين يريدون تعلّم أساسيات التداول
- المتداولين الذين يريدون اختبار استراتيجياتهم
- كل من يريد فهم آلية عمل الأسواق المالية

---

## 📲 حمّل التطبيق

- [App Store](#) <!-- استبدل # برابط App Store عند النشر -->
- [Google Play](#) <!-- استبدل # برابط Play Store عند النشر -->

---

## 🔗 روابط مفيدة

- [الدعم الفني](support)
- [سياسة الخصوصية](privacy)

---

> ⚠️ **تنبيه**: هذا التطبيق للأغراض التعليمية فقط. لا توجد أموال حقيقية ولا تداول فعلي. النتائج الافتراضية لا تعكس بالضرورة أداءً مستقبلياً في الأسواق الفعلية.

</div>

<div id="en" class="lang-section hidden" dir="ltr" markdown="1">

# Trading Simulator 3R

**Practice real trading without the risk.**

A fully realistic trading experience powered by real historical market data — no real money involved.

---

## ✨ Features

- 📈 **77 symbols** — Saudi & US stocks, cryptocurrencies, and forex pairs
- 🎯 **400 stages** (100 per market)
- 🕯️ Professional Japanese candlestick charts
- 📊 Technical indicators: Moving Averages, RSI, MACD, Bollinger Bands, SuperTrend
- ⚡ Up to 10× leverage on virtual capital
- 🛑 Stop-loss, take-profit, and pending orders
- 🏆 30 progression levels from Rookie to Legend
- 🎖️ 11 achievements to celebrate your progress

---

## 👥 Perfect for

- Beginners who want to learn the basics of trading
- Traders who want to test their strategies
- Anyone who wants to understand how financial markets work

---

## 📲 Download the App

- [App Store](#)
- [Google Play](#)

---

## 🔗 Useful Links

- [Support](support)
- [Privacy Policy](privacy)

---

> ⚠️ **Disclaimer**: This app is for educational purposes only. No real money is involved and no actual trading takes place. Simulated performance does not guarantee future real-world results.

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
