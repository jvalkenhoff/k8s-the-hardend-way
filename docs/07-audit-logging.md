
> [!IMPORTANT]
> Although AIDE is considered part of auditing / logging, I decided to move this section.
> Biggest reason is that AIDE setup is only useful after a Kubernetes cluster setup.


Install:
```
apt install auditd -y
```

## 7.1 Configure persistent local logging
Journald records kernel messages, systemd service output, and application messages sent to the journal. Persistent storage ensures these records remain available after a reboot.
### 7.1.1 Use only journald
Remove rsyslog when it is installed:
```bash
apt purge -y rsyslog
```

### 7.1.2 Configure retention and persistent storage
Create the drop-in directory:
```bash
install -d -o root -g root -m 0755 /etc/systemd/journald.conf.d
```

Create the node logging policy:
```bash
cat > /etc/systemd/journald.conf.d/10-node-logging.conf <<'EOF'
[Journal]
Storage=persistent
Compress=yes
Seal=yes
ForwardToSyslog=no

# Adjust these values to the size of the /var/log filesystem.
SystemMaxUse=1G
SystemKeepFree=500M
MaxRetentionSec=1month

# Limit temporary journal use before persistent storage is available.
RuntimeMaxUse=200M
RuntimeKeepFree=50M
EOF
```

Protect the configuration:
```bash
chown root:root /etc/systemd/journald.conf.d/10-node-logging.conf && chmod 0644 /etc/systemd/journald.conf.d/10-node-logging.conf
```

Create the persistent journal directory:
```bash
install -d -o root -g systemd-journal -m 2755 /var/log/journal
```

Restart journald and flush the runtime journal:
```bash
systemctl restart systemd-journald.service
journalctl --flush
```

Do not recursively change ownership and permissions across `/var/log`. Log files are created by different services with intentionally different owners and groups. The package and service defaults should remain in control unless a specific application requires correction.

Confirm that journald is active and using persistent storage:

```bash
systemctl is-active systemd-journald.service
journalctl --disk-usage
journalctl --verify
```

`systemd-journald.service` is normally a static system service. It does not need to report `enabled`; it must report `active`.

---
## 7.2 Configure kernel auditing
Auditd records selected security events independently from normal application logging. This baseline focuses on changes that affect administrative access, persistence, boot trust, networking, host security policy, and later, Kubernetes configuration.
### 7.2.1 Enable auditd
Create the audit log directory:
```bash
install -d -o root -g root -m 0750 /var/log/audit
```

Enable and start auditd:
```
systemctl enable --now auditd.service
```

### 7.2.2 Enable auditing during early boot
Processes can start before `auditd.service`. Add kernel parameters so auditing begins before the userspace daemon is running.

Read the existing GRUB kernel parameters and add the audit parameters in `/etc/default/grub`
Add these two parameters inside `GRUB_CMDLINE_LINUX`:
```
audit=1 audit_backlog_limit=8192
```

So it becomes:
```
GRUB_CMDLINE_LINUX="apparmor=1 security=apparmor audit=1 audit_backlog_limit=8192"
```

```bash
cat > /etc/default/grub.d/audit.cfg <<'EOF'
GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX audit=1 audit_backlog_limit=8192"
EOF
```

Then update GRUB:
```
update-grub
```

The new kernel parameters become active after the final reboot.

### 7.2.3 Configure audit retention and failure behavior
Audit rules determine how quickly events are generated. The settings in `auditd.conf` determine how those events are stored and what happens when storage becomes constrained.

Create a full new `/etc/audit/auditd.conf` file:
```bash
cat > /etc/audit/auditd.conf <<'EOF'
local_events = yes
write_logs = yes

log_file = /var/log/audit/audit.log
log_group = root
log_format = ENRICHED
name_format = HOSTNAME

flush = INCREMENTAL_ASYNC
freq = 50

# Keep a bounded set of local audit logs.
max_log_file = 64
num_logs = 5
max_log_file_action = rotate

# Warn while there is still enough space to respond.
space_left = 25%
space_left_action = syslog

# Restrict the node before the audit filesystem becomes unusable.
admin_space_left = 10%
admin_space_left_action = single

# Do not continue normal operation when audit records cannot be written.
disk_full_action = halt
disk_error_action = halt
EOF
```

