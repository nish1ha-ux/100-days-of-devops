# Day 1: Linux User Setup with Non-Interactive Shell

## Objective
Create a Linux user on Application Server 1 (`stapp01`) with a non-interactive shell so that the account exists but cannot be used for normal interactive login.

## What I Did

**1. Connected to the Application Server using SSH**

```bash
ssh tony@stapp01
```

**2. Created a user named `kareem` with a non-interactive shell**

```bash
sudo useradd -s /sbin/nologin kareem
```

**3. Verified user creation**

```bash
getent passwd kareem
```

Expected output:

```text
kareem:x:1001:1001::/home/kareem:/sbin/nologin
```

## What I Learned

- **SSH:** Securely connects to remote servers.
- **sudo:** Executes commands with administrative privileges.
- **useradd:** Creates a new Linux user.
- **/sbin/nologin:** Prevents normal interactive login.
- **/etc/passwd:** Stores Linux user account information. The last field specifies the login shell.
- **getent passwd:** Retrieves and verifies user account details.

## Issues Faced & Troubleshooting

Initially, I executed the `useradd` command on the Jump Host instead of Application Server 1.

As a result, KodeKloud reported that the user `kareem` did not exist on `stapp01`.

**Solution:**
1. Connected to the correct application server using SSH.
2. Executed the user creation command on `stapp01`.
3. Verified the user using `getent passwd kareem`.
4. Successfully completed the task.

## Key Takeaway

Always verify the target server before executing administrative commands. A user created on one Linux server does not automatically exist on another server.

## Challenge Details

- **Platform:** KodeKloud
- **Challenge:** 100 Days of DevOps
- **Day:** 01
- **Topic:** Linux User Management & Non-Interactive Shells
- **Status:** Completed ✅
