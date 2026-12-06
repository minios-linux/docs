---
updated: 2026-12-04
program_commits:
    minios-live-config: 05502c2dcd61bd0b302e9a3d98ad5386edb19a21
---

# live-config

**live-config** - Systemkonfigurations-Komponenten

**live-config** enthält die Komponenten, die ein Live-System während des Bootvorgangs (später Userspace) konfigurieren.

Die Richtlinie für den persistenten Sitzungs-Cache und das Log wird vorher von `minios-boot`festgelegt, nachdem das Live-Root und dessen Konfiguration vorbereitet wurden, aber bevor die regulären Dienste starten. Das `browser-cache`-Modul wendet benutzerspezifische Mounts nach der Benutzererstellung an. Diese Richtlinien setzen eine erfolgreiche Aktivierung der Persistenz auf einem dauerhaften Speicher oder als beschreibbare RAM-kopierte Sitzung mit geschützter Ursprungsinformation sowie eine initrd mit Unterstützung für `perch-storage-v1`voraus. RAM-kopierte Sitzungen bleiben nicht dauerhaft, bis sie gespeichert werden; siehe [Leistung](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch).

Netzwerk-Boot im Initramfs (`ip=`, PXE, `from=http://…`) ist eine eigene LiveKit-Schicht und wird **nicht** von live-config verwaltet. Siehe [Netzwerk-Boot](/reference/boot-process/Network-Boot).

**live-config** kann über Boot-Parameter oder die vom Initramfs vorbereiteten Laufzeit-Konfigurationsdateien angepasst werden. Die tatsächliche Kernel-Befehlszeile wird nach den dateibasierten `LIVE_CONFIG_CMDLINE`-Werten angehängt, sodass später übereinstimmende Boot-Parameter Vorrang haben. Komponenten, die ihren Status unter `/var/lib/live/config`speichern, laufen normalerweise nur einmal; synchronisierende und zustandslose Komponenten können bei jedem Aufruf ausgeführt werden.

Wenn *live-build*(7) zum Erstellen des Live-Systems verwendet wird, können die standardmäßig genutzten live-config-Parameter über die `--bootappend-live`-Option festgelegt werden, siehe *lb_config*(1) Handbuchseite.

## Boot-Parameter (Komponenten)

**live-config** wird nur aktiviert, wenn `boot=live` als Boot-Parameter verwendet wird. Standardmäßig werden alle Komponenten ausgeführt. Der `live-config.components` Parameter kann einschränken, welche Komponenten ausgeführt werden, und `live-config.nocomponents` kann Komponenten ausschließen. Wenn beide Parameter verwendet werden oder einer von beiden mehrfach angegeben ist, hat das letzte Vorkommen Vorrang.

- **live-config.components | components**: Alle Komponenten werden ausgeführt. Dies ist die Standardeinstellung für Live-Images.
- **live-config.components=COMPONENT1,COMPONENT2,...COMPONENTn | components=COMPONENT1,COMPONENT2,...COMPONENTn**: Es werden nur die angegebenen Komponenten ausgeführt. Die Ausführung erfolgt in der Reihenfolge, die durch die Dateinamen unter `/usr/lib/live/config`, unabhängig von der Reihenfolge in dieser Liste, festgelegt ist.
- **live-config.nocomponents | nocomponents**: Es wird keine Komponente ausgeführt.
- **live-config.nocomponents=COMPONENT1,COMPONENT2,...COMPONENTn | nocomponents=COMPONENT1,COMPONENT2,...COMPONENTn**: Alle Komponenten werden ausgeführt, außer den angegebenen.

## Boot-Parameter (Optionen)

Für eine medienrelative Konfiguration `medium` bezeichnet den beim Start ausgewählten aktiven Baum. Beispiel: Bei `from=/systems/test` legen Sie Hooks unter `/systems/test/config-hooks/` und Preseeds unter `/systems/test/config-preseed/`. Kopien auf dem Medium von `authorized_keys.<username>` gehören ebenfalls zu diesem ausgewählten Baum.

