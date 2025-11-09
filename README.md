# 🖥️ System Monitor Tool (C++)

A lightweight **System Monitor Tool** built in **C++** that displays real-time **CPU and memory usage**, lists **running processes**, and allows users to **terminate processes** directly from the terminal.

---

## 🚀 Features
- 📊 Real-time CPU and Memory usage monitoring  
- 📋 Displays top 10 running processes  
- 💀 Option to terminate a process by PID  
- 🔄 Auto-refresh every 3 seconds  
- 🧩 Works on Linux systems using the `/proc` filesystem  

---

## 🧠 How It Works
- The tool reads system statistics from `/proc/stat` and `/proc/meminfo`.
- It gathers process details from `/proc/[pid]/status`.
- CPU usage is calculated based on time differences between active and idle cycles.
- Processes are sorted by CPU usage for easy visibility.

---

## ⚙️ Requirements
- **Operating System:** Linux (Ubuntu, Debian, Fedora, etc.)  
- **Compiler:** `g++` (C++11 or higher)

---

## 🛠️ Installation & Usage

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/System-Monitor-Tool.git
cd System-Monitor-Tool
