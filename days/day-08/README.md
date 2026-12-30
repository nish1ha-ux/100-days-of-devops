# Day 08 – Install Ansible

## Objective

The Nautilus DevOps team decided to use Ansible for automation and configuration management across the Stratos Datacenter.

The objective was to install Ansible version `4.7.0` on the jump host using `pip3` only and ensure that the Ansible binary was globally accessible to all users through the default system PATH.

## Implementation

### 1. Install Ansible

Installed the required Ansible version using pip3:

```bash
sudo pip3 install ansible==4.7.0
```

### 2. Verify Ansible Installation

Checked the installed Ansible package version:

```bash
pip3 show ansible
```

Confirmed:

```text
Name: ansible
Version: 4.7.0
```

### 3. Verify Ansible Binary Location

Checked whether Ansible was available through the system PATH:

```bash
which ansible
```

Output:

```text
/usr/local/bin/ansible
```

### 4. Verify Ansible Version

Executed:

```bash
ansible --version
```

Output confirmed:

```text
ansible [core 2.11.12]
```

The installed Ansible package version was `4.7.0`, with Ansible Core `2.11.12`.

## Key Learnings

- Understood Ansible as an automation and configuration management tool.
- Learned to install Python packages using pip3.
- Installed a specific Ansible version.
- Verified installed package versions using `pip3 show`.
- Learned to check executable paths using `which`.
- Understood the importance of the system PATH for global command accessibility.
- Explored the relationship between Ansible and Ansible Core.

## Important Commands

| Command | Purpose |
|---|---|
| `sudo pip3 install ansible==4.7.0` | Install specific Ansible version |
| `pip3 show ansible` | Check installed package details |
| `which ansible` | Locate Ansible executable |
| `ansible --version` | Verify Ansible version |

## Status

✅ Completed

**Challenge:** KodeKloud – 100 Days of DevOps

**Day 08 / 100**
