# KeyLogger — Windows Keyboard Event Logging PoC

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Packaging-Nuitka-00A67D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Educational%20PoC-orange?style=for-the-badge" />
</p>

A Python-based Windows keyboard event logging proof of concept, packaged as a standalone executable using **Nuitka**.

Developed to explore keyboard event handling, timestamped logging, Python executable compilation, and endpoint security considerations.

> **Security notice:** Educational use only. Test exclusively on systems you own or have explicit permission to assess. Do not use this software for covert monitoring, credential collection, or unauthorized surveillance.

---

## Overview

| Attribute | Details |
|---|---|
| Project | KeyLogger |
| Language | Python |
| Platform | Windows 10 / 11 |
| Packaging | Nuitka |
| Output | Timestamped text log |
| Category | Security Research / Endpoint Monitoring |

## Features

- Python-based keyboard event capture PoC.
- Timestamped event logging.
- Standalone executable packaging using Nuitka.
- Windows 10 and Windows 11 compatibility, as described in the original project.
- Demonstrates how endpoint monitoring tools can detect potentially suspicious input-capture behavior.

## Architecture

```mermaid
flowchart TD
    A["Windows Environment"] --> B["Keyboard Event Source"]
    B --> C["Python Event Handler"]
    C --> D["Timestamp Generation"]
    D --> E["Local Log Output"]
    E --> F["Authorized Analysis"]

    style A fill:#172B3A,color:#fff
    style C fill:#174B3A,color:#fff
    style F fill:#174B3A,color:#fff
```

## Project Workflow

```mermaid
flowchart LR
    A["Python Source"] --> B["Nuitka Compilation"]
    B --> C["Standalone Executable"]
    C --> D["Controlled Test Environment"]
    D --> E["Event Logging"]
    E --> F["Log Analysis"]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Nuitka | Python-to-executable compilation |
| Windows 10/11 | Target environment |
| Timestamped logging | Event recording |

## Project Structure

```text
KeyLogger/
│
├── README.md
├── main.py
├── main.exe
└── log.txt
```

*The structure above reflects the files described in the original project. Update it if your repository contains additional source files.*

## Screenshots

Add screenshots of the project running in an isolated, authorized test environment.

| Application | Event Log |
|---|---|
| `![Application Screenshot](screenshots/application.png)` | `![Log Screenshot](screenshots/log-output.png)` |

## Security Considerations

- Use only in an isolated, authorized testing environment.
- Do not collect passwords, authentication tokens, or private communications.
- Make monitoring visible and obtain explicit user consent.
- Keep captured data local, protected, and subject to deletion.
- Never distribute or execute the tool on systems without authorization.

## Author

**Aditya Pandey**

Cybersecurity | SOC Operations | Digital Forensics & Incident Response

[GitHub](https://github.com/PaperHead01) · [LinkedIn](https://www.linkedin.com/in/adityapandey0805/)

---

<p align="center">
  <i>Understanding how systems capture events is part of understanding how to defend them.</i>
</p>
