# Lightweight Arch Linux + Yami Setup

A minimal, clean Arch Linux installation using `NetworkManager` (`nmcli`) for Wi-Fi, the `yami` Wayland desktop shell, `yay`, and Google Chrome. Designed to stay fast and lightweight, using only about **0.9 GB (900 MB) of RAM at idle**.

> **تثبيت خفيف لـ Arch Linux مع واجهة Yami**
> إعداد بسيط وخفيف لنظام Arch Linux بيستخدم `NetworkManager` (`nmcli`) للواي فاي، وواجهة `yami` (على Wayland)، ومعاه `yay` و Google Chrome. النظام سريع جداً وبيستهلك حوالي **0.9 جيجا (900 ميجا) رام بس وهو في وضع الخمول (Idle)**.

---

## English Guide

### What's Included
- **Base OS:** Minimal Arch Linux (default `archinstall` settings)
- **Wi-Fi:** `NetworkManager` (`nmcli`)
- **Desktop Shell:** [`yami`](https://github.com/Trendorin/yami) (Wayland)
- **AUR Helper:** `yay`
- **Browser:** Google Chrome (`google-chrome`)
- **Idle RAM Usage:** ~900 MB (0.9 GB)

### Step 1: Minimal Arch Install
During the Arch installation (keeping defaults):
- Choose a **Minimal** profile.
- Select **`NetworkManager`** for network configuration.
- Once booted into the TTY, connect to Wi-Fi if you aren't already:

```bash
sudo systemctl enable --now NetworkManager
nmcli radio wifi on
nmcli device wifi rescan
nmcli device wifi list
nmcli --ask device wifi connect "YOUR_WIFI_NAME"
```

### Step 2: Run the Setup Script
Clone this repo and run the script as your **normal user** (not `root`):

```bash
git clone https://github.com/kareefmaged-byte/arch-yami-setup.git
cd arch-yami-setup
chmod +x setup-user.sh
./setup-user.sh
```

### Step 3: Manual Commands (Optional)
If you prefer running the steps yourself instead of the script:

```bash
# 1. Update system and install git + build tools
sudo pacman -Syu --needed git base-devel

# 2. Install yami desktop shell
curl -fsSL https://raw.githubusercontent.com/Trendorin/yami/main/install.sh | sh

# 3. Install yay (AUR helper)
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si && cd ..

# 4. Install Google Chrome
yay -S google-chrome
```

> **Note:** The `curl ... | sh` command downloads and executes a remote script from `Trendorin/yami`. You can inspect it in a browser first before running it.

---

## الدليل بالمصري

### الحاجات اللي في الإعداد ده
- **النظام:** Arch Linux نسخة minimal (بالإعدادات الافتراضية)
- **الواي فاي:** `NetworkManager` (عن طريق `nmcli`)
- **الواجهة:** [`yami`](https://github.com/Trendorin/yami) على Wayland
- **مساعد AUR:** أداة `yay`
- **المتصفح:** Google Chrome
- **استهلاك الرام في الخمول:** حوالي 900 ميجا (0.9 جيجا) رام بس

### الخطوة 1: تثبيت Arch Linux (Minimal)
وأنت بتثبت Arch (وسيب كل حاجة على الافتراضي):
- اختار البروفايل **Minimal**.
- اختار **`NetworkManager`** كإعداد للشبكة والواي فاي.
- أول ما تفتح الـ TTY، وصل الواي فاي بالأوامر دي:

```bash
sudo systemctl enable --now NetworkManager
nmcli radio wifi on
nmcli device wifi rescan
nmcli device wifi list
nmcli --ask device wifi connect "اسم_الواي_فاي"
```

### الخطوة 2: شغل السكريبت
اعمل clone للريبو وشغل السكريبت **باليوزر العادي** (مش `root`):

```bash
git clone https://github.com/kareefmaged-byte/arch-yami-setup.git
cd arch-yami-setup
chmod +x setup-user.sh
./setup-user.sh
```

### الخطوة 3: الأوامر يدوي (لو مش عايز تشغل السكريبت)
لو حابب تنفذ الخطوات بنفسك واحدة واحدة:

```bash
# 1. حدث النظام ونزل git و base-devel
sudo pacman -Syu --needed git base-devel

# 2. نزل واجهة yami
curl -fsSL https://raw.githubusercontent.com/Trendorin/yami/main/install.sh | sh

# 3. نزل yay من الـ AUR
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si && cd ..

# 4. نزل Google Chrome
yay -S google-chrome
```

> **ملاحظة:** أمر `curl ... | sh` بينزل ويشغل سكريبت مباشر من ريبو `Trendorin/yami`. تقدر تفتحه في المتصفح وتشوفه الأول لو حابب تطمّن.