# MoneyMate
This is my first repository and my first Project.
MoneyMate -- Personal Finance Tracker
▶ Watch the MoneyMate Video Demo
https://youtu.be/kT02_dJ0i7g?si=Sa3a1UfjtNYo-OjJ

1. Project Overview
MoneyMate is a simple, graphical personal finance tracker designed to
help a user record income and expenses and understand their overall
money activity. The project is based on the original C Financial
Management System, which used a text-based menu and stored transaction
records in a binary file. For this version, I changed the presentation
into a browser-based graphical interface so that the main features can
be used through buttons, forms, cards, filters, and reports instead of
typing menu numbers in a terminal.
The main purpose of MoneyMate is to make everyday transaction recording
straightforward. A user can add an income or expense, review previously
entered transactions, see a summary of their finances, and view a report
for a selected month. The interface is designed to be understandable
even for someone who is not familiar with programming or command-line
applications.

3. Design Decisions and Why I Made Them
A. A browser-based graphical interface
I chose HTML, CSS, and JavaScript to build the graphical version. These
technologies allow the project to run in a normal web browser without
requiring the user to install a separate desktop application or
configure a complex development environment. The user can open the HTML
file in a browser and interact with the application.
This choice also makes the project easy to demonstrate. The interface is
visible immediately, and users can understand the available actions from
the screen. The original C program is useful for demonstrating
structures, functions, arrays, and file handling, while the browser
version focuses on usability and visual interaction.

B. A dashboard as the starting screen
The dashboard is the first screen because it gives the user a quick
overview of their records. It displays total balance, total income,
total expenses, and the number of recorded transactions. I selected
these values because they are the most useful high-level figures in a
basic personal finance tracker.
The balance is calculated as total income minus total expenses. This is
calculated from the saved transaction list rather than being typed in
separately. That reduces the chance of the displayed balance becoming
inconsistent with the transaction history.

C. Separate screens for separate tasks
I divided the application into four main sections: Dashboard, Add
Transaction, Transaction History, and Monthly Report. Each section has a
clear purpose. The dashboard summarizes information, the add form
records a new transaction, the history section lets users review
records, and the report section focuses on one month.
Separating these tasks keeps the interface organized. Instead of placing
every control on one crowded page, the navigation lets the user move
directly to the feature they need. The same layout also helps a
first-time user understand how the application is organized.

D. A form for entering transactions
I used a form with fields for transaction type, amount, date, category,
and description. The type is selected as either Income or Expense. The
amount is entered as a number, the date uses a date input, the category
is selected from a list, and the description explains what the
transaction was for.
A form is more suitable than terminal prompts for a graphical
application because users can see all the required fields before saving.
The category list also encourages consistent labels. For example, users
can select Food, Transport, Education, Shopping, Salary, or Other
instead of entering slightly different spellings for the same category.

E. Validation before saving
The application checks that the amount is a valid number greater than
zero, that a date has been entered and is a valid calendar date, and
that the description is not empty. These checks help prevent incomplete
or invalid records from being added.
The original C program has an `isValidDate()` function that checks the
`YYYY-MM-DD` format and calendar-day range. In the browser version, the
date input and JavaScript validation are used for the same general
purpose: to avoid saving an invalid date. Validation is important
because incorrect records would also affect dashboard totals and monthly
reports.

F. Browser local storage for persistence
The original C program reads and writes records in a binary file named
`transactions.dat`. The browser version uses `localStorage` to save the
transaction list in the browser. This means that refreshing the page or
closing and reopening the browser normally does not remove the saved
entries, as long as the same browser storage is retained.
I chose local storage because it is simple and suitable for a small,
single-user demonstration. It does not need a server or database setup.
However, it is not the same as cloud storage: the data is stored in that
browser on that device. It is not automatically shared with another
computer or another user. Users should export a CSV copy if they want a
separate backup.

