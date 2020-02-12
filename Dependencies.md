Package name | Description
:--- | :---
bspwm | is awesome tiling window manager
sxhkd | is simple X hotkey daemon
polybar | is a fast and easy to use status bar
alacritty | is a cross-platform, gpu-accelerated terminal emulator
stow | manage farms of symbolic links (easy storage dotfiles)
xorg-server | is our old, but still working graphical server
xorg-xinit | is a tool to start session X (instead of dm)
xdotool | command-line X11 automation tool
xdo | perform actions on windows
picom | is a compositor for X11
xwallpaper | wallpaper setting utility for X
sxiv | is Simple X Image Viewer
xdg-user-dirs |	is a tool to manage user directories like ~/Music and ~/Pictures
xcape | configures modifier keys to act as other keys when pressed and released on their own
xclip | is a command-line interface to the X11 clipboard
slock | allows you to lock your computer, and quickly unlock with your password.
unclutter | hides an inactive mouse.
dmenu (buil in my repo) | is a dynamic menu for X
tmux | is a terminal multiplexer
neovim | is a amazing modal text editor with many plugins
vifm | is a vim-like file manager
ranger-git | is also a vim-like file manager
dunst | is a lightweight notification-daemons
python-pip | is a tool for managing python 3 packages
[ueberzug] | is an alternative for w3mimgdisplay
zsh | is the best UNIX shell
[zgen] (submodule) | is a Zsh plugin manager
[fzf] (submodule) | is a fuzzy finder
pulseaudio-alsa | is a Pulseaudio output plugin for ALSA
mpd | is a lightweight music player daemon
mpc | is a command-line client for the mpd
ncmpcpp | is a mpd client working in the terminal
neomutt | is a terminal mail clent
abook | is a text based address book program (for neomutt)
firefox | is rather fine browser
qutebrowser | is a keyboard-driven, vim-like browser
arc-gtk-theme | nice gtk theme
ttf-dejavu | is a pretty nice font
ttf-inconsolata | is the monospace font
[ttf-font-awesome] | is a popular icon font
zathura | is minimalistic vim-like document viewer
zathura-djvu | DjVu support for Zathura
zathura-pdf-mupdf | PDF support for zathura
cli-visualizer | is a nice music visualizer working in the terminal
cronie | is a cron implementations

One liner for Arch:
```
sudo pacman -S bspwm sxhkd alacritty stow xorg-server xorg-xinit xdo xdotool picom xwallpaper sxiv xdg-user-dirs xcape xclip slock unclutter tmux neovim vifm dunst python-pip zsh fzf pulseaudio-alsa mpd mpc ncmpcpp neomutt abook firefox qutebrowser arc-gtk-theme ttf-dejavu ttf-inconsolata ttf-font-awesome zathura zathura-djvu zathura-pdf-mupdf cronie
```
AUR:
```
yay -S polybar ranger-git
```
Pip:
```
pip3 install --user pynvim ueberzug
```

[ueberzug]: https://github.com/seebye/ueberzug
[ttf-font-awesome]: https://fontawesome.com/download
[zgen]: https://github.com/tarjoilija/zgen
[fzf]: https://github.com/junegunn/fzf#using-git
