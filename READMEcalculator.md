[calculator.hml.txt](https://github.com/user-attachments/files/35496539/calculator.hml.txt)
<!DOCTYPE html>
<html>
<body>
<input type="number" id="num1" placeholder="First number">
<input type="number" id="num2" placeholder="Second number">
<button onclick="addNum()">+</button>
<button onclick="subNum()">-</button>
<button onclick="mulNum()">X</button>
<button onclick="DivNum()">÷</button>
<p>Result: <span id="sumResult">0</span></p>
<script>

function getnum() {
let a = Number(document.getElementById("num1").value);
let b = Number(document.getElementById("num2").value);
return {a, b};
}


function showResult(value) {

document.getElementById("sumResult").innerText = value;
}


function subNum() {
const { a, b} = getnum();
showResult(a-b);
}

function addNum() {
const{ a, b} = getnum();
showResult(a+b);
}

function mulNum() {
const{ a, b} =getnum();
showResult(a*b);
}

function DivNum() {
const{ a,b } =  getnum();

if( b === 0) {
showResult("Cannot be divided by Zero");
}

showResult(a/b);
}


</script>
</body>
</html>
