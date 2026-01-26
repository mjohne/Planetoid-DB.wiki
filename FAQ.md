# Allgemeine Fragen
## Was ist Planetoid-DB?

Planetoid-DB ist eine Windows-Desktopanwendung zur **Anzeige und Analyse der MPCORB-Datenbank** des Minor Planet Center. Sie ermöglicht das komfortable Durchsuchen und Betrachten von Bahndaten und Eigenschaften von Kleinplaneten (Asteroiden).

## Ist Planetoid-DB eine echte Datenbank?

Nein. Planetoid-DB ist **kein Datenbankmanagementsystem** (wie z. B. MySQL oder SQLite), sondern ein **Viewer/Analyzer** für die Textdatei _MPCORB.DAT._

## Für wen ist die Software gedacht?

- Amateur-Astronomen
- Astronomie-Interessierte
- Studierende
- Entwickler oder Analysten, die MPCORB-Daten untersuchen möchten
- Nutzer, die ohne Programmierung auf MPC-Daten zugreifen wollen

# Installation & Start
## Muss ich die Software installieren?

In der Regel nicht. Planetoid-DB wird als **portable Windows-Anwendung** bereitgestellt. Jedoch muss die aktuelle **.NET-Laufzeit** installiert sein.

## Die Anwendung startet nicht – was tun?

Prüfen Sie:
- Ob die richtige Windows-Version verwendet wird
- Ob die benötigte .NET-Runtime installiert ist
- Ob beim Start eine Fehlermeldung angezeigt wird (z. B. fehlende DLL)

# Daten & Quellen
## Woher bekomme ich die MPCORB.DAT?

Die Datei wird vom **Minor Planet Center (MPC)** bereitgestellt. Sie enthält die offiziellen Orbitdaten für Kleinplaneten und wird regelmäßig aktualisiert.

## Wie aktuell sind die Daten?

Planetoid-DB verwendet **ausschließlich die von Ihnen geladene Datei**. Die Aktualität hängt davon ab, wann Sie die MPCORB.DAT zuletzt heruntergeladen haben.

## Werden Daten im Internet nachgeladen?

Nein. Planetoid-DB arbeitet **vollständig offline**.

# Bedienung
## Wie lade ich Daten in Planetoid-DB?

Über das Menü **Datei → MPCORB laden** (oder entsprechende Schaltfläche) und Auswahl der Datei _MPCORB.DAT_.

## Warum dauert das Einlesen so lange?

Die MPCORB-Datei kann **hunderttausende Einträge** enthalten. Das Parsen und Aufbereiten der Daten benötigt entsprechend Zeit – abhängig von Rechnerleistung und Dateigröße.

## Kann ich nach bestimmten Asteroiden suchen?

Ja. Sie können:
- nach Nummer
- nach Name
- nach Bezeichnung

suchen und die Ergebnisliste sortieren.

## Kann ich die Daten bearbeiten oder speichern?

Nein. Planetoid-DB ist primär ein **Lese- und Analysewerkzeug**. Änderungen an Objekten sind nicht vorgesehen.

# Darstellung & Inhalte
## Welche Informationen zeigt ein Objekt?

Typischerweise:
- Nummer / Bezeichnung
- Name (falls vorhanden)
- Absolute Helligkeit (H)
- Bahnelemente (a, e, i, Ω, ω, M)
- Beobachtungsdaten

## Werden Bahnen grafisch dargestellt?

Nein. Planetoid-DB bietet keine noch **2D- oder 3D-Orbitvisualisierung**. Die Darstellung ist tabellarisch bzw. textuell.

# Leistung & Grenzen
## Wie viele Objekte kann Planetoid-DB verarbeiten?

Alle in der MPCORB-Datei enthaltenen Objekte. Die praktische Grenze hängt von Arbeitsspeicher und Systemleistung ab.

## Kann ich mehrere MPCORB-Dateien gleichzeitig laden?

Nein. Pro Sitzung kann eine MPCORB-Datei geladen werden.

## Kann ich die Daten exportieren?

Derzeit ist kein allgemeiner Export (CSV, SQL etc.) vorgesehen. Die Software dient primär der Anzeige.

# Fehler & Probleme
## Die Liste ist leer – warum?

Mögliche Ursachen:
- MPCORB-Datei wurde nicht korrekt geladen
- Datei ist beschädigt oder unvollständig
- Falsche Datei ausgewählt

## Gibt es Log-Dateien?
Ja. Planetoid-DB nutzt NLog. Log-Dateien können bei der Fehlersuche helfen und befinden sich im Anwendungsverzeichnis oder einem konfigurierten Log-Ordner.

# Entwicklung & Support
## Ist Planetoid-DB Open Source?

Ja. Das Projekt steht unter der **GPL-3.0-Lizenz** und ist öffentlich auf GitHub verfügbar.

## Kann ich Fehler melden oder Funktionen vorschlagen?

Ja. Nutzen Sie dazu die **Issues-Funktion** im GitHub-Repository.

## Wird die Software weiterentwickelt?

Das Projekt wird aktiv gepflegt und erweitert, abhängig von Zeit und Interesse des Autors.

# Sonstiges
## Ist Planetoid-DB für wissenschaftliche Veröffentlichungen geeignet?

Die Daten stammen aus einer offiziellen Quelle (MPC). Für Veröffentlichungen sollten jedoch **immer die Originaldaten und deren Zitierregeln** berücksichtigt werden.