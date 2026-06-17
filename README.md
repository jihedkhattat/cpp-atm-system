# ATM System (C++)

A console-based ATM simulation written in C++.

The application allows bank clients to log into their accounts, perform banking transactions, and store account data persistently using text files. It provides a simple menu-driven interface similar to a real ATM machine.

## Features

* Client login using Account Number and PIN
* Quick Withdraw with predefined amounts
* Normal Withdraw with custom amounts
* Deposit money into an account
* Check current account balance
* Persistent data storage using text files
* Account balance updates saved automatically
* Menu-driven console interface

## Technologies Used

* C++
* File Handling (`fstream`)
* Structures (`struct`)
* Enumerations (`enum`)
* Vectors (`vector`)
* Functions and Modular Programming

## Project Structure

* `main.cpp` - Contains the complete ATM system implementation
* `Clients.txt` - Stores client account information and balances

## Data Storage Format

Client records are stored in a text file using the following format:

AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance

Example:

A153#//#1234#//#Jihed Khattat#//#987654321#//#3500.000000

## How to Run

1. Compile the source file using a C++ compiler:

```bash
g++ main.cpp -o ATMSystem
```

2. Run the executable:

```bash
./ATMSystem
```

3. Log in using a valid account number and PIN stored in `Clients.txt`.

## Learning Objectives

This project demonstrates:

* File-based data persistence
* User authentication
* Financial transaction processing
* Data serialization and deserialization
* Menu-driven application design
* Working with vectors and structures
* Modular programming in C++

