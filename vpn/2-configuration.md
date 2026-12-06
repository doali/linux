# Configuration

## Serveur

Créer le fichier `/etc/wireguard/wg0.conf`
Lui donner les droits `600`

```ini
[Interface]
Address = 10.66.66.1/24
ListenPort = 51820
PrivateKey = CLÉ_PRIVÉE_SERVEUR
SaveConfig = false

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

> `CLÉ_PRIVÉE_SERVEUR` doit-être remplacé par le contenu du fichier /etc/wireguard/server_private.key

Activer le service `sudo systemctl enable --now wg-quick@wg0`
