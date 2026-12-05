# WIFI fixes

sudo nano /etc/modprobe.d/rtw89.conf

options rtw89_core disable_ps_mode=y
options rtw89_pci disable_aspm_l1=y disable_aspm_l1ss=y

sudo nano /etc/NetworkManager/conf.d/wifi-powersave.conf

[connection]
wifi.powersave=2

sudo dracut --regenerate-all --force

# DNF speed improvements

sudo nano /etc/dnf/dnf.conf

[main]
max_parallel_downloads=20
install_weak_deps=False

# Set Cloudflare DNS

nmcli connection modify "POCOX4" ipv4.dns "1.1.1.1 1.0.0.1"
nmcli connection modify "POCOX4" ipv4.ignore-auto-dns yes

nmcli connection modify "POCOX4" ipv6.dns "2606:4700:4700::1111 2606:4700:4700::1001"
nmcli connection modify "POCOX4" ipv6.ignore-auto-dns yes

nmcli connection down "POCOX4"
nmcli connection up "POCOX4"

# NPM dependecy age rule

npm config set min-release-age 7
npm config set ignore-scripts true

# Firefox mozilla repo in debian trixie :
sudo install -d -m 0755 /etc/apt/keyrings

wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg \
  -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null

sudo tee /etc/apt/sources.list.d/mozilla.sources > /dev/null <<'EOF'
Types: deb
URIs: https://packages.mozilla.org/apt
Suites: mozilla
Components: main
Signed-By: /etc/apt/keyrings/packages.mozilla.org.asc
EOF

sudo tee /etc/apt/preferences.d/mozilla > /dev/null <<'EOF'
Package: *
Pin: origin packages.mozilla.org
Pin-Priority: 1000
EOF

    For Ubuntu users: If you want to replace the snap version of firefox to the deb version, you need to pin the firefox snap version from the APT package manager before removing the snap package with sudo snap remove firefox command to prevent unwanted upgrades to the snap version of firefox. 

sudo tee -a /etc/apt/preferences.d/mozilla > /dev/null << EOF
Package: firefox
Pin: release o=Ubuntu
Pin-Priority: -1
EOF 

sudo apt update
sudo apt install firefox
