# Troubleshooting

## "Workspace 1 is occupied. Aborting launch."
The dashboard only launches on an empty Workspace 1.
Switch to another workspace, close all windows on Workspace 1, then try again.

## "X is not installed. Exiting."
A dependency is missing. Run the installer again:
   bash install.sh

If glava or tty-clock fail, make sure yay is installed:
   https://github.com/Jguer/yay

## "Timeout waiting for X. Exiting."
A window failed to open within 10 seconds. This usually means:
- The app crashed on launch — try running it manually to see the error
- Your system is too slow — increase the timeout in dashboard.sh:
     local timeout=10  →  local timeout=20

## GLava not showing as a bar
GLava uses your existing glava config. If it opens as a circle or fullscreen:
- Check your glava config at ~/.config/glava/
- Set the style to bars in your glava config

## hypr-dashboard command not found
The installer copies the script to /usr/local/bin. If it's not found:
- Make sure /usr/local/bin is in your PATH:
     echo $PATH
- Re-run the installer:
     bash install.sh

## Dashboard layout looks wrong
The layout is tuned for a standard 1080p display. On different resolutions
the window sizes may be off. Adjust the resizeactive values in dashboard.sh:

   hyprctl dispatch resizeactive 0 105   ← clock height

   hyprctl dispatch resizeactive 0 300   ← glava squish