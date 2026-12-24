# Day 3: Secure Root SSH Access

## Objective
Disable direct SSH login for the root user on all three application servers (`stapp01`, `stapp02`, and `stapp03`) in the Stratos Datacenter to improve server security.

## Task Details

| Field | Details |
|---|---|
| Platform | KodeKloud Engineer |
| Challenge | 100 Days of DevOps |
| Day | 03 |
| Topic | Secure Root SSH Access |
| Servers | `stapp01`, `stapp02`, `stapp03` |
| Configuration | `PermitRootLogin no` |
| Status | Completed ✅ |

## What I Did

### 1. Connected to the Application Servers

Used SSH to access each application server from the Jump Host.

```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```

### 2. Edited the SSH Configuration

Opened the SSH daemon configuration file on each server.

```bash
sudo vi /etc/ssh/sshd_config
```

Located the `PermitRootLogin` directive and set it to:

```text
PermitRootLogin no
```

This disables direct root login through SSH.

### 3. Validated the SSH Configuration

Checked the configuration syntax using:

```bash
sudo sshd -t
```

No output indicated that the configuration syntax was valid.

### 4. Restarted the SSH Service

Applied the changes by restarting the SSH daemon.

```bash
sudo systemctl restart sshd
```

### 5. Verified the Effective Configuration

Used the following command on each server:

```bash
sudo sshd -T | grep permitrootlogin
```

Expected output:

```text
permitrootlogin no
```

## What I Learned

- **SSH (Secure Shell):** Provides secure remote access to Linux servers.
- **sshd_config:** Main configuration file for the SSH server daemon.
- **PermitRootLogin:** Controls whether the root account can log in directly through SSH.
- **sshd -t:** Validates SSH configuration syntax.
- **systemctl restart:** Restarts a system service to apply configuration changes.
- **sshd -T:** Displays the effective SSH server configuration.
- **Root Access Security:** Disabling direct root SSH login reduces the risk of unauthorized administrative access.

## Issues Faced & Troubleshooting

**1. Incorrect command usage**

Initially used `ssh -t` instead of `sshd -t` for configuration validation.

**Solution:** Used the correct command:

```bash
sudo sshd -t
```

**2. File permission error**

Encountered an error while attempting to edit the SSH configuration file without the required administrative privileges.

**Solution:** Opened the file using:

```bash
sudo vi /etc/ssh/sshd_config
```

**3. Vi editor difficulties**

Initially had trouble saving and exiting the editor because I was in Insert Mode.

**Solution:** Pressed `Esc`, entered `:wq`, and pressed Enter to save and exit.

## Key Takeaway

Securing SSH access is an important part of Linux system administration. Disabling direct root login and using individual accounts with `sudo` helps improve server security and accountability.

## Challenge Details

- **Platform:** KodeKloud Engineer
- **Challenge:** 100 Days of DevOps
- **Day:** 03
- **Topic:** Secure Root SSH Access
- **Status:** Completed ✅
