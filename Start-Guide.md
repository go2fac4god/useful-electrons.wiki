How to stream and record service at Faith Alliance Church, Goldsboro, NC.
Uses **OBS on Windows**, with an **RTSP network camera (audio from Aux 6 on the soundboard)**, **Kdenlive** for post-editing, **Facebook Live** streaming, and **YouTube uploads (full + sermon-only)**.

---

## Pre-Service Setup

### 🔌 Hardware & Network

* [ ] Turn on [[FAC equipment turn on checklist|equipment]].
	* [ ] Main Power Switch inside sound booth, Furman box
	* [ ] Power Strips on stage, 2x
	* [ ] Main Speakers, inside Pastor's office
	* [ ] Camera On (FoMako, PTZ camera, silver)
* [ ] [[FAC Troubleshooting Equipment|Troubleshooting]]

### 🎛️ Audio & Video Check (OBS)
![[OBS_Studio_Logo.svg 1.png]]
* [ ] Open **OBS Studio**
	* [ ] Scene: *Main with Logo*
	* [ ] Verify video shows
* [ ] 
  * [ ] `Media Source → Input: rtsp://<camera-address>/stream`
* [ ] Check **Audio Input Capture** for Aux 6 feed.

  * [ ] Levels move during mic/sound test.
  * [ ] Audio sync offset adjusted if needed.
* [ ] Preview **scene transitions** (Intro → Service → Sermon → Outro).

### 🖥️ Stream & Record Settings

* [ ] Verify **Facebook Live stream key** is current (update weekly if needed).
* [ ] Confirm **Stream Destination:** Facebook Live (Settings → Stream).
* [ ] Confirm **Recording Path:** `C:\Church\Recordings\YYYY-MM-DD\`
* [ ] Output → Recording Format: `MKV` (safer if OBS crashes).
* [ ] Recording Quality: High Quality, Medium File Size.
* [ ] Encoder: Hardware (if available).

### 🎚️ Final Sound Check

* [ ] Pastor’s mic active and balanced with music.
* [ ] Check livestream preview on **monitor speakers** or **phone**.
* [ ] Silence notifications / disable Windows sounds.

---

## 🎬 During Service

* [ ] Start **recording first**, then **start streaming**.
* [ ] Watch OBS **CPU usage (<50%)** and **Dropped Frames (<1%)**.
* [ ] Monitor **audio meters** throughout the service.
* [ ] Switch scenes appropriately:

  * [ ] Opening slide or intro loop.
  * [ ] Worship (wide camera).
  * [ ] Sermon (tight on pulpit).
  * [ ] Closing announcements / outro slide.
* [ ] Make a **note of sermon start/end times** for later trimming.

---

## 💾 Post-Service Tasks

### 🛠️ File Management

* [ ] Stop **stream**, then **stop recording**.
* [ ] Confirm video file saved correctly (play briefly).
* [ ] Rename file:

  * Full: `YYYY-MM-DD_FullService.mkv`
  * Sermon: `YYYY-MM-DD_Sermon.mkv` (after edit)

### 🎞️ Editing in Kdenlive

* [ ] Import full recording into **Kdenlive**.
* [ ] Trim sermon start/end based on notes.
* [ ] Add title card, scripture overlay, and fade transitions.
* [ ] Export:

  * Full Service → `MP4 1080p30`
  * Sermon Only → `MP4 1080p30`
* [ ] Verify audio and video sync in exported files.

---

## 🌐 Upload & Archive

### 📡 Facebook Live

* [ ] Verify livestream archived automatically.
* [ ] Add description, tags, and timestamp comments if desired.

### 📺 YouTube Uploads

* [ ] Upload **Full Service** to “Church Services” playlist.

  * [ ] Add title: `Full Service – <Date>`
  * [ ] Include description, scripture references, and hashtags.
* [ ] Upload **Sermon Only** to “Sermons” playlist.

  * [ ] Add title: `<Sermon Title> – <Date>`
  * [ ] Add thumbnail and end screen.
* [ ] Set both videos to **Public** and verify playback quality.

### 🗂️ Archival

* [ ] Copy original MKV + project files to backup drive or NAS.
* [ ] Optional: Convert MKV to MP4 for long-term storage (`OBS → Remux`).
* [ ] Update **video log spreadsheet** (date, preacher, message title, links).

---

## 🧰 Troubleshooting Quick Notes

| Issue                 | Possible Cause                  | Quick Fix                                |
| --------------------- | ------------------------------- | ---------------------------------------- |
| No video in OBS       | RTSP URL typo or camera offline | Check camera IP / reboot camera          |
| No audio              | Aux 6 muted or wrong input      | Verify soundboard routing / input device |
| Lag or stutter        | Network congestion              | Lower bitrate or use wired connection    |
| Desynced audio        | Network delay                   | Add sync offset in OBS (Audio settings)  |
| Facebook stream drops | Key expired or poor connection  | Refresh stream key / restart OBS         |
