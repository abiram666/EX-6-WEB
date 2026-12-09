# Ex.06 Design of a Standard Calculator
## Date:22/11/2026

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
```
<!DOCTYPE html>
<html>
<head>
    <title> Simple Calculator </title>
    <link href="style.css" rel="stylesheet">
</head>
<body>
<center>
<div class="box">
<h2>Simple Calculator</h2>

<input type="number" id="n1" placeholder="Enter first number">
<br><br>

<input type="number" id="n2" placeholder="Enter second number">
<br><br>

<button onclick="calculate('+')">+</button>
<button onclick="calculate('-')">-</button>
<button onclick="calculate('*')">*</button>
<button onclick="calculate('/')">/</button>

<h3 id="result">Result:</h3>

<script>
function calculate(op) {
    let a = Number(document.getElementById("n1").value);
    let b = Number(document.getElementById("n2").value);
    let r;

    if (op == '+')
        r = a + b;
    else if (op == '-')
        r = a - b;
    else if (op == '*')
        r = a * b;
    else if (op == '/')
        r = b != 0 ? a / b : "Cannot divide by zero";

    document.getElementById("result").innerHTML = "Result: " + r;
}
</script>
</div>

</center>
</body>
</html>
```

## OUTPUT:
<img width="401" height="292" alt="image" src="https://github.com/user-attachments/assets/6cbd39a7-bbed-4e66-8e69-c6b181bcbe90" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
