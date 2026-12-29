# Day 4: Script Execution Permissions in Linux

## Objective
Grant executable permissions to the Bash script `/tmp/xfusioncorp.sh` on Application Server 1 (`stapp01`), ensuring that all users can execute it directly.

## What I Did

### 1. Connected to Application Server 1

```bash
ssh tony@stapp01
```

### 2. Checked Existing File Permissions

```bash
ls -l /tmp/xfusioncorp.sh
```

Initially, the file had no read or execute permissions for any user.

### 3. Added Executable Permissions

Initially, I ran:

```bash
sudo chmod a+x /tmp/xfusioncorp.sh
```

This added execute permission for all users.

However, direct execution resulted in a `Permission denied` error because the script also lacked read permissions.

### 4. Fixed the Permissions

Added both read and execute permissions for everyone.

```bash
sudo chmod a+rx /tmp/xfusioncorp.sh
```

### 5. Verified the Permissions

```bash
ls -l /tmp/xfusioncorp.sh
```

Expected permissions:

```text
-r-xr-xr-x
```

### 6. Tested Direct Execution

```bash
/tmp/xfusioncorp.sh
```

## What I Learned

- **chmod:** Changes file and directory permissions in Linux.
- **a:** Represents all users (owner, group, and others).
- **+x:** Adds execute permission.
- **+r:** Adds read permission.
- **a+rx:** Adds read and execute permissions for everyone.
- **ls -l:** Displays file permissions and ownership.
- **Permission Denied:** Can occur when the required file permissions are missing.

## Issues Faced & Troubleshooting

**Issue:** After executing `chmod a+x`, running the script directly resulted in:

```text
/bin/bash: /tmp/xfusioncorp.sh: Permission denied
```

**Reason:** The script had execute permissions but lacked read permissions.

**Solution:** Added read and execute permissions for all users.

```bash
sudo chmod a+rx /tmp/xfusioncorp.sh
```

## Key Takeaway

Linux file permissions control who can read, modify, and execute files. Using `chmod` correctly is essential for managing script execution and maintaining proper access control in DevOps environments.

## Challenge Details

- **Platform:** KodeKloud Engineer
- **Challenge:** 100 Days of DevOps
- **Day:** 04
- **Topic:** Linux File Permissions & Script Execution
- **Status:** Completed ✅
