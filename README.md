# How to Update AdGuard Home on Proxmox VE

![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![AdGuard Home](https://img.shields.io/badge/AdGuard-Home-68BC71?style=for-the-badge&logo=adguard&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-LXC-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-green?style=for-the-badge)

**Author:** Miles Matias

A beginner-friendly guide to safely updating AdGuard Home running inside a Proxmox VE LXC container, preventing common update failures, and verifying DNS functionality.

---

## Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Step 1 - Check Available Disk Space](#step-1---check-available-disk-space)
- [Step 2 - Create a Backup](#step-2---create-a-backup)
- [Step 3 - Update AdGuard Home](#step-3---update-adguard-home)
- [Step 4 - Verify the Update](#step-4---verify-the-update)
- [Troubleshooting Disk Space](#troubleshooting-disk-space)
- [Expanding LXC Storage](#expanding-lxc-storage)
- [Alternative CLI Update Method](#alternative-cli-update-method)
- [Recovering From a Failed Update](#recovering-from-a-failed-update)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Official Documentation](#official-documentation)
- [Support the Channel](#support-the-channel)

---

## Introduction

AdGuard Home is a network-wide DNS filtering solution that helps block advertisements, trackers, and unwanted domains across your network.

Updating AdGuard Home is typically a straightforward process. However, if your Proxmox LXC container does not have enough available storage, the update can fail and potentially leave the application unusable.

I personally experienced this issue in my home lab. One of my previous AdGuard Home updates failed because my LXC container ran out of disk space.

After resolving the storage issue, I wanted to create this guide to help others avoid the same problem.

In this tutorial, we will cover:

- Checking available disk space.
- Creating a Proxmox backup.
- Updating AdGuard Home through the dashboard.
- Verifying that DNS resolution still works.
- Troubleshooting insufficient storage.
- Recovering from a failed update.

> [!NOTE]
> This guide is intended for native AdGuard Home installations running inside a Debian-based Proxmox LXC container. Docker and other installation methods may require different update procedures.

---

## Prerequisites

Before proceeding, make sure you have:

- A working Proxmox VE server.
- AdGuard Home installed inside an LXC container.
- Administrative access to Proxmox.
- Administrative access to AdGuard Home.
- Internet connectivity.
- Sufficient available storage.
- A backup or recovery plan.

> [!IMPORTANT]
> You do not normally need to reboot your Proxmox server or AdGuard Home LXC before performing an update.

AdGuard Home may restart its service during the update. If it is your only DNS server, devices on your network may temporarily lose DNS resolution.

---

## Step 1 - Check Available Disk Space

Before updating, verify that your AdGuard Home container has sufficient available disk space.

### Open the LXC Console

1. Log in to Proxmox VE.
2. Select your AdGuard Home LXC container.
3. Click **Console**.
4. Log in as root or use an account with sudo privileges.

Run the following command:

```bash
df -h /
```

### Example Output

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/loop0      7.8G  2.3G  5.1G  31% /
```

| Column | Description |
|--------|-------------|
| Size | Total filesystem capacity |
| Used | Storage currently being used |
| Avail | Available storage |
| Use% | Percentage of storage being used |
| Mounted on | Filesystem mount location |

The output above is an illustrative example.

### Check Available Inodes

You can also check whether the filesystem has sufficient available inodes.

```bash
df -i /
```

If AdGuard Home or its temporary directory uses a separate filesystem, check those locations as well:

```bash
df -h /opt/AdGuardHome /tmp
```

> [!TIP]
> I personally recommend having at least 2 GiB of available disk space before updating. This is a conservative home lab recommendation, not an official AdGuard Home requirement.

The update process requires temporary storage to download, extract, and install the new version.

If your filesystem is nearly full, resolve the storage issue before continuing.

---

## Step 2 - Create a Backup

Creating a backup before updating is highly recommended, especially when working with an important network service such as DNS.

### Create a Proxmox Backup

1. Log in to Proxmox VE.
2. Select your AdGuard Home LXC.
3. Navigate to **Backup**.
4. Click **Backup now**.
5. Select your backup storage.
6. Select an appropriate backup mode.
7. Click **Backup**.
8. Verify that the backup completes successfully.

### Optional: Create a Snapshot

If your Proxmox storage supports snapshots:

1. Select your AdGuard Home LXC.
2. Navigate to **Snapshots**.
3. Click **Take Snapshot**.
4. Enter the following name:

```text
before-adguard-update
```

5. Add an optional description.
6. Create the snapshot.

> [!IMPORTANT]
> A snapshot is useful for quickly rolling back changes, but it is not a replacement for a separate backup. Verify that any additional storage containing important AdGuard data is included in your backup strategy. Bind mounts are not included in normal Proxmox LXC backups.

---

## Step 3 - Update AdGuard Home

Once you have verified your available storage and created a backup, you are ready to update AdGuard Home.

### Update Through the Web Interface

1. Open your AdGuard Home dashboard.
2. Log in using your administrative credentials.
3. Locate the available update notification.
4. Review the release notes.
5. Click **Update now**.
6. Allow the update process to complete.
7. Refresh the dashboard if necessary.

You can review the latest available releases here:

https://github.com/AdguardTeam/AdGuardHome/releases

> [!NOTE]
> The dashboard may temporarily become unavailable while AdGuard Home updates and restarts its service.

> [!WARNING]
> Do not shut down the container, restart the Proxmox host, or launch another update while the update process is running.

For a native installation, you do not need to reinstall AdGuard Home or rerun the original installation script.

---

## Step 4 - Verify the Update

After the update completes, verify that AdGuard Home is running correctly.

### Verify the Installed Version

Open the Proxmox LXC console and run:

```bash
/opt/AdGuardHome/AdGuardHome --version
```

This displays the currently installed AdGuard Home version.

### Verify the Service Status

```bash
systemctl status AdGuardHome --no-pager
```

Alternatively:

```bash
systemctl is-active AdGuardHome
```

Expected output:

```text
active
```

These commands assume the standard native installation path and service name.

### Test DNS Resolution

From another computer on your local network, open Command Prompt, PowerShell, or Terminal.

```bash
nslookup example.com 192.168.1.10
```

Replace `192.168.1.10` with the actual IP address of your AdGuard Home server.

### Verify the Dashboard

Return to your AdGuard Home dashboard and confirm:

- [ ] The new version is installed.
- [ ] AdGuard Home protection is enabled.
- [ ] DNS queries are being processed.
- [ ] Your existing filters are still configured.
- [ ] A domain covered by your blocking rules is still blocked.
- [ ] Devices can access the internet.
- [ ] New DNS requests appear in the Query Log, if logging is enabled.

> [!TIP]
> Successfully installing an update does not necessarily mean the service is functioning correctly. Always test DNS resolution from another device.

---

## Troubleshooting Disk Space

One issue I previously encountered when updating AdGuard Home was the following error:

```text
no space left on device
```

This indicates that the update process could not allocate the required storage or filesystem resources.

### Check Available Storage

```bash
df -h /
```

Check available inodes:

```bash
df -i /
```

### Identify Large Directories

```bash
du -h -x --max-depth=1 /opt /var 2>/dev/null | sort -h
```

This command helps identify directories consuming storage without deleting anything.

### Clear Downloaded Package Cache

For Debian-based containers, you can clear downloaded APT package files:

```bash
apt clean
```

Check the available storage again:

```bash
df -h /
```

> [!WARNING]
> Do not randomly delete files from the AdGuard Home installation directory. These files may contain your configuration, DNS filters, statistics, query logs, or recovery files.

If clearing unnecessary files does not provide enough space, consider expanding your LXC storage.

---

## Expanding LXC Storage

If your LXC container does not have enough disk space, you can increase its allocated storage through Proxmox VE.

Verify your backup and confirm that the underlying Proxmox storage has sufficient capacity before proceeding.

### Method 1 - Proxmox Web Interface

1. Log in to Proxmox VE.
2. Select your AdGuard Home LXC.
3. Navigate to **Resources**.
4. Select **Root Disk**.
5. Click **Volume Action** or **Resize disk**.
6. Enter the additional storage you want to allocate.
7. Confirm the changes.

Menu names may vary depending on your Proxmox version and storage configuration.

### Example Storage Expansion

| Configuration | Original Size | New Size |
|---------------|---------------|----------|
| Root Disk | 4 GiB | 8 GiB |
| Root Disk | 8 GiB | 12 GiB |
| Root Disk | 8 GiB | 16 GiB |

These are examples, not required configurations.

### Method 2 - Proxmox Command Line

Run these commands from the **Proxmox host shell**, not from inside the AdGuard Home container.

List your containers:

```bash
pct list
```

Check the container configuration:

```bash
pct config 105
```

Increase the root disk by 4 GiB:

```bash
pct resize 105 rootfs +4G
```

Replace `105` with your actual AdGuard Home container ID.

> [!IMPORTANT]
> The `+4G` argument adds 4 GiB to the existing disk. It does not set the total disk size to 4 GiB. Disk expansion is generally not reversible using the same command.

Use either the GUI method or the CLI method. You do not need to perform both.

### Verify the New Disk Size

Return to the AdGuard Home LXC console:

```bash
df -h /
```

Confirm that the filesystem reflects the additional available storage.

If the filesystem has not expanded as expected, investigate the storage configuration before continuing.

Once the storage issue has been resolved and AdGuard Home is healthy, you can retry the update.

---

## Alternative CLI Update Method

<details>
<summary>Click to expand the command-line update instructions</summary>

AdGuard Home also supports updating through its command-line interface for native installations.

Before proceeding, verify that:

- You have sufficient available disk space.
- You have a recent backup.
- Another update is not already running.

Navigate to the AdGuard Home installation directory:

```bash
cd /opt/AdGuardHome
```

Run the built-in updater:

```bash
./AdGuardHome --update -v
```

Verify the installed version:

```bash
./AdGuardHome --version
```

Check the service status:

```bash
systemctl is-active AdGuardHome
```

This is an alternative to updating through the web interface. You do not need to perform both methods.

The command-line updater will not resolve an insufficient disk space issue.

</details>

---

## Recovering From a Failed Update

<details>
<summary>Click to expand the recovery instructions</summary>

If AdGuard Home is not functioning correctly after an update, begin by checking its service status.

```bash
systemctl status AdGuardHome --no-pager
```

### Review Service Logs

```bash
journalctl -u AdGuardHome -n 50 --no-pager
```

### Check Available Storage

```bash
df -h /
```

Look for errors related to:

- Insufficient disk space.
- File permissions.
- Failed downloads.
- Network connectivity.
- Service startup failures.

### Restart the AdGuard Home Service

After resolving the underlying issue and confirming that the updater is no longer running, you can restart the service.

```bash
systemctl restart AdGuardHome
```

Verify that it is running:

```bash
systemctl is-active AdGuardHome
```

### Restore a Snapshot or Backup

If you are unable to recover AdGuard Home:

1. Open Proxmox VE.
2. Select your AdGuard Home container.
3. Navigate to **Snapshots** or **Backup**.
4. Select your known-good recovery point.
5. Perform the appropriate rollback or restoration.
6. Verify that AdGuard Home and DNS resolution are working.

> [!WARNING]
> Restoring a backup or rolling back a snapshot may discard changes made after the recovery point was created. Avoid running two restored containers with the same IP address.

</details>

---

## Frequently Asked Questions

### Do I need to reboot Proxmox before updating AdGuard Home?

No. Updating AdGuard Home does not normally require restarting the Proxmox host.

### Do I need to reboot the LXC container before updating?

No. AdGuard Home's built-in updater handles the application update and service restart.

### Will rebooting fix insufficient disk space?

Not necessarily. A reboot does not increase the allocated capacity of your LXC container.

You should identify what is consuming storage, remove unnecessary files safely, or expand the container's root disk.

### Can I update AdGuard Home using apt upgrade?

Not for a typical standalone AdGuard Home installation.

Running `apt upgrade` updates installed operating system packages. AdGuard Home has its own application updater.

### Will updating remove my existing settings?

A normal successful update should preserve your existing configuration and filters. However, creating a backup is always recommended.

### Will my internet stop working during the update?

Your internet connection may still be operational, but DNS resolution could temporarily become unavailable if AdGuard Home is your only DNS server.

Schedule updates during a time when a brief interruption is acceptable.

### How much storage should I allocate to AdGuard Home?

This depends on your query volume, logging configuration, statistics retention, and other installed software.

For a typical home lab, I recommend monitoring storage usage regularly and maintaining enough free space for future updates.

---

## Quick Reference Commands

### Run Inside the AdGuard Home LXC

| Command | Purpose |
|---------|---------|
| `df -h /` | Check available storage |
| `df -i /` | Check available inodes |
| `apt clean` | Clear downloaded package cache |
| `systemctl status AdGuardHome` | Check service status |
| `systemctl is-active AdGuardHome` | Verify the service is active |
| `systemctl restart AdGuardHome` | Restart the service |
| `journalctl -u AdGuardHome -n 50` | Review recent service logs |
| `/opt/AdGuardHome/AdGuardHome --version` | Check installed version |
| `/opt/AdGuardHome/AdGuardHome --update -v` | Update using the CLI |

### Run From the Proxmox Host

| Command | Purpose |
|---------|---------|
| `pct list` | List LXC containers |
| `pct config 105` | Display container configuration |
| `pct resize 105 rootfs +4G` | Expand container root disk |

Replace example container IDs with your actual container ID.

---

## Final Thoughts

Updating AdGuard Home is normally a simple process, but my previous experience taught me the importance of checking available storage before performing application updates.

You do not need to rebuild your entire container every time an update fails.

Understanding how to check storage, review logs, create backups, and troubleshoot services is an important skill for anyone learning IT, Linux administration, networking, or home lab management.

### Best Practices

- Monitor available disk space regularly.
- Create backups before significant updates.
- Review application release notes.
- Keep your applications and operating systems maintained.
- Verify services after every update.
- Document your troubleshooting process.

---

## Official Documentation

- [AdGuard Home Official Repository](https://github.com/AdguardTeam/AdGuardHome)
- [AdGuard Home Documentation](https://adguard-dns.io/kb/adguard-home/getting-started/)
- [AdGuard Home Releases](https://github.com/AdguardTeam/AdGuardHome/releases)
- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox LXC Container Management](https://pve.proxmox.com/pve-docs/pct.1.html)
- [Proxmox Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
- [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/)

---

## Support the Channel

If this guide helped you, consider subscribing to my YouTube channel and giving this repository a star!

I create beginner-friendly content covering:

- Home lab projects
- Proxmox VE
- Networking
- Linux administration
- Self-hosted applications
- IT certifications
- Entry-level IT careers

### Subscribe to My YouTube Channel

https://bit.ly/2YIblJE

### Explore My Other Home Lab Projects

https://github.com/milesmatias/home-lab

### Buy Me a Coffee

https://buymeacoffee.com/milesmatias

### Support the Channel

https://cash.app/$MilesMatias

---

**Created by Miles Matias**

Learn. Build. Troubleshoot. Repeat.

If you found this tutorial helpful, please consider giving this repository a star!
