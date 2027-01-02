# Day 11 - Bash Script for Website Archiving

## Objective

Automate website archiving using a Bash script and transfer the generated ZIP archive to the Nautilus Storage Server using passwordless SSH authentication.

## Implementation

### 1. Configure Passwordless SSH

Generated an SSH key on App Server 1 and configured passwordless authentication for the Storage Server.

```bash
ssh-keygen -t rsa
ssh-copy-id natasha@ststor01
```

### 2. Create the Bash Script

Created `/scripts/beta_archive.sh` on App Server 1.

```bash
#!/bin/bash

SOURCE="/var/www/html/beta"
LOCAL_ARCHIVE="/archives/xfusioncorp_beta.zip"
REMOTE_USER="natasha"
REMOTE_HOST="ststor01"
REMOTE_DIR="/archives"

zip -r "$LOCAL_ARCHIVE" "$SOURCE"

scp "$LOCAL_ARCHIVE" "$REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR/"
```

### 3. Make Script Executable

```bash
chmod +x /scripts/beta_archive.sh
```

### 4. Execute the Script

```bash
bash /scripts/beta_archive.sh
```

The script successfully:
- Created `xfusioncorp_beta.zip`.
- Stored the archive in `/archives/` on App Server 1.
- Transferred the archive to `/archives/` on the Storage Server.

### 5. Verify the Remote Archive

```bash
ssh natasha@ststor01
ls -lh /archives/xfusioncorp_beta.zip
```

### 6. Validate ZIP Integrity

```bash
unzip -t /archives/xfusioncorp_beta.zip
```

**Expected output:**

```text
No errors detected in compressed data
```

## Issues Faced and Troubleshooting

### 1. Incorrect SSH Destination Variable

Initially encountered:

```text
ssh: Could not resolve hostname remote_host
```

**Cause:** The `$` symbol was missing before the `REMOTE_HOST` variable in the SCP command.

**Solution:** Corrected the SCP command:

```bash
scp "$LOCAL_ARCHIVE" "$REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR/"
```

### 2. Incorrect File Path While Editing

Initially opened the script using a relative path, causing Vim to open a new file instead of the existing script.

**Solution:** Used the absolute path:

```bash
vi /scripts/beta_archive.sh
```

### 3. ZIP Integrity Verification

Initially entered an incorrect filename while checking the archive, resulting in a file-not-found error.

**Solution:** Re-entered the correct filename and successfully verified the archive using `unzip -t`.

## Key Learnings

- Bash scripting and automation.
- ZIP archive creation.
- Passwordless SSH authentication.
- Secure file transfer using SCP.
- Remote file verification.
- ZIP integrity testing.
- Debugging Bash variable expansion errors.

## Final Verification

- [x] ZIP archive created successfully.
- [x] Passwordless SSH authentication configured.
- [x] SCP transfer completed successfully.
- [x] Remote archive verified on Storage Server.
- [x] ZIP integrity check passed.

## Status

**Completed**
