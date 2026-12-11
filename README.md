# Ex.06 Design of a Standard Calculator
## Date:01-12-26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Smart Calculator</title>
<meta name="claude:search" content="A calculator web app that evaluates full expressions with parentheses, powers, square roots and percentages. It has a live result preview, keyboard support and a saved history list. Light and dark themes. Similar to a phone or desktop calculator.">
<style>
:root{--bg:#fdf2f8;--card:#ffffff;--text:#4a044e;--muted:#9d6aa5;--key:#fae8ff;--key-h:#f5d0fe;--op:#e9d5ff;--op-t:#7e22ce;--acc:#c026d3;--acc-h:#a21caf;--danger:#ffe4e6;--danger-t:#be123c;--line:#f5d0fe;--shadow:0 20px 60px rgba(162,28,175,.18);color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1a0b2e;--card:#2a1448;--text:#fdf4ff;--muted:#c4a7e7;--key:#3b1d63;--key-h:#4c2a7d;--op:#5b21b6;--op-t:#e9d5ff;--acc:#d946ef;--acc-h:#e879f9;--danger:#4c0519;--danger-t:#fda4af;--line:#4c2a7d;--shadow:0 20px 60px rgba(0,0,0,.55);color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1a0b2e;--card:#2a1448;--text:#fdf4ff;--muted:#c4a7e7;--key:#3b1d63;--key-h:#4c2a7d;--op:#5b21b6;--op-t:#e9d5ff;--acc:#d946ef;--acc-h:#e879f9;--danger:#4c0519;--danger-t:#fda4af;--line:#4c2a7d;--shadow:0 20px 60px rgba(0,0,0,.55);color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:20px;background:var(--bg);color:var(--text);font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif}
.wrap{display:flex;gap:18px;flex-wrap:wrap;justify-content:center;align-items:flex-start;width:100%}
.calc,.hist{background:var(--card);border:1px solid var(--line);border-radius:24px;box-shadow:var(--shadow)}
.calc{width:min(100%,340px);padding:18px}
.top{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.top h1{margin:0;font-size:15px;font-weight:650}
.theme{min-height:34px;width:34px;border-radius:10px;font-size:16px;padding:0}
.screen{min-height:104px;padding:10px 4px 14px;text-align:right;display:flex;flex-direction:column;justify-content:flex-end;overflow:hidden}
.expr{color:var(--muted);font-size:16px;min-height:22px;overflow-x:auto;white-space:nowrap}
.result{font-size:clamp(34px,11vw,46px);font-weight:500;letter-spacing:-.04em;font-variant-numeric:tabular-nums;white-space:nowrap;overflow-x:auto}
.result.err{color:var(--danger-t);font-size:22px}
.keys{display:grid;grid-template-columns:repeat(4,1fr);gap:9px}
button{border:0;border-radius:14px;min-height:54px;background:var(--key);color:var(--text);font:inherit;font-size:18px;font-weight:550;cursor:pointer;transition:background .12s,transform .12s}
button:hover{background:var(--key-h)}
button:active{transform:scale(.95)}
button:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.op{background:var(--op);color:var(--op-t)}
.op:hover{background:var(--key-h)}
.clr{background:var(--danger);color:var(--danger-t)}
.eq{background:var(--acc);color:#fff}
.eq:hover{background:var(--acc-h)}
.hist{width:min(100%,260px);padding:16px;max-height:490px;display:flex;flex-direction:column}
.hist h2{margin:0 0 10px;font-size:14px;display:flex;justify-content:space-between;align-items:center}
.hist h2 button{min-height:28px;font-size:12px;padding:0 10px;border-radius:8px}
.list{overflow-y:auto;display:flex;flex-direction:column;gap:6px}
.item{background:var(--key);border-radius:12px;padding:8px 10px;text-align:right;cursor:pointer;min-height:0;font-weight:400;font-size:13px;color:var(--muted)}
.item b{display:block;color:var(--text);font-size:17px;font-weight:550}
.empty{color:var(--muted);font-size:13px;text-align:center;padding:20px 0}
</style>
</head>
<body>
<div class="wrap">
  <main class="calc" aria-label="Calculator">
    <div class="top"><h1>Smart Calculator</h1><button class="theme" id="theme" aria-label="Toggle theme">◐</button></div>
    <section class="screen" aria-live="polite">
      <div class="expr" id="expr"></div>
      <output class="result" id="result">0</output>
    </section>
    <section class="keys" id="keys">
      <button class="clr" data-k="AC">AC</button>
      <button class="op" data-k="(">(</button>
      <button class="op" data-k=")">)</button>
      <button class="op" data-k="÷">÷</button>

      <button class="op" data-k="√">√</button>
      <button class="op" data-k="^2">x²</button>
      <button class="op" data-k="^">xʸ</button>
      <button class="op" data-k="%">%</button>

      <button data-k="7">7</button><button data-k="8">8</button><button data-k="9">9</button>
      <button class="op" data-k="×">×</button>
      <button data-k="4">4</button><button data-k="5">5</button><button data-k="6">6</button>
      <button class="op" data-k="−">−</button>
      <button data-k="1">1</button><button data-k="2">2</button><button data-k="3">3</button>
      <button class="op" data-k="+">+</button>
      <button data-k="0">0</button><button data-k=".">.</button>
      <button data-k="DEL" aria-label="Backspace">⌫</button>
      <button class="eq" data-k="=">=</button>
    </section>
  </main>
  <aside class="hist">
    <h2>History <button id="clearHist">Clear</button></h2>
    <div class="list" id="list"></div>
  </aside>
</div>

<script>
const exprEl = document.getElementById("expr");
const resEl = document.getElementById("result");
const listEl = document.getElementById("list");
let expr = "";
let justEvaluated = false;
let history = [];

try { history = JSON.parse(localStorage.getItem("calc-history") || "[]"); } catch (e) { history = []; }
function saveHistory() { try { localStorage.setItem("calc-history", JSON.stringify(history.slice(0, 30))); } catch (e) {} }

/* ---------- Parser (no eval) ---------- */
function tokenize(s) {
  const out = [];
  const re = /\s*(\d+\.?\d*|\.\d+|[+\-−×÷*\/^%√()])/gy;
  let m, last = 0;
  while ((m = re.exec(s)) !== null) { out.push(m[1]); last = re.lastIndex; }
  if (s.slice(last).trim() !== "") throw new Error("Invalid input");
  return out;
}

function evaluate(src) {
  let open = (src.match(/\(/g) || []).length - (src.match(/\)/g) || []).length;
  if (open > 0) src += ")".repeat(open);
  const t = tokenize(src);
  let i = 0;
  const peek = () => t[i];
  const next = () => t[i++];

  function parseExpr() {
    let v = parseTerm();
    while (peek() === "+" || peek() === "−" || peek() === "-") {
      const op = next(); const r = parseTerm();
      v = op === "+" ? v + r : v - r;
    }
    return v;
  }
  function parseTerm() {
    let v = parseUnary();
    while (["×", "*", "÷", "/"].includes(peek())) {
      const op = next(); const r = parseUnary();
      if ((op === "÷" || op === "/") && r === 0) throw new Error("Cannot divide by zero");
      v = (op === "×" || op === "*") ? v * r : v / r;
    }
    return v;
  }
  function parseUnary() {
    if (peek() === "−" || peek() === "-") { next(); return -parseUnary(); }
    if (peek() === "+") { next(); return parseUnary(); }
    return parsePower();
  }
  function parsePower() {
    let base = parsePostfix();
    if (peek() === "^") { next(); base = Math.pow(base, parseUnary()); }
    return base;
  }
  function parsePostfix() {
    let v = parsePrimary();
    while (peek() === "%") { next(); v /= 100; }
    return v;
  }
  function parsePrimary() {
    const tk = next();
    if (tk === undefined) throw new Error("Incomplete expression");
    if (tk === "(") {
      const v = parseExpr();
      if (next() !== ")") throw new Error("Missing parenthesis");
      return v;
    }
    if (tk === "√") {
      const v = parsePrimary();
      if (v < 0) throw new Error("Invalid input");
      return Math.sqrt(v);
    }
    if (/^[\d.]/.test(tk)) return parseFloat(tk);
    throw new Error("Invalid input");
  }

  const value = parseExpr();
  if (i < t.length) throw new Error("Invalid input");
  if (!Number.isFinite(value)) throw new Error("Result out of range");
  return value;
}

const fmt = v => String(Number(v.toPrecision(12)));

/* ---------- UI ---------- */
function render(finalError) {
  exprEl.textContent = expr;
  resEl.classList.remove("err");
  if (finalError) { resEl.textContent = finalError; resEl.classList.add("err"); return; }
  if (!expr) { resEl.textContent = "0"; return; }
  try { resEl.textContent = fmt(evaluate(expr)); }
  catch (e) { /* keep showing last good preview while typing */ }
}

function renderHistory() {
  listEl.innerHTML = "";
  if (!history.length) {
    const d = document.createElement("div");
    d.className = "empty"; d.textContent = "No calculations yet";
    listEl.appendChild(d); return;
  }
  history.forEach(h => {
    const b = document.createElement("button");
    b.className = "item";
    const strong = document.createElement("b");
    strong.textContent = h.result;
    b.append(document.createTextNode(h.expr + " ="), strong);
    b.addEventListener("click", () => { expr = h.result; justEvaluated = true; render(); });
    listEl.appendChild(b);
  });
}

function press(k) {
  const isOp = ["+", "−", "×", "÷", "^", "%"].includes(k);
  if (k === "AC") { expr = ""; justEvaluated = false; render(); return; }
  if (k === "DEL") { expr = expr.slice(0, -1); justEvaluated = false; render(); return; }
  if (k === "=") {
    if (!expr) return;
    try {
      const r = fmt(evaluate(expr));
      history.unshift({ expr, result: r });
      history = history.slice(0, 30);
      saveHistory(); renderHistory();
      expr = r; justEvaluated = true; render();
    } catch (e) { render(e.message); }
    return;
  }
  if (justEvaluated && !isOp && k !== "^2") expr = "";
  justEvaluated = false;
  const lastCh = expr.slice(-1);
  if (["+", "−", "×", "÷", "^"].includes(k) && ["+", "−", "×", "÷", "^"].includes(lastCh)) {
    expr = expr.slice(0, -1);
  }
  if (k === "√") { expr += "√("; }
  else if (k === ".") {
    const lastNum = expr.split(/[^\d.]/).pop();
    if (lastNum.includes(".")) return;
    expr += lastNum === "" ? "0." : ".";
  }
  else { expr += k; }
  render();
}

document.getElementById("keys").addEventListener("click", e => {
  const b = e.target.closest("button");
  if (b) press(b.dataset.k);
});

document.addEventListener("keydown", e => {
  if (e.ctrlKey || e.metaKey || e.altKey) return;
  const map = { "*": "×", "/": "÷", "-": "−" };
  const k = e.key;
  if (/^\d$/.test(k) || ["+", "(", ")", "^", "%", "."].includes(k)) press(k);
  else if (map[k]) press(map[k]);
  else if (k === "Enter" || k === "=") press("=");
  else if (k === "Backspace") press("DEL");
  else if (k === "Escape") press("AC");
  else return;
  e.preventDefault();
});

document.getElementById("clearHist").addEventListener("click", () => { history = []; saveHistory(); renderHistory(); });

document.getElementById("theme").addEventListener("click", () => {
  const root = document.documentElement;
  const dark = root.dataset.theme ? root.dataset.theme === "dark" : matchMedia("(prefers-color-scheme: dark)").matches;
  root.dataset.theme = dark ? "light" : "dark";
});

renderHistory();
render();
</script>
</body>
</html>

```
## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
