# SpendWise — Personal Finance Tracker

SpendWise is a responsive React expense and income tracker for recording transactions, setting a monthly budget and understanding spending patterns.

## Features
- Overview dashboard: balance, income, expenses and monthly budget.
- Add, edit and delete income or expense transactions.
- Categorise transactions and add dates and notes.
- Month selector to view activity for a chosen month.
- Monthly budget with progress and overspending warning.
- Expense trend chart and category breakdown.
- Search and filter transactions.
- Export the selected month's filtered transactions to CSV.
- Automatic persistence in browser localStorage.
- Responsive desktop and mobile UI.

## Tech stack
React, JavaScript, HTML5, CSS3, Vite, Recharts and Lucide React.

## Run locally
1. Install Node.js LTS.
2. Extract the ZIP and open the `spendwise` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local URL shown by Vite, usually http://localhost:5173.

## Production build
Run `npm run build`. Vite outputs the production website to `dist/`. Run `npm run preview` to preview the build locally.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Select the Vite framework preset.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy. No environment variables are required.

## Data and limitations
This version stores data locally in the browser. It has no login, bank integration, cloud backup or cross-device synchronisation. Browser site-data clearing may erase stored transactions. Example transactions are included for demonstration; edit or delete them and add your own records. This is a personal budgeting aid, not a bank account or financial advice service.

## Future improvements
Authentication, cloud database sync, recurring transactions, category-specific budgets, receipt uploads, reminders and downloadable monthly PDF statements.
