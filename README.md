# Expense Tracker

A lightweight, command-line expense tracking application written in Python. It allows users to record expenses, assign categories, save them to CSV, and calculate category totals, monthly spending, remaining budget, and an estimated daily budget.

## CPIO Framework

CPIO organizes this project documentation around four areas:

- **C — Context:** the purpose and technical environment of the application
- **P — Problem:** the expense-management problem the project solves
- **I — Implementation:** how the system is designed and operates
- **O — Outcome:** usage instructions, behavior, and project results

---

## C — Context

### Overview

Expense Tracker is a small terminal application built with Python's standard library. It does not require third-party packages and stores data in a human-readable CSV file.

The application:

1. Prompts for an expense name and amount.
2. Presents five spending categories.
3. Creates an `Expense` object.
4. Appends the expense to `expense.csv`.
5. Reads all saved expenses.
6. Groups spending by category.
7. Calculates total spending and remaining monthly budget.
8. Estimates a budget allowance for each remaining day in the month.

### Project Structure

| File                     | Purpose                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------- |
| `app.py`                 | Contains the interactive CLI, CSV operations, and budget-summary logic.                  |
| `expense.py`             | Defines the `Expense` data model.                                                        |
| `expense.csv`            | Stores the application’s recorded expenses.                                              |
| `test_noninteractive.py` | Demonstrates expense creation, saving, and summary operations without interactive input. |
| `test_expense.csv`       | CSV file used by the non-interactive demonstration/test script.                          |

### Technologies

- Python 3
- CSV module for persistent storage
- `calendar` and `datetime` modules for monthly calculations
- Standard input/output for the command-line interface
- No external dependencies

---

## P — Problem

### Problem Statement

Individuals often need a simple way to record purchases and understand where their money is going. A spreadsheet may be more storage than necessary, while a full application may require setup, accounts, or external services.

This project provides a minimal expense tracker that:

- is easy to run in a terminal;
- works without installing third-party libraries;
- stores expenses in an open, portable CSV format;
- separates expenses into useful categories; and
- gives immediate visibility into monthly budget usage.

### Functional Requirements

- Accept an expense name.
- Accept a numeric expense amount.
- Require selection of a valid category.
- Persist expenses between runs.
- Handle an empty or missing CSV file safely.
- Skip malformed CSV rows during summarization.
- Show totals for each category.
- Show total monthly spending.
- Show the remaining budget.
- Show an estimated budget for each remaining day.

### Input and Output

The application is interactive. Example input:

```text
Enter expense name: Lunch
Enter expense amount: 25.50
Enter a category number [1 - 5]: 1
```

The application writes a summary such as:

```text
Expenses By Category:
   🍛Food: $25.50
You've spent $25.50 this month!
Budget Remaining: $1974.50
Budget per day: $65.82
```

Exact remaining-day and daily-budget values depend on the current date and the contents of the CSV file.

### Known CSV Format

The CSV file uses this header:

```csv
name,amount,category
```

Example:

```csv
Lunch,25.50,🍛Food
Rent,1200.0,🏠Home
Subscription,9.99,🎫Subscription
```

---

## I — Implementation

### Expense Model

The `Expense` class in `expense.py` represents one expense.

Attributes:

- `name`: a text description of the expense;
- `amount`: a numeric value representing the cost;
- `category`: the selected spending category.

`Expense.__repr__()` provides a readable object representation:

```text
<Expense: Lunch, 🍛Food, $25.50>
```

### Application Flow

The entry point in `app.py` performs these steps:

1. Calls `main()` when the script is executed directly.
2. Sets the CSV path to `expense.csv`.
3. Sets the default monthly budget to `$2000`.
4. Collects the expense with `user_expense()`.
5. Saves it with `expense_file()`.
6. Produces a summary with `sum_expense()`.

### Expense Collection

`user_expense()` collects the expense name and amount as strings, then converts the amount to a floating-point number.

The available categories are:

1. 🍛 Food
2. 🏠 Home
3. 👷🏽 Work
4. 🎫 Subscription
5. ✨ Misc

The category prompt repeats until the user enters a number that maps to a valid category.

### CSV Storage

`expense_file(expense, expense_file_path)` appends an expense as a CSV row.

The function:

- creates the file if it does not exist;
- writes the header only when the file is missing or empty;
- appends one expense row with the name, amount, and category;
- accepts a custom file path, which makes it reusable for tests and demonstrations.

### Expense Summarization

`sum_expense(expense_file_path, budget)` reads the CSV with `csv.DictReader`.

It then:

- skips blank rows and rows without a name;
- converts amounts to floats;
- skips malformed rows whose amount cannot be converted;
- creates `Expense` objects for valid rows;
- totals expenses by category;
- calculates total spending;
- calculates the remaining budget;
- obtains the current month length with `calendar.monthrange()`;
- calculates the number of remaining days; and
- divides remaining budget by remaining days for a daily allowance.

