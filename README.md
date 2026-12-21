# IT Service Desk Dashboard (Power BI)

An interactive Power BI dashboard built on the data from my [Helpdesk Ticket Analytics (SQL)](https://github.com/EyadImaya13556/helpdesk-ticket-analytics) project. It shows a service desk manager how many tickets come in, who handles them, which issues keep recurring and where SLAs are being missed.

![Dashboard](dashboard.png)

## What it shows

- **Total tickets:** 60 fictional tickets from September to October 2026
- **Tickets by technician:** workload across the four technicians
- **Tickets by category:** the most common types of issue
- **Tickets by week:** how ticket volume changes over time
- **SLA met % by category:** the share of resolved tickets that met their SLA target
- **Slicers** for priority and category that filter the whole page

## Key insights

- Password and account issues, and Email and Microsoft 365 issues, are the most common requests. Self-service password reset could remove a large share of tickets.
- Software tickets met their SLA only 50% of the time, the lowest of any category.
- The two L1 technicians handle most tickets and the L3 technician the fewest, which fits an escalation model.
- 4 tickets have no technician assigned.
- Ticket volume peaked in the last week of October.

## How I built it

1. Created the SQLite database from the SQL project's schema.sql and seed.sql in DB Browser for SQLite.
2. Exported each table to CSV, plus the results of my SLA compliance query (sla-compliance.csv).
3. Loaded the CSVs into Power BI Desktop and checked the relationships between tickets, technicians, categories, users and departments.
4. Added a DAX calculated column to group tickets by week:

        Week Starting = DATE(YEAR(tickets[opened_at]), MONTH(tickets[opened_at]), DAY(tickets[opened_at])) - WEEKDAY(tickets[opened_at], 2) + 1

5. Built the visuals and slicers, and renamed fields so every chart reads clearly.

## Files

- `helpdesk-dashboard.pbix`: the Power BI report (opens in the free Power BI Desktop)
- `helpdesk-dashboard.pdf`: PDF export of the dashboard
- `dashboard.png`: screenshot
- `*.csv`: the fictional sample data used in the dashboard

## What I learned

- Power BI adds up number columns by default, so I had to switch ticket counts from Sum to Count.
- Blank values matter: 4 tickets had no technician and showed as "(Blank)" until I filtered them out.
- With only two months of data, grouping by week shows the trend far better than grouping by month.
- Running only part of a SQL query changes the result, so I always check I've selected the whole statement.

Built with step-by-step guidance from an AI assistant. I can explain every step.
