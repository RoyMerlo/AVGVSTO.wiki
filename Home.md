Welcome to the AVGVSTO wiki!

# AVGVSTO USB

**AVGVSTO USB** is a secure and user-friendly encryption/decryption tool developed by Roy Merlo & RPX.  
It uses AES-GCM encryption for strong data protection and includes features such as secure file deletion and USB protection.

---

## Table of Contents

- [Overview](#overview)  
- [Features](#features)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Password Protection](#password-protection)  
- [Secure File Deletion](#secure-file-deletion)  
- [USB Protection](#usb-protection)  
- [Troubleshooting](#troubleshooting)  
- [Contributing](#contributing)  
- [License](#license)  
- [Contact and More Info](#contact-and-more-info)

---

## Overview

AVGVSTO USB provides a straightforward GUI application that enables you to encrypt and decrypt files securely using AES-GCM.  
The application ensures that original files are securely wiped after encryption or decryption, minimizing the risk of data leakage.  
Additionally, it supports protection mechanisms related to USB devices.

---

## Features

- AES-GCM encryption and decryption with strong cryptography  
- Secure deletion (wiping) of original files after operations  
- GUI built with PyQt5 for ease of use  
- Password-based encryption with 3 attempts for password input  
- Progress bar to track ongoing encryption/decryption  
- Clear user notifications and error handling  
- Official website and updates: [https://roymerlo.github.io/AVGVSTO-SITE/#home](https://roymerlo.github.io/AVGVSTO-SITE/#home)  

---

## Installation

### Prerequisites

- Python 3.7+  
- pip (Python package installer)  

### Required Python Packages

- PyQt5  
- cryptography  

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/RoyMerlo/AVGVSTO-USB.git
   cd AVGVSTO-USB

pip install -r requirements.txt

python avgvsto.py

Usage
Encrypting Files

    Launch AVGVSTO USB application.

    Click Select File and choose the file to encrypt.

    Enter a strong password when prompted.

    Click Encrypt to start encryption.

    The original file will be securely deleted after successful encryption.

    The encrypted file will have an .avgvsto extension appended.

Decrypting Files

    Launch AVGVSTO USB application.

    Click Select File and choose the .avgvsto encrypted file.

    Enter the correct password.

    Click Decrypt to start decryption.

    After successful decryption, the encrypted file will be securely deleted.

Password Protection

    You have 3 attempts to enter the correct password when decrypting files.

    After 3 failed attempts, the application will exit automatically to protect your data.

    Choose a strong, memorable password to ensure security.

Secure File Deletion

AVGVSTO USB permanently deletes original files after encryption or decryption by overwriting their contents before removal.
This helps prevent recovery of sensitive data from disk.
USB Protection

The application includes features designed to detect and manage USB device interactions, enhancing security when working with external drives.
Troubleshooting

    Wrong password errors: Verify your password carefully. Remember that after 3 failed attempts, the program exits.

    Missing dependencies: Ensure PyQt5 and cryptography libraries are installed (pip install -r requirements.txt).

    File not found: Make sure the file path is correct and you have appropriate permissions.

    Operation freezes: Check for adequate disk space and close other heavy programs.

Contributing

Contributions are welcome! If you want to contribute:

    Fork the repository.

    Create a new branch for your feature or bugfix.

    Commit your changes with clear messages.

    Submit a pull request for review.

Please follow the coding style and maintain clear documentation.
License

This project is licensed under the GNU General Public License (GPL).
See the LICENSE file for details or visit:
https://www.gnu.org/licenses/gpl-3.0.en.html
Contact and More Info

    Author: Roy Merlo

    GitHub: https://github.com/RoyMerlo

    Official Website: https://roymerlo.github.io/AVGVSTO-SITE/#home

Feel free to open issues or contact via GitHub for support or questions.

Thank you for using AVGVSTO USB!
Developed by Roy Merlo & RPX

