# Week 2: Application Integration, Functional Testing and Performance Evaluation

**Reporting Period:** 28 December 2026 – 3 January 2027

### 1. Weekly Objective

The main objective of Week 2 was to validate the QR Secure application, verify frontend and backend functionality, assess the URL analysis engine using an evaluation dataset, and test QR decoding robustness under different image conditions.

### 2. Project Overview

QR Secure is a web-based QR code scanner designed to identify potentially malicious and phishing-related URLs before users open them.

Building on the project foundation established during Week 1, the application was reviewed and validated through its primary workflow:

**Scan → Decode → Extract URL → Analyse → Display Result**

The application consists of a React frontend, FastAPI backend and a separate security-analysis engine.

### 3. Frontend Production Build Validation

The frontend production build was executed using Vite.

**Validation environment:**
- Vite: 8.4.4
- Frontend framework: React and TypeScript

**Build results:**

| Validation | Result |
|---|---|
| Modules transformed | 2,261 |
| JavaScript bundle | 349.30 kB |
| Gzipped JavaScript bundle | 110.90 kB |
| CSS bundle | 20.38 kB |
| Build duration | 353 ms |
| Production build | Successful |

The production build completed without errors.

### 4. Backend Environment and Automated Testing

The backend environment was validated using Python 3.12.

**Environment details:**

| Component | Version |
|---|---|
| Python | 3.12.16 |
| FastAPI | 0.168.1 |
| Pydantic | 2.14.4 |
| Pytest | 9.2.0 |

The backend automated test suite was executed using Pytest.

**Test result: 52 passed in 0.90 seconds.**

The test suite covers:
- Health API
- URL analysis API
- Security-analysis engine
- Scan history
- Threat intelligence
- Rate limiting
- SSRF protection
- TLS validation

All 52 tests passed in the recorded validation run.

### 5. URL Classification Evaluation

The heuristic-based URL analysis engine was evaluated using the existing dataset containing 685 URL samples.

The evaluation was performed without threat-intelligence feeds, TLS checks or network requests. It measures the standalone heuristic engine.

**Evaluation results:**

| Metric | Result |
|---|---:|
| Samples evaluated | 685 |
| Invalid samples skipped | 0 |
| Precision | 97.9% |
| Recall | 60.1% |
| False-positive rate | 1.1% |
| F1 score | 74.5% |
| Accuracy | 80.9% |

**Confusion matrix:**

| Actual category | Predicted flagged | Predicted low risk |
|---|---:|---:|
| Should flag | 191 | 127 |
| Legitimate | 4 | 363 |

**Category-level observations:**

- Legitimate samples: 67/67 correctly classified.
- Tranco legitimate samples: 296/300 correctly classified.
- OpenPhish sample: 73/200 correctly classified.
- Synthetic lookalike samples: 63/63 correctly classified.
- Synthetic credential samples: 15/15 correctly classified.

The results show high precision and a low false-positive rate, while the lower recall indicates that some phishing samples are not identified by standalone heuristics.

This is an important area for further improvement through additional detection signals and threat-intelligence integration.

**Engine-only analysis time:**

| Measurement | Result |
|---|---:|
| Mean | 0.18 ms |
| Median (p50) | 0.07 ms |
| p95 | 0.29 ms |
| Maximum | 43.23 ms |

These measurements represent the local analysis engine and do not include network-based checks.

### 6. QR Decoding Robustness Evaluation

QR decoding was evaluated using zxing-cpp with 60 generated QR codes per condition.

Eight image conditions were tested.

| Test condition | Successful decoding | Success rate |
|---|---:|---:|
| Clean | 60/60 | 100% |
| Rotated 15 degrees | 60/60 | 100% |
| Rotated 45 degrees | 60/60 | 100% |
| Blurred | 60/60 | 100% |
| Small image (150 px) | 60/60 | 100% |
| Low contrast | 60/60 | 100% |
| Noisy | 60/60 | 100% |
| Centre obstruction (~3%) | 60/60 | 100% |

**Overall:** 480 successful decodes out of 480 test cases.

These are generated-image decoding results. They do not replace testing across different physical cameras, mobile devices and real-world scanning environments.

### 7. Application Security and Privacy Review

The application workflow was reviewed with the following security principles:

- QR content is decoded in the browser.
- The backend receives the extracted URL rather than the original camera image.
- Scanned links are not opened automatically.
- URL validation is performed before analysis.
- The security verdict is displayed before the user decides whether to proceed.
- The analysis engine remains separated from API handling.

These principles support safer QR link inspection and maintainability.

### 8. Challenges and Observations

| Area | Observation |
|---|---|
| Frontend validation | Production build completed successfully. |
| Backend validation | All 52 automated tests passed. |
| URL classification | High precision, but recall requires improvement. |
| Phishing detection | Some OpenPhish samples were missed by standalone heuristics. |
| QR decoding | All generated test images decoded successfully under the tested conditions. |
| Performance | Engine-only processing was measured separately from network operations. |
| Evaluation limitations | Synthetic tests and heuristic-only metrics do not represent complete real-world protection. |

### 9. Week 2 Deliverables

- Frontend production-build validation.
- Backend Python environment verification.
- Successful execution of 52 backend automated tests.
- URL classification evaluation across 685 samples.
- Updated URL evaluation metrics.
- QR decoding robustness evaluation across eight image conditions.
- Performance measurements for the security-analysis engine.
- Identification of phishing detection limitations and future improvement areas.
- Week 2 validation report.

### 10. Plan for Week 3

- Improve URL risk-analysis and phishing-detection logic.
- Investigate missed phishing samples and improve detection recall.
- Extend URL validation and security heuristics.
- Integrate and improve threat-intelligence checks.
- Strengthen backend security and request validation.
- Improve scan-history handling.
- Expand automated testing.
- Continue evaluating the application using legitimate and suspicious URL samples.
- Improve the user interface and scan-result presentation.

### 11. Conclusion

Week 2 focused on application verification and evaluation. The frontend production build completed successfully, and all 52 backend automated tests passed.

The heuristic-based evaluation covered 685 URL samples and achieved 97.9% precision, 60.1% recall and a 1.1% false-positive rate. QR decoding evaluation achieved 100% success across the 480 generated test cases.

The evaluation also identified opportunities to improve phishing detection recall, particularly for samples not recognised by standalone heuristics.

The results provide a documented validation baseline for the next phase of QR Secure development.

**Weekly Status:** Application Integration, Functional Testing and Performance Evaluation – Validation Completed / Further Detection Improvements Planned.
