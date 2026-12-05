---
updated: 2026-12-04
---

# Paramètres de démarrage

## Comment utiliser les paramètres de démarrage

Modifiez la ligne de commande du noyau dans le menu de démarrage pour modifier un démarrage. Séparez les paramètres par des espaces. Après le démarrage, `cat /proc/cmdline` indique ce que le chargeur d’amorçage a transmis.

La même ligne contrôle plusieurs étapes. L’**initramfs** détecte le système, sélectionne les modules et active la persistance. **`minios-boot`** applique les règles de stockage précoces une fois la racine live assemblée. **`live-config`** configure le système en cours d’exécution, notamment les comptes et le réseau filaire. Par exemple, `ip=` indique à l’initramfs d’utiliser le réseau pour *charger MiniOS*; utilisez `network-method=` pour configurer Ethernet *une fois MiniOS chargé*. Placer `from=` ou `perchdir=` dans `LIVE_CONFIG_CMDLINE` intervient trop tard pour modifier la source de démarrage ou la session.

### Syslinux

- Appuyez sur <kbd>Échap</kbd> pendant la séquence de démarrage de MiniOS pour accéder au menu de démarrage.
- Appuyez sur <kbd>Tab</kbd> pour modifier les options de démarrage.
- Saisissez les paramètres, puis appuyez sur <kbd>Entrée</kbd> pour démarrer.

### GRUB

- Appuyez sur <kbd>E</kbd> dans le menu GRUB.
- Modifiez les paramètres de démarrage à la fin de la ligne de commande.
- Appuyez sur <kbd>F10</kbd> pour démarrer avec les nouveaux paramètres.

## Paramètres de démarrage

La colonne « Application » distingue les paramètres généralement acceptés à chaque démarrage des paramètres de compte destinés à la configuration initiale. Lorsque la persistance est activée, les composants live-config ne s’exécutent généralement qu’une seule fois ; voir [live-config](/reference/configuration/live-config).

Ce tableau est un aide-mémoire. La priorité des sources et les `from=` acceptées sont définies dans [Découverte du système dans l’initrd](/reference/boot-process/System-Discovery), le filtrage des modules dans [Chargement des modules dans l’initrd](/reference/boot-process/Module-Loading), le choix de la persistance dans [Persistance dans l’initrd](/reference/boot-process/Persistence-Internals), et les combinaisons prises en charge dans [Modes de démarrage](/using-minios/Boot-Modes).

### Démarrage en mode live, source et persistance

