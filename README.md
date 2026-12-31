# Accounts Payable &amp; Accounts Receivable Operations Management

## 1. Project Overview

This project demonstrates an integrated Accounts Payable (AP) and Accounts Receivable (AR) operations management workflow developed using Microsoft Excel and Power Query.

It covers invoice processing, payment and receipt tracking, reconciliation, exception management, operational analysis and management reporting.

The project uses synthetic financial data to demonstrate practical finance operations processes, transaction controls and reporting techniques.

## 2. Project Objectives

- Manage supplier and customer invoice records.
- Track outgoing supplier payments and incoming customer receipts.
- Reconcile invoices against their related payment and receipt transactions.
- Identify duplicate references, unmatched transactions and data-quality issues.
- Monitor outstanding balances and payment or receipt allocation.
- Record and investigate operational exceptions.
- Present key operational information through a management dashboard.

## 3. Tools and Technologies

- Microsoft Excel
- Power Query
- Excel formulas
- Data validation
- Financial reconciliation and exception analysis
- Management reporting and dashboard development

## 4. Workbook Structure

The workbook contains 15 worksheets organised into operational data, reconciliation, analysis, reporting and Power Query staging areas.

### Operational Source Worksheets

| Worksheet | Purpose |
|---|---|
| `AP Invoice Register` | Supplier invoice records and invoice details |
| `AP Payment Log` | Supplier payment transactions and allocations |
| `AR Invoice Register` | Customer invoice records and invoice details |
| `AR Receipt Log` | Customer receipt transactions and allocations |

### Reconciliation Worksheets

| Worksheet | Purpose |
|---|---|
| `03_AP_Reconciliation` | Matches AP invoices against payment transactions and supports outstanding balance analysis |
| `06_AR_Reconciliation` | Matches AR invoices against customer receipts and supports outstanding balance analysis |

### Analysis and Exception Management

| Worksheet | Purpose |
|---|---|
| `AP Analysis` | Accounts Payable operational analysis |
| `AR Analysis` | Accounts Receivable operational analysis |
| `Exception Log` | Records identified exceptions for investigation and tracking |

### Management Reporting

| Worksheet | Purpose |
|---|---|
| `Management Dashboard` | Consolidated overview of AP and AR operational performance and key indicators |
| `Project Guide` | Explains the workbook structure and how its components are used |

### Power Query Staging Worksheets

| Worksheet | Purpose |
|---|---|
| `PQ_Stage_01_AP_Inv` | AP invoice data staging |
| `PQ_Stage_02_AP_Pay` | AP payment data staging |
| `PQ_Stage_04_AR_Inv` | AR invoice data staging |
| `PQ_Stage_05_AR_Rec` | AR receipt data staging |

These staging worksheets support the data preparation and transformation workflow.

## 5. Key Operational Processes

### Accounts Payable

- Supplier invoice registration
- Invoice approval and status monitoring
- Payment tracking and allocation
- Invoice-to-payment reconciliation
- Duplicate supplier invoice-reference checks
- Outstanding payable monitoring

### Accounts Receivable

- Customer invoice registration
- Invoice status monitoring
- Customer receipt tracking and allocation
- Invoice-to-receipt reconciliation
- Duplicate customer invoice-reference checks
- Outstanding receivable monitoring

## 6. Exception Management and Controls

The project incorporates operational checks designed to identify transactions requiring further investigation.

Examples include:

- Duplicate invoice references
- Unmatched payment and receipt transactions
- Missing invoice references
- Negative or invalid invoice amounts
- Payment and receipt allocation differences
- Partial and split settlements
- Outstanding invoice balances
- Invoice approval and status exceptions

Identified exceptions are recorded in the Exception Log to support investigation and follow-up.

## 7. Management Dashboard and Analysis

The management dashboard brings together key information from the AP and AR workflows.

The analysis worksheets support the review of invoice populations, transaction allocations, outstanding balances and exceptions.

The project demonstrates how operational data can be organised into useful management information for monitoring and decision-making.

## 8. Screenshots

The following screenshots illustrate key components of the workbook.

### Management Dashboard

![Management Dashboard showing consolidated AP and AR operational performance and key indicators](AP_AR_GitHub_Screenshots/01_Management_Dashboard.png)

### Project Guide

![Project Guide explaining the workbook structure and how its components are used](AP_AR_GitHub_Screenshots/02_Project_Guide.png)

### Exception Log

![Exception Log recording identified exceptions for investigation and tracking](AP_AR_GitHub_Screenshots/03_Exception_Log.png)

### AP Analysis

![Accounts Payable operational analysis worksheet](AP_AR_GitHub_Screenshots/04_AP_Analysis.png)

### AR Analysis

![Accounts Receivable operational analysis worksheet](AP_AR_GitHub_Screenshots/05_AR_Analysis.png)

## 9. Dataset and Data Integrity

The project uses synthetic supplier, customer, invoice, payment and receipt records.

The data includes deliberately introduced exception scenarios to demonstrate reconciliation and control-monitoring procedures.

All transaction information is fictional and intended for portfolio demonstration purposes.

## 10. Skills Demonstrated

- Accounts Payable Operations
- Accounts Receivable Operations
- Invoice Processing
- Payment and Receipt Reconciliation
- Transaction Monitoring
- Exception Investigation
- Financial Data Validation
- Operational Controls
- Microsoft Excel
- Power Query
- Management Information Reporting
- Dashboard Development

## 11. Project Disclaimer

This is an independent portfolio project developed for learning and professional demonstration.

All organisations, supplier names, customer names, identifiers and financial transactions are synthetic. The project is not affiliated with or representative of any actual financial institution or commercial organisation.
