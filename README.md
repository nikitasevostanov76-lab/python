<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Python Академия</title>
<style>
  :root {
    --bg: #0f1117;
    --bg2: #1a1d27;
    --bg3: #22263a;
    --card: #1e2235;
    --border: #2e3354;
    --accent: #f7c948;
    --accent2: #f78c6c;
    --green: #22c97a;
    --red: #f75f5f;
    --blue: #4f8ef7;
    --text: #e8eaf6;
    --muted: #8b90b0;
    --code-bg: #12141f;
    --radius: 12px;
    --radius-sm: 8px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text); font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; line-height: 1.6; min-height: 100vh; }

  .nav { position: sticky; top: 0; z-index: 100; background: rgba(15,17,23,0.95); backdrop-filter: blur(10px); border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 12px; padding: 12px 16px; }
  .nav-logo { font-size: 17px; font-weight: 700; background: linear-gradient(90deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; flex-shrink: 0; }
  .nav-progress-wrap { flex: 1; background: var(--bg3); border-radius: 4px; height: 6px; }
  .nav-progress-bar { height: 6px; border-radius: 4px; background: linear-gradient(90deg, var(--accent), var(--green)); transition: width 0.5s; }
  .nav-pct { font-size: 13px; color: var(--muted); min-width: 36px; text-align: right; }

  .shell { display: flex; min-height: calc(100vh - 53px); }
  .sidebar { width: 260px; flex-shrink: 0; border-right: 1px solid var(--border); background: var(--bg2); display: flex; flex-direction: column; position: sticky; top: 53px; height: calc(100vh - 53px); overflow-y: auto; }
  .main { flex: 1; min-width: 0; }

  .sb-section { padding: 16px 12px 8px; font-size: 11px; text-transform: uppercase; letter-spacing: 1px; color: var(--muted); }
  .sb-item { display: flex; align-items: center; gap: 10px; padding: 10px 14px; cursor: pointer; border-radius: var(--radius-sm); margin: 2px 8px; transition: background 0.15s; text-decoration: none; color: inherit; }
  .sb-item:hover { background: var(--bg3); }
  .sb-item.active { background: rgba(247,201,72,0.12); color: var(--accent); }
  .sb-item.done .sb-dot { background: var(--green); }
  .sb-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--border); flex-shrink: 0; transition: background 0.3s; }
  .sb-item.active .sb-dot { background: var(--accent); }
  .sb-label { font-size: 13px; flex: 1; line-height: 1.3; }
  .sb-check { font-size: 11px; color: var(--green); }
  .sb-stats { margin: auto 0 0; padding: 16px; border-top: 1px solid var(--border); display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .sb-stat { background: var(--bg3); border-radius: var(--radius-sm); padding: 10px; text-align: center; }
  .sb-stat-val { font-size: 20px; font-weight: 700; color: var(--accent); }
  .sb-stat-label { font-size: 11px; color: var(--muted); margin-top: 2px; }

  .page { display: none; }
  .page.active { display: block; }

  .hero { padding: 48px 40px 32px; max-width: 680px; }
  .hero h1 { font-size: 32px; font-weight: 800; line-height: 1.2; margin-bottom: 12px; background: linear-gradient(135deg, #fff 0%, var(--accent) 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .hero p { color: var(--muted); font-size: 16px; margin-bottom: 28px; }
  .hero-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; max-width: 640px; margin-bottom: 32px; }
  .hero-card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 18px 16px; }
  .hero-card-icon { font-size: 24px; margin-bottom: 8px; }
  .hero-card-title { font-size: 14px; font-weight: 600; margin-bottom: 4px; }
  .hero-card-sub { font-size: 12px; color: var(--muted); }
  .btn { display: inline-flex; align-items: center; gap: 8px; padding: 12px 24px; border-radius: var(--radius-sm); font-size: 14px; font-weight: 600; cursor: pointer; border: none; transition: all 0.15s; }
  .btn-primary { background: var(--accent); color: #111; }
  .btn-primary:hover { background: #e8b830; transform: translateY(-1px); }
  .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }
  .btn-outline:hover { background: var(--bg3); }

  .module-page { max-width: 720px; padding: 32px 32px 64px; }
  .module-header { margin-bottom: 28px; }
  .module-tag { display: inline-block; background: rgba(247,201,72,0.15); color: var(--accent); font-size: 11px; font-weight: 600; padding: 4px 12px; border-radius: 20px; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 12px; }
  .module-title { font-size: 26px; font-weight: 800; margin-bottom: 8px; }
  .module-desc { color: var(--muted); font-size: 15px; }
  .module-meta-row { display: flex; gap: 16px; margin-top: 12px; flex-wrap: wrap; }
  .meta-chip { font-size: 12px; color: var(--muted); display: flex; align-items: center; gap: 5px; }

  .lecture h2 { font-size: 20px; font-weight: 700; margin: 28px 0 10px; color: var(--text); }
  .lecture h3 { font-size: 16px; font-weight: 600; margin: 20px 0 8px; color: var(--accent); }
  .lecture p { color: #c5c9e0; font-size: 15px; line-height: 1.75; margin-bottom: 12px; }
  .lecture ul, .lecture ol { padding-left: 20px; margin-bottom: 12px; }
  .lecture li { color: #c5c9e0; font-size: 15px; line-height: 1.75; margin-bottom: 4px; }
  .lecture strong { color: var(--text); font-weight: 600; }
  .tip { background: rgba(247,201,72,0.08); border-left: 3px solid var(--accent); border-radius: 0 var(--radius-sm) var(--radius-sm) 0; padding: 12px 16px; margin: 16px 0; }
  .tip-label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: var(--accent); margin-bottom: 4px; }
  .tip p { margin: 0; font-size: 14px; color: #c5c9e0; }
  .warn { background: rgba(247,95,95,0.08); border-left: 3px solid var(--red); border-radius: 0 var(--radius-sm) var(--radius-sm) 0; padding: 12px 16px; margin: 16px 0; }
  .warn .tip-label { color: var(--red); }
  .warn p { margin: 0; font-size: 14px; color: #c5c9e0; }
  pre { background: var(--code-bg); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 16px; overflow-x: auto; margin: 12px 0; }
  code { font-family: 'JetBrains Mono', 'Fira Code', monospace; font-size: 13px; color: #a8d8f0; }
  pre code { color: #a8d8f0; }
  .kw { color: #c792ea; }
  .fn { color: #82aaff; }
  .str { color: #c3e88d; }
  .cm { color: #546e7a; font-style: italic; }
  .num { color: #f78c6c; }
  .bi { color: #f7c948; }
  .table-demo { width: 100%; border-collapse: collapse; margin: 16px 0; font-size: 13px; }
  .table-demo th { background: var(--bg3); color: var(--muted); text-align: left; padding: 8px 12px; font-weight: 600; border: 1px solid var(--border); }
  .table-demo td { padding: 8px 12px; border: 1px solid var(--border); color: #c5c9e0; }
  .table-demo tr:nth-child(even) td { background: rgba(255,255,255,0.02); }

  .checklist { margin: 24px 0; display: flex; flex-direction: column; gap: 8px; }
  .check-item { display: flex; align-items: flex-start; gap: 12px; background: var(--card); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 12px 14px; cursor: pointer; transition: all 0.15s; user-select: none; }
  .check-item:hover { border-color: var(--accent); }
  .check-item.checked { background: rgba(34,201,122,0.07); border-color: rgba(34,201,122,0.3); }
  .check-box { width: 20px; height: 20px; border-radius: 50%; border: 2px solid var(--border); flex-shrink: 0; margin-top: 1px; display: flex; align-items: center; justify-content: center; font-size: 11px; transition: all 0.2s; }
  .check-item.checked .check-box { background: var(--green); border-color: var(--green); color: #fff; }
  .check-text { flex: 1; }
  .check-title { font-size: 14px; font-weight: 600; }
  .check-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }

  .quiz-section { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 24px; margin-top: 32px; }
  .quiz-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px; }
  .quiz-title { font-size: 16px; font-weight: 700; }
  .quiz-counter { font-size: 13px; color: var(--muted); }
  .quiz-q { font-size: 15px; font-weight: 600; margin-bottom: 12px; line-height: 1.5; }
  .quiz-code { background: var(--code-bg); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 14px; font-family: monospace; font-size: 13px; color: #a8d8f0; margin-bottom: 14px; overflow-x: auto; white-space: pre; }
  .quiz-opts { display: flex; flex-direction: column; gap: 8px; }
  .quiz-opt { padding: 12px 16px; border: 1px solid var(--border); border-radius: var(--radius-sm); font-size: 14px; cursor: pointer; background: var(--bg3); color: var(--text); text-align: left; transition: all 0.15s; }
  .quiz-opt:hover:not(:disabled) { border-color: var(--accent); background: rgba(247,201,72,0.1); }
  .quiz-opt.correct { background: rgba(34,201,122,0.12); border-color: var(--green); color: var(--green); }
  .quiz-opt.wrong { background: rgba(247,95,95,0.12); border-color: var(--red); color: var(--red); }
  .quiz-opt:disabled { cursor: default; }
  .quiz-feedback { margin-top: 14px; padding: 12px 16px; border-radius: var(--radius-sm); font-size: 14px; display: none; }
  .quiz-feedback.ok { background: rgba(34,201,122,0.1); color: #5de8a0; border: 1px solid rgba(34,201,122,0.2); display: block; }
  .quiz-feedback.bad { background: rgba(247,95,95,0.1); color: #f97f7f; border: 1px solid rgba(247,95,95,0.2); display: block; }
  .quiz-nav { margin-top: 16px; }
  .quiz-result { text-align: center; padding: 20px 0; }
  .quiz-result-score { font-size: 40px; font-weight: 800; margin-bottom: 8px; }
  .quiz-result-sub { color: var(--muted); font-size: 14px; margin-bottom: 20px; }

  .divider { height: 1px; background: var(--border); margin: 32px 0; }

  .mob-nav { display: none; position: fixed; bottom: 0; left: 0; right: 0; background: var(--bg2); border-top: 1px solid var(--border); z-index: 200; padding: 8px 0 max(8px, env(safe-area-inset-bottom)); }
  .mob-nav-inner { display: flex; justify-content: space-around; }
  .mob-btn { display: flex; flex-direction: column; align-items: center; gap: 3px; background: none; border: none; color: var(--muted); font-size: 10px; cursor: pointer; padding: 4px 12px; }
  .mob-btn.active { color: var(--accent); }
  .mob-btn-icon { font-size: 20px; }

  @media (max-width: 700px) {
    .sidebar { display: none; }
    .hero { padding: 24px 16px 20px; }
    .hero h1 { font-size: 24px; }
    .module-page { padding: 20px 16px 100px; }
    .mob-nav { display: block; }
    .quiz-section { padding: 16px; }
  }
</style>
</head>
<body>

<nav class="nav">
  <div class="nav-logo">🐍 Python Academy</div>
  <div class="nav-progress-wrap"><div class="nav-progress-bar" id="navBar" style="width:0%"></div></div>
  <div class="nav-pct" id="navPct">0%</div>
</nav>

<div class="shell">
  <aside class="sidebar" id="sidebar">
    <div class="sb-section">Модули</div>
    <a class="sb-item active" onclick="showPage('home')" href="#">
      <div class="sb-dot" style="background:var(--accent2)"></div>
      <span class="sb-label">🏠 Главная</span>
    </a>
    <div id="sbModules"></div>
    <div class="sb-stats">
      <div class="sb-stat"><div class="sb-stat-val" id="stTopics">0</div><div class="sb-stat-label">Тем</div></div>
      <div class="sb-stat"><div class="sb-stat-val" id="stQuiz">0%</div><div class="sb-stat-label">Тесты</div></div>
    </div>
  </aside>

  <main class="main">
    <div class="page active" id="page-home">
      <div class="hero">
        <h1>Python с нуля до уверенного уровня</h1>
        <p>Лекции, примеры кода, интерактивные тесты. Открывай с любого устройства — прогресс сохраняется.</p>
        <div class="hero-cards">
          <div class="hero-card"><div class="hero-card-icon">📖</div><div class="hero-card-title">6 модулей</div><div class="hero-card-sub">От переменных до ООП</div></div>
          <div class="hero-card"><div class="hero-card-icon">✅</div><div class="hero-card-title">30 тем</div><div class="hero-card-sub">С чеклистом прогресса</div></div>
          <div class="hero-card"><div class="hero-card-icon">🧪</div><div class="hero-card-title">12 тестов</div><div class="hero-card-sub">С разбором ответов</div></div>
          <div class="hero-card"><div class="hero-card-icon">📱</div><div class="hero-card-title">Mobile</div><div class="hero-card-sub">Работает на телефоне</div></div>
        </div>
        <button class="btn btn-primary" onclick="showPage('m0')">Начать с модуля 1 →</button>
      </div>
    </div>
    <div id="modulePages"></div>
  </main>
</div>

<div class="mob-nav">
  <div class="mob-nav-inner">
    <button class="mob-btn active" id="mob-home" onclick="showPage('home')"><span class="mob-btn-icon">🏠</span>Главная</button>
    <button class="mob-btn" id="mob-modules" onclick="showMobModules()"><span class="mob-btn-icon">📚</span>Модули</button>
  </div>
</div>

<script>
const MODULES = [
{
  title: "Основы: переменные и типы данных",
  tag: "Модуль 1",
  desc: "Первые шаги в Python. Переменные, типы данных, ввод и вывод.",
  time: "3–4 дня",
  topics: [
    { title: "Что такое Python и как запустить", sub: "Установка, IDLE, первая программа" },
    { title: "Переменные и присваивание", sub: "x = 5, правила имён" },
    { title: "Типы данных: int, float, str, bool", sub: "Числа, строки, булевы значения" },
    { title: "Ввод и вывод: print() и input()", sub: "Общение с пользователем" },
    { title: "Операции и преобразование типов", sub: "Арифметика, int(), str(), float()" },
  ],
  lecture: `
<h2>Первая программа</h2>
<p>Python — один из самых читаемых языков. Программа «Привет, мир» выглядит так:</p>
<pre><code><span class="fn">print</span>(<span class="str">"Привет, мир!"</span>)</code></pre>
<p>Никаких точек с запятой, никаких фигурных скобок. Просто код.</p>

<h2>Переменные</h2>
<p>Переменная — это имя, которое ссылается на значение в памяти.</p>
<pre><code>name = <span class="str">"Алёша"</span>
age = <span class="num">25</span>
height = <span class="num">1.82</span>
is_student = <span class="bi">True</span>

<span class="fn">print</span>(name, age)  <span class="cm"># Алёша 25</span></code></pre>
<div class="tip"><div class="tip-label">💡 Правила имён</div><p>Только буквы, цифры и _. Нельзя начинать с цифры. Используй snake_case: my_name, not myName.</p></div>

<h2>Типы данных</h2>
<table class="table-demo"><thead><tr><th>Тип</th><th>Пример</th><th>Описание</th></tr></thead><tbody>
<tr><td>int</td><td>42, -7</td><td>Целое число</td></tr>
<tr><td>float</td><td>3.14, -0.5</td><td>Число с точкой</td></tr>
<tr><td>str</td><td>"привет"</td><td>Строка текста</td></tr>
<tr><td>bool</td><td>True, False</td><td>Логическое значение</td></tr>
</tbody></table>
<pre><code><span class="fn">type</span>(<span class="num">42</span>)       <span class="cm"># int</span>
<span class="fn">type</span>(<span class="str">"привет"</span>) <span class="cm"># str</span>
<span class="fn">type</span>(<span class="num">3.14</span>)    <span class="cm"># float</span></code></pre>

<h2>Ввод и вывод</h2>
<pre><code>name = <span class="fn">input</span>(<span class="str">"Как тебя зовут? "</span>)
<span class="fn">print</span>(<span class="str">"Привет,"</span>, name)

<span class="cm"># f-строки — удобный способ вставить переменную:</span>
age = <span class="num">25</span>
<span class="fn">print</span>(<span class="str">f"Мне {age} лет"</span>)</code></pre>

<h2>Преобразование типов</h2>
<pre><code>x = <span class="fn">input</span>(<span class="str">"Введи число: "</span>)  <span class="cm"># input всегда возвращает str!</span>
x = <span class="fn">int</span>(x)                  <span class="cm"># теперь можно считать</span>
<span class="fn">print</span>(x * <span class="num">2</span>)

<span class="cm"># Другие преобразования:</span>
<span class="fn">float</span>(<span class="str">"3.14"</span>)   <span class="cm"># 3.14</span>
<span class="fn">str</span>(<span class="num">42</span>)         <span class="cm"># "42"</span>
<span class="fn">bool</span>(<span class="num">0</span>)         <span class="cm"># False</span>
<span class="fn">bool</span>(<span class="str">"hello"</span>)   <span class="cm"># True</span></code></pre>
<div class="warn"><div class="tip-label">⚠️ Частая ошибка</div><p>input() всегда возвращает строку. Если нужно число — сразу пиши int(input("...")).</p></div>
`,
  quizzes: [
    { q: "Что выведет этот код?", code: 'x = "5"\ny = 3\nprint(x * y)',
      opts: ['15', '"5""5""5"', '555', 'Ошибку'],
      correct: 2, explain: 'Строку "5" умножаем на 3 — получаем "555". Это не математика, а повторение строки. Чтобы получить 15 нужно int(x) * y.' },
    { q: "Как правильно получить число от пользователя?", code: null,
      opts: ['x = input()', 'x = int(input("Введи: "))', 'x = number(input())', 'x = input(int("Введи: "))'],
      correct: 1, explain: 'input() всегда возвращает строку. Нужно обернуть в int() чтобы преобразовать в число.' },
  ]
},
{
  title: "Условия и циклы",
  tag: "Модуль 2",
  desc: "Управление ходом программы — ветвления и повторения.",
  time: "3–4 дня",
  topics: [
    { title: "if / elif / else", sub: "Ветвление программы" },
    { title: "Операторы сравнения и логические", sub: "==, !=, >, <, and, or, not" },
    { title: "Цикл while", sub: "Повторять пока условие истинно" },
    { title: "Цикл for и range()", sub: "Перебор последовательностей" },
    { title: "break, continue, pass", sub: "Управление циклами" },
  ],
  lecture: `
<h2>if / elif / else</h2>
<p>Условия позволяют программе принимать решения. <strong>Отступы (4 пробела) обязательны!</strong></p>
<pre><code>age = <span class="num">18</span>

<span class="kw">if</span> age >= <span class="num">18</span>:
    <span class="fn">print</span>(<span class="str">"Взрослый"</span>)
<span class="kw">elif</span> age >= <span class="num">14</span>:
    <span class="fn">print</span>(<span class="str">"Подросток"</span>)
<span class="kw">else</span>:
    <span class="fn">print</span>(<span class="str">"Ребёнок"</span>)</code></pre>
<div class="warn"><div class="tip-label">⚠️ Главное правило Python</div><p>Отступы — это синтаксис. Нельзя смешивать пробелы и табы. Используй 4 пробела.</p></div>

<h2>Операторы сравнения</h2>
<pre><code>x == y   <span class="cm"># равно</span>
x != y   <span class="cm"># не равно</span>
x > y    <span class="cm"># больше</span>
x < y    <span class="cm"># меньше</span>
x >= y   <span class="cm"># больше или равно</span>
x <= y   <span class="cm"># меньше или равно</span>

<span class="cm"># Логические операторы:</span>
x > <span class="num">0</span> <span class="kw">and</span> x < <span class="num">10</span>   <span class="cm"># оба условия</span>
x < <span class="num">0</span> <span class="kw">or</span> x > <span class="num">100</span>   <span class="cm"># хотя бы одно</span>
<span class="kw">not</span> x > <span class="num">0</span>           <span class="cm"># отрицание</span></code></pre>

<h2>Цикл while</h2>
<pre><code>count = <span class="num">0</span>
<span class="kw">while</span> count < <span class="num">5</span>:
    <span class="fn">print</span>(count)
    count += <span class="num">1</span>
<span class="cm"># Выведет: 0 1 2 3 4</span></code></pre>
<div class="tip"><div class="tip-label">💡 Не забудь</div><p>Не забывай изменять переменную внутри while — иначе бесконечный цикл!</p></div>

<h2>Цикл for</h2>
<pre><code><span class="cm"># range(5) = 0, 1, 2, 3, 4</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">5</span>):
    <span class="fn">print</span>(i)

<span class="cm"># range(1, 6) = 1, 2, 3, 4, 5</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">1</span>, <span class="num">6</span>):
    <span class="fn">print</span>(i)

<span class="cm"># range(0, 10, 2) = 0, 2, 4, 6, 8</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">0</span>, <span class="num">10</span>, <span class="num">2</span>):
    <span class="fn">print</span>(i)</code></pre>

<h2>break и continue</h2>
<pre><code><span class="cm"># break — выйти из цикла:</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">10</span>):
    <span class="kw">if</span> i == <span class="num">5</span>:
        <span class="kw">break</span>
    <span class="fn">print</span>(i)  <span class="cm"># 0 1 2 3 4</span>

<span class="cm"># continue — пропустить итерацию:</span>
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">5</span>):
    <span class="kw">if</span> i == <span class="num">2</span>:
        <span class="kw">continue</span>
    <span class="fn">print</span>(i)  <span class="cm"># 0 1 3 4</span></code></pre>
`,
  quizzes: [
    { q: "Что выведет этот код?", code: "for i in range(2, 8, 2):\n    print(i)",
      opts: ['2 4 6 8', '2 4 6', '0 2 4 6', '2 3 4 5 6 7'],
      correct: 1, explain: 'range(2, 8, 2) — начало 2, конец 8 (не включая), шаг 2. Получаем: 2, 4, 6.' },
    { q: "Что сделает break в цикле?", code: "for i in range(10):\n    if i == 3:\n        break\n    print(i)",
      opts: ['Пропустит число 3 и продолжит', 'Остановит цикл на числе 3', 'Выведет только 3', 'Вызовет ошибку'],
      correct: 1, explain: 'break полностью останавливает цикл когда i == 3. Выведется: 0 1 2.' },
  ]
},
{
  title: "Списки, кортежи, словари, множества",
  tag: "Модуль 3",
  desc: "Структуры данных — основа любой программы на Python.",
  time: "4–5 дней",
  topics: [
    { title: "Список (list)", sub: "Создание, индексы, срезы, методы" },
    { title: "Кортеж (tuple)", sub: "Неизменяемый список" },
    { title: "Словарь (dict)", sub: "Ключ-значение, методы" },
    { title: "Множество (set)", sub: "Уникальные элементы, операции" },
    { title: "List comprehension", sub: "Генераторы списков" },
  ],
  lecture: `
<h2>Список (list)</h2>
<p>Список — упорядоченная изменяемая коллекция. Индексы начинаются с 0.</p>
<pre><code>fruits = [<span class="str">"яблоко"</span>, <span class="str">"банан"</span>, <span class="str">"вишня"</span>]

fruits[<span class="num">0</span>]    <span class="cm"># "яблоко"</span>
fruits[-<span class="num">1</span>]   <span class="cm"># "вишня" (последний)</span>
fruits[<span class="num">1</span>:<span class="num">3</span>]  <span class="cm"># ["банан", "вишня"] (срез)</span>

fruits.append(<span class="str">"манго"</span>)   <span class="cm"># добавить в конец</span>
fruits.remove(<span class="str">"банан"</span>)   <span class="cm"># удалить по значению</span>
fruits.sort()              <span class="cm"># отсортировать</span>
<span class="fn">len</span>(fruits)                <span class="cm"># длина списка</span></code></pre>

<h2>Кортеж (tuple)</h2>
<p>Как список, но <strong>неизменяемый</strong>. Используй когда данные не должны меняться.</p>
<pre><code>point = (<span class="num">10</span>, <span class="num">20</span>)
x, y = point  <span class="cm"># распаковка</span>
<span class="fn">print</span>(x, y)   <span class="cm"># 10 20</span></code></pre>

<h2>Словарь (dict)</h2>
<p>Хранит пары ключ-значение. Быстрый поиск по ключу.</p>
<pre><code>user = {
    <span class="str">"name"</span>: <span class="str">"Алёша"</span>,
    <span class="str">"age"</span>: <span class="num">25</span>,
    <span class="str">"city"</span>: <span class="str">"Москва"</span>
}

user[<span class="str">"name"</span>]          <span class="cm"># "Алёша"</span>
user[<span class="str">"email"</span>] = <span class="str">"a@b.com"</span>  <span class="cm"># добавить</span>
user.get(<span class="str">"phone"</span>, <span class="str">"нет"</span>) <span class="cm"># безопасное получение</span>

<span class="kw">for</span> key, value <span class="kw">in</span> user.items():
    <span class="fn">print</span>(key, <span class="str">":"</span>, value)</code></pre>

<h2>Множество (set)</h2>
<pre><code>a = {<span class="num">1</span>, <span class="num">2</span>, <span class="num">3</span>, <span class="num">2</span>, <span class="num">1</span>}  <span class="cm"># {1, 2, 3} — дубли убраны</span>
b = {<span class="num">2</span>, <span class="num">3</span>, <span class="num">4</span>}

a & b   <span class="cm"># пересечение: {2, 3}</span>
a | b   <span class="cm"># объединение: {1, 2, 3, 4}</span>
a - b   <span class="cm"># разность: {1}</span></code></pre>

<h2>List comprehension — генераторы списков</h2>
<pre><code><span class="cm"># Обычный способ:</span>
squares = []
<span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">10</span>):
    squares.append(i ** <span class="num">2</span>)

<span class="cm"># Через генератор (короче и быстрее):</span>
squares = [i ** <span class="num">2</span> <span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">10</span>)]

<span class="cm"># С условием:</span>
evens = [i <span class="kw">for</span> i <span class="kw">in</span> <span class="fn">range</span>(<span class="num">20</span>) <span class="kw">if</span> i % <span class="num">2</span> == <span class="num">0</span>]</code></pre>
<div class="tip"><div class="tip-label">💡 Читай как предложение</div><p>[i² для каждого i в range(10)] — именно так и работает list comprehension.</p></div>
`,
  quizzes: [
    { q: "Что выведет этот код?", code: 'data = [1, 2, 3, 4, 5]\nprint(data[1:4])',
      opts: ['[1, 2, 3]', '[2, 3, 4]', '[2, 3, 4, 5]', '[1, 2, 3, 4]'],
      correct: 1, explain: 'Срез [1:4] берёт элементы с индекса 1 до 4 (не включая). Индексы: 0=1, 1=2, 2=3, 3=4. Получаем [2, 3, 4].' },
    { q: "Как безопасно получить значение из словаря если ключ может отсутствовать?", code: null,
      opts: ['d["key"]', 'd.get("key", default)', 'd.find("key")', 'd.fetch("key")'],
      correct: 1, explain: 'd["key"] вызовет KeyError если ключа нет. d.get("key", default) вернёт default вместо ошибки.' },
  ]
},
{
  title: "Функции",
  tag: "Модуль 4",
  desc: "Как писать переиспользуемый код. Функции — основа любой серьёзной программы.",
  time: "4 дня",
  topics: [
    { title: "def: определение функции", sub: "Параметры, тело, return" },
    { title: "Аргументы по умолчанию", sub: "def f(x, y=10)" },
    { title: "args и kwargs", sub: "Произвольное количество аргументов" },
    { title: "Область видимости (scope)", sub: "local, global переменные" },
    { title: "Lambda-функции", sub: "Анонимные функции в одну строку" },
  ],
  lecture: `
<h2>Определение функции</h2>
<pre><code><span class="kw">def</span> <span class="fn">greet</span>(name):
    <span class="fn">print</span>(<span class="str">f"Привет, {name}!"</span>)

greet(<span class="str">"Алёша"</span>)  <span class="cm"># Привет, Алёша!</span></code></pre>

<h2>Возврат значения</h2>
<pre><code><span class="kw">def</span> <span class="fn">add</span>(a, b):
    <span class="kw">return</span> a + b

result = add(<span class="num">3</span>, <span class="num">5</span>)
<span class="fn">print</span>(result)  <span class="cm"># 8</span>

<span class="cm"># Функция может возвращать несколько значений:</span>
<span class="kw">def</span> <span class="fn">min_max</span>(lst):
    <span class="kw">return</span> <span class="fn">min</span>(lst), <span class="fn">max</span>(lst)

lo, hi = min_max([<span class="num">3</span>, <span class="num">1</span>, <span class="num">7</span>, <span class="num">2</span>])  <span class="cm"># lo=1, hi=7</span></code></pre>

<h2>Аргументы по умолчанию</h2>
<pre><code><span class="kw">def</span> <span class="fn">power</span>(base, exp=<span class="num">2</span>):
    <span class="kw">return</span> base ** exp

power(<span class="num">3</span>)     <span class="cm"># 9  (exp=2 по умолчанию)</span>
power(<span class="num">3</span>, <span class="num">3</span>)  <span class="cm"># 27</span></code></pre>

<h2>*args и **kwargs</h2>
<pre><code><span class="cm"># *args — произвольное кол-во позиционных аргументов:</span>
<span class="kw">def</span> <span class="fn">total</span>(*numbers):
    <span class="kw">return</span> <span class="fn">sum</span>(numbers)

total(<span class="num">1</span>, <span class="num">2</span>, <span class="num">3</span>)      <span class="cm"># 6</span>
total(<span class="num">1</span>, <span class="num">2</span>, <span class="num">3</span>, <span class="num">4</span>)   <span class="cm"># 10</span>

<span class="cm"># **kwargs — именованные аргументы:</span>
<span class="kw">def</span> <span class="fn">info</span>(**data):
    <span class="kw">for</span> key, val <span class="kw">in</span> data.items():
        <span class="fn">print</span>(key, <span class="str">":"</span>, val)

info(name=<span class="str">"Алёша"</span>, age=<span class="num">25</span>)</code></pre>

<h2>Lambda-функции</h2>
<pre><code><span class="cm"># Обычная функция:</span>
<span class="kw">def</span> <span class="fn">square</span>(x):
    <span class="kw">return</span> x ** <span class="num">2</span>

<span class="cm"># Lambda (то же самое):</span>
square = <span class="kw">lambda</span> x: x ** <span class="num">2</span>

<span class="cm"># Часто используют с sorted, map, filter:</span>
names = [<span class="str">"Игорь"</span>, <span class="str">"Алёша"</span>, <span class="str">"Маша"</span>]
names.sort(<span class="kw">key</span>=<span class="kw">lambda</span> x: <span class="fn">len</span>(x))  <span class="cm"># сортировка по длине</span></code></pre>
<div class="tip"><div class="tip-label">💡 Когда lambda?</div><p>Lambda — для коротких функций в одну строку, которые используются один раз. Если логика сложнее — пиши обычную def.</p></div>
`,
  quizzes: [
    { q: "Что вернёт функция?", code: "def mystery(x, y=10):\n    return x * y\n\nprint(mystery(3))",
      opts: ['3', '10', '30', 'Ошибку'],
      correct: 2, explain: 'y=10 — аргумент по умолчанию. mystery(3) = mystery(3, 10) = 3 * 10 = 30.' },
    { q: "Что делает *args в функции?", code: null,
      opts: ['Умножает все аргументы', 'Позволяет передать любое количество позиционных аргументов', 'Делает аргументы необязательными', 'Это синтаксическая ошибка'],
      correct: 1, explain: '*args собирает все позиционные аргументы в кортеж. Функция может принять любое количество аргументов.' },
  ]
},
{
  title: "Работа со строками и файлами",
  tag: "Модуль 5",
  desc: "Строки в Python очень мощные. Плюс — как читать и писать файлы.",
  time: "3–4 дня",
  topics: [
    { title: "Методы строк", sub: "split, join, strip, replace, find" },
    { title: "Форматирование строк", sub: "f-строки, format()" },
    { title: "Срезы строк", sub: "s[1:5], s[::-1]" },
    { title: "Чтение файлов", sub: "open(), read(), readlines()" },
    { title: "Запись в файлы", sub: "write(), with open() as f" },
  ],
  lecture: `
<h2>Методы строк</h2>
<pre><code>s = <span class="str">"  Привет, Мир!  "</span>

s.strip()         <span class="cm"># "Привет, Мир!" (убрать пробелы)</span>
s.lower()         <span class="cm"># "  привет, мир!  "</span>
s.upper()         <span class="cm"># "  ПРИВЕТ, МИР!  "</span>
s.replace(<span class="str">"Мир"</span>, <span class="str">"Python"</span>)  <span class="cm"># "  Привет, Python!  "</span>
s.find(<span class="str">"Мир"</span>)     <span class="cm"># индекс начала подстроки</span>
s.startswith(<span class="str">"При"</span>)  <span class="cm"># True/False</span>
s.count(<span class="str">"и"</span>)      <span class="cm"># кол-во вхождений</span></code></pre>

<h2>split и join</h2>
<pre><code>text = <span class="str">"яблоко,банан,вишня"</span>
fruits = text.split(<span class="str">","</span>)
<span class="cm"># ["яблоко", "банан", "вишня"]</span>

back = <span class="str">" | "</span>.join(fruits)
<span class="cm"># "яблоко | банан | вишня"</span></code></pre>

<h2>f-строки (лучший способ форматирования)</h2>
<pre><code>name = <span class="str">"Алёша"</span>
age = <span class="num">25</span>
score = <span class="num">3.14159</span>

<span class="fn">print</span>(<span class="str">f"Имя: {name}, возраст: {age}"</span>)
<span class="fn">print</span>(<span class="str">f"Число: {score:.2f}"</span>)  <span class="cm"># 3.14 (2 знака)</span>
<span class="fn">print</span>(<span class="str">f"{'по центру':^20}"</span>)  <span class="cm"># выравнивание</span></code></pre>

<h2>Срезы строк</h2>
<pre><code>s = <span class="str">"Python"</span>
s[<span class="num">0</span>]      <span class="cm"># "P"</span>
s[-<span class="num">1</span>]     <span class="cm"># "n"</span>
s[<span class="num">1</span>:<span class="num">4</span>]    <span class="cm"># "yth"</span>
s[::<span class="num">-1</span>]   <span class="cm"># "nohtyP" (задом наперёд)</span>
s[<span class="num">0</span>::<span class="num">2</span>]   <span class="cm"># "Pto" (каждый второй)</span></code></pre>

<h2>Работа с файлами</h2>
<pre><code><span class="cm"># Читать файл:</span>
<span class="kw">with</span> <span class="fn">open</span>(<span class="str">"file.txt"</span>, <span class="str">"r"</span>, encoding=<span class="str">"utf-8"</span>) <span class="kw">as</span> f:
    content = f.read()       <span class="cm"># весь текст</span>
    lines = f.readlines()    <span class="cm"># список строк</span>

<span class="cm"># Записать файл:</span>
<span class="kw">with</span> <span class="fn">open</span>(<span class="str">"file.txt"</span>, <span class="str">"w"</span>, encoding=<span class="str">"utf-8"</span>) <span class="kw">as</span> f:
    f.write(<span class="str">"Привет!\n"</span>)
    f.write(<span class="str">"Ещё строка\n"</span>)</code></pre>
<div class="tip"><div class="tip-label">💡 with open()</div><p>Конструкция with автоматически закрывает файл после блока. Всегда используй её вместо f = open() / f.close().</p></div>
`,
  quizzes: [
    { q: "Что вернёт этот код?", code: 's = "Python"\nprint(s[::-1])',
      opts: ['Python', 'nohtyP', 'P', 'Ошибку'],
      correct: 1, explain: 's[::-1] — срез с шагом -1, то есть строка задом наперёд. "Python" → "nohtyP".' },
    { q: "Зачем использовать with open() вместо open()?", code: null,
      opts: ['with open() быстрее', 'with open() автоматически закрывает файл', 'with open() читает сразу все строки', 'Нет разницы'],
      correct: 1, explain: 'with гарантирует закрытие файла даже если произошла ошибка. Без with нужно вручную вызывать f.close(), что легко забыть.' },
  ]
},
{
  title: "ООП: классы и объекты",
  tag: "Модуль 6",
  desc: "Объектно-ориентированное программирование — как моделировать реальный мир в коде.",
  time: "5–6 дней",
  topics: [
    { title: "Классы и объекты", sub: "class, __init__, self" },
    { title: "Атрибуты и методы", sub: "instance vs class атрибуты" },
    { title: "Наследование", sub: "class Dog(Animal)" },
    { title: "Магические методы", sub: "__str__, __len__, __repr__" },
    { title: "Инкапсуляция", sub: "Приватные атрибуты _x, __x" },
  ],
  lecture: `
<h2>Что такое класс?</h2>
<p>Класс — это шаблон для создания объектов. Объект — конкретный экземпляр класса.</p>
<pre><code><span class="kw">class</span> <span class="bi">Dog</span>:
    <span class="kw">def</span> <span class="fn">__init__</span>(self, name, age):
        self.name = name  <span class="cm"># атрибут объекта</span>
        self.age = age

    <span class="kw">def</span> <span class="fn">bark</span>(self):
        <span class="fn">print</span>(<span class="str">f"{self.name} говорит: Гав!"</span>)

    <span class="kw">def</span> <span class="fn">__str__</span>(self):
        <span class="kw">return</span> <span class="str">f"Собака {self.name}, {self.age} лет"</span>

<span class="cm"># Создаём объекты:</span>
dog1 = Dog(<span class="str">"Шарик"</span>, <span class="num">3</span>)
dog2 = Dog(<span class="str">"Бобик"</span>, <span class="num">5</span>)

dog1.bark()          <span class="cm"># Шарик говорит: Гав!</span>
<span class="fn">print</span>(dog1.name)     <span class="cm"># Шарик</span>
<span class="fn">print</span>(dog1)          <span class="cm"># Собака Шарик, 3 лет</span></code></pre>
<div class="tip"><div class="tip-label">💡 self</div><p>self — ссылка на сам объект. Первый параметр любого метода. Python передаёт его автоматически при вызове метода.</p></div>

<h2>Наследование</h2>
<pre><code><span class="kw">class</span> <span class="bi">Animal</span>:
    <span class="kw">def</span> <span class="fn">__init__</span>(self, name):
        self.name = name

    <span class="kw">def</span> <span class="fn">speak</span>(self):
        <span class="fn">print</span>(<span class="str">"..."</span>)

<span class="kw">class</span> <span class="bi">Dog</span>(Animal):       <span class="cm"># Dog наследует Animal</span>
    <span class="kw">def</span> <span class="fn">speak</span>(self):     <span class="cm"># переопределяем метод</span>
        <span class="fn">print</span>(<span class="str">f"{self.name}: Гав!"</span>)

<span class="kw">class</span> <span class="bi">Cat</span>(Animal):
    <span class="kw">def</span> <span class="fn">speak</span>(self):
        <span class="fn">print</span>(<span class="str">f"{self.name}: Мяу!"</span>)

animals = [Dog(<span class="str">"Шарик"</span>), Cat(<span class="str">"Мурка"</span>)]
<span class="kw">for</span> a <span class="kw">in</span> animals:
    a.speak()  <span class="cm"># каждый по-своему</span></code></pre>

<h2>Магические методы</h2>
<pre><code><span class="kw">class</span> <span class="bi">Vector</span>:
    <span class="kw">def</span> <span class="fn">__init__</span>(self, x, y):
        self.x, self.y = x, y

    <span class="kw">def</span> <span class="fn">__str__</span>(self):         <span class="cm"># для print()</span>
        <span class="kw">return</span> <span class="str">f"({self.x}, {self.y})"</span>

    <span class="kw">def</span> <span class="fn">__add__</span>(self, other):  <span class="cm"># для +</span>
        <span class="kw">return</span> Vector(self.x + other.x, self.y + other.y)

    <span class="kw">def</span> <span class="fn">__len__</span>(self):         <span class="cm"># для len()</span>
        <span class="kw">return</span> <span class="fn">int</span>((self.x**<span class="num">2</span> + self.y**<span class="num">2</span>) ** <span class="num">0.5</span>)

v1 = Vector(<span class="num">1</span>, <span class="num">2</span>)
v2 = Vector(<span class="num">3</span>, <span class="num">4</span>)
<span class="fn">print</span>(v1 + v2)  <span class="cm"># (4, 6)</span></code></pre>
`,
  quizzes: [
    { q: "Зачем нужен метод __init__?", code: null,
      opts: ['Чтобы удалить объект', 'Чтобы инициализировать атрибуты при создании объекта', 'Чтобы вывести объект на экран', 'Это необязательный метод без особой роли'],
      correct: 1, explain: '__init__ вызывается автоматически при создании объекта (Dog("Шарик", 3)). Здесь устанавливаются начальные значения атрибутов.' },
    { q: "Что означает class Dog(Animal)?", code: null,
      opts: ['Dog содержит объект Animal', 'Dog наследует все методы и атрибуты Animal', 'Dog и Animal — одно и то же', 'Animal создаётся внутри Dog'],
      correct: 1, explain: 'Dog(Animal) — это наследование. Dog получает все методы родителя Animal и может их переопределить или добавить новые.' },
  ]
}
];

let state = { checked: {}, quizPassed: {}, totalRight: 0, totalAnswered: 0 };
try { const s = localStorage.getItem('pythonacademy'); if(s) state = JSON.parse(s); } catch(e){}
function save() { try { localStorage.setItem('pythonacademy', JSON.stringify(state)); } catch(e){} }

function buildSidebar() {
  const el = document.getElementById('sbModules');
  el.innerHTML = '';
  MODULES.forEach((m, i) => {
    const doneT = m.topics.filter((_,ti)=>state.checked[`${i}-${ti}`]).length;
    const allDone = doneT === m.topics.length;
    const a = document.createElement('a');
    a.href = '#';
    a.className = 'sb-item' + (allDone ? ' done' : '');
    a.id = `sb-m${i}`;
    a.onclick = (e) => { e.preventDefault(); showPage('m'+i); };
    a.innerHTML = `<div class="sb-dot"></div><span class="sb-label">${m.tag}: ${m.title}</span>${allDone?'<span class="sb-check">✓</span>':''}`;
    el.appendChild(a);
  });
  updateStats();
}

function updateStats() {
  let done = 0, total = 0;
  MODULES.forEach((m,i) => { m.topics.forEach((_,ti) => { total++; if(state.checked[`${i}-${ti}`]) done++; }); });
  const pct = total ? Math.round(done/total*100) : 0;
  document.getElementById('navBar').style.width = pct + '%';
  document.getElementById('navPct').textContent = pct + '%';
  document.getElementById('stTopics').textContent = done;
  document.getElementById('stQuiz').textContent = state.totalAnswered > 0 ? Math.round(state.totalRight/state.totalAnswered*100)+'%' : '—';
}

function showPage(id) {
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.sb-item').forEach(a=>a.classList.remove('active'));
  const pg = document.getElementById('page-'+id);
  if(pg) { pg.classList.add('active'); window.scrollTo(0,0); }
  const sb = document.getElementById('sb-'+id);
  if(sb) sb.classList.add('active');
  document.querySelectorAll('.mob-btn').forEach(b=>b.classList.remove('active'));
  if(id==='home') document.getElementById('mob-home')?.classList.add('active');
  else document.getElementById('mob-modules')?.classList.add('active');
  const sidebar = document.getElementById('sidebar');
  if(window.innerWidth <= 700) sidebar.style.display = 'none';
}

function showMobModules() {
  const sidebar = document.getElementById('sidebar');
  const isVisible = sidebar.style.display === 'flex';
  sidebar.style.display = isVisible ? 'none' : 'flex';
  if(!isVisible) {
    sidebar.style.position = 'fixed';
    sidebar.style.top = '53px';
    sidebar.style.left = '0';
    sidebar.style.bottom = '60px';
    sidebar.style.width = '260px';
    sidebar.style.zIndex = '150';
  }
}

function buildModulePages() {
  const container = document.getElementById('modulePages');
  MODULES.forEach((mod, mi) => {
    const div = document.createElement('div');
    div.className = 'page';
    div.id = `page-m${mi}`;
    const checklistHTML = mod.topics.map((t,ti) => {
      const key = `${mi}-${ti}`;
      const checked = state.checked[key];
      return `<div class="check-item ${checked?'checked':''}" id="ci-${mi}-${ti}" onclick="toggleCheck(${mi},${ti})">
        <div class="check-box">${checked?'✓':''}</div>
        <div class="check-text"><div class="check-title">${t.title}</div><div class="check-sub">${t.sub}</div></div>
      </div>`;
    }).join('');
    div.innerHTML = `
      <div class="module-page">
        <div class="module-header">
          <div class="module-tag">${mod.tag}</div>
          <div class="module-title">${mod.title}</div>
          <div class="module-desc">${mod.desc}</div>
          <div class="module-meta-row">
            <span class="meta-chip">⏱ ${mod.time}</span>
            <span class="meta-chip">📝 ${mod.topics.length} тем</span>
            <span class="meta-chip">🧪 ${mod.quizzes.length} вопроса</span>
          </div>
        </div>
        <div class="divider"></div>
        <div class="lecture">${mod.lecture}</div>
        <div class="divider"></div>
        <h2 style="font-size:18px;font-weight:700;margin-bottom:12px;">📋 Чеклист тем</h2>
        <div class="checklist">${checklistHTML}</div>
        <div class="quiz-section">
          <div class="quiz-header">
            <div class="quiz-title">🧪 Мини-тест</div>
            <div class="quiz-counter" id="qcnt-${mi}">Вопрос 1 из ${mod.quizzes.length}</div>
          </div>
          <div id="quiz-body-${mi}"></div>
        </div>
        <div style="display:flex;gap:12px;margin-top:32px;flex-wrap:wrap;">
          ${mi > 0 ? `<button class="btn btn-outline" onclick="showPage('m${mi-1}')">← Назад</button>` : ''}
          ${mi < MODULES.length-1 ? `<button class="btn btn-primary" onclick="showPage('m${mi+1}')">Следующий модуль →</button>` : '<button class="btn btn-primary" onclick="showPage(\'home\')">🎉 Курс завершён!</button>'}
        </div>
      </div>`;
    container.appendChild(div);
    initQuiz(mi);
  });
}

function toggleCheck(mi, ti) {
  const key = `${mi}-${ti}`;
  state.checked[key] = !state.checked[key];
  save();
  const el = document.getElementById(`ci-${mi}-${ti}`);
  const box = el.querySelector('.check-box');
  if(state.checked[key]) { el.classList.add('checked'); box.textContent = '✓'; }
  else { el.classList.remove('checked'); box.textContent = ''; }
  buildSidebar();
}

let quizState = {};
function initQuiz(mi) { quizState[mi] = { idx: 0, right: 0, total: 0 }; renderQuestion(mi); }
function renderQuestion(mi) {
  const mod = MODULES[mi];
  const qs = quizState[mi];
  const body = document.getElementById(`quiz-body-${mi}`);
  const cnt = document.getElementById(`qcnt-${mi}`);
  if(qs.idx >= mod.quizzes.length) {
    const pct = Math.round(qs.right/mod.quizzes.length*100);
    body.innerHTML = `<div class="quiz-result">
      <div class="quiz-result-score" style="color:${pct>=50?'var(--green)':'var(--red)'}">${pct}%</div>
      <div class="quiz-result-sub">${qs.right} из ${mod.quizzes.length} правильно</div>
      <div style="font-size:14px;color:${pct>=50?'var(--green)':'var(--accent)'};margin-bottom:20px;">${pct===100?'Отлично! 🎉':pct>=50?'Хорошо! Можно двигаться дальше.':'Рекомендуем перечитать материал.'}</div>
      <button class="btn btn-outline" onclick="resetQuiz(${mi})">Пройти ещё раз</button>
    </div>`;
    if(cnt) cnt.textContent = 'Завершён';
    state.quizPassed[mi] = pct; save(); updateStats();
    return;
  }
  const q = mod.quizzes[qs.idx];
  if(cnt) cnt.textContent = `Вопрос ${qs.idx+1} из ${mod.quizzes.length}`;
  body.innerHTML = `
    <div class="quiz-q">${q.q}</div>
    ${q.code ? `<div class="quiz-code">${q.code}</div>` : ''}
    <div class="quiz-opts">
      ${q.opts.map((o,i)=>`<button class="quiz-opt" onclick="answer(${mi},${i})" id="qo-${mi}-${i}">${o}</button>`).join('')}
    </div>
    <div class="quiz-feedback" id="qf-${mi}"></div>
    <div id="qnav-${mi}" style="margin-top:14px;display:none;">
      <button class="btn btn-primary" onclick="nextQ(${mi})">Следующий →</button>
    </div>`;
}
function answer(mi, chosen) {
  const q = MODULES[mi].quizzes[quizState[mi].idx];
  document.querySelectorAll(`[id^="qo-${mi}-"]`).forEach(b=>b.disabled=true);
  const fb = document.getElementById(`qf-${mi}`);
  if(chosen === q.correct) {
    document.getElementById(`qo-${mi}-${chosen}`).classList.add('correct');
    fb.className = 'quiz-feedback ok'; fb.textContent = '✓ Верно! ' + q.explain;
    quizState[mi].right++; state.totalRight++;
  } else {
    document.getElementById(`qo-${mi}-${chosen}`).classList.add('wrong');
    document.getElementById(`qo-${mi}-${q.correct}`).classList.add('correct');
    fb.className = 'quiz-feedback bad'; fb.textContent = '✗ Неверно. ' + q.explain;
  }
  quizState[mi].total++; state.totalAnswered++;
  document.getElementById(`qnav-${mi}`).style.display = 'block';
  save(); updateStats();
}
function nextQ(mi) { quizState[mi].idx++; renderQuestion(mi); }
function resetQuiz(mi) { quizState[mi] = {idx:0, right:0, total:0}; renderQuestion(mi); }

buildModulePages();
buildSidebar();
</script>
</body>
</html>