The monthly calculation uses the system's local current date and treats zero or fewer remaining days as a daily budget of `$0.00`.

### Budget Logic

| Condition                                | Daily Budget                               |
| ---------------------------------------- | ------------------------------------------ |
| No remaining days in the month           | `$0.00`                                    |
| Budget remaining is `$0.00` or less      | `$0.00`                                    |
| Valid remaining days and positive budget | Remaining budget divided by remaining days |

The CSV file is additive: every run appends new expenses unless a tool or process removes or replaces the file.

### Non-Interactive Demonstration

`test_noninteractive.py` creates three sample `Expense` objects, writes them to `test_expense.csv`, and calls `sum_expense()` with a `$2000` budget.

This script does not need keyboard input and is useful for exercising the storage and summary functions directly.

---

## O — Outcome

### Prerequisites

- Windows, macOS, or Linux
- Python 3

No package installation is required.

### Running the Application

From the project directory, run:

```powershell
python app.py
```

Enter the requested details at each prompt. The saved expense will appear in `expense.csv`, followed by a summary of all expenses in that file.

### Running the Demonstration

From the project directory, run:

```powershell
python test_noninteractive.py
```

This writes sample records to `test_expense.csv` and prints category totals and budget information.

> **Important:** the demonstration appends records every time it runs. To keep demonstration output predictable, reset `test_expense.csv` to its header before repeated runs.

### Example Workflow

```text
$ python app.py
Running Expense-Tracker!!
🔍Getting user expense
Enter expense name: Lunch
Enter expense amount: 25.50
Select a category
1. 🍛Food
2. 🏠Home
3. 👷🏽Work
4. 🎫Subscription
5. ✨misc
Enter a category number [1 - 5]: 1
Saving user expense: <Expense: Lunch, 🍛Food, $25.50> to expense.csv
```

After saving, the application prints spending totals by category, overall spending, budget remaining, remaining days, and a daily budget allowance.

### Configuration

The default configuration is currently defined directly in `app.py`:

```python
expense_file_path = "expense.csv"
budget = 2000
```

To change the active CSV or monthly budget, update these values in `main()`.

### Limitations

- There is no graphical interface or web interface.
- Data is stored locally in CSV format.
- The monthly budget is fixed at `$2000` in `main()` and is not persisted separately.
- Expenses are not sorted or grouped by month.
- There is no edit or delete operation.
- Numeric input is not converted inside `user_expense()` with retry logic; invalid amount or category input can raise an exception.
- Concurrent CSV writes are not managed.

### Potential Improvements

- Add robust input validation and retry prompts.
- Add commands for adding, listing, editing, and deleting expenses.
- Add persistent monthly budgets and reporting periods.
- Support filtering by date and category.
- Generate charts or monthly summaries.
- Add automated unit tests with assertions.
- Add a CLI menu and argument parsing.
- Use a database for larger datasets or concurrent use.

### What I Learned

Building this project provided hands-on experience with several Python and software-development concepts:

- **Using classes as data models:** I learned how to define an `Expense` class to group related values—name, amount, and category—and how to use `__repr__()` to make objects easier to understand during debugging and output.
- **Separating application responsibilities:** `expense.py` represents expense data, while `app.py` handles user input, file operations, and calculations. This separation made the project easier to organize and extend.
- **Working with CSV files:** I practiced creating CSV files, writing headers conditionally, appending records, reading rows with `DictReader`, and converting stored text values back into numbers.
- **Handling lists and dictionaries:** I used lists to store expense objects and dictionaries to aggregate totals for each category.
- **Validating user input:** I learned to repeat category prompts until the selection is within the valid index range, and to recognize where amount validation needs to be improved.
- **Working with dates and calendars:** I used `datetime` and `calendar` to find the current day and calculate remaining days in the month.
- **Calculating budget projections:** I learned how to calculate category totals, total spending, remaining budget, exceeded-budget situations, and an estimated daily budget.
- **Writing a non-interactive demonstration:** `test_noninteractive.py` showed how reusable functions can be exercised with prepared data instead of manual keyboard input.
- **Testing and debugging:** Running the demonstration revealed that CSV text encoding is an important consideration. Python may open files using a system encoding that cannot encode emoji characters such as `🍛`. CSV files containing emoji should be opened explicitly with `encoding="utf-8"`.
- **Skipping malformed data:** Reading CSV data taught me to use validation and `try/except` so malformed amounts or blank rows do not stop the entire summary process.
- **Documenting limitations:** I learned to distinguish working behavior from unimplemented features, such as editing, deleting, persistent budgets, database storage, and automated unit-test assertions.
- **Planning future improvements:** Refactoring the project would make input safer, add a menu or command-line arguments, and provide better testing and reporting features.
