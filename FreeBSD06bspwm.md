 # bspwm, Binary Space Partitioning Window Manager

## 1. Install [`bspwm`](https://bspwm.org/), is a lightweight tiling window manager.
Using [`pkg`](https://www.freshports.org/x11-wm/bspwm/) just do
```
pkg install bspwm
```
This will automatically also install [`sxhkd`](https://www.freshports.org/x11/sxhkd/)

## 2. Place the default configuration file in `~/.config/`
### 2.1. Make sub-directories `bspwm/` and `sxhkd`
```
mkdir ~/.config/bspwm
mkdir ~/.config/sxhkd
```
### 2.2. Copy the default configuration files
```
cp /usr/local/share/examples/bspwm/bspwmrc ~/.config/bspwm/bspwmrc
cp /usr/local/share/examples/bspwm/sxhkdrc ~/.config/sxhkd/sxhkdrc
```
You may need to make the `bspwmrc` executable; `chmod +x ~/.config/bspwm/bspwmrc`

## 3. Execute `bspwm` at `startx`
Edit `vi .xinitrc`
```
sxhkd &
exec bspwm
```

## 4. Customize configuration files
### 4.1. Add desired terminal as hotkey
Edit `vi ~/.config/sxhkd/sxhkdrc` file for the desired terminal
```
super + Return
  xterm
```
### 4.2. Add window rule
Edit `vi ~/.config/bspwm/bspwmrc` file and add the rules **above** `# Launch tint2 taskbar` section
```
# --- General Desktop Assignments ---
# 1. Terminals
bspc rule -a Konsole desktop='^1'

# 2. Editors & documents
bspc rule -a kate desktop='^2' state=floating
bspc rule -a kile desktop='^3'
bspc rule -a okular state=floating

# 3. General web browsing (no specific desktop forced)
bspc rule -a Firefox follow=on
bspc rule -a Librewolf follow=on

# 4. Code and Graphics
bspc rule -a jetbrains-idea desktop='^5'
bspc rule -a Gimp desktop='^6' state=floating follow=on
bspc rule -a Inkscape desktop='^6'

# 5. Media
bspc rule -a mpv desktop='^7' state=tiled follow=on

# --- Launch tint2 taskbar in the background ---
```
### 4.3. Add wallpaper
#### 4.3.a. Install [`feh`](https://www.freshports.org/graphics/feh/)
```
pkg install feh
```
#### 4.3.b. Add the wallpaper path
Edit `vi ~/.config/bspwm/bspwmrc` file and **above** `# Launch tint2 taskbar` section add this line
```
feh --bg-fill /path/to/your/wallpaper.jpg

# --- Launch tint2 taskbar in the background ---
```

## 5. Add toolbar
### 5.1. Install [`tint2`](https://www.freshports.org/x11/tint/)
```
pkg install tint2
```
NOTE: Although [`polybar`](https://www.freshports.org/x11/polybar/) is the common and popular toolbar it was originally built with Linux in mind, so certain modules do
not function in FreeBSD.
### 5.2. Launch in `bspwmrc` file
```
#!/bin/sh

# (Any other settings you already have...)

# --- Launch tint2 taskbar in the background ---
pkill tint2
tint2 &
```
Because every time `bspwm` starts it is executed as a shell script, you must tell the script to run `tint2` in the background so that it does not block `bspwm` from starting. This is why `&` is crucial.

Also it is recommended (safer) to use `pkill` before launching `tint2` because restarting `bspwm` without killing the old session might end up with multiple stacked `tint2` bars.
### 5.3. Position the `tint2` toolbar
#### 5.3.a. Open the configuration file
```
vi ~/.config/tint2/tint2rc
```
#### 5.3.b. Find `panel_position` and edit
Change
```
panel_position = bottom center horizontal
```
into
```
panel_position = top center horizontal
```
#### 5.3.c. Restart `tint2`
```
pkill tint2 && tint2 &
```
#### 5.3.d. Graphical method
Open configuration GUI tool in terminal
```
tint2conf
```

## 6. Add custom workspaces
### 6.1. Add window rule for web development
#### 6.1.1. Install an editor, [`micro`](https://www.freshports.org/editors/micro/)
```
pkg install micro
```
[`micro`](https://micro-editor.github.io/) is a lightweight editor with syntax highlighting, mouse support, and copy/paste without weird terminal tricks. It runs entirely in the terminal. To launch use command `micro index.html`

#### 6.1.2. Install a live-reloader, [`browser-sync`](https://browsersync.io/)
##### 6.1.2.a. Install [`node`](https://www.freshports.org/www/node/)
```
pkg install node
```
##### 6.1.2.b. Install [`browser-sync`](https://browsersync.io/)
```
npm install -g browser-sync
```
##### 6.1.2.c. Define a rule `webdev`
Edit `vi ~/.config/bspwm/bspwmrc` and add the lines
```
# 6. HTML Development Workspace (Desktop 8)
bspc rule -a Librewolf:webdev desktop='^8' follow=off state=tiled
bspc rule -a Konsole:webdev desktop='^8' follow=off state=tiled 

# --- Launch tint2 taskbar in the background ---
```
##### 6.1.2.d. Create a launch script
`vi ~/workspace-webdev.sh` and enter
```
#!/bin/sh

# 1. Switch to this Workspace (bspwm Desktop)
bspc desktop -f '^8'

# --- Editor on the Left + Browser on the Right ---
# 2. Launch Konsole and immediately run micro
#konsole -e micro index.html &
#konsole -e micro &

# --- Browser on the Left + Editor on the Right ---
# 2. Launch Librewolf browser in private mode and use webdev rule
librewolf --private-window -name webdev &

# --- Editor on the Left + Browser on the Right ---
# 3. Wait a split second for the terminal to spawn, then force the split direction
#sleep 0.5
#bspc node -f west

# --- Browser on the Left + Editor on the Right ---
# 3. Wait a split second for the browser to spawn so the next window goes right
sleep 1.5
bspc node -p east

# --- Editor on the Left + Browser on the Right ---
# 4. Launch Librewolf browser in private mode
#librewolf --private-window &

# --- Browser on the Left + Editor on the Right ---
# 4. Launch Konsole and immediately run micro
konsole -name webdev &
```
##### 6.1.2.e. Make the script executable
```
chmod +x ~/workspace-webdev.sh
```
##### 6.1.2.f. Bind the script to `sxhkdrc`
Edit `vi ~/.config/sxhkd/sxhkdrc` and add the line
```
# launch Web Dev workspace
super + w
        ~/workspace-webdev.sh
```
### 6.2. Run
#### 6.2.1. Open the Desktop
Based on how we defined the keyboard binding (in `sxhkdrc`)
```
super + w
```
#### 6.2.2. Start [`browser-sync`](https://browsersync.io/)
On the open terminal (provided you are in the desired folder location) run
```
browser-sync start --server --files "**/*.html" "**/*.css" --no-open
```
#### 6.2.3. Manually enter the local address
In the open private Librewolf browser enter
```
http://localhost:3000
```
#### 6.2.4. Start developing
Open the desired file to edit
```
micro desired.html
```
Then, every time you hit `Ctrl + S` in `micro` Librewolf will instantly update.

## 7. Add application menu tool
### 7.1. Install [`jgmenu`](https://www.freshports.org/x11/jgmenu/) and [`papirus-icon-theme`](https://www.freshports.org/x11-themes/papirus-icon-theme/)
```
pkg install jgmenu papirus-icon-theme
```
### 7.2. Configure `jgmenu`
```
mkdir ~/.config/jgmenu
```
then edit `vi ~/.config/jgmenu/jgmenurc`
```
icon_theme = Papirus
font = sans 10

# Position the menu exactly where the mouse pointer is
at_pointer = 1

# For Top Tint2 Toolbar
menu_margin_x = 0
menu_margin_y = 30
```
Alternatively, if you prefer the traditional bottom left menu position
```
icon_theme = Papirus
font = sans 10
menu_margin_x = 10
menu_margin_y = 30
```
### 7.3. Add `jgmenu` to `tint2`
Edit `vi ~/.config/tint2/tint2rc` such that look for `# Launchers` section then add the line
```
launcher_item_app = jgmenu.desktop
```
### 7.4. Tell `tint2` panel what to draw
Edit `vi ~/.config/tint2/tint2rc` and under `# Panel` section make sure the shopping list of `panel_items` contains the letter `L`. For example,
```
panel_items = LTSC
```
or `LTSBC` where
* L = Launchers
* T = Taskbar
* S = System tray
* B = Battery
* C = Clock

### 7.5. Restart `tint2`
```
pkill tint2 && tint2 &
```

## bspwm Tiling Operations
### Move from one desktop to another
#### Sequential move
To move backward (from current desktop)
```
super + [
```
To move forward (from current desktop)
```
super + ]
```
#### Move to desired desktop
To move to Desktop 7
```
super + 7
```
#### Move a window to desired desktop
To move a window (say, browser), highlight it (click it or `super + h/j/k/l`) and move it to Desktop 7
```
super + Shift + 7
```

## Miscellaneous Applications
### Volume Control, install [`pavucontrol`](https://www.freshports.org/audio/pavucontrol/)
```
pkg install pavucontrol
```
### GUI Editors
#### Install [`kate`](https://www.freshports.org/editors/kate/)
```
pkg install kate
```

## [Optional] Troubleshoot
### 1. Spawn a terminal from `.xinitrc`
```
sxhkd &
xterm &
exec bspwm
```
### 2. Verify `bspwm` is managing windows
If above step-1 works, in the terminal enter
```
bspc query -M
```
If it returns nothing or errors, bspwm isn't running correctly.

### 3. Verify `sxhkd` is running
In the open terminal enter
```
pidof sxhkd
```
If it returns nothing, sxhkd failed to start.

NOTE: If `pidof` is not available do `pkg install pidof`
