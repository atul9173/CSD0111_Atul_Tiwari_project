# Personal Expense Tracker — CSD0111 Project Studio-I

**Student Name:** Atul Tiwari  
**Roll Number:** BETN1CS26112  
**Semester:** 1st Semester (B.Tech – Computer Science & Engineering)  
**Course:** CSD0111 – Project Studio-I  
**Academic Session:** July–December 2026  

---

## 1. Project Overview
The **Personal Expense Tracker** is an integrated mini-project combining front-end web development (**HTML5, CSS3, JavaScript**) with Microsoft Office productivity tools (**MS Word, MS Excel, MS PowerPoint**). It allows students and everyday users to record daily income and expenses, validate inputs, view real-time financial summaries, filter expenses by category, and analyze monthly spending trends using Excel formulas and charts.

---

## 2. Folder Structure
```text
CSD0111_Atul_Tiwari_Project/
 ├── 01_Word_Documentation/
 │    └── Project_Report.docx          (Project documentation with embedded screenshots)
 ├── 02_Excel_Workbook/
 │    └── Project_Data.xlsx            (22 sample records + formulas + Pie & Bar charts)
 ├── 03_PowerPoint/
 │    └── Project_Presentation.pptx    (10-slide presentation deck)
 ├── 04_Website/
 │    ├── index.html                   (Main interactive web application)
 │    ├── style.css                    (Stylesheet)
 │    └── script.js                    (JavaScript module)
 ├── 05_Screenshots/
 │    └── Project_Screenshots/         (5 working screenshots of web app & Excel charts)
 └── README.md                         (Project overview and setup guide)
```

---

## 3. Technologies Integrated
* **HTML5:** Semantic structure for summary KPI cards, transaction entry form, category filter dropdown, and transaction history table.
* **CSS3:** Responsive layout for desktop and mobile devices with color-coded indicators (Green for Income, Red for Expense, Blue for Net Savings).
* **JavaScript:** Client-side input validation, dynamic DOM table rendering, live summary calculation, category filtering, and browser `LocalStorage` persistence.
* **MS Excel:** Monthly dataset of 22 entries analyzed with `SUMIF`, `SUMIFS`, `MAXIFS`, `AVERAGE`, and `COUNTA` formulas along with Pie and Column charts.
* **MS Word:** Formal multi-section project report (`Project_Report.docx`) with embedded working screenshots.
* **MS PowerPoint:** 10-slide widescreen presentation (`Project_Presentation.pptx`) covering objectives, workflow, screenshots, and Excel insights.

---

## 4. How to Run the Web Application
1. Navigate to `04_Website/` and open `index.html` in any modern desktop or mobile browser (Chrome, Edge, Firefox, Safari).
2. Enter a **Description**, **Amount (₹)**, **Type** (`Income` or `Expense`), **Category**, and **Date**, then click **+ Add Transaction**.
3. Use the **Category Filter** dropdown to view specific expense categories, or click **Delete** / **Clear All** to manage records. All entries persist automatically in browser `LocalStorage`.
