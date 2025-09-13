# Windows Log Analysis – Failed Logon Investigation

## 🔹 Objective
Analyze Windows Security logs (Event ID 4625 – Failed Logon) to identify anomalous login attempts and document remediation steps.

---

## 🔹 Steps Performed
1. Enabled auditing on Windows (Security Logs).
2. Triggered failed logons (wrong password twice) followed by a successful login.
3. Used Event Viewer → Windows Logs → Security → Filtered for Event ID 4625.
4. Captured event details (failure reason, logon type, process info).
5. Exported logs and sanitized them for public sharing.

---

## 📸 Evidence
- Screenshots available in `/screenshots/`:
  - `event_4625_general.png`
  - `event_4625_xml.png`
  - `winlogs_filtered.png`
- Sanitized CSV: `Audit-Logs-Sanitized.csv`
- Detailed report: `report.pdf`

---

## 📊 Findings
- Multiple failed logon attempts (4625) were observed.
- Failure reason: *Unknown username or bad password*.
- Logon Type: Interactive (local console).
- Successful login followed after failed attempts.

---

## ✅ Recommendations
- Implement account lockout policies (e.g., 5 failed attempts → lock 15 mins).
- Enable alerts for multiple failed logins in short time.
- Enforce MFA (Multi-Factor Authentication).
- Forward logs to a SIEM for centralized monitoring.

---

📌 **Note:** All sensitive machine details have been masked for safe public sharing.
