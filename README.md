# 💊 Pharmacy Management System - Using Java GUI

A desktop-based application built with **Java Swing** and **MySQL** designed to streamline pharmacy operations. This system helps pharmacists manage inventory, process sales transactions, and maintain supplier records efficiently.

## 📸 Features

* **🔐 User Authentication**: Secure login system to prevent unauthorized access.
* **💊 Medicine Management**:
    * **Add Medicine**: Register new medicines with details like name, price, stock quantity, expiration date, and company.
    * **View Medicine**: Browse the inventory list and delete medicines (e.g., expired or out of stock).
* **🛒 Sales Management (Sell Medicine)**:
    * Process sales transactions with automatic total price calculation.
    * Real-time stock updates after every sale.
    * Generate unique Transaction IDs automatically.
* **truck Supplier Management**:
    * **Add Company**: Register new medicine suppliers/companies.
* **📊 Dashboard**: A user-friendly interface to navigate between different modules easily.

## 🛠️ Technologies Used

* **Programming Language**: Java (JDK)
* **GUI Framework**: Java Swing (JFrame)
* **IDE**: NetBeans IDE
* **Database**: MySQL
* **Libraries**:
    * `mysql-connector-java` (JDBC Driver)
    * `AbsoluteLayout`
    * `iText` (for bill generation/PDFs)

## ⚙️ Prerequisites

Before running the project, ensure you have the following installed:

1.  **Java Development Kit (JDK)** (version 8 or higher).
2.  **NetBeans IDE**.
3.  **XAMPP** (or any MySQL server).

## 🚀 How to Run

1.  **Database Setup**:
    * Open XAMPP and start **Apache** and **MySQL**.
    * Go to `http://localhost/phpmyadmin`.
    * Create a new database named **`db_pharmacy`**.
    * Import the SQL file provided in the project (or create tables for `users`, `medicines`, `suppliers`, `transactions`, etc., matching the Java code).

2.  **Project Setup**:
    * Open **NetBeans IDE**.
    * Click **File > Open Project** and select the `PharmacyManagementSystem` folder.

3.  **Library Configuration**:
    * Right-click the project > **Properties** > **Libraries**.
    * Ensure `mysql-connector-java`, `AbsoluteLayout`, and `itext` JARs are added to the Classpath. If they are missing (red), remove them and add the JARs from your local machine.

4.  **Running the App**:
    * Navigate to `Source Packages` > `Login.java`.
    * Right-click on `Login.java` and select **Run File**.
    * Log in with your username and password.

## 📂 Project Structure

src/
├── dao/
│   └── ConnectionProvider.java    
├── image/                          
├── AddCompany.java                 
├── AddMedicine.java               
├── Login.java                      
├── PharmacistDashboard.java       
├── SellMedicine.java               
├── Session.java                   
├── ViewMedicine.java               
└── PharmacyManagementSystem.java   

## 👤 Author

* **Neyza Maylanie Santosa** - *Developer*
* **Sarah Nurhaliza** - *Developer*
* **Naufalnadi** - *Developer*

---
*This Project developed to fulfill the task of project Object Oriented Programming (OOP) - CEP CCIT FTUI 2025.*
**Made with love by 2FSD2, CEP CCIT FTUI** ❤️🚀
