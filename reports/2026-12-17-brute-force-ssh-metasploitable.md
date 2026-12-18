# Detection Report: SSH Brute Force Against Metasploitable 2

**Date:** 2026-12-17
**Lab:** SOC Lab (Wazuh)
**Analyst:** SmittyLabs
**MITRE ATT&CK:** T1110 (Brute Force)

---

## 1. Summary

From Kali, I ran Hydra against the `msfadmin` SSH account on Metasploitable 2, attempting roughly 900 passwords before stopping the tool. Metasploitable has no Wazuh agent, so its logs reached Wazuh over syslog, relayed through the Ubuntu server. Wazuh's correlation engine recognized the pattern as a brute-force attack and raised a dedicated alert tagged to MITRE T1110. I then ran Hydra again with the known default credential (`msfadmin:msfadmin`) and logged in successfully. Wazuh caught that too, tagging the successful login under MITRE T1078 (Valid Accounts). Together, the two alerts tell the full attack story: repeated failures, a brute-force detection, and then a successful login using a guessed password.

## 2. Timeline

All times are UTC.

| Time | Event |
|---|---|
| ~01:40s (UTC) | Hydra started a password-guessing run against `msfadmin` over SSH |
| 01:46:40.388 | Wazuh raised a brute-force alert (rule 2502) |
| ~2 min in | Attack stopped manually after ~900 attempts |
| 01:56:35.451 | Hydra run against the known credential `msfadmin:msfadmin` succeeded, and Wazuh logged the login (PAM session opened) |

## 3. Detection

- **Log path:** Metasploitable 2 (syslog) → Ubuntu server (rsyslog relay) → Wazuh over Tailscale
- **Rule ID:** 2502
- **Rule description:** Syslog: User missed the password more than one time
- **MITRE ATT&CK technique:** T1110 (Brute Force)
- **Attempts:** ~900 password guesses in a short window before the run was stopped
- **Account targeted:** `msfadmin`
- **Source:** Kali Linux on the host-only lab network (address omitted)

This alert is a correlation rule: it fires once Wazuh sees enough repeated authentication failures from the same source in a short time, rather than alerting on each individual failure. It's a step up in detection logic from the single-event rule (5710) seen in report 1, and it's the first alert in this lab to carry a MITRE technique tag.

**Follow-up: successful login after the brute-force attempt**

- **Rule description:** PAM login session opened
- **MITRE ATT&CK tactics:** Defense Evasion, Persistence, Privilege Escalation, Initial Access
- **MITRE ATT&CK technique:** T1078 (Valid Accounts)
- **Account:** `msfadmin`
- **Timestamp:** 2026-12-18 01:56:35.451 (UTC)

Wazuh logged the login event itself (via PAM), and its MITRE mapping correctly identified it as a "Valid Accounts" technique — the right classification for an attacker who obtained working credentials (whether by guessing, phishing, or reuse) and logged in through a normal, legitimate path rather than exploiting a vulnerability.

**Composite correlation: a single alert for the whole pattern**

- **Rule ID:** 40112
- **Rule level:** 12
- **Rule description:** Multiple authentication failures followed by a success
- **Account:** `msfadmin`

Beyond the two separate alerts above, Wazuh also raised a single higher-severity composite alert that ties the failed attempts and the successful login together into one event. This alert appeared in Threat Hunting later than the individual alerts, likely because this type of composite rule needs a wider time window to confirm the full failure-then-success pattern before firing. It's a stronger signal on its own than either of the individual alerts, since it directly flags the exact scenario that matters: a login that followed a burst of failures, rather than requiring an analyst to manually connect two separate alerts.

## 4. Analysis

The first SSH report in this lab (2026-12-15) showed single failed-login alerts for a handful of manual attempts. This report shows the same pipeline holding up under a much higher volume and producing a qualitatively different alert — a brute-force correlation, not just repeated single-event alerts. That answers the open question from report 1: the relay path can carry enough detail for Wazuh's frequency-based detections to work correctly, at least for SSH.

A real attacker running a tool like Hydra against an internet-facing host would produce the same signature. In a production environment, an alert like this should trigger immediate investigation: is the source IP something expected (an admin locked out of their own account) or hostile, and did any attempt eventually succeed.

In this test, the attempt did eventually succeed, using a weak/default credential. This is the scenario that matters most in practice: a brute-force alert alone is a warning, but a brute-force alert followed by a successful login from the same source, on the same account, is a near-certain compromise and should trigger immediate response, not just logging.

## 5. Verdict & Severity

- **Verdict:** True positive (expected, authorized lab activity) for both the brute-force alert and the subsequent successful login
- **Severity:** High in concept. A brute-force attempt that succeeds, as this one did, hands over full shell access with a valid account. In this lab it's low risk, since it's an isolated, intentionally vulnerable target with a known default credential.

## 6. Recommendations

- **Detection:** Confirmed, at three levels — the brute-force burst, the successful login, and a composite rule (40112) that correctly correlated the two into one higher-severity alert. In a real SOC, that composite alert is the one worth triaging first, since it's already done the work of connecting the failures to the success.
- **Response:** The real gap here isn't detection, it's response. Wazuh saw the brute force and the successful login, but nothing stopped the attacker between the two. In a real environment, pair the brute-force alert with an automated response (such as a temporary IP block or account lockout) so a detected brute-force attempt can't quietly succeed afterward.
- **Hardening (for a real host):** Rate-limit SSH connection attempts (e.g. `fail2ban` or SSH's own `MaxAuthTries`/connection throttling), disable password auth in favor of keys, and never leave a service exposed with a known default credential, as `msfadmin:msfadmin` was here.
- **Comparison:** This report pairs well with the 2026-12-15 report — same target, same account, same relay path, but a different (and more realistic) attack pattern and a stronger detection outcome.
