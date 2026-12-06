---
updated: 2026-11-30
---

# Schnellstart

Diese Anleitung führt Sie von einem heruntergeladenen MiniOS-Image zu einem funktionierenden System. Sie behandelt nur die Entscheidungen, die für den ersten Start nötig sind. Die verlinkten Anleitungen erläutern die einzelnen Themen ausführlich.

Diese Anleitung beschreibt MiniOS 6. Wenn Sie eine ältere Version heruntergeladen haben, können das Bootmenü und die verfügbaren Tools abweichen.

## 1. MiniOS herunterladen

Wählen Sie die Edition, die am besten zu Ihren Anforderungen passt:

| Edition | Am besten geeignet für |
|---|---|
| **Standard** | **Empfohlen für die meisten Nutzer und für den ersten MiniOS-Einsatz.** Ein minimalistisches System mit Grundfunktionen und einer schlanken, effizienten Xfce-Oberfläche für den Alltag. |
| **Toolbox** | Eine Systemverwaltungs- und Diagnose-Edition für professionelle IT-Arbeit und Systemrettung. Enthält Standard sowie die entsprechenden Verwaltungs-, Rettungs-, Netzwerk-, Hardwaretest-, Backup- und Fernzugriffswerkzeuge. |
| **Ultra** | Eine voll ausgestattete Desktop-Edition mit einer großen Auswahl an Anwendungen und professionellen Tools für Kreativität und Entwicklung. Enthält Toolbox plus Office-, Grafik-, Video-, Audio-, 3D-, Entwicklungs- und Container-Software. |
| **Flux** | Eine ultraleichte Fluxbox-Edition für minimalen Ressourcenverbrauch und ältere Hardware. Enthält weniger Anwendungen und Komfortfunktionen als Standard. **Nicht für Einsteiger empfohlen.** |

Die genaue Paket- und Desktop-Verfügbarkeit hängt vom Release ab. Siehe [Über MiniOS](/getting-started/About-MiniOS) für das Editionsmodell und [Pakete und Editionen](/reference/Package-and-Edition-Contents) für die gepflegte Paketauswahl.

