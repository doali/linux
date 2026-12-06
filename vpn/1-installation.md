# Installation

## Contexte

```bash
PRETTY_NAME="Raspbian GNU/Linux 10 (buster)"
NAME="Raspbian GNU/Linux"
VERSION_ID="10"
VERSION="10 (buster)"
VERSION_CODENAME=buster
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```

Etant le `dim. 06 déc. 2026 20:34:23 CET` les dépots doivent-être mis à jour sur une adresse alternative de maintenance.

> /!\ Sauvegarde

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```

Ajouter l'adresse `https://legacy.raspbian.org/raspbian/`

```bash
pi@raspberrypi:~ $ cat /etc/apt/sources.list
#deb http://raspbian.raspberrypi.org/raspbian/ buster main contrib non-free rpi
deb https://legacy.raspbian.org/raspbian/ buster main contrib non-free rpi
# Uncomment line below then 'apt-get update' to enable 'apt-get source'
#deb-src http://raspbian.raspberrypi.org/raspbian/ buster main contrib non-free rpi
```

## Paquets

```bash
sudo apt install -y wireguard wireguard-tools
```

## Création de la paire de clefs

```bash
sudo install -m 600 -o root -g root /dev/null /etc/wireguard/server_private.key
wg genkey | sudo tee /etc/wireguard/server_private.key > /dev/null
sudo wg pubkey < /etc/wireguard/server_private.key | sudo tee /etc/wireguard/server_public.key
```

## Activation du routage IPv4

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-wireguard-forward.conf
```

Et le charger à chaud

```bash
sudo sysctl -p /etc/sysctl.d/99-wireguard-forward.conf
```
