---
updated: 2026-11-30
program_commits:
    minios-installer: bec06adcd0fd717d1184edaf6995b68ed1ee6d4f
---

# Programme d’installation MiniOS

Le Programme d’installation MiniOS est un assistant GTK et un outil en ligne de commande permettant de déployer un système depuis une session live MiniOS. Écrire ou copier MiniOS sur un support amovible est déjà une méthode d’installation ; le Programme d’installation MiniOS est l’outil de déploiement géré à utiliser lorsque vous souhaitez contrôler la disposition de la cible, configurer la persistance ou effectuer une conversion native facultative.

## Avant de commencer

Un mauvais choix de cible ou de partitionnement peut entraîner une perte de données. Sauvegardez les fichiers importants, déconnectez les disques inutiles et identifiez la cible à l’aide de son chemin de périphérique, de son modèle et de sa capacité. La confirmation finale est le dernier moment où l’installation peut être annulée sans risque.

Le disque contenant le système live MiniOS en cours d’exécution est exclu de la sélection de la cible. Pour des conseils généraux sur la capacité, consultez le [Guide de compatibilité matérielle](/getting-started/Hardware-Compatibility).

## Modes d’installation

**Mode live** copie les modules compressés MiniOS sélectionnés et les fichiers d’amorçage. Le résultat reste MiniOS : il conserve la structure modulaire du système live, la configuration d’amorçage MiniOS, les procédures de gestion MiniOS et la persistance de session facultative.

**Mode natif** crée un environnement de bureau Debian classique à partir de l’image MiniOS sélectionnée. Il décompresse les modules sélectionnés dans un système de fichiers racine inscriptible, conserve l’environnement de bureau choisi et les applications courantes, supprime l’environnement d’exécution live MiniOS et les utilitaires propres au mode live, installe les paquets Debian requis, génère un initramfs classique et installe le chargeur d’amorçage. Le programme d’installation détecte la prise en charge du mode natif à partir de l’image démarrée. Si les métadonnées requises du noyau et les paramètres d’architecture EFI sont absents, le mode de compatibilité autorise uniquement l’installation live.

::: warning Le mode natif modifie la gestion du système
Le système installé conserve l’expérience de bureau familière MiniOS — son apparence, l’environnement de bureau choisi et les applications courantes — mais n’utilise plus l’architecture live MiniOS. Lors de la conversion, le programme d’installation supprime les `minios-*` paquets et autres utilitaires propres au mode live, car les sessions, `.sb` modules, la gestion modulaire du noyau et la configuration d’amorçage live ne sont plus utilisés. Après le redémarrage, gérez le système comme un environnement de bureau Debian classique, avec APT, les paquets du noyau Debian, l’initramfs standard et le chargeur d’amorçage installé. Consultez [À propos de MiniOS](/getting-started/About-MiniOS).
:::

Ce déploiement diffère de l’écriture brute d’une image ISO, d’une configuration multiboot à partir de fichiers ISO avec Ventoy ou d’une installation live basée sur des fichiers. Consultez [Méthodes d’installation](/installing-minios/Installation-Methods) pour comprendre la différence.

## Lancer le programme d’installation graphique

Ouvrez le Programme d’installation MiniOS depuis la catégorie **MiniOS** du menu des applications. Vous pouvez également le lancer depuis un terminal ; il demandera une autorisation administrateur si nécessaire :

```bash
minios-installer
```

L’assistant recueille les paramètres du mode d’installation, de sécurité, de localisation, du réseau filaire, du clavier, du compte, des modules, du stockage et de l’amorçage. Vérifiez précisément la disposition des partitions et le récapitulatif des opérations avant de valider la confirmation finale, qui entraîne des modifications irréversibles.

## Options de partitionnement et configurations d’amorçage

L’installateur graphique propose les options de partitionnement suivantes lorsque la cible est compatible :

- Effacer tout crée une nouvelle table de partitions et détruit toutes les données du disque cible.
- L’espace libre utilise l’espace non alloué approprié sans réduire un système de fichiers existant.
- En mode Live, **Installer Live dans /minios sur une partition existante** conserve la partition et son étiquette. Cette option accepte ext2, ext3, ext4, FAT32 ou NTFS si celui-ci est compatible. Sur ext2 et FAT32, `/minios` ne doit pas déjà exister. Sur ext3/ext4, le remplacement nécessite la prise en charge de l’échange atomique de répertoires ; le système de fichiers NTFS doit être propre et inscriptible. La confirmation du remplacement remplace **l’arborescence entière**, y compris les sessions enregistrées et les modules personnalisés. Sauvegardez-les au préalable.
- L’option Côte à côte réduit une partition ext2, ext3, ext4 ou NTFS éligible, non montée et située en dernière position. Les configurations modifiées, montées, imbriquées, ambiguës ou présentant tout autre risque sont refusées. L’installateur peut demander confirmation avant de télécharger les outils de système de fichiers manquants.
- Le partitionnement manuel est disponible uniquement pour les conversions natives dans l’interface graphique, sur des disques directs compatibles. Les modifications sont mises en attente jusqu’à la confirmation finale.

