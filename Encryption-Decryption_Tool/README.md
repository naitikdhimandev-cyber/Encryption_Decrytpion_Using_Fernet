# Encryption-Decryption Tool

A simple and secure web-based tool for encrypting and decrypting text using Fernet (symmetric key encryption). Built with Python, Flask, and the cryptography library.

## Features

- **Encrypt Text**: Securely encrypt plain text using a generated Fernet key.
- **Decrypt Text**: Decrypt previously encrypted text with the corresponding key.
- **Web Interface**: User-friendly web UI for easy interaction.
- **Error Handling**: Displays errors for invalid inputs or decryption failures.
- **Key Management**: Automatically generates and saves a symmetric key if not present.

## Tech Stack

- **Language**: Python
- **Framework**: Flask
- **Encryption Library**: cryptography.fernet
- **Frontend**: HTML, CSS (with JetBrains Mono font)

## Prerequisites

- Python 3.x installed on your system.
- Pip package manager.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Naitik615/Encryption-Decryption_Tool.git
   cd Encryption-Decryption_Tool
   ```

2. Install the required dependencies:
   ```bash
   pip install flask cryptography
   ```

3. Run the application:
   ```bash
   python app.py
   ```

4. Open your browser and go to `http://127.0.0.1:5000/` to access the tool.

## Usage

1. **Encryption**:
   - Enter your plain text in the input field.
   - Click the "Encrypt" button.
   - The encrypted text will be displayed.

2. **Decryption**:
   - Enter the encrypted text in the input field.
   - Click the "Decrypt" button.
   - The decrypted text will be displayed (if the key matches).

Note: The encryption key is stored in `test.key` in the project directory. Ensure this file is kept secure.

## How It Works

1. A symmetric key is generated using Fernet and saved to `test.key` (if it doesn't exist).
2. For encryption: The input text is encoded and encrypted using the Fernet cipher.
3. For decryption: The encrypted text is decrypted using the same key and decoded back to plain text.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
