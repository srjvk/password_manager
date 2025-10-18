# Password Manager

A simple command-line password manager built with Python that uses encryption to securely store passwords.

## Features

- Encrypt passwords using Fernet encryption
- Add new passwords
- View existing passwords
- Secure master password protection

## Requirements

- Python 3.x
- cryptography library

## Installation

1. Install the required dependencies:
```bash
pip install cryptography
```

2. Generate an encryption key (uncomment the `write_key()` function in the code and run it once)

## Usage

Run the password manager:
```bash
python password_manager.py
```

The program will prompt you for a master password and then allow you to:
- Add new passwords
- View existing passwords
- Quit the program

## Security Note

This is a basic password manager for educational purposes. For production use, consider using established password managers with additional security features.

## Files

- `password_manager.py` - Main application
- `key.key` - Encryption key (generated automatically)
- `passwords.txt` - Encrypted password storage (generated automatically)
