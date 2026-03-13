# 🧪 Life-Science-CRM – AI-Powered Quality Management System (QMS)

🚀 **QA Assignment Submission – Life Science QMS Platform**

---

# 📌 Project Overview

**Life-Science-CRM** is an **AI-powered Quality Management System (QMS)** designed for pharmaceutical and life sciences organizations to manage quality processes across the manufacturing and supply chain.

The system helps companies **track, investigate, and resolve quality issues** related to:

* API (Active Pharmaceutical Ingredients)
* Raw Material Manufacturing
* Production Deviations
* Product Safety
* Regulatory Compliance

This platform enables **Quality Assurance (QA) teams and Production teams** to collaborate effectively in managing quality events and ensuring regulatory compliance.

---

# 🏭 Industry Context

In pharmaceutical manufacturing, maintaining product quality is critical because defects can directly impact **patient safety**.

A **Quality Management System (QMS)** ensures that:

* Manufacturing processes follow regulatory standards
* Deviations are properly investigated
* Corrective actions are implemented
* Product quality is maintained across the supply chain

This system is designed to support **Life Science manufacturers and suppliers** in maintaining **GMP (Good Manufacturing Practice) compliance**.

---

# ⚙️ Core QMS Modules

## 1️⃣ In-Process Quality

Ensures quality is maintained **during the manufacturing process**.

### Example

During **API crystallization**, temperature and pressure must remain within defined limits.

### Responsibilities

**Quality Executive**

* Monitor process quality data
* Record deviations

**Production Manager**

* Maintain process parameters
* Escalate abnormalities

---

## 2️⃣ Deviation Management

Used to record **unexpected deviations from approved processes**.

### Example

If **temperature exceeds the allowed limit during API drying**, a deviation event must be created.

### Workflow

1. Event Creation
2. Triage
3. Investigation
4. Corrective Actions
5. Closure

---

## 3️⃣ CAPA (Corrective and Preventive Actions)

CAPA ensures that issues are not only fixed but **prevented in the future**.

### Corrective Action

Fixes the current issue.

Example:
Repair faulty equipment.

### Preventive Action

Prevents recurrence.

Example:
Introduce automated temperature monitoring.

---

## 4️⃣ In-Product Quality

Ensures that the **final product meets quality standards**.

Includes:

* Batch testing
* Quality inspection
* Compliance verification

---

## 5️⃣ Product Complaints

Tracks complaints reported by customers or distributors.

### Examples

* Packaging defects
* API contamination
* Labeling errors

Complaints trigger investigation workflows to determine root cause.

---

## 6️⃣ Recall Management

If a product poses safety risks, the system supports **product recall processes**.

Capabilities include:

* Identifying affected batches
* Notifying stakeholders
* Coordinating recall activities

---

## 7️⃣ Adverse Event Reporting

Records **unexpected safety incidents related to pharmaceutical products**.

Example:
A patient experiences an unexpected reaction to a drug.

These events must be reported and investigated as part of **pharmacovigilance requirements**.

---

# 🔄 Quality Event Workflow

The platform follows a **structured quality workflow**:

1️⃣ Event Creation
2️⃣ Triage
3️⃣ Investigation
4️⃣ Actions (CAPA)
5️⃣ Closure

This workflow ensures **full traceability and regulatory compliance**.

---

# 👥 User Roles

## Quality Executive / QA Officer

Responsible for:

* Recording deviations
* Conducting investigations
* Managing CAPA
* Ensuring compliance with GMP standards

---

## Production Manager

Responsible for:

* Monitoring manufacturing processes
* Reporting production issues
* Implementing corrective actions

---

# 📂 Project Documentation

Detailed documents explaining the **QMS modules and QA strategy** used in this project.

📄 QMS Modules Explanation
[View Document](https://docs.google.com/document/d/1hah74MXhaQvZktCn3vzqE_A4K3pUixvRpdj8wAfpZ-Y/edit?usp=sharing)

📄 Testing Strategy
[View Document](https://docs.google.com/document/d/1aTdz6n5D3LWjspMZeSvb2ZWennIAtlbUbhu81eAJkD4/edit?usp=sharing)

📄 Test Plan
[View Document](https://docs.google.com/document/d/1VaUXaz46ffQKk_lpIFIPANNuD80BO2rBC5a8ug7OqTg/edit?usp=sharing)

---

# 🧪 QA Testing Approach

This repository includes **manual testing performed on the Deviation Management module**.

### Test Target

**New Deviation Event Page**

The following functionalities were tested:

* Form fields
* Field validations
* Dropdown selections
* Date selection
* Save Draft functionality
* UI validations
* Workflow navigation

---

# 📋 Manual Test Case Documentation

Manual test cases were created to validate the functionality of the **Deviation Event module**.

📊 **Test Case File**
[View Test Cases](https://docs.google.com/spreadsheets/d/1eBsl9-3CXHm45REqW1V6c5IHAnegbWpPINtnoMHmJ1k/edit?usp=sharing)

### Test Coverage

* Functional Testing
* Negative Testing
* Boundary Testing
* UI Testing
* Field Validation Testing

### Example Fields Tested

* Short Description
* Date of Discovery
* Detected By
* Source of Event
* Department Owner
* Event Category
* Preliminary Criticality

---

# 🐞 Bug Reports

Sample bug reports created during testing.

📄 **Bug Report File**
[View Bug Reports](https://docs.google.com/spreadsheets/d/1XKeG9q895Smg83qJdzxxSpicaP-ciu9aFVuNDwml-sE/edit?usp=sharing)

Each report contains:

* Bug ID
* Steps to Reproduce
* Expected Result
* Actual Result
* Severity and Priority
* Screenshots

---

# 🤖 Automation Testing (Optional)

Some scenarios suitable for **automation testing using Selenium** include:

* Login validation
* Form submission
* Dropdown selection
* Validation messages

📂 Automation Folder
[View Automation Scripts](Automation/)

Automation helps improve **test coverage and regression testing efficiency**.

---

# 📷 Application Screenshots

### Dashboard

![Dashboard](Screenshots/dashboard.png)

### Deviation Event Page

![Deviation Page](Screenshots/deviation_page.png)

### Quality Workflow

![Workflow](Screenshots/workflow.png)

---

# 🧰 Tools & Technologies

* Manual Testing
* Selenium Automation (Optional)
* AI-Assisted Test Case Generation
* Web Application Testing

---

# 📁 Project Structure

```
Life-Science-CRM-QA
│
├── README.md
│
├── Documentation
│   ├── QMS_Modules_Explanation.md
│   ├── Testing_Strategy.md
│   └── Test_Plan.md
│
├── TestCases
│   └── Deviation_Module_TestCases.xlsx
│
├── BugReports
│   └── Sample_Bug_Report.md
│
├── Automation
│   ├── Selenium_Project
│
├── Screenshots
│   ├── dashboard.png
│   ├── deviation_page.png
│   └── workflow.png
│
└── TestData
    └── sample_test_data.xlsx
```

---

# 🎯 Project Objectives

This project demonstrates:

* Understanding of **Life Sciences Quality Management Systems**
* Knowledge of **Deviation Management workflows**
* Practical **manual testing approach**
* Application of **QA best practices**

---

# 👨‍💻 Author

**Paras Kumar Zambarlal Sanghvi**

QA Engineer – Manual & Automation Testing

Skills:

* Manual Testing
* Automation Testing
* HTML
* CSS
* JavaScript
* Software Quality Assurance

---

# 📄 License

This project is created for **educational and assessment purposes** as part of a QA assignment.
