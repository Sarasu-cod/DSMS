# Department Store Management System (C++)

This is a console-based **Department Store Management System** written in C++.
It allows users to add, view, update, search, and delete item records stored in a text file.
The project demonstrates **object-oriented programming**, **file handling**, and **basic inventory management**.

---

## Features

**Add New Items** - Enter item code, name, company, and quantity
**Display All Items** - View the entire inventory list
**Search Items** - Check if a specific item exists by item code
**Update Items** - Edit details of an existing record
**Delete Items** - Remove an item permanently from the inventory
**Persisten Storage** - Uses `item.txt` file to store all records

## Concepts Used

- Object-Oriented Programming (Classes and Objects)
- File Handling using `<fstream>`
- Conditional statements and loops
- Basic input/output using `cin` and `cout`
- Menu-driven console interface

---

## How to Compile and Run

### **Windows (Using VS Code or CMD)**

1. Make sure you have a C++ compiler installed (e.g., MinGW).
2. Save the program as `DSMS.cpp` inside a folder (for example, `C:\Users\<YourName>DSMS`).
3. Open **VS Code** → **Terminal** → and run:
   ```bash
   g++ DSMS.cpp -o DSMS.exe
   .\DSMS.exe
   ```
   
## Folder Structure

DSMS/
 ┣ 📜 DSMS.cpp          # Main program file
 ┣ 📜 item.txt          # Stores the item data (auto-created when you add items)
 ┣ 📜 README.md         # Project documentation
 ┗ 📂 .vscode/          # (Optional) VS Code configuration files

## Example Output
<img width="772" height="396" alt="Screenshot 2025-11-05 112639" src="https://github.com/user-attachments/assets/20cce82e-4b2e-4e66-87aa-ea8cb7b7ee0c" />
<img width="738" height="390" alt="Screenshot 2025-11-05 112759" src="https://github.com/user-attachments/assets/f593db18-b798-4e64-aacd-9c34128cb516" />
<img width="603" height="151" alt="Screenshot 2025-11-05 113006" src="https://github.com/user-attachments/assets/64c00ae0-d550-48b5-bb0f-0a51dc1aa260" />
<img width="665" height="321" alt="Screenshot 2025-11-05 112856" src="https://github.com/user-attachments/assets/a64f9ca1-ff52-4622-aeaa-b987fdf0b6b0" />

## Author

**Sara Susan Sunil**
Student at KTU University

## Support
If you find this project helpful, please ⭐ the repository and share it!
Feel free to open issues or pull requests or suggestions.
