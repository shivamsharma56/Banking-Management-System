# 🏦 Bank Management System

A menu-driven console application written in C for managing simple bank accounts. Account records are stored in a binary file (`account.dat`), so they remain available after the program is closed.

## 🎥 Demo Video



https://github.com/user-attachments/assets/3524469b-6cf9-48a1-8968-3addf5f650e9



## ✨ Features

| Option | Feature | Description |
|---|---|---|
| 1 | Create Account | Saves your name and account number, with a starting balance of Rs. 0.00 |
| 2 | Deposit Money | Adds an amount to an existing account and shows the new balance |
| 3 | Withdraw Money | Deducts an amount if the balance is sufficient |
| 4 | Check Balance | Shows the current balance of an account |
| 5 | Exit | Closes the program |

## 🧠 Concepts Used

- Structures (`typedef struct`)
- Functions
- File handling in binary mode (`fopen`, `fread`, `fwrite`, `fseek`, `fclose`)
- String handling (`fgets`, `strcspn`)
- `while` loops and `switch-case`

## 📁 Project Structure

```
.
├── Banking_Management_System.c   # Source code
├── README.md                     # Project documentation
└── account.dat                   # Created automatically when the first account is made
```

## 🚀 Getting Started

### Prerequisites

A C compiler such as GCC (MinGW on Windows).

### Compile

```bash
gcc Banking_Management_System.c -o bank
```

### Run

Windows (Command Prompt):

```bash
bank.exe
```

Windows (PowerShell), Linux or macOS:

```bash
./bank
```

## 🖥️ Sample Usage

```
*** Bank Management System***

1. Create Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Exit
Enter Your Choice :-  1

Enter your name : Rahul Verma

Enter your account number :- 101

Account created successfully !!
```

## 💾 Data Storage

Each account is stored as one fixed-size record in `account.dat`:

| Field | Type | Description |
|---|---|---|
| `name` | `char[50]` | Account holder's name (up to 49 characters) |
| `acc_no` | `int` | Account number |
| `balance` | `float` | Current balance |

The file is binary, so it is not readable in a text editor. It is created in the folder from which the program is run.

## ⚠️ Known Limitations

- Duplicate account numbers are not checked.
- Negative amounts are accepted for deposits and withdrawals.
- Entering text where a number is expected can make the program misbehave or loop endlessly.
- Choosing Deposit before any account exists can crash the program.
- Money is stored as `float`, so large values can lose precision.
- There is no password or PIN protection.

## 🔮 Future Improvements

- Input validation
- Unique account number check
- PIN-based login
- View all accounts, update and delete accounts
- Transaction history

## 👤 Author

**Shivam Sharma**
