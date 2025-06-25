# AVGVSTO USB

**AVGVSTO USB** is a secure file encryption and decryption tool developed by Roy Merlo & RPX.  
It uses AES-GCM encryption for strong cryptographic protection and features a clean, user-friendly GUI built with **Tkinter**.  
The software ensures secure deletion of original files after operations, and includes USB protection mechanisms to enhance security during use.

---

## Table of Contents

- [Overview](#overview)  
- [Key Features](#key-features)  
- [Technical Details](#technical-details)  
- [Installation](#installation)  
- [Usage Guide](#usage-guide)  
- [Password Management](#password-management)  
- [Secure File Deletion](#secure-file-deletion)  
- [USB Protection](#usb-protection)  
- [Error Handling and Troubleshooting](#error-handling-and-troubleshooting)  
- [Contributing](#contributing)  
- [License](#license)  
- [Contact & More Information](#contact--more-information)

---

## Overview

AVGVSTO USB provides a straightforward way to securely encrypt and decrypt files using AES-GCM cryptography.  
The application uses a **Tkinter** graphical user interface to offer intuitive controls for selecting files, entering passwords, and monitoring progress.  
After encryption or decryption, original files are securely overwritten and deleted to prevent data recovery.  
Additional USB protection features are implemented to safeguard your data when working with removable media.

---

## Key Features

- **AES-GCM Encryption:** Provides authenticated encryption ensuring confidentiality and integrity.  
- **Tkinter GUI:** Lightweight and easy to use graphical interface.  
- **Secure File Deletion:** Files are overwritten multiple times before deletion to ensure data cannot be recovered.  
- **Password Protection:** User-entered password with 3 maximum attempts for decryption.  
- **Progress Indicators:** Visual progress bars to track encryption and decryption processes.  
- **USB Device Protection:** Mechanisms to detect and handle USB device interactions safely.  
- **Clear User Notifications:** Informative messages and error alerts.  
- **Cross-platform:** Works on Windows, Linux, and macOS (with Python and dependencies installed).  

---

## Technical Details

- **Programming Language:** Python 3.x  
- **GUI Framework:** Tkinter  
- **Cryptography Library:** `cryptography` package (AES-GCM mode)  
- **File Handling:** Secure overwrite before deletion to prevent recovery  
- **Password Attempts:** Limits decryption attempts to 3 tries before application exit  
- **File Extensions:** Encrypted files receive `.avgvsto` extension  

---

## Installation

### Prerequisites

- Python 3.7 or higher installed on your system  
- `pip` package manager available  

### Required Python Packages

Install dependencies via:

```bash
pip install cryptography

git clone https://github.com/RoyMerlo/AVGVSTO-USB.git
cd AVGVSTO-USB

Usage Guide
Running the Application

Run the main Python script: python avgvsto.py
Encrypting a File

    Click Select File and choose the file you want to encrypt.

    Enter a strong password when prompted.

    Click Encrypt.

    After successful encryption, the original file is securely deleted.

    The encrypted file is saved with the .avgvsto extension.

Decrypting a File

    Click Select File and choose a .avgvsto encrypted file.

    Enter the correct password (up to 3 attempts allowed).

    Click Decrypt.

    After successful decryption, the encrypted file is securely deleted.

Password Management

    Passwords are not stored anywhere by the application.

    You must remember your password to decrypt files.

    The application allows 3 attempts to enter the correct password during decryption; after the third failed attempt, it will exit automatically to protect your data.

    Use a strong, unique password combining letters, numbers, and symbols for best security.

Secure File Deletion

After encryption or decryption, the original file is securely deleted by:

    Overwriting the file content multiple times with random data.

    Removing the file from the filesystem.

This helps ensure that sensitive information cannot be recovered by standard recovery tools.
USB Protection

AVGVSTO USB includes basic USB protection features to:

    Detect USB device insertion/removal events during operation.

    Prevent accidental data leaks or unauthorized access through USB drives.

    Prompt the user with warnings or block operations if suspicious USB activity is detected.

Error Handling and Troubleshooting

    Incorrect Password: Displays a clear error and counts attempts. After 3 failures, the program exits.

    File Not Found: Ensure the file path is correct and the file exists.

    Missing Dependencies: Install missing packages via pip install cryptography.

    Permission Errors: Run the program with sufficient permissions to read/write files.

    Unexpected Crashes: Check Python version compatibility and update libraries if needed.

    Freezing or Unresponsive UI: Ensure your system meets minimum requirements and no other heavy tasks are blocking resources.

Contributing

Contributions and suggestions are welcome! To contribute:

    Fork the repository on GitHub.

    Create a new branch for your changes.

    Make your improvements or fixes with clear commit messages.

    Submit a pull request describing your changes.

Please follow the existing coding style and maintain code readability and documentation.
License

This project is licensed under the GNU General Public License (GPL).
See the LICENSE file for full details or visit:
https://www.gnu.org/licenses/gpl-3.0.en.html
Contact & More Information

    Author: Roy Merlo & RPX

    GitHub Profile: https://github.com/RoyMerlo

    Official Website & Documentation: https://roymerlo.github.io/AVGVSTO-SITE/#home

Feel free to open issues or submit feedback on GitHub.

Thank you for choosing AVGVSTO USB!
Developed with passion by Roy Merlo & RPX
