🏦 Online Banking System (Java OOP Project)
📌 Project Overview

The Online Banking System is a console-based Java application developed to demonstrate core Object-Oriented Programming (OOP) principles.

The system allows users to create bank accounts, deposit and withdraw money, transfer funds between accounts, check balances, and view account details.

This project was built to strengthen understanding of abstraction, encapsulation, inheritance, polymorphism, interfaces, constructors, packages, and access modifiers in Java.

🚀 Features
Create new accounts (Savings / Current)
Deposit money
Withdraw money
Transfer funds between accounts
Check account balance
Display all accounts
Apply interest (Savings account)
Overdraft facility (Current account)

🧠 OOP Concepts Implemented
✅ Abstraction
Implemented using an abstract Account class.
Abstract method calculateInterest() is defined in the parent class and implemented differently in child classes.

✅ Encapsulation
All fields are declared private.
Accessed using getters and setters.
Protects account data from unauthorized access.

✅ Inheritance
SavingsAccount and CurrentAccount extend the Account class.
Avoids code duplication and promotes reusability.

✅ Polymorphism
Method Overloading: deposit() method with different parameters.
Method Overriding: withdraw() and calculateInterest() behave differently for each account type.
Runtime polymorphism through Account reference holding child objects.

✅ Constructors
Non-Parameterized Constructor
Parameterized Constructor
Copy Constructor

✅ Packages
Project organized into:
bank.main
bank.models
bank.services

✅ Access Modifiers
private, protected, public, and default access used appropriately.

✅ Static Keyword
Static account number generator.
Static constants (e.g., minimum balance).

🛠️ Technologies Used
Java
OOP Principles
Java Collections Framework (HashMap)
Console-based UI

📂 Project Structure
bank/
 ├── main/
 │     └── Main.java
 ├── models/
 │     ├── Account.java
 │     ├── SavingsAccount.java
 │     ├── CurrentAccount.java
 ├── services/
 │     └── BankService.java

▶️ How to Run the Project
Compile the project:

javac -d . bank\main\Main.java bank\models\*.java bank\services\*.java


Run the project:

java bank.main.Main
🎯 Learning Outcome
This project helped in:
Understanding real-world application of OOP concepts
Implementing clean code structure
Practicing layered architecture (UI → Service → Model)
Handling runtime polymorphism and method overriding

🔮 Future Improvements
Add file/database storage for persistent data
Implement login authentication
Add GUI (JavaFX / Swing)
Convert into Spring Boot REST API
Add unit testing
