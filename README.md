# 🏦 Bank Management System

A console-based Bank Management System developed in **C++**. It provides basic client management and banking transactions through a menu-driven command-line interface.

## 🚀 Features

- **Show Client List:** Display all registered clients and their details.
- **Add New Client:** Register new clients with unique account numbers.
- **Delete Client:** Remove existing client records.
- **Update Client:** Edit client information.
- **Find Client:** Search for a client by account number.
- **Deposit:** Add funds to a client's account.
- **Withdraw:** Withdraw funds with balance validation.
- **Total Balances:** Display client balances and the combined total balance.

## 🛠️ Technologies Used

- C++
- Standard Template Library (STL) (`vector`, `string`)
- File Handling (`fstream`)
- Formatted Console Output (`iomanip`)

## 📂 Data Storage

Client records are persisted in `Clients.txt` using `#//#` as a field delimiter, storing:

- Account Number
- PIN Code
- Client Name
- Phone Number
- Account Balance

## ▶️ How to Run

1. Clone or download the source file.
2. Open it in Visual Studio or another C++ IDE (designed primarily for Windows due to `system("cls")` and `system("pause>0")`).
3. Compile and run the executable.
4. Use the on-screen menus to manage clients and transactions.

### Using GCC (Windows)

```bash
g++ main.cpp -o BankManagement.exe
BankManagement.exe
