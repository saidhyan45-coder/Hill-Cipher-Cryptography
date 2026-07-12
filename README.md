# Hill Cipher Cryptography

## Overview

This project implements the Hill Cipher, a classical encryption algorithm that uses matrix multiplication and modular arithmetic to encrypt and decrypt text messages.

The project demonstrates the application of linear algebra concepts in cryptography and provides a simple command-line interface for encryption and decryption.

## Features

- Encrypt text using the Hill Cipher
- Decrypt encrypted messages
- Custom encryption key matrix
- Matrix validation
- Modular arithmetic (mod 26)
- Supports uppercase alphabetic characters

## Technologies Used

- Python 3
- NumPy

## Project Structure

Hill-Cipher-Cryptography/
│
├── main.py
├── encrypt.py
├── decrypt.py
├── matrix_utils.py
├── requirements.txt
├── README.md
└── LICENSE

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

## Example

Plain Text:
HELLO

Encrypted Text:
TFJIP

Decrypted Text:
HELLO

## Learning Outcomes

- Matrix multiplication
- Modular arithmetic
- Classical cryptography
- Python programming
- Linear algebra applications

## Future Improvements

- GUI using Tkinter
- Support for larger key matrices
- File encryption
- Password-protected encryption

## License

MIT License
