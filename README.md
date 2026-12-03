# Ex.No:06 JavaScript Calculator
## Date: 2 / 12 / 2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JavaScript Calculator</title>
  <style>
    :root { color-scheme: dark; font-family: system-ui, sans-serif; background: #10131c; color: #f5f6fa; }
    * { box-sizing: border-box; }
    body { min-height: 100vh; margin: 0; display: grid; place-items: center; padding: 24px; }
    .calculator { width: min(100%, 360px); padding: 22px; border: 1px solid #30374a; border-radius: 24px; background: #191e2b; box-shadow: 0 24px 70px #0008; }
    h1 { margin: 0 0 16px; font-size: 1.1rem; font-weight: 600; color: #b7bfd2; }
    .display { width: 100%; min-height: 94px; padding: 16px; margin-bottom: 16px; border: 0; border-radius: 14px; background: #10141e; color: #fff; text-align: right; font: 2rem ui-monospace, monospace; overflow: hidden; }
    .keys { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
    button { min-height: 60px; border: 0; border-radius: 14px; background: #292f40; color: #f5f6fa; font: 600 1.2rem system-ui, sans-serif; cursor: pointer; transition: transform .08s, filter .15s; }
    button:hover { filter: brightness(1.18); } button:active { transform: scale(.96); }
    button.operator { background: #343e58; color: #a9c2ff; }
    button.utility { background: #49323a; color: #ffb5bc; }
    button.equals { grid-row: span 2; background: #7b9cff; color: #101729; }
    button.zero { grid-column: span 2; }
    .hint { margin: 14px 2px 0; color: #929bb0; font-size: .78rem; text-align: center; }
    @media (max-width: 380px) { .calculator { padding: 16px; } button { min-height: 54px; } }
  </style>
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <h1>Calculator</h1>
    <output class="display" id="display" aria-live="polite">0</output>
    <div class="keys">
      <button class="utility" data-action="clear" aria-label="Clear">C</button>
      <button class="utility" data-action="delete" aria-label="Delete last character">⌫</button>
      <button class="operator" data-value="(">(</button>
      <button class="operator" data-value=")">)</button>
      <button data-value="7">7</button><button data-value="8">8</button><button data-value="9">9</button><button class="operator" data-value="/">÷</button>
      <button data-value="4">4</button><button data-value="5">5</button><button data-value="6">6</button><button class="operator" data-value="*">×</button>
      <button data-value="1">1</button><button data-value="2">2</button><button data-value="3">3</button><button class="operator" data-value="-">−</button>
      <button class="zero" data-value="0">0</button><button data-value=".">.</button><button class="operator" data-value="+">+</button>
      <button data-action="sign" aria-label="Change sign">+/−</button><button data-value="%">%</button><button class="equals" data-action="equals" aria-label="Equals">=</button>
    </div>
    <p class="hint">Use your keyboard or tap the buttons</p>
  </main>
  <script>
    const display = document.querySelector("#display");
    let expression = "";
    let justCalculated = false;

    function render(value = expression || "0") {
      display.textContent = value.replaceAll("*", "×").replaceAll("/", "÷").replaceAll("-", "−");
    }
    function append(value) {
      if (justCalculated && /[0-9.(]/.test(value)) expression = "";
      if (justCalculated && /[+*/%)-]/.test(value)) { /* continue from the result */ }
      justCalculated = false;
      if (value === "." && /(?:^|[+*/%(.-])\d*\.\d*$/.test(expression)) return;
      expression += value;
      render();
    }
    function tokenize(input) {
      const tokens = input.match(/\d*\.\d+|\d+\.?\d*|[()+\-*/%]/g) || [];
      if (tokens.join("") !== input) throw Error("Invalid input");
      return tokens;
    }
    function calculate(input) {
      const tokens = tokenize(input);
      let i = 0;
      function primary() {
        const t = tokens[i++];
        if (t === "+") return primary();
        if (t === "-") return -primary();
        if (t === "(") {
          const value = sum();
          if (tokens[i++] !== ")") throw Error("Missing )");
          return value;
        }
        const n = Number(t);
        if (t === undefined || !Number.isFinite(n)) throw Error("Invalid number");
        return n;
      }
      function product() {
        let value = primary();
        while (["*", "/", "%"].includes(tokens[i])) {
          const op = tokens[i++], rhs = primary();
          if ((op === "/" || op === "%") && rhs === 0) throw Error("Cannot divide by zero");
          value = op === "*" ? value * rhs : op === "/" ? value / rhs : value % rhs;
        }
        return value;
      }
      function sum() {
        let value = product();
        while (tokens[i] === "+" || tokens[i] === "-") {
          const op = tokens[i++], rhs = product();
          value = op === "+" ? value + rhs : value - rhs;
        }
        return value;
      }
      const result = sum();
      if (i !== tokens.length || !Number.isFinite(result)) throw Error("Invalid expression");
      return Number.parseFloat(result.toPrecision(12)).toString();
    }
    function equals() {
      if (!expression) return;
      try {
        expression = calculate(expression);
        justCalculated = true;
        render();
      } catch (error) {
        display.textContent = error.message;
        expression = "";
        justCalculated = false;
      }
    }
    document.querySelector(".keys").addEventListener("click", (event) => {
      const button = event.target.closest("button");
      if (!button) return;
      if (button.dataset.action === "clear") { expression = ""; justCalculated = false; render(); }
      else if (button.dataset.action === "delete") { expression = expression.slice(0, -1); justCalculated = false; render(); }
      else if (button.dataset.action === "equals") equals();
      else if (button.dataset.action === "sign") {
        if (expression) { expression = "-(" + expression + ")"; justCalculated = false; render(); }
      } else append(button.dataset.value);
    });
    document.addEventListener("keydown", (event) => {
      if (/^[0-9.+\-*/()%]$/.test(event.key)) { event.preventDefault(); append(event.key); }
      else if (event.key === "Enter" || event.key === "=") { event.preventDefault(); equals(); }
      else if (event.key === "Backspace") { expression = expression.slice(0, -1); justCalculated = false; render(); }
      else if (event.key === "Escape") { expression = ""; justCalculated = false; render(); }
    });
  </script>
</body>
</html>

```

## OUTPUT

<img width="1917" height="960" alt="image" src="https://github.com/user-attachments/assets/49bfc2ef-b860-4be5-b042-f13ccaf033ca" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
