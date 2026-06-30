# Incident Telemetry and Forensic Logging Baseline

## 1. Core Event Schema Validation
Successful validation of the logging pipeline confirms that structured telemetry is actively captured within `cowrie.json`. The following key forensic indicators have been verified through simulated attack testing:

### A. Brute-Force & Credential Trapping
* **Event ID:** `cowrie.login.success`
* **Captured Telemetry:** Captures cleartext usernames and passwords attempted by threat actors (e.g., Logging automated tracking attempts like `username: root`, `password: asdfd`).

### B. Client Profiling
* **Event ID:** `cowrie.client.kex`
* **Captured Telemetry:** Records cryptographic handshakes and extracts client `hassh` signatures (e.g., `701158e75b508e76f0410d5d22ef9df0`) to map and identify automated hacking scripts.

### C. Behavioral Command Analysis
* **Event ID:** `cowrie.command.input`
* **Captured Telemetry:** Traces terminal entries sequentially to map intent (e.g., Logging reconnaissance strings like `whoami`, `ls`, or targeted file discovery like `cat /ect/passwd`).