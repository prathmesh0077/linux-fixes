# IFI fixes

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

