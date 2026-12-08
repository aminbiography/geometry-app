<p align="center">  
  <img src="https://img.shields.io/badge/aminbiography%20%7C%20Repository-14-skyblue?style=for-the-badge&labelColor=green" alt="aminbiography | Repository No. 14">
   <img src="https://img.shields.io/static/v1?label=Development&amp;message=Study%20Based&amp;color=purple&amp;style=for-the-badge&amp;labelColor=green" alt="Development - Study Based">
</p>

---

# Geometry Calculator App    

A simple and interactive Geometry Calculator built with HTML, CSS, and vanilla JavaScript. Calculate the area of different geometric shapes by entering their dimensions and clicking the Calculate button.

## Live Demo

[View Geometry Calculator App](https://aminbiography.github.io/geometry-app/)

## Introduction

The Geometry Calculator App is a front-end web application designed to make basic geometric area calculations easier.

Users can enter the required measurements for different shapes and calculate their areas directly in the browser. JavaScript handles the calculations and dynamically displays the results through DOM manipulation.

The project also includes a blog page featuring introductory explanations of JavaScript and Document Object Model (DOM) concepts.

## Features

- Calculate the area of six geometric shapes.
- Input fields for shape dimensions.
- Individual Calculate buttons for each shape.
- Dynamic result display using JavaScript.
- Shape illustrations and calculation formulas.
- Responsive page layout using CSS media queries.
- Additional blog page with JavaScript learning topics.

## Geometric Calculations

The application supports the following shapes:

| Shape | Area Formula |
|---|---|
| Triangle | \(A = \frac{1}{2} \times b \times h\) |
| Rectangle | \(A = w \times l\) |
| Parallelogram | \(A = b \times h\) |
| Rhombus | \(A = \frac{1}{2} \times d_1 \times d_2\) |
| Pentagon | \(A = \frac{1}{2} \times p \times b\) |
| Ellipse | \(A = 3.15 \times a \times b\) |

**Note:** The ellipse calculation uses 3.15 as an approximation of π. The pentagon calculation uses the entered perimeter and apothem values.

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- Document Object Model (DOM)
- JavaScript Event Listeners
- CSS Grid
- CSS Flexbox
- Responsive Web Design
- Font Awesome
- Google Fonts (Open Sans)

## Repository Structure

```text
geometry-app/
├── images/
│   ├── triangle.png
│   ├── rectangle.png
│   ├── parallelogram.png
│   ├── rhombus.png
│   ├── pentagon.png
│   ├── ellipse.png
│   └── pi.png
├── js/
│   └── genious.js
├── style/
│   └── genious.css
├── index.html
├── blog.html
└── README.md
```

## How It Works

1. Select a geometric shape.
2. Enter the required dimensions in the input fields.
3. Click the corresponding **Calculate** button.
4. JavaScript retrieves the input values.
5. The application applies the relevant area formula.
6. The calculated result appears in the output field.

## Blog Topics

The project includes a separate blog page covering introductory JavaScript concepts:

- What is the Document Object Model (DOM)?
- The purpose of DOM in web development.
- Selecting HTML elements using DOM methods.
- DOM element selection methods:
  - `getElementById()`
  - `getElementsByClassName()`
  - `getElementsByTagName()`
  - `querySelector()`
  - `querySelectorAll()`
- JavaScript event bubbling.
- The `addEventListener()` method.
- Callback functions and their applications.

## How to Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/aminbiography/geometry-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd geometry-app
   ```

3. Open `index.html` in your web browser.

No additional installation or build tools are required.

## Learning Objectives

- Practice HTML structure and CSS styling.
- Understand JavaScript functions and calculations.
- Apply mathematical formulas through programming.
- Retrieve input values from HTML elements.
- Manipulate DOM elements dynamically.
- Handle button click events using event listeners.
- Build responsive web page layouts.
- Develop practical front-end programming skills.

## Purpose

This repository is maintained as a practical learning project for front-end web development. It demonstrates how HTML, CSS, and JavaScript can work together to build an interactive geometry calculator while strengthening JavaScript and DOM manipulation fundamentals.

---

## Author

**Mohammad Aminul Islam**

GitHub: [aminbiography](https://github.com/aminbiography/)

---

## Tags

#GeometryCalculator #GeometryApp #JavaScript #VanillaJavaScript #HTML5 #CSS3 #DOMManipulation #JavaScriptProjects #AreaCalculator #Mathematics #FrontendDevelopment #WebDevelopment #ResponsiveDesign #CodingPractice #LearnJavaScript
