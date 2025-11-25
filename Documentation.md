# Phishing Email Investigation Documentation

## Overview
This document outlines the standard operating procedures for investigating suspected phishing emails. Phishing attacks remain a prevalent threat, and a structured investigation process is crucial for identifying malicious intent, containing potential damage, and educating users.

## Tools and Resources
-   **Email Client / Mail Server Access:** To inspect email headers and raw content.
-   **URL Analysis Tools:**
    -   VirusTotal: For checking URL reputation.
    -   Google Safe Browsing: To verify if a URL is malicious.
    -   URL Expander/Decoder: To reveal shortened or obfuscated URLs.
    -   Whois lookup: To identify domain registration details.
-   **File Analysis Tools:**
    -   VirusTotal: For checking file hash and reputation (if an attachment is present).
    -   Sandbox Environment: For safely analyzing suspicious attachments.
-   **Threat Intelligence Platforms:** To gather information about known malicious IPs, domains, and attack campaigns.
-   **Ticketing System:** For tracking the incident.

## Key Indicators of Phishing Emails
-   **Suspicious Sender Address:** Mismatched domain, generic email addresses, typos in legitimate domains.
-   **Generic Greetings:** "Dear Customer," "Dear User," instead of personalized greetings.
-   **Urgency/Threats:** Messages demanding immediate action, threatening account closure, legal action, or financial penalties.
-   **Grammatical Errors/Spelling Mistakes:** Often present in phishing emails.
-   **Suspicious Links:** Hover over links (DO NOT CLICK!) to see the actual URL. Mismatched domain, IP addresses, URL shorteners.
-   **Unexpected Attachments:** Unsolicited attachments, especially executables (.exe), scripts (.js), archives (.zip), or documents with macros.
-   **Brand Impersonation:** Emails designed to look like they come from legitimate companies (banks, social media, government agencies).
-   **Request for Personal Information:** Asking for passwords, credit card numbers, social security numbers directly in the email or via a linked form.

## Investigation Steps

1.  **Isolate the Email:** Move the suspicious email to a quarantined mailbox or delete it from the user's inbox to prevent further interaction. Instruct the user not to click any links or open attachments.

2.  **Analyze Email Headers:**
    -   **Sender IP:** Trace the sender's IP address (e.g., using `whois` or IP lookup tools) to determine its origin and reputation.
    -   **Received Headers:** Follow the mail flow to understand the path the email took. Look for discrepancies.
    -   **Authentication Results (SPF, DKIM, DMARC):** Check if the email passed sender authentication checks. Failures strongly suggest spoofing.

3.  **Analyze Sender Information:**
    -   **"From" Address:** Compare with the legitimate sender's domain. Look for slight variations or common free email services.
    -   **"Reply-To" Address:** Often differs from the "From" address and points to the attacker.

4.  **Analyze Links (URLs):**
    -   **DO NOT CLICK LINKS.** Copy the link address (hover and copy, or right-click and copy link address).
    -   Use URL analysis tools (VirusTotal, Google Safe Browsing) to check the reputation of the domain.
    -   Decode any shortened or obfuscated URLs.
    -   Perform Whois lookups on the domain to check registration details.

5.  **Analyze Attachments (if present):**
    -   **DO NOT OPEN DIRECTLY.** If an attachment is suspicious, first get its hash (MD5, SHA256).
    -   Submit the hash to VirusTotal to check if it's a known malicious file.
    -   If necessary, analyze in a sandboxed environment.

6.  **Analyze Email Content:**
    -   Look for grammatical errors, generic greetings, and urgency.
    -   Identify the "lure" (e.g., prize, invoice, password reset).

7.  **Identify Targets and Scope:**
    -   Determine if other users received the same email.
    -   Check mail logs for similar emails.

8.  **Containment and Eradication:**
    -   Block sender IP/domain at email gateway and firewall.
    -   Remove all instances of the malicious email from mailboxes.
    -   If credentials were compromised, force password resets for affected users.
    -   Scan affected machines if attachments were opened.

9.  **Reporting and Communication:**
    -   Document findings in a formal report.
    -   Inform relevant stakeholders.
    -   Update incident response plan if necessary.

10. **User Education:** Use the incident as a learning opportunity to educate users about phishing threats.
