# Khizar Fiaz Transports L.L.C — Business Tracker

A phone- and computer-friendly web app for a UAE side-curtain trucking company:

- **Dashboard** – total income, expenses and net profit (month, year or all time), available cash balance, monthly fixed expenses, upcoming payments in the next 30 days, number of trucks and fleet expansion readiness; plus a 6-month chart, spending by category and profit per truck.
- **Add entry** – money in and out tagged by truck and payment method; odometer and litres on diesel; receipt photo or PDF.
- **Records** – filter by month or cash only, delete, approve staff entries, export to Excel.
- **Trucks** – RTA, insurance, visa and service reminders (by date or km), fuel cost per km, fleet list.
- **Monthly costs** – monthly fixed costs (loans, salaries, rent) and yearly costs (insurance, RTA, licences, visas). Yearly costs are split into 12 and added to the monthly fixed total; both are recorded automatically on their payment dates.
- **Next truck** – uses average monthly profit, each truck's profit, fixed costs, available cash and an emergency reserve to work out how much more cash is needed and when buying another truck makes financial sense (with loan instalment, a lower-income safety test and a 24-month cash chart).

Team members (Contributor access) see only the Add entry screen; their entries wait in an approval inbox.

`index.html` is published as a claude.ai Artifact; data is stored in the artifact's database and syncs across devices.

## Version 2 (`v2/index.html`)

A redesigned app ("KFT Money") with: bank / cash / driver petty cash accounts and transfers, fixed monthly and yearly costs, truck loan tracker, monthly budgets with alerts, truck pages (repairs, fuel per km, cost per day), reports (12 months, same month last year, best/worst months, what-if calculator, monthly PDF report, Excel export), next-truck plan with savings goal, quick add, search, team approvals and an activity history.

## Combined app (`app/index.html`) — "KF Transports"

Merges the KF Trips 2026 trip book (trips, dispatchers & providers netting, received/paid, PDF/Excel copies for dispatchers and providers) with the v2 money app. Marking trips received or paid can record the money in Accounts automatically; truck profit uses trip income from the trip book minus truck costs; the dashboard shows trip turnover, receivables and payables, and warns about trips unpaid for over 60 days.
