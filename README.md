# API Tester (Mini Postman)

A lightweight desktop app built with Python and Tkinter that allows users to test REST APIs easily — similar to Postman.

## 🚀 Features
- Supports GET, POST, PUT, DELETE requests  
- Displays headers, status code, response body, and elapsed time  
- Saves request history locally (`data/history.json`)  
- Dark/Light theme toggle  
- Standalone executable (`ApiTester.exe`)

## 🧠 Tech Stack
- Python 3.14
- Tkinter (Frontend)
- Requests (HTTP client)
- JSON (for data storage)
- PyInstaller (for .exe build)

## 🧪 Usage
1. Run `dist/ApiTester.exe`
2. Enter an API URL and method (e.g., `https://dog.ceo/api/breeds/image/random`)
3. Click **Send**
4. View response and request history

## 📁 Folder Structure
API-TESTER/
├── main.py
├── data/
│ └── history.json
├── dist/
│ └── ApiTester.exe
├── Build_icons/
│ └── icon.ico