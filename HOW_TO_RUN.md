# 🚀 How to Run the AI Chatbot Project

## Quick Start Guide

This guide will show you exactly how to run the chatbot project on your own computer.

---

## 📋 Prerequisites

Before you start, make sure you have **ONE** of the following installed:

### Option 1: Node.js (Recommended)
- Download from: https://nodejs.org/
- Install the LTS (Long Term Support) version
- This includes npm (Node Package Manager)

### Option 2: Python
- Download from: https://www.python.org/downloads/
- Install Python 3.x or later

### Option 3: VS Code Live Server Extension
- Install Visual Studio Code: https://code.visualstudio.com/
- Install "Live Server" extension from the Extensions marketplace

---

## ✅ Method 1: Using Node.js http-server (RECOMMENDED)

### Step 1: Open Terminal/Command Prompt
1. Press `Windows Key + R`
2. Type `cmd` and press Enter
3. OR use VS Code's integrated terminal

### Step 2: Navigate to Project Folder
```bash
cd C:\Users\sama\Downloads\chat_zip\chatbot_final
```

### Step 3: Start the Server
```bash
npx -y http-server -p 8000
```

**What this does:**
- `npx` - Runs the package without installing globally
- `-y` - Automatically answers yes to prompts
- `http-server` - Creates a local web server
- `-p 8000` - Uses port 8000

### Step 4: Open in Browser
Once you see "Available on:" in the terminal, open your browser and go to:
- **Homepage:** http://localhost:8000
- **Retail Demo:** http://localhost:8000/retail-chatbot-demo.html
- **Case Study Bot:** http://localhost:8000/chatbot-demo.html

### Step 5: Stop the Server
When you're done:
- Press `Ctrl + C` in the terminal
- Type `Y` if asked to confirm
- The server will stop

---

## ✅ Method 2: Using Python (Alternative)

### Step 1: Open Terminal
```bash
cd C:\Users\sama\Downloads\chat_zip\chatbot_final
```

### Step 2: Start Python Server
```bash
# Python 3.x (most common)
python -m http.server 8000

# OR if you have Python 2.x
python -m SimpleHTTPServer 8000
```

### Step 3: Open Browser
Go to: http://localhost:8000

### Step 4: Stop Server
Press `Ctrl + C` in the terminal

---

## ✅ Method 3: Using VS Code Live Server

### Step 1: Install VS Code and Live Server Extension
1. Install Visual Studio Code
2. Open Extensions (Ctrl + Shift + X)
3. Search for "Live Server" by Ritwick Dey
4. Click Install

### Step 2: Open Project
1. Open VS Code
2. File → Open Folder
3. Select: `C:\Users\sama\Downloads\chat_zip\chatbot_final`

### Step 3: Start Server
1. Right-click on `index.html`
2. Select "Open with Live Server"
3. Browser opens automatically!

### Step 4: Stop Server
- Click "Port: 5500" in VS Code status bar (bottom right)
- OR close VS Code

---

## ✅ Method 4: Direct File Open (Limited Functionality)

**Note:** This method works but may have some limitations.

### Step 1: Open File Explorer
Navigate to: `C:\Users\sama\Downloads\chat_zip\chatbot_final`

### Step 2: Double-Click
Double-click on `index.html`

The page opens in your default browser!

**Limitations:**
- URLs will be `file:///` instead of `http://`
- Some features may not work perfectly
- **Recommended to use a web server instead**

---

## 🛑 How to Stop Running Servers

### If Server is Running in Terminal
1. Go to the terminal window
2. Press `Ctrl + C`
3. Confirm with `Y` if prompted

### If You Don't Know Where the Server Is Running
**On Windows:**

1. Press `Ctrl + Shift + Esc` to open Task Manager
2. Find processes named:
   - `node.exe` (for http-server)
   - `python.exe` (for Python server)
3. Right-click → End Task

### If Port 8000 is Already in Use
**Option A: Use a Different Port**
```bash
npx -y http-server -p 8080
```
Then visit: http://localhost:8080

**Option B: Kill Process on Port 8000 (Windows)**
```bash
# Find what's using port 8000
netstat -ano | findstr :8000

# Note the PID (Process ID) number at the end
# Kill that process (replace 1234 with actual PID)
taskkill /PID 1234 /F
```

---

## 📁 Project File Structure

```
chatbot_final/
├── index.html                    # Main homepage - START HERE
├── retail-chatbot-demo.html      # Retail customer service demo
├── chatbot-demo.html            # Case study Q&A chatbot
├── css/
│   └── style.css                # All styling
├── js/
│   ├── retail-chatbot.js        # Retail bot intelligence
│   ├── chatbot.js               # Case study bot logic
│   └── script.js                # Mobile menu
├── pages/
│   ├── problem.html             # Problem statement
│   ├── design.html              # Design approach
│   ├── flows.html               # Conversation flows
│   ├── prototype.html           # Technical implementation
│   ├── testing.html             # Testing & results
│   └── contact.html             # Contact form
└── README.md                    # Documentation
```

---

## 🎯 What to Visit

### 1. Homepage
**URL:** http://localhost:8000  
**What it shows:**
- Project overview
- Quick links to all sections
- **Two interactive demo showcases**

### 2. Retail Chatbot Demo (★ MAIN DEMO)
**URL:** http://localhost:8000/retail-chatbot-demo.html  
**What to try:**
- "I want to track my order"
- "How do I return a product?"
- "What are your shipping options?"
- "I want to speak to a human agent"

### 3. Case Study Q&A Bot
**URL:** http://localhost:8000/chatbot-demo.html  
**What to try:**
- "What were the main results?"
- "How does the chatbot work?"
- "What technology was used?"

---

## 🔧 Troubleshooting

### Problem: "Port 8000 already in use"
**Solution:**
```bash
# Use a different port
npx -y http-server -p 3000
```
Visit: http://localhost:3000

### Problem: "Python/Node.js not found"
**Solution:**
- Install Node.js from https://nodejs.org/
- OR install Python from https://www.python.org/
- Restart your terminal after installation

### Problem: "npx command not found"
**Solution:**
- Make sure Node.js is installed
- Restart your terminal
- Try `npm install -g http-server` first

### Problem: Page doesn't load correctly
**Solution:**
- Use a web server (don't just double-click the file)
- Clear browser cache (Ctrl + Shift + Delete)
- Try a different browser (Chrome, Firefox, Edge)

### Problem: Chatbot doesn't respond
**Solution:**
- Check browser console (F12) for errors
- Make sure JavaScript is enabled
- Verify you're using a web server (http:// not file:///)

---

## 💡 Pro Tips

### 1. Keep Terminal Open While Using
The terminal window must stay open while the server runs. Don't close it!

### 2. Auto-Open Browser
```bash
# Opens browser automatically
npx -y http-server -p 8000 -o
```

### 3. Custom Port
```bash
# Use any available port (e.g., 3000, 8080, 9000)
npx -y http-server -p 3000
```

### 4. Enable CORS (if needed for APIs)
```bash
npx -y http-server -p 8000 --cors
```

### 5. Check Server Status
If server is running, you'll see:
```
Starting up http-server, serving ./
Available on:
  http://127.0.0.1:8000
  http://192.168.x.x:8000
```

---

## 📱 Access from Mobile/Tablet

If you want to test on your phone:

1. **Start server on your computer**
2. **Find your computer's IP address:**
   - Open Command Prompt
   - Type: `ipconfig`
   - Look for "IPv4 Address" (e.g., 192.168.1.100)
3. **On your phone:**
   - Connect to the same WiFi network
   - Open browser
   - Go to: `http://192.168.1.100:8000`

---

## 🎯 Quick Reference Card

### Start Server
```bash
cd C:\Users\sama\Downloads\chat_zip\chatbot_final
npx -y http-server -p 8000
```

### Stop Server
```
Ctrl + C (in terminal)
```

### Open Pages
- Homepage: http://localhost:8000
- Retail Demo: http://localhost:8000/retail-chatbot-demo.html
- Case Study Bot: http://localhost:8000/chatbot-demo.html

### Alternative Ports
```bash
npx -y http-server -p 3000   # Use port 3000
npx -y http-server -p 8080   # Use port 8080
```

---

## ✅ Checklist - First Time Setup

- [ ] Install Node.js from https://nodejs.org/
- [ ] Open Command Prompt or Terminal
- [ ] Navigate to project folder: `cd C:\Users\sama\Downloads\chat_zip\chatbot_final`
- [ ] Run: `npx -y http-server -p 8000`
- [ ] Wait for "Available on: http://127.0.0.1:8000"
- [ ] Open browser to http://localhost:8000
- [ ] Click "Launch Retail Demo" button
- [ ] Test the chatbot!
- [ ] When done: Press Ctrl + C to stop server

---

## 🆘 Need More Help?

### Check Documentation
- `README.md` - Main project documentation
- `RETAILBOT_README.md` - Retail chatbot details
- `PROJECT_SUMMARY.md` - Complete project overview

### Browser Developer Tools
- Press `F12` to open developer tools
- Check the Console tab for errors
- Network tab shows if files are loading

### Common Issues
1. **Nothing happens when I click buttons**
   - Make sure JavaScript is enabled
   - Check browser console for errors
   - Verify you're using http:// not file:///

2. **Styles don't load**
   - Clear browser cache
   - Hard refresh: Ctrl + Shift + R
   - Check if css/style.css exists

3. **Chatbot doesn't respond**
   - Open browser console (F12)
   - Check for JavaScript errors
   - Verify js/retail-chatbot.js is loaded

---

## 🎉 You're All Set!

Now you can run the chatbot project anytime you want!

**Simple 3-Step Process:**
1. Open terminal
2. Run: `npx -y http-server -p 8000`
3. Open: http://localhost:8000

**Enjoy your AI-powered chatbot! 🤖✨**

---

*Last Updated: January 2026*
*For support, check the documentation files in the project folder*
