## Windows

You might need to open the `Developer Mode` item in Windows `Settings -> Update & Security -> Developer Options`.

```
choco install starship
```

1. Alacritty

    You need to download FiraCode Nerd Font from offical website and install it into `C:\Windows\Fonts`

2. Lf

    You need to set system variable `EDITOR` to vim (or any other editor), and link neovide to `notepad.exe` to replace default notepad (optional). Use vim to edit single file by pressing `e` key, and use neovim to edit project by pressing `l` key (I tried to inverse those two behavior but failed, so must be this at least now).

## AI Studio

```bash
# First enter project:
cd
git clone https://gitee.com/ysl2/dotlib.git
git clone https://gitee.com/ysl2/dotfiles.git
mv dotfiles/.git dotfiles_git
ln -s dotfiles_git .git
ln -s dotlib .dotlib
~/.scripts/localbin.sh lf
~/.Local/bin/lf -config ~/.dotlib/.config/lf/lfrc  # Merge conflict files in $HOME ...
rm -rf dotfiles
source ~/.bashrc

# Restore project:
cd
ln -s dotfiles_git .git
ln -s dotlib .dotlib
git reset --hard HEAD
source ~/.bashrc
```