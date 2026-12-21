# Cipher AI --- Desktop Cryptography Workstation with AI Copilot

Cipher AI is a desktop application that brings common file-encryption
and cryptography tasks into one place. It provides separate workspaces
for AES, RSA, legacy DES demonstrations, hashing, and an AI-powered
cryptography assistant.

I built this project to make cryptographic operations easier to perform
through a graphical interface, while keeping the core encryption and
decryption work local to the machine.

## What problem does it solve?

Working with encryption tools often involves running commands, managing
key files, remembering algorithm settings, and handling errors manually.
Cipher AI puts these workflows behind a desktop interface.

The application helps users: - Generate and manage cryptographic keys. -
Encrypt and decrypt files. - Check file integrity using hashes and
HMAC. - Learn about cryptography through an integrated AI assistant. -
Track operations through an activity dashboard.

## Main Features

### 1. AES File Encryption

The AES workspace supports: - AES-128, AES-192, and AES-256 keys. -
AES-GCM for authenticated encryption and tamper detection. - AES-CBC
with PKCS#7 padding for compatibility and learning. - File encryption
and decryption using a graphical workflow.

AES-GCM is the default authenticated mode. It helps detect changes to
encrypted data during decryption.

### 2. RSA Key Management and Hybrid Encryption

The RSA workspace supports: - 2048-bit, 3072-bit, and 4096-bit key
pairs. - Passphrase-protected private-key export in PKCS#8 PEM format. -
RSA-OAEP using SHA-256. - Hybrid file encryption using RSA-OAEP together
with AES-256-GCM.

RSA is not used to encrypt large files directly. Instead, the
application uses it as part of a hybrid approach: RSA protects the
encryption key, while AES encrypts the file contents.

### 3. DES and Triple DES --- Learning and Legacy Support

The application also includes Double DES and Triple DES cascade
implementations.

These workspaces are intended for legacy compatibility demonstrations
and understanding older cryptographic designs. DES-based algorithms are
outdated and should not be selected for protecting new or sensitive
data.

### 4. Hashing and HMAC

The hashing utilities support SHA-256, SHA-512, SHA-3, and BLAKE2. HMAC
is also available for keyed message authentication.

These tools can be used to calculate file digests and verify whether
data has changed.

### 5. AI Cryptography Assistant

Cipher AI integrates the Google Gemini API as an optional AI assistant.
It has two main modes:

-   **Workstation mode:** Interprets supported requests for local
    operations, such as key generation or file encryption. The
    application validates the required parameters before dispatching an
    operation.
-   **Chat mode:** Answers conceptual and educational questions about
    cryptography, including encryption algorithms, protocols,
    elliptic-curve cryptography, post-quantum cryptography, and
    cryptanalysis.

The AI assistant does not replace the cryptographic implementation.
Local cryptographic operations are performed by the application's Python
services.

### 6. Desktop Interface and Activity Tracking

The PySide6 interface includes: - A dashboard with operation statistics
and recent activity. - Dedicated AES, RSA, DES, and AI assistant
workspaces. - Dark, light, and cyberpunk themes. - Background task
execution so longer operations do not block the interface. - Automatic
output-path handling to reduce accidental file overwrites.

## Technology Stack

  Technology          How it is used
  ------------------- -------------------------------------------
  Python 3.12         Main application language
  PySide6 / Qt6       Desktop graphical interface
  `cryptography`      Cryptographic operations and key handling
  OpenSSL             Cryptographic backend used by the library
  Google Gemini API   Optional AI assistant
  `unittest`          Automated tests

## How the Application Works

The project is organized into layers:

1.  **GUI layer (`gui/`)** --- Displays the dashboard and individual
    cryptography workspaces.
2.  **AI layer (`ai/`)** --- Handles assistant conversations, response
    parsing, request routing, and supported workstation actions.
3.  **Core layer (`core/`)** --- Contains shared settings, path
    handling, and input validation.
4.  **Crypto layer (`crypto/`)** --- Implements the AES, RSA, DES,
    Triple DES, and hashing services.

When a user starts a cryptographic task, the GUI passes it to the
relevant service. Longer operations run in background workers, and the
result is returned to the interface. For AI-assisted actions, the
dispatcher checks the request and its required parameters before calling
a supported local tool.

## Security and Reliability Considerations

The application includes several safeguards: - RSA private keys are
exported with passphrase protection. - AES-GCM detects ciphertext or
authentication-tag modification. - IVs and nonces are checked for the
expected byte length. - Output paths are adjusted when a file with the
same name already exists. - Background task results are sent back to the
Qt interface using queued signals. - AI-generated workstation requests
are validated before execution.

**Important:** This is an educational and engineering project, not a
certified security product. Use modern authenticated encryption such as
AES-GCM for new file-encryption workflows. DES and Triple DES are
included for learning or legacy purposes, not as recommendations for new
deployments. Keep backups of important files and protect encryption keys
and passphrases.

## Installation

### Requirements

-   Python 3.10 or later
-   Git
-   The dependencies listed in `requirements.txt`

### 1. Clone the repository

``` bash
git clone https://github.com/your-username/CipherAI.git
cd CipherAI
```

Replace the repository URL with the URL of your GitHub repository.

### 2. Create and activate a virtual environment

**Windows PowerShell**

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

## Configure the AI Assistant

The AI assistant requires a Google Gemini API key. Set it as an
environment variable before starting the application.

**Windows PowerShell**

``` powershell
$env:GEMINI_API_KEY="your-api-key-here"
```

**Windows Command Prompt**

``` cmd
set GEMINI_API_KEY=your-api-key-here
```

**Linux / macOS**

``` bash
export GEMINI_API_KEY="your-api-key-here"
```

The core AES, RSA, DES, Triple DES, and hashing workspaces run locally
and do not require the Gemini API key.

## Run the Application

``` bash
python app.py
```

## Run the Tests

The project includes 78 automated tests covering cryptographic
functionality, validation, AI request handling, GUI behavior, and
integration flows.

On Windows PowerShell, run:

``` powershell
$env:PYTHONPATH=".;.venv/Lib/site-packages"
python -m unittest discover tests
```

## Project Structure

``` text
CipherAI/
├── ai/                 # AI assistant, dispatcher, parser, and tools
├── core/               # Settings, path utilities, and validators
├── crypto/             # AES, RSA, DES, Triple DES, hashing services
├── gui/                # Main window, widgets, themes, and workspaces
├── storage/            # Generated keys and encrypted/decrypted files
├── tests/              # Automated unit and integration tests
├── app.py              # Application entry point
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## How I Would Explain This Project in an Interview

"Cipher AI is a Python-based desktop cryptography application that I
developed using PySide6. The main idea was to bring different
file-security operations into one graphical application instead of
making users run separate commands.

It has dedicated workspaces for AES encryption, RSA key management,
hybrid file encryption, hashing, and legacy DES demonstrations. I also
integrated a Gemini-powered assistant. It can answer cryptography
questions and help trigger a limited set of supported local operations
after the application validates the request.

For the architecture, I separated the GUI, cryptographic services, core
utilities, and AI logic. I used background workers for longer operations
so the interface stays responsive. I also added validation for IVs and
nonces, passphrase protection for RSA private keys, and safer
output-path handling.

Overall, this project helped me work with Python desktop development,
cryptographic libraries, API integration, input validation, threading,
and software testing."

------------------------------------------------------------------------

## License and Intended Use

This project is intended for educational, research, and cybersecurity
engineering purposes. Review the implementation and security
requirements carefully before using it with sensitive data.
