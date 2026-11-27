# Cleanup

## Clean log files

```sh
# Any log files
clear && find $HOME -name "*.log" -type f -exec rm {} \;

# VS Code
rm -rf ~/.config/Code/logs

# Azure Data Studio
rm -rf ~/.config/azuredatastudio/logs

# Roslyn cache
rm -fr ~/.local/share/Microsoft/VisualStudio/Roslyn/Cache

# Ubuntu cache
rm -rf ~/.cache/*
rm -rf ~/.thumbnails/*
rm -rf ~/.cache/thumbnails/*

# Logs
sudo journalctl --vacuum-time=1d
```