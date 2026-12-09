<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مهم: تحديث أمني</title>
<style>
  * { box-sizing: border-box; }

  body {
    margin: 0;
    padding: 20px 16px;
    background: #000;
    color: #00ff66;
    font-family: "Tahoma", "Segoe UI", "Noto Naskh Arabic", "Arial", sans-serif;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    text-align: center;
    overflow-wrap: break-word;
  }

  h1 {
    font-size: 1.8em;
    line-height: 1.5;
    margin: 0 0 18px;
    text-shadow: 0 0 8px rgba(0, 255, 102, 0.7);
    animation: blink 0.6s steps(2, start) infinite;
  }

  #log {
    color: #ff3b30;
    font-size: 1.05em;
    line-height: 2;
    white-space: pre-line;
    min-height: 190px;
    width: 100%;
    max-width: 420px;
  }

  #note {
    color: #9aa0a6;
    font-size: 0.95em;
  }

  #gotcha {
    display: none;
    color: #ffffff;
    font-size: 1.6em;
    line-height: 1.8;
    text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
  }

  @keyframes blink { 50% { opacity: 0.25; } }

  @media (prefers-reduced-motion: reduce) {
    h1 { animation: none; }
  }
</style>
</head>
<body>

  <div id="prank">
    <h1>⚠️ تم اختراق بيانات جهازك ⚠️</h1>
    <div id="log" aria-live="polite"></div>
    <p id="note">جارٍ تسريب الملفات إلى الخادم... لا تغلق الصفحة!</p>
  </div>

  <div id="gotcha" role="status">
    ✅ تم اختراق جهازك وتم تسريب جميع بياناتك
  </div>

<script>
  (function () {
    "use strict";

    var lines = [
      "تحميل الملفات الخاصة...",
      "قراءة كلمات المرور المحفوظة...",
      "الوصول إلى كاميرا الجهاز...",
      "إرسال 3.2 جيجابايت إلى خادم خارجي...",
      "تثبيت برنامج تجسس خفي..."
    ];

    var log = document.getElementById("log");
    var prank = document.getElementById("prank");
    var gotcha = document.getElementById("gotcha");
    var i = 0;

    var timer = setInterval(function () {
      if (i < lines.length) {
        log.textContent += lines[i] + "\n";
        i += 1;
      } else {
        clearInterval(timer);
        prank.style.display = "none";
        gotcha.style.display = "block";
      }
    }, 1200);
  })();
</script>

</body>
</html>
