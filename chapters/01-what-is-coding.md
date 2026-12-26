## Chapter 1 — What is coding?

Coding is writing structured instructions or information that computers can process. HTML describes content and structure, CSS describes presentation, and JavaScript implements behavior. HTML is a markup language, CSS a style sheet language, and JavaScript a programming language.

### Essential vocabulary

- Syntax: rules for writing a language.
- Algorithm: a sequence of steps for solving a problem.
- Source code: human-readable code.
- Bug: an error or defect.
- Debugging: finding and correcting errors.
- Repository: project files and their revision history.
- Front end: the user-facing portion of an application.
- Back end: server-side systems and logic.

### First webpage

Save this as `index.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My First Website</title>
<style>
body { font-family: Arial, sans-serif; background: #f0f4f8; text-align: center; padding: 40px; }
button { background: #2563eb; color: white; padding: 12px 24px; border: none; border-radius: 8px; cursor: pointer; }
</style>
</head>
<body>
<h1>My First Website</h1>
<p id="message">I am learning to code.</p>
<button id="myButton">Click me</button>
<script>
document.getElementById("myButton").addEventListener("click", function () {
  document.getElementById("message").textContent = "My JavaScript works!";
});
</script>
</body>
</html>
```

The heading and paragraph are HTML. The style rules are CSS. The event listener is JavaScript; it changes the paragraph when the button is clicked.

### Exercise
Change the heading, button color, border radius and click message. Refresh the browser after saving.

### References
- [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)


## 1.5 Computational thinking

Computational thinking is a structured way of solving problems before writing code.

| Technique | Definition | Storyboard builder example |
| --- | --- | --- |
| Decomposition | Break a complex problem into smaller tasks. | Separate image uploads, scene fields, camera settings and export. |
| Pattern recognition | Identify repeated structures. | Each storyboard frame contains the same fields. |
| Abstraction | Keep essential details; omit unnecessary ones. | Represent a frame as a set of values. |
| Algorithm design | Develop the ordered instructions. | Collect fields, assemble and display a prompt. |

Foundational: break a task into steps. Intermediate: identify reusable functions and data structures. Advanced: design modular systems and evaluate tradeoffs.

## 1.6 Algorithms: input, process, output

An algorithm is a defined sequence of instructions designed to solve a problem, typically with a stopping condition. For a discount, input a price and percentage, calculate savings, subtract, then display the final price.

```javascript
const price = 100;
const discount = 20;
const savings = price * discount / 100;
const total = price - savings;
console.log(total.toFixed(2));
```

Expected output: `80.00`.

- The first two lines store inputs.
- Multiplication and division calculate savings.
- Subtraction produces the final price.
- `toFixed(2)` returns text with two decimal places; `console.log` displays it in the browser console.

## 1.7 Pseudocode

Pseudocode is an informal, human-readable plan, not executable source code.

```text
START
INPUT price
INPUT discount
SET savings TO price * discount / 100
SET total TO price - savings
DISPLAY total
END
```

Other common keywords: IF, ELSE, WHILE, FOR, RETURN. No universal pseudocode syntax exists.

## 1.8 Flowcharts

A flowchart depicts a process. Ovals indicate start/end, rectangles represent actions, diamonds show decisions, parallelograms represent input/output, and arrows show direction.

```text
Start → Enter name → Is the name empty?
                         Yes → Display error → Enter name
                         No  → Display greeting → End
```

## 1.9 Fundamental programming structures

Sequence executes instructions in order; selection chooses a path based on a condition; iteration repeats instructions.

```javascript
console.log("First");
console.log("Second");
console.log("Third");
```

Expected output: First, Second, Third, on separate lines.

