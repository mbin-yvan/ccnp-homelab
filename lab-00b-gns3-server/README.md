# Lab 00b — Serveur GNS3 sur Proxmox, piloté à distance

> **Parcours :** CCNP Enterprise · **Lab précédent :** [Lab 00 — Homelab Proxmox](../lab-00-homelab-proxmox/README.md) · **Lab suivant :** [Lab 01 — EtherChannel et Rapid PVST+](../lab-01-etherchannel-stp/README.md)

## En bref

- **Objectif :** faire tourner la GNS3 VM sur Proxmox, avec la virtualisation imbriquée, et piloter les labs depuis le portable en mode client-serveur.
- **Résultat :** GNS3 2.2.63 en 192.168.0.251, `KVM support available: True`, accès protégé par authentification, routeur IOSv et switch IOSvL2 opérationnels.
- **L'incident marquant :** l'interface GNS3 se fermait au lancement sur Windows 11. Cause trouvée : le Contrôle intelligent des applications.

---

## Architecture

```
            Box Orange 192.168.0.1
             │ Ethernet           │ Wi-Fi
  ┌──────────┴───────────┐  ┌─────┴──────────────────┐
  │ pve01 · Proxmox      │  │ Portable Windows 11    │
  │ 192.168.0.250        │  │ Interface GNS3 2.2.63  │
  │ ┌──────────────────┐ │  │ (remote server)        │
  │ │ VM 100 gns3-vm   │◄┼──┤ Consoles Telnet :5000+ │
  │ │ 192.168.0.251:80 │ │  └────────────────────────┘
  │ └──────────────────┘ │
  └──────────────────────┘
```

La **GNS3 VM** fait tourner les routeurs et les switchs. Le **portable** ne fait que dessiner les topologies et ouvrir les consoles : sa RAM n'est plus une limite.

---

## Étapes clés

### 1. Choisir la version

La branche **2.2.x** (ici 2.2.63), utilisée par la quasi-totalité des labs CCNP, plutôt que la 3.x, encore en pre-release. **L'interface et la VM doivent avoir exactement la même version**, sinon le serveur refuse la connexion. Pour Proxmox, il faut la variante **KVM** : `GNS3.VM.KVM.2.2.63.tar.xz`.

### 2. Préparer le serveur (Shell de Proxmox)

```bash
cat /sys/module/kvm_intel/parameters/nested     # Y : virtualisation imbriquée autorisée
mkdir -p /root/gns3 && cd /root/gns3
wget "<lien GitHub de l'archive>"
sha256sum GNS3.VM.KVM.2.2.63.tar.xz             # empreinte identique à celle publiée
tar -xJvf GNS3.VM.KVM.2.2.63.tar.xz
grep -E "target dev|bus=|machine=" gns3vm_libvirt.xml
```

La fiche `gns3vm_libvirt.xml` fournie dans l'archive indiquait le chipset **Q35** et **deux disques VirtIO** : c'est elle qui a dicté la configuration de la VM.

### 3. Créer la VM en ligne de commande

```bash
qm create 100 --name gns3-vm --machine q35 --ostype l26 --cpu host \
  --sockets 1 --cores 4 --memory 24576 --balloon 0 \
  --net0 virtio,bridge=vmbr0 --onboot 1
qm set 100 --virtio0 local-lvm:0,import-from=/root/gns3/gns3vm-disk1.qcow2
qm set 100 --virtio1 local-lvm:0,import-from=/root/gns3/gns3vm-disk2.qcow2
qm set 100 --boot order=virtio0
```

| Option | Pourquoi |
|---|---|
| `--cpu host` | ⭐ La VM voit le vrai processeur, VT-x compris. **Indispensable** pour que la GNS3 VM utilise KVM |
| `--memory 24576 --balloon 0` | 24 Go garantis, recommandé avec la virtualisation imbriquée |
| `--onboot 1` | La VM redémarre avec le serveur |
| `virtio0` / `virtio1` | Disque système puis disque de données, en VirtIO, dans l'ordre de la fiche technique |

<details>
<summary>Pourquoi VirtIO, et pourquoi un disque de « 1 To » sur un SSD de 512 Go ?</summary>

- **qcow2** est un format de disque virtuel, l'équivalent du `.vmdk` de VMware. L'importer revient à brancher dans la VM un disque déjà installé par l'équipe GNS3.
- Le **disque système** contient Ubuntu et le serveur GNS3 ; le **disque de données** contient les projets et les images. C'est le même principe que l'IOS en flash et la configuration en NVRAM sur un routeur.
- **VirtIO** est paravirtualisé : l'invité sait qu'il est dans une VM et dialogue directement avec l'hyperviseur, bien plus vite qu'avec un contrôleur IDE ou SATA émulé.
- `local-lvm` fait du **thin provisioning** : `1T` est une taille maximale, et le disque n'occupe que ce qu'il contient. Les avertissements de surallocation de Proxmox ne sont pas des erreurs, mais il faut surveiller l'occupation réelle avec `lvs` (colonne `Data%`).

</details>

### 4. Démarrer et fixer l'IP

`qm start 100`, puis la console affiche **`KVM support available: True`** : la virtualisation imbriquée fonctionne.

