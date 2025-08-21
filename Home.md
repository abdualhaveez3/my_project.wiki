 
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>متجر الحلويات</title>
  <style>
    :root { --bg: #fff4f0; --card: #fff; --accent: #e76f51; --text:#333; }
    body { margin: 0; font-family: sans-serif; background: var(--bg); color: var(--text); }
    header { background: white; padding: 20px; text-align: center; border-bottom: 1px solid #eee; }
    header h1 { margin: 0; font-size: 2rem; color: #b23e0e; }
    .hero { padding: 40px 20px; text-align: center; background: linear-gradient(135deg, #ffd1dc 0%, #fff2cc 100%); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 16px; padding: 20px; max-width: 1000px; margin: 0 auto; }
    .card { background: white; border-radius: 12px; padding: 14px; box-shadow: 0 2px 6px rgba(0,0,0,.08); text-align: center; }
    .card .emoji { font-size: 2.2rem; }
  </style>
</head>
<body>
  <header>
    <h1>متجر الحلويات</h1>
  </header>
  <section class="hero">
    <h2>مذاقات لا تُنسى</h2>
    <p>اكتشف مجموعتنا المميزة من الحلويات الطازجة</p>
  </section>
  <main class="grid">
    <article class="card">
      <div class="emoji">🧁</div>
      <h3>كاب كيك</h3>
      <p>طازج ولذيذ</p>
    </article>
    <article class="card">
      <div class="emoji">🍩</div>
      <h3>دونات</h3>
      <p>محشوة بالكريمة</p>
    </article>
  </main>
</body>
</html>
    