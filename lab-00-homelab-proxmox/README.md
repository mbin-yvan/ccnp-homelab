# Lab 00 — Monter un homelab Proxmox pour le CCNP

> **Parcours :** CCNP Enterprise (ENCOR 350-401, puis ENARSI 300-410) · **Lab suivant :** [Lab 00b — Serveur GNS3 sur Proxmox](../lab-00b-gns3-server/README.md)

## En bref

- **Objectif :** un serveur de lab dédié, piloté depuis mon portable, parce que les 16 Go de RAM soudée du portable ne suffisent pas pour des topologies CCNP.
- **Résultat :** Proxmox VE 9.3.1 installé sur un HP EliteDesk 800 G3 Mini (32 Go de RAM), joignable en 192.168.0.250, à jour.
- **Ce que ce lab montre :** cinq incidents résolus avec la même méthode (symptôme, hypothèses, test, correction, vérification).

---

## Matériel et architecture

![Le homelab : le serveur HP EliteDesk sous Proxmox, et le portable qui affiche le Lab 01 dans GNS3](images/homelab.jpg)

| Rôle | Machine |
|---|---|
| Serveur de lab | HP EliteDesk 800 G3 Mini : i5-7500T (4 cœurs, 35 W), 32 Go DDR4, SSD 512 Go |
| Hyperviseur | Proxmox VE 9.3.1 (Debian 13) |
| Poste client | Portable Windows 11, 16 Go de RAM soudée |
| Réseau | Box Orange, passerelle et DNS en 192.168.0.1 |

```
            Box Orange 192.168.0.1
             │ Ethernet        │ Wi-Fi
   ┌─────────┴────────┐  ┌─────┴───────────────┐
   │ pve01 (Proxmox)  │◄─┤ Portable Windows 11 │
   │ 192.168.0.250/24 │  │ navigateur → :8006  │
   └──────────────────┘  └─────────────────────┘
```

**Pourquoi Proxmox plutôt qu'Hyper-V ?** Un hyperviseur de type 1 consomme moins de RAM que Windows, ne redémarre pas seul pour des mises à jour, offre la virtualisation imbriquée KVM la plus éprouvée pour GNS3, et s'administre depuis un navigateur. Le nom `pve01.home.arpa` utilise le domaine réservé aux réseaux domestiques par la RFC 8375.

---

## Les incidents

| # | Symptôme | Cause | Correction |
|---|---|---|---|
| 1 | VMware : « VT-x/EPT is not supported » sur le portable | VBS et HVCI de Windows 11 réservent VT-x | Désactivation de l'hyperviseur Windows |
| 2 | Virtualisation « Désactivé » sur le serveur | VT-x désactivé dans le BIOS | Activation de VT-x et VT-d |
| 3 | La clé USB Proxmox ne démarre pas | ISO copiée comme un fichier, puis entrée Legacy choisie | Rufus en mode DD, démarrage UEFI |
| 4 | Portable et serveur sur deux sous-réseaux | Portable sur le Wi-Fi invité | Retour sur le Wi-Fi principal |
| 5 | Serveur bloqué 20 minutes sur le logo HP | Composants bloqués après un redémarrage à chaud | Démarrage à froid |

### 1. VT-x indisponible dans VMware (portable)

**Test :** `msinfo32` affichait « Sécurité basée sur la virtualisation : En cours d'exécution » et « Un hyperviseur a été détecté ». Windows 11 24H2 active VBS et l'intégrité de la mémoire (HVCI) par défaut, et l'hyperviseur Windows garde VT-x pour lui.

**Correction :** désactivation de l'intégrité de la mémoire, puis, en administrateur :

```cmd
bcdedit /set hypervisorlaunchtype off
```

ainsi que la désactivation de VBS dans le registre et des fonctionnalités « Plateforme de l'hyperviseur Windows » et « Plateforme d'ordinateur virtuel ».

**Vérification :** `msinfo32` affiche « VBS : Désactivé » et les quatre lignes « Hyper-V : Oui ».

> ⚠️ **Compromis :** une protection du noyau est désactivée. C'est acceptable sur un poste dédié aux labs, et réversible (`bcdedit /set hypervisorlaunchtype auto`).