| Paramètre | Application | Description | Exemple |
|---|---|---|---|
| `boot=live` | Démarrage en mode live | À conserver dans les entrées de démarrage personnalisées MiniOS. Le module Dracut MiniOS l’utilise pour sélectionner la racine live, et `live-config` l’utilise pour activer la configuration live. Ne demande pas de persistance. | `boot=live` |
| `from` | À chaque démarrage | Charge les données MiniOS depuis un répertoire, un chemin de périphérique pris en charge ou une image ISO. Les formats UUID, PARTUUID et les chemins de périphériques by-id ne sont pas analysés. Seule une **`http://` seule** URL a priorité sur `ip=` et lance le [démarrage réseau](/reference/boot-process/Network-Boot) via httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Détection locale sans `from=` ni réseau | Indique l’UUID du système de fichiers du périphérique de démarrage privilégié. MiniOS le recherche avec `blkid -U`, en essayant d’abord un mappage Ventoy actif, puis le périphérique privilégié, puis les candidats habituels. Ce n’est pas un chemin `from=`UUID. | `bootuuid=1234-ABCD` |
| `load` | À chaque démarrage | Ne conserve que les `.sb` candidats dont le chemin correspond à une expression régulière étendue non ancrée ; les virgules sont interprétées comme une alternative et une plage numérique croissante complète fait l’objet d’une expansion spéciale. Filtre également `toram=trim`. Peut exclure des modules essentiels ou du noyau et rendre le système impossible à démarrer. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | À chaque démarrage | Exclut les candidats dont le chemin correspond à une expression régulière étendue non ancrée, y compris parmi `toram=trim` ; ce filtre est appliqué après `load` et peut exclure des modules essentiels ou du noyau. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | À chaque démarrage | Définit l’extension du bundle. Valeur par défaut : `sb`. La coordination avec le noyau utilise toujours des noms `.sb` littéraux ; une extension personnalisée ne peut donc pas coordonner le module `01-kernel`. | `bext=mymod` |
| `timing` | À chaque démarrage | Active l’affichage de la durée du démarrage. | `timing` |
| `union` | À chaque démarrage | Sélectionne le système de fichiers union. | `union=aufs`<br>`union=overlayfs` |
| `ip` | À chaque démarrage | Adresse statique pour le téléchargement réseau précoce. Format : `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (port HTTP PXE par défaut : **7529**). Une `from=http://...` a priorité sur `ip=` et fournit ses paramètres d’adressage ; sinon, toute valeur non vide de `ip=` force le téléchargement des données PXE et ignore les supports locaux. Il ne s’agit pas de la configuration NetworkManager de la session. Voir [Démarrage réseau](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | À chaque démarrage | Taille du cache httpfs en Mio pour le démarrage réseau HTTP ISO (`from=http://…`). Voir [Démarrage réseau](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | À chaque démarrage | Ouvre un shell de débogage à la fin de l’étape initramfs. | `rd.break` |
| `perchdir` | À chaque démarrage | Sélectionne une session de persistance numérotée ou une action. `resume` ouvre la session compatible par défaut ; `setup` permet de choisir interactivement le backend de stockage, puis crée une nouvelle session numérotée ; `new` crée directement une nouvelle session à partir des paramètres demandés ou par défaut de `perchmode`, de chiffrement, de compression et de taille ; `ask` propose les sessions enregistrées et lance automatiquement la configuration si aucune n’existe. Un sélecteur numérique inexistant peut revenir à la valeur par défaut des métadonnées ; il ne réserve ni ne crée ce numéro. Un périphérique/chemin ou un `askdisk` permet de sélectionner un autre emplacement de persistance. Utilisez un suffixe séparé par deux-points pour indiquer un chemin personnalisé. En l’absence de paramètre de persistance, MiniOS démarre proprement. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | À chaque démarrage | Taille du conteneur logique pour `dynfilefs`, `dynblk`, `vmdk` et `raw` ; ne s’applique pas à `native` ni à `squashfs`. Une valeur numérique seule ou une valeur `M`/`MB` est allouée en Mio ; `G`/`GB` et `T`/`TB` sont converties en 1 000 et 1 000 000 Mio. Sans taille explicite, les sessions DynFileFS et DynBlk créées par initrd, ainsi que les sessions VMDK, utilisent jusqu’à 16 Gio ; cette valeur par défaut est réduite si l’espace disponible après `perchreserve` est inférieur. Les vérifications de capacité du backend restent applicables. DynBlk interroge la limite du backend installé à l’aide de `dynblk limits --format dynblk` (ou `--format vmdk` pour VMDK) ; il n’existe pas de plafond distinct de 512 Gio. DynFileFS et DynBlk allouent les données à la demande. Les demandes Raw sont plafonnées à 1 000 000 Mio et limitées par l’espace disponible après `perchreserve` ; Raw est limité à 4 000 Mio sur FAT32, avec ou sans chiffrement. Les nouveaux conteneurs Raw font 4 000 Mio par défaut. Le Gestionnaire de sessions MiniOS attribue par défaut 4 000 Mio aux conteneurs DynFileFS créés manuellement et 16 Gio aux conteneurs DynBlk/VMDK. Voir [Persistance initrd](/reference/boot-process/Persistence-Internals) pour en savoir plus sur le comportement de la mémoire et du stockage du backend. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | À chaque démarrage | Marge d’allocation et seuil d’avertissement en cas d’espace insuffisant, en Mio. Cette valeur est déduite lors du dimensionnement des conteneurs nouvellement créés ou agrandis, mais ne constitue pas un quota à l’exécution et n’empêche pas les écritures ultérieures de remplir le périphérique. Valeur par défaut : 256 ; maximum : 4 096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | À chaque démarrage | Mode de stockage de la persistance.<br>`native` (par défaut) : un répertoire sur un système de fichiers POSIX accessible en écriture.<br>`dynfilefs`: un conteneur FUSE extensible au format 600, y compris sur FAT32, NTFS ou exFAT.<br>`dynblk`: un périphérique bloc noyau distinct au format 1, reposant sur des fichiers `volumeNNN.db` à allocation dynamique ; le numéro `/dev/dynblkN` est attribué dynamiquement et plusieurs volumes peuvent coexister.<br>`vmdk`: des fichiers `volume.vmdk` / `volume-sNNN.vmdk` sparse fractionnés standard, exposés par le pilote DynBlk ; sans compression. Nécessite la capacité initrd versionnée `vmdk-session-v1`.<br>`raw`: une image ext4 de taille fixe.<br>`squashfs`: un instantané compressé décompressé dans une couche supérieure reposant sur RAM. La configuration initrd crée uniquement les métadonnées de la génération zéro ; le système en cours d’exécution crée le premier instantané à la demande ou à l’arrêt. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | À la création uniquement | Couche de chiffrement facultative pour une nouvelle `raw`, `dynfilefs`, `dynblk`, ou `vmdk` session. `perchencrypt=luks` nécessite la fonctionnalité initramfs versionnée. `luks-layer-v1`Les sessions existantes tirent leur chiffrement uniquement de `session_encryption[N]`, ce paramètre ne les réinterprète ni ne les convertit. | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | À la création uniquement | Sélectionne la compression backend DynBlk pour une session DynBlk nouvellement créée : `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, ou `842`. Le codec du noyau sélectionné doit être disponible. Lorsque `perchencrypt=luks` encapsule DynBlk, MiniOS impose la compression DynBlk à `none`. VMDK ne prend pas en charge la compression : au démarrage, un codec autre que`none` est ignoré avec un avertissement. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | À chaque démarrage | Active le chemin de reprise de persistance hérité. Contrairement à `perchdir=resume`, cette option ne crée pas automatiquement de remplacement compatible lorsqu'aucune session par défaut utilisable n'existe. | `perch` |
| `toram` | À chaque démarrage | Contrôle la copie de MiniOS **du système** vers RAM. Bare `toram` seul signifie `full`; `trim`copie la configuration requise et l'ensemble des modules sélectionnés, sans les données source sans rapport. La copie de la persistance est contrôlée séparément par `perchtoram`. Lorsque la persistance est demandée et que `perchtoram` n'est pas spécifié, tout mode `toram` définit par défaut la copie de la persistance sur `trim`. Ne retirez le support qu'après avoir confirmé que la source d'origine, les boucles, les mappages et tout stockage de persistance requis ont été correctement détachés. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | À chaque démarrage avec persistance | `off` conserve le stockage d'origine ; `trim` copie la session sélectionnée Raw, DynFileFS, DynBlk, VMDK ou SquashFS ; `full`copie tous les conteneurs/clichés pris en charge ainsi que les métadonnées correspondantes. Valeur par défaut : `trim` avec le système `toram`, sinon `off`. Cette option ne demande pas la persistance à elle seule. Les données natives ne sont pas copiées : une demande native RAM réussie démarre un nouveau conteneur vide, sauf lors d'une réinitialisation, qui désactive la copie. En cas d'échec de la copie, l'opération sur le stockage se poursuit. Toute modification de RAM doit être enregistrée dans le stockage inscriptible d'origine ou dans une nouvelle session. Ignoré avec le backend du plugin de persistance Ventoy sélectionné. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Pour une création native sur FAT32/NTFS/exFAT ou en cas d’échec de la sonde POSIX, l’initrd privilégie DynBlk lorsqu’il est disponible et autorisé par Secure Boot ; sinon, il utilise DynFileFS. Ce mécanisme de repli ne modifie pas le mode de stockage d’une session existante. Si un backend Persistence Plugin Ventoy est sélectionné, une demande de persistance utilise cette image ext4 unique au lieu de sessions numérotées ;`perchdir` les choix de session sont ignorés. Voir [Fonctionnement interne de la persistance](/reference/boot-process/Persistence-Internals).

Lors d’un montage normal, l’utilitaire DynFileFS actuel convertit automatiquement le format 400 ou 500 en format 600 sur place si la taille de la partition héritée est un nombre pair de Mio. Une partition de taille impaire en Mio est refusée sans modification. Aucun paramètre de démarrage ne permet de sélectionner les anciens formats ni d’activer la conversion.

### Console, appareils et services

| Paramètre | Application | Description | Exemple |
|---|---|---|---|
| `text` | À chaque démarrage | Démarre en mode console texte. | `text` |
| `automount` | À chaque démarrage | Active le montage automatique des périphériques de stockage. | `automount` |
| `noautomount` | Événements de périphériques après le démarrage | Fait en sorte que `minios-automount` ignore les événements de périphériques, même lorsque `automount` est également présent. Cela ne désactive pas tous les montages : l’initramfs recherche séparément le texte `automount` (également présent dans `noautomount`) lors de la génération de `/etc/fstab`. | `noautomount` |
| `debug` | À chaque démarrage | Active des diagnostics de démarrage supplémentaires. | `debug` |
| `nozram` | À chaque démarrage | Désactive le swap zram. | `nozram` |
| `zramsize` | À chaque démarrage | Définit la taille du swap zram en Mio. Si cette valeur est omise, MiniOS la calcule à partir de la quantité totale de RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | À chaque démarrage | Sélectionne `lzo`, `lzo-rle`, `lz4`, `lz4hc`, ou `zstd` ; la disponibilité dépend du noyau utilisé. Si aucune valeur n’est indiquée, la valeur par défaut du noyau est conservée. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | À chaque démarrage | Définit la cible systemd par défaut. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | À chaque démarrage | Active les services systemd spécifiés au démarrage. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | À chaque démarrage | Désactive les services systemd spécifiés au démarrage. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | À chaque démarrage | Désactive les changements automatiques de résolution d’écran dans les machines virtuelles. La résolution par défaut de XFCE est de 1280x800. | `novirtres` |
| `virtres` | À chaque démarrage | Définit la résolution d’écran de XFCE dans les machines virtuelles. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Configuration active une fois la racine assemblée

Ces options sont utilisées par `live-config`. Le tableau utilise des noms abrégés ; la référence [à la configuration active](/reference/configuration/live-config) indique les noms correspondants, les variables de configuration et les conditions propres à chaque composant. Le fait de repasser une option ne relance pas nécessairement un composant déjà exécuté dans une session persistante.`live-config.`

| Paramètre | Application | Description | Exemple |
|---|---|---|---|
| `components` | À chaque démarrage | Exécute uniquement les composants de configuration active indiqués, dans l’ordre des composants. | `components=hostname,user-setup,sudo` |
| `nocomponents` | À chaque démarrage | Exécute tous les composants de configuration active sauf ceux indiqués. | `nocomponents=anacron,apport` |
| `hostname` | À chaque démarrage | Définit le nom d’hôte du système. | `hostname=minios` |
| `username` | Configuration initiale | Définit le nom d’utilisateur créé pour la connexion automatique. | `username=live` |
| `user-default-groups` | Configuration initiale | Définit les groupes par défaut de l’utilisateur créé. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Configuration initiale | Définit le nom complet de l’utilisateur créé. | `user-fullname="MiniOS Live User"` |
| `root-password` | Configuration initiale | Définit le mot de passe root en texte brut. | `root-password=toor` |
| `root-password-crypted` | Configuration initiale | Définit le mot de passe root sous forme de hachage crypt. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Configuration initiale | Définit le mot de passe utilisateur en texte brut. | `user-password=live` |
| `user-password-crypted` | Configuration initiale | Définit le mot de passe utilisateur sous forme de hachage crypt. | `user-password-crypted=$y$j9T$...` |
| `locales` | À chaque démarrage | Définit une ou plusieurs paramètres régionaux du système. | `locales=en_US.UTF-8` |
| `timezone` | À chaque démarrage | Définit le fuseau horaire du système. | `timezone=Europe/Berlin` |
| `keyboard-model` | À chaque démarrage | Définit le modèle de clavier. | `keyboard-model=pc105` |
| `keyboard-layouts` | À chaque démarrage | Définit les dispositions de clavier, séparées par des virgules. | `keyboard-layouts=us,de` |
| `keyboard-variants` | À chaque démarrage | Définit les variantes de clavier correspondant aux dispositions, séparées par des virgules. | `keyboard-variants=,dvorak` |
| `keyboard-options` | À chaque démarrage | Définit les options du clavier. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Configuration initiale | Empêche live-config d'accorder les privilèges sudo et PolicyKit. | `noroot` |
| `noautologin` | À chaque démarrage | Empêche live-config de configurer la connexion automatique sur la console et en mode graphique ; la configuration persistante existante n'est pas supprimée. | `noautologin` |
| `nottyautologin` | À chaque démarrage | Empêche uniquement la configuration de la connexion automatique sur la console ; la configuration persistante existante n'est pas supprimée. | `nottyautologin` |
| `nox11autologin` | À chaque démarrage | Empêche uniquement la configuration de la connexion automatique en mode graphique ; la configuration persistante existante n'est pas supprimée. | `nox11autologin` |
| `xorg-driver` | À chaque démarrage | Sélectionne un pilote Xorg au lieu de procéder à la détection automatique. | `xorg-driver=nouveau` |
| `xorg-resolution` | À chaque démarrage | Définit la résolution Xorg au lieu de procéder à la détection automatique. | `xorg-resolution=1920x1080` |
| `module-mode` | À chaque démarrage | Sélectionne `simple` ou `merged` [l'intégration des modules](/reference/configuration/live-config#module-integration-and-package-state). Le mode `merged` actualise également les utilisateurs et les caches. | `module-mode=merged` |
| `link-user-dirs` | À chaque démarrage | Lie les répertoires utilisateur gérés à un support MiniOS inscriptible. Cette option est incompatible avec `bind-user-dirs` et indisponible avec tout mode `toram` ou lorsque la session de persistance active est chiffrée avec LUKS. Le chiffrement actif est déterminé à partir de la session en cours, et non de la demande de création `perchencrypt`. | `link-user-dirs` |
| `bind-user-dirs` | À chaque démarrage | Monte les répertoires utilisateur gérés depuis un support MiniOS inscriptible à l'aide de montages bind. Cette option est soumise aux mêmes restrictions concernant `toram` et le chiffrement de la session active que `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | À chaque démarrage | Définit l'emplacement relatif au support utilisé par `link-user-dirs` ou `bind-user-dirs`. Valeur par défaut : `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | À chaque démarrage | Récupère et exécute des hooks depuis le système de fichiers, le support live ou des URL prises en charge par wget. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Considérations de sécurité

