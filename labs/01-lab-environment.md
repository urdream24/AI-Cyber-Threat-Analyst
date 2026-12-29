# Lab 01 — Preparation de l'environnement de laboratoire

## 1. Objectif

Préparer et documenter l'environnement de laboratoire virtuel avant toute activité de reconnaissance ou d'analyse de sécurité.

## 2. Topologie déclarée

- **Mode réseau VMware :** Host-only
- **Sous-réseau du laboratoire :** `<LAB_SUBNET>`
- **Machines du laboratoire :**
  - Kali Linux — machine d'analyse
  - Windows 11 — machine cliente / cible autorisée

> **Note de confidentialité :** les adresses IP privées réelles sont volontairement remplacées dans ce document public. Conserver les valeurs exactes dans un inventaire local non publié.

## 3. Informations relevées sur Kali Linux

| Élément | Valeur |
|---|---|
| Nom de machine | `idah` |
| Adresse IPv4 | `<KALI_IP>/<PREFIX>` |
| Interface réseau | `eth0` |
| Sous-réseau | `<LAB_SUBNET>` |

## 4. Commandes exécutées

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
- Adresse IPv4 : `<KALI_IP>/<PREFIX>`

### Vérifier le sous-réseau et les routes

```bash
ip route
```

À compléter avec la sortie observée afin de confirmer le réseau directement connecté et la présence éventuelle d'une route par défaut.

## 5. Vérifications restantes

- [ ] Confirmer dans VMware que l'adaptateur de Kali est bien relié au réseau Host-only prévu.
- [ ] Confirmer que l'adaptateur de Windows 11 utilise le même réseau virtuel.
- [ ] Relever l'adresse IP et le masque de Windows 11.
- [ ] Vérifier que les deux machines communiquent entre elles.
- [ ] Vérifier que le réseau Host-only n'expose pas le laboratoire au réseau physique.
- [ ] Conserver les sorties de commandes comme preuves, après suppression des informations sensibles.

## 6. Condition de validation

Cette étape sera considérée comme terminée lorsque le mode Host-only, le sous-réseau, les adresses des deux machines et leur connectivité auront été vérifiés et documentés.

**Statut :** préparation documentée — validation réseau à compléter.
