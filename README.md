# Demo Web App – Automation Testing

## Project Overview
This project focuses on automating the testing of an online shopping website using **Python, Selenium WebDriver, and Pytest**.

It automates the complete shopping workflow, from user login to order confirmation and logout.

**Website:** https://demowebshop.tricentis.com/

## Technologies Used
- Python
- Selenium WebDriver
- Pytest
- Chrome WebDriver

## Test Scenarios Covered
- User Login
- Product Selection
- Product Sorting
- Add Products to Cart
- Update Cart Quantity
- Remove Products from Cart
- Checkout Process
- Order Confirmation
- User Logout

## Project Structure

```text
demowebapp/
│
├── login.py
├── product.py
├── cart.py
├── checkout.py
├── logout.py
├── test_webapp.py
│
├── reports/
│   └── report.html
│
├── Test Cases.xlsx
├── Test Plan.docx
├── Bug Report.docx
└── Report.docx
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/USERNAME/demowebapp.git
```

**2. Navigate to the project folder**

```bash
cd demowebapp
```

**3. Install required dependencies**

```bash
pip install selenium pytest
```

**4. Run the automation test**

```bash
pytest test_webapp.py -v
```

## Test Reports
The project includes an HTML test report in the `reports` folder.

## Purpose
The main purpose of this project is to practice web automation testing, understand the Page Object Model (POM), and automate essential e-commerce functionalities.

---

**Project Type:** Web Automation Testing  
**Language:** Python  
**Testing Framework:** Pytest  
**Automation Tool:** Selenium WebDriver