# ⛽ Auto Flask — Fuel Cost-Effectiveness Calculator

A web application built with **Python**, **Flask**, and **Bootstrap 5** that compares gasoline and ethanol prices at the pump to determine the most economical fuel choice.

## 📋 Overview

Based on the standard thermodynamic efficiency ratio between ethanol and gasoline in flex-fuel vehicles (75% parity threshold), the application evaluates user-submitted prices and recommends the optimal option.

$$\text{Optimal Choice} = \begin{cases} \text{Ethanol}, & \text{if } P_{\text{ethanol}} \le 0.75 \times P_{\text{gasoline}} \\ \text{Gasoline}, & \text{otherwise} \end{cases}$$

### Features
- Server-side form handling via `GET` and `POST` HTTP methods in Flask.
- Decimal input normalization (comma-to-dot conversion) and client-side numeric constraints.
- Responsive interface styled with Bootstrap 5 and static asset management via `url_for`.

## 📂 Project Structure

```text
flask-fuel-calculator/
├── static/
│   └── img/
│       └── icon.png     # Application icon/logo
├── templates/
│   └── index.html       # Responsive UI form and result rendering (Jinja2 + Bootstrap 5)
├── app.py               # Flask application routes and parity calculation logic
└── requirements.txt     # Project dependencies
