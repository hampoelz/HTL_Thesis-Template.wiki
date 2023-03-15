_Eine ausführliche Dokumentation finden Sie im [hampoelz/HTL_LaTeX-Template](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung) Repository._

**Inhaltsverzeichnis**

* [Grundlagen](#grundlagen)
* [Projektordnerstruktur](#projektordnerstruktur)
* [Vorkonfigurierte Befehle](#vorkonfigurierte-befehle)
  * Diplomanden
  * Betreuer
  * Partner
  * Deckblatt
  * Eidesstattliche Erklärung
  * Inhaltsverzeichnis
  * Literaturverzeichnis
  * Abbildungsverzeichnis
  * Tabellenverzeichnis
  * Abkürzungsverzeichnis
  * Änderungsverlauf
  * Vollständiger Änderungsverlauf

> ⚠ Work in Progress ⚠ ... further information will be available soon

# Grundlagen

Da diese Vorlage auf der HTL Weiz-Vorlage _([hampoelz/HTL_LaTeX-Template](https://github.com/hampoelz/HTL_LaTeX-Template))_ basiert und nur einige Befehle für Diplomarbeiten hinzufügt, wird vorausgesetzt, dass Sie bereits mit den Grundlagen der HTL Weiz-Vorlage vertraut sind. Auf dieser Seite werden nur die hinzugefügten Befehle dokumentiert. Die grundlegende Dokumentation der HTL Weiz-Vorlage finden Sie unter [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung).

# Projektordnerstruktur

Die Vorlage verwendet eine gängige Ordnerstruktur, um auch größere Dokumente übersichtlich zu halten. Es wird daher empfohlen, sich an diese Ordnerstruktur zu halten. Dies ist jedoch nicht unbedingt erforderlich. In der folgenden Übersicht sind nur die Ordner und Dateien aufgeführt, die in dieser Vorlage hinzugefügt wurden. Eine Auflistung und Beschreibung der übrigen Ordner und Dateien ist in der HTL-Vorlage zu finden: [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur)

```
LaTeX-Document/
 +-- src/
 |   +-- 00_Grundlagen/
 |       +-- 01_Kurzbeschreibung.tex   # Datei für die Kurzbeschreibung/Abstract der Diplomarbeit
 |       +-- 02_Vorbemerkung.tex       # Datei für das Vorwort der Diplomarbeit und automatischer Änderungsverlauf
 |   +-- ...
 +-- styles/
 |   +-- pages/                        # Ordner für Stildateien zur Seitengenerierungen
 |       +-- deckblatt.tex             # Stildatei für die Generierung des Deckblatts
 |       +-- eidesstatt.tex            # Stildatei für die Generierung der Eidesstattliche Erklärung
 |   +-- htbla-thesis.sty              # Datei für Vorkonfigurierte Befehle für Diplomarbeiten
 |   +-- ...
 +-- tests/
 +-- ...
 +-- acronyms.tex                      # Datei für Abkürzungen
 +-- references.bib                    # Datei für Bibtex-Referenzen
```

# Vorkonfigurierte Befehle