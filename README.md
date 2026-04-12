# Outreachy Task 1 - HTML & JavaScript Debugging

## 📌 Project Overview

This project is part of the Outreachy application process (T418284: Outreachy 32 - Addressing the lusophone technological wishlist proposals).

The objective of this task was to debug and correct a broken HTML file containing embedded JavaScript that processes a dataset and displays formatted results on a webpage.

---

##  What the script does

* Loads a static dataset of articles (with page ID, creation date, and title)
* Processes each record using JavaScript
* Formats and displays readable output on a webpage
* Renders results dynamically into the DOM

---

##  Issues Identified & Fixes

### ❌ Initial Issues

* JavaScript logic caused incorrect date display due to timezone parsing issues
* Using `new Date(article.creation_date)` caused off-by-one errors in some environments (UTC-3)
* DOM rendering was incomplete in earlier version

---

### ✔ Improvements Made

#### 1. Fixed timezone/date parsing issue

To resolve the UTC-3 date shift problem:

* Instead of directly parsing the string date, the date was manually split:

```js
const [year, month, day] = article.creation_date.split("-");
const date = new Date(year, month - 1, day);
```

This ensures consistent date rendering across timezones.

---

#### 2. Improved DOM rendering

* Used `createElement("p")` for safe DOM updates
* Used `textContent` to prevent HTML injection issues
* Appended results dynamically to the results container

---

#### 3. Corrected script handling

* Ensured proper separation between dataset and execution logic
* Fixed `textContent` usage when displaying source code

---

##  Project Structure

```
Task 1 - Intern.html
```

---

##  How to Run

1. Open the file in any modern browser:

```
Task 1 - Intern.html
```

2. The page will automatically display:

* Original code
* Processed results

---

##  Expected Output Format

```
Article "Title" (Page ID XXXX) was created at Month Day, Year.
```

Example:

```
Article "Sônia Guajajara" (Page ID 4908665) was created at November 13, 2015.
```

---

##  Key Learnings

* Handling JavaScript date parsing across timezones
* Avoiding off-by-one errors in UTC-based systems
* DOM manipulation using vanilla JavaScript
* Debugging embedded scripts inside HTML files

---

##  Author

Azeezat Oladunni
Outreachy Applicant

---

## 📎 Notes

This task demonstrates front-end debugging skills, especially handling timezone inconsistencies in JavaScript date parsing and ensuring consistent output across different environments.
