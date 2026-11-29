# CIS261 Library Book Tracker

Week 5 lab for CIS261 (Object-Oriented Programming) at Strayer University. It's a Python console app that tracks library book returns, works out late and damage fees, and generates reports. Users log in, and Admin and Staff accounts get different access.

**Try it in the browser:** https://cybergrind.org/projects/cis261-library-tracker/

## What it does

- Login screen with two built-in accounts and role-based menus
  - **Admin** can process returns and generate reports
  - **Staff** can only generate reports
- Processes book returns one at a time until you type `ESC`
- Fees: $0.25 per day past the 14-day loan period, plus $5.00 for Fair condition or $15.00 for Damaged
- Saves records to `checkouts.txt` in pipe-delimited format and reads them back for reports
- The report lists every checkout with checkout, due, and return dates, then totals, the average fee, the overdue count, and the damaged count

## Concepts covered

- Classes and objects (`Checkout`, `LibrarianUser`)
- Constructors, instance attributes, and methods
- Authentication and role-based authorization
- File I/O with `try`/`except` error handling
- Dates with `datetime` and `timedelta`

## Running it

Requires Python 3. No outside packages.

```bash
python3 CIS261_libraryBook_Tracker_WK5.py
```

Demo logins:

| Role  | Username | Password      |
|-------|----------|---------------|
| Admin | `admin`  | `library2024` |
| Staff | `staff`  | `books123`    |

These logins are hardcoded because the lab asked for it. A real app would store hashed passwords and keep credentials out of the source code.

## Files

| File | What it is |
|------|------------|
| `CIS261_libraryBook_Tracker_WK5.py` | The original Python program as submitted |
| `library-tracker.html` | The browser port used on CyberGrind. It keeps the same classes, menus, and fee rules but saves records in the browser instead of a file |

## Author

Jason Wacker, [CyberGrind](https://cybergrind.org)
