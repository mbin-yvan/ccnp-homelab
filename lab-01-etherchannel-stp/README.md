# Lab 01 — EtherChannel & Rapid PVST+

> **CCNP ENCOR (350-401)** · Infrastructure, couche 2 · **Lab précédent :** [Lab 00b — Serveur GNS3](../lab-00b-gns3-server/README.md)

## En bref

- **Ce que j'ai construit :** trois switchs Cisco IOSvL2 en triangle, reliés par trois EtherChannels de types différents (LACP, PAgP, statique), avec Rapid PVST+ et un root bridge différent par VLAN.
- **Résultats :** perte d'un lien complet compensée en moins de 2 secondes (**un seul ping perdu**), BPDU Guard qui coupe un switch branché sur un port d'accès, trois incidents de dépannage résolus.
- **Ce que j'en retiens :** savoir distinguer un comportement du protocole d'une **limite de l'outil**. Un test de panne mal conçu m'a fait perdre 276 pings, et m'a appris pourquoi.

![Topologie GNS3](images/topologie.png)

---

## Topologie

```mermaid
graph TD
  SW1["SW1 · root VLAN 10"]
  SW2["SW2 · root VLAN 20"]
  SW3["SW3 · switch d'accès"]
  PC1["PC1 · 192.168.10.1/24"]
  PC2["PC2 · 192.168.10.2/24"]
  SW1 ---|"Po12 · LACP"| SW2
  SW1 ---|"Po13 · PAgP"| SW3
  SW2 ---|"Po23 · statique"| SW3
  SW2 ---|"Gi1/0 · VLAN 10"| PC1
  SW3 ---|"Gi1/0 · VLAN 10"| PC2
```

| Lien | Ports | Canal | Modes |
|---|---|---|---|
| SW1 ↔ SW2 | Gi0/0-1 ↔ Gi0/0-1 | Po12 | LACP `active` / `passive` |
| SW1 ↔ SW3 | Gi0/2-3 ↔ Gi0/0-1 | Po13 | PAgP `desirable` / `auto` |
| SW2 ↔ SW3 | Gi0/2-3 ↔ Gi0/2-3 | Po23 | `on` / `on` |

| VLAN | Root primaire | Root secondaire |
|---|---|---|
| 10 USERS | SW1 (priorité 4096) | SW2 (8192) |
| 20 SERVERS | SW2 (priorité 4096) | SW1 (8192) |

---

## Configuration (extraits de SW1)

```
interface range gi0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 12 mode active
!
interface range gi0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 13 mode desirable
!
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
```

Sur les ports d'accès de SW2 et SW3 :

