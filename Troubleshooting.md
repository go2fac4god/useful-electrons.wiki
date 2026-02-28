Verify Aux 6 feed from the soundboard is unmuted.

- Check network connection (wired preferred, but try Wi-Fi if having issues).
- Confirm camera IP address is reachable (e.g., ping 192.168.x.x).
- Ensure laptop is plugged in (no battery power).

- OBC Camera Media Source → Input: rtsp://<camera-address>/stream
- Check **Audio Input Capture** for Aux 6 feed.

## 🧰 Troubleshooting Quick Notes

| Issue                 | Possible Cause                  | Quick Fix                                |
| --------------------- | ------------------------------- | ---------------------------------------- |
| No video in OBS       | RTSP URL typo or camera offline | Check camera IP / reboot camera          |
| No audio              | Aux 6 muted or wrong input      | Verify soundboard routing / input device |
| Lag or stutter        | Network congestion              | Lower bitrate or use wired connection    |
| Desynced audio        | Network delay                   | Add sync offset in OBS (Audio settings)  |
| Facebook stream drops | Key expired or poor connection  | Refresh stream key / restart OBS         |