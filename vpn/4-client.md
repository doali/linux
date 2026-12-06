# Client

## Smartphones 

> Installer l'app wireguard

### Transfert des données

Depuis le serveur qui dispose de la clef privée du client et la clef publique du serveur.

Créer un fichier temporaire qrcode.conf contenant

```ini
[Interface]
Address = 10.66.66.2/24
PrivateKey = CLÉ_PRIVÉE_T14S
DNS = 1.1.1.1

[Peer]
PublicKey = CLÉ_PUBLIQUE_SERVEUR
Endpoint = IP_OU_DOMAINE_BOX:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Puis générer un qrcode : `qrencode -t ansiutf8 < qrcode.conf`

Prendre en photo ce qrcode depuis l'appli wireguard du smartphone.
