# MariaDB Server

Currently being migrated from ghsmfgwesdblx1v to ghsmfgwesdblx8v.

## Installation
The MariaDB package repo is configured in `/etc/yum.repos.d/MariaDB.repo` as follows:
```
# MariaDB 10.5 RedHatEnterpriseLinux repository list - created 2024-04-02 19:31 UTC
# https://mariadb.org/download/
[mariadb]
name = MariaDB
# rpm.mariadb.org is a dynamic mirror if your preferred mirror goes offline. See https://mariadb.org/mirrorbits/ for details.
# baseurl = https://rpm.mariadb.org/10.5/rhel/$releasever/$basearch
baseurl = https://ftp.osuosl.org/pub/mariadb/yum/10.5/rhel/$releasever/$basearch
module_hotfixes = 1
# gpgkey = https://rpm.mariadb.org/RPM-GPG-KEY-MariaDB
gpgkey = https://ftp.osuosl.org/pub/mariadb/yum/RPM-GPG-KEY-MariaDB
gpgcheck = 1
```
Note that it is currently pinned to version 10.5. We can then simply install through `yum`.

## config stuff
Server system variables are set in `/etc/my.cnf`.

Port 3306 needs to be opened:
```
firewall-cmd --add-port=3306/tcp 
firewall-cmd --permanent --add-port=3306/tcp
```

## Backup/restore
[`mariabackup` incremental backup and restore](https://mariadb.com/kb/en/incremental-backup-and-restore-with-mariabackup/)

Because the datadir is located in `/data/block` which is owned by root, sudo is required to use mariabackup. Backups are located in `/nas/Mirshahi_t2/db_backup`, which is inaccessible as root. The workaround is to temporarily mount Mirshahi_t2 over CIFS to perform backup/restore.

Using my account as an example:

```bash
# Make mount point in home directory

$ mkdir /home/jzluo1/Mirshahi_t2

# Mount the share

$ sudo mount -t cifs -o username=jzluo1,domain=ghs_ntdomain,gid=8315725,uid=8315725,file_mode=0770,dir_mode=0770 //smtgdcisn03-t2smb-research01.geisinger.edu/Mirshahi_t2 /home/jzluo1/Mirshahi_t2

# do the backup process (incremental or full, see the MariaDB link)

# Unmount share when done (or don't, you do you)
$ sudo umount /home/jzluo1/Mirshahi_t2
```