Les configurations d’amorçage automatiques sont BIOS/MBR, UEFI/MBR et UEFI/GPT. UEFI fonctionne avec GPT ou avec une configuration MBR principale. BIOS est pris en charge sur MBR principal, mais pas sur GPT. Les configurations MBR préservant des partitions étendues ou logiques ne sont pas prises en charge.

Pour **Effacer tout** en mode Live, **Automatique** sélectionne MBR même lorsque l’installateur est lancé sous UEFI. Les cibles Live MBR conservent les fichiers EFI et reçoivent un chargeur d’amorçage BIOS ; elles prennent donc en charge les deux modes de firmware. Les disques de 2 Tio ou plus nécessitent de sélectionner explicitement **UEFI/GPT** ; les cibles Live GPT sont réservées à UEFI. L’effacement total en mode natif suit une politique distincte, qui dépend du firmware. Les installations dans l’espace libre ou côte à côte conservent la table de partitions existante.

Le mode manuel permet de créer, supprimer, formater et réutiliser des partitions ; de réduire un système de fichiers pris en charge à partir de sa fin ; d’attribuer des points de montage, une partition système EFI et un espace d’échange ; et d’annuler ou de réinitialiser les modifications en attente. Il ne prend pas en charge LVM, RAID, les racines natives LUKS, le stockage mappé ou imbriqué, bcache, ZFS ni la modification des sous-volumes Btrfs. Le chiffrement LUKS2 d’une session de persistance Live ne chiffre pas un système de fichiers racine natif.

## Systèmes de fichiers

- Les systèmes live peuvent utiliser ext2, ext4, Btrfs, FAT32 ou NTFS si les outils requis sont installés.
- Le système de fichiers racine créé par conversion native peut utiliser ext2, ext4 ou Btrfs. Ext4 est le choix général par défaut.
- Les systèmes de fichiers ext3 existants peuvent être réutilisés ou réduits lorsque cela est possible, mais ext3 n’est pas proposé pour un nouveau formatage.
- FAT32 ne permet pas de stocker des fichiers de 4 Gio ou plus et est disponible uniquement pour les systèmes live.
- NTFS est disponible uniquement pour les systèmes live, mais une partition NTFS compatible peut être réduite pour une installation en parallèle.

L’espace requis comprend les données des modules sélectionnés, les fichiers de démarrage, l’espace de persistance demandé et une réserve de 25 % pour le système de fichiers. L’espace EFI et celui du swap natif sont calculés séparément.

## Configuration et sécurité

L’installateur permet de définir la langue, le fuseau horaire, le clavier, le nom d’utilisateur, les mots de passe, les groupes d’utilisateurs, le nom d’hôte, les services, le menu de démarrage et la sélection des modules. La sélection d’une couche système supérieure inclut les couches système inférieures requises. Les modules personnalisés provenant de `minios/modules/` sont sélectionnés indépendamment, même lorsque leurs noms de fichier ressemblent à ceux de modules système ou de noyau.

Les profils de sécurité sont `convenient`, `balanced` et `strict`. En mode live, la valeur par défaut est `convenient` ; la conversion native démarre à partir de `balanced`. Les paramètres SSH et XRDP sont indépendants du profil sélectionné. Vérifiez les services d’accès à distance avant la première connexion réseau. Après la conversion native, la configuration de sécurité suit le processus habituel d’administration d’un système Debian.

La configuration réseau comprend le nom d’hôte et la configuration filaire en DHCP ou en IPv4 statique. L’installateur ne crée ni ne modifie les profils Wi-Fi. La conversion native et certaines opérations en parallèle peuvent nécessiter un accès réseau, avec votre consentement, pour obtenir les paquets GRUB, EFI, initramfs, `os-prober`, ou de redimensionnement du système de fichiers avant toute modification du disque.

## Persistance des sessions live

La persistance s’applique uniquement aux installations live. Lorsque `minios-session` est disponible, le Programme d’installation MiniOS peut créer et activer une véritable session numérotée directement sur la cible avant la fin de l’installation. **Configurer automatiquement au premier démarrage** ignore cette étape ; MiniOS peut ensuite créer le stockage de session à l’aide de son mécanisme habituel de persistance au démarrage.

Le programme d’installation propose les moteurs de stockage suivants lorsque le système en cours d’exécution et la cible les prennent en charge :

