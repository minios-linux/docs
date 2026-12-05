---
updated: 2026-12-04
---

# Boot-Parameter

## Bootparameter verwenden

Bearbeiten Sie die Kernel-Befehlszeile im Bootmenü, um einen einzelnen Start anzupassen. Trennen Sie die Parameter durch Leerzeichen. Nach dem Start `cat /proc/cmdline`zeigt, was der Bootloader übergeben hat.

Dieselbe Zeile steuert mehrere Phasen. Das **initramfs** findet das System, wählt Module aus und aktiviert die Persistenz. **`minios-boot`** wendet die Speicherregeln frühzeitig an, nachdem das Live-Root-Dateisystem eingerichtet wurde. **`live-config`** konfiguriert das laufende System, einschließlich Benutzerkonten und kabelgebundenem Netzwerk. Zum Beispiel weist `ip=` das initramfs an, das Netzwerk zu verwenden, um *laden MiniOS*; verwenden Sie `network-method=` zum Konfigurieren von Ethernet *nachdem MiniOS geladen wurde*. Wenn Sie `from=` oder `perchdir=` in `LIVE_CONFIG_CMDLINE` setzen, ist es zu spät, um die Startquelle oder Sitzung zu ändern.

### Syslinux

- Drücken Sie <kbd>Esc</kbd> während der MiniOS-Startsequenz, um das Boot-Menü aufzurufen.
- Drücken Sie <kbd>Tab</kbd> um die Boot-Optionen zu bearbeiten.
- Geben Sie die Parameter ein und drücken Sie <kbd>Enter</kbd> um zu starten.

### GRUB

- Drücken Sie <kbd>E</kbd> im GRUB-Menü.
- Bearbeiten Sie die Boot-Parameter am Ende der Befehlszeile.
- Drücken Sie <kbd>F10</kbd> um mit den neuen Einstellungen zu starten.

## Boot-Parameter

Die Spalte „Anwendung“ unterscheidet zwischen Parametern, die normalerweise bei jedem Start akzeptiert werden, und Kontoeinstellungen, die für die Ersteinrichtung vorgesehen sind. Bei aktivierter Persistenz werden Komponenten von live-config normalerweise nur einmal ausgeführt; siehe [live-config](/reference/configuration/live-config).

Diese Tabelle dient als Kurzübersicht. Die Rangfolge der Quellen und zulässige`from=` Formen sind unter [Systemerkennung im Initrd](/reference/boot-process/System-Discovery), die Filterung von Modulen unter [Laden von Modulen im Initrd](/reference/boot-process/Module-Loading), die Auswahl der Persistenz unter [Persistenz im Initrd](/reference/boot-process/Persistence-Internals) und unterstützte Kombinationen unter [Startmodi](/using-minios/Boot-Modes).

### Live-Start, Quelle und Persistenz

