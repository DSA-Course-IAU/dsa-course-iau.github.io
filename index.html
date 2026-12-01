<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>درس ساختمان داده و الگوریتم</title>
<style>
@property --v { syntax: "<number>"; inherits: false; initial-value: 0; } /* lets the ring animate */
:root {
  --black: #010101;  /* Neural Black */
  --deep: #162329;   /* Deep Signal */
  --slate: #3d616d;  /* Cognitive Slate */
  --mist: #8da9ad;   /* Neural Mist */
  --paper: #dbeae5;  /* Synapse White */
  --card: #ffffff;
}
* { box-sizing: border-box; margin: 0; }
body { font-family: "Vazirmatn", "Segoe UI", Tahoma, sans-serif; background: var(--paper); color: var(--deep); line-height: 1.8; }
a { color: inherit; text-decoration: none; }
a:focus-visible { outline: 3px solid var(--slate); outline-offset: 2px; } /* keyboard focus */

.layout { display: grid; grid-template-columns: 260px 1fr; min-height: 100vh; } /* menu column + content */

/* sidebar menu */
.side { background: var(--deep); color: var(--mist); padding: 28px 18px; display: flex; flex-direction: column; gap: 28px; border-top-left-radius: 32px; }
.brand b { display: block; font-size: 28px; color: var(--paper); line-height: 1.2; }
.brand span { font-size: 13px; }
.nav { display: flex; flex-direction: column; gap: 4px; }
.nav a { padding: 10px 14px; border-radius: 10px; font-size: 15px; }
.nav a:hover { background: rgba(141, 169, 173, .14); color: var(--paper); }
.nav a[aria-current="page"] { background: var(--slate); color: var(--paper); } /* current page */
.side small { margin-top: auto; font-size: 12px; }

/* content */
.main { padding: 36px clamp(16px, 4vw, 48px) 56px; max-width: 1100px; }
h1 { font-size: clamp(24px, 4vw, 34px); line-height: 1.4; }
.sub { color: var(--slate); margin-top: 4px; }

/* this week panel */
.week { margin-top: 28px; background: var(--card); border-radius: 20px; padding: 24px; display: flex; flex-wrap: wrap; gap: 28px; align-items: center; }
.ring { --p: 40; --v: var(--p); flex: none; width: 150px; aspect-ratio: 1; border-radius: 50%; display: grid; place-items: center;
  background: conic-gradient(var(--slate) calc(var(--v) * 1%), #cfe0dc 0); animation: fill 1.6s ease-out; } /* --p is the percent taught */
.ring div { width: 116px; aspect-ratio: 1; border-radius: 50%; background: var(--card); display: grid; place-items: center; text-align: center; line-height: 1.3; }
.ring strong { font-size: 30px; display: block; }
.ring span { font-size: 12px; color: var(--slate); }
@keyframes fill { from { --v: 0; } } /* fills from 0 once on load */
.facts { flex: 1; min-width: 240px; display: grid; gap: 14px; }
.fact { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding-bottom: 14px; border-bottom: 1px solid #e3eeeb; }
.fact:last-child { border: 0; padding: 0; }
.fact small { display: block; color: var(--slate); font-size: 13px; }
.btn { background: var(--deep); color: var(--paper); padding: 8px 18px; border-radius: 10px; font-size: 14px; white-space: nowrap; }
.btn:hover { background: var(--slate); }

/* section tiles, grouped */
.group { margin-top: 36px; }
.group h2 { font-size: 18px; margin-bottom: 12px; }
.tiles { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; }
.tile { display: block; background: var(--card); border-radius: 14px; padding: 18px 20px; border-inline-start: 6px solid var(--c); transition: transform .15s; }
.tile:hover { transform: translateY(-2px); }
.tile b { display: block; font-size: 16px; }
.tile span { color: var(--slate); font-size: 14px; }
.learn { --c: var(--slate); }   /* color of the group stripe */
.practice { --c: var(--mist); }
.info { --c: var(--black); }

/* phone layout: menu goes on top as a scrolling row */
@media (max-width: 820px) {
  .layout { grid-template-columns: 1fr; }
  .side { border-radius: 0; padding: 16px; gap: 12px; }
  .nav { flex-direction: row; overflow-x: auto; padding-bottom: 4px; }
  .nav a { white-space: nowrap; }
  .side small { display: none; }
}
@media (prefers-reduced-motion: reduce) { .ring { animation: none; } .tile { transition: none; } }
</style>
</head>
<body>
<div class="layout">

  <aside class="side">
    <div class="brand"><b>DSA</b><span>ساختمان داده و الگوریتم</span></div>
    <nav class="nav" aria-label="منوی اصلی">
      <a href="index.html" aria-current="page">خانه</a>
      <a href="cheatsheets.html">جزوه و چیت‌شیت‌ها</a>
      <a href="syllabus.html">سیلابس و نقشه راه</a>
      <a href="previous-terms.html">ترم‌های قبل</a>
      <a href="quera.html">کوئرا</a>
      <a href="videos.html">ویدئوها و منابع</a>
      <a href="rules.html">قوانین درس</a>
    </nav>
    <small>تیم دستیاران درس</small>
  </aside>

  <main class="main">
    <h1>ساختمان داده و الگوریتم</h1>
    <p class="sub">دانشگاه آزاد اسلامی، ترم اول ۱۴۰۵-۱۴۰۶</p>

    <section class="week" aria-label="این هفته">
      <div class="ring" role="img" aria-label="۴۰ درصد از درس تدریس شده">
        <div><strong>۴۰٪</strong><span>تدریس شده</span></div> <!-- change this number and --p above together -->
      </div>
      <div class="facts">
        <div class="fact">
          <p><b>آخرین چیت‌شیت</b><small>هفته ۳</small></p>
          <a class="btn" href="#">دانلود</a> <!-- replace # with the file link later -->
        </div>
        <div class="fact">
          <p><b>نزدیک‌ترین مهلت</b><small>تکلیف ۲، ۲۰ آذر</small></p>
        </div>
      </div>
    </section>

    <section class="group learn">
      <h2>یادگیری</h2>
      <div class="tiles">
        <a class="tile" href="cheatsheets.html"><b>جزوه و چیت‌شیت‌ها</b><span>جزوه اصلی و چیت‌شیت‌های هفتگی</span></a>
        <a class="tile" href="syllabus.html"><b>سیلابس و نقشه راه</b><span>مسیر درس، پیش‌نیازها و سختی هر فصل</span></a>
        <a class="tile" href="videos.html"><b>ویدئوها و منابع</b><span>ویدئوهای آموزشی و منابع تکمیلی</span></a>
      </div>
    </section>

    <section class="group practice">
      <h2>تمرین و تکلیف</h2>
      <div class="tiles">
        <a class="tile" href="previous-terms.html"><b>ترم‌های قبل</b><span>تمرین‌ها و پاسخنامه‌ی ترم‌های گذشته</span></a>
        <a class="tile" href="quera.html"><b>کوئرا</b><span>نحوه ورود و فرمت ارسال تکالیف</span></a>
      </div>
    </section>

    <section class="group info">
      <h2>اطلاعات درس</h2>
      <div class="tiles">
        <a class="tile" href="rules.html"><b>قوانین درس</b><span>قوانین و توضیحات مهم که باید بدانید</span></a>
      </div>
    </section>
  </main>

</div>
</body>
</html>