### 2. Virtualisation désactivée dans le BIOS (serveur)

Le Gestionnaire des tâches affichait « Virtualisation : Désactivé » mais « Prise en charge d'Hyper-V : Oui » : le processeur sait virtualiser, la fonction est simplement coupée, comme souvent sur un PC d'entreprise reconditionné.

**Obstacle :** impossible d'entrer dans le BIOS, la fenêtre de F10 étant trop courte. **Solution :** `shutdown /r /fw /t 0` redémarre directement dans le firmware UEFI.

**Correction :** VT-x et VT-d activés, et `After Power Loss : Power On` pour un redémarrage automatique après une coupure de courant.

### 3. La clé USB ne démarre pas

1. **L'ISO avait été copiée comme un fichier.** Une ISO est l'image d'un disque complet : elle s'écrit avec **Rufus en mode Image DD**. L'empreinte SHA256 avait été vérifiée avant (`Get-FileHash … -Algorithm SHA256`).
2. **La machine retombait sur Windows.** Le menu de démarrage proposait la clé **deux fois** : une entrée UEFI et une entrée Legacy sans nom, et c'est cette dernière qui avait été choisie. Fast Boot désactivé, démarrage Legacy désactivé, puis l'entrée **UEFI** sélectionnée : l'installateur s'affiche.

### 4. Deux sous-réseaux

L'installateur proposait 192.168.0.191 au serveur, mais le portable était en 192.168.33.42… avec un DNS en **192.168.0.1**, hors de son propre sous-réseau. Cette incohérence trahissait deux réseaux. Il n'y a qu'un seul équipement chez moi, la box : le portable était donc sur le **Wi-Fi invité**, isolé du réseau principal.

**Correction :** portable sur le Wi-Fi principal, serveur en IP fixe **192.168.0.250**, choisie hors de la plage DHCP et testée par un ping avant l'installation (aucune réponse, donc libre).

### 5. Blocage sur le logo HP

Après un redémarrage depuis Proxmox, l'écran est resté plus de 20 minutes sur « Protected by HP Sure Start », sans réponse au ping. Un **démarrage à froid** (alimentation débranchée 30 secondes) a réglé le problème : un redémarrage à chaud ne réinitialise pas tous les composants. Depuis, un redémarrage prend une minute.

---

## Post-installation

La mise à jour échouait au premier démarrage : Proxmox active par défaut les **dépôts Enterprise**, réservés aux abonnés. J'ai désactivé `pve-enterprise` et `ceph` (inutile sur un serveur unique), puis ajouté `pve-no-subscription`. Le système s'est ensuite mis à jour normalement.

## Vérifications finales

| Contrôle | Résultat |
|---|---|
| VT-x et VT-d | ✅ Activés |
| Proxmox VE | ✅ 9.3.1, à jour |
| Réseau | ✅ `ping 192.168.0.250` répond, interface web sur le port 8006 |
| Au repos | CPU < 1 %, RAM ≈ 6 % des 32 Go |

![Page Summary de pve01 : Proxmox VE 9.3.1, 4 cœurs i5-7500T, 31 Go de RAM, démarrage EFI](images/proxmox-summary.png)

> L'avertissement « Non production-ready repository enabled! » est attendu : il signale le dépôt `pve-no-subscription`, adapté à un homelab, mais pas à un serveur de production.

## Leçons apprises

1. **Lire les indicateurs avant d'agir** : `msinfo32` et le Gestionnaire des tâches ont donné la cause exacte des deux problèmes de virtualisation.
2. **Une incohérence est un indice** : un DNS hors du sous-réseau a révélé le Wi-Fi invité.
3. **Vérifier l'intégrité de ce qu'on installe**, comme on vérifie une image IOS avant de la charger.
4. **Un même périphérique peut avoir plusieurs identités** (UEFI et Legacy), et une seule fonctionne.
5. **Une IP fixe se choisit hors de la plage DHCP et se teste** avant d'être attribuée.

---

*Lab réalisé dans le cadre de ma préparation au CCNP Enterprise. Suite : [Lab 00b — Serveur GNS3 sur Proxmox](../lab-00b-gns3-server/README.md).*