- **live-config.debconf-preseed=filesystem|medium|URL1|URL2|...|URLn | debconf-preseed=medium|filesystem|URL1|URL2|...|URLn**: Ruft eine oder mehrere Debconf-Preseed-Dateien ab und wendet sie an. URLs werden von `wget` verarbeitet und können HTTP, FTP oder `file://` verwenden. Das Schlüsselwort `filesystem` erweitert Dateien in `/usr/lib/live/config-preseed/`; `medium` erweitert Dateien in `config-preseed/` im ausgewählten Live-Baum. Explizite lokale Dateien können Pfade wie `file:///run/initramfs/memory/data/minios/config-preseed/FILE` oder `file:///PATH` im Live-Root verwenden. Durch Pipe-Zeichen getrennte Einträge werden in der angegebenen Reihenfolge verarbeitet; durch ein Schlüsselwort erweiterte Dateien verwenden die Shell-Glob-Reihenfolge.
- **live-config.hostname=HOSTNAME | hostname=HOSTNAME**: Legt den Hostnamen des Systems fest. Der Standardwert ist `minios`.
- **live-config.network-method=dhcp|static|off | network-method=dhcp|static|off**: Legt die Netzwerkrichtlinie für kabelgebundene Verbindungen fest. Wenn nicht gesetzt, und bei `dhcp` bleibt der Image-Standard unverändert. `static` schreibt die Konfiguration für das ausgewählte Backend; `off` deaktiviert die automatische IPv4-Konfiguration für die ausgewählte Schnittstelle.
- **live-config.network-interface=INTERFACE | network-interface=INTERFACE**: Wählt die kabelgebundene Schnittstelle aus. Wenn bei `static` oder `off` nicht angegeben, wird die einzige kabelgebundene Schnittstelle ausgewählt, die keine Loopback-Schnittstelle ist. Gibt es keine oder mehrere passende Schnittstellen, muss ein Wert explizit angegeben werden.
- **live-config.network-address=IPV4 | network-address=IPV4**: Legt die statische IPv4-Adresse fest.
- **live-config.network-prefix=PREFIX | network-prefix=PREFIX**: Legt die IPv4-Präfixlänge zwischen 0 und 32 fest. Der statische Standardwert ist `24`.
- **live-config.network-gateway=IPV4 | network-gateway=IPV4**: Legt das optionale IPv4-Gateway fest.
- **live-config.network-dns=ADDRESS1,ADDRESS2 | network-dns=ADDRESS1,ADDRESS2**: Legt optionale, durch Kommas getrennte DNS-Serveradressen fest.
- **live-config.network-backend=auto|nm|ifupdown | network-backend=auto|nm|ifupdown**: Wählt das Netzwerk-Backend aus. `auto` bevorzugt NetworkManager und verwendet ersatzweise ifupdown. Erzwungenes `ifupdown` kennzeichnet die Schnittstelle als nicht von NetworkManager verwaltet, wenn beide Netzwerk-Stacks installiert sind.
- **live-config.username=USERNAME | username=USERNAME**: Legt den Benutzernamen für die automatische Anmeldung fest. Der Standardwert ist `live`.
- **live-config.user-default-groups=GROUP1,GROUP2,...GROUPn | user-default-groups=GROUP1,GROUP2,...GROUPn**: Legt die zusätzlichen Gruppen für den Benutzer fest, der für die automatische Anmeldung erstellt wird. Gruppennamen können durch Kommas oder Leerzeichen getrennt werden. Der MiniOS Standardwert ist `dialout cdrom floppy audio video plugdev users fuse plugdev netdev powerdev scanner bluetooth weston-launch kvm libvirt libvirt-qemu vboxusers lpadmin dip sambashare docker wireshark`.
- **live-config.user-fullname="USER FULLNAME" | user-fullname="USER FULLNAME"**: Legt den vollständigen Namen des Benutzers fest, der für die automatische Anmeldung erstellt wird. Der MiniOS Standardwert ist `MiniOS Live User`.
- **live-config.root-password=PASSWORD | root-password=PASSWORD**: Legt das Root-Passwort im Klartext fest.
- **live-config.root-password-crypted=PASSWORD | root-password-crypted=PASSWORD**: Legt das Root-Passwort in verschlüsselter Form fest.
- **live-config.user-password=PASSWORD | user-password=PASSWORD**: Legt das Benutzerpasswort im Klartext fest.
- **live-config.user-password-crypted=PASSWORD | user-password-crypted=PASSWORD**: Legt das Benutzerpasswort in verschlüsselter Form fest.
- **live-config.locales=LOCALE1,LOCALE2,...LOCALEn | locales=LOCALE1,LOCALE2,...LOCALEn**: Legt das Gebietsschema des Systems fest, z. B. `de_CH.UTF-8`. Der Standardwert ist `en_US.UTF-8`. Falls das ausgewählte Gebietsschema auf dem System noch nicht verfügbar ist, wird es automatisch zur Laufzeit erstellt.
- **live-config.timezone=TIMEZONE | timezone=TIMEZONE**: Legt die Zeitzone des Systems fest, z. B. `Europe/Zurich`. Der Standardwert ist `UTC`.
- **live-config.keyboard-model=KEYBOARD_MODEL | keyboard-model=KEYBOARD_MODEL**: Ändert das Tastaturmodell. Es ist kein Standardwert festgelegt.
- **live-config.keyboard-layouts=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn | keyboard-layouts=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn**: Ändert die Tastaturbelegungen. Wenn mehrere angegeben werden, können sie mit den Werkzeugen der Desktop-Umgebung unter X11 gewechselt werden. Es ist kein Standardwert festgelegt.
- **live-config.keyboard-variants=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn | keyboard-variants=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn**: Ändert die Tastaturvarianten. Wenn mehrere angegeben werden, muss dieselbe Anzahl an Werten wie bei den Tastaturbelegungen angegeben werden, da sie in der angegebenen Reihenfolge eins zu eins zugeordnet werden. Leere Werte sind zulässig. Mit den Werkzeugen der Desktop-Umgebung können die jeweiligen Paare aus Belegung und Variante unter X11 gewechselt werden. Es ist kein Standardwert festgelegt.
- **live-config.keyboard-options=KEYBOARD_OPTIONS | keyboard-options=KEYBOARD_OPTIONS**: Ändert die Tastaturoptionen. Es ist kein Standardwert festgelegt.
- **live-config.sysv-rc=SERVICE1,SERVICE2,...SERVICEn | sysv-rc=SERVICE1,SERVICE2,...SERVICEn**: Deaktiviert sysv-Dienste mithilfe von update-rc.d.
- **live-config.utc=yes|no | utc=yes|no**: Legt fest, ob das System davon ausgeht, dass die Hardwareuhr auf UTC eingestellt ist. Der Standardwert ist `yes`.
- **live-config.xorg-xsession-manager=X_SESSION_MANAGER | x-session-manager=X_SESSION_MANAGER**: Legt den x-session-manager mithilfe von update-alternatives fest.
- **live-config.xorg-driver=XORG_DRIVER | xorg-driver=XORG_DRIVER**: Ermöglicht es, den Xorg-Treiber festzulegen, statt ihn automatisch zu erkennen. Wenn im Live-System eine PCI-ID angegeben ist in `/usr/share/live/config/xserver-xorg/*DRIVER*.ids` im Live-System, wird für diese Geräte der *DRIVER* erzwungen. Wenn sowohl ein Bootparameter als auch eine Überschreibung angegeben sind, hat der Bootparameter Vorrang.
- **live-config.xorg-resolution=XORG_RESOLUTION | xorg-resolution=XORG_RESOLUTION**: Ermöglicht es, die Xorg-Auflösung festzulegen, statt sie automatisch zu erkennen, z. B. 1024x768.
- **live-config.wlan-driver=WLAN_DRIVER | wlan-driver=WLAN_DRIVER**: Ermöglicht es, den WLAN-Treiber festzulegen, statt ihn automatisch zu erkennen. Wenn im Live-System eine PCI-ID angegeben ist in `/usr/share/live/config/broadcom-sta/*DRIVER*.ids` im Live-System, wird für diese Geräte der *DRIVER* erzwungen. Wenn sowohl ein Bootparameter als auch eine Überschreibung angegeben sind, hat der Bootparameter Vorrang.
- **live-config.module-mode=simple|merged | module-mode=simple|merged**: Legt die [Modulintegration](#module-integration-and-package-state) fest, nachdem das Live-Root-Dateisystem zusammengestellt wurde. Der `merged` Modus aktualisiert außerdem Benutzer und Caches.
- **live-config.link-user-dirs | link-user-dirs**: Verknüpft die verwalteten Benutzerverzeichnisse mit dem konfigurierten Pfad auf dem MiniOS-Datenträger. Dieser Modus kann nicht mit dem Bind-Modus kombiniert werden und ist nicht verfügbar, wenn ein `toram`-Modus aktiv ist oder die aktive Persistenzsitzung mit LUKS verschlüsselt ist.
- **live-config.bind-user-dirs | bind-user-dirs**: Bind-mountet die verwalteten Benutzerverzeichnisse aus dem konfigurierten Pfad auf dem MiniOS-Datenträger. Dieser Modus kann nicht mit dem Link-Modus kombiniert werden und unterliegt denselben `toram`- und Verschlüsselungseinschränkungen für aktive Sitzungen.
- **live-config.user-dirs-path=PATH | user-dirs-path=PATH**: Legt den medienrelativen Pfad fest, der von `link-user-dirs` oder `bind-user-dirs` verwendet wird. Der Standardwert ist `/minios/userdata`.
- **live-config.hooks=filesystem|medium|URL1|URL2|...|URLn | hooks=medium|filesystem|URL1|URL2|...|URLn**: Ruft beliebige Dateien ab und führt sie aus einer temporären Datei im laufenden Live-System aus. URLs werden von `wget` verarbeitet und können HTTP, FTP oder `file://` verwenden; erforderliche Interpreter und andere Abhängigkeiten müssen bereits installiert sein. Das Schlüsselwort `filesystem` erweitert Dateien in `/usr/lib/live/config-hooks/`; `medium` erweitert Dateien in `config-hooks/` innerhalb des ausgewählten Live-Dateisystems (ältere Starts ohne maßgebliches Dateisystem unterstützen außerdem weiterhin veraltete Medien- und ISO-Pfade). Explizite lokale Dateien können `file:///run/initramfs/memory/data/minios/config-hooks/FILE` oder `file:///PATH` im Live-Root verwenden. Durch senkrechte Striche getrennte Einträge werden in der angegebenen Reihenfolge ausgeführt; Dateien, die über ein Schlüsselwort erweitert werden, folgen der Shell-Glob-Reihenfolge. Beispiele sind installiert unter `/usr/share/doc/live-config/examples/hooks/`.

> **Sicherheitshinweis:** `live-config` wird als Root ausgeführt. Hooks werden ausführbar gemacht und mit Root-Rechten ausgeführt; außerdem ändern Preseeds die debconf-Systemdatenbank mit Root-Rechten. Bei HTTP und FTP ohne Verschlüsselung werden heruntergeladene Inhalte weder authentifiziert noch vor Manipulation geschützt. Verwenden Sie vorzugsweise geprüfte lokale Dateien oder einen vertrauenswürdigen, authentifizierten Übertragungsweg mit unabhängiger Integritätsprüfung. Nutzen Sie keine Remote-Hooks oder Preseeds über nicht vertrauenswürdige Netzwerke.

### MiniOS frühe Speicheroptionen

Diese Optionen werden von `minios-boot` vor dem Start der regulären Dienste eingelesen. Sie erfordern eine erfolgreiche Persistenzaktivierung auf dauerhaftem Speicher oder eine beschreibbare RAM-Sitzung mit geschützten `ram-origin` Informationen. Sie aktivieren die Persistenz nicht selbst und können RAM-Änderungen ohne Speichern nicht dauerhaft machen.

- **live-config.log-storage=persistent|volatile | log-storage=persistent|volatile**: `volatile` legt das systemd-Journal und reguläre `/var/log` Dateien in einem begrenzten RAM ab; Boot-Diagnosen verbleiben auf dauerhaftem Speicher. Standard: `persistent`.
- **live-config.apt-cache=persistent|volatile | apt-cache=persistent|volatile**: `volatile` speichert heruntergeladene APT-Archive in einem begrenzten tmpfs, sofern RAM und Swap dies zulassen. Paketdatenbanken und Repository-Listen bleiben persistent. Standard: `persistent`.
- **live-config.browser-cache=persistent|volatile | browser-cache=persistent|volatile**: `volatile` fordert native Browser-Caches in RAM an. Die `browser-cache` Komponente bindet die vom Live-Benutzer ausgewählten Cache-Verzeichnisse ein, sobald das Konto existiert. Standard: `persistent`.

<a id="module-integration-and-package-state"></a>

## Modulintegration und Paketstatus

Sowohl `simple` als auch `merged` unterstützen APT. Beide Modi lassen sich mit beiden [Paketstatusformaten zur Build-Zeit](/development/Building-MiniOS#configuration) verwenden. Das Format bestimmt, wie `live-config` den dpkg-Status verarbeitet, bevor die Konfigurationskomponenten ausgeführt werden:

- Bei Datensätzen pro Modul in `var/lib/dpkg/status.d/`, fügen beide Modi die Datensätze der geladenen Module zum normalen beschreibbaren `/var/lib/dpkg/status` hinzu und berücksichtigen dabei alle Paketänderungen in der beschreibbaren Sitzung.
- Bei älteren `var/lib/dpkg/status`-Momentaufnahmen verwendet `simple` die im geschichteten Dateisystem bereits sichtbare Statusdatei. Der `merged`-Modus führt Statusdatensätze aus den geladenen Modulen zusammen und gleicht sie mit der beschreibbaren Sitzung ab.

Alle geladenen Module mit Paketen müssen dasselbe Format verwenden.

## Boot-Parameter (Kurzbefehle)

Für einige häufige Anwendungsfälle, bei denen mehrere Einzelparameter kombiniert werden müssten, bietet **live-config** Kurzbefehle. Damit bleibt die volle Kontrolle über alle Optionen erhalten und die Bedienung wird dennoch vereinfacht.

- **live-config.noroot | noroot**: Deaktiviert die Root-Passwort-Einrichtung sowie die MiniOS Sudo- und PolicyKit-Privilegien.
- **live-config.sudo-mode=passwordless|password|disabled | sudo-mode=passwordless|password|disabled**: Steuert die Sudo-Konfiguration für den Live-Benutzer. Die Voreinstellung und das bisherige MiniOS Verhalten, wenn nicht gesetzt, ist `passwordless`. Der `password` Modus behält Sudo-Zugriff, verlangt aber das Passwort des Live-Benutzers. Der `disabled` Modus entfernt die MiniOS Sudo-Berechtigung und nimmt den Live-Benutzer bei der Erstellung nicht in die Sudo-Gruppe auf. Der ältere `noroot` Kurzbefehl überschreibt dies und deaktiviert die Root-Privilegien umfassender.
- **live-config.polkit-mode=passwordless|password|disabled | polkit-mode=passwordless|password|disabled**: Steuert die MiniOS PolicyKit-Komfortregeln. Die Voreinstellung und das bisherige MiniOS Verhalten, wenn nicht gesetzt, ist `passwordless`. Die `password` und `disabled` Modi entfernen diese Regel, sodass die normale PolicyKit-Authentifizierung der Distribution greift. `disabled` ist keine strikte Ablehnung aller Rechte; verwenden Sie `noroot` wenn der Live-Benutzer keine administrativen Rechte erhalten darf.
- **live-config.ssh-permit-root-login=true|false | ssh-permit-root-login=true|false**: Schreibt eine OpenSSH-`PermitRootLogin`-Richtlinie, falls explizit gesetzt und openssh-server installiert ist.
- **live-config.ssh-password-authentication=true|false | ssh-password-authentication=true|false**: Schreibt eine OpenSSH-`PasswordAuthentication`-Richtlinie, falls explizit gesetzt und openssh-server installiert ist.
- **live-config.xrdp-mode=relaxed|hardened|disabled | xrdp-mode=relaxed|hardened|disabled**: Steuert das XRDP-Verhalten, wenn xrdp installiert ist. `relaxed` bewahrt die bisherigen MiniOS-Standards. `hardened` bindet XRDP an localhost, stellt hohe Sicherheitsoptionen wieder her und deaktiviert den XRDP-Root-Login. `disabled` deaktiviert und stoppt XRDP über `minios-svc` sofern verfügbar.
- **live-config.x11-mode=relaxed|hardened | x11-mode=relaxed|hardened**: Steuert die MiniOS X11-Komforteinstellungen. `relaxed` bewahrt die bisherige Kompatibilität. `hardened` entfernt die großzügige `-ac` X-Server-Option und verschärft `Xwrapper.config` falls vorhanden.
- **live-config.issue-password-hints=true|false | issue-password-hints=true|false**: Steuert, ob `/etc/issue` die Standard-MiniOS Root/Live-Passworthinweise anzeigt.
- **live-config.lockscreen-mode=relaxed|hardened | lockscreen-mode=relaxed|hardened**: Steuert, ob live-config die Bildschirmsperre lockert. `relaxed` bewahrt die bisherige Live-Session-Bequemlichkeit. `hardened` verhindert das Deaktivieren der GNOME-Sperre und aktiviert xscreensaver-Sperre, falls vorhanden.
- **live-config.noautologin | noautologin**: Verhindert, dass live-config Konsolen- und grafischen Autologin einrichtet. Bereits in einer persistenten Sitzung konfigurierter Autologin wird nicht entfernt.
- **live-config.nottyautologin | nottyautologin**: Verhindert, dass live-config Konsolen-Autologin einrichtet, ohne die grafische Einrichtung zu beeinflussen. Bestehende persistente Konfiguration wird nicht entfernt.
- **live-config.nox11autologin | nox11autologin**: Verhindert, dass live-config Display-Manager-Autologin einrichtet, ohne die TTY-Einrichtung zu beeinflussen. Bestehende persistente Konfiguration wird nicht entfernt.

## Boot-Parameter (Sonderoptionen)

Für spezielle Anwendungsfälle gibt es einige besondere Boot-Parameter.

- **live-config.debug | debug**: Aktiviert die Debug-Ausgabe in live-config.

## Konfigurationsdateien

**live-config** lässt sich über Konfigurationsdateien konfigurieren (aber nicht aktivieren). Jeder unterstützte Boot-Parameter kann in `LIVE_CONFIG_CMDLINE` abgelegt werden; die meisten Optionen lassen sich alternativ auch über einzelne Variablen festlegen. Der Parameter `boot=live` ist weiterhin erforderlich, um **Live-Konfiguration**.

**Hinweis:** Wenn Konfigurationsdateien verwendet werden, sollten entweder (vorzugsweise) alle Boot-Parameter in der Variable **LIVE_CONFIG_CMDLINE** abgelegt oder einzelne Variablen festgelegt werden. Bei Verwendung einzelner Variablen muss der Benutzer sicherstellen, dass alle erforderlichen Variablen gesetzt sind, damit eine gültige Konfiguration erstellt wird.

`live-config` selbst bindet zunächst `/etc/live/config.conf` und anschließend `/etc/live/config.conf.d/*.conf` in der Shell-Glob-Reihenfolge ein. Spätere Fragmente können daher Werte aus der Hauptdatei oder früheren Fragmenten überschreiben. Eine zweite Konfigurationsebene vom Medium wird nicht separat eingebunden.

Auf MiniOS-Medien befinden sich die Quelldateien unter `minios/config.conf` und `minios/config.conf.d/*.conf`. Bevor `live-config` startet, synchronisiert das MiniOS-Initramfs diese anhand ihrer Änderungszeit mit den Laufzeitdateien von `/etc/live/`. Eine neuere Quelldatei ersetzt die entsprechende Laufzeitdatei; eine neuere Laufzeitdatei wird nur dann zurückkopiert, wenn das ausgewählte Datenverzeichnis MiniOS beschreibbar ist. Bei identischen Zeitstempeln wird nichts kopiert, fehlende Dateien werden ergänzt und Dateien werden nicht gelöscht. Diese Synchronisierung erfolgt beim Systemstart und ist keine kontinuierliche Überwachung. Ausführliche Informationen zu Synchronisierung und Vorrangregeln für die Befehlszeile finden Sie unter [Konfigurationsdatei](/reference/configuration/config.conf).

Als Ausweichlösung für Initramfs-Implementierungen, die die Laufzeitdatei nicht vorbereitet haben, kopieren die systemd- und SysV-Startskripte `minios/config.conf` vom erkannten Medium nur dann, wenn `/etc/live/config.conf` nicht vorhanden ist. Diese Ausweichlösung kopiert keine `config.conf.d`-Fragmente. Das aktuelle Standard-MiniOS-LiveKit-Initramfs führt die Synchronisierung bereits vorher durch.

Fragmentdateien müssen `*.conf` entsprechen. Namen wie `vendor.conf` oder `project.conf` werden empfohlen. Wählen Sie die lexikalische Reihenfolge der Namen bewusst, da spätere Fragmente frühere überschreiben.

Der Inhalt der Konfigurationsdateien besteht aus einer oder mehreren der folgenden Variablen.

- **LIVE_CONFIG_CMDLINE=PARAMETER1 PARAMETER2...PARAMETERn**: Diese Variable entspricht der Befehlszeile des Bootloaders.
- **LIVE_CONFIG_COMPONENTS=COMPONENT1,COMPONENT2,...COMPONENTn**: Diese Variable entspricht dem Parameter `**live-config.components**=*COMPONENT1*,*COMPONENT2*,...*COMPONENTn*`.
- **LIVE_CONFIG_NOCOMPONENTS=COMPONENT1,COMPONENT2,...COMPONENTn**: Diese Variable entspricht dem Parameter `**live-config.nocomponents**=*COMPONENT1*,*COMPONENT2*,...*COMPONENTn*`.
- **LIVE_DEBCONF_PRESEED=filesystem|medium|URL1|URL2|...|URLn**: Diese Variable entspricht dem Parameter `**live-config.debconf-preseed**=filesystem|medium|*URL1*\|*URL2*\|...|*URLn*`.
- **LIVE_HOSTNAME=HOSTNAME**: Diese Variable entspricht dem `**live-config.hostname**=*HOSTNAME*`-Parameter. Standard ist `minios`.
- **LIVE_NETWORK_METHOD=dhcp|static|off**: Legt die Richtlinie für das kabelgebundene Netzwerk fest. `dhcp` und ein nicht gesetzter Wert bewirken nichts und entfernen kein zuvor erstelltes statisches Profil MiniOS.
- **LIVE_NETWORK_INTERFACE=INTERFACE**: Legt die kabelgebundene Schnittstelle für die Richtlinie `static` oder `off` fest.
- **LIVE_NETWORK_ADDRESS=IPV4**: Legt die statische IPv4-Adresse fest.
- **LIVE_NETWORK_PREFIX=PREFIX**: Legt die statische Präfixlänge fest; Standardwert ist `24`.
- **LIVE_NETWORK_GATEWAY=IPV4**: Legt das optionale statische Gateway fest.
- **LIVE_NETWORK_DNS=ADDRESS1,ADDRESS2**: Legt optionale, durch Kommas getrennte DNS-Server fest.
- **LIVE_NETWORK_BACKEND=auto|nm|ifupdown**: Legt das implementierte Backend fest.

Die Netzwerkkomponente speichert `/var/lib/live/config/network` nach erfolgreichem Anwenden der Richtlinie. Entfernen Sie diesen Vermerk, um eine geänderte Richtlinie auf einem persistenten System anzuwenden. Um ein früheres statisches Profil zu entfernen, verwenden Sie `network-method=off` oder entfernen Sie das von MiniOS verwaltete Profil und den Vermerk manuell.

- **LIVE_USERNAME=USERNAME**: Diese Variable entspricht dem `**live-config.username**=*USERNAME*`-Parameter. Standard ist `live`.
- **LIVE_USER_DEFAULT_GROUPS=GROUP1,GROUP2,...GROUPn**: Diese Variable entspricht dem `**live-config.user-default-groups**="*GROUP1*,*GROUP2*...*GROUPn*"`-Parameter.
- **LIVE_USER_FULLNAME="USER FULLNAME"**: Diese Variable entspricht dem `**live-config.user-fullname**="*USER FULLNAME*"`-Parameter.
- **LIVE_ROOT_PASSWORD=PASSWORD**: Diese Variable entspricht dem `**live-config.root-password**=*PASSWORD*`-Parameter. Sie gibt das Root-Passwort im Klartext an.
- **LIVE_ROOT_PASSWORD_CRYPTED=PASSWORD**: Diese Variable entspricht dem `**live-config.root-password-crypted**=*PASSWORD*`-Parameter. Sie gibt das verschlüsselte Root-Passwort an.
- **LIVE_USER_PASSWORD=PASSWORD**: Diese Variable entspricht dem `**live-config.user-password**=*PASSWORD*`-Parameter. Sie gibt das Benutzerpasswort im Klartext an.
- **LIVE_USER_PASSWORD_CRYPTED=PASSWORD**: Diese Variable entspricht dem `**live-config.user-password-crypted**=*PASSWORD*`-Parameter. Sie gibt das Benutzerpasswort in verschlüsselter Form an.
- **LIVE_CONFIG_NOROOT=true|false**: Diese Variable entspricht dem `**live-config.noroot**`-Parameter und deaktiviert die Einrichtung von Root-, sudo- und PolicyKit-Berechtigungen, wenn der Wert auf `true` gesetzt ist.
- **LIVE_SUDO_MODE=passwordless|password|disabled**: Diese Variable entspricht dem `**live-config.sudo-mode**=...`-Parameter. Wenn kein Wert gesetzt ist, behält MiniOS das bisherige Verhalten von sudo ohne Passwort bei.
- **LIVE_POLKIT_MODE=passwordless|password|disabled**: Diese Variable entspricht dem `**live-config.polkit-mode**=...`-Parameter. `password` und `disabled` entfernen die passwortlose MiniOS-Regel und stellen die normale PolicyKit-Authentifizierung der Distribution wieder her.
- **LIVE_SSH_PERMIT_ROOT_LOGIN=true|false**: Diese Variable entspricht dem `**live-config.ssh-permit-root-login**=...`-Parameter.
- **LIVE_SSH_PASSWORD_AUTHENTICATION=true|false**: Diese Variable entspricht dem `**live-config.ssh-password-authentication**=...`-Parameter.
- **LIVE_XRDP_MODE=relaxed|hardened|disabled**: Diese Variable entspricht dem `**live-config.xrdp-mode**=...`-Parameter.
- **LIVE_X11_MODE=relaxed|hardened**: Diese Variable entspricht dem `**live-config.x11-mode**=...`-Parameter.
- **LIVE_ISSUE_PASSWORD_HINTS=true|false**: Diese Variable entspricht dem `**live-config.issue-password-hints**=...`-Parameter.
- **LIVE_LOCKSCREEN_MODE=relaxed|hardened**: Diese Variable entspricht dem `**live-config.lockscreen-mode**=...`-Parameter.
- **LIVE_LOCALES=LOCALE1,LOCALE2,...LOCALEn**: Diese Variable entspricht dem `**live-config.locales**=*LOCALE1*,*LOCALE2*...*LOCALEn*`-Parameter.
- **LIVE_TIMEZONE=TIMEZONE**: Diese Variable entspricht dem `**live-config.timezone**=*TIMEZONE*`-Parameter.
- **LIVE_KEYBOARD_MODEL=KEYBOARD_MODEL**: Diese Variable entspricht dem `**live-config.keyboard-model**=*KEYBOARD_MODEL*`-Parameter.
- **LIVE_KEYBOARD_LAYOUTS=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn**: Diese Variable entspricht dem `**live-config.keyboard-layouts**=*KEYBOARD_LAYOUT1*,*KEYBOARD_LAYOUT2*...*KEYBOARD_LAYOUTn*`-Parameter.
- **LIVE_KEYBOARD_VARIANTS=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn**: Diese Variable entspricht dem `**live-config.keyboard-variants**=*KEYBOARD_VARIANT1*,*KEYBOARD_VARIANT2*...*KEYBOARD_VARIANTn*`-Parameter.
- **LIVE_KEYBOARD_OPTIONS=KEYBOARD_OPTIONS**: Diese Variable entspricht dem `**live-config.keyboard-options**=*KEYBOARD_OPTIONS*`-Parameter.
- **LIVE_SYSV_RC=SERVICE1,SERVICE2,...SERVICEn**: Diese Variable entspricht dem `**live-config.sysv-rc**=*SERVICE1*,*SERVICE2*...*SERVICEn*`-Parameter.
- **LIVE_UTC=yes|no**: Diese Variable entspricht dem `**live-config.utc**=**yes**|no`-Parameter.
- **LIVE_X_SESSION_MANAGER=X_SESSION_MANAGER**: Diese Variable entspricht dem `**live-config.xorg-xsession-manager**=*X_SESSION_MANAGER*`-Parameter.
- **LIVE_XORG_DRIVER=XORG_DRIVER**: Diese Variable entspricht dem `**live-config.xorg-driver**=*XORG_DRIVER*`-Parameter.
- **LIVE_XORG_RESOLUTION=XORG_RESOLUTION**: Diese Variable entspricht dem `**live-config.xorg-resolution**=*XORG_RESOLUTION*`-Parameter.
- **LIVE_WLAN_DRIVER=WLAN_DRIVER**: Diese Variable entspricht dem `**live-config.wlan-driver**=*WLAN_DRIVER*`-Parameter.
- **LIVE_HOOKS=filesystem|medium|URL1|URL2|...|URLn**: Diese Variable entspricht dem `**live-config.hooks**=filesystem|medium|*URL1*\|*URL2*\|...|*URLn*`-Parameter.
- **LIVE_LINK_USER_DIRS=true|false**: Aktiviert oder deaktiviert Verknüpfungen von den standardmäßigen Datenverzeichnissen des Benutzers zum beschreibbaren MiniOS-Laufwerk. Der entsprechende Boot-Parameter ist das alleinstehende `live-config.link-user-dirs`-Flag. Der Verknüpfungsmodus kann nicht mit dem Bind-Mount-Modus oder einem beliebigen `toram`-Modus kombiniert werden.
- **LIVE_BIND_USER_DIRS=true|false**: Aktiviert oder deaktiviert Bind-Mounts der standardmäßigen Datenverzeichnisse des Benutzers vom beschreibbaren MiniOS-Laufwerk. Der entsprechende Boot-Parameter ist das alleinstehende `live-config.bind-user-dirs`-Flag. Der Bind-Mount-Modus kann nicht mit dem Verknüpfungsmodus oder einem beliebigen `toram`-Modus kombiniert werden.
- **LIVE_USER_DIRS_PATH=PATH**: Diese Variable entspricht dem `**live-config.user-dirs-path**=*PATH*`-Parameter. Er gibt einen sicheren Pfad auf dem MiniOS-Laufwerk mit FAT32-, exFAT- oder NTFS-Dateisystem an. Der Standardwert ist `/minios/userdata`; Pfadsegmente für das aktuelle und übergeordnete Verzeichnis sind nicht zulässig.

Bei der Einrichtung von Benutzermedien werden zwei nicht leere Verzeichnisse niemals automatisch zusammengeführt. Ein lokales, nicht leeres Verzeichnis wird nur migriert, wenn das Zielverzeichnis auf dem Medium leer ist. Wird die Funktion deaktiviert, werden verwaltete Mediendaten zurückkopiert, bevor die Verknüpfungen entfernt werden. Die Aktivierung von Benutzermedien und das Zurückkopieren sind blockiert, solange die aktive Persistenzsitzung mit LUKS verschlüsselt ist. So wird verhindert, dass Sitzungsdaten auf unverschlüsselte MiniOS-Medien verschoben werden. Diese Entscheidung basiert auf dem tatsächlichen Verschlüsselungsstatus der aktiven Sitzung: `perchencrypt=luks` fordert nur beim Erstellen einer neuen Sitzung eine Verschlüsselung an und gibt keinen Aufschluss über eine bestehende Sitzung. Schlägt die Validierung oder das Kopieren fehl, bleiben die vorhandenen Benutzerverzeichnisse unverändert und der Grund wird in `/var/lib/live/config/user-media.status`.
- **LIVE_MODULE_MODE=simple|merged**: Legt denselben Integrationsmodus für [Module](#module-integration-and-package-state) fest wie der `live-config.module-mode` oder der `module-mode` Boot-Parameter.
- **LIVE_CONFIG_DEBUG=true|false**: Diese Variable entspricht dem `**live-config.debug**`-Parameter.

## MiniOS- und Log-Variablen

- **LIVE_LOG_STORAGE=persistent|volatile**, **LIVE_APT_CACHE=persistent|volatile**, und **LIVE_BROWSER_CACHE=persistent|volatile**: Unabhängige MiniOS-Bootzeit-Richtlinien. Sie funktionieren außerdem in `config.conf.d` und `LIVE_CONFIG_CMDLINE`. Sie aktivieren die Persistenz nicht eigenständig. Siehe [Konfigurationsdatei](/reference/configuration/config.conf#cache-and-log-policy-for-a-persistent-session).

Die `browser-cache`-Komponente liest die validierte `minios-boot`-Richtlinie, nachdem der Live-Benutzer existiert, und bindet Standardverzeichnisse für native Browser-Caches in ein gemeinsames, begrenztes RAM-Dateisystem ein, abhängig von Speicher- und Swap-Prüfungen. Eine separat erstellte Firefox-Richtlinie deaktiviert dessen Festplatten-Cache, ohne die Browser-Profile zu verschieben. Wird diese Komponente durch `components=` oder `nocomponents=` ausgeschlossen, richtet die frühe Browser-Cache-Anfrage allein die benutzerspezifischen Mounts nicht ein.

Helfer im Merged-Modus behalten normale Fehler bei, erstellen aber detaillierte Befehlsprotokolle und Debug-Kopien nur, wenn `LIVE_CONFIG_DEBUG=true`.

# ANPASSUNG

**live-config** kann einfach für nachgelagerte Projekte oder lokale Nutzung angepasst werden.

## Hinzufügen neuer Konfigurationskomponenten

Nachgelagerte Projekte können ihre Komponenten in /usr/lib/live/config ablegen und müssen sonst nichts weiter tun; die Komponenten werden beim Booten automatisch ausgeführt.

Die Komponenten werden am besten in ein eigenes Debian-Paket gepackt. Ein Beispielpaket mit einer Beispielkomponente befindet sich unter /usr/share/doc/live-config/examples.

## Entfernen vorhandener Konfigurationskomponenten

Es ist derzeit nicht wirklich möglich, Komponenten selbst sinnvoll zu entfernen, ohne entweder ein lokal angepasstes **live-config**-Paket zu liefern oder dpkg-divert zu verwenden. Das gleiche Ziel kann jedoch erreicht werden, indem die jeweiligen Komponenten über den Mechanismus live-config.nocomponents deaktiviert werden (siehe oben). Um zu vermeiden, dass deaktivierte Komponenten immer über den Boot-Parameter angegeben werden müssen, sollte eine Konfigurationsdatei verwendet werden (siehe oben).

Die Konfigurationsdateien für das Live-System selbst werden am besten in ein eigenes Debian-Paket gepackt. Ein Beispielpaket mit einer Beispielkonfiguration befindet sich unter /usr/share/doc/live-config/examples.

# KOMPONENTEN

**live-config** bietet derzeit die folgenden Komponenten in /usr/lib/live/config.

- **nss-systemd**: entfernt das systemd-NSS-Modul aus /etc/nsswitch.conf oder stellt es wieder her, um ein bekanntes systemd-Problem zu umgehen.
- **debconf**: ermöglicht das Anwenden beliebiger Preseed-Dateien, die auf dem Live-Medium oder einem HTTP-/FTP-Server abgelegt sind.
- **hostname**: konfiguriert /etc/hostname und /etc/hosts.
- **issue-setup**: richtet die Datei /etc/issue mit einem Willkommensbanner und Informationen zur Distribution ein.
- **live-debconfig_passwd**: konfiguriert Benutzer- und Root-Passwörter über live-debconfig.
- **user-setup**: fügt ein Live-Benutzerkonto hinzu.
- **user-groups**: fügt den Live-Benutzer den Zusatzgruppen hinzu, die von installierten Modulen festgelegt werden. Vorhandene Gruppen aus `/usr/share/live/config/user-default-groups.d/*.groups` werden nach der Benutzererstellung und bei späteren Ausführungen von live-config angewendet.
- **root-setup**: legt das Root-Passwort fest oder aktualisiert es und konfiguriert die Umgebung des Root-Benutzers.
- **sudo**: gewährt dem Live-Benutzer sudo-Berechtigungen.
- **user-ssh-keys**: synchronisiert benutzerspezifische `authorized_keys.<username>`-Dateien zwischen dem Live-Medium und den Home-Verzeichnissen einzelner Benutzer. Unterstützt mehrere Benutzer gleichzeitig (z. B. `authorized_keys.root`, `authorized_keys.live`, `authorized_keys.admin`) und erkennt einfache `toram`, `toram=trim` und `toram=full` als RAM-Bootformen, um zu entscheiden, ob das Live-Medium sicher aktualisiert werden kann.
- **user-media**: verknüpft validierte Benutzerverzeichnisse auf dem vorhandenen beschreibbaren MiniOS-Datenträger oder bindet sie dort ein. Bei Deaktivierung erfolgt eine sichere Migration mit Rückkopieren.
- **locales**: konfiguriert Gebietsschemata.
- **tzdata**: konfiguriert /etc/timezone.
- **xorg-service**: konfiguriert den Benutzernamen in xorg.service und wendet, sofern unterstützt, X11-Einstellungen an.
- **gdm3**: konfiguriert die automatische Anmeldung in gdm3.
- **sddm**: konfiguriert die automatische Anmeldung in sddm.
- **kdm**: konfiguriert die automatische Anmeldung in kdm.
- **lightdm**: konfiguriert die automatische Anmeldung in lightdm.
- **lxdm**: konfiguriert die automatische Anmeldung in lxdm.
- **nodm**: konfiguriert die automatische Anmeldung in nodm.
- **slim**: konfiguriert die automatische Anmeldung in slim.
- **xinit**: konfiguriert die automatische Anmeldung mit xinit.
- **keyboard-configuration**: konfiguriert die Tastatur.
- **sysvinit**: konfiguriert die automatische Konsolenanmeldung über `/etc/inittab` , wenn sysvinit installiert ist. Die `noautologin` und `nottyautologin`-Tastenkombinationen verhindern diese Einrichtung.
- **sysv-rc**: konfiguriert sysv-rc, indem die aufgeführten Dienste deaktiviert werden.
- **apport**: deaktiviert apport.
- **gnome-panel-data**: deaktiviert die Bildschirmsperre-Schaltfläche.
- **gnome-power-manager**: deaktiviert den Ruhezustand.
- **gnome-screensaver**: steuert die GNOME-Bildschirmsperre gemäß `LIVE_LOCKSCREEN_MODE`.
- **kaboom**: deaktiviert den KDE-Migrationsassistenten (ab squeeze).
- **kde-services**: deaktiviert einige unerwünschte KDE-Dienste (ab squeeze).
- **policykit**: gewährt Benutzerrechte über PolicyKit.
- **ssl-cert**: erstellt selbstsignierte SSL-Zertifikate neu.
- **xrdp**: konfiguriert bei installiertem XRDP eine lockere, gehärtete oder deaktivierte XRDP-Sicherheitskonfiguration.
- **anacron**: deaktiviert anacron.
- **util-linux**: deaktiviert den hwclock-Dienst von util-linux.
- **login**: deaktiviert lastlog.
- **xserver-xorg**: konfiguriert xserver-xorg.
- **network**: konfiguriert eine dauerhafte Richtlinie für kabelgebundenes IPv4 über eine sichere NetworkManager-Keyfile oder einen ifupdown-Abschnitt. Sie wird vor den Netzwerkdiensten ausgeführt, validiert alle Werte und setzt den Zeitstempel erst nach erfolgreichem Schreiben.
- **openssh-server**: erstellt die OpenSSH-Hostschlüssel neu und schreibt die ausdrücklich angeforderte Richtlinie für Root-Anmeldungen oder passwortbasierte Authentifizierung.
- **xfce4-panel**: setzt xfce4-panel auf die Standardeinstellungen zurück.
- **xscreensaver**: steuert die Bildschirmsperre von xscreensaver gemäß `LIVE_LOCKSCREEN_MODE`.
- **broadcom-sta**: konfiguriert die WLAN-Treiber von broadcom-sta.
- **hyperv**: konfiguriert die X11-Einstellungen, um die Kompatibilität auf Microsoft-Hyper-V-Plattformen zu verbessern.
- **ntfs3**: verwaltet udev-Regeln für die NTFS3-Unterstützung.
- **config-module-mode**: führt die Hilfsprogramme zum Aktualisieren von Benutzern und Cache nur im `merged`-Modus aus.
- **browser-cache**: wendet nach dem Anlegen der Benutzer die validierte Browser-Cache-Richtlinie an, sofern ausreichend Arbeitsspeicher und Swap verfügbar sind, sichere Cache-Pfade verwendet werden können und vorhandene Firefox-Richtliniendateien dies zulassen.
- **hooks**: ermöglicht das Ausführen beliebiger Befehle aus einer Datei auf dem Live-Medium oder einem HTTP-/FTP-Server.

# DATEIEN

- `minios/config.conf` auf dem ausgewählten Datenträger MiniOS (Quellkopie)
- `minios/config.conf.d/*.conf` auf dem ausgewählten Datenträger MiniOS (Quellfragmente)
- `/etc/live/config.conf`
- `/etc/live/config.conf.d/*.conf`
- `/usr/lib/live/init-config.sh`
- `/usr/lib/live/config.sh`
- `/usr/lib/live/config/`
- `/usr/share/live/config/user-default-groups.d/*.groups`
- `/usr/share/minios/capabilities/minios-live-config.json`
- `/var/lib/live/config/`
- `/var/log/live/config.log`
- `/var/log/minios/minios-boot.log`
- `minios/log/YYYYMMDD_HHMMSS/` auf ausgewählten beschreibbaren Datenträgern, wenn der Protokollexport aktiviert ist
- `/usr/lib/live/config-hooks/*` (`filesystem`Hooks)
- `config-hooks/*` relativ zum ausgewählten Live-Baum (`medium`Hooks)
- `/usr/lib/live/config-preseed/*` (`filesystem`Preseed-Dateien)
- `config-preseed/*` relativ zum ausgewählten Live-Baum (`medium`Preseed-Dateien)

# SIEHE AUCH

- *live-boot*(7)
- *live-build*(7)
- *live-tools*(7)

# PROJEKTSEITE

Weitere Informationen zu **minios-live-config** finden Sie im [GitHub-Repository](https://github.com/minios-linux/minios-live-config). Allgemeine MiniOS Informationen gibt es auf [minios.dev](https://minios.dev).

# FEHLER

Fehler können im [minios-live-config Issue Tracker](https://github.com/minios-linux/minios-live-config/issues) gemeldet werden.

# AUTOR

**live-config** wurde ursprünglich von Daniel Baumann ([mail@daniel-baumann.ch](mailto:mail@daniel-baumann.ch)) geschrieben. Seit 2016 wird die Entwicklung vom Debian Live-Team fortgeführt. Seit 2025 wird die Entwicklung der angepassten **minios-live-config**-Version vom MiniOS Live-Team weitergeführt.
