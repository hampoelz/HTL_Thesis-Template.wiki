_Eine ausführliche Dokumentation finden Sie im [hampoelz/HTL_LaTeX-Template](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung) Repository._

**Inhaltsverzeichnis**

* [Grundlagen](#grundlagen)
* [Projektordnerstruktur](#projektordnerstruktur)
* [Vorkonfigurierte Befehle](#vorkonfigurierte-befehle)
  * [Diplomanden](#diplomanden)
  * [Betreuer](#betreuer)
  * [Partner](#partner)
  * [Deckblatt](#deckblatt)
  * [Eidesstattliche Erklärung]()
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

## Diplomanden

Fügen Sie einen Diplomanden zu Ihrer Arbeit hinzu. Die angegebene Person wird automatisch auf dem Deckblatt und in der eidesstattlichen Erklärung angezeigt. Sie können diesen Befehl mehrmals verwenden, um weitere Diplomanden hinzuzufügen.

Dieser Befehl ist erforderlich, wenn Sie das automatisch generierte Deckblatt oder die eidesstattliche Erklärung verwenden.

**Verwendung:** `\Diplomand{<Name>}`

## Betreuer

Fügen Sie einen Betreuer zu Ihrer Arbeit hinzu. Die angegebene Person wird automatisch auf dem Deckblatt angezeigt. Sie können diesen Befehl mehrmals verwenden, um weitere Betreuer hinzuzufügen.

Dieser Befehl ist erforderlich, wenn Sie das automatisch generierte Deckblatt verwenden.

**Verwendung:** `\Betreuer{<Name>}`

## Partner

Fügen Sie ein Partnerunternehmen mit Betreuern aus dieser Firma zu Ihrer Arbeit hinzu. Die angegebene Firma und Personen werden automatisch auf dem Deckblatt angezeigt. Sie können diese Befehle mehrmals verwenden, um weitere Firmen und Firmen-Betreuer hinzuzufügen.

Diese Befehle sind optional. Wenn Sie sie nicht verwenden, wird der Unternehmensbereich auf dem Deckblatt ausgeblendet.

- **Partnerunternehmen hinzufügen:** `\PartnerFirma{<Name>}`
- **Betreuer aus dem Partnerunternehmen hinzufügen:** `\PartnerFirmaBetreuer{<Funktion>}{<Name>}`

Um eine Firma "Firma 1" mit dem Betreuer "Person 1" und der Ansprechperson "Person 2" hinzuzufügen, können Sie die Befehle wie folgt verwenden:

```tex
\PartnerFirma{Firma 1}
\PartnerFirmaBetreuer{Betreuer}{Person 1}
\PartnerFirmaBetreuer{Ansprechperson}{Person 2}
```

## Deckblatt

Ein automatisch Erstelltes Deckblatt wird an der stelle des Befehls eingefügt. Das Deckblatt enthält den Titel Ihrer Arbeit, die angegebenen [Diplomanden](#diplomanden) sowie [Betreuer](#betreuer). Wenn Sie [Partnerunternehmen](#partner) angegeben haben, werden diese ebenfalls angezeigt, einschließlich der Betreuer und ihrer Funktion.

Optional kann ein benutzerdefiniertes Logo mit dem Befehl `\DeckblattBild{<Pfad zum Bild>}` angezeigt werden. Standardmäßig wird das Logo der HTL Weiz Emily angezeigt. Wenn Sie kein Logo benötigen, entfernen Sie den Befehl.

**Verwendung:** `\printDeckblatt`

> Hinweis: Definieren Sie Diplomanden, Betreuer sowie optional Partnerunternehmen und Logo bevor Sie das Deckblatt einfügen.

