
# SOC Lab: Wazuh Detection & Monitoring Home Lab

A home SOC lab built around **Wazuh** (SIEM/XDR). I attack my own intentionally vulnerable targets, then use Wazuh to detect, investigate, and write up what happened, so I practice both sides: bug bounty / offensive testing and SOC-style detection and reporting.

> **Status:** Lab is up and Wazuh is active. Both targets are logging to Wazuh, and failed SSH logins against Metasploitable show up as alerts. Three reports are up, with more in progress (see [Reports](#reports)).

---

## Goals

- Run a working SIEM/XDR stack at home and keep it healthy
- Generate real attack telemetry from my own lab, then find it in Wazuh
- Practice triage: alert → investigation → verdict → written report
- Build a public portfolio of clear, repeatable write-ups

## Lab Architecture

```
                  +-----------------------------+
                  |        Wazuh Server         |
                  |  Manager + Indexer +        |
                  |  Dashboard                  |
                  |  (VirtualBox VM, gaming PC) |
                  +--------------+--------------+
                                 ^
                                 |  over Tailscale:
                                 |  agent logs + relayed syslog
 - - - - - - - - - - - - - - - - | - - - - - - - - - - - - - - - -
   Laptop: isolated VirtualBox host-only network
                                 |
                  +--------------+--------------+
                  | Ubuntu Server               |
                  | - OWASP Juice Shop          |
                  | - crAPI                     |
                  | - Wazuh agent               |
                  | - rsyslog relay             |
                  +--------------+--------------+
                                 ^
                                 | syslog (UDP 514)
                  +--------------+--------------+
                  | Metasploitable 2            |
                  | (no agent)                  |
                  +-----------------------------+

        Kali Linux (attacker) sends attack traffic to
        the Ubuntu server targets and to Metasploitable 2
```

The targets and Kali sit on an isolated host-only network in VirtualBox. Wazuh runs in a separate VirtualBox VM on another machine. The Ubuntu server is the only lab VM on Tailscale, and it connects the lab to Wazuh. Metasploitable 2 is deliberately vulnerable, so it stays off Tailscale and cannot reach Wazuh directly.

## Components

| Component | Role |
|---|---|
| Wazuh Manager / Indexer / Dashboard | SIEM/XDR: log analysis, alerting, dashboards |
| Ubuntu Server | Hosts the web/API targets, runs a Wazuh agent, and relays Metasploitable's logs |
| OWASP Juice Shop | Vulnerable web app target (on the Ubuntu server) |
| crAPI | Vulnerable API target (on the Ubuntu server) |
| Metasploitable 2 | Vulnerable network target, logs via syslog (no agent) |
| Kali Linux | Attacker machine, generates attack traffic |

## Setup

> Check the [official Wazuh docs](https://documentation.wazuh.com) for the current version and steps.

**1. Install Wazuh (all-in-one)**

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Save the admin credentials the installer prints at the end.

**2. Deploy the agent**

In the Wazuh dashboard go to *Agents → Deploy new agent*, pick the OS, and run the generated command on the Ubuntu server.

**3. Verify**

- The agent shows as **Active** in the dashboard
- Run a test action (failed SSH login, file change) and confirm an alert fires

**4. Enable useful modules**

- File Integrity Monitoring (FIM)
- Vulnerability Detection
- Security Configuration Assessment (SCA)
- Log collection from the target apps

**5. Log Metasploitable 2 through the Ubuntu server**

Metasploitable 2 is too old for a current Wazuh agent, and I keep it off Tailscale on purpose. Instead it sends syslog to the Ubuntu server, which forwards it to Wazuh. Three small config changes, one per machine:

*Wazuh server*: add this block to `/var/ossec/etc/ossec.conf` just above the last `</ossec_config>`, then run `sudo systemctl restart wazuh-manager`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>UBUNTU_SERVER_TAILSCALE_IP</allowed-ips>
</remote>
```

*Ubuntu server*: create `/etc/rsyslog.d/10-relay.conf`, then run `sudo systemctl restart rsyslog`:

```
module(load="imudp")
input(type="imudp" port="514")
:fromhost-ip, startswith, "xxx.xxx.xx.xxx." @WAZUH_TAILSCALE_IP
```

*Metasploitable 2*: add this line to the bottom of `/etc/syslog.conf` (a Tab after `*.*`), then run `sudo /etc/init.d/sysklogd restart`:

```
*.*	@UBUNTU_SERVER_HOST_ONLY_IP
```

Wazuh sees these events as coming from the Ubuntu server, since it relays them. Metasploitable's details are inside the log text. Generate a real event to test it, for example a few failed SSH logins from Kali, because a plain test message does not match any rule and will not raise an alert.

## What This Lab Detects

**What it does**

- Collects logs and security alerts from the lab machines in Wazuh
- Monitors file integrity, system configuration, and known vulnerabilities
- Records attack traffic from Kali against the vulnerable targets so I can find it in the alerts

**What I'm working toward**

- SSH brute force detection
- Web attack detection (SQL injection and XSS against Juice Shop)
- API abuse detection (crAPI)
- Port scan and recon detection
- File integrity change alerts
- Privilege escalation attempts
- Custom Wazuh rules for the attacks above


## Reports

Every exercise gets a short write-up using the same template:

1. **Summary**: what happened in two or three sentences
2. **Timeline**: key events with timestamps
3. **Detection**: Wazuh rule IDs and alert evidence
4. **Analysis**: what the activity was, and impact
5. **Verdict & Severity**
6. **Recommendations**: fixes and detection improvements

### Reports so far

- [2026-12-15: Failed SSH logins against Metasploitable 2](reports/2026-12-15-failed-ssh-logins.md) (Wazuh rule 5710)
- [2026-12-17: SQL injection login bypass on Juice Shop, a detection gap](reports/2026-12-17-sql-injection-juice-shop.md) (no alert fired)
- [2026-12-17: SSH brute force against Metasploitable 2, ending in a successful login](reports/2026-12-17-brute-force-ssh-metasploitable.md) (Wazuh rule 2502, MITRE T1110 + T1078)

More write-ups will be added to the [`reports`](reports/) folder as I run more tests.

## Disclaimer

This lab runs on systems I own, on an isolated network. Only attack targets you own or have explicit written authorization to test. The vulnerable machines here must never be exposed to the internet.
