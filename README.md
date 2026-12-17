# ArchXyami
Lightweight Arch Linux + Yami Setup A minimal, clean Arch Linux installation using iwd for Wi-Fi, the yami Wayland desktop shell, yay, and Google Chrome. Designed to stay fast and lightweight, using only about 0.9 GB (900 MB) of RAM at idle.
# Lightweight Arch Linux + Yami Setup

A minimal, clean Arch Linux installation using `iwd` for Wi-Fi, the `yami` Wayland desktop shell, `yay`, and Google Chrome. Designed to stay fast and lightweight, using only about **0.9 GB (900 MB) of RAM at idle**.

> **تثبيت خفيف لـ Arch Linux مع واجهة Yami**
> إعداد بسيط وخفيف لنظام Arch Linux بيستخدم `iwd` للواي فاي، وواجهة `yami` (على Wayland)، ومعاه `yay` و Google Chrome. النظام سريع جداً وبيستهلك حوالي **0.9 جيجا (900 ميجا) رام بس وهو في وضع الخمول (Idle)**.

---

## English Guide

### What's Included
- **Base OS:** Minimal Arch Linux (default `archinstall` settings)
- **Wi-Fi:** `iwd` backend (`iwctl`)
- **Desktop Shell:** [`yami`](https://github.com/Trendorin/yami) (Wayland)
- **AUR Helper:** `yay`
- **Browser:** Google Chrome (`google-chrome`)
- **Idle RAM Usage:** ~900 MB (0.9 GB)

### Step 1: Minimal Arch Install
During the Arch installation (keeping defaults):
- Choose a **Minimal** profile.
- Select **`iwd`** as the network/Wi-Fi backend.
- Once booted into the TTY, connect to Wi-Fi if you aren't already:
  ```bash
  sudo systemctl enable --now iwd
  iwctl
  # Inside iwctl (replace wlan0 with your device name from `ip link`):
  station wlan0 scan
  station wlan0 get-networks
  station wlan0 connect "YOUR_WIFI_NAME"
  exit
