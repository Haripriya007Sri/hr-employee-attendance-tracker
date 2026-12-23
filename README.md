# Project 1: HR Employee Attendance Tracker

## Project Overview
A complete, formula-driven **HR Employee Management and Attendance Tracker** built in Microsoft Excel. It centralizes employee master records, daily attendance logging, leave management, and an executive HR dashboard into a single structured workbook backed by clean CSV datasets.

## Objective
To provide HR teams and small-to-mid-sized organizations with an automated, error-resistant Excel system for tracking workforce headcount, daily attendance, working hours, and leave requests without manual recalculation.

## Problem Statement
Manual attendance spreadsheets often suffer from inconsistent status labels, broken lookup formulas, and tedious end-of-day headcount reporting. This project solves those issues using structured data validation dropdowns, `INDEX/MATCH` auto-population, conditional formatting, AutoFilters, and a real-time KPI dashboard.

## Technologies Used
- **Microsoft Excel** (`.xlsx` OpenXML workbook)
- **Excel Formulas**: `INDEX`, `MATCH`, `IFERROR`, `COUNTIF`, `COUNTIFS`, `SUMIF`, `SUM`, `COUNTA`, `MAX`, `ROUND`, `IF`, `OR`
- **Excel Features**: Data Validation (Dropdown Lists), Conditional Formatting, AutoFilters, Freeze Panes, Native Charts (Column & Pie)
- **CSV Datasets**: Supporting raw datasets (`employees.csv`, `attendance.csv`, `leaves.csv`)

## Folder Structure
```text
01_HR_Employee_Attendance_Tracker/
├── HR_Employee_Attendance_Tracker.xlsx   # Complete Excel workbook (Dashboard, Employee Master, Attendance, Leave, Lists)
├── employees.csv                         # 25 sample employee records
├── attendance.csv                        # 240 sample daily attendance records (10 working days)
├── leaves.csv                            # 15 sample leave requests
├── User_Guide.md                         # Beginner-friendly step-by-step usage guide
└── README.md                             # Project documentation
```

## Features and Functionalities
1. **Employee Master (`Employee_Master`)**:
   - Tracks Employee ID, Employee Name, Department, Designation, Joining Date, Email, Contact Number, and Employment Status.
   - Dropdown validation for Department and Employment Status (`Active`, `On Notice`, `Inactive`).
   - Color-coded conditional formatting for Employment Status.
2. **Attendance Management (`Attendance_Log`)**:
   - Tracks Employee ID, Employee Name (auto-filled), Department (auto-filled), Attendance Date, Check-in Time, Check-out Time, Attendance Status, and Working Hours (auto-calculated).
   - Dropdown validation for Employee ID and Attendance Status (`Present`, `Late`, `Half Day`, `On Leave`, `Absent`).
   - Color-coded conditional formatting for all 5 attendance statuses.
3. **Leave Management (`Leave_Management`)**:
   - Tracks Employee ID, Employee Name (auto-filled), Leave Type, Start Date, End Date, Number of Leave Days (auto-calculated), and Leave Approval Status.
   - Dropdown validation for Employee ID, Leave Type, and Leave Approval Status (`Approved`, `Pending`, `Rejected`).
4. **HR Dashboard (`Dashboard`)**:
   - **KPI Cards**: Total Employees, Present (on reporting date), Absent, On Leave, and Attendance Percentage.
   - **Department-wise Summary**: Headcount and reporting-date attendance breakdown across Engineering, HR, Sales, Finance, and Operations.
   - **Overall Attendance Breakdown & Leave Type Summary**: Full-period counts, share percentages, and total leave days.
   - **Charts**: Native Column Chart (Department-wise Employee Count) and Pie Chart (Overall Attendance Status Distribution).

## Dataset Information
- `employees.csv`: 25 employees (`EMP001`–`EMP025`) across 5 departments (23 Active, 1 On Notice, 1 Inactive).
- `attendance.csv`: 240 attendance rows covering 10 working days (`2026-12-07` to `2026-12-18`) for the 24 non-inactive employees.
- `leaves.csv`: 15 leave requests across Annual, Sick, Casual, and Unpaid Leave with Approved, Pending, and Rejected statuses.

## Installation Instructions
1. Ensure **Microsoft Excel** (2016 or later, or Microsoft 365) is installed.
2. Clone or download this folder (`01_HR_Employee_Attendance_Tracker`).

## Execution Instructions
1. Open `HR_Employee_Attendance_Tracker.xlsx` in Microsoft Excel.
2. Click **Enable Editing** if prompted.
3. Review the `Dashboard` tab, then explore `Employee_Master`, `Attendance_Log`, and `Leave_Management`.
4. Follow `User_Guide.md` to add new employees, log attendance, or record leave requests.

## Testing Results
- **ZIP & XML Schema Validation**: Verified the `.xlsx` archive structure and parsed all 15 internal XML files (`workbook.xml`, `styles.xml`, 5 worksheets, `drawing1.xml`, `chart1.xml`, `chart2.xml`, and relationship files) with zero XML errors.
- **Dataset & Formula Verification**: Verified 25 employees, 240 attendance rows, and 15 leave rows against `Dashboard` formula logic (`INDEX/MATCH`, `COUNTIF`, `COUNTIFS`, `SUMIF`, `MAX`, `ROUND`).
- **Note**: Excel GUI rendering was not executed inside the sandboxed environment; open in Microsoft Excel to visually inspect charts and trigger initial `fullCalcOnLoad` calculation.

## Screenshots
See `Screenshots/README.md` for the list of recommended portfolio screenshots to capture after opening the workbook in Excel.

## Project Outcome
Delivered a ready-to-use, portfolio-grade HR Attendance & Leave Tracking workbook with realistic multi-day data, automated lookups, data validation, conditional formatting, and executive KPI reporting.

## Known Limitations
- Summary tables on `Dashboard` are formula-driven rather than pre-built binary PivotCaches; users can insert an ad-hoc PivotTable from `Attendance_Log` in two clicks (documented in `Documentation/User_Guide.md`).
- Single-day KPI cards default to the latest date in `Attendance_Log` (`MAX(Attendance_Log!D2:D500)`); users can type any specific date into `Dashboard!C4` to inspect historical dates.