G. Transaction history with search and filters
The history screen displays records in a table with date, description,
category, type, and amount. I chose a table because these fields are
easier to compare when they are aligned in columns. Search allows a user
to find a record by description, category, or date. Type and category
filters help narrow down the list.
The history is sorted so that recently added records appear first. I
also included a delete action so that a user can remove a record that
was entered by mistake. A confirmation message appears before deletion
to reduce accidental removal.

H. Monthly reports
The monthly report screen allows the user to select a month and see
income, expenses, and net balance for that month. The application
compares the year-and-month part of each transaction date with the
selected month. It also groups expenses by category and displays simple
horizontal bars.
I included this feature because a total for all time does not explain
when money was received or spent. A monthly view gives the user a more
focused way to review activity. The category bars also make it easier to
notice which categories account for a larger share of the month's
expenses.

I. Responsive layout and visual hierarchy
The layout uses a dark navigation sidebar, a light main background,
white content panels, and a limited accent colour. I chose this visual
hierarchy to distinguish navigation from the information area while
keeping the transaction details readable. Green is used for income and
red for expenses so that the two transaction types are easy to
distinguish at a glance.
The CSS includes responsive layout rules. On narrower screens, the
sidebar navigation can move into a horizontal layout and multi-column
sections become simpler single-column sections. This makes the
application more usable on smaller screens, although the main
development and testing experience may be on a desktop browser.

J. CSV export
I included an Export CSV option in the transaction history. CSV files
can be opened by common spreadsheet applications. This gives the user a
way to keep a separate copy of the records or perform additional
analysis outside the application.

5. Main Features
View total balance, income, expenses, and transaction count.
Add an income or expense with date, amount, category, and
description.
Validate transaction information before saving.
Save records in browser local storage.
View all transactions in a searchable and filterable table.
Delete a transaction after confirmation.
Generate a monthly income and expense summary.
View expenses grouped by category.
Export transaction records as a CSV file.
Use a responsive layout on desktop and smaller screens.

7. Technologies Used
HTML provides the structure of the application, including the
navigation, forms, dashboard cards, report area, and transaction table.
CSS controls the appearance, spacing, colours, cards, navigation,
table layout, and responsive behaviour.
JavaScript manages the application logic. It loads and saves records
in local storage, validates form values, calculates totals, filters
transactions, creates the monthly report, deletes entries, and exports
CSV data.
The project is delivered as a standalone HTML file, so these parts are
included together. No external JavaScript library or server is required
for the basic local version.

9. How to Run the Project
Download or copy the project HTML file into the project folder.
Open the file named `moneymate\_finance\_tracker.html` in a modern web
browser such as Chrome or Edge.
The Dashboard appears first.
Select Add transaction to enter an income or expense.
Fill in the amount, date, category, and description, then select
Save transaction.
Return to the Dashboard to see the updated totals.
Open Transaction history to search, filter, delete, or export
records.
Open Monthly report and select a month to review that month's
figures.

11. Data Storage and Limitations
MoneyMate currently stores its data in the browser's local storage. The
data is associated with the browser and device where it was entered.
Clearing browser site data, using a different browser, or moving to
another computer may mean the records are not available there. CSV
export can be used to create a separate copy.
This version is intended as a local, single-user application. It does
not include user accounts, password protection, online synchronization,
a remote database, or multi-user access. It should not be treated as a
secure banking application or as a replacement for official financial
records. A future version could use a backend service and database, add
authentication, support backups, and provide more advanced charts.

13. Conclusion
MoneyMate transforms the original menu-driven financial tracker into a
more approachable graphical application. The original program's central
idea---recording income and expenses and calculating financial
summaries---has been retained. The interface adds a dashboard,
structured form, searchable history, monthly report, and CSV export to
make those operations easier to use.
The most important design decision was to prioritize clarity: users
should be able to identify where to add a transaction, where to review
it, and where to understand the totals without needing to know how the
program works internally. The browser-based implementation also makes
the project easy to run and demonstrate. Its local-storage approach is
intentionally simple, and its limitations are documented so that users
understand where their data is stored
