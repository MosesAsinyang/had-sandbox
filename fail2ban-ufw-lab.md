# CompTIA Security+ Lab: Host-Based Controls (Fail2ban & UFW)

## Objectives
- Implement **Preventive Controls** using UFW (Uncomplicated Firewall) for network boundary protection.
- Implement **Detective & Preventive Controls** using Fail2ban linked to `systemd-journald` log analysis.

---

## 1. UFW Configuration (Host Boundary Filtering)
Set up standard Implicit Deny inbound and Allow outbound rules:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'Allow SSH'
sudo ufw allow 80/tcp comment 'Allow HTTP'
sudo ufw allow 443/tcp comment 'Allow HTTPS'
sudo ufw enable
[sshd]
enabled = true
port = ssh
mode = aggressive
backend = systemd
journalmatch = _SYSTEMD_UNIT=ssh.service + SYSLOG_IDENTIFIER=sshd + SYSLOG_IDENTIFIER=sshd-session
ignoreself = false
maxretry = 3
findtime = 10m
bantime = 10m
ssh testuser@127.0.0.1
ssh testuser@127.0.0.1
# Output: ssh: connect to host 127.0.0.1 port 22: Connection refused
sudo fail2ban-client unban 127.0.0.1
