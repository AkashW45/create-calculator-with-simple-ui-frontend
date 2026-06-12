# Simple Calculator

A minimal, single-file calculator that supports basic arithmetic operations (addition, subtraction, multiplication, division) with input validation and error handling.

## Usage

Open `index.html` in any modern web browser. No build step, no dependencies.

- Enter two numbers in the input fields.
- Click an operation button (`+`, `−`, `×`, `÷`) to perform the calculation.
- The result updates instantly. Errors (e.g., empty fields, invalid numbers, division by zero) are displayed in red.

## Architecture

As per the agreed ADR (Architecture Decision Record), the calculator is implemented as a **single HTML file** containing embedded CSS and JavaScript. This monolithic approach minimizes complexity and meets the stated requirements without unnecessary layers.

- **Frontend**: Vanilla HTML + CSS + JavaScript (no frameworks, no build tools).
- **Validation**: Both inputs are required; non-numeric or empty inputs produce a clear error message.
- **Division**: Division by zero is explicitly caught and reported.

## Files

| Path         | Description                              |
|--------------|------------------------------------------|
| `index.html` | Main application file (UI + logic)       |
| `README.md`  | This file                                |

## Decision Records

The ADR for this project is captured in the prompt and summarised below:

- **ADR-001**: Adopt single-file monolithic architecture. No separate backend, no frameworks.

## License

This project is provided as a scaffold example. No license specified.
