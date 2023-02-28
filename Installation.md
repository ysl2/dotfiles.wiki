## Windows

You might need to open the `Developer Mode` item in Windows `Settings -> Update & Security -> Developer Options`.

```
choco install starship
```

1. Alacritty

    You need to download FiraCode Nerd Font from offical website and install it into `C:\Windows\Fonts`

2. Lf

    You need to set system variable `EDITOR` to vim (or any other editor), and link neovide to `notepad.exe` to replace default notepad (optional).

    Use vim to edit single file by pressing `e` key, and use neovim to edit project by pressing `l` key (I tried to inverse those two behavior but failed, so must be this at least now).