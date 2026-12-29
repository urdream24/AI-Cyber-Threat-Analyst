# Lab 01 — Préparation de l'environnement de laboratoire

## 1. Objectif

Préparer et décrire l'environnement virtuel qui servira de périmètre contrôlé aux exercices de cybersécurité du projet **AI Cyber Threat Analyst**.

## 2. Configuration du laboratoire

Le laboratoire est configuré dans VMware Workstation avec un réseau virtuel **Host-only**.

- **Type de réseau :** Host-only
- **Sous-réseau :** `192.168.1.0/24`
- **Machines :**
  - Kali Linux : machine d'analyse
  - Windows 11 : machine cliente cible du laboratoire

Les deux machines sont connectées au réseau virtuel du laboratoire.

## 3. Inventaire des machines

| Élément | Kali Linux | Windows 11 |
|---|---|---|
| Rôle | Machine d'analyse | Client / cible du laboratoire |
| Nom d'hôte | `idah` | Non relevé |
| Interface réseau | `eth0` | Non relevée |
| Adresse IPv4 | `192.168.1.128/24` | `192.168.1.40` |
| Sous-réseau | `192.168.1.0/24` | `192.168.1.0/24` |

## 4. Vérifications effectuées sur Kali Linux

### 4.1 Nom de la machine

Commande :

```bash
hostnamectl
```

Résultat relevé : le nom d'hôte de Kali Linux est `idah`.

### 4.2 Interface et adresse IP

Commande :

```bash
ip -br addr
```

Résultat relevé :

```text
eth0  UP  192.168.1.128/24
```

L'interface `eth0` est active et possède l'adresse IPv4 `192.168.1.128/24`.

### 4.3 Table de routage

Commande :

```bash
ip route
```

Résultat relevé :

```text
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.128 metric 100
```

Interprétation :
- Le réseau `192.168.1.0/24` est directement connecté à Kali Linux via `eth0`.
- L'adresse source utilisée pour ce réseau est `192.168.1.128`.
- Aucune route par défaut n'apparaît dans la sortie relevée.

### 4.4 Test de connectivité entre Kali Linux et Windows 11

Commande exécutée depuis Kali Linux :

```bash
ping -c 4 192.168.1.40
```

Résultat : test réussi. Windows 11 répond aux requêtes ICMP envoyées depuis Kali Linux.

**Conclusion :** la connectivité IP entre les deux machines du laboratoire est opérationnelle.

## 5. Bilan de préparation

Les éléments suivants sont configurés ou vérifiés :

- [x] Réseau VMware configuré en mode Host-only.
- [x] Sous-réseau du laboratoire défini : `192.168.1.0/24`.
- [x] Machine Kali Linux préparée.
- [x] Machine Windows 11 préparée.
- [x] Interface `eth0` active sur Kali Linux.
- [x] Adresses IPv4 des deux machines relevées.
- [x] Table de routage de Kali Linux consultée.
- [x] Connectivité Kali Linux → Windows 11 vérifiée avec succès.

## 6. Conclusion

L'environnement virtuel du projet est prêt pour les exercices pratiques. Kali Linux et Windows 11 sont connectés au réseau Host-only du laboratoire et la communication entre les deux machines a été validée.

**Statut : Lab 01 — terminé.**
