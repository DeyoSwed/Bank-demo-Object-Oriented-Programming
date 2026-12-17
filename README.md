# ABC Bank: Banking System Design with Object-Oriented Patterns

A working Python prototype of the core of a retail bank (loan approvals, account products, membership benefits and a database layer), built to show how design patterns keep a banking system flexible as products and rules change.

Originally submitted in 2022 as the term paper for Object-Oriented Programming (UC2OOP101) in the BSc Applied Data Science at Noroff University College. Repository tidied in December 2026: diagrams renamed and moved to `diagrams/`, README added; the paper's text and code are unchanged.

![Full class diagram](diagrams/class_diagram_full.png)

## The design

The brief: a bank entering a competitive market needs to add products and rules without reworking the system. The prototype answers that with loosely coupled modules, each built around one pattern.

| Module | Pattern | What it does |
| --- | --- | --- |
| Data handling | Adapter | A `DatabaseHandler` sits between the program and storage, so the storage can change without touching business logic (a dictionary stands in for a relational database in the demo) |
| Loan applications | Factory | Home, car and general loan approvals share one abstract `LoanApplication`; each subclass sets its own approval rules and returns approve or decline |
| Account products | Strategy, factory, decorator | Current, savings, high-yield and pension accounts share one balance / deposit / withdraw interface, created through a `ProductFactory` |
| Customer benefits | Strategy | Bronze, silver and gold memberships swap at runtime and set the customer's base interest rate |
| Interfaces | Facade | `LoanInterface`, `YourAccounts`, `BankMain` and a login screen hide the modules behind simple entry points |

Each section of the notebook has an introduction, its class diagram, the code, and a test block that exercises it.

## Run it

Python 3 standard library only; no installs needed.

```bash
jupyter notebook UC2OOP101_Kristofer_DeYoung_1.ipynb
```

Run all cells. To try the interactive banking menu, uncomment the last two lines of the final cell (demo login: `kris` / `123`).

## Files

| File | What it is |
| --- | --- |
| [`UC2OOP101_Kristofer_DeYoung_1.ipynb`](UC2OOP101_Kristofer_DeYoung_1.ipynb) | The term paper: text, code and tests in one notebook |
| `diagrams/` | Class diagrams for the whole system and each module (drawn in draw.io) |