La ligne de commande du noyau est en texte clair et généralement visible dans la configuration du chargeur d’amorçage, `/proc/cmdline`, ainsi que dans les diagnostics. N’incluez pas de secrets réutilisables dans `root-password=` ni dans `user-password=`. Préférez les paramètres `*-crypted` correspondants, tout en considérant les hachages de mots de passe exposés comme sensibles.

Les hooks s’exécutent avec les privilèges du code d’amorçage. Un `http://` hook ne bénéficie ni du chiffrement du transport ni de l’authentification du serveur. Toute personne capable de modifier le chemin réseau peut donc le remplacer. Utilisez uniquement des contenus et des mécanismes de distribution fiables ; n’utilisez pas de hook HTTP non authentifié pour un démarrage sensible du point de vue de la sécurité.

Voir `man 7 bootparam` pour connaître les paramètres généraux du noyau Linux.

Pour en savoir plus sur les paramètres de live-config, consultez [live-config](/reference/configuration/live-config).

Pour charger MiniOS via le réseau (PXE et ISO HTTP), consultez [Amorçage réseau](/reference/boot-process/Network-Boot).

## Paramètres de cache et de journal des sessions persistantes

| Paramètre | Application | Description | Exemple |
|---|---|---|---|
| `log-storage` ou `live-config.log-storage` | À chaque démarrage avec une persistance validée | `persistent` (par défaut) ou `volatile`. En mode volatile, journald utilise jusqu’à 32 Mio et le système `/var/log` de fichiers ordinaire utilise un tmpfs de 32 Mio. Les diagnostics de démarrage sont conservés séparément ; avec une persistance durable, ils restent sur le stockage. Un système de fichiers de journalisation RAM plein ne déborde pas sur la clé USB. | `log-storage=volatile` |
| `apt-cache` ou `live-config.apt-cache` | À chaque démarrage avec une persistance validée | `persistent` (par défaut) ou `volatile` pour `/var/cache/apt/archives`. Le tmpfs fait 256 Mio si au moins 1 Gio est disponible, ou 512 Mio si au moins 2 Gio sont disponibles. Un swap autre que zRAM le désactive ; les téléchargements volumineux peuvent le saturer. Les listes de dépôts et l’état de dpkg restent dans la couche de session. | `apt-cache=volatile` |
| `browser-cache` ou `live-config.browser-cache` | À chaque démarrage avec une persistance validée | `persistent` (par défaut) ou `volatile`. Si au moins 1 Gio est disponible et qu’il n’y a pas de swap autre que zRAM, les répertoires de cache standard des navigateurs de l’utilisateur live partagent un tmpfs de 512 Mio. Une règle Firefox gérée désactive la mise en cache sur disque en l’absence d’autres fichiers de règles. Les profils et les autres caches restent dans la couche de session. | `browser-cache=volatile` |

Les trois paramètres de stratégie de stockage sont analysés par `minios-boot` avant le système d’initialisation normal, et **non** par le sélecteur de persistance précoce. Ils n’activent pas `perch`. Ils nécessitent une activation réussie sur un stockage durable ou une session inscriptible RAM avec des informations `ram-origin` protégées ; ils ne garantissent pas la durabilité des modifications RAM sans enregistrement. Un initrd compatible annonce `perch-storage-v1` à l’adresse `/run/initramfs/etc/minios-initramfs-storage`. Configurator et `config.conf` proposent les mêmes options ; voir [Performances](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) pour connaître les limites, les priorités et les restrictions liées à l’installation du navigateur.
