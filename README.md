# Password Strength Checker

A lightweight, real-time **Password Strength Checker** built with HTML, CSS, and vanilla JavaScript. It evaluates password strength as you type, displays a glowing visual strength meter, and includes a toggle to show or hide the password.

## Features

- **Real-Time Evaluation:** Dynamically calculates and updates password strength on every keystroke.
- **Visual Strength Meter:** Color-coded progress bar with neon glow effects:
  - **Weak** (Red, 10% width)
  - **Moderate** (Yellow, 70% width)
  - **Strong** (Green, 100% width)
- **Show/Hide Password Toggle:** Easily switch between masked and plain-text password visibility.
- **Modern Dark UI:** Styled with a sleek dark theme, Poppins typography, and a subtle bottom reflection effect.

## How It Works

The strength score is calculated in `script.js` on a scale of `0` to `5`. A point (`+1`) is awarded for each of the following criteria met:

1. Password length is greater than 6 characters (`length > 6`)
2. Password length is 10 or more characters (`length >= 10`)
3. Contains at least one uppercase letter (`/[A-Z]/`)
4. Contains at least one digit (`/[0-9]/`)
5. Contains at least one alphanumeric character (`/[A-Za-z0-8]/`)

### Strength Thresholds
| Score | Classification | Indicator Color |
| :--- | :--- | :--- |
| `0 – 2` | **Weak Password** | Red (`#f00`) |
| `3 – 4` | **Moderate Password** | Yellow (`#eedc3d`) |
| `5` | **Strong Password** | Green (`#18e605`) |

## Project Structure

```text
├── index.html   # Markup for the password input, toggle button, and strength meter
├── style.css    # Dark-mode styling, neon glow animations, and responsive layout
└── script.js    # Strength calculation logic, DOM updates, and visibility toggle
```

## Getting Started

No build tools or dependencies are required. To run the project locally:

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser.

## Future Improvements

- Replace `/[A-Za-z0-8]/` with a special character check (e.g., `/[^A-Za-z0-9]/`) for stricter password validation.
- Fix the minor `border-radius: 1px solid #111;` typo in `style.css` (change to `border`).
- Listen to the `input` event on the password field instead of `keyup` on `document` to also catch pasted passwords.