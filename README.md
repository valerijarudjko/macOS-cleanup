# macOS System Data Cleanup
- Fix macOS “System Data” / “Other Storage” taking tens of GB without deleting personal files.
- This method safely forces macOS to purge logs, caches, temporary files and hidden storage — the same maintenance tasks macOS normally runs automatically.
- No third-party cleaners required.

--------

### Mac storage space is usually:
- log archives
- stale system caches
- Spotlight journals
- temporary update files
- /private/var junk
- .fseventsd history
- purgeable storage

------

## Safe Fix
Run the built-in macOS maintenance scripts:
```bash
sudo launchctl start com.apple.periodic-daily
sudo launchctl start com.apple.periodic-weekly
sudo launchctl start com.apple.periodic-monthly
```
Then reboot:
```bash
sudo shutdown -r now
```

Check Disk Space
```bash
df -h /
```
-------

### Prevent it happening again
Run once every 1–2 months

------
### Do NOT do this
Never manually delete:
- /private/var
- .fseventsd
- /System
You can break Spotlight, backups, or macOS itself.

-----
#### Why this works
- macOS keeps purgeable data and logs to speed up the system.
- Sometimes cleanup doesn't trigger automatically.
- These commands manually trigger Apple's own maintenance routines.

----
#### License - MIT
