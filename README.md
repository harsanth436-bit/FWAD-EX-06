EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple JavaScript Calculator</title>

  <!-- Internal CSS -->
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f0f2f5;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .calculator {
      background-color: #222;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
      width: 280px;
    }

    #display {
      width: 100%;
      height: 55px;
      font-size: 24px;
      text-align: right;
      padding: 10px;
      margin-bottom: 15px;
      border: none;
      border-radius: 6px;
      background-color: #333;
      color: #fff;
      box-sizing: border-box;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      padding: 15px;
      font-size: 18px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      background-color: #444;
      color: rgb(255, 255, 255);
    }

    button:hover {
      background-color: #555;
    }

    .operator {
      background-color: #ff9500;
    }

    .operator:hover {
      background-color: #e08500;
    }

    .clear {
      background-color: #d9534f;
      grid-column: span 2;
    }

    .clear:hover {
      background-color: #c9302c;
    }

    .equals {
      background-color: #28a745;
      grid-column: span 2;
    }

    .equals:hover {
      background-color: #218838;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <input type="text" id="display" readonly placeholder="0">

    <div class="buttons">
      <button class="clear" onclick="clearDisplay()">C</button>
      <button onclick="deleteLast()">DEL</button>
      <button class="operator" onclick="appendValue('/')">÷</button>

      <button onclick="appendValue('7')">7</button>
      <button onclick="appendValue('8')">8</button>
      <button onclick="appendValue('9')">9</button>
      <button class="operator" onclick="appendValue('*')">×</button>

      <button onclick="appendValue('4')">4</button>
      <button onclick="appendValue('5')">5</button>
      <button onclick="appendValue('6')">6</button>
      <button class="operator" onclick="appendValue('-')">-</button>

      <button onclick="appendValue('1')">1</button>
      <button onclick="appendValue('2')">2</button>
      <button onclick="appendValue('3')">3</button>
      <button class="operator" onclick="appendValue('+')">+</button>

      <button onclick="appendValue('0')">0</button>
      <button onclick="appendValue('.')">.</button>
      <button class="equals" onclick="calculate()">=</button>
    </div>
  </div>

  <!-- Internal JavaScript -->
  <script>
    const display = document.getElementById("display");

    function appendValue(val) {
      if (display.value === "Error" || display.value === "Cannot divide by 0") {
        display.value = "";
      }
      display.value += val;
    }

    function clearDisplay() {
      display.value = "";
    }

    function deleteLast() {
      if (display.value === "Error" || display.value === "Cannot divide by 0") {
        display.value = "";
      } else {
        display.value = display.value.slice(0, -1);
      }
    }

    function calculate() {
      try {
        if (display.value === "") return;

        let result = eval(display.value);

        // Handle division by zero (e.g., 5/0 gives Infinity)
        if (!isFinite(result)) {
          display.value = "Cannot divide by 0";
        } else {
          display.value = result;
        }
      } catch (error) {
        display.value = "Error";
      }
    }
  </script>

</body>
</html>
```
OUTPUT:


<img width="555" height="583" alt="Screenshot 2026-12-18 120753" src="https://github.com/user-attachments/assets/2915cc06-5154-4d5d-aabf-1a4cb472dd4c" />

RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