- `native` stocke les modifications de la session live directement dans le répertoire de session sur un système de fichiers cible compatible POSIX. Malgré son nom, il s’agit d’un **moteur de persistance live** sans rapport avec une installation native. Il n’est pas proposé sur FAT32 ni NTFS.
- DynFileFS crée un stockage ext4 extensible adossé à un fichier, au format 600. La taille choisie correspond à la limite logique, et non à l’espace réservé à l’avance. La taille par défaut est de 4000 MiB.
- DynBlk crée un système de fichiers ext4 sur un périphérique bloc à allocation fine fourni par le pilote de noyau DynBlk. Les données de session sont stockées dans des fichiers segmentés `volumeNNN.db` alloués au fur et à mesure des besoins ; la taille choisie correspond donc à une limite logique, et non à l’espace disque préalloué. Par défaut, le programme d’installation définit la taille des nouvelles sessions DynBlk à 16384 MiB. Pour les sessions DynBlk non chiffrées, le programme d’installation peut sélectionner un codec de compression pris en charge à la fois par le système en cours d’exécution et par l’initrd copié sur la cible.
- VMDK utilise le pilote DynBlk pour créer un stockage VMDK standard, fractionné et à allocation clairsemée (`volume.vmdk` et `volume-sNNN.vmdk`). Il utilise le même modèle d’allocation fine et la même taille par défaut de 16384 MiB que DynBlk, mais la compression par le moteur de stockage n’est pas disponible.
- Raw crée une image ext4 de taille fixe et réserve immédiatement la capacité choisie. La taille par défaut est de 4000 MiB.

LUKS2 est une couche de chiffrement distincte qui peut encapsuler le stockage de session Raw, DynFileFS, DynBlk ou VMDK. Le programme d’installation ne recueille la phrase secrète confirmée que lors de la création de la session et la transmet à `minios-session` via l’entrée standard ; elle n’est incluse ni dans les arguments de ligne de commande, ni dans les journaux, ni dans la configuration persistante. La phrase secrète sera ensuite nécessaire pour déverrouiller la session chiffrée au démarrage. LUKS2 n’est proposé que si l’environnement en cours d’exécution et l’initrd copié sur la cible indiquent tous deux une prise en charge compatible. La compression DynBlk est désactivée lorsque LUKS2 est sélectionné.

Le stockage de session DynBlk et VMDK n’est pas disponible lorsque Secure Boot UEFI est activé, car le module de noyau externe DynBlk utilisé par ces moteurs n’est pas signé par MiniOS. Sur FAT32, les conteneurs Raw sont limités à 4000 MiB ; DynFileFS, DynBlk et le stockage VMDK fractionné ne nécessitent pas qu’un seul fichier dépasse la limite de 4 Gio de FAT32, mais restent soumis aux limites propres à leur moteur et à l’espace libre disponible.

Comme le programme d’installation crée et active la session choisie sur la cible, il ne dépend pas de `perchmode` ni de `perchsize` pour créer ce stockage au premier démarrage. Ces paramètres de démarrage décrivent toujours la création et la sélection de la persistance pilotées par l’initrd, en dehors du processus d’installation avec création préalable de la session. Consultez [Gestion des sessions](/using-minios/Sessions-and-Persistence), [Persistance de l’initrd](/reference/boot-process/Persistence-Internals) et [Paramètres de démarrage](/reference/Boot-Parameters).

<a id="command-line-deployment"></a>

## Déploiement en ligne de commande

`minios-deploy` est destiné à l’automatisation, aux tests et à la récupération. Le partitionnement manuel et la configuration interactive d’un réseau filaire sont réservés à l’interface graphique.

Afficher la liste des disques reconnus comme installables :

```bash
minios-deploy list-disks
```

Pour installer un répertoire Live, utilisez `--placement directory --data-partuuid UUID` avec `plan` et `install`. Indiquez le **PARTUUID** de la partition cible, et non son UUID de système de fichiers. L’installateur configure lui-même la sélection au démarrage et exige que chaque initrd qu’il copie prenne en charge `bootuuid-v1`. Si l’image source ne prend pas en charge cette fonction, utilisez une image plus récente. Ajoutez `--replace-directory` uniquement si vous souhaitez remplacer un `/minios` existant sur un système de fichiers prenant en charge le remplacement.

Remplacez `/dev/sdb` dans chaque exemple par le disque cible vérifié. Commencez par afficher un plan sans effectuer de modifications :

```bash
minios-deploy plan /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000
```

Affichez un aperçu des commandes de déploiement correspondantes sans écrire sur le disque :

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --dry-run
```

Ne lancez l’installation réelle qu’après avoir vérifié le plan, l’identité de la cible et le résultat de l’exécution à blanc. `--yes` autorise les modifications destructives :

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --yes
```

Si vous souhaitez délibérément effectuer une conversion native dans l’espace libre existant, utilisez les mêmes options de stockage pour la planification et l’installation :

```bash
minios-deploy plan /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto
sudo minios-deploy install /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto --security-profile balanced \
  --download-packages --yes
```

La conversion native peut ne pas apparaître dans l’aide de l’interface en ligne de commande si l’image ne prend pas en charge l’installation native. L’interface en ligne de commande accepte également des options de configuration pour les comptes, la langue et la région, le fuseau horaire, le clavier, le nom d’hôte, les services et une image de base `config.conf`. Vérifiez les options exactes disponibles dans l’image en cours d’exécution :

```bash
minios-deploy install --help
man minios-deploy
```

Évitez `--password` et `--root-password` dans les environnements partagés, car les arguments de ligne de commande en clair peuvent être exposés dans l’historique du shell et la liste des processus. Utilisez plutôt l’installateur graphique ou une procédure de configuration sécurisée.
