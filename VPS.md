# VPS configurations

## Remove password access on SSH

```sh
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
EOF

sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractive'
```

## Install firewal

```sh
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit OpenSSH comment "SSH"
sudo ufw enable
```

For OpenVPN

```sh
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit OpenSSH comment "SSH"
sudo ufw allow 1194/udp comment "OpenVPN"
sudo ufw enable

sudo ufw deny out to ::/0 comment "Block IPv6 out"
```