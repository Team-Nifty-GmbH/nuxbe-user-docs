# Salary and Personnel Costs

The **Salary** tab of an employee holds the base salary, hourly rate, employer contribution rate and further salary components. Nuxbe calculates the monthly personnel costs as of today from these values. This is a cost overview for management and does not replace payroll.

## Open the Salary Tab

1. Navigate to **Human Resources > Employees** and open the employee.
2. Click the **Salary** tab.

   ![Salary tab with base salary, employer contribution rate, monthly personnel costs and three salary components](../screenshots/210-salary-tab.jpg)

> **Note:** The tab has its own permission, so being allowed to see employees does not show any salary. Base salary, hourly rate, employer contribution rate and salary components do not appear in the employee list, in search, in exports or in the API either.

## Enter the Salary

The **Salary** card has three fields:

- **Base Salary**: used for the salary types monthly and annual. For annual salaries Nuxbe uses one twelfth.
- **Hourly Rate**: used for the salary type hourly. Nuxbe calculates hourly rate times the weekly hours of the current work time model times 52, divided by 12.
- **Employer Contribution Rate**: the employer share of social security in percent of the gross salary.

You choose the salary type itself on the **General** tab. Click **Save** after a change.

## Monthly Personnel Costs

The **Monthly Personnel Costs** card shows three values:

- **Gross Salary**: base salary or hourly pay per month plus the monthly share of every salary component valid today.
- **Employer Contributions**: gross salary times the employer contribution rate.
- **Total**: the sum of both.

Wage tax is not added on top, because it is already part of the gross salary. The employer rate applies to the whole gross including all components. Components exempt from social security are not modelled separately.

## Add Salary Components

Salary components are regular payments on top of the base salary, for example a travel allowance or a Christmas bonus.

1. Click **New** below the cards.
2. Fill in the **Salary Component** dialog:
   - **Name**: what the component is
   - **Amount**: amount per payment. Negative amounts are allowed, for example for a salary conversion.
   - **Payment Interval**: Weekly, Biweekly, Monthly, Quarterly or Annual
   - **Valid From** and **Valid Until**: optional period. Without dates the component applies indefinitely.
3. Click **Save**.

Nuxbe converts every component to a monthly amount (amount times payments per year, divided by 12). An annual Christmas bonus of €1,200.00 therefore counts as €100.00 per month. Use **Edit** and **Delete** in the table to change or remove a component.

## Widgets on the HR Dashboard

Three widgets for the [Dashboard](2-dashboard.md) under **Human Resources > Dashboard** show personnel costs:

- a box with the total monthly personnel costs and, below it, gross salary and employer contributions per month
- a bar chart with the costs per department; employees without a department appear under **No Department**
- **Personnel Costs Per Employee**: a table with name, department, gross salary, employer contributions and total

![HR dashboard with the personnel cost widgets and the personnel files widget](../screenshots/220-hr-dashboard-personnel-costs.jpg)

Only employed staff are counted: active, with a work time model, and with an employment date and termination date that include today. This is the same set as the headcount widgets.

The widgets are not on the dashboard by default. Click the pencil icon in the top right to edit the dashboard and add them. Each widget has its own permission.

## Related Topics

- [Employee Details](7-employee-detail.md): all tabs of an employee
- [Dashboard](2-dashboard.md): the HR dashboard
- [Work Time Models](../14-settings/35-work-time-models.md): weekly hours for hourly pay