```javascript
const age = 25;
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

Expected output: Adult. The condition checks if age is at least 18.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

Expected output: 1, 2, 3, 4, 5, one per line. The initialization starts at 1; the condition permits values through 5; the increment adds 1 after each iteration.

## 1.10 Syntax, semantics, and logic

| Term | Question | Example |
| --- | --- | --- |
| Syntax | Is it written correctly? | Missing closing parentheses cause syntax errors. |
| Semantics | What does it mean? | 10 + 5 is 15, while "10" + "5" is "105". |
| Logic | Does it achieve the goal? | Adding a discount instead of subtracting it produces the wrong total. |
| Runtime error | Does it fail during execution? | Reading an undeclared binding produces a ReferenceError. |

`console.log("Hello";` is invalid; correct it to `console.log("Hello");`.

## 1.11 Practical application: discount calculator

Open the [standalone discount calculator](../examples/discount-calculator.html), or use the integrated playground. Enter 150 and 25; the answer should be $112.50.

| Price | Discount | Expected result |
| --- | --- | --- |
| $100 | 20% | $80.00 |
| $150 | 25% | $112.50 |
| $49.99 | 10% | $44.99 |
| $200 | 0% | $200.00 |
| $200 | 100% | $0.00 |
| $200 | 120% | Validation error |
| -$100 | 20% | Validation error |

The form uses native input constraints. The submit handler prevents normal form navigation, reads values, converts them to numbers, applies the algorithm and formats currency using Intl.NumberFormat. Its labels associate with inputs; native controls support keyboard navigation; visible focus indicates the active control; role="status" announces results. Floating-point arithmetic is fine for this demo, but production finance needs explicit rounding rules.

## 1.12 Common mistakes

- Plan before coding; avoid trying to implement an entire application in one step.
- Test invalid inputs, empty values and boundaries, not just typical input.
- Read error messages, make one change at a time, and test after each.
- Understand number versus string values; prefer explicit conversion.
- Use semantic controls, proper labels and visible keyboard focus.

## 1.13 Exercises and solutions

### Exercise 1 — Decomposition
Break a personal budget tracker into at least five components.

**Solution:** Income entry, expense entry, category selection, balance calculation, transaction history and saved data.

### Exercise 2 — Algorithm design
Write pseudocode to calculate a price including sales tax.

**Solution:** INPUT price and tax rate; SET tax to price * rate / 100; SET total to price + tax; DISPLAY total.

### Exercise 3 — Debugging
Given price = 50 and quantity = 3, why is price + quantity incorrect?

**Solution:** It adds instead of multiplying. price * quantity produces 150.

### Exercise 4 — Predict output
What does this loop display?

```javascript
for (let i = 2; i <= 10; i += 2) console.log(i);
```

**Solution:** 2, 4, 6, 8, 10 on separate lines.

### Exercise 5 — Extend the calculator
Modify the output to show both final price and amount saved.

**Solution:** Use `result.textContent = "Final price: " + formatter.format(total) + " | You saved: " + formatter.format(savings);`.

## 1.14 Knowledge assessment

Use the chapter's interactive quiz to test computational thinking, pseudocode, decision symbols, control structures, logic, type conversion, accessibility and form behavior. Aim for at least 8 of 10 correct, then review missed concepts.

## 1.15 Glossary

- Computational thinking: structured problem-solving.
- Decomposition: divide problems into smaller pieces.
- Pattern recognition: notice recurring structures.
- Abstraction: focus on essentials.
- Algorithm: a defined procedure.
- Pseudocode: informal descriptions of instructions.
- Flowchart: visual representation of a process.
- Sequence, selection, iteration: ordered, conditional and repeated execution.
- Syntax, semantics, logic: rules, meaning and intended behavior.
- Validation: check whether information meets requirements.

## 1.16 References and next steps

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [MDN Control flow and errors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
- [MDN Loops and iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [MDN Form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)
- [MDN Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
- [WHATWG HTML](https://html.spec.whatwg.org/)
- [ECMAScript](https://tc39.es/ecma262/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

Cross-references: Chapters 32–35 (types, operators, control flow), 36 (functions), 38 (objects), 42 (forms), 67 (architecture). Next: Chapter 2 — How computers understand instructions.
