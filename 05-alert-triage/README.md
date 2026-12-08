# Case 001: Failed sudo attempts followed by root access and new account

| Field | Value |
|---|---|
| Date | 2026-12-08 |
| Host | kali (agent 001, 10.0.2.5) |
| User | kali (uid 1000) |
| Highest alert | Rule 5404 "Three failed attempts to run sudo" (level 10) |
| MITRE ATT&CK | T1110.001 Password Guessing, T1548.003 Sudo, T1136 Create Account |
| Verdict | Benign true positive (authorised lab test) |

## 1. What triggered
Rule 5404 (level 10): three wrong passwords for sudo within ~6 seconds.

## 2. Timeline (Europe/Berlin)
| Time | Rule | Level | Event |
|---|---|---|---|
| 07:55:08 | 5501 | 3 | User kali logged in to the desktop (lightdm) |
| 07:55:56 | 5557, 5503 | 5 | sudo password check failed (1) |
| 07:55:58 | 5557 | 5 | sudo password check failed (2) |
| 07:56:02 | 5557 | 5 | sudo password check failed (3) |
| 07:56:04 | 5404 | 10 | Three failed attempts to run sudo (command: /usr/bin/ls) |
| 07:56:18 | 5402 | 3 | Successful sudo to root (command: /usr/sbin/useradd testuser2) |
| 07:56:18 | 5901 | 8 | New group added: testuser2 (GID 1002) |

Note: raw logs are in UTC (06:55), the dashboard shows UTC+1.

## 3. Investigation
- Source: local terminal (`tty=pts/0`, `rhost` empty), not a remote login.
- Same user and same terminal for the failures and the success.
- Wazuh flagged "first time user executed the sudo command".
- The sequence (failed passwords → root → new account) matches
  password guessing → privilege escalation → persistence.

## 4. Verdict
**Benign true positive.** The rules fired correctly. The activity was a planned
test I ran myself in the lab.

In a production SOC I would escalate this and confirm with the user
before closing, because the sequence looks like an attacker creating a backdoor account.

## 5. Actions
- Closed as authorised test.
- Clean-up: `sudo userdel testuser2`
- Possible improvement: custom rule that alerts with higher severity when
  failed sudo attempts are followed by `useradd` within a short time.

## 6. Evidence
Raw log of the key alert:
`kali sudo[3266]: kali : 3 incorrect password attempts ; TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/ls`
