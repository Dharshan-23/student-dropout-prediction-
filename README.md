# Student Dropout Prediction

An offline browser-based machine learning mini project that estimates a student's dropout risk using a logistic regression model embedded directly in `index.html`.

## Description

Student Dropout Prediction helps identify students who may need academic support by analyzing attendance, GPA, family income, daily study hours, and previous exam score. The app runs fully in the browser, so no backend server, database, or installation step is required.

## Features

- Offline prediction using pre-computed logistic regression weights
- Simple student details form with instant dropout-risk output
- Dropout probability, risk level, and visual risk meter
- Feature-wise risk analysis and recommended support actions
- Sample synthetic student dataset included for reference
- Static HTML/CSS/JavaScript implementation that is easy to host on GitHub Pages

## Live Demo

GitHub Pages URL after publishing:

https://dharshan-23.github.io/student-dropout-prediction-/

## Project Structure

```text
.
|-- index.html
|-- README.md
`-- data/
    `-- student_data.csv
```

## How To Run

Open `index.html` in any modern web browser.

No package installation is needed.

## Model Overview

The prediction logic uses a logistic regression model trained on 500 synthetic student records. Inputs are standardized with z-score scaling, multiplied by pre-computed feature weights, and passed through a sigmoid function to produce a dropout probability.

Key input factors:

- Attendance percentage
- GPA
- Family income
- Study hours per day
- Previous exam score

## Repository

https://github.com/Dharshan-23/student-dropout-prediction-
