# QA Engineering Take-home Assignment  
**Zoho CRM vs HubSpot CRM – Workflow Analysis & Testing Approach**

---

## Overview
This assignment focuses on exploring and comparing two enterprise CRM platforms — **Zoho CRM** and **HubSpot CRM**.  

The goal is to:
- Understand core CRM workflows
- Identify data integrity and logical issues
- Evaluate product behavior from a QA perspective
- Design a structured testing strategy under real-world constraints

---

## Objectives
- Perform workflow analysis across key CRM modules
- Identify logical bugs and data inconsistencies
- Demonstrate product thinking and risk-based testing
- Create test plans and prioritisation strategies

---

## Scope of Work

### 🔹 Part 1: CRM Workflow Analysis
- Lead-to-Deal Lifecycle
- Contact & Account Management
- Email & Activity Logging
- Automation & Workflow Rules
- Reporting & Dashboard Validation
- Logical Bug Identification
- Workflow Improvement Suggestions

### 🔹 Part 2: Deep Product Understanding
- CRM Data Model Explanation
- Feature Impact Analysis (Approval before Closed Won)
- Cross-feature Dependency Reasoning
- CRM Comparison from QA Perspective

### 🔹 Part 3: Test Planning & Organisation
- Test Plan for Approval Workflow
- Test Suite Structure for Deal Module
- Prioritisation under Time Constraint
- Defect Reporting

---

## Approach

### 1. Exploratory Testing
- Hands-on exploration of both CRMs
- Focus on real user workflows instead of isolated features

### 2. Risk-Based Testing
- Prioritised high-impact areas such as:
  - Deal lifecycle
  - Data relationships (Contact–Account)
  - Automation workflows

### 3. Comparative Analysis
- Side-by-side evaluation of Zoho CRM and HubSpot CRM
- Identification of behavioral and data-handling differences

### 4. Data Integrity Focus
- Checked for:
  - Data loss during conversions
  - Duplicate handling
  - Reporting inconsistencies

---

## Key Testing Areas
- Functional workflows (Lead → Deal)
- Data consistency across modules
- Automation triggers and failure handling
- Reporting accuracy vs raw data
- Edge cases and negative scenarios

---

## Known Risks & Limitations
- No security testing performed
- Some edge cases may remain untested
- Dependency on CRM configurations and default settings
- HubSpot free plan limited automation and reporting testing

---

## Bug Reporting
All identified issues include:
- Steps to reproduce
- Expected vs actual behavior
- Severity & priority
- Business impact

---

## Tools & Platforms Used
- Zoho CRM (Free Trial Account)
- HubSpot CRM (Free Version with 14-day Professional trial)
- Manual Testing
- Exploratory Testing Techniques

---

## Key Learnings
- CRM systems have complex data relationships that can lead to silent data issues
- Automation workflows can fail without clear visibility
- Reporting layers may not always reflect real-time or accurate data
- Risk-based prioritisation is critical under time constraints

---

## Author
**Manjusha Vairagade**  
Software Test Engineer | Selenium | Java | TestNG | BDD Cucumber | API Testing  

---

**Files included:**
- `Manjusha_Vairagade_QA_Assignment.pdf` – Complete assignment document