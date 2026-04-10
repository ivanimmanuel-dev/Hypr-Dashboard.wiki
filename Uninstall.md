# Uninstall

## Remove the hypr-dashboard command
   sudo rm /usr/local/bin/hypr-dashboard

## Remove the cloned repo
   rm -rf /path/to/Hypr-Dashboard

## Remove dependencies (optional)
Only do this if you don't use these tools elsewhere:

   sudo pacman -Rns kitty fastfetch btop

   yay -Rns glava tty-clock