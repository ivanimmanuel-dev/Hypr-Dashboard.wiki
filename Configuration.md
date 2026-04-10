# Configuration

All configuration is done by editing dashboard.sh directly.

## Change tty-clock color
Find this line:

   kitty --title clock -e sh -c "sleep 1.0; tty-clock -c -C 6 -s"

The -C flag sets the color (0-7):

   0 = black

   1 = red

   2 = green

   3 = yellow

   4 = blue

   5 = magenta

   6 = cyan

   7 = white

## Change window sizes
The resizeactive command controls window height.

For the clock panel:

   hyprctl dispatch resizeactive 0 105

Increase the number to make it taller, decrease to make it shorter.

For GLava bar:

   hyprctl dispatch resizeactive 0 300

Same deal — adjust to taste.

## Change the timeout
In the wait_for_window function:

   local timeout=10

Change 10 to however many seconds you want to wait before the script gives up.

## After editing
If you installed via install.sh, re-run it to update the script in your PATH:

   bash install.sh