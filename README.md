# 🛡️ Basic Antivirus Simulation (Python)

## 📌 Project Overview

This project is a **basic antivirus simulation** developed in **Python** that demonstrates how **signature-based malware detection** works.

The program scans files inside a folder, generates a **hash value (digital fingerprint)** for each file, and compares it with a database of **known malware signatures**.
If a match is found, the file is marked as **malicious** and automatically moved to a **quarantine folder**.

This project is created for **educational purposes** to understand the fundamental concepts used in antivirus software.

---

## ⚙️ Technologies Used

* Python 3
* hashlib (for hashing)
* os (file system operations)
* shutil (file movement)

No external libraries are required.

---

## 📂 Project Structure

```
AntivirusProject
│
├── scanner.py        # Main antivirus scanning program
├── signatures.txt    # Database of malware signatures (hash values)
├── test_files/       # Folder containing files to scan
└── quarantine/       # Infected files moved here
```

---

## 🚀 How It Works

1. The program scans files inside the **test_files** folder.
2. It generates an **MD5 hash** for each file.
3. The hash is compared with entries inside **signatures.txt**.
4. If a match is found:

   * The file is flagged as **malware**
   * The file is moved to the **quarantine folder**

---

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```
https://github.com/shreya-bit-bit/Basic-Antivirus-Simulation.git
cd AntivirusProject
```

### Step 2: Run the Scanner

```
python3 scanner.py
```

---

## 🧪 Example Output

```
Scanning: clean_doc.txt
File is safe

Scanning: virus.exe
Malware detected: virus.exe
Moved to quarantine
```

---

## 📊 Features

* Signature-based malware detection
* Automatic quarantine of infected files
* Simple file hashing mechanism
* No external dependencies
* Easy to run on Linux or Windows

---

## ⚠️ Disclaimer

This project is intended for **educational and demonstration purposes only**.
It does not provide real antivirus protection unless real malware signatures are added.

---

## 👩‍💻 Author

Shreya Gangurde
Information Technology Student
