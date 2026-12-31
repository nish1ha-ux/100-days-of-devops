# Day 09 - Debugging MariaDB Issues

## Objective

The Nautilus application in Stratos DC was unable to connect to its database because the MariaDB service was down on the database server (`stdb01`).

The objective was to investigate the issue, identify the root cause, and restore the MariaDB service.

## Implementation

### 1. Connect to Database Server

Connected to the database server using SSH:

```bash
ssh peter@stdb01
```

### 2. Inspect MariaDB Service

Checked the MariaDB service status:

```bash
sudo systemctl status mariadb
```

The service was found to be inactive/failed.

### 3. Inspect MariaDB Configuration

Checked the main configuration:

```bash
sudo cat /etc/my.cnf
```

Inspected server configuration:

```bash
sudo grep -RniE 'datadir|socket|log_error' /etc/my.cnf /etc/my.cnf.d/
```

Important configuration values:

- Data directory: `/var/lib/mysql`
- Socket: `/var/lib/mysql/mysql.sock`
- Log file: `/var/log/mariadb/mariadb.log`
- PID file: `/run/mariadb/mariadb.pid`

### 4. Investigate Service Logs

Checked MariaDB logs:

```bash
sudo journalctl -u mariadb -n 60 --no-pager
```

Identified the error:

```text
Can't start server: can't create PID file: Permission denied
```

### 5. Inspect PID Directory Permissions

Checked directory ownership:

```bash
sudo ls -ld /run/mariadb
```

The directory was owned by `root:mysql`, preventing the MariaDB service user from writing to it.

Verified the MariaDB user:

```bash
id mysql
```

### 6. Fix Directory Ownership

Corrected the directory ownership:

```bash
sudo chown mysql:mysql /run/mariadb
```

Verified the updated permissions:

```bash
sudo ls -ld /run/mariadb
```

### 7. Restart MariaDB

Reset the failed service state and attempted to start MariaDB:

```bash
sudo systemctl reset-failed mariadb
sudo systemctl start mariadb
```

### 8. Verify Service Status

```bash
sudo systemctl status mariadb --no-pager
```

Expected status:

```text
Active: active (running)
```

## Key Learnings

- Troubleshooting Linux services using `systemctl`.
- Inspecting service logs using `journalctl`.
- Understanding MariaDB configuration files.
- Identifying PID file permission issues.
- Understanding Linux file ownership using `chown`.
- Diagnosing service startup failures.

## Conclusion

Investigated the MariaDB startup failure and identified a PID directory ownership issue. Corrected the directory ownership and attempted to restart the service.

This task provided hands-on experience with Linux service management, permissions, and database troubleshooting.