```
interface gi1/0
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

**Choix de conception :**
- `interface range` garantit des membres **identiques**, une condition pour former un canal.
- Priorités **explicites** plutôt que `root primary`, qui ne calcule la valeur qu'une seule fois.
- Le couple LACP `active`/`passive` sert ici à la démonstration. **En production, j'utiliserais `active` des deux côtés**, ce qui évite le piège du [ticket n° 2](#ticket-2--po12-down).

Les configurations complètes des trois switchs sont dans la [dernière section](#configurations-complètes).

---

## Vérifications

```
SW1#show etherchannel summary
12     Po12(SU)       LACP      Gi0/0(P)    Gi0/1(P)
13     Po13(SU)       PAgP      Gi0/2(P)    Gi0/3(P)
```

| VLAN | Root | Port bloqué |
|---|---|---|
| 10 | SW1 | **Po23 sur SW3** |
| 20 | SW2 | **Po13 sur SW3** |

SW3 bloque **un port différent selon le VLAN** : les deux chemins sont utilisés, c'est la répartition de charge que permet PVST+. Avant la configuration des priorités, SW3 était root de tous les VLAN, à cause de sa plus petite adresse MAC.

---

## Tests de résilience

Méthode : ping continu de PC1 vers PC2 pendant les coupures.

| Test | Action | Pings perdus |
|---|---|---|
| A | `shutdown` d'un membre de Po12, **d'un seul côté** | **≈ 276** (≈ 9 min) |
| A bis | `shutdown` d'un membre de Po12, **des deux côtés** | **1** |
| B | `shutdown` de tout Po12, **des deux côtés** | **1** |

![Test B : shutdown de Po12 sur SW1 et SW2, et un seul ping perdu (icmp_seq=1045) sur PC1](images/test-b-reconvergence.png)

**Test B :** SW2 a fait passer son root port de Po12 à **Po23 (coût 6 = 3 + 3)**, et SW3 a débloqué son Po23, en moins de 2 secondes. Avec l'ancien STP 802.1D, la coupure aurait duré **jusqu'à 50 secondes** (Max Age, puis Listening et Learning).

### Incident : le trou noir du test A

| Étape | Détail |
|---|---|
| **Symptôme** | Plus aucun ping, alors que SW1 affiche `Po12(SU)` avec `Gi0/0(D)` et `Gi0/1(P)` |
| **Analyse** | Dans GNS3, un `shutdown` ne coupe pas le « signal » : SW2 ne voit pas son port tomber. Le hash de l'EtherChannel envoyait toutes les trames de PC1 vers ce port éteint |
| **Observation** | Au bout d'environ 90 secondes, LACP a bien suspendu le port sur SW2 (`(s)`), mais le trafic n'a pas repris. **Hypothèse non vérifiée :** l'IOSvL2, marqué « Experimental », n'a pas recalculé sa répartition |
| **Vérification** | Un `shutdown` **aux deux extrémités**, qui simule un vrai câble coupé : **un seul ping perdu** |
| **Leçons** | Dans GNS3, une coupure de câble se simule **des deux côtés**. Et en production, face à une panne à sens unique (fibre, liaison opérateur), seul un protocole comme LACP peut détecter le problème : **en mode `on`, le trou noir serait permanent** |


![Test A bis : un membre de Po12 coupé des deux côtés, un seul ping perdu (icmp_seq=486)](images/test-a-bis-ping.png)

---

## BPDU Guard

En branchant un port de SW3 à la place de PC1, comme quelqu'un qui brancherait un switch sur une prise murale :

```
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi1/0 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Gi1/0, putting Gi1/0 in err-disable state
```

![SW2 Gi1/0 relié à SW3 Gi1/1 : le port passe en err-disabled](images/bpduguard-err-disabled.png)

**Remise en service :** manuellement, il faut **supprimer d'abord la cause**, puis faire `shutdown` et `no shutdown`. Pour tester la **récupération automatique**, j'ai activé :

```
errdisable recovery cause bpduguard
errdisable recovery interval 60
```

Ce test montre bien son piège. Tant que le switch restait branché, le port **revenait puis retombait** à chaque cycle : la capture ci-dessus montre une tentative de récupération à 02:29:18, puis une nouvelle mise en err-disabled **une seconde plus tard**, au premier BPDU reçu. Une fois PC1 rebranché, la tentative suivante a réussi :

![Récupération automatique : une fois la cause supprimée, Gi1/0 repasse à up](images/bpduguard-recovery.png)

La récupération automatique est utile sur un site sans technicien, mais si la cause reste, elle **masque le problème** au lieu de le résoudre.

---

## Dépannage : trois tickets

Une configuration fautive est injectée sans que je la lise, et le diagnostic se fait uniquement avec des commandes `show`.

### Ticket 1 : un poste sans réseau

| | |
|---|---|
| **Symptôme** | PC2 ne joint plus rien, alors que le câble est branché |
| **Diagnostic** | `show interfaces status` : Gi1/0 **inactive**. `show vlan brief` : le **VLAN 10 n'existe plus** sur SW3 |
| **Cause** | `no vlan 10` supprime le VLAN de la base, mais pas la configuration du port, qui devient inactif |
| **Correction** | `vlan 10` puis `name USERS` : le port revient tout seul |
| **Prévention** | Contrôle des changements, historique des commandes, et VTP en mode `transparent` ou `off`, car en mode server une suppression se propage à tout le domaine |

> **Ma leçon :** j'avais aussi supprimé un autre VLAN et modifié une description, sans que le ticket le demande. **On ne corrige que ce qui est nécessaire.**

### Ticket 2 : Po12 down

| | |
|---|---|
| **Symptôme** | Alerte de supervision sur Po12, mais aucune plainte des utilisateurs |
| **Diagnostic** | `show etherchannel summary` : `Po12(SD)`. `show lacp neighbor` : **vide**. `show archive log config all` : SW1 passé en `passive` |
| **Cause** | Passif face à passif : personne n'initie la négociation LACP |
| **Correction** | `channel-group 12 mode active` sur les membres de SW1 |
| **Pourquoi personne n'a rien vu** | STP a fait passer le trafic par SW3. Le réseau fonctionnait, mais **sans aucune redondance** : une seconde panne aurait coupé les utilisateurs |

### Ticket 3 : un switch d'accès devient root

| | |
|---|---|
| **Symptôme** | Lenteurs sur les VLAN 10 et 20, SW3 surchargé |
| **Diagnostic** | `show spanning-tree root` : **SW3 root des deux VLAN**. L'historique montre `priority 0` sur SW3 |
| **Cause** | Le lien direct SW1-SW2 est bloqué, et tout le trafic fait le détour par SW3 |
| **Correction** | `no spanning-tree vlan 10 priority 0`, et la même chose pour le VLAN 20 |

**Le piège de la prévention :**
- Mettre SW1 en priorité 0 ne suffit pas : à égalité, c'est la plus petite MAC qui gagne, et celle de SW3 est plus petite.
- **Root Guard** bloque tout BPDU supérieur, y compris celui du root légitime de l'autre VLAN. Placé vers SW3, il bloquerait aussi le **chemin de secours** du test B.
- **Conclusion :** Root Guard convient aux liens vers des équipements qui ne doivent **jamais** servir de chemin vers le root. Dans ce triangle, SW3 est un chemin de secours. C'est une des raisons pour lesquelles les architectures modernes évitent les boucles de couche 2 (lien de couche 3 entre distributions, StackWise Virtual, vPC).

---

## Ce que j'ai appris

- **LACP plutôt que `mode on`** : sans protocole, rien ne détecte une panne à sens unique.
- **Un root par VLAN** permet d'utiliser tous les liens.
- **PortFast va toujours avec BPDU Guard.**
- **Prédire avant de vérifier** : j'ai deviné le root et les ports bloqués avant de taper `show`, ce qui oblige à comprendre l'algorithme.
- En dépannage : **relever des résultats**, ne **corriger que le nécessaire**, et **toujours vérifier après correction**.
- Une commande n'existe pas sur toutes les versions d'IOS (`lacp rate fast` est absent ici), et peut avoir un rôle différent selon le mode (`archive`) : **toujours lire l'invite**.

---

## Configurations complètes

Les lignes `negotiation auto`, ajoutées automatiquement par l'IOSvL2, et les interfaces non utilisées sont omises.

<details>
<summary><b>SW1</b></summary>

```
hostname SW1
no ip domain-lookup
archive
 log config
  logging enable
  hidekeys
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
!
interface Port-channel12
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel13
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface range GigabitEthernet0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 12 mode active
interface range GigabitEthernet0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 13 mode desirable
```
</details>

<details>
<summary><b>SW2</b></summary>

```
hostname SW2
no ip domain-lookup
errdisable recovery cause bpduguard
errdisable recovery interval 60
archive
 log config
  logging enable
  hidekeys
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 4096
!
interface Port-channel12
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel23
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface range GigabitEthernet0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 12 mode passive
interface range GigabitEthernet0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 23 mode on
interface GigabitEthernet1/0
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```
</details>

<details>
<summary><b>SW3</b></summary>

```
hostname SW3
no ip domain-lookup
archive
 log config
  logging enable
  hidekeys
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
interface Port-channel13
 description LIEN-VERS-SW1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Port-channel23
 description LIEN-VERS-SW2
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface range GigabitEthernet0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 13 mode auto
interface range GigabitEthernet0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 23 mode on
interface GigabitEthernet1/0
 description PC2-USERS
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```
</details>

> Les configurations sont présentées avec `interface range` pour être plus lisibles. Dans un `show running-config`, chaque interface apparaît séparément.

---

*Lab réalisé sur mon homelab (HP EliteDesk 800 G3 Mini, Proxmox VE 9.3.1, GNS3 2.2.63) dans le cadre de ma préparation au CCNP ENCOR.*