Laden Sie das ISO von der [MiniOS-Website](https://minios.dev), der offiziellen [GitHub Releases-Seite](https://github.com/minios-linux/minios-live/releases) oder [SourceForge](https://sourceforge.net/projects/minios-linux/) herunter.

## 2. Download überprüfen

Überprüfen Sie das ISO, bevor Sie es installieren. MiniOS-Releases stellen eine passende `.iso.sha256`-Datei bereit; siehe [Downloads verifizieren](/installing-minios/Verifying-Downloads) für Befehle unter Linux, macOS und Windows.

## 3. Installieren Sie MiniOS

Für MiniOS ist das Schreiben des Systems auf ein Wechseldatenträger bereits eine Installationsmethode: Das resultierende Gerät ist ein bootfähiges MiniOS-System.

Wählen Sie die Methode entsprechend dem gewünschten Ergebnis für das Gerät:

| Ihr Ziel | Methode | Ergebnis |
|---|---|---|
| Ein normales USB-Laufwerk, das auch MiniOS bootet | [Rufus](/installing-minios/installation-tools/Rufus) im normalen ISO-Modus oder [Dateibasierte Installation](/installing-minios/Manual-File-Based-Installation) | MiniOS-Dateien und Bootloader liegen auf einem normalen Dateisystem, sodass das Laufwerk weiterhin für gewöhnliche Dateien genutzt werden kann |
| MiniOS zusammen mit anderen ISO-Abbildern | [Ventoy](/installing-minios/installation-tools/Ventoy) | Ventoy behält die normale Datenpartition, unterstützt Multiboot und MiniOS ermöglicht persistente Sitzungen in diesem Layout |
| Eine verwaltete portable MiniOS-Installation | [MiniOS-Installationsprogramm](/installing-minios/MiniOS-Installer) im **Live**-Modus | Erstellt eine modulare MiniOS-Installation und kann persistenten Speicher konfigurieren |
| Eine exakte Block-für-Block-Kopie des ISO | [Rufus](/installing-minios/installation-tools/Rufus) im DD-Modus, [Balena Etcher](/installing-minios/installation-tools/Balena-Etcher), [Laufwerksprogramm](/installing-minios/installation-tools/Drive-Utility) oder [`dd`](/installing-minios/installation-tools/dd) | Reproduziert das ISO-Blocklayout; einfach und vorhersehbar, aber das Gerät verhält sich nicht mehr wie ein gewöhnlicher USB-Stick |

Für ein portables Laufwerk, das Sie auch für normale Dateispeicherung nutzen möchten, bevorzugen Sie Rufus im ISO-Modus, eine dateibasierte Installation, Ventoy oder eine geeignete Live-Installation mit dem MiniOS-Installationsprogramm. Das Schreiben eines Rohabbilds ist sinnvoll, wenn eine exakte Kopie des veröffentlichten Images wichtiger ist als die Wiederverwendung des Geräts als allgemeiner Speicher.

::: danger Überprüfen Sie das Zielgerät
Die meisten Installationsmethoden überschreiben einige oder alle Daten auf dem ausgewählten Gerät.
Sichern Sie wichtige Daten und überprüfen Sie Modell und Kapazität des Geräts vor dem Start.
:::

Siehe [Installation von MiniOS](/installing-minios/Installation-Methods) für die Unterschiede zwischen Rohabbild-Schreiben, Ventoy, dateibasierten Layouts und MiniOS-Installationsprogramm.

## 4. MiniOS zum ersten Mal starten

1. Starten Sie den Computer neu, während das MiniOS-Gerät angeschlossen ist.
2. Öffnen Sie das Boot-Menü der Computer-Firmware und wählen Sie dieses Gerät aus.
3. Lassen Sie den Standard-Eintrag **MiniOS starten** ausgewählt und starten Sie das System.
4. Überprüfen Sie, ob Grafik, Tastatur, Netzwerk und die benötigten Speichermedien korrekt funktionieren.

**MiniOS starten** ist der normale Standard-Bootmodus. Er verwendet eine automatische Persistenz-Auswahl: MiniOS versucht, eine kompatible Standardsitzung fortzusetzen und kann, falls keine nutzbare Sitzung existiert, eine neue anlegen, sofern geeigneter beschreibbarer Speicher verfügbar ist. Falls keine Persistenz aktiviert werden kann, arbeitet MiniOS mit einer temporären beschreibbaren Ebene weiter und meldet, dass Änderungen nicht gespeichert werden.

Das bedeutet, dass für einen normalen ersten Start keine vorherige Sitzung angelegt werden muss. Wählen Sie **Ohne Speichern starten** nur, wenn Sie bewusst einen sauberen, temporären Start ohne persistente Sitzung wünschen.

Siehe [Boot-Modi](/using-minios/Boot-Modes) für weitere Startoptionen. Wenn das Gerät nicht bootet oder wichtige Hardware nicht funktioniert, siehe [Hardware-Kompatibilität](/getting-started/Hardware-Compatibility) und [Fehlerbehebung](/maintenance-and-recovery/Troubleshooting).

## 5. Wählen Sie bei Bedarf ein anderes Sitzungsverhalten

Für den normalen portablen Einsatz verwenden Sie weiterhin die Standardeinstellung **MiniOS starten**-Eintrag. Wählen Sie nur dann einen anderen Modus, wenn Sie ein anderes Ergebnis benötigen:

| Startoption | Verwenden Sie dies, wenn | Ergebnis |
|---|---|---|
| **MiniOS starten** (Standard) | Normaler portabler Einsatz | Startet automatisch eine kompatible Standardsitzung oder erstellt eine, sofern unterstützt |
| **Neue Sitzung beginnen** | Sie einen separaten zusätzlichen Arbeitsbereich möchten | Erstellt eine zusätzliche nummerierte persistente Sitzung und lässt bestehende Sitzungen unverändert |
| **Gespeicherte Sitzung auswählen** | Sie eine der vorhandenen Arbeitsumgebungen auswählen möchten | Ermöglicht die interaktive Auswahl einer bestehenden Sitzung |
| **Ohne Speichern starten** | Sie einen sauberen temporären Start ohne Persistenz wünschen | Verwendet eine temporär beschreibbare Ebene in RAM |
| **Aus dem RAM ausführen** | Sie MiniOS für diesen Start nach RAM kopieren möchten | Der bereitgestellte Eintrag startet temporär ohne gespeicherte Sitzung. Mit einer zusätzlichen Persistenz-Anforderung können unterstützte Sitzungen separat kopiert und explizit wieder gespeichert werden; native Daten werden nicht kopiert. |

Für automatische Persistenz wird weiterhin ein geeignetes beschreibbares Speichermedium benötigt. Ein reines ISO-Abbild bereitet allein noch keinen persistenten Speicher vor. Dateibasierte Installationen, Ventoy-Layouts und Live-Installationen, die von [MiniOS-Installationsprogramm](/installing-minios/MiniOS-Installer) erstellt wurden, können beschreibbare Layouts für die persistente Nutzung von MiniOS bereitstellen. Bestehende Sitzungen lassen sich mit [Sitzungsverwaltung](/using-minios/Sessions-and-Persistence) einsehen und verwalten.

Bevor Sie sich auf die Persistenz verlassen, starten Sie einmal neu und prüfen Sie, ob MiniOS die erwartete Sitzung als aktiv anzeigt und eine Teständerung den Neustart übersteht.

## 6. MiniOS vorkonfigurieren

Die meisten MiniOS-spezifischen Konfigurationstools richten Einstellungen für einen späteren Start oder eine neue Sitzung ein, anstatt den laufenden Desktop sofort zu ändern.

Verwenden Sie **MiniOS-Konfigurator** für diese Vorkonfiguration: Gebietsschema, Zeitzone, Tastatur, Hostname, Dienste, Standardwerte für Konten, Sicherheitsrichtlinien und weitere MiniOS-Starteinstellungen. Öffnen Sie das Tool über das Anwendungsmenü oder führen Sie Folgendes aus:

```bash
minios-configurator
```

Wählen Sie unter Flux beim ersten Start im Menü **MiniOS-Konfigurator** aus oder führen Sie `fbliveapp minios-configurator` aus. Wenn das Paket fehlt, bietet der Starter an, es herunterzuladen und zu installieren. Der obige direkte Befehl funktioniert, sobald das Paket installiert ist.

Verwenden Sie für übliche Laufzeiteinstellungen wie Netzwerkverbindungen, Audio, Anzeigeeinstellungen und Anwendungseinstellungen die standardmäßigen Desktop- und Linux-Tools.
Einige Einstellungen des MiniOS-Konfigurators werden beim nächsten Start wirksam, während Konto- und Sicherheitseinstellungen möglicherweise erst beim Erstellen einer neuen Sitzung verwendet werden. Weitere Informationen finden Sie unter [MiniOS-Konfigurator](/preparing-and-customizing/Preconfiguring-MiniOS) zum genauen Verhalten.

## Nächste Schritte

Sobald MiniOS startet und den gewünschten Zustand beibehält:

- [MiniOS-Anwendungen und -Werkzeuge](/using-minios/MiniOS-Applications) — sehen Sie sich die MiniOS-spezifischen Werkzeuge im System an.
- [Netzwerkkonfiguration](/using-minios/Networking) — nutzen Sie NetworkManager wie gewohnt oder bereiten Sie eine MiniOS-Verkabelung vor.
- [MiniOS-App-Store](/using-minios/Installing-Software) — installieren Sie Anwendungen aus dem MiniOS-Katalog.
- [Modulverwaltung](/preparing-and-customizing/Managing-Modules) — prüfen und verwalten Sie MiniOS-Module.
- [Backup und Wiederherstellung](/maintenance-and-recovery/Backing-Up-MiniOS) — schützen Sie ein System, das Sie weiterverwenden möchten.
