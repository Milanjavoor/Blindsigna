# Blind Signature-Based Anonymous Token System

A privacy-focused digital token system built with Python, FastAPI, RSA blind signatures, and SQLite. The project explores how blind-signature cryptography can reduce the link between digital token issuance and redemption.

## Overview

Traditional digital signature systems allow the signer to see the message being signed. This can create privacy concerns when a user requests a digital token and later uses it.

This project explores **RSA Blind Signatures**, following the protocol specified in [RFC 9474](https://www.rfc-editor.org/rfc/rfc9474).

The system allows a client to blind a message before sending it to an issuer. The issuer signs the blinded message without directly seeing the original message. The client then removes the blinding factor and obtains a signature that can be verified later.

The application also includes a token redemption mechanism designed to prevent the same token from being redeemed more than once.

## Key Features

- RSA-based blind-signature protocol exploration.
- Public and private key generation.
- Client-side message blinding concept.
- Blind-signing API endpoint.
- Signature verification using the issuer's public key.
- SQLite-based token redemption records.
- Duplicate token redemption prevention.
- FastAPI backend.
- HTML, CSS, and JavaScript dashboard.
- API documentation through FastAPI Swagger UI.

## System Architecture

The project is organized into separate modules to keep the application maintainable and beginner-friendly.

```text
blind-token-system/
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── data/
│   ├── issuer_private.pem
│   ├── issuer_public.pem
│   └── tokens.db
│
├── app.py
├── crypto_protocol.py
├── token_service.py
├── database.py
├── config.py
├── requirements.txt
└── README.md
```

### Module Description

| File | Responsibility |
|---|---|
| `app.py` | FastAPI application and API endpoints |
| `crypto_protocol.py` | RSA blind-signature operations |
| `token_service.py` | Token issuance and redemption logic |
| `database.py` | SQLite database and redemption tracking |
| `config.py` | Application settings and cryptographic key configuration |
| `index.html` | Dashboard structure |
| `style.css` | Dashboard styling |
| `script.js` | Frontend interactions |

## Cryptographic Workflow

The project is based on the four primary operations defined by RFC 9474.

### 1. Prepare

The client prepares the original message for signing.

### 2. Blind

The client uses the issuer's public key and a randomly generated blinding factor to transform the prepared message.

The blinded message is sent to the issuer.

### 3. BlindSign

The issuer uses its private key to sign the blinded message without receiving the original message or the client's blinding factor.

### 4. Finalize

The client removes the blinding factor and obtains the final signature.

The resulting signature can be verified using the issuer's public key.

### Redemption

When the token is presented:

1. The backend receives the prepared message and signature.
2. The signature is verified using the issuer's public key.
3. The database checks whether the token has already been redeemed.
4. A valid, previously unused token is recorded as redeemed.
5. Repeated redemption attempts are rejected.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| RSA | Public-key cryptography |
| SHA-384 | Cryptographic hashing |
| RSA-PSS | Signature encoding and verification |
| SQLite | Token redemption storage |
| HTML | Frontend structure |
| CSS | Frontend design |
| JavaScript | Frontend interactions |
| Uvicorn | ASGI server |
| Cryptography | RSA key management and signature verification |

## Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip
- Visual Studio Code or another Python IDE
- A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/blind-token-system.git
```

Navigate into the project directory:

```bash
cd blind-token-system
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python -m uvicorn app:app --reload
```

The backend will start at:

```text
http://127.0.0.1:8000
```

### 5. Open the dashboard

Visit:

```text
http://127.0.0.1:8000/
```

### 6. Access API documentation

FastAPI automatically provides interactive API documentation.

```text
http://127.0.0.1:8000/docs
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Checks backend availability |
| GET | `/api/public-key` | Retrieves the issuer's public key |
| POST | `/api/issuance/blind-sign` | Signs a blinded message |
| POST | `/api/tokens/redeem` | Verifies and redeems a token |
| GET | `/api/metrics` | Retrieves redemption statistics |

### Example: Health Check

Request:

```http
GET /api/health
```

Example response:

```json
{
    "status": "running",
    "application": "BlindToken",
    "version": "1.0.0"
}
```

## Security Considerations

Blind signatures help reduce the direct cryptographic link between token issuance and redemption. However, they do not guarantee complete anonymity.

Potential privacy risks include:

- IP address tracking.
- Request timestamps and timing correlation.
- Browser fingerprinting.
- Issuer and verifier collusion.
- Insecure private-key storage.
- Incorrect cryptographic implementation.

The project uses a development-oriented key-storage configuration and should not be deployed as a production financial or identity system without further security work.

The issuer's private key must never be exposed to the frontend or committed to version control.

## Current Development Status

This repository is an educational cryptography project.

Implemented components include:

- FastAPI backend structure.
- RSA development key generation.
- Blind-signature operation code.
- SQLite redemption database.
- Duplicate redemption checks.
- Frontend dashboard.

Further work is required to complete and validate the end-to-end implementation.

Planned improvements:

- Browser-side cryptographic client implementation.
- Official RFC 9474 test-vector validation.
- Integration testing with an independent RFC-compatible implementation.
- Secure private-key storage.
- Stronger input validation and rate limiting.
- Automated unit and integration tests.
- Production-grade cryptographic hardening.
- Improved metadata privacy.

**Important:** The current cryptographic code is an educational implementation and has not undergone an independent security audit. Do not use it for real payments, production authentication, or sensitive credentials.

## Learning Objectives

This project demonstrates practical concepts in:

- Public-key cryptography.
- RSA mathematical operations.
- Digital signatures.
- Blind-signature protocols.
- Hash functions.
- Modular arithmetic.
- API development.
- Database management.
- Privacy-preserving system design.

## References

1. [RFC 9474 — RSA Blind Signatures](https://www.rfc-editor.org/rfc/rfc9474)
2. [Python Cryptography Documentation](https://cryptography.io/en/latest/)
3. [FastAPI Documentation](https://fastapi.tiangolo.com/)
4. [SQLite Documentation](https://www.sqlite.org/docs.html)
5. [Pytest Documentation](https://docs.pytest.org/)

## Author

Milan Javoor

Developed as an educational project exploring privacy-preserving cryptographic systems and RSA blind signatures.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