| Parameter | Anwendung | Beschreibung | Beispiel |
|---|---|---|---|
| `boot=live` | Live-Start | In benutzerdefinierten MiniOS-Starteinträgen beibehalten. Das MiniOS-Dracut-Modul verwendet den Wert zur Auswahl des Live-Root-Dateisystems, und `live-config` verwendet ihn, um die Live-Konfiguration zu aktivieren. Der Parameter fordert keine Persistenz an. | `boot=live` |
| `from` | Bei jedem Start | Lädt MiniOS-Daten aus einem Verzeichnis, einem unterstützten Gerätepfad oder einer ISO-Datei. UUID-, PARTUUID- und by-id-Geräteangaben werden nicht ausgewertet. Eine wörtliche **`http://` allein**-URL hat Vorrang vor `ip=` und startet [Netzwerkstart](/reference/boot-process/Network-Boot) über httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Lokale Suche ohne `from=` oder Netzwerkverbindung | Gibt einen Hinweis auf die Dateisystem-UUID des bevorzugten Startgeräts. MiniOS ermittelt es mit `blkid -U`, wobei zuerst eine aktive Ventoy-Zuordnung, dann das bevorzugte Gerät und anschließend die üblichen Kandidaten ausprobiert werden. Es handelt sich nicht um einen `from=`-UUID-Pfad. | `bootuuid=1234-ABCD` |
| `load` | Bei jedem Start | Behält `.sb`-Kandidaten bei, deren Pfad einem nicht verankerten erweiterten regulären Ausdruck entspricht. Kommas gelten als Alternativen; ein vollständig angegebener aufsteigender Zahlenbereich wird speziell erweitert. Filtert außerdem `toram=trim` heraus. Dadurch können wichtige oder Kernel-Module ausgeschlossen und das System unbootbar werden. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | Bei jedem Start | Schließt Kandidaten aus, deren Pfad einem nicht verankerten erweiterten regulären Ausdruck entspricht, auch aus `toram=trim`; wird nach `load` angewendet und kann wichtige oder Kernel-Module ausschließen. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | Bei jedem Start | Legt die Bundle-Erweiterung fest. Standard: `sb`. Für die Kernel-Abstimmung werden weiterhin wörtliche Namen verwendet, sodass eine benutzerdefinierte Erweiterung die Abstimmung mit dem `.sb`-Modul nicht ermöglicht.`01-kernel`-Modul. | `bext=mymod` |
| `timing` | Bei jedem Start | Aktiviert die Ausgabe von Startzeitmessungen. | `timing` |
| `union` | Bei jedem Start | Wählt das Union-Dateisystem aus. | `union=aufs`<br>`union=overlayfs` |
| `ip` | Bei jedem Start | Statische Adresse für den frühen Netzwerkabruf. Format: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (Standard-PXE-HTTP-Port **7529**). Eine wörtliche `from=http://...` hat Vorrang vor `ip=` und verwendet dessen Adressierungsfelder. Andernfalls erzwingt jeder nicht leere Wert von `ip=` den PXE-Daten-Download und überspringt lokale Medien. Dies ist keine NetworkManager-Konfiguration für die Sitzung. Weitere Informationen unter [Netzwerkstart](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | Bei jedem Start | Größe des httpfs-Caches in MiB für den HTTP-Netzwerkstart von ISO-Dateien (`from=http://…`). Siehe [Netzwerkstart](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | Bei jedem Start | Öffnet am Ende der Initramfs-Phase eine Debug-Shell. | `rd.break` |
| `perchdir` | Bei jedem Start | Wählt eine nummerierte Persistenzsitzung oder eine Aktion aus. `resume` öffnet die standardmäßige kompatible Sitzung; `setup` wählt interaktiv das Speicher-Backend aus und erstellt anschließend eine neue nummerierte Sitzung; `new` erstellt direkt eine neue Sitzung mit den angeforderten bzw. standardmäßigen Einstellungen für `perchmode`, Verschlüsselung, Komprimierung und Größe; `ask` bietet gespeicherte Sitzungen an und startet automatisch die Einrichtung, wenn keine vorhanden sind. Bei einer nicht vorhandenen numerischen Auswahl kann auf den Standardwert der Metadaten zurückgegriffen werden; die Nummer wird dadurch weder reserviert noch erstellt. Ein Gerät/Pfad oder eine `askdisk`-Angabe wählt einen anderen Persistenzspeicherort aus. Verwenden Sie für einen benutzerdefinierten Pfad ein durch Doppelpunkt getrenntes Suffix. Ohne Persistenzparameter startet MiniOS mit einem sauberen Zustand. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | Bei jedem Start | Logische Containergröße für `dynfilefs`, `dynblk`, `vmdk` und `raw`; gilt nicht für `native` oder `squashfs`. Eine reine Zahl oder ein Wert mit `M`/`MB` wird in MiB zugewiesen; `G`/`GB` und `T`/`TB` werden in 1000 bzw. 1.000.000 MiB umgerechnet. Ohne explizite Größenangabe verwenden mit Initrd erstellte DynFileFS, DynBlk- und VMDK-Sitzungen bis zu 16 GiB und verringern diesen Standardwert, wenn nach `perchreserve`. Es gelten weiterhin die Kapazitätsprüfungen des Backends. DynBlk fragt die installierte Backend-Grenze mit `dynblk limits --format dynblk` ab (bei VMDK mit `--format vmdk`; es gibt keine separate Obergrenze von 512 GiB. DynFileFS und DynBlk weisen Nutzdaten bei Bedarf zu. Anforderungen für Raw sind auf 1.000.000 MiB und den verfügbaren Speicherplatz nach `perchreserve` begrenzt; Raw ist auf FAT32 unabhängig von der Verschlüsselung auf 4000 MiB beschränkt. Neue Raw-Container haben standardmäßig eine Größe von 4000 MiB. Der MiniOS-Sitzungsmanager legt für manuell erstellte DynFileFS-Container standardmäßig 4000 MiB und für DynBlk/VMDK 16 GiB fest. Siehe [Initrd-Persistenz](/reference/boot-process/Persistence-Internals) zu Speicher- und Speicherverhalten der Backends. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | Bei jedem Start | Reserve und Schwellenwert für die Warnung bei wenig Speicherplatz in MiB. Wird beim Bemessen neuer oder beim Vergrößern vorhandener Container abgezogen, ist aber kein Laufzeitkontingent und verhindert nicht, dass spätere Schreibvorgänge das Gerät füllen. Standard: 256; Maximum: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | Bei jedem Start | Persistenz-Speichermodus.<br>`native` (Standard): ein Verzeichnis auf einem beschreibbaren POSIX-Dateisystem.<br>`dynfilefs`: ein erweiterbarer FUSE-Container im Format 600, auch auf FAT32, NTFS oder exFAT.<br>`dynblk`: ein separates Kernel-Blockgerät im Format 1, das durch dünn bereitgestellte `volumeNNN.db`-Dateien unterstützt wird; die tatsächliche `/dev/dynblkN`-Nummer wird dynamisch zugewiesen, und mehrere Volumes können gleichzeitig vorhanden sein.<br>`vmdk`: standardmäßige, aufgeteilte, sparse `volume.vmdk` / `volume-sNNN.vmdk`-Dateien, die vom Treiber DynBlk bereitgestellt werden; keine Komprimierung. Erfordert die versionierte `vmdk-session-v1`-Initrd-Funktion.<br>`raw`: ein ext4-Image fester Größe.<br>`squashfs`: ein komprimierter Snapshot, der in eine durch RAM unterstützte obere Ebene entpackt wird. Die Initrd-Einrichtung erstellt nur Metadaten für Generation null; das laufende System erstellt den ersten Snapshot bei Bedarf oder beim Herunterfahren. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Nur bei der Erstellung | Optionale Verschlüsselungsebene für eine neu erstellte `raw`, `dynfilefs`, `dynblk`, oder `vmdk` Sitzung. `perchencrypt=luks` erfordert die versionierte `luks-layer-v1` initramfs-Funktion. Bei bestehenden Sitzungen wird die Verschlüsselung ausschließlich aus `session_encryption[N]` abgeleitet; dieser Parameter interpretiert sie daher nicht neu und konvertiert sie auch nicht. | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Nur bei der Erstellung | Legt die DynBlk-Komprimierung des Backends für eine neu erstellte DynBlk-Sitzung fest: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, oder `842`. Der ausgewählte Kernel-Codec muss verfügbar sein. Wenn `perchencrypt=luks` DynBlk umschließt, erzwingt MiniOS die DynBlk-Komprimierung auf `none`. VMDK unterstützt keine Komprimierung: Beim Booten wird ein Nicht-`none`-Codec mit einer Warnung ignoriert. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | Bei jedem Start | Aktiviert den veralteten Fortsetzungspfad für Persistenz. Anders als `perchdir=resume` wird dabei nicht automatisch ein kompatibler Ersatz erstellt, wenn keine verwendbare Standardsitzung vorhanden ist. | `perch` |
| `toram` | Bei jedem Start | Steuert das Kopieren der MiniOS-**Systemdaten** nach RAM. Ohne weitere Angabe ist `toram` der Wert `full`; `trim` kopiert die erforderliche Konfiguration und den ausgewählten Modulsatz, lässt aber nicht zugehörige Quelldaten aus. Das Kopieren von Persistenzdaten wird separat über `perchtoram` gesteuert. Wenn Persistenz angefordert wird und `perchtoram` nicht angegeben ist, wird bei jedem aktiven `toram`-Modus das Kopieren der Persistenzdaten standardmäßig auf `trim` gesetzt. Entfernen Sie das Medium erst, nachdem Sie sich vergewissert haben, dass die ursprüngliche Quelle, Loops, Zuordnungen und gegebenenfalls erforderliche Persistenzspeicher erfolgreich getrennt wurden. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | Bei jedem Start mit Persistenz | `off` behält den ursprünglichen Speicher bei; `trim` kopiert die ausgewählte Raw-, DynFileFS-, DynBlk-, VMDK- oder SquashFS-Sitzung; `full` kopiert alle unterstützten Container/Snapshots und die zugehörigen Metadaten. Standard: `trim` mit System-`toram`, andernfalls `off`. Fordert nicht eigenständig Persistenz an. Native Daten werden nicht kopiert: Bei einer erfolgreichen nativen Anforderung für RAM wird ein neuer leerer Container gestartet, außer beim Zurücksetzen, wobei das Kopieren deaktiviert wird. Änderungen an RAM müssen im ursprünglichen beschreibbaren Speicher oder als neue Sitzung gespeichert werden. Wird mit dem ausgewählten Backend Ventoy Persistence Plugin ignoriert. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Bei nativer Erstellung auf FAT32/NTFS/exFAT oder wenn eine POSIX-Prüfung fehlschlägt, bevorzugt die initrd DynBlk, sofern verfügbar und durch Secure Boot erlaubt, andernfalls DynFileFS. Dieses Fallback ändert den Speichermodus einer bestehenden Sitzung nicht. Wenn ein Ventoy-Backend ausgewählt ist, wird bei einer Persistenzanforderung statt nummerierter Sitzungen dieses eine ext4-Image verwendet;`perchdir` Sitzungsoptionen werden ignoriert. Weitere Informationen finden Sie unter [Interna der Persistenz](/reference/boot-process/Persistence-Internals).

Bei einem normalen Mount konvertiert der aktuelle DynFileFS das Format 400 oder 500 automatisch direkt in 600, wenn die Größe der alten Aufteilung eine gerade Anzahl von MiB beträgt. Bei einer Aufteilung mit ungerader MiB-Größe wird die Konvertierung ohne Änderungen abgebrochen. Es gibt keinen Boot-Parameter, mit dem sich die alten Formate auswählen oder die Konvertierung aktivieren lässt.

### Konsole, Geräte und Dienste

| Parameter | Anwendung | Beschreibung | Beispiel |
|---|---|---|---|
| `text` | Bei jedem Start | Startet im Textkonsolenmodus. | `text` |
| `automount` | Bei jedem Start | Aktiviert das automatische Einhängen von Speichergeräten. | `automount` |
| `noautomount` | Geräteereignisse nach dem Start | Bewirkt, dass `minios-automount` Geräteereignisse ignoriert, selbst wenn `automount` ebenfalls vorhanden ist. Dadurch wird nicht das gesamte Einhängen deaktiviert: Das initramfs sucht separat nach dem Text `automount` (ebenfalls enthalten in `noautomount`), wenn `/etc/fstab` generiert wird. | `noautomount` |
| `debug` | Bei jedem Start | Aktiviert zusätzliche Startdiagnosen. | `debug` |
| `nozram` | Bei jedem Start | Deaktiviert den zram-Auslagerungsspeicher. | `nozram` |
| `zramsize` | Bei jedem Start | Legt die Größe des zram-Auslagerungsspeichers in MiB fest. Wenn keine Angabe erfolgt, berechnet MiniOS den Wert anhand des gesamten RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | Bei jedem Start | Wählt `lzo`, `lzo-rle`, `lz4`, `lz4hc`, oder `zstd`; die Verfügbarkeit hängt vom laufenden Kernel ab. Wenn keine Angabe erfolgt, wird die Kernel-Standardeinstellung beibehalten. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | Bei jedem Start | Legt das standardmäßige systemd-Ziel fest. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | Bei jedem Start | Aktiviert die angegebenen systemd-Dienste beim Start. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | Bei jedem Start | Deaktiviert die angegebenen systemd-Dienste beim Start. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | Bei jedem Start | Deaktiviert die automatische Änderung der Bildschirmauflösung in virtuellen Maschinen. Der XFCE-Standardwert ist 1280x800. | `novirtres` |
| `virtres` | Bei jedem Start | Legt die Bildschirmauflösung von XFCE in virtuellen Maschinen fest. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Live-Konfiguration nach dem Zusammenstellen des Root-Dateisystems

Diese Optionen werden von `live-config`verwendet. Die Tabelle nutzt Kurzformen; die [Referenz zur Live-Konfiguration](/reference/configuration/live-config) enthält die entsprechenden `live-config.` Bezeichnungen, Konfigurationsvariablen und komponentenspezifischen Bedingungen. Wird eine Option erneut übergeben, wird eine Komponente, die in einer persistenten Sitzung bereits abgeschlossen wurde, nicht unbedingt erneut ausgeführt.

| Parameter | Anwendung | Beschreibung | Beispiel |
|---|---|---|---|
| `components` | Bei jedem Start | Führt nur die aufgeführten Live-Konfigurationskomponenten in der Reihenfolge der Komponenten aus. | `components=hostname,user-setup,sudo` |
| `nocomponents` | Bei jedem Start | Führt alle Live-Konfigurationskomponenten außer den aufgeführten aus. | `nocomponents=anacron,apport` |
| `hostname` | Bei jedem Start | Legt den Hostnamen des Systems fest. | `hostname=minios` |
| `username` | Ersteinrichtung | Legt den Benutzernamen für die automatische Anmeldung fest. | `username=live` |
| `user-default-groups` | Ersteinrichtung | Legt die Standardgruppen des erstellten Benutzers fest. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Ersteinrichtung | Legt den vollständigen Namen des erstellten Benutzers fest. | `user-fullname="MiniOS Live User"` |
| `root-password` | Ersteinrichtung | Legt das Root-Passwort im Klartext fest. | `root-password=toor` |
| `root-password-crypted` | Ersteinrichtung | Legt das Root-Passwort als crypt-Hash fest. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Ersteinrichtung | Legt das Benutzerpasswort im Klartext fest. | `user-password=live` |
| `user-password-crypted` | Ersteinrichtung | Legt das Benutzerpasswort als crypt-Hash fest. | `user-password-crypted=$y$j9T$...` |
| `locales` | Bei jedem Start | Legt ein oder mehrere System-Locale fest. | `locales=en_US.UTF-8` |
| `timezone` | Bei jedem Start | Legt die Zeitzone des Systems fest. | `timezone=Europe/Berlin` |
| `keyboard-model` | Bei jedem Start | Legt das Tastaturmodell fest. | `keyboard-model=pc105` |
| `keyboard-layouts` | Bei jedem Start | Legt durch Kommas getrennte Tastaturlayouts fest. | `keyboard-layouts=us,de` |
| `keyboard-variants` | Bei jedem Start | Legt durch Kommas getrennte Tastaturvarianten fest, die den Layouts entsprechen. | `keyboard-variants=,dvorak` |
| `keyboard-options` | Bei jedem Start | Legt Tastaturoptionen fest. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Ersteinrichtung | Verhindert, dass live-config sudo- und PolicyKit-Berechtigungen vergibt. | `noroot` |
| `noautologin` | Bei jedem Start | Verhindert, dass live-config die Konsolen- und grafische automatische Anmeldung einrichtet; vorhandene persistente Konfigurationen werden nicht entfernt. | `noautologin` |
| `nottyautologin` | Bei jedem Start | Verhindert ausschließlich die Einrichtung der automatischen Konsolenanmeldung; vorhandene persistente Konfigurationen werden nicht entfernt. | `nottyautologin` |
| `nox11autologin` | Bei jedem Start | Verhindert ausschließlich die Einrichtung der grafischen automatischen Anmeldung; vorhandene persistente Konfigurationen werden nicht entfernt. | `nox11autologin` |
| `xorg-driver` | Bei jedem Start | Wählt einen Xorg-Treiber statt der automatischen Erkennung aus. | `xorg-driver=nouveau` |
| `xorg-resolution` | Bei jedem Start | Legt die Xorg-Auflösung statt der automatischen Erkennung fest. | `xorg-resolution=1920x1080` |
| `module-mode` | Bei jedem Start | Wählt `simple` oder `merged` [Modulintegration](/reference/configuration/live-config#module-integration-and-package-state). Der `merged` Modus aktualisiert außerdem Benutzer und Caches. | `module-mode=merged` |
| `link-user-dirs` | Bei jedem Start | Verknüpft die verwalteten Benutzerverzeichnisse mit beschreibbaren MiniOS-Medien. Diese Option kann nicht zusammen mit `bind-user-dirs` verwendet werden und ist mit jedem `toram`-Modus sowie bei einer LUKS-verschlüsselten aktiven Persistenzsitzung nicht verfügbar. Ob die aktive Sitzung verschlüsselt ist, wird anhand der laufenden Sitzung und nicht anhand der Anforderung zur Erstellung von `perchencrypt` ermittelt. | `link-user-dirs` |
| `bind-user-dirs` | Bei jedem Start | Bindet die verwalteten Benutzerverzeichnisse aus beschreibbaren MiniOS-Medien ein. Dafür gelten dieselben Einschränkungen für `toram` und die Verschlüsselung der aktiven Sitzung wie für `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | Bei jedem Start | Legt den medienrelativen Speicherort fest, der von `link-user-dirs` oder `bind-user-dirs` verwendet wird. Standard: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | Bei jedem Start | Ruft Hooks aus dem Dateisystem, dem Live-Medium oder von durch wget unterstützten URLs ab und führt sie aus. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Sicherheitshinweise

Die Kernel-Befehlszeile liegt im Klartext vor und ist normalerweise in der Bootloader-Konfiguration, `/proc/cmdline`, und in Diagnoseausgaben sichtbar. Verwenden Sie keine wiederverwendbaren Geheimnisse in `root-password=` oder `user-password=`. Verwenden Sie stattdessen die entsprechenden `*-crypted`-Parameter. Auch offengelegte Passwort-Hashes sind als vertraulich zu behandeln.

Hooks werden als privilegierter Bootcode ausgeführt. Ein `http://`-Hook bietet weder Transportverschlüsselung noch Serverauthentifizierung. Daher kann jeder, der den Netzwerkpfad verändern kann, den Hook ersetzen. Verwenden Sie nur vertrauenswürdige Inhalte und Bereitstellungsmechanismen. Verwenden Sie für sicherheitskritische Startvorgänge keinen nicht authentifizierten HTTP-Hook.

Allgemeine Linux-Kernelparameter finden Sie unter `man 7 bootparam`.

Ausführliche Informationen zu live-config-Parametern finden Sie unter [live-config](/reference/configuration/live-config).

Informationen zum Laden von MiniOS über das Netzwerk (PXE und HTTP-ISO) finden Sie unter [Netzwerkstart](/reference/boot-process/Network-Boot).

## Parameter für persistenten Sitzungs-Cache und Logdateien

| Parameter | Anwendung | Beschreibung | Beispiel |
|---|---|---|---|
| `log-storage` oder `live-config.log-storage` | Jeder Systemstart mit validierter Persistenz | `persistent` (Standard) oder `volatile`. Im flüchtigen Modus nutzt journald bis zu 32 MiB und gewöhnliche `/var/log` verwendet ein 32 MiB großes tmpfs. Boot-Diagnosen werden separat gespeichert; bei dauerhafter Persistenz bleiben sie auf dem Datenträger erhalten. Ein volles RAM-Logdateisystem wird nicht auf das USB-Gerät ausgelagert. | `log-storage=volatile` |
| `apt-cache` oder `live-config.apt-cache` | Jeder Systemstart mit validierter Persistenz | `persistent` (Standard) oder `volatile` für `/var/cache/apt/archives`. Das tmpfs ist 256 MiB groß, wenn mindestens 1 GiB verfügbar ist, oder 512 MiB bei mindestens 2 GiB. Swap ohne zRAM deaktiviert es; große Downloads können es erschöpfen. Repository-Listen und dpkg-Status bleiben in der Sitzungsschicht erhalten. | `apt-cache=volatile` |
| `browser-cache` oder `live-config.browser-cache` | Jeder Systemstart mit validierter Persistenz | `persistent` (Standard) oder `volatile`. Mit mindestens 1 GiB freiem Speicher und ohne Swap außerhalb von zRAM nutzen Standard-Browsercache-Verzeichnisse des Live-Users ein gemeinsames 512 MiB tmpfs. Eine verwaltete Firefox-Policy deaktiviert das Zwischenspeichern auf der Festplatte, wenn keine andere Policy-Datei vorhanden ist. Profile und nicht zugehörige Caches verbleiben in der Sitzungsschicht. | `browser-cache=volatile` |

Die drei Storage-Policy-Parameter werden von `minios-boot` vor dem normalen Init-System ausgewertet, **nicht** vom frühen Persistenz-Selektor. Sie aktivieren `perch`. Sie erfordern eine erfolgreiche Aktivierung auf dauerhaftem Speicher oder einer beschreibbaren RAM-Sitzung mit geschützten `ram-origin` Informationen; sie machen RAM-Änderungen ohne Speichern nicht dauerhaft. Ein kompatibles initrd meldet `perch-storage-v1` unter `/run/initramfs/etc/minios-initramfs-storage`. Konfigurator und `config.conf` bieten die gleichen Auswahlmöglichkeiten; siehe [Leistung](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) für Grenzwerte, Prioritäten und Hinweise zur Browserinstallation.
