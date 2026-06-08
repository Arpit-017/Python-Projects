# Mini Banking System

A Python-based Mini Banking System developed to simulate basic banking operations such as account creation, deposits, withdrawals, transaction tracking, and account management. This project demonstrates the practical application of Python fundamentals, data structures, validation techniques, and exception handling.

## Overview

The Mini Banking System allows users to create bank accounts, manage balances, perform transactions, and view account summaries. The project uses in-memory storage to simulate a simple banking environment and focuses on implementing core banking functionalities through clean and modular Python code.

## Features

* Create new bank accounts
* Deposit money into existing accounts
* Withdraw money from accounts
* Prevent overdraft transactions
* Track transaction history
* Display account summaries
* Validate user inputs and account operations
* Exception handling for invalid banking actions

## Technologies Used

* Python 3
* Functions
* Lists
* Dictionaries
* Loops
* Conditional Statements
* Exception Handling

## Project Structure

### Account Creation

Users can:

* Create a new account
* Set an initial account balance
* Prevent duplicate account creation

### Deposit Functionality

The system:

* Accepts valid deposit amounts
* Updates account balance
* Records deposit transactions

### Withdrawal Functionality

The system:

* Verifies available balance
* Prevents insufficient fund withdrawals
* Records withdrawal transactions

### Transaction Management

Every transaction is stored with:

* Transaction Type
* Transaction Amount

### Account Summary

Users can view:

* Account Holder Name
* Current Balance
* Complete Transaction History

## Sample Workflow

1. Create a bank account.
2. Deposit funds into the account.
3. Withdraw funds from the account.
4. View updated balance.
5. Review transaction history.
6. Handle invalid transactions through exception handling.

## Learning Outcomes

Through this project, I gained practical experience in:

* Designing modular applications
* Managing data using lists and dictionaries
* Implementing account lookup mechanisms
* Validating financial transactions
* Handling exceptions and edge cases
* Tracking and managing transaction records
* Simulating real-world banking operations

## Example Output

```text
Account Created: Baraa
Deposit Successful: $200
Withdrawal Successful: $150

Error: Insufficient funds.

Account Summary for Baraa
Current Balance: $1050

Transactions:
- Deposit : $200
- Withdrawal : $150
```

## Future Enhancements

* User authentication and login system
* PIN-based account security
* Interest calculation
* Fund transfer between accounts
* Database integration (SQLite/MySQL)
* Transaction timestamps
* Account statements generation
* Graphical User Interface (GUI)

---

**Author:** Arpit Patra

**Project Type:** Beginner Python Project

**Focus Areas:** Python Fundamentals, Banking Operations, Data Structures, Exception Handling, Transaction Management
