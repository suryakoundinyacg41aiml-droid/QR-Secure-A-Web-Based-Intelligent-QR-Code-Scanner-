# Week 2: Frontend QR Scanning, Backend API Development and Initial Integration

**Reporting Period:** 28 December 2026 – 3 January 2027

### 1. Weekly Objective

The main objective of Week 2 was to begin the implementation of QR Secure by developing the browser-based QR scanning interface, integrating QR code decoding and image upload functionality, developing the backend API and establishing communication between the frontend and backend.

### 2. Project Development Overview

QR Secure is a web-based QR code scanner designed to identify potentially malicious and phishing-related URLs before users open them.

Building on the environment and architecture preparation completed in Week 1, development activities during Week 2 focused on implementing the main scanning workflow:

**Scan → Decode → Extract URL → Analyse → Display Result**

The application was organised into frontend, backend API and security-analysis engine components.

### 3. Frontend Development

The frontend was developed using React, TypeScript and Vite.

The implementation included:

- Developed the main application interface and page structure.
- Created the QR scanning page and camera-scanning component.
- Integrated browser camera access for QR scanning.
- Implemented QR image upload functionality.
- Added QR decoding functionality to extract encoded content.
- Developed application components for displaying scan information and results.
- Organised frontend API communication and application state management.
- Added pages for scanning, previewing results, displaying verdicts and viewing scan history.

The frontend was structured into reusable components, pages, API modules, hooks and application state management.

### 4. QR Code Scanning and Decoding

The QR scanning workflow was implemented to support two input methods:

**Camera-based scanning**
- Access the device camera through the browser.
- Scan QR codes using the browser-based scanning interface.
- Decode the QR content and extract the resulting data.

**QR image upload**
- Allow users to select and upload a QR code image.
- Process the selected image for QR decoding.
- Extract the encoded content for further analysis.

The QR decoding process takes place in the browser. When the decoded content is a URL, the URL can be submitted to the backend for security analysis.

### 5. Backend API Development

The backend was developed using Python and FastAPI.

The backend implementation was organised into separate application, API, database, service and security-engine modules.

The initial API structure included:

| API Module | Purpose |
|---|---|
| Health | Check backend service availability |
| Analyse | Receive URLs and return security-analysis results |
| History | Support scan-history operations |
| Intelligence | Provide threat-intelligence-related functionality |

Pydantic schemas were introduced to validate API request and response data.

The backend was structured to separate API handling from the security-analysis engine.

### 6. Frontend and Backend Integration

The frontend and backend communication workflow was implemented using API client modules.

The integration process follows these steps:

1. The user scans a QR code or uploads a QR image.
2. The frontend decodes the QR content.
3. The extracted URL is submitted to the backend API.
4. The backend validates and processes the submitted URL.
5. The security-analysis engine evaluates the URL.
6. The backend returns the analysis result.
7. The frontend displays the corresponding security verdict.

The application was designed to avoid automatically opening scanned links.

### 7. Initial Security and Privacy Considerations

During implementation, the following security and privacy principles were considered:

- QR content is decoded in the browser before URL submission.
- The backend receives the extracted URL rather than the original camera image.
- Scanned links are not opened automatically.
- URL validation is performed before analysis.
- The application separates URL analysis from the user decision to open a link.
- Frontend and backend responsibilities are separated to support maintainability.

These measures form the initial security foundation for the application.

### 8. Testing and Validation

A backend automated test suite was organised using Pytest.

The test modules cover the following areas:

| Test Area | Validation Purpose |
|---|---|
| Health API | Backend availability |
| Analysis API | URL analysis endpoint behaviour |
| Security engine | URL analysis and classification logic |
| History API | Scan-history functionality |
| Threat intelligence | Intelligence-service behaviour |
| Rate limiting | API request limiting |
| SSRF protection | Protection against unsafe server-side requests |
| TLS | TLS-related validation |

Frontend production-build validation and backend automated tests are part of the project verification process.

Final test results should be recorded after running the checks in the submitted repository environment.

### 9. Challenges and Observations

| Area | Observation / Action |
|---|---|
| Browser camera access | Integrated browser-based camera scanning. |
| QR decoding | Added QR decoding for camera and uploaded-image inputs. |
| Frontend organisation | Separated pages, components, API modules and state management. |
| Backend organisation | Separated API routes, schemas, services and analysis engine. |
| API integration | Established the frontend-to-backend URL analysis workflow. |
| Security considerations | Designed the workflow to analyse URLs before users decide whether to open them. |
| Testing | Organised backend test modules for API and security functionality. |

### 10. Week 2 Deliverables

- React and TypeScript frontend implementation.
- Browser-based QR scanning interface.
- Camera-based QR scanning component.
- QR image upload functionality.
- QR decoding and URL extraction workflow.
- FastAPI backend application structure.
- Initial API routes for health, analysis, history and intelligence.
- Frontend and backend API integration.
- Backend automated test modules.
- Updated project source code and documentation.
- Week 2 progress report.

### 11. Plan for Week 3

- Improve URL risk-analysis and phishing-detection logic.
- Extend URL validation and security heuristics.
- Integrate and improve threat-intelligence checks.
- Strengthen backend security and request validation.
- Improve scan-history handling.
- Expand automated testing.
- Evaluate the application using safe and suspicious URL samples.
- Continue improving the user interface and scan-result presentation.

### 12. Conclusion

Week 2 focused on moving QR Secure from initial environment preparation into application development. The frontend QR scanning and image upload workflows, QR decoding functionality, FastAPI backend structure and frontend–backend integration were implemented.

The project now has the main application components required to support the next phase of security-analysis improvements, testing and validation.

**Weekly Status:** Frontend and Backend Implementation with Initial Integration – Development Completed / Validation Ongoing.