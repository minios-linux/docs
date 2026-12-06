---
updated: 2026-11-30
---

# Systemerkennung

Auf dieser Seite wird erklärt, was `from`, `bootuuid`, `ip`, `cache`, `bext`, `toram`, und `toram=full` Bootparameter verändern. Dies ist für benutzerdefinierte Boot-Einträge, Netzwerk-Boot und die Fehlerbehebung gedacht. Die meisten Benutzer können im Bootmenü einen normalen Eintrag auswählen, ohne diese Parameter manuell festzulegen.

Nachdem der Bootloader den Kernel und das Initramfs geladen hat, muss das Initramfs den Datenbaum MiniOS finden, der die `.sb` Systemmodule bereitstellt. Dies geschieht, bevor der normale Userspace-Netzwerk-Stack, der Desktop und die persistente Sitzung aktiv sind.

## Einfach erklärt

MiniOS muss das Verzeichnis finden, das die Systemmodule enthält. Standardmäßig durchsucht es angeschlossene Laufwerke nach einem `minios/`-Verzeichnis. Der Parameter `from=` verweist auf ein anderes Verzeichnis oder eine ISO-Datei. Netzwerk-Parameter ersetzen diese lokale Suche durch einen HTTP-ISO- oder PXE-Download.

Das Finden eines Laufwerks beweist nicht, dass das Modul-Set vollständig ist, und das Auffinden der Systemdateien aktiviert keine Persistenz. Diese Schritte erfolgen separat beim Start.

## Parameter erklärt

| Parameter | Was es über MiniOS aussagt | Typische Verwendung |
|---|---|---|
| `from=PATH` | Sucht MiniOS in einem bestimmten Verzeichnis oder ISO-Image, anstatt die erste passende lokale Quelle zu verwenden. | Startet ein auf einem Datenträger gespeichertes ISO-Image oder verwendet ein abweichendes Verzeichnis. |
| `from=askdisk` | Öffnet eine interaktive Auswahl der Partition, die MiniOS enthält. | Mehrere angeschlossene Laufwerke enthalten mögliche Quellen. |
| `from=http://...` | Bindet ein ISO-Image von einem einfachen HTTP-Server ein. | Kontrollierter Netzwerkstart, bei dem das laufende System möglicherweise weiterhin vom Server abhängig ist. |
| `bootuuid=UUID` | Bevorzugt bei der automatischen lokalen Suche das Gerät mit dieser Dateisystem-UUID. Wird bei expliziter `from=` oder bei Netzwerkverwendung ignoriert. | Bevorzugt das Startgerät, wenn mehrere Laufwerke MiniOS enthalten. |
| `ip=...` | Verwendet eine frühe statische Netzwerkkonfiguration. Ohne HTTP-`from=` werden PXE-Daten heruntergeladen und lokale Laufwerke übersprungen. | PXE-Bereitstellung oder statische Adressierung für ein HTTP-ISO-Image. |
| `cache=MB` | Reserviert einen httpfs-Cache für ein HTTP-ISO-Image. Dadurch wird nicht garantiert, dass das gesamte ISO-Image heruntergeladen wird. | Verringert wiederholte Lesezugriffe auf eine HTTP-Quelle. |
| `bext=EXTENSION` | Sucht nach Moduldateien mit einer anderen Erweiterung statt nach `.sb`. | Nur für spezialisierte Images; Module werden nicht konvertiert. |
| `toram` oder `toram=full` | Kopiert die gefundenen Systemdaten von MiniOS, einschließlich versteckter Einträge auf oberster Ebene, aber ohne `changes/`, nach RAM und versucht, die Quelle auszuhängen. Sitzungsdaten werden separat mit `perchtoram` kopiert. Die Kurzform bedeutet `full`. | RAM-Vorgang auf einem Rechner mit ausreichend Arbeitsspeicher. |

Wenn ein lokaler USB-Start abbricht, bevor der Desktop erscheint, entfernen Sie zunächst benutzerdefinierte `from=`- und `ip=`-Werte. Ein versehentlich nicht leerer Wert für `ip=` verhindert die Suche auf lokalen Laufwerken, während ein falscher Wert für `from=` dazu führen kann, dass MiniOS nach einem nicht vorhandenen Pfad sucht.

## Quell-Priorität

Die Quellenauswahl folgt einer festen Reihenfolge:

