# Lab 01 — Preparation de l'environnement de laboratoire

## 1. Objectif

Préparer et documenter l'environnement de laboratoire virtuel avant toute activité de reconnaissance ou d'analyse de sécurité.

## 2. Topologie déclarée

- **Mode réseau VMware :** Host-only (à confirmer dans VMware)
- **Sous-réseau du laboratoire :** `192.168.1.0/24` (déclaré, à confirmer)
- **Machines du laboratoire :**
  - Kali Linux — machine d'analyse
  - Windows 11 — machine cliente / cible autorisée

> **Note de confidentialité :** les adresses IP privées réelles sont volontairement masquées dans ce dépôt public. Les valeurs exactes doivent être conservées dans un inventaire local non publié.

## 3. Informations relevées

| Élément | Kali Linux | Windows 11 |
|---|---|---|
| Rôle | Machine d'analyse | Client / cible autorisée |
| Nom de machine | `idah` | À relever |
| Interface | `eth0` | À relever |
| Adresse IPv4 | `<KALI_IP>/24` | `<CLIENT_IP>` |
| Sous-réseau déclaré | `192.168.1.0/24` | `192.168.1.0/24` |

## 4. Commandes exécutées sur Kali Linux

### Identifier le système et le nom de machine

```bash
hostnamectl
```

Résultat relevé : `idah`.

### Afficher les interfaces et adresses IP

```bash
ip -br addr
```

Résultats relevés :
- Interface : `eth0`
- Adresse IPv4 : `<KALI_IP>/24`

### Vérifier le sous-réseau et les routes

```bash
ip route
```

À compléter avec la sortie observée afin de confirmer le réseau directement connecté et la présence éventuelle d'une route par défaut.

### Vérifier la connectivité vers le client Windows

```bash
ping -c 4 <CLIENT_IP>
```

Résultat rapporté : ping réussi depuis Kali Linux vers Windows 11. La connectivité ICMP entre les deux machines est donc confirmée.

## 5. Vérifications restantes

- [ ] Confirmer dans VMware que l'adaptateur de Kali est relié au réseau Host-only prévu.
- [ ] Confirmer que l'adaptateur de Windows 11 utilise le même réseau virtuel.
- [ ] Relever le masque et le nom de machine Windows 11.
- [x] Vérifier la connectivité de Kali vers Windows 11 avec un ping ciblé.
- [ ] Vérifier que le réseau Host-only n'expose pas le laboratoire au réseau physique.
- [ ] Conserver les sorties de commandes comme preuves, après suppression des informations sensibles.

## 6. Condition de validation

Cette étape sera considérée comme terminée lorsque le mode Host-only, le sous-réseau, les adresses des deux machines et leur connectivité auront été vérifiés et documentés.

**Statut :** connectivité Kali → Windows confirmée ; isolation VMware et paramètres réseau à valider.
