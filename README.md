# Homelab CCNP

Bienvenue sur mon carnet de labs réseau. Je suis certifié **CCNA** et je prépare le **CCNP Enterprise** : d'abord **ENCOR (350-401)**, puis **ENARSI (300-410)**.

Chaque lab est réalisé sur mon propre homelab. Il est documenté étape par étape : la configuration, les vérifications, les tests de panne, et surtout **les problèmes rencontrés et la façon dont je les ai résolus**.

---

## Les labs

| # | Lab | Thèmes | État |
|---|---|---|---|
| 00 | [Installation du homelab Proxmox](lab-00-homelab-proxmox/README.md) | Virtualisation, BIOS UEFI, Proxmox VE, réseau | ✅ |
| 00b | [Serveur GNS3 sur Proxmox](lab-00b-gns3-server/README.md) | GNS3 VM, KVM imbriqué, disques VirtIO, client-serveur | ✅ |
| 01 | [EtherChannel et Rapid PVST+](lab-01-etherchannel-stp/README.md) | LACP, PAgP, trunks 802.1Q, STP, PortFast, BPDU Guard, dépannage | ✅ |
| 02 | MST | Multiple Spanning Tree | ⏳ À venir |

## Le homelab

| Élément | Détail |
|---|---|
| Serveur | HP EliteDesk 800 G3 Mini : i5-7500T, 32 Go DDR4, SSD 512 Go |
| Hyperviseur | Proxmox VE 9.3.1 |
| Simulateur | GNS3 2.2.63 : la GNS3 VM tourne sur Proxmox, l'interface graphique sur mon portable |
| Équipements Cisco | Routeur IOSv 15.9(3)M9, switch IOSvL2 15.2 |

## Ma méthode

- **Comprendre avant de configurer** : chaque commande est expliquée.
- **Prédire, puis vérifier** : je formule ce que je m'attends à voir avant de taper la commande `show`.
- **Casser pour apprendre** : chaque lab contient des tests de panne et des tickets de dépannage.
- **Documenter honnêtement** : je sépare ce qui est vérifié de ce qui reste une hypothèse, et je note mes erreurs avec ce qu'elles m'ont appris.

## Contact

Je cherche un **premier poste en réseau** en Belgique.

- LinkedIn : [linkedin.com/in/yvan-mbin](https://www.linkedin.com/in/yvan-mbin)

---

> **À propos des images Cisco :** ce dépôt ne contient aucune image logicielle Cisco. Il ne contient que mes configurations et ma documentation.