![Console de la GNS3 VM : KVM support available: True, IP 192.168.0.251, port 80](images/kvm-support-true.png)

L'adresse obtenue par DHCP est remplacée par une **IP fixe**, puisque c'est l'adresse que le client utilisera, dans `/etc/netplan/90_gns3vm_static_netcfg.yaml` :

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.0.251/24
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
          addresses: [192.168.0.1, 8.8.8.8]
```

En YAML, **l'indentation définit la hiérarchie** : des espaces, jamais de tabulations. Vérification : `ping 192.168.0.251` répond en 4/4, avec un `TTL=64`, la valeur typique de Linux.

---

## Incident : l'interface GNS3 se ferme au lancement

| Étape | Détail |
|---|---|
| **Symptôme** | Sur Windows 11, la fenêtre de GNS3 2.2.63 apparaît puis se ferme aussitôt |
| **Hypothèses** | Ancienne configuration, processus bloqué, installation incomplète, protection Windows |
| **Tests** | Aucun dossier `GNS3` dans `%APPDATA%` : le crash arrive avant même l'écriture de la configuration. Aucune erreur dans l'Observateur d'événements. Puis `gns3.exe --debug` : **`Please install the PyQt6.QtWebSockets module`**, un message qui menait à un ticket ouvert sur le GitHub de GNS3 |
| **Cause** | Le **Contrôle intelligent des applications** de Windows 11 bloquait un composant de cette version, trop récente pour avoir une réputation. L'indice figurait déjà dans `msinfo32` : « Stratégie Contrôle des applications : Appliqué » |
| **Correction** | Désactivation de cette protection, après avoir vérifié qu'elle pourrait être réactivée sans réinstaller Windows |
| **Vérification** | `Running GNS3 version 2.2.63 on Windows (64-bit)` |

> ⚠️ **Compromis assumé :** Microsoft Defender reste actif, et la protection sera réactivée dès qu'une version corrigée de GNS3 sortira.

---

## Connexion, test et sécurisation

**Connexion :** dans l'assistant, *Run appliances on a remote server*, avec `192.168.0.251` et le port **80**, et non `localhost:3080`, qui désigne le serveur local du portable. Le panneau *Servers Summary* affiche alors **Main server**, avec la RAM de la GNS3 VM.

**Test de bout en bout :** deux PC VPCS, en 10.0.0.1/24 et 10.0.0.2/24, se pinguent en 5/5. Leurs consoles s'ouvrent en `telnet 192.168.0.251:5000` et `:5002` : les nœuds tournent bien **sur le serveur**.

**Sécurisation :**
- Le mot de passe SSH par défaut a été changé avec `passwd`.
- Le fichier `/opt/gns3/server/gns3_server.conf` ne contenait **aucune ligne d'authentification** : les identifiants saisis dans l'assistant étaient ignorés, et tout appareil du réseau pouvait piloter le serveur. L'ajout de `auth = True`, d'un utilisateur et d'un mot de passe dédiés a réglé ce point. Le navigateur demande désormais des identifiants.
- **Limite connue :** le serveur parle en HTTP, donc sans chiffrement. Il ne doit jamais être exposé sur Internet : un accès extérieur passera par un VPN.

**Sauvegarde :** deux snapshots Proxmox **avec la RAM** permettent de revenir en arrière en un clic : **BP**, l'état propre juste après l'installation, puis **SC**, l'état sécurisé.

![Snapshots de la VM 100 dans Proxmox : BP, puis SC](images/snapshots-proxmox.png)

---

## Les images Cisco

| Image | Version | Rôle |
|---|---|---|
| IOSv | 15.9(3)M9 | Routeur, 512 Mo |
| IOSvL2 | 15.2 (20200924) | Switch, 768 Mo |

Les images extraites portaient un nom générique (`virtioa.qcow2`). Je les ai renommées selon la fiche d'appliance GNS3, puis j'ai vérifié leur empreinte avec `certutil -hashfile … MD5` : l'assistant d'import les a ensuite reconnues automatiquement. J'ai écarté les images Dynamips, qui émulent du vieux matériel et sont lentes, ainsi que les images IOU, qui exigent une licence que Cisco ne délivre qu'en interne.

> Ce dépôt ne contient **aucune image Cisco**, seulement des configurations et de la documentation.

**À savoir :** au repos, chaque IOSvL2 occupe environ la moitié d'un cœur, car la boucle principale d'IOS tourne en permanence. Sur ce serveur à 4 cœurs, c'est le **processeur**, et non la RAM, qui limite la taille des labs.

---

## Leçons apprises

1. **Lire la documentation fournie** : la fiche technique de la VM a dicté sa configuration.
2. **`--cpu host` est la clé** de la virtualisation imbriquée.
3. **Éliminer est aussi un résultat** : l'absence de configuration et d'erreur Windows a orienté vers la bonne piste, et `--debug` a donné le message exact.
4. **Tester la sécurité, plutôt que la supposer** : l'authentification que je croyais active ne l'était pas.
5. **Une protection désactivée se documente**, avec sa condition de réactivation.

---

*Lab réalisé dans le cadre de ma préparation au CCNP Enterprise. Suite : [Lab 01 — EtherChannel et Rapid PVST+](../lab-01-etherchannel-stp/README.md).*
