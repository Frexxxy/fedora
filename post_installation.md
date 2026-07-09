# Reqs
- installed Fedora KDE Desktop 
- internet

# System settings
- System Settings / Global Design: Enable [Switch to dark mode at night]
- System Settings / Background image: Mountain
- System Settings / Night Light
  - Switching times: sunrise and sunset
  - Nighttime temperature: 3800K
- System Settings / Shortcuts:
  - Search for the "Konsole"
  - Change the "Start" shortcut to "Meta + T"

# Install
## Prereqs
``` console
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

## Flatpaks
``` console
sudo flatpak install flathub it.mijorus.gearlever
sudo flatpak install flathub io.github.CyberTimon.RapidRAW
sudo flatpak install flathub org.kde.kate
sudo flatpak install flathub org.keepassxc.KeePassXC
sudo flatpak install flathub com.spotify.Client

sudo flatpak install flathub md.obsidian.Obsidian
sudo flatpak install flathub app.zen_browser.zen
```

## DNF
``` console
sudo dnf install fuse
sudo dnf install evolution
sudo dnf install gnome-tweaks
sudo dnf install timeshift
sudo dnf install vorta
```

## Font
### Lato
1. Download Font from https://fonts.google.com/selection?preview.script=Latn
2. Install on system

### Configuration Evolution
1. Add Mail account
2. Add calendar account as CalDav
3. Set alias "outlook"

## KDrive
1. Download file from https://www.infomaniak.com/en/apps/download-kdrive
2. Install
3. Login

## Bazecor
1. Download file from https://github.com/Dygmalab/Bazecor/releases/download/v1.8.3/Bazecor-1.8.3-x64.AppImage
2. Install
3. Load Backupfile
