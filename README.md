# MediaMTX Esports Relay Server

Server relay streaming menggunakan **MediaMTX** untuk kebutuhan **broadcast esports observer**.

Arsitektur sistem:

Observer OBS → VPS MediaMTX → OBS Switcher → Youtube / Platform Streaming

Server ini berfungsi sebagai **relay stream antar lokasi berbeda** agar koneksi observer tetap stabil.

---

# 1. Update Sistem VPS

Update sistem Ubuntu terlebih dahulu.

```
sudo apt update
sudo apt upgrade -y
```

---

# 2. Unduh MediaMTX

Download MediaMTX dari repository GitHub.

Repository:
https://github.com/bocahbarbar/mediamtx

Unduh file terbaru:

```
wget https://github.com/bluenviron/mediamtx/releases/download/v1.15.6/mediamtx_v1.15.6_linux_amd64.tar.gz
```

---

# 3. Extract File

```
mkdir mediamtx
tar -xvzf mediamtx_v1.15.6_linux_amd64.tar.gz -C mediamtx
cd mediamtx
```

File yang dihasilkan:

```
mediamtx
mediamtx.yml
LICENSE
```

---

# 4. Jalankan MediaMTX

Jalankan server streaming.

```
./mediamtx
```

Jika berhasil akan muncul log seperti:

```
listener opened on :1935 (RTMP)
listener opened on :8554 (RTSP)
listener opened on :8890 (SRT)
```

---

# 5. Konfigurasi mediamtx.yml

Edit file konfigurasi:

```
nano mediamtx.yml
```

Contoh konfigurasi untuk **4 observer esports**.

```
logLevel: warn
logDestinations: [stdout]

rtmp: yes
rtmpAddress: :1935

rtsp: yes
rtspAddress: :8554

srt: yes
srtAddress: :8890

hls: no
webrtc: no

readTimeout: 10s
writeTimeout: 10s

readBufferCount: 8192
writeQueueSize: 4096

protocols: [tcp]

paths:

  cam1:
    source: publisher

  cam2:
    source: publisher

  cam3:
    source: publisher

  cam4:
    source: publisher

api: yes
apiAddress: :9997
```

---

# 6. Port yang Digunakan

| Port | Protocol | Fungsi                      |
| ---- | -------- | --------------------------- |
| 1935 | TCP      | RTMP Publish Stream         |
| 8554 | TCP      | RTSP Output ke OBS Switcher |
| 8890 | UDP      | SRT Stream                  |
| 9997 | TCP      | API Monitoring              |

---

# 7. Membuka Port Firewall

Ubuntu UFW:

```
sudo ufw allow 1935/tcp
sudo ufw allow 8554/tcp
sudo ufw allow 8890/udp
sudo ufw allow 9997/tcp
```

---

# 8. OBS Observer Push Stream

Observer mengirim stream ke VPS menggunakan **RTMP**.

Server:

```
rtmp://IP_VPS:1935/cam1
```

Observer lain:

```
rtmp://IP_VPS:1935/cam2
rtmp://IP_VPS:1935/cam3
rtmp://IP_VPS:1935/cam4
```

Setting OBS Observer:

Resolution
1920x1080

FPS
60

Bitrate
6000 – 8000

Keyframe Interval
1

Encoder
NVENC / x264

B-frames
0

---

# 9. OBS Switcher Mengambil Stream

OBS Switcher mengambil stream menggunakan **RTSP**.

Tambahkan **VLC Source** di OBS.

URL:

```
rtsp://IP_VPS:8554/cam1
rtsp://IP_VPS:8554/cam2
rtsp://IP_VPS:8554/cam3
rtsp://IP_VPS:8554/cam4
```

Set **Network Caching**:

```
100 ms
```

Agar latency tetap rendah.

---

# 10. Monitoring Stream

Untuk melihat stream yang aktif:

```
http://IP_VPS:9997/v3/paths/list
```

Contoh output:

```
cam1
cam2
cam3
cam4
```

---

# 11. Struktur Sistem Broadcast

Topologi sistem:

```
Observer 1
Observer 2
Observer 3
Observer 4
        ↓
     MediaMTX VPS
        ↓
    OBS Switcher
        ↓
Youtube / TikTok / Twitch
```

---

# 12. Tips Stabilitas Broadcast

Gunakan:

• Keyframe 1 detik
• Bitrate 6000 – 7000
• Encoder NVENC
• B-frames 0

Jika terjadi **render slow** pada OBS switcher:

Turunkan resolusi observer menjadi:

```
1600x900 60fps
```

---

# 13. Restart Server

Jika mengubah konfigurasi:

```
pkill mediamtx
./mediamtx
```

---

# 14. Menjalankan di Background

Agar tetap berjalan saat SSH ditutup.

```
screen -S mediamtx
./mediamtx
```

Detach screen:

```
CTRL + A + D
```

---

# 15. License

MediaMTX menggunakan lisensi open source.

Repository:
https://github.com/bluenviron/mediamtx
