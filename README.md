# 🕵️‍♂️ Custom Log Analyzer with Python

A powerful yet simple **Log Analysis and Visualization Tool** built using **Python** and **Flask**.  
This project parses real-world system logs, detects suspicious patterns (like failed logins or PowerShell abuse),  
and displays results in an **interactive dashboard** — similar to a mini SOC (Security Operations Center).

---

## 🚀 Features

✅ Parse and analyze raw log files (`system.log`)  
✅ Detect failed logins, suspicious IPs, event log clearings, and privilege escalations  
✅ Auto-generate reports in **CSV** and **JSON** formats  
✅ Generate a **visual detection chart (PNG)**  
✅ Web-based dashboard built with **Flask**  
✅ Simple and beginner-friendly Python architecture  

---

## 🧠 Project Structure

custom-log-analyzer/
├── logs/
│ └── system.log
├── results/
│ ├── report.json
│ ├── report.csv
│ └── detection_chart.png
├── src/
│ ├── app.py
│ ├── log_analyzer.py
│ └── templates/
│ └── dashboard.html
├── static/
│ └── detection_chart.png
├── requirements.txt
└── README.md

---

## How to Run (Kali linux or Windows)

### Step 1 - Clone or extract the project 

''' bash
cd ~/projects
unzip custom-log-analyzer.zip
cd custom-log-analyzer

### Step 2 - Set up Virtual environment 

python3 -m venv venv
source venv/bin/activate     # (on Linux/macOS)
venv\Scripts\activate        # (on Windows)

### Step 3 - Install dependencies 

pip install -r requirements.txt

### Step 4 - Run the analyzer

python src/log_analyzer.py
Reports will be saved in the results/ folder.

### Step 5 - Start the Dashboard 

python src/app.py
Then open the dashboard in your browser at:
👉 http://127.0.0.1:5000 or http://<your-IP>:5000

## Sample output (Terminal)

=== Log Summary ===
Total log entries: 200
Failed logins: 28
Successful logins: 12
Flagged IPs (>=3 attempts):
 - 192.168.1.45 : 7 attempts
PowerShell encoded commands: 4
Event log clearing events: 3
New admin accounts: 2
Executions from temp folders: 5

---

##🖥 Dashboard Preview

The Flask web interface displays:

Summary metrics
Charts of suspicious activity
Log event timeline

![Dashboard Screenshot](static/dashboard.png)

---

🧩 Technologies Used

Python 3
Flask
Matplotlib
JSON / CSV
Virtual Environments
Linux (Kali / Ubuntu)

---

👨‍💻 Author

Pathan Mohammed Mujahid khan (Spydy)
Beginner Cybersecurity Enthusiast | SOC Analyst Learner

---

📜 License

This project is open-source under the MIT License — feel free to modify and use it for learning.
