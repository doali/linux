# Serveur

> Générer la paire de clefs pour les clients

```bash
wg genkey | tee /etc/wireguard/t14s_private.key | wg pubkey > /etc/wireguard/t14s_public.key
#wg genkey | tee /etc/wireguard/one_private.key | wg pubkey > /etc/wireguard/one_public.key
#wg genkey | tee /etc/wireguard/two_private.key | wg pubkey > /etc/wireguard/two_public.key
```

```bash
chmod 600 /etc/wireguard/t14s_private.key
chmod 644 /etc/wireguard/t14s_public.key
```

> Ajouter les clients (peer) (dans le fichier /etc/wireguard/wg0.conf)

```bash
[Peer]
PublicKey = CLÉ_PUBLIQUE_T14S
AllowedIPs = 10.66.66.2/32

[Peer]
PublicKey = CLÉ_PUBLIQUE_ONEPLUS1
AllowedIPs = 10.66.66.3/32

[Peer]
PublicKey = CLÉ_PUBLIQUE_ONEPLUS2
AllowedIPs = 10.66.66.4/32
```

> Recharger le service

```bash
systemctl reload wg-quick@wg0.service 
```

> Vérifier la présence des `peer`

```bash
sudo wg show
```
