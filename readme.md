# Jellyfin SMB Share Mount Guide

## Overview

This guide explains how to mount a Windows SMB share on Ubuntu so that Jellyfin can access media stored on another machine.

Example share:

\\192.168.1.227\D

Mounted locally as:

/mnt/smbshare

---

## Install CIFS Support

```bash
sudo apt update
sudo apt install cifs-utils
```

---

## Create a Mount Point

```bash
sudo mkdir -p /mnt/smbshare
```

---

## Manual Mount

```bash
sudo mount -t cifs //192.168.1.227/D /mnt/smbshare -o username=andy
```

Verify:

```bash
ls /mnt/smbshare
```

---

## Store Credentials Securely

Create a credentials file:

```bash
sudo mkdir -p /etc/samba
sudo nano /etc/samba/credentials-media
```

Contents:

```text
username=andy
password=YOUR_PASSWORD
```

Secure the file:

```bash
sudo chmod 600 /etc/samba/credentials-media
```

---

## Permanent Mount via fstab

Edit:

```bash
sudo nano /etc/fstab
```

Add:

```text
//192.168.1.227/D /mnt/smbshare cifs credentials=/etc/samba/credentials-media,iocharset=utf8,uid=jellyfin,gid=jellyfin,file_mode=0775,dir_mode=0775,nofail 0 0
```

Test:

```bash
sudo mount -a
```

Check:

```bash
df -h
```

---

## Jellyfin Library Setup

In Jellyfin:

Dashboard → Libraries → Add Media Library

Use paths such as:

```text
/mnt/smbshare/Movies
/mnt/smbshare/TV Shows
/mnt/smbshare/Music
```

---

## Troubleshooting

### Check Mount

```bash
mount | grep smbshare
```

### Check Permissions

```bash
ls -la /mnt/smbshare
```

### Unmount

```bash
sudo umount /mnt/smbshare
```

### Reload fstab

```bash
sudo mount -a
```

---

## Example Network Layout

Internet
    |
    v
Windows File Server (192.168.1.227)
    |
    v
SMB Share (D:)
    |
    v
Ubuntu Jellyfin Server (192.168.1.188)
    |
    v
/mnt/smbshare
    |
    v
Jellyfin Libraries
