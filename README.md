# Ex.No:06 JavaScript Calculator
## Date:4.12.2026
## Namee: Havithra S
## Ref No: 26011976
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
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Modern Calculator</title>
    <style>
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #0f172a;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        
        .calculator {
            background-color: #1e293b;
            padding: 24px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            width: 320px;
        }

        
        #display {
            width: 100%;
            height: 60px;
            background-color: #0f172a;
            border: none;
            outline: none;
            border-radius: 8px;
            color: #38bdf8;
            font-size: 28px;
            text-align: right;
            padding: 0 16px;
            box-sizing: border-box;
            margin-bottom: 20px;
        }

        
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        
        button {
            height: 60px;
            border: none;
            outline: none;
            border-radius: 12px;
            font-size: 20px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            background-color: #334155;
            color: #f8fafc;
        }

    
        button:hover {
            background-color: #475569;
            transform: translateY(-2px);
        }

        button:active {
            transform: translateY(0);
        }

        
        .operator {
            background-color: #f97316;
            color: white;
        }

        .operator:hover {
            background-color: #ea580c;
        }

        
        .clear {
            background-color: #ef4444;
            color: white;
        }

        .clear:hover {
            background-color: #cddc26;
        }

        /* Equal to button green colour */
        .equal {
            background-color: #4810b9;
            color: white;
        }

        .equal:hover {
            background-color: #059669;
        }
    </style>
    <script>
        function Append(x) {
            document.getElementById("display").value += x;
        }
        function equal() {
            try {
                document.getElementById("display").value = eval(document.getElementById("display").value);
            } catch(err) {
                document.getElementById("display").value = "Error";
            }
        }
        function AC() {
            document.getElementById("display").value = "";
        }
    </script>
</head>
<body>

    <div class="calculator">
        
        <input type="text" id="display" readonly>
        
        
        <div class="buttons">
            <button class="clear" onclick="AC()">AC</button>
            <button class="operator" onclick="Append('/')">/</button>
            <button class="operator" onclick="Append('*')">*</button>
            <button class="operator" onclick="Append('-')">-</button>

            <button onclick="Append('7')">7</button>
            <button onclick="Append('8')">8</button>
            <button onclick="Append('9')">9</button>
            <button class="operator" rowspan="2" onclick="Append('+')">+</button>

            <button onclick="Append('4')">4</button>
            <button onclick="Append('5')">5</button>
            <button onclick="Append('6')">6</button>
            <button class="equal" onclick="equal()">=</button>

            <button onclick="Append('1')">1</button>
            <button onclick="Append('2')">2</button>
            <button onclick="Append('3')">3</button>
            <button onclick="Append('0')">0</button>
        </div>
    </div>

</body>
</html>

~~~


## OUTPUT!

![alt text](<Screenshot 2026-12-04 213156.png>)


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
