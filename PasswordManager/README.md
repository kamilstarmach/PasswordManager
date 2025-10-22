 🔐 Password Manager (Tkinter)

A simple **Password Manager** built with **Python** and **Tkinter**.  
It allows you to generate strong passwords, copy them automatically to your clipboard, and save login details locally in a text file.

---

## 🧠 Features

- ✅ Generate random, secure passwords (letters, numbers, and symbols)  
- 📋 Automatically copy generated password to clipboard  
- 💾 Save website, email/username, and password to `data.txt`  
- ⚠️ Validation to prevent saving empty fields  
- 🧰 Simple graphical user interface using Tkinter  

---

## 🖥️ How to Run

### 1️⃣ Requirements
Make sure you have:
- Python 3.8 or newer  
- The `pyperclip` module installed  

Install missing dependencies:
```bash
pip install pyperclip
2️⃣ Running the App
Project folder structure:

pgsql
password_manager/
│
├── main.py
├── logo.png
└── data.txt  (will be created automatically after saving the first password)
Run the program:

bash

python main.py
🧩 How It Works
Enter the website (e.g., github.com)

Enter your email or username

Click Generate Password to create a secure password

The password will be:

Inserted automatically into the Password field

Copied to your clipboard

Click Add to save the credentials to data.txt

🧱 Data Format
Each saved entry in data.txt follows this format:

nginx

website / email / password
Example:

graphql

github.com / example@gmail.com / F!s3k2@1q
🚀 Future Improvements
 Save data in JSON format

 Add a search function for stored websites

 One-click password copy feature

 Password visibility toggle (show/hide)

 Data encryption for security

🧑‍💻 Author
Created as a learning project for:

GUI development with Tkinter

File handling in Python

Randomized password generation

Clipboard automation with pyperclip

📄 License: MIT
Feel free to use and modify this project for educational or personal development purposes.

