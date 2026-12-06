---
updated: 2026-11-30
program_commits:
    minios-installer: bec06adcd0fd717d1184edaf6995b68ed1ee6d4f
---

# MiniOS-Installationsprogramm

Das MiniOS-Installationsprogramm ist ein GTK-Assistent und eine Kommandozeilen-Backend-Lösung zur Bereitstellung eines Systems aus einer laufenden MiniOS-Live-Sitzung heraus. Das Schreiben oder Kopieren von MiniOS auf ein Wechseldatenträger ist bereits eine Installationsmethode; das MiniOS-Installationsprogramm ist das verwaltete Bereitstellungstool, wenn Sie ein kontrolliertes Ziel-Layout, eine Persistenz-Einrichtung oder eine optionale native Umwandlung wünschen.

## Vor dem Start

Eine falsche Ziel- oder Partitionierungswahl kann Daten zerstören. Sichern Sie wichtige Dateien, trennen Sie nicht benötigte Festplatten und identifizieren Sie das Ziel anhand von Gerätepfad, Modell und Kapazität. Die abschließende Bestätigung ist der letzte Punkt, an dem eine Installation sicher abgebrochen werden kann.

Die Festplatte mit dem laufenden MiniOS-Live-System ist von der Zielauswahl ausgeschlossen. Allgemeine Hinweise zur benötigten Kapazität finden Sie im [Hardware-Kompatibilitätsleitfaden](/getting-started/Hardware-Compatibility).

## Installationsmodi

**Live-Modus** kopiert die ausgewählten komprimierten MiniOS-Module und Boot-Komponenten. Das Ergebnis bleibt MiniOS: Das modulare Live-System-Layout, die MiniOS-Boot-Konfiguration, MiniOS-Verwaltungsabläufe und optionale Sitzungs-Persistenz bleiben erhalten.

**Native Modus** erstellt aus dem ausgewählten MiniOS-Abbild ein konventionelles Debian-Desktop-System. Die gewählten Module werden in ein beschreibbares Root-Dateisystem entpackt, die gewählte Desktop-Umgebung und Standardanwendungen bleiben erhalten, die MiniOS-Live-Laufzeit und live-spezifische Werkzeuge werden entfernt, notwendige Debian-Pakete installiert, ein konventionelles initramfs erzeugt und der Bootloader installiert. Das Installationsprogramm erkennt native Unterstützung anhand des gestarteten Abbilds. Fehlen erforderliche Kernel-Metadaten oder die EFI-Architektur, ist im Kompatibilitätsmodus nur eine Live-Installation möglich.

::: warning Im Native-Modus ändert sich die Systemverwaltung
Das installierte System behält das gewohnte MiniOS-Desktop-Erlebnis – Aussehen, gewählte Desktop-Umgebung und Standardanwendungen – verwendet jedoch nicht mehr die MiniOS-Live-Architektur. Während der Umwandlung entfernt das Installationsprogramm die `minios-*` Pakete und weitere live-spezifische Werkzeuge, da Sitzungen, `.sb` Module, modulares Kernel-Management und Live-Boot-Konfiguration nicht mehr relevant sind. Nach dem Neustart pflegen Sie das System wie einen klassischen Debian-Desktop mit APT, Debian-Kernelpaketen, dem regulären initramfs und dem installierten Bootloader. Siehe [Über MiniOS](/getting-started/About-MiniOS).
:::

Diese Bereitstellung unterscheidet sich von einem einfachen ISO-Schreibvorgang, einer Ventoy-ISO-Multiboot-Konfiguration oder einer dateibasierten Live-Installation. Siehe [Installationsmethoden](/installing-minios/Installation-Methods) für die Unterscheidung.

## Grafisches Installationsprogramm starten

Öffnen Sie das MiniOS-Installationsprogramm aus dem **MiniOS** Anwendungsmenü. Alternativ kann es auch über ein Terminal gestartet werden und fordert bei Bedarf Administratorrechte an:

```bash
minios-installer
```

Der Assistent erfasst Einstellungen für Installationsmodus, Sicherheit, Standort, kabelgebundenes Netzwerk, Tastatur, Benutzerkonto, Module, Speicher und Boot-Optionen. Überprüfen Sie vor der endgültigen, nicht rückgängig zu machenden Bestätigung die genaue Partitionsgeometrie und die Zusammenfassung der geplanten Aktionen.

## Installations- und Bootlayouts

Der grafische Installer bietet die folgenden Installationsoptionen, sofern das Ziel dafür geeignet ist:

- Alles löschen erstellt eine neue Partitionstabelle und löscht alle Daten auf dem Ziellaufwerk.
- Freier Speicherplatz verwendet geeigneten nicht zugewiesenen Speicherplatz, ohne ein vorhandenes Dateisystem zu verkleinern.
- Im Live-Modus **Live in /minios auf einer vorhandenen Partition installieren** behält die Partition und ihre Bezeichnung bei. Diese Option unterstützt ext2, ext3, ext4, FAT32 und geeignete NTFS-Partitionen. Bei ext2 und FAT32 darf `/minios` noch nicht vorhanden sein. Bei ext3/ext4 setzt ein Austausch die Unterstützung für den atomaren Verzeichnisaustausch voraus; NTFS muss fehlerfrei und beschreibbar sein. Wenn Sie den Austausch bestätigen, wird der **gesamte Verzeichnisbaum** ersetzt, einschließlich gespeicherter Sitzungen und benutzerdefinierter Module. Sichern Sie diese vorher.
- Daneben installieren verkleinert eine geeignete, nicht eingebundene letzte ext2-, ext3-, ext4- oder NTFS-Partition. Beschädigte, eingebundene, verschachtelte, mehrdeutige und anderweitig unsichere Partitionslayouts werden abgelehnt. Der Installer fragt möglicherweise, ob fehlende Dateisystem-Tools heruntergeladen werden dürfen.
- Die manuelle Partitionierung ist in der grafischen Oberfläche nur bei nativen Konvertierungen auf geeigneten direkt angeschlossenen Laufwerken verfügbar. Änderungen werden bis zur endgültigen Bestätigung vorgemerkt.

Automatische Bootlayouts sind BIOS/MBR, UEFI/MBR und UEFI/GPT. UEFI funktioniert mit GPT- oder primären MBR-Layouts. BIOS wird auf primären MBR-Partitionen unterstützt, nicht auf GPT. Erweiterte oder logische MBR-Partitionen werden bei der Beibehaltung des Layouts nicht unterstützt.

Bei **Alles löschen** im Live-Modus wählt **Automatisch** auch dann MBR aus, wenn der Installer unter UEFI ausgeführt wird. Bei MBR-Live-Zielen bleiben EFI-Dateien erhalten und es wird ein BIOS-Bootloader installiert, sodass beide Firmware-Modi unterstützt werden. Für Laufwerke mit mindestens 2 TiB ist die explizite Auswahl **UEFI/GPT** erforderlich; GPT-Live-Ziele unterstützen nur UEFI. Bei nativen Installationen mit Alles löschen gilt eine separate, von der Firmware abhängige Richtlinie. Bei Installationen auf freiem Speicherplatz oder daneben bleibt die vorhandene Partitionstabelle erhalten.

Im manuellen Modus können Partitionen erstellt, gelöscht, formatiert und wiederverwendet, unterstützte Dateisysteme am Ende verkleinert sowie Einhängepunkte, eine EFI-Systempartition und Swap zugewiesen werden. Außerdem lassen sich vorgemerkte Änderungen rückgängig machen oder zurücksetzen. Nicht unterstützt werden LVM, RAID, native LUKS-Root-Dateisysteme, zugeordneter oder verschachtelter Speicher, bcache, ZFS und die Bearbeitung von Btrfs-Subvolumes. Die LUKS2-Verschlüsselung einer Live-Persistenzsitzung verschlüsselt kein natives Root-Dateisystem.

## Dateisysteme

- Live-Layouts können ext2, ext4, Btrfs, FAT32 oder NTFS verwenden, sofern die benötigten Tools installiert sind.
- Das Root-Dateisystem, das durch native Umwandlung erstellt wird, kann ext2, ext4 oder Btrfs nutzen. Ext4 ist die allgemeine Standardoption.
- Vorhandene ext3-Dateisysteme können, wo unterstützt, wiederverwendet oder verkleinert werden, aber ext3 wird nicht für neue Formatierungen angeboten.
- FAT32 ist auf Dateien unter 4 GiB beschränkt und nur für Live-Layouts verfügbar.
- NTFS ist nur für Live-Layouts verfügbar, allerdings kann eine geeignete NTFS-Partition für die Nebenplatzierung verkleinert werden.

Benötigter Speicherplatz umfasst die gewählten Moduldaten, Boot-Komponenten, angeforderte Persistenz und eine 25-prozentige Dateisystemreserve. EFI- und nativer Swap-Speicher werden separat berechnet.

## Konfiguration und Sicherheit

Der Installer kann Sprache, Zeitzone, Tastaturlayout, Benutzername, Passwörter, Benutzergruppen, Hostname, Dienste, Boot-Menü und Modulauswahl festlegen. Wird eine höhere Systemebene ausgewählt, werden die dafür benötigten unteren Ebenen automatisch mit einbezogen. Eigene Module von `minios/modules/` werden unabhängig ausgewählt, auch wenn ihre Dateinamen System- oder Kernelmodulen ähneln.

Sicherheitsprofile sind `convenient`, `balanced` und `strict`. Im Live-Modus ist standardmäßig `convenient` aktiviert; die native Umstellung beginnt mit `balanced`. SSH- und XRDP-Steuerungen sind unabhängig vom gewählten Profil. Überprüfen Sie die Fernzugriffsdienste, bevor Sie die erste Netzwerkverbindung herstellen. Nach der nativen Umstellung erfolgt die weitere Sicherheitskonfiguration wie gewohnt über die Debian-Systemverwaltung.

Die Netzwerkkonfiguration umfasst den Hostnamen sowie kabelgebundenes DHCP oder statisches IPv4. Der Installer erstellt oder ändert keine WLAN-Profile. Für die native Umstellung und einige Parallel-Installationen kann, mit Ihrer Zustimmung, Netzwerkzugriff erforderlich sein, um GRUB-, EFI-, initramfs-, `os-prober` oder Pakete zur Größenänderung des Dateisystems vor Änderungen an der Festplatte zu beziehen.

## Persistenz für Live-Sitzungen

Die Persistenz gilt nur für Live-Installationen. Wenn `minios-session` verfügbar ist, kann das MiniOS-Installationsprogramm direkt auf dem Zielsystem eine echte nummerierte Sitzung erstellen und aktivieren, bevor die Installation abgeschlossen ist. **Bei der ersten Anmeldung automatisch einrichten** überspringt diesen Schritt; MiniOS kann den Sitzungsspeicher später über die übliche Persistenzlogik beim Systemstart erstellen.

Das Installationsprogramm bietet folgende Speicher-Backends an, wenn das laufende System und das Zielsystem sie unterstützen:

- `native` speichert Änderungen an Live-Sitzungen direkt im Sitzungsverzeichnis auf einem POSIX-kompatiblen Zieldateisystem. Trotz der Bezeichnung handelt es sich um ein **Backend für Live-Persistenz** und hat nichts mit einer nativen Installation zu tun. Es wird für FAT32 oder NTFS nicht angeboten.
- DynFileFS erstellt einen erweiterbaren dateibasierten ext4-Speicher mit Format 600. Die ausgewählte Größe ist die logische Maximalgröße und wird nicht im Voraus reserviert. Die Standardgröße beträgt 4000 MiB.
- DynBlk erstellt ein ext4-Dateisystem auf einem vom Kernel-Treiber DynBlk bereitgestellten Thin-Blockgerät. Sitzungsdaten werden in segmentierten `volumeNNN.db` Dateien gespeichert, die bei Bedarf angelegt werden. Die ausgewählte Größe ist daher die logische Maximalgröße und nicht der vorab zugewiesene Speicherplatz. Für neue DynBlk-Sitzungen ist standardmäßig eine Größe von 16384 MiB eingestellt. Für unverschlüsselte DynBlk-Sitzungen kann das Installationsprogramm einen Kompressionscodec auswählen, der sowohl vom laufenden System als auch von der auf das Ziel kopierten initrd unterstützt wird.
- VMDK verwendet den Treiber DynBlk, um standardmäßigen, aufgeteilten VMDK-Speicher mit dynamischer Größenanpassung zu erstellen (`volume.vmdk` und `volume-sNNN.vmdk`). Das Backend verwendet dasselbe Thin-Provisioning-Modell und dieselbe Standardgröße von 16384 MiB wie DynBlk, unterstützt jedoch keine backendseitige Komprimierung.
- Raw erstellt ein ext4-Abbild mit fester Größe und reserviert die gewählte Kapazität sofort. Die Standardgröße beträgt 4000 MiB.

LUKS2 ist eine separate Verschlüsselungsschicht, die Raw-, DynFileFS-, DynBlk- oder VMDK-Sitzungsspeicher verschlüsseln kann. Das Installationsprogramm erfasst die bestätigte Passphrase nur beim Erstellen der Sitzung und übergibt sie über die Standardeingabe an `minios-session`; sie wird weder in Befehlszeilenargumenten noch in Protokollen oder dauerhaften Konfigurationen gespeichert. Zum Entsperren der verschlüsselten Sitzung beim Systemstart wird die Passphrase benötigt. LUKS2 wird nur angeboten, wenn sowohl die laufende Umgebung als auch die kopierte initrd des Zielsystems kompatible Unterstützung angeben. Die Komprimierung von DynBlk ist deaktiviert, wenn LUKS2 ausgewählt ist.

DynBlk und VMDK-Sitzungsspeicher sind bei aktiviertem UEFI Secure Boot nicht verfügbar, da das externe DynBlk-Kernelmodul, das diese Backends verwenden, nicht von MiniOS signiert ist. Raw-Container sind auf FAT32 auf 4000 MiB begrenzt. DynFileFS, DynBlk und aufgeteilte VMDK-Speicher sind nicht darauf angewiesen, dass eine einzelne Datei die FAT32-Grenze von 4 GiB überschreitet. Für sie gelten jedoch weiterhin die jeweiligen Backend- und Speicherplatzbeschränkungen.

Da das Installationsprogramm die ausgewählte Sitzung auf dem Zielsystem erstellt und aktiviert, ist es nicht auf `perchmode` und `perchsize` angewiesen, um diesen Speicher beim ersten Systemstart zu erstellen. Diese Bootparameter beschreiben weiterhin die Erstellung und Auswahl von Persistenz durch die initrd außerhalb des Ablaufs mit einer vorab erstellten Sitzung durch das Installationsprogramm. Weitere Informationen: [Sitzungsverwaltung](/using-minios/Sessions-and-Persistence), [Persistenz über initrd](/reference/boot-process/Persistence-Internals) und [Bootparameter](/reference/Boot-Parameters).

<a id="command-line-deployment"></a>

## Installation über die Kommandozeile

`minios-deploy` ist für Automatisierung, Tests und Wiederherstellung vorgesehen. Manuelle Partitionierung und interaktive Einrichtung eines kabelgebundenen Netzwerks sind weiterhin nur über die grafische Oberfläche möglich.

Installierbare erkannte Laufwerke auflisten:

```bash
minios-deploy list-disks
```

Für eine Live-Verzeichnisinstallation verwenden Sie `--placement directory --data-partuuid UUID` mit `plan` und `install`. Geben Sie die **PARTUUID** der Zielpartition an, nicht die UUID ihres Dateisystems. Der Installer richtet die Bootauswahl selbst ein und benötigt die Unterstützung für `bootuuid-v1` in jeder initrd, die er kopiert. Fehlt diese Unterstützung im Quell-Image, verwenden Sie ein neueres Image. Fügen Sie `--replace-directory` nur hinzu, wenn Sie eine vorhandene `/minios` auf einem Dateisystem ersetzen möchten, das den Austausch unterstützt.

Ersetzen Sie `/dev/sdb` in jedem Beispiel durch das überprüfte Ziellaufwerk. Geben Sie zunächst einen nicht destruktiven Plan aus:

```bash
minios-deploy plan /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000
```

Vorschau der passenden Installationsbefehle anzeigen, ohne auf das Laufwerk zu schreiben:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --dry-run
```

Führen Sie die eigentliche Installation erst aus, nachdem Sie den Plan, die Identität des Ziels und die Ausgabe des Probelaufs geprüft haben. `--yes` erlaubt destruktive Änderungen:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --yes
```

Wenn Sie bewusst eine native Konvertierung in vorhandenen freien Speicherplatz durchführen möchten, verwenden Sie für die Planung und Installation dieselben Speicheroptionen:

```bash
minios-deploy plan /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto
sudo minios-deploy install /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto --security-profile balanced \
  --download-packages --yes
```

Die native Konvertierung wird möglicherweise nicht in der CLI-Hilfe angezeigt, wenn ein Image keine Unterstützung für native Installationen bietet. Die CLI akzeptiert außerdem Konfigurationsoptionen für Konten, Gebietsschema, Zeitzone, Tastatur, Hostname, Dienste und eine Basis-`config.conf`. Prüfen Sie, welche Optionen das laufende Image genau bereitstellt:

```bash
minios-deploy install --help
man minios-deploy
```

Vermeiden Sie `--password` und `--root-password` in gemeinsam genutzten Umgebungen, da Befehlszeilenargumente im Klartext im Shell-Verlauf und in der Prozessliste sichtbar sein können. Verwenden Sie stattdessen den grafischen Installer oder einen geschützten Konfigurationsprozess.
