# Ex.No:06 JavaScript Calculator
## Date:9-12-2026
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
~~~
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Calculator</title>
</head>
<body>

  <h3>Calculator</h3>

  <input type="text" id="display" readonly><br><br>

  <button onclick="display.value=''">C</button>
  <button onclick="display.value=display.value.slice(0,-1)">DEL</button>
  <button onclick="display.value+='/'">÷</button>
  <button onclick="display.value+='*'">×</button><br>

  <button onclick="display.value+='7'">7</button>
  <button onclick="display.value+='8'">8</button>
  <button onclick="display.value+='9'">9</button>
  <button onclick="display.value+='-'">−</button><br>

  <button onclick="display.value+='4'">4</button>
  <button onclick="display.value+='5'">5</button>
  <button onclick="display.value+='6'">6</button>
  <button onclick="display.value+='+'">+</button><br>

  <button onclick="display.value+='1'">1</button>
  <button onclick="display.value+='2'">2</button>
  <button onclick="display.value+='3'">3</button>
  <button onclick="try { let r = eval(display.value); display.value = isFinite(r) ? r : 'Error'; } catch(e) { display.value = 'Error'; }">=</button><br>

  <button onclick="display.value+='0'">0</button>
  <button onclick="display.value+='.'">.</button>

</body>
</html>
~~~


## OUTPUT
![alt text](<Screenshot 2026-12-09 220617.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
