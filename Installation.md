### Dependencies

Arch based:
> Use pacman
 `sudo pacman -S noevim tmux feh alacritty xfce4-screenshooter fzf bat nodejs`
 > Use fav aur helper
 `yay -S polybar` 

Debian based:
> Use apt
 `sudo apt install nodejs polybar noevim tmux feh alacritty xfce4-screenshooter fzf bat`


### BSPWM & SXHKD
> Copy Bspwm & Sxhkd folders to your config home (most of the time ~/.config) 
### Polybar
> Navigate to the owner's repo at the install section 
[https://github.com/adi1090x/polybar-themes#installation](https://github.com/adi1090x/polybar-themes#installation)
### Nvim
Firstly,
> Copy Nvim folder to your config home (most of the time ~/.config) 

Then install Plug-vim plugin manager
 `sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
`
Then open nvim, and run :PlugInstall
