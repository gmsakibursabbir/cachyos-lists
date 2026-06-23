# cachyos-lists

## Disk Mount

    nosuid,nodev,nofail,x-gvfs-show,uid=1000,gid=1000,umask=000,windows_names


3# Install DDCUtil on CachyOS Niri

### 1. Install DDCUtil

```bash
sudo pacman -S ddcutil
```

---

### 2. Load the I2C Module

Check if the module is loaded:

```bash
lsmod | grep i2c_dev
```

If nothing appears:

```bash
sudo modprobe i2c-dev
```

Load it automatically at boot:

```bash
echo i2c-dev | sudo tee /etc/modules-load.d/i2c.conf
```

---

### 3. Add Your User to the i2c Group

```bash
sudo usermod -aG i2c $USER
```

Apply the group change:

```bash
reboot
```

or log out and log back in.

---

### 4. Detect Connected Monitors

```bash
ddcutil detect
```

If no monitor is detected:

```bash
sudo ddcutil detect
```

Expected output:

```text
Display 1
I2C bus: /dev/i2c-6
Monitor: LG Electronics ...
```

---

### 5. Test Brightness Control

Get current brightness:

```bash
ddcutil getvcp 10
```

Set brightness to 70%:

```bash
ddcutil setvcp 10 70
```

---

### 6. Brightness Adjustment Commands

Increase brightness:

```bash
ddcutil setvcp 10 +10
```

Decrease brightness:

```bash
ddcutil setvcp 10 -10
```

---

### 7. Configure Niri Hotkeys

Edit the Niri configuration:

```bash
nano ~/.config/niri/config.kdl
```

Add:

```kdl
binds {
    XF86MonBrightnessUp {
        spawn "ddcutil" "setvcp" "10" "+10"
    }

    XF86MonBrightnessDown {
        spawn "ddcutil" "setvcp" "10" "-10"
    }
}
```

Reload Niri:

```bash
niri msg action reload-config
```

---

### 8. NVIDIA GPU Troubleshooting

If you use an NVIDIA GPU and `ddcutil detect` returns no displays:

```bash
sudo ddcutil detect --verbose
```

Also check your driver:

```bash
nvidia-smi
```

---

### Useful Commands

List monitors:

```bash
ddcutil detect
```

Get brightness:

```bash
ddcutil getvcp 10
```

Set brightness:

```bash
ddcutil setvcp 10 50
```

Increase brightness:

```bash
ddcutil setvcp 10 +10
```



### Install iNiR on CachyOS Niri

> This guide assumes you already have **CachyOS Niri Edition** installed and working.

### Update Your System

```bash
sudo pacman -Syu
```

### Install Git and Build Tools

```bash
sudo pacman -S git base-devel
```

### Clone the iNiR Repository

```bash
git clone https://github.com/snowarch/inir.git
cd inir
```

### Start the Installer

Interactive mode:

```bash
./setup install
```

Automatic mode:

```bash
./setup install -y
```

The installer automatically handles:

* Dependencies
* Theming
* System configuration
* Services
* Niri integration

After installation, start iNiR with:

```bash
inir run
```

Or log out and back in.

### Verify Installation

Check version:

```bash
inir version
```

Check logs:

```bash
inir logs
```

Run diagnostics:

```bash
inir doctor
```

Update iNiR:

```bash
inir update
```

### Recommended Packages for CachyOS Niri

Install useful tools:

```bash
sudo pacman -S \
cliphist \
hyprpicker \
grim \
slurp \
wf-recorder \
ddcutil \
playerctl \
brightnessctl \
pavucontrol \
network-manager-applet \
kitty \
yazi
```

### Common iNiR Keybinds

| Key               | Action            |
| ----------------- | ----------------- |
| Super + Space     | Overview/Search   |
| Super + V         | Clipboard History |
| Super + Shift + S | Screenshot        |
| Super + Shift + X | OCR               |
| Alt + Tab         | Window Switcher   |
| Super + ,         | Settings          |

### If You Have Noctalia Installed

Check for Noctalia:

```bash
pacman -Qs noctalia
```

Recent iNiR releases automatically handle known shell conflicts (Noctalia, DankMaterialShell, etc.) during installation, so manual removal is usually unnecessary.

### CachyOS Niri Packages

Verify your Niri environment:

```bash
pacman -Qs cachyos-niri
```

CachyOS provides dedicated Niri settings packages and Niri+Noctalia packages if you need them later.

### Post-Install Checklist

* [ ] iNiR launches successfully
* [ ] Clipboard history works (Super+V)
* [ ] Screenshot tool works
* [ ] Color picker works
* [ ] Screen recorder works
* [ ] Audio controls work
* [ ] DDCUtil controls monitor brightness
* [ ] Nerd Font installed
* [ ] Kitty terminal installed
* [ ] Yazi file manager installed

### Update Everything Later

```bash
sudo pacman -Syu
cd ~/inir
git pull
./setup update
```


Decrease brightness:

```bash
ddcutil setvcp 10 -10
```