1. Ein expliziter `from=http://...`-Wert wählt eine HTTP-ISO aus.
2. Andernfalls wählt jeder nicht-leere `ip=`-Wert den PXE-Download.
3. Andernfalls öffnet `from=askdisk` oder `from=askdisk:...` den Festplattenauswahldialog.
4. Andernfalls durchsucht das Initramfs lokale Blockgeräte.

Die beiden Netzwerkpfade fallen nicht auf lokale Medien zurück. Nach einem HTTP-ISO- oder PXE-Versuch liefert die Erkennung dieses Netzwerkergebnis zurück, anstatt Festplatten zu testen; ein unbrauchbares oder unvollständiges Ergebnis schlägt bei der Validierung oder späteren Einrichtung fehl.

Diese Reihenfolge hat zwei wichtige Konsequenzen:

- `from=http://...` hat Vorrang vor `ip=`. Der optionale `ip=` liefert dann statische Adressdaten für die HTTP-ISO-Verbindung.
- Ein nicht-leerer `ip=` hat Vorrang vor jedem lokalen `from=`-Wert, einschließlich Gerät, Verzeichnis, ISO-Pfad oder `askdisk`. Verwenden Sie `ip=` nicht nur, um das Netzwerk eines lokal gebooteten Systems zu konfigurieren.

## Lokale Suche

Ohne HTTP-Quelle oder einen nicht leeren `ip=`, führt MiniOS 45 Suchdurchläufe aus, ungefähr einen pro Sekunde. Bei jedem Durchlauf werden die Gerätenodes aktualisiert und Blockgeräte-Kandidaten von `blkid` ermittelt. Normalerweise wird, falls `/dev/mapper/ventoy` vorhanden ist, zuerst diese ISO-Zuordnung ausprobiert. Die übrigen Kandidaten werden nach Gerätenamen sortiert und Duplikate entfernt. Die erste geeignete MiniOS-Quelle wird beibehalten. Durch diese Reihenfolge werden Ersatzmodule auf der Ventoy-Datenpartition nicht fälschlicherweise als Haupt-ISO-Quelle erkannt.

Wenn weder eine explizite `from=` noch eine Netzwerkverbindung verwendet wird, ist `bootuuid=UUID` ein optionaler Hinweis auf die UUID eines Dateisystems. MiniOS löst sie mit `blkid -U` auf. Eine aktive `/dev/mapper/ventoy` bleibt an erster Stelle, gefolgt vom bevorzugten UUID-Gerät und danach den üblichen Kandidaten. So bleibt die ISO die Hauptquelle, wenn die zugrunde liegende Partition Ersatz-Bundles enthält. Wird die UUID nicht gefunden, wartet die Suche bis zu drei frühe Versuche ab, bevor sie mit dem normalen Scan fortfährt; eine aktive Zuordnung von Ventoy unterdrückt diese Verzögerung. Der Hinweis setzt weder voraus, dass das bevorzugte Gerät eine geeignete Quelle enthält, noch verhindert er den Rückgriff auf andere Kandidaten.

Wenn `from=` leer ist, prüft MiniOS das Verzeichnis `minios` auf jedem Kandidaten-Dateisystem. Mindestens ein Bundle-Name muss direkt in diesem Verzeichnis mit `*.sb` übereinstimmen (`bext=` ändert die Dateiendung). Ein Laufwerk, das ausschließlich `minios/modules/50-extra.sb` enthält, wird übersprungen: Add-ons werden [beim Laden der Module](/reference/boot-process/Module-Loading) berücksichtigt, nachdem die Systemquelle ausgewählt wurde. Ein Bundle im Hauptverzeichnis zu finden, beweist nicht, dass der Satz vollständig oder bootfähig ist.

Jeder Kandidat wird zunächst schreibgeschützt eingebunden. Sobald er geeignet ist, versucht MiniOS, die ausgewählte Dateneinbindung schreibbar zu machen. Ist dies nicht möglich, wird eine ansonsten gültige Quelle dadurch nicht verworfen.

### Lokale `from=`-Formen

Ein gewöhnlicher relativer oder absolut aussehender Pfad wird innerhalb jedes Kandidaten-Dateisystems interpretiert. Führende Schrägstriche werden bei der Pfaderstellung normalisiert, sodass beide Varianten dasselbe Verzeichnis suchen:

```text
from=minios
from=/minios
```

Handelt es sich beim angeforderten Pfad um eine reguläre Datei auf einem Kandidaten-Dateisystem, behandelt MiniOS diese als ISO, mountet sie im Read-Only-Modus per Loopback und prüft das `minios`-Verzeichnis innerhalb der ISO:

```text
from=/images/minios.iso
```

Gerätequalifizierte Pfade unterstützen nur folgende Formen:

```text
from=/dev/sdb1/minios
from=/dev/sr0/minios
from=/dev/disk/by-label/MINIOS/minios
```

`/dev/<name>/path` unterstützt einen einfachen Gerätenamen gefolgt von einem Pfad. Die Label-Form muss exakt `/dev/disk/by-label/LABEL/path` sein; das Label wird mit `blkid` aufgelöst, dann wird der restliche Pfad auf diesem Dateisystem geprüft.

Es gibt keinen entsprechenden Parser für UUID-, PARTUUID- oder by-id-Pfade. Formen wie die folgenden werden nicht unterstützt:

```text
from=/dev/disk/by-uuid/UUID/minios
from=/dev/disk/by-partuuid/PARTUUID/minios
from=/dev/disk/by-id/ID/minios
```

### Interaktive Auswahl

Verwenden Sie `askdisk`, um eine Partition auszuwählen und anschließend einen Pfad darauf zu prüfen:

```text
from=askdisk
from=askdisk:custom:dir
```

Die erste Form prüft `minios` auf der gewählten Partition. In der zweiten Form werden Doppelpunkte zu Pfadtrennern, sodass `askdisk:custom:dir` den Pfad `custom/dir` prüft.
Schrägstrich-Syntax wie `from=askdisk/custom/dir` öffnet zwar ebenfalls den Auswahldialog, verliert jedoch stillschweigend den benutzerdefinierten Pfad und prüft `minios`; verwenden Sie diese daher nicht.

Die angezeigte Geräteliste wird während des geöffneten Auswahldialogs aktualisiert und schließt Swap-Dateisysteme aus. Die Auswahl führt dennoch die normale Modul-Prüfung durch; eine gewählte Partition allein genügt nicht.

## HTTP-ISO

Eine HTTP-ISO-Quelle hat folgendes Format:

```text
from=http://server.example/path/minios.iso
```

Es wird nur einfaches HTTP erkannt. HTTPS und andere URL-Schemata werden nicht unterstützt.
Das Initramfs sucht die erste erkannte Nicht-Loopback-Netzwerkschnittstelle, aktiviert das Netzwerk und mountet die entfernte ISO über `httpfs2`. Die Schnittstellenauswahl prüft nicht, ob eine Verbindung besteht, erreichbar ist oder ob dies die tatsächlich nutzbare Schnittstelle auf einem Multi-NIC-System ist.

Wenn `ip=` fehlt, fordert der HTTP-ISO-Boot per DHCP mit `udhcpc` eine Adresse an. Ist `ip=` vorhanden, werden die statischen Felder verwendet, wie sie vom PXE-Parser erwartet werden:

```text
ip=<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]
```

Beim HTTP-ISO-Boot bestimmt weiterhin die URL den HTTP-Server. Die statischen Felder konfigurieren die Client-Adresse, Netzmaske, Standard-Gateway und frühe DNS-Einträge; das optionale Port-Feld gehört zum PXE-Dateidownload und ersetzt nicht den Port in der ISO-URL.

`cache=<MB>` aktiviert einen httpfs-Cache der gewünschten Größe im `/tmp`. Es handelt sich um einen Cache, nicht um einen garantiert vollständigen Download. Das laufende System bleibt auf die entfernte ISO und das Netzwerk angewiesen, sofern keine erfolgreiche RAM-Kopie die Quelle trennt.

## PXE-Datendownload

Jeder nicht-leere `ip=` wählt den PXE-Datendownload, sofern nicht zuvor `from=http://...` ausgewählt wurde. Die unterstützte Syntax ist:

```text
ip=<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]
```

Die Netzmaske wird in punktierter IPv4-Notation angegeben. Der optionale HTTP-Port ist standardmäßig `7529`.
Generische Kernel- oder Dracut-Formen wie `ip=dhcp` und `ip=:::::eth0:dhcp` werden nicht unterstützt. PXE-Datendownload selbst bietet in diesem Parser keine DHCP-Form.

MiniOS konfiguriert die erste erkannte Nicht-Loopback-Schnittstelle, ohne zu prüfen, ob eine funktionierende Verbindung besteht. Zuerst werden `PXEFILELIST` und die aufgelisteten MiniOS-Dateien per HTTP vom Server-Feld angefordert. TFTP ist ein begrenztes Fallback: Es wird nur gewählt, wenn die erste HTTP-Anfrage für `PXEFILELIST` fehlschlägt. Es handelt sich nicht um ein allgemeines Schnittstellen-Failover, keinen lokalen Medien-Fallback oder eine Wiederherstellung bei jedem teilweisen HTTP-Download-Fehler.

