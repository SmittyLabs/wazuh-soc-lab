# Detection Report: Failed SSH Logins Against Metasploitable 2

**Date:** 2026-12-15
**Lab:** SOC Lab (Wazuh)
**Analyst:** SmittyLabs

---

## 1. Summary

From Kali, I made three SSH login attempts to the `msfadmin` account on Metasploitable 2, each with a deliberately wrong password. Metasploitable has no Wazuh agent, so its logs travel to Wazuh by syslog, relayed through the Ubuntu server. Wazuh received the logs and raised one alert per failed attempt, all from rule 5710. This was the first end-to-end test of the Metasploitable logging path.

## 2. Timeline

All times are UTC. Local time (Mountain) is 7 hours earlier.

| Time | Event |
|---|---|
| 16:33:13 | First failed SSH login from Kali (`msfadmin`, wrong password). Wazuh alert raised. |
| About 16:33 | Remaining failed attempts. Wazuh raised an alert for each. |

## 3. Detection

- **Log path:** Metasploitable 2 (syslog) → Ubuntu server (rsyslog relay) → Wazuh over Tailscale
- **Rule ID:** 5710
- **Rule description:** sshd: attempt to login using a non-existent user
- **Rule groups:** sshd, authentication failed, invalid login
- **Alert level:** 5
- **Source:** Kali Linux on the host-only lab network (address omitted)
- **Account targeted:** `msfadmin`
- **Raw log line:** `Failed password for invalid user msfadmin from <Kali address omitted> port <port omitted>`

Note: Wazuh lists these events under the Ubuntu server's agent, because the Ubuntu server relays them. Metasploitable shows up inside the log text, not as the agent name.

## 4. Analysis

This was authorized test activity from my own attacker machine against my own target, not a real intrusion. The alerts show that failed SSH authentication on Metasploitable is visible in Wazuh, so the relay setup works.

One thing I have not explained yet: the rule describes a non-existent user, but `msfadmin` is a real account on Metasploitable, and the raw log still reads "invalid user msfadmin". I don't know yet whether sshd on Metasploitable writes that wording itself, or whether it changes somewhere along the relay. I'll check the SSH log on Metasploitable directly to find out.

Three attempts is also too few to look like a brute-force attack. I expect individual failed-login alerts, not a brute-force correlation alert. A larger run (a password-guessing tool against the same account) is the next test.

## 5. Verdict & Severity

- **Verdict:** True positive (expected, authorized lab activity)
- **Severity:** Low. One account, a few attempts, on an isolated lab network.

In a real environment, repeated failed logins from a single source would be worth investigating, mainly to see whether they were followed by a success.

## 6. Recommendations

- **Detection:** Run a larger SSH password-guessing test from Kali and confirm a brute-force alert fires. If it doesn't, tune or write a custom rule.
- **Accuracy:** Compare the SSH log on Metasploitable with the Wazuh alert, to see where the "invalid user" wording comes from. Also try one correct login and see which alert it produces.
- **Visibility:** Metasploitable events appear under the relay's agent name. Consider tagging relayed events so they are easier to filter.
- **Hardening (for a real host):** Disable password SSH logins in favor of keys, limit which accounts can log in over SSH, and rate-limit or block repeated failures.
