# Day 06 – Setup a Cron Job

## Objective

The Nautilus system administrators needed to automate routine tasks across all application servers in the Stratos Datacenter.

The objective was to install the `cronie` package, start the `crond` service, and configure a cron job for the root user to execute every five minutes.

## Implementation

### 1. Install Cronie

Installed the `cronie` package on all three application servers:

```bash
sudo yum install cronie -y
```

### 2. Enable and Start Crond

Enabled and started the cron service:

```bash
sudo systemctl enable --now crond
```

Verified the service status:

```bash
sudo systemctl is-active crond
```

Expected output:

```text
active
```

### 3. Configure the Root Cron Job

Added the required cron job for the root user:

```bash
echo '*/5 * * * * echo hello > /tmp/cron_text' | sudo crontab -
```

The job executes every five minutes and writes `hello` to `/tmp/cron_text`.

### 4. Verify the Cron Job

Checked the root user's crontab:

```bash
sudo crontab -l
```

Expected output:

```text
*/5 * * * * echo hello > /tmp/cron_text
```

Repeated the configuration and verification on all three application servers:

- `stapp01`
- `stapp02`
- `stapp03`

## Key Learnings

- Understood cron job scheduling in Linux.
- Learned to install and configure the `cronie` package.
- Learned to manage services using `systemctl`.
- Understood how to configure cron jobs for the root user.
- Learned to automate repetitive tasks using cron expressions.
- Practiced SSH access and remote server administration.

## Important Commands

| Command | Purpose |
|---|---|
| `sudo yum install cronie -y` | Install Cronie |
| `sudo systemctl enable --now crond` | Enable and start cron |
| `sudo systemctl is-active crond` | Check service status |
| `sudo crontab -e` | Edit root crontab |
| `sudo crontab -l` | List root cron jobs |

## Status

✅ Completed

**Challenge:** KodeKloud – 100 Days of DevOps

**Day 06 / 100**
