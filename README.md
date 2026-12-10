# Age Calculator

## Table of Contents

- [Introduction](#introduction)
- [Application Idea](#application-idea)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Advanced Web Concepts](#advanced-web-concepts)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#project-structure)
- [Contributors](#contributors)

## Introduction

A simple web application that calculates a person's age in years and months from their year and month of birth. It is built with HTML, CSS, and vanilla JavaScript.

## Application Idea

Knowing your exact age in years and months is useful for forms, applications, and everyday curiosity. The aim of this application is to give users a quick, clean tool that returns their age instantly, with clear feedback when the input is missing or invalid.

## Features

- Calculate age in years and months from the year and month of birth
- Result calculated against the current date, so it is always up to date
- Input validation: empty fields, invalid years, and months outside 1 to 12 are rejected
- Error messages displayed in an animated modal with a dimmed overlay
- Hover animation on the calculate button
- Icons from Font Awesome

## Technologies Used

- **HTML5**: Page structure and semantic sections.
- **CSS3**: Styling, Flexbox layout, transitions, and modal animation.
- **JavaScript (ES6)**: Age calculation, validation, and DOM manipulation.
- **Font Awesome**: Icons, loaded through a CDN.

## Advanced Web Concepts

1. **Working with the JavaScript `Date` object**
   The script reads the current year and month from `new Date()` (adding 1 to the month because `getMonth()` starts counting from 0). It subtracts the birth year and month from the current ones, and when the month difference is negative it borrows 12 months and reduces the years by one.

2. **Modal with CSS transitions**
   Errors are shown in a custom modal instead of a browser `alert()`. The modal is hidden with `transform: scale(0)` and appears smoothly when the `active` class is added through JavaScript. A matching overlay fades in behind it, and both are closed by removing the class.

3. **DOM manipulation and event handling**
   The script uses `querySelector`, `getElementById`, and `querySelectorAll` to read the inputs and write the result back into the page, with click listeners on the calculate and close buttons.

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- An internet connection (needed to load the Font Awesome icons from the CDN)
- Optional: Git, to clone the repository

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/age-calculator.git
   ```

2. Navigate to the project folder:

   ```bash
   cd age-calculator
   ```

3. Open `index.html` in your browser (double-click it, or use an extension like VS Code Live Server).

## Project Structure

```
age-calculator/
├── index.html
├── styles.css
└── script.js
```

## Contributors

- [Wasan Bin Owayed]((https://github.com/wasanalowayed))
