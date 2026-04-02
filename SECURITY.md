# Security Policy – MyBike Smartkey

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 2.0.x   | ✅ Supported       |
| < 2.0   | ❌ Not Supported   |

## Reporting a Vulnerability

If you discover a security vulnerability in MyBike Smartkey, **please DO NOT open a public issue.**

Instead, report it responsibly by sending an email to:

📧 **security@mybike.app**

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Your contact information (optional)

We will acknowledge your report within **48 hours** and provide a detailed response within **5 business days**.

## Security Measures

- All BLE communication is encrypted using standard link-layer encryption
- Authentication keys are stored in platform-secure storage (Keychain / Keystore)
- No proprietary encryption algorithms are used
- The application does not transmit data to remote servers
