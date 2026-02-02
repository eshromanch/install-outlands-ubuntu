# Ultima Online: Outlands on Ubuntu (WineHQ) – Complete Installation Guide

This document explains **everything from a clean Ubuntu system to launching Ultima Online: Outlands with a one‑click desktop shortcut**.

Tested on:

* Ubuntu **24.04 (Noble)**
* WineHQ **Staging**
* Ultima Online **Outlands (ClassicUO)**

---

## 1. Prerequisites

* Ubuntu 24.04 (Noble)
* Internet connection
* Outlands installer: `Outlands.exe`

---

## 2. Remove Ubuntu’s Default Wine (Important)

Ubuntu ships a repackaged Wine that causes issues with ClassicUO. Remove it completely.

```bash
sudo apt purge wine wine64 wine32 libwine*
sudo apt autoremove --purge
sudo apt autoclean
sudo rm -rf ~/.wine*
```

Verify Wine is removed:

```bash
wine --version
```

Expected output:

```
bash: /usr/bin/wine: No such file or directory
```

---

## 3. Install WineHQ Staging (Official)

### 3.1 Enable 32‑bit architecture

```bash
sudo dpkg --add-architecture i386
sudo apt update
```

### 3.2 Add WineHQ signing key

```bash
sudo mkdir -pm755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/winehq-archive.key \
https://dl.winehq.org/wine-builds/winehq.key
```

### 3.3 Add WineHQ repository for Ubuntu 24.04 (Noble)

```bash
sudo wget -NP /etc/apt/sources.list.d/ \
https://dl.winehq.org/wine-builds/ubuntu/dists/noble/winehq-noble.sources
```

### 3.4 Install WineHQ Staging

```bash
sudo apt update
sudo apt install --install-recommends winehq-staging
```

Verify:

```bash
wine --version
```

Expected:

```
wine-11.x (Staging)
```

### 3.5 Prevent Ubuntu from replacing WineHQ

```bash
sudo apt-mark hold winehq-staging wine-staging wine-staging-i386 wine-staging-amd64
```

---

## 4. Create a Dedicated Wine Prefix for Outlands (32‑bit)

Outlands works best in a **32‑bit Wine prefix**.

```bash
export WINEPREFIX=$HOME/.wine-outlands
export WINEARCH=win32
winecfg
```

In **winecfg**:

* Windows Version → **Windows 7**
* Graphics tab:

  * Enable **Automatically capture the mouse**
  * Leave **Virtual Desktop disabled**

Close winecfg.

---

## 5. Install Required Windows Components

Install Winetricks:

```bash
sudo apt install winetricks
```

Install dependencies:

```bash
WINEPREFIX=$HOME/.wine-outlands winetricks corefonts vcrun2015 d3dx9
```

When prompted:

* Choose **native** DLLs
* Accept licenses

---

## 6. Install Ultima Online: Outlands

### 6.1 Move installer to a clean directory

```bash
mkdir -p ~/Games/Outlands
mv ~/Downloads/Outlands.exe ~/Games/Outlands/
```

### 6.2 Run installer (from terminal only)

```bash
WINEPREFIX=$HOME/.wine-outlands wine ~/Games/Outlands/Outlands.exe
```

Allow the installer to complete.

---

## 7. Launching the Game

Outlands uses **ClassicUO**. This is the recommended executable.

### Manual launch command

```bash
WINEPREFIX=$HOME/.wine-outlands wine \
"$HOME/.wine-outlands/drive_c/Program Files/Outlands/ClassicUO.exe"
```

---

## 8. Desktop Shortcut (Quick Way – One‑Click Launch)

### 8.1 Create desktop entry

```bash
nano ~/.local/share/applications/outlands.desktop
```

Paste:

```ini
[Desktop Entry]
Name=Ultima Online – Outlands
Comment=Ultima Online Outlands (ClassicUO)
Exec=env WINEPREFIX=/home/esh-romanch/.wine-outlands wine "/home/esh-romanch/.wine-outlands/drive_c/Program Files/Outlands/ClassicUO.exe"
Type=Application
Icon=wine
Categories=Game;
StartupNotify=false
```

Save and exit (`CTRL+O`, Enter, `CTRL+X`).

### 8.2 Make it executable

```bash
chmod +x ~/.local/share/applications/outlands.desktop
```

### 8.3 Launch

* Press **Super (Windows key)**
* Search **Outlands**
* Click to play

---

## 9. Notes & Troubleshooting

### `fixme:` messages in terminal

* Normal Wine debug output
* Not errors

### If launcher works but Play does not

Run ClassicUO directly (recommended method).

### Never double‑click `.exe` files

Always launch using the Wine prefix to avoid broken installations.

---

## 10. Final Result

* WineHQ Staging installed correctly
* Dedicated 32‑bit Wine prefix
* Outlands installed and working
* One‑click desktop launcher created

🎮 **Ultima Online: Outlands is now fully playable on Ubuntu**
