# Ubuntu 26.04 - Software Development Setup

## Add RAM disk

```sh
sudo mkdir -p /mnt/ram

sudo nano /etc/fstab
# tmpfs /mnt/ram tmpfs rw,nosuid,nodev,noatime,nodiratime,size=16384M,x-gvfs-hide 0 0
```

## Add software

```sh
# Docker
sudo apt install docker.io docker-compose-v2 -y
# or
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# VS Code
wget -O ./vscode.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"
sudo apt install ./vscode.deb

# VS Code settings
curl -fL --create-dirs "https://raw.githubusercontent.com/mkorsukov/Dev-Settings/main/visual-studio-code.json" -o ~/.config/Code/User/settings.json

# Azure Data Studio
wget -O ./azuredatastudio.deb https://aka.ms/azuredatastudio-linux-deb
sudo apt install ./azuredatastudio.deb

# Azure Data Studio settings
curl -fL --create-dirs "https://raw.githubusercontent.com/mkorsukov/Dev-Settings/main/azure-data-studio.json" -o ~/.config/azuredatastudio/User/settings.json
```

## .NET

```sh
# Auto
sudo apt-get install -y dotnet-sdk-10.0

# Manual
curl -fL https://dot.net/v1/dotnet-install.sh -o dotnet-install.sh
bash dotnet-install.sh --version latest --install-dir /usr/bin/dotnet

# .NET 11
sudo add-apt-repository ppa:dotnet/backports
sudo apt install dotnet11

echo 'DOTNET_CLI_TELEMETRY_OPTOUT=1' | sudo tee -a /etc/environment
```

## Node

```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 26
```

## Increase file watch limits

```sh
sudo nano /etc/sysctl.conf

#fs.inotify.max_user_instances=1024
#fs.inotify.max_user_watches=524288
#fs.inotify.max_queued_events=32768

sudo sysctl --system
```