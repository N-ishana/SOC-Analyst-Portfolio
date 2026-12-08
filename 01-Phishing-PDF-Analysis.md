# Incident Report #01: Malicious PDF Phishing Attachment

## 1. Executive Summary
* **Alert Type:** Suspected Phishing Attachment (`.pdf`)
* **Tools Used:** Any.Run Sandbox, VirusTotal, Email Header Analyzer
* **Verdict:** True Positive (Malicious Redirect / Credential Harvesting)

## 2. Investigation Findings
* **Execution Flow:** Opening the PDF attachment in `AcroRd32.exe` spawned a browser child process (`msedge.exe` / `chrome.exe`) attempting to reach an external shortened URL.
* **Network Activity:** The sandbox captured an outbound HTTP/HTTPS request to the embedded link (`hxxps://lihi1[.]com/JqdmJ`).

## 3. Indicators of Compromise (IOCs)

| Indicator Type | Value (Defanged) | Notes |
| :--- | :--- | :--- |
| **Malicious URL** | `hxxps://lihi1[.]com/JqdmJ` | Spawned via PDF reader process |
| **File Hash (SHA256)** | `<Paste SHA256 from Any.Run>` | Flagged as malicious on VirusTotal |

## 4. Containment & Remediation
1. Block `lihi1[.]com` and associated destination IPs on the corporate web proxy and firewall.
2. Purge the phishing email from all user inboxes via the email security gateway.
3. Reset credentials and revoke active sessions for any user who opened the attachment.
