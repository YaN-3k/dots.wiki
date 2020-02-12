#### Install dependencies.
Check the list of [dependencies](Dependencies) and install the necessary programs and fonts.
#### Clone the repo.
```
$ git clone https://github.com/Cherrry9/Dotfiles ~/Dotfiles
```
#### Create user directories like ~/Music and ~/Pictures.
```
$ xdg-user-dirs-update
```
#### Go to dotfiles directory.
```
$ cd ~/Dotfiles
```
#### Pull submodules.
```
$ git submodule update --init --recursive
```
#### Use [stow](https://www.gnu.org/software/stow/) to make symlinks.
```
$ stow -vS --no-folding config
```
or manually copy, make symlink to my dotfiles<br/>
If you see something like that:
```
WARNING! stowing config would cause conflicts:
  * existing target is neither a link nor a directory: .bashrc
  * existing target is neither a link nor a directory: .bash_profile
All operations aborted.
```
Delete or copy/move to another directory this file, and run again `stow`.
#### Install fzf from my repo.
```
$ ~/.fzf/install
```
#### dmenu
```
$ cd ~/.config/dmenu/dmenu-4.9/
$ sudo make install
$ cd ../j4-dmenu-desktop
$ cmake .
$ make
$ sudo make install
```
#### Neovim
Install plugins:
```
$ nvim
```
#### Cron
`sudo systemctl enable cronie && sudo systemctl start cronie`, `crontab -e` and add these lines (replace "<you_user>" with the name of your user):
```
# Syncs repositories and notify if there are updates
0,30 * * * * export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus; export DISPLAY=:0; /home/<you_user>/.local/bin/cron/checkup
# Notify me with notify-send if my battery is low
*/5 * * * * export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus; export DISPLAY=:0; /home/<you_user>/.local/bin/cron/cronbat
```
### Note
My wallpapers are in [Cherrry9/Wallpapers](https://github.com/Cherrry9/Wallpapers)<br>
I created the telegram theme for my rice - [Dotfiles/config/.local/share/TelegramDesktop](https://github.com/Cherrry9/Dotfiles/tree/master/config/.local/share/TelegramDesktop)<br>
You can see all my keybindings with the description using `super + F2` (`$ show_help`)<br>
To see the custom sudo prompt with the bee, add these lines to `/etc/sudoers`:
```
Defaults  lecture="always"
Defaults  lecture_file="/home/<your_user>/.local/share/sudoers.bee"
```
To view the custom login screen with Arch logo on tty:
```
$ cd /etc/
$ mv issue issue-old
$ ~/.scripts/makeissue
```
If you use Arch add this to you `/etc/pacman.conf` (easter egg):
```
ILoveCandy
```
And update you computer :)
