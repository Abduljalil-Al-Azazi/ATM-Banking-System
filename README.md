# 🏧 ATM System

A console-based ATM simulation system built with C++. This project demonstrates fundamental programming concepts including file handling, data structures, and user authentication.

## 📋 Features

- **🔐 User Authentication** - Secure login with account number and PIN code
- **💸 Quick Withdraw** - Preset withdrawal amounts (20, 50, 100, 200, 400, 600, 800, 1000)
- **💰 Normal Withdraw** - Custom withdrawal amount (multiples of 5)
- **📥 Deposit** - Add money to account balance
- **📊 Check Balance** - View current account balance
- **🚪 Logout** - Secure logout functionality

## 🛠️ Technologies Used

- **Language:** C++
- **IDE:** Visual Studio 2022
- **Platform:** Windows Console Application

## 📁 Project Structure

```
ATMSystem/
├── ATMSystem.cpp        # Main source code
├── Clients.txt          # Client data storage
├── ATMSystem.vcxproj    # Visual Studio project file
├── ATMSystem.slnx       # Solution file
└── README.md            # Project documentation
```

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ATMSystem.git
   ```

2. **Open in Visual Studio:**
   - Open `ATMSystem.slnx` with Visual Studio 2022

3. **Build and Run:**
   - Press `F5` or click "Start Debugging"

## 📝 Test Accounts

| Account Number | PIN Code | Name           | Balance     |
|----------------|----------|----------------|-------------|
| A150           | 55555    | Ahmed Ali Salh | 52.00       |
| A151           | 5678     | Sara Mohammed  | 7,200.00    |
| A152           | 9876     | Khalid Hassan  | 1,500.25    |
| A153           | 2468     | Fatima Ibrahim | 9,800.75    |
| A154           | 1357     | Omar Abdullah  | 320.00      |
| A155           | 3344     | Mariam Youssef | 12,050.50   |
| A333           | 147      | Ali            | 30,000.00   |

## 📸 Screenshots

### Login Screen
```
--------------------------------------
        Login Screen
--------------------------------------
Enter AccountNumber? A150
Enter Pin? 55555
```

### Main Menu
```
======================================================
                ATM Main Menue Screen
======================================================
        [1] Quick Withdraw.
        [2] Normal Withdraw.
        [3] Deposit.
        [4] Check Balance.
        [5] Logout.
======================================================
```

## 🎯 Learning Objectives

This project demonstrates:
- ✅ Structs and data organization
- ✅ File I/O operations (reading/writing)
- ✅ Vector usage for dynamic data storage
- ✅ Enum for menu options
- ✅ User input validation
- ✅ Modular function design

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Created as part of the **Algorithms & Problem Solving Level 4** course.

---

⭐ If you found this project helpful, please give it a star!
