# Incident Report: SQL Injection Login Bypass on OWASP Juice Shop (Detection Gap)

**Date:** 2026-12-17
**Lab:** SOC Lab (Wazuh)
**Analyst:** SmittyLabs
**MITRE ATT&CK:** T1190 (Exploit Public-Facing Application)

---

## 1. Summary

From Kali, I typed a SQL injection payload by hand into the login form of OWASP Juice Shop and bypassed authentication without valid credentials, logging in as the admin account. Juice Shop confirmed the result by marking its Login Admin challenge as solved. Wazuh showed no alert or event related to the attack, so the exploit worked but my monitoring did not see it. This report documents that detection gap and how I plan to close it.

## 2. Timeline

The test ran at about 10:32 AM Mountain time (17:32 UTC). Only the time of the attack was noted.

| Time | Event |
|---|---|
| Before 10:32 | From Kali, opened Juice Shop (port 3000 on the Ubuntu server) in the browser |
| About 10:32 | Entered `' OR 1=1--` in the email field of the login form, with a test password |
| About 10:32 | Login succeeded as the admin account, and Juice Shop marked the Login Admin challenge as solved |
| After | Searched Wazuh Threat Hunting for related alerts and found none |

## 3. Detection

- **Wazuh rule IDs:** None fired
- **Monitored host:** Ubuntu server running Juice Shop in Docker (Wazuh agent ID 001)
- **What Wazuh showed:** Only unrelated system events from the same period, such as PAM login session entries. Nothing mentioned the injection or the Juice Shop login.
- **Application-level evidence:** The login bypass worked, and Juice Shop confirmed it by marking the challenge solved.

Likely cause (not yet confirmed): I reach Juice Shop directly on port 3000, and it runs inside Docker. There is no web server in front of it writing an access log, and Wazuh does not read the container's own logs, so the request never reaches anything Wazuh monitors.

## 4. Analysis

The payload closes the string in the login query, adds a condition that is always true, and comments out the rest of the query. The application builds that query from raw user input, so the database returned a user and the login succeeded.

If this were a real application, an unauthenticated attacker could log in as the admin account without a password, and would have administrative access to the application. The attack itself was simple. The bigger finding for a SOC is that nothing in my monitoring noticed it.

## 5. Verdict & Severity

- **Attack:** Successful (authentication bypass confirmed at the application level)
- **Detection:** Missed. This is a visibility gap, not a Wazuh failure. It never received the right logs.
- **Severity:** High if this were a production application, since it is a full login bypass. Low in this lab, since Juice Shop is intentionally vulnerable and isolated.

## 6. Recommendations

**Fix the application (for a real system):**
- Use parameterized queries or prepared statements
- Never build SQL by joining user input into the query string
- Add input handling and validation

**Fix the detection:**
- Get Juice Shop's web requests into a log that Wazuh reads, for example by putting a reverse proxy such as nginx in front of it so every request, including the payload, is logged
- Confirm Wazuh's built-in web attack rules fire on that log, and write a custom rule if they don't
- Repeat this same test after the log source is in place, and write a follow-up report comparing before and after
