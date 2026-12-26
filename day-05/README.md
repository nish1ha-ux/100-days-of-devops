# Day 5: SELinux Installation and Configuration

## Objective
Install the required SELinux packages and permanently disable SELinux on Application Server 2 (`stapp02`) without rebooting the server.

## What I Did

### 1. Connected to Application Server 2

```bash
ssh steve@stapp02
```

### 2. Searched for SELinux Packages

```bash
sudo yum search selinux
```

Initially, the `selinux-policy-targeted` package was unavailable in the configured repositories.

### 3. Installed SELinux Policy

Installed the available SELinux policy package:

```bash
sudo yum install -y selinux-policy
```

### 4. Modified SELinux Configuration

Opened the configuration file:

```bash
sudo vi /etc/selinux/config
```

Changed the SELinux setting to:

```bash
SELINUX=disabled
```

### 5. Verified the Configuration

```bash
grep '^SELINUX=' /etc/selinux/config
```

Expected output:

```text
SELINUX=disabled
```

### 6. Completed the Task

Did not reboot the server, as instructed. Verified the configuration and successfully passed the KodeKloud task check.

## What I Learned

- **SELinux:** Security-Enhanced Linux, a Linux security mechanism that enforces access control policies.
- **Enforcing:** SELinux actively enforces security policies.
- **Permissive:** Logs policy violations without blocking them.
- **Disabled:** Turns off SELinux.
- `/etc/selinux/config`: Stores persistent SELinux configuration.
- `yum install`: Installs packages on supported Linux distributions.
- `grep`: Searches for specific configuration values.

## Issues Faced & Troubleshooting

**Issue 1:** The `selinux-policy-targeted` package was unavailable.

**Solution:** Searched the available repositories and installed `selinux-policy` instead.

**Issue 2:** Initially typed `rqm` instead of `rpm` while checking installed packages.

**Solution:** Corrected the command to `rpm`.

## Key Takeaway

Learned how to install SELinux policy packages and modify persistent security configurations in Linux. Also understood the difference between changing SELinux's current runtime status and permanently disabling it through its configuration file.

**Status: Completed ✅**
