# CALCULATOR
Calculator Web Application This is a simple and responsive calculator built using HTML, CSS, and JavaScript in a single file. It performs basic arithmetic operations. The user interface is clean and neatly aligned using CSS Grid, making it easy to use on both desktop and mobile devices.
[code]
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator</title>

  <style>
    *{
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    body{
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #f1f5f9;
    }

    .calculator{
      width: 320px;
      background: #1f2937;
      padding: 20px;
      border-radius: 16px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.25);
    }

    #display{
      width: 100%;
      height: 60px;
      margin-bottom: 15px;
      padding: 10px 15px;
      font-size: 26px;
      text-align: right;
      border: none;
      border-radius: 10px;
      background: #111827;
      color: #ffffff;
    }

    .buttons{
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    button{
      height: 55px;
      font-size: 18px;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      background: #374151;
      color: #ffffff;
      transition: background 0.2s, transform 0.1s;
    }

    button:hover{
      background: #4b5563;
    }

    button:active{
      transform: scale(0.96);
    }

    .operator{
      background: #2563eb;
    }

    .operator:hover{
      background: #1d4ed8;
    }

    .danger{
      background: #dc2626;
    }

    .danger:hover{
      background: #b91c1c;
    }

    .equals{
      background: #16a34a;
      grid-row: span 2;
    }

    .equals:hover{
      background: #15803d;
    }

    .zero{
      grid-column: span 2;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <input type="text" id="display" disabled />

    <div class="buttons">
      <button class="danger" onclick="clearDisplay()">C</button>
      <button class="danger" onclick="deleteLast()">DEL</button>
      <button class="operator" onclick="appendValue('/')">/</button>
      <button class="operator" onclick="appendValue('*')">*</button>

      <button onclick="appendValue('7')">7</button>
      <button onclick="appendValue('8')">8</button>
      <button onclick="appendValue('9')">9</button>
      <button class="operator" onclick="appendValue('-')">-</button>

      <button onclick="appendValue('4')">4</button>
      <button onclick="appendValue('5')">5</button>
      <button onclick="appendValue('6')">6</button>
      <button class="operator" onclick="appendValue('+')">+</button>

      <button onclick="appendValue('1')">1</button>
      <button onclick="appendValue('2')">2</button>
      <button onclick="appendValue('3')">3</button>
      <button class="equals" onclick="calculate()">=</button>

      <button class="zero" onclick="appendValue('0')">0</button>
      <button onclick="appendValue('.')">.</button>
    </div>
  </div>

  <script>
    const display = document.getElementById("display");

    function appendValue(value) {
      display.value += value;
    }

    function clearDisplay() {
      display.value = "";
    }

    function deleteLast() {
      display.value = display.value.slice(0, -1);
    }

    function calculate() {
      try {
        display.value = eval(display.value);
      } catch (error) {
        display.value = "Error";
      }
    }
  </script>

</body>
</html>
