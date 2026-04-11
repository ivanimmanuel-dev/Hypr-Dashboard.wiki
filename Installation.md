# Installation

## Requirements
- Arch Linux
- Hyprland compositor
- yay AUR helper

## Steps

### AUR (Recommended)

    yay -S hypr-dashboard

Then launch with:

    hypr-dashboard

### Manual

1. Clone the repo:

   git clone https://github.com/ivanimmanuel-dev/Hypr-Dashboard.git

   cd Hypr-Dashboard

2. Run the installer:

   bash install.sh

   This will:
   - Install kitty, fastfetch, btop via pacman
   - Install glava and tty-clock via yay
   - Copy dashboard.sh to /usr/local/bin as hypr-dashboard

3. Launch the dashboard:

   hypr-dashboard

## No yay?
If you don't have yay installed, install it first:
https://github.com/Jguer/yay

Then re-run bash install.sh