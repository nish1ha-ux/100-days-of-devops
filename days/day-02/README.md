# Day 2: Temporary Linux User Setup with Expiry

## Objective
Create a temporary Linux user on Application Server 1 (`stapp01`) and configure an account expiry date to ensure access is limited to a specific duration.

## Task Details
- **Server:** Application Server 1 (`stapp01`)
- **Username:** `james`
- **Account Expiry Date:** `2026-12-07`

## What I Did

### 1. Connected to the Application Server

```bash
ssh tony@stapp01
```

### 2. Created a User with an Expiry Date

```bash
sudo useradd -e 2026-12-07 james
```

### 3. Verified User Creation

```bash
id james
```

### 4. Verified Account Expiry

```bash
sudo chage -l james
```

Expected expiry information:

```text
Account expires : Dec 07, 2026
```

## What I Learned

- **useradd:** Creates a new Linux user account.
- **-e:** Sets the account expiration date.
- **chage:** Manages and displays user password aging information.
- **chage -l:** Displays account aging details, including expiry date.
- **Temporary User Accounts:** Useful for providing limited-duration access to developers, contractors, and temporary employees.

## Issues Faced & Troubleshooting

No major issues encountered.

**Important observation:** The expiry date specified in the task was December 7, 2026, which was already in the past relative to the execution date (December 21, 2026). The exact date was retained as specified by the lab.

## Key Takeaway

Linux provides built-in account management utilities to control how long a user account remains valid. Using `useradd -e` helps administrators manage temporary access without manually deleting accounts.

## Challenge Details

- **Platform:** KodeKloud Engineer
- **Challenge:** 100 Days of DevOps
- **Day:** 02
- **Topic:** Linux User Management & Account Expiry
- **Status:** Completed ✅
