# 1. Web Basics

HTML: Know how web pages are structured (tags, attributes, forms). [DONE]

JavaScript: Understand how scripts run in the browser, especially DOM manipulation methods like innerHTML, document.write(), and eval(). Learn their behavior, risks, and best practices for safe usage.

HTTP: Requests, responses, headers, cookies, query parameters. [DONE]

# 2. Browser Security Concepts

Same-Origin Policy (SOP): Prevents scripts from one site accessing data from another.

Cookies & Sessions: How authentication tokens are stored and used.

DOM (Document Object Model): How browsers represent and update page content dynamically.

# 3. User Input & Output  [DONE]

Input handling: How websites accept user data (forms, comments, URLs).

Output rendering: How that data is displayed back to users.

Key idea: Untrusted input should never be directly executed as code.

# 4. Types of XSS  [DONE]

Stored XSS: Payload saved on the server (e.g., in a database).

Reflected XSS: Payload reflected immediately in the response (via URL or form).

DOM-based XSS: Payload executed entirely in the browser via unsafe JavaScript.

# 5. Security Practices

Sanitization & Encoding: Escaping special characters before output.

CSP (Content Security Policy): Restricting what scripts can run.

Input Validation: Ensuring only expected data types/values are accepted.

# 6. Attack Surface Awareness

Where user input is stored or reflected:

Comments, reviews, chat messages

Profile fields

URL parameters, fragments

Admin dashboards