# Beginning Coding in HTML, CSS, and JavaScript

Started: December 25, 2026. Daily expansion. Beginner to advanced.

## Curriculum

### Part 1: Foundations of Coding

- [ ] 1. What is coding?
- [ ] 2. How computers understand instructions
- [ ] 3. Programming and markup languages
- [ ] 4. How the internet works
- [ ] 5. How browsers render websites
- [ ] 6. Setting up your coding environment

### Part 2: HTML — Website Structure

- [ ] 7. HTML syntax and document structure
- [ ] 8. Elements, tags and attributes
- [ ] 9. Text, headings and formatting
- [ ] 10. Links, navigation and file paths
- [ ] 11. Images, audio and video
- [ ] 12. Lists, tables and semantic HTML
- [ ] 13. Forms and input elements
- [ ] 14. HTML accessibility and metadata

### Part 3: CSS — Visual Design

- [ ] 15. CSS syntax and selectors
- [ ] 16. Cascade, specificity and inheritance
- [ ] 17. Colors, gradients and backgrounds
- [ ] 18. Typography and fonts
- [ ] 19. Units and measurements
- [ ] 20. The CSS box model
- [ ] 21. Display and positioning
- [ ] 22. Borders, shadows and visual effects

### Part 4: Layouts and Responsive Design

- [ ] 23. Flexbox
- [ ] 24. CSS Grid
- [ ] 25. Responsive web design
- [ ] 26. Media and container queries
- [ ] 27. Transitions and transformations
- [ ] 28. CSS animations
- [ ] 29. CSS variables and design systems

### Part 5: JavaScript Fundamentals

- [ ] 30. JavaScript syntax and statements
- [ ] 31. Variables and constants
- [ ] 32. Data types and type conversion
- [ ] 33. Operators and expressions
- [ ] 34. Conditional statements
- [ ] 35. Loops and iteration
- [ ] 36. Functions and scope
- [ ] 37. Arrays and array methods
- [ ] 38. Objects and object methods

### Part 6: Interactive Web Development

- [ ] 39. The DOM
- [ ] 40. Selecting and modifying elements
- [ ] 41. Events and event listeners
- [ ] 42. Forms and validation
- [ ] 43. Dynamic content generation
- [ ] 44. Browser storage and saved preferences

### Part 7: Advanced JavaScript

- [ ] 45. Modern JavaScript syntax
- [ ] 46. Closures and execution context
- [ ] 47. Classes and prototypes
- [ ] 48. Modules and code organization
- [ ] 49. Promises and asynchronous programming
- [ ] 50. Error handling and debugging

### Part 8: APIs and Data

- [ ] 51. JSON and data structures
- [ ] 52. HTTP requests and responses
- [ ] 53. REST APIs and Fetch
- [ ] 54. Working with external services
- [ ] 55. Authentication and authorization

### Part 9: Professional Development Tools

- [ ] 56. Visual Studio Code
- [ ] 57. Terminal and command-line tools
- [ ] 58. Git version control
- [ ] 59. GitHub and collaboration
- [ ] 60. Node.js, npm and build tools

### Part 10: Website Quality and Deployment

- [ ] 61. Web accessibility
- [ ] 62. Search engine optimization
- [ ] 63. Performance optimization
- [ ] 64. Testing and browser compatibility
- [ ] 65. Web security fundamentals
- [ ] 66. Hosting, domains and deployment

### Part 11: Modern Web Applications

- [ ] 67. JavaScript application architecture
- [ ] 68. Introduction to frameworks and libraries
- [ ] 69. Progressive web apps and offline functionality

### Part 12: Practical Projects and Mastery

- [ ] 70. Beginner website projects
- [ ] 71. Intermediate interactive applications
- [ ] 72. Advanced capstone projects and professional portfolio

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

## Expansion protocol
Review completed sections, expand the next unfinished subsection with definitions, syntax, annotated examples, exercises and solutions, common errors, accessibility, references and cross-links. Preserve previous material. Update the index and dated revision history.

## Revision history
- 2026-12-25: Established 72-chapter curriculum and introductory Chapter 1 material. Chapter 1 remains in progress. Next: expand foundational concepts and exercises.
