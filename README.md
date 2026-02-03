# Bank Management System 🏦

A comprehensive console-based banking application written in **C++**. This system simulates core banking operations including client account management, financial transactions, and a permission-based user authentication system.

## 💻 Project Overview

This project demonstrates **Procedural Programming** mastery. Instead of relying on SQL databases, it implements a custom **File Handling** system to persist data locally. It is designed to showcase how to build complex logic flows, manage memory with vectors, and handle raw data serialization in C++.

## 🚀 Key Features

### 🔐 Security & Permissions
* **Login System:** Authenticates users against a stored credential list.
* **Permission Logic:** Implements a custom bit-masking logic to grant specific access rights (e.g., allowing a user to "Add Clients" but restricting them from "Deleting" them).
* **Admin Control:** Capabilities to manage system users and assign their access levels.

### 💰 Financial Operations
* **Transaction Handling:** Functions to securely process Deposits and Withdrawals.
* **Balance Validation:** Logic to ensure sufficient funds before withdrawal and update records immediately to prevent data loss.

### 📂 Data persistence
* **Custom Serialization:** Converts structured data (`structs`) into string records using a custom delimiter format for storage in text files.
* **Vector Management:** efficiently loads file data into memory (`vectors`) for fast processing during runtime.

## ⚙️ Code Structure

The application follows a **Modular Procedural** design pattern, separating logic into distinct functional groups:

* **File I/O Functions:** Specialized functions to handle reading from and writing to text files (Load/Save).
* **Helper Functions:** Utilities for string splitting and data conversion (Record-to-Line / Line-to-Record).
* **Screen Functions:** A comprehensive set of UI functions handling menu navigation, user input, and display formatting.
* **Logical Functions:** Core business rules for searching clients, calculating balances, and validating permissions.

## 🛠 Tech Stack

* **Language:** C++
* **Paradigm:** Procedural Programming / Structured Design
* **Storage:** Text File Database
* **Concepts:** Vectors, Structs, File Streams (`fstream`)
