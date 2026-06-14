# Linux User, Group, and Permission Management

## Overview

Linux uses users, groups, and file permissions to control access to system resources. Understanding these concepts is fundamental for Linux system administration, DevOps engineering, cloud infrastructure management, and security.

This document summarizes common commands, practical examples, and key concepts related to user management, group management, and file permissions.

---

# User Management

## Create a User

Create a basic user:

```bash
sudo useradd username
```

Create a user with a home directory and default shell:

```bash
sudo useradd -m -s /bin/bash username
```

Create a user with a specific UID:

```bash
sudo useradd -u 1500 username
```

Create a user with a description:

```bash
sudo useradd -c "Full Name" username
```

Set or change a user's password:

```bash
sudo passwd username
```

---

## Modify a User

Change a user's home directory:

```bash
sudo usermod -d /new/home/directory username
```

Change a user's shell:

```bash
sudo usermod -s /bin/zsh username
```

Lock a user account:

```bash
sudo usermod -L username
```

Unlock a user account:

```bash
sudo usermod -U username
```

---

## Delete a User

Delete a user but keep the home directory:

```bash
sudo userdel username
```

Delete a user and their home directory:

```bash
sudo userdel -r username
```

---

## View User Information

List all users:

```bash
cat /etc/passwd
```

Show current user:

```bash
whoami
```

Display a user's UID, GID, and groups:

```bash
id username
```

Display all user accounts using the system database:

```bash
getent passwd
```

---

# Group Management

## Create a Group

Create a new group:

```bash
sudo groupadd groupname
```

Create a group with a specific GID:

```bash
sudo groupadd -g 2000 groupname
```

---

## Add Users to a Group

Add a user to a group:

```bash
sudo usermod -aG groupname username
```

Add a user to multiple groups:

```bash
sudo usermod -aG group1,group2,group3 username
```

---

## Remove a User from a Group

```bash
sudo gpasswd -d username groupname
```

---

## Change a User's Primary Group

```bash
sudo usermod -g groupname username
```

---

## Delete a Group

```bash
sudo groupdel groupname
```

---

## View Group Information

List all groups:

```bash
cat /etc/group
```

Show groups for a specific user:

```bash
groups username
```

Display group information from the system database:

```bash
getent group
```

---

# Linux File Permissions

Linux permissions determine who can read, modify, or execute files and directories.

## Permission Types

| Permission | Symbol | Value |
| ---------- | ------ | ----- |
| Read       | r      | 4     |
| Write      | w      | 2     |
| Execute    | x      | 1     |

Permissions are assigned to:

* Owner (User)
* Group
* Others

---

## Common Permission Examples

| Numeric | Symbolic  | Meaning                                     |
| ------- | --------- | ------------------------------------------- |
| 755     | rwxr-xr-x | Common for executable files and directories |
| 644     | rw-r--r-- | Common for regular files                    |
| 700     | rwx------ | Owner has full access                       |
| 600     | rw------- | Private file                                |
| 777     | rwxrwxrwx | Full access for everyone (not recommended)  |

---

# Changing Permissions with chmod

## Symbolic Method

Add execute permission for owner:

```bash
chmod u+x filename
```

Remove write permission for group:

```bash
chmod g-w filename
```

Add read permission for others:

```bash
chmod o+r filename
```

Set exact permissions:

```bash
chmod u=rwx,g=rx,o=r filename
```

Apply to all users:

```bash
chmod a+x filename
```

---

## Numeric Method

```bash
chmod 755 filename
chmod 644 filename
chmod 600 filename
chmod 700 filename
```

---

# Ownership Management

## Change File Owner

```bash
sudo chown username filename
```

---

## Change Owner and Group

```bash
sudo chown username:groupname filename
```

---

## Change Group Ownership Only

```bash
sudo chown :groupname filename
```

or

```bash
chgrp groupname filename
```

---

## Recursive Ownership Changes

```bash
sudo chown -R username:groupname directory/
```

---

# Special Permissions

## SUID (Set User ID)

Allows a file to run with the permissions of its owner.

```bash
chmod u+s filename
```

Numeric:

```bash
chmod 4755 filename
```

---

## SGID (Set Group ID)

Allows files created inside a directory to inherit the directory's group.

```bash
chmod g+s directory
```

Numeric:

```bash
chmod 2755 directory
```

---

## Sticky Bit

Commonly used on shared directories.

Only the file owner can delete their files.

```bash
chmod +t directory
```

Numeric:

```bash
chmod 1777 directory
```

Example:

```bash
ls -ld /tmp
```

---

# Verification and Troubleshooting Commands

Show file permissions:

```bash
ls -l
```

Show directory permissions:

```bash
ls -ld directory_name
```

Display detailed file information:

```bash
stat filename
```

Display current groups:

```bash
groups
```

Display current user information:

```bash
id
```

Check current umask:

```bash
umask
```

---

# Password Management

Set password expiration to 90 days:

```bash
sudo chage -M 90 username
```

View password status:

```bash
sudo passwd -S username
```

---

# Practical DevOps Scenario

## Shared Deployment Directory

A DevOps team needs a shared deployment directory where multiple engineers can manage application releases.

### Step 1: Create a Group

```bash
sudo groupadd devops
```

### Step 2: Add Users

```bash
sudo usermod -aG devops alice
sudo usermod -aG devops bob
```

### Step 3: Create Deployment Directory

```bash
sudo mkdir /opt/deployments
```

### Step 4: Assign Group Ownership

```bash
sudo chown :devops /opt/deployments
```

### Step 5: Configure Permissions

```bash
sudo chmod 2770 /opt/deployments
```

### Result

* Only authorized users can access the directory.
* New files inherit the devops group automatically.
* Team members can collaborate securely.

---

# Interview Notes

### What is the difference between a user and a group?

A user represents an individual account. A group is a collection of users used to simplify permission management.

---

### What does chmod 755 mean?

Owner:

* Read
* Write
* Execute

Group:

* Read
* Execute

Others:

* Read
* Execute

---

### Why is chmod 777 dangerous?

It grants read, write, and execute permissions to everyone, increasing the risk of accidental modification or malicious activity.

---

### What is the purpose of SGID on a directory?

It ensures that newly created files inherit the directory's group ownership, which is useful for team collaboration.

---

### What is the difference between chmod, chown, and chgrp?

* chmod changes permissions.
* chown changes ownership.
* chgrp changes group ownership.

---

# Key Takeaways

* Users and groups provide access control.
* File permissions determine who can access resources.
* Ownership affects file management and security.
* Special permissions (SUID, SGID, Sticky Bit) provide advanced access control mechanisms.
* Proper permission management is critical for Linux administration, DevOps workflows, and cloud infrastructure security.

