# Secure Edge-to-Cloud Data Transmission

A complete implementation of a **secure data transmission system** between IoT edge devices and a central cloud server using **RSA encryption**, **digital signatures**, and **secure key management**.

---

## 🚀 Project Overview

This project demonstrates how an edge device encrypts sensitive data using RSA public-key cryptography and sends it securely to a cloud server. The server then decrypts the received data using its private key.

It includes:

* RSA key generation (public/private keys)
* Secure edge device script
* Cloud server decryption script
* Encrypted sample data (.bin files)
* Requirements file
* ZIP file containing all project data

---

## 📁 Project Structure

```
secure-data-transmission-edge/
│
├── cloud_server.py
├── edge_device.py
├── generate_keys.py
├── encrypted_data.bin
├── encrypted_data_device1.bin
├── encrypted_data_device2.bin
├── encrypted_data_device3.bin
├── encrypted_data_device4.bin
├── encrypted_data_device5.bin
│
├── private_key.pem
├── public_key.pem
│
├── README.md   <- You are here
├── requirements.txt
└── secure-edge-data.zip
```

---

## 🔐 How It Works

### **1️⃣ Generate RSA Keys**

Run:

```
python generate_keys.py
```

This creates:

* `public_key.pem`
* `private_key.pem`

### **2️⃣ Encrypt Data on Edge Device**

```
python edge_device.py
```

This loads the public key and encrypts sample sensor data.

### **3️⃣ Decrypt Data on Cloud Server**

```
python cloud_server.py
```

This loads the private key and decrypts the encrypted binary file.

---

## 📦 Installation

```
pip install -r requirements.txt
```

---

## 🛠 Technologies Used

* Python 3
* RSA Public/Private Cryptography
* Cryptography Library
* Secure Binary File Handling

---

## 📌 Author

**Thakur Shivamkumar Rajesh (James-cyber101)**
Project uploaded on GitHub as part of secure edge-to-cloud communication learning and implementation.

---

## ⭐ If you like this project

Star the repository and share it with others!

---

Need improvements, diagrams, or badges for your README? Just tell me **"upgrade readme"**!
