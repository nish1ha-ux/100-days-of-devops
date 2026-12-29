# Day 07 – Configure SSH Passwordless Authentication

## Objective

The xFusionCorp Industries system administrators needed to configure passwordless SSH authentication from the `thor` user on the jump host to all application servers in the Stratos Datacenter.

The objective was to enable secure SSH access using public-key authentication through the respective server users.

## Implementation

### 1. Verify the Current User

Checked the current user on the jump host:

```bash
whoami
```

Output:

```text
thor
```

### 2. Generate SSH Key Pair

Created the SSH directory and generated an RSA key pair:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t rsa
```

Generated two keys:

- `id_rsa` – Private key
- `id_rsa.pub` – Public key

### 3. Copy Public Key to Application Servers

Used `ssh-copy-id` to transfer the public key to each application server.

**App Server 1:**

```bash
ssh-copy-id tony@stapp01
```

**App Server 2:**

```bash
ssh-copy-id steve@stapp02
```

**App Server 3:**

```bash
ssh-copy-id banner@stapp03
```

Entered the respective server passwords when prompted.

### 4. Configure SSH Key Passphrase

Removed the existing key passphrase to allow direct SSH authentication without repeatedly entering the key passphrase:

```bash
ssh-keygen -p -f ~/.ssh/id_rsa
```

Entered the old passphrase and left the new passphrase empty.

### 5. Verify Passwordless SSH Authentication

Tested SSH connectivity to all three application servers:

```bash
ssh tony@stapp01
ssh steve@stapp02
ssh banner@stapp03
```

Verified that the connections could be established without entering server account passwords.

## Key Learnings

- Understood SSH public-key and private-key authentication.
- Learned to generate RSA key pairs using `ssh-keygen`.
- Learned to transfer public keys using `ssh-copy-id`.
- Configured passwordless SSH authentication between Linux servers.
- Practiced remote server access using SSH.
- Understood the role of SSH key passphrases.

## Important Commands

| Command | Purpose |
|---|---|
| `whoami` | Check current user |
| `ssh-keygen -t rsa` | Generate RSA key pair |
| `ls -la ~/.ssh` | List SSH files |
| `ssh-copy-id user@server` | Copy public key |
| `ssh-keygen -p -f ~/.ssh/id_rsa` | Change or remove key passphrase |
| `ssh user@server` | Connect to remote server |
| `exit` | Close SSH session |

## Status

✅ Completed

**Challenge:** KodeKloud – 100 Days of DevOps

**Day 07 / 100**
