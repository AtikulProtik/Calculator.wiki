Welcome to the Calculator wiki!
<!DOCTYPE html>
<html>
<head>
	<title>Calculator</title>
</head>
<body>
	<h1>Calculator</h1>
	<div>
		<input type="text" id="display">
	</div>
	<div>
		<button id="btn1">1</button>
		<button id="btn2">2</button>
		<button id="btn3">3</button>
		<button id="btnPlus">+</button>
	</div>
	<div>
		<button id="btn4">4</button>
		<button id="btn5">5</button>
		<button id="btn6">6</button>
		<button id="btnMinus">-</button>
	</div>
	<div>
		<button id="btn7">7</button>
		<button id="btn8">8</button>
		<button id="btn9">9</button>
		<button id="btnMultiply">*</button>
	</div>
	<div>
		<button id="btn0">0</button>
		<button id="btnClear">Clear</button>
		<button id="btnEqual">=</button>
		<button id="btnDivide">/</button>
	</div>
</body>
</html>
var btns = document.querySelectorAll("button");
var display = document.querySelector("#display");

for (var i = 0; i < btns.length; i++) {
	btns[i].addEventListener("click", function() {
		if (this.id === "btnClear") {
			display.value = "";
		} else if (this.id === "btnEqual") {
			display.value = eval(display.value);
		} else {
			display.value += this.textContent;
		}
	});
}

