# Step-by-Step User Guide — HR Employee Attendance Tracker

Welcome! This guide walks you through using the **HR Employee Attendance Tracker** workbook (`Excel_Workbook/HR_Employee_Attendance_Tracker.xlsx`) from start to finish.

---

## 1. Opening the Workbook

1. Navigate to `Excel_Workbook/HR_Employee_Attendance_Tracker.xlsx` and double-click to open it in **Microsoft Excel**.
2. If Excel shows a yellow **Protected View** bar at the top, click **Enable Editing** so that formulas, dropdowns, and charts update dynamically.

---

## 2. Understanding the Five Worksheets

The workbook is organized into five tabs at the bottom:

1. **`Dashboard`** — Executive HR summary with KPI cards, department-wise headcount & attendance, overall status breakdown, leave summary, and visual charts.
2. **`Employee_Master`** — Master directory of all employees (ID, Name, Department, Designation, Joining Date, Email, Contact Number, Employment Status).
3. **`Attendance_Log`** — Daily check-in/check-out log. Entering an Employee ID automatically fills the Employee Name and Department, and entering Check-in/Check-out times automatically calculates Working Hours.
4. **`Leave_Management`** — Leave request tracker. Entering an Employee ID automatically fills the Employee Name, and entering Start/End dates automatically calculates Number of Leave Days.
5. **`Lists`** — Reference table powering all dropdown menus (Departments, Employment Status, Attendance Status, Leave Types, Approval Status).

---

## 3. Common Tasks

### A. Adding a New Employee
1. Open the **`Employee_Master`** tab and click the first blank row (starting at row 27).
2. Enter a unique **Employee ID** (e.g., `EMP026`) and **Employee Name**.
3. Click the **Department** cell and select a department from the dropdown arrow.
4. Fill in **Designation**, **Joining Date** (`YYYY-MM-DD`), **Email**, and **Contact Number**.
5. Select **Employment Status** (`Active`, `On Notice`, or `Inactive`) from the dropdown.
   - The cell automatically highlights green (`Active`), amber (`On Notice`), or red (`Inactive`).

### B. Logging Daily Attendance
1. Open the **`Attendance_Log`** tab and scroll to the first blank row (row 242).
2. Select the **Employee ID** from the dropdown.
   - **Employee Name** and **Department** populate automatically via `INDEX/MATCH`.
3. Enter the **Attendance Date** (e.g., `2026-12-21`).
4. Enter **Check-in Time** (e.g., `09:10`) and **Check-out Time** (e.g., `18:20`) in `HH:MM` format.
   - **Working Hours** calculates automatically (`9.17`). Leave times blank for `Absent` or `On Leave` (`Working Hours` shows `0.00`).
5. Select the **Attendance Status** from the dropdown (`Present`, `Late`, `Half Day`, `On Leave`, `Absent`).

### C. Recording a Leave Request
1. Open the **`Leave_Management`** tab and scroll to the first blank row (row 17).
2. Select the **Employee ID** from the dropdown (**Employee Name** auto-fills).
3. Choose the **Leave Type** from the dropdown.
4. Enter **Start Date** and **End Date** (`YYYY-MM-DD`).
   - **Number of Leave Days** calculates automatically (`End Date - Start Date + 1`).
5. Choose **Leave Approval Status** (`Approved`, `Pending`, or `Rejected`).

### D. Filtering & Viewing Specific Records
- Click any dropdown arrow in the header row (`Row 1`) of `Employee_Master`, `Attendance_Log`, or `Leave_Management` to filter by Department, Date, Status, or Employee.

### E. Inserting a Pivot Table (Optional Extension)
1. Click any cell inside `Attendance_Log` (`A1:H241`).
2. Go to **Insert > PivotTable > New Worksheet**.
3. Drag **Department** to Rows, **Attendance Status** to Columns, and **Employee ID** to Values (Count) for ad-hoc cross-tabulation.
