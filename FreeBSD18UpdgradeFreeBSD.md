## [Upgrade/Update FreeBSD](https://docs.freebsd.org/en/books/handbook/cutting-edge/)

### Update FreeBSD
Even if you are upgrading to a different FreeBSD release you must first update the current FreeBSD, i.e, apply all the current patches.

```
freebsd-update fetch
freebsd-update install
```
then, reboot to enter the updated system.

1. Do you need to reboot
   ```
   freebsd-version -k && uname -r
   ```
   If same outputs you don't need to reboot.
2. Automatically check (and download) for patches daily by entering the below statement in `vi /etc/crontab`
   ```
   @daily                                  root    freebsd-update cron
   ```
   To install the downloaded updates manually run the command
   ```
   freebsd-update install
   ```
4. Rollback the current update
   ```
   freebsd-update rollback
   ```

### Upgrade FreeBSD
1. Run the command
   ```
   freebsd-update -r X.Y-RELEASE upgrade
   ```
2. Apply/install the downloads
  ```
  freebsd-update install
  ```
3. Upgrade installed packages
   ```
   pkg-static upgrade -f
   ```
   * upgrade installed ports
     ```
     portmaster -af
     ```
4. Tie up loose ends
  ```
  freebsd-update install
  ```

### Update documentation
1. Download the source
   ```
   git clone https://git.FreeBSD.org/doc.git /usr/doc
   ```
2. Update
   ```
   cd /usr/doc
   make
   ```
3. Fetch future source update
   ```
   cd /usr/doc
   git pull
   ```

### Clear disk space
Updating FreeBSD overtime can lead to limited disk space because of the Boot Environments (BE) created automatically by the system during updates, rather than ordinary data snapshots.
1. Check current status
   ```
   bectl list
   ```
2. Delete old booth environments

   **NEVER destroy** `default` (this is the current active environment marked with `NR` under Active and mounted at /)

   2.1. Target the biggest offenders
   ```
   bectl destroy 14.2-RELEASE-p1_2025-04-15_055127
   ```
   Delete old ones safely one by one.
   
   2.2. `bectl destroy` fails

   Older BE's (like 13.x or 14.x) may not be possible to destroy using `bectl` (because of slight metada mismatch). You can force ZFS to delete using the command
   ```
   zfs destroy <name>
   ```
3. Verify freed space
   ```
   bectl list -D
   df -h
   ```
   or check ZFS's overall space usage
   ```
   zfs list -o space <poolname>/ROOT
   ```
### [Optional] Get disk info
1. List all disks
   ```
   geom disk list
   ```
2. Query specific disk
   ```
   diskinfo -v nda0
   ```
3. See all mounted file systems
   ```
   df
   df -h  # human-readable
   ```