Set permissions correctly:
```
chown root:root /etc/audit/auditd.conf && chmod 0640 /etc/audit/auditd.conf
```


> [!WARNING]
> The `halt` actions deliberately prioritize evidence preservation over availability. Confirm that `/var/log/audit` has enough space and that storage usage is monitored before applying this policy to production nodes.

restart the service:
```
service auditd restart
```

### 7.2.4 Create a focused node audit policy
Delete existing rule snippets from the drop-in directory:
```bash
find /etc/audit/rules.d -mindepth 1 -maxdepth 1 -type f -name '*.rules' -exec rm -f {} +
```

> [!NOTE] 
> This is appropriate for the fresh lab node. On an existing system, review application-specific and organization-specific rules before replacing them.


Create one rule file:
```bash
cat > /etc/audit/rules.d/10-hardening.rules <<EOF
# Start from one known rule set.
-D

# Match the kernel audit backlog configured in GRUB.
-b 8192

# Send an audit subsystem failure to the kernel log.
-f 1

# Privilege-boundary execution, such as a SUID program.
-a always,exit -F arch=b64 -S execve -C euid!=uid -F auid>=1000 -F auid!=unset -k privilege-use

# User-initiated changes to time, host identity, mounts, and kernel modules.
-a always,exit -F arch=b64 -S adjtimex,settimeofday,clock_settime -F auid>=1000 -F auid!=unset -k time-change
-a always,exit -F arch=b64 -S sethostname,setdomainname -F auid>=1000 -F auid!=unset -k host-identity
-a always,exit -F arch=b64 -S mount -F auid>=1000 -F auid!=unset -k mounts
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -F auid>=1000 -F auid!=unset -k kernel-modules

# Privilege and local identity configuration.
-w /etc/sudoers -p wa -k privilege-config
-w /etc/sudoers.d -p wa -k privilege-config
-w /var/log/sudo.log -p wa -k privilege-config

-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/pam.d -p wa -k identity
-w /etc/security -p wa -k identity
-w /etc/nsswitch.conf -p wa -k identity

# Remote access.
-w /etc/ssh -p wa -k remote-access
-w /home/debian/.ssh -p wa -k remote-access

# Boot and mandatory access-control policy.
-w /etc/default/grub -p wa -k boot
-w /etc/grub.d -p wa -k boot
-w /boot/grub/grub.cfg -p wa -k boot
-w /etc/apparmor.d -p wa -k apparmor

# Scheduled and service-based persistence.
-w /etc/crontab -p wa -k persistence
-w /etc/cron.d -p wa -k persistence
-w /etc/cron.hourly -p wa -k persistence
-w /etc/cron.daily -p wa -k persistence
-w /etc/cron.weekly -p wa -k persistence
-w /etc/cron.monthly -p wa -k persistence
-w /var/spool/cron/crontabs -p wa -k persistence
-w /etc/systemd/system -p wa -k persistence
-w /usr/local/bin -p wa -k persistence
-w /usr/local/sbin -p wa -k persistence

# Host networking and the audit configuration itself.
-w /etc/hostname -p wa -k network-config
-w /etc/hosts -p wa -k network-config
-w /etc/systemd/network -p wa -k network-config
-w /etc/systemd/resolved.conf -p wa -k network-config
-w /etc/audit -p wa -k audit-config
EOF
```

Set permissions:
```bash
chown root:root /etc/audit/rules.d/10-hardening.rules && chmod 0640 /etc/audit/rules.d/10-hardening.rules
```

Apply the rules:
```
augenrules --load
```

Confirm that the rule set compiles and that the focused rule keys are loaded:
```bash
augenrules --check

auditctl -l | grep -E 'scope|identity|access|boot|persistence|network-config|audit-config|kubernetes-node|kernel-modules'
```

The output should show the rules for paths that exist on this node. 

