# QR Secure
### A Web-Based Intelligent QR Code Scanner with Real-Time Phishing Detection and Safe Link Verification

QR Secure is a web-based cybersecurity application designed to help users identify potentially malicious or suspicious URLs embedded in QR codes before navigating to them.

The application follows a **Scan → Decode → Analyse → Review → Decide** workflow, allowing users to inspect a QR code's destination and assess its potential risk before opening the link.

## 1. Project Overview

QR codes are widely used for payments, websites, authentication, advertisements, and information sharing. However, attackers can misuse them to distribute phishing links and redirect users to fraudulent websites.

QR Secure aims to reduce this risk by providing a security-checking layer between QR code scanning and website navigation.

**Project objective:** Build an accessible, responsive QR scanning application that analyses decoded URLs and provides understandable risk assessments before users decide whether to proceed.

## 2. Key Objectives

- Decode QR codes using a device camera or uploaded image.
- Extract and inspect the destination URL before navigation.
- Identify suspicious URL patterns and possible brand impersonation.
- Integrate threat-intelligence checks where available.
- Classify results into three risk categories.
- Provide clear explanations for security findings.
- Maintain privacy-conscious QR decoding and scan-history handling.
- Prevent automatic navigation to decoded destinations.

## 3. Application Workflow

1. **Scan:** Scan a QR code using the device camera or upload an image.
2. **Decode:** Extract the QR code content locally in the browser.
3. **Preview:** Display the decoded content and destination before analysis.
4. **Analyse:** Submit the URL for security assessment.
5. **Review:** Display the risk classification, score, and relevant findings.
6. **Decide:** Let the user make an informed navigation decision according to the risk level.

## 4. Risk Classification

| Classification | Meaning | Application behaviour |
|---|---|---|
| Low Risk | No known threats or strong warning signs were detected. | Explicit user confirmation required before opening. |
| Suspicious | Warning signs or uncertain security findings are present. | Display a warning and require acknowledgement. |
| Malicious | Strong evidence of a malicious destination is detected. | Block navigation through the normal application flow. |

**Important:** HTTPS alone does not establish that a website is legitimate. A low-risk result is an assessment, not a guarantee of safety.

## 5. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, TypeScript |
| Styling | Tailwind CSS v4 |
| Icons | Lucide React |
| QR decoding | Browser-side QR decoding libraries |
| Backend | Python, FastAPI |
| Data validation | Pydantic |
| Security analysis | Independent Python security engine |
| HTTP requests | HTTPX |
| Domain processing | tldextract |
| Fuzzy matching | RapidFuzz |
| Database | SQLite |
| Testing | Pytest |
| Version control | Git and GitHub |

The project uses a separate Python security engine to keep security-analysis logic independent of the FastAPI application layer.

## 6. System Architecture

```text
User
  |
  v
React Web Application
  |
  +---- Camera Scanner
  |
  +---- QR Image Upload
  |
  v
Browser-side QR Decoding
  |
  v
Decoded Content / URL Preview
  |
  v
FastAPI Backend
  |
  v
Independent Security Engine
  |
  +---- URL Parsing and Normalisation
  +---- Domain and URL Heuristics
  +---- Brand Impersonation Checks
  +---- TLS Checks
  +---- Threat Intelligence
  |
  v
Risk Assessment
  |
  v
Result Display and User Decision
  |
  v
SQLite Scan History
```

## 7. Privacy and Security Principles

- QR images are decoded locally in the browser.
- The backend receives the extracted URL for analysis rather than the camera image.
- Decoded URLs are not opened automatically.
- Risk assessments are presented before navigation.
- Malicious destinations remain blocked through the normal application flow.
- Unknown or unavailable security checks must not be represented as successful checks.
- Sensitive configuration values should be stored in environment variables.
- Scan-history handling should remain privacy-conscious.

## 8. User Interface Improvement Plan

The next development phase focuses on a professional, light-themed, mobile-first scanner experience.

### Design direction

| UI Element | Design Colour |
|---|---|
| Main background | `#F8FAFC` |
| Cards | `#FFFFFF` |
| Primary text | `#172033` |
| Secondary text | `#64748B` |
| Brand green | `#16A36A` |
| Low-risk status | `#15803D` |
| Suspicious status | `#D97706` |
| Malicious status | `#DC2626` |
| Borders | `#E2E8F0` |

### Planned improvements

- Scanner-focused homepage with clear scan and upload actions.
- Improved camera preview and scanning controls.
- Clear decoded-content preview before verification.
- Better visual distinction between risk classifications.
- Improved security-check explanations and unavailable-check states.
- Responsive history page and simplified navigation.
- Consistent light theme and accessible layouts across devices.

These improvements will be documented as completed only after implementation and validation.

## 9. Testing and Evaluation

The application will be validated through:

- Backend unit and integration tests.
- Frontend production-build checks.
- QR decoding tests using different images and conditions.
- Safe, suspicious, and malicious URL test cases.
- Camera permission and image-upload tests.
- Mobile and desktop compatibility checks.
- Navigation-safety and privacy checks.
- Detection evaluation using labelled test data.

Evaluation results, including precision, recall, false-positive rate, false-negative rate, and decoding success, will be documented after final validation.

## 10. Project Development Status

The project is being developed in stages.

| Area | Status |
|---|---|
| Initial development environment | Prepared |
| Frontend and backend architecture | Established |
| QR scanning and decoding workflow | Under development and validation |
| Security analysis | Under development and validation |
| Light-theme UI upgrade | Planned / in progress |
| Cross-device validation | Pending final validation |
| Final deployment and documentation | Pending |

## 11. Weekly Progress Reports

| Week | Reporting Period | Report |
|---|---|---|
| Week 1 | 21–27 December 2026 | [Week 1 – Project Setup and Environment Configuration](weekly%20report/week1-report.md) |
| Week 2 | 28 December 2026 – 3 January 2027 | To be added |
| Week 3 | 4–10 January 2027 | To be added |
| Week 4 | 11–17 January 2027 | To be added |

## 12. Future Scope

Potential future extensions include:

- Native Android application using CameraX and ML Kit.
- Offline QR decoding and additional local checks.
- Integration with additional threat-intelligence sources.
- Improved evaluation using larger labelled datasets.
- Additional accessibility and usability improvements.

These are future possibilities and are not represented as completed functionality.

## 13. Project Disclaimer

QR Secure provides risk assessments to help users make more informed decisions when scanning QR codes. Detection results are indicative and cannot guarantee that a website is safe or that every phishing attempt will be identified.

**QR Secure – Scan QR codes. Check links. Decide safely.**


## Author

Surya Koundinya C, batch G41-AIML
