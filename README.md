## Week 1: Project Setup and Environment Configuration

**Reporting Period:** 21 December 2026 – 27 December 2026

### 1. Weekly Objective

The main objective of Week 1 was to establish the development environment, install the required software and dependencies, prepare the project repository and understand the initial technical requirements for QR Secure.

### 2. Project Introduction

QR Secure is a web-based QR code scanner designed to identify potentially malicious and phishing-related URLs before users open them.

The initial phase focused on understanding the project requirements, identifying the required technologies and preparing the development environment.

### 3. Software and Tools Setup

The following development tools and technologies were selected and configured:

| Tool / Technology | Purpose |
|---|---|
| Visual Studio Code | Code editor and development environment |
| Python 3.12 | Backend development |
| Node.js and npm | Frontend development and package management |
| Git | Version control |
| GitHub | Source-code management |
| Homebrew | macOS package management |
| FastAPI | Backend framework |
| React and Vite | Frontend development |
| SQLite | Database |
| Pytest | Backend testing |

### 4. Development Environment Configuration

The initial environment setup included:

- Checked the development environment on macOS.
- Installed and configured the required development tools.
- Prepared the Python virtual environment for backend dependencies.
- Configured the Node.js and npm environment for frontend development.
- Prepared separate frontend and backend project directories.
- Installed the initial project dependencies.
- Configured Git for version control.
- Connected the local project workflow with the GitHub repository.

### 5. Initial Project Structure

The project repository was organised into separate frontend, backend and documentation sections.

```text
qr-secure/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   ├── engine/
│   ├── tests/
│   └── requirements.txt
│
├── docs/
│   └── results/
│
├── .gitignore
└── README.md
```

This structure separates the user interface, backend API, security-analysis logic, testing and project documentation.

### 6. Technology and Architecture Study

Initial research and planning were carried out to understand:

- QR code scanning and decoding.
- Browser-based camera access.
- Frontend and backend communication.
- URL validation and phishing detection concepts.
- Risk-based classification of URLs.
- Database requirements for scan history.
- Privacy considerations during QR scanning.

The proposed architecture uses a React frontend, FastAPI backend and a separate Python security engine.

### 7. Initial Validation and Testing

Basic environment and project setup checks were carried out.

| Validation | Purpose |
|---|---|
| Python version check | Confirm Python installation |
| Node.js version check | Confirm Node.js installation |
| npm version check | Confirm package manager availability |
| Virtual environment check | Verify backend environment setup |
| Dependency installation | Check required packages |
| Frontend dependency check | Verify frontend package setup |
| Git status check | Verify repository tracking |
| Project structure check | Confirm directory organisation |

### 8. Challenges and Observations

| Area | Observation / Action |
|---|---|
| Development environment | Configured the required tools for macOS. |
| Python dependencies | Prepared an isolated virtual environment. |
| Frontend setup | Prepared the React and Vite development environment. |
| Project organisation | Separated frontend, backend and documentation. |
| Version control | Prepared Git and GitHub workflows. |

### 9. Week 1 Deliverables

- Initial development environment setup.
- Required software and tool installation.
- Python virtual environment preparation.
- Frontend and backend dependency setup.
- Initial repository folder organisation.
- Technology stack identification.
- Preliminary system architecture planning.
- Initial environment validation.

### 10. Plan for Week 2

- Begin and extend frontend implementation.
- Develop the browser-based QR scanning interface.
- Integrate QR code decoding.
- Implement QR image upload.
- Begin backend API development.
- Establish communication between the frontend and backend.
- Perform initial functional testing.

### 11. Conclusion

Week 1 focused on preparing the development environment and establishing the technical foundation for QR Secure. The required development tools, programming environments and project structure were prepared to support the upcoming implementation phases.

**Weekly Status:** Initial Setup and Environment Preparation – Completed / Development Ready.