## Kopieren und Trennen mit `toram=full`

`toram=full` ist für die Erkennung wichtig, da dadurch die fortbestehende Abhängigkeit von der ausgewählten Quelle entfallen kann. Nach der Erkennung der Quelle und eines eventuell vorhandenen externen MiniOS-Baums kopiert es Systemdaten nach RAM und versucht anschließend, die Quelle auszuhängen und die RAM-Kopie an ihre Stelle zu verschieben. Erst wenn das Aushängen und Verschieben erfolgreich waren, wird die Quelle getrennt; auch ISO-Hostdateisysteme und Ventoy-Zuordnungen müssen freigegeben werden.

Nach der Verarbeitung der System-RAM-Kopie `/run/initramfs/minios-data-path`zeichnet den absoluten Pfad des aktiven MiniOS-Datenbaums auf. Dies kann der RAM-Bereitstellungspfad sein, wenn das Verschieben der Kopie an ihre Stelle fehlschlägt; dies beweist nicht, dass die ursprüngliche Quelle getrennt wurde.

Wichtige Einschränkungen:

- Es wird nicht vorab geprüft, ob der verfügbare RAM für die Kopie ausreicht.
- Beim vollständigen Kopieren des Systems werden auch versteckte Einträge der obersten Ebene berücksichtigt; `changes/` wird unabhängig davon ausgelassen, ob Persistenz angefordert wurde. Ein erkannter externer MiniOS-Baum wird über den Quellbaum kopiert, einschließlich Ersatzmodulen.
- Unterstützte Sitzungskontainer werden separat kopiert mit `perchtoram=trim|full`; `perchtoram=off` behält die Speicherabhängigkeit bei. Für native Sitzungen gilt eine separate Einschränkung, die unter [Startmodi](/using-minios/Boot-Modes).
- Fehler beim Kopieren des Systems führen zum fatalen Initramfs-Pfad. Fehler beim Aushängen oder Verschieben können dazu führen, dass die ursprüngliche Quelle eingebunden bleibt, während der Start den RAM-Bereitstellungspfad verwendet. Gehen Sie nicht davon aus, dass `toram=full`das Entfernen oder ein Netzausfall dadurch unbedenklich wird; überprüfen Sie, ob die Quelle tatsächlich getrennt wurde.

Lesen Sie [Initrd-Persistenz](/reference/boot-process/Persistence-Internals) bevor Sie `toram` mit `perch` oder `perchdir` kombinieren.

## Fehler und Diagnose

Wenn alle 45 lokalen Durchläufe fehlschlagen, geht MiniOS in den fatalen Fehlerpfad und öffnet eine Initramfs-Shell, anstatt das Live-System zu starten. Netzwerkpfade führen keine 45 lokalen Suchdurchläufe durch und fallen nicht auf lokale Medien zurück; je nach Teilergebnis können sie an der Datenprüfung oder späteren Einrichtung scheitern. Das Verlassen einer fatalen Shell behebt die fehlende Quelle nicht und kann lediglich dazu führen, dass spätere Fehler weniger eindeutig auftreten.

Nützliche Diagnose-Parameter sind:

- `debug` aktiviert Shell-Tracing, zusätzliche Diagnosen und interaktive Shells an mehreren Initramfs-Prüfpunkten. Verlassen Sie eine Prüfpunktshell, um fortzufahren.
- `timing` zeigt die verstrichene Zeit zwischen den Initramfs-Phasen und eine Gesamtsumme an.
- `rd.break` fordert eine Initramfs-Shell kurz vor der Übergabe an das echte Root-Dateisystem an; verlassen Sie sie, um den Bootvorgang fortzusetzen.

In einer Shell können Sie `/proc/cmdline`, `/proc/net/dev`, `blkid`, eingehängte Dateisysteme und `/var/log/livedbg` inspizieren. Beginnen Sie mit den exakten `from=`, `ip=` und `bext=`-Werten, die in `/proc/cmdline` angezeigt werden.

## Verwandte Dokumentation

- [Boot-Modi](/using-minios/Boot-Modes)
- [Modulladen](/reference/boot-process/Module-Loading)
- [Persistenz](/reference/boot-process/Persistence-Internals)
- [Netzwerk-Boot](/reference/boot-process/Network-Boot)
- [Boot-Parameter](/reference/Boot-Parameters)
- [Fehlerbehebung](/maintenance-and-recovery/Troubleshooting)
