# Phishing Email Investigation Report

## Incident ID: PHISH-20251125-001

## Date: November 25, 2025

## Investigator: [Your Name]

## Incident Summary
On November 25, 2025, at approximately 09:30 AM PST, a user, John Doe (johndoe@example.com), reported receiving a suspicious email titled "Urgent Security Alert: Your Account Has Been Locked" originating from an external sender. The email contained a malicious link impersonating a legitimate service, attempting to harvest user credentials.

## Email Details
-   **Sender:** "Security Team" <security@secure-update.net> (Spoofed, actual sender domain is `malicious-phish.xyz`)
-   **Recipient:** John Doe (johndoe@example.com)
-   **Subject:** Urgent Security Alert: Your Account Has Been Locked
-   **Timestamp:** November 25, 2025 09:25:10 -0800
-   **Mail Server:** Mail server logs show the email originated from IP `198.51.100.25` (known bad reputation).
-   **Attachments:** None
-   **Malicious Link:** `hxxps://login.secure-service.com-update.xyz/login?user=johndoe` (disguised as `https://login.secure-service.com`)

## Investigation Steps Performed

1.  **Email Isolation:** The reported email was immediately moved to a quarantine mailbox, and the user was advised not to interact with it.
2.  **Header Analysis:**
    -   `Received` headers indicated the email passed through several relays, eventually originating from `198.51.100.25`.
    -   `Authentication-Results` showed `spf=fail` and `dmarc=fail` for `secure-update.net`, indicating sender spoofing.
    -   (Screenshot: `email_header_analysis.png` showing key header fields)
3.  **Sender Analysis:** The `From` address `security@secure-update.net` used a domain `secure-update.net` which is very similar to legitimate `secure-service.com`. The actual sending domain `malicious-phish.xyz` was discovered via header analysis.
4.  **URL Analysis:**
    -   The visible link text in the email was `https://login.secure-service.com`.
    -   Hovering over (without clicking) revealed the actual malicious URL: `hxxps://login.secure-service.com-update.xyz/login?user=johndoe`.
    -   VirusTotal scan of `secure-service.com-update.xyz` revealed it to be a recently registered domain with a low reputation score and active phishing campaigns reported.
    -   Whois lookup of `secure-service.com-update.xyz` showed anonymous registration and a creation date just 3 days prior to the incident.
    -   (Screenshot: `malicious_link_analysis.png` showing URL analysis output)
5.  **Content Analysis:** The email used alarmist language ("Urgent Security Alert", "Account Has Been Locked"), generic greeting, and pressured the user to click the link to "verify your account details" to avoid permanent suspension.
    -   (Screenshot: `phishing_email.png` showing the email content)
6.  **Scope Assessment:** A search of the email gateway logs indicated that this specific phishing email (based on subject and sender IP) was sent to 15 other employees within the organization. All were quarantined. No other user reported clicking the link.

## Conclusion
The email is confirmed as a phishing attempt designed to steal user credentials. The attack leveraged domain impersonation and social engineering tactics to create a sense of urgency. Fortunately, no accounts appear to have been compromised, and the incident was contained due to prompt user reporting and incident response actions.

## Remediation Actions
1.  Blocked `security@secure-update.net` and `malicious-phish.xyz` at the email gateway.
2.  Added `198.51.100.25` to the network firewall's blacklist.
3.  Removed all instances of the phishing email from user inboxes.
4.  Notified all affected users about the incident and reinforced phishing awareness training.
5.  Updated threat intelligence feeds with findings.

## Recommendations
1.  **Enhance Email Filtering Rules:** Review and strengthen email filtering rules to better detect domain impersonation and suspicious sender patterns.
2.  **Regular Phishing Simulations:** Conduct more frequent and realistic phishing simulations to train employees to identify and report suspicious emails.
3.  **Implement DMARC for Outbound Mail:** Ensure DMARC is properly configured for all corporate domains to prevent impersonation of our own domains.
4.  **User Awareness Campaign:** Launch a targeted campaign on identifying urgent security alerts and verifying sender legitimacy.

## Appendix
-   Sample Phishing Email description: [./Sample_Phishing_Email.eml](./Sample_Phishing_Email.eml)
-   Screenshots:
    -   [Phishing Email](./Screenshots/phishing_email.png)
    -   [Email Header Analysis](./Screenshots/email_header_analysis.png)
    -   [Malicious Link Analysis](./Screenshots/malicious_link_analysis.png)
