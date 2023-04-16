**Inhaltsverzeichnis**

* [Grundlagen](#grundlagen)
* [Projektordnerstruktur](#projektordnerstruktur)
* [Vorkonfigurierte Befehle](#vorkonfigurierte-befehle)
  * [Diplomanden](#diplomanden)
  * [Betreuer](#betreuer)
  * [Partnerunternehmen](#partnerunternehmen)
  * [Deckblatt](#deckblatt)
  * [Eidesstattliche Erklärung](#eidesstattliche-erklärung)
  * [Inhaltsverzeichnis](#inhaltsverzeichnis)
  * [Literaturverzeichnis](#literaturverzeichnis)
  * [Abbildungsverzeichnis](#abbildungsverzeichnis)
  * [Tabellenverzeichnis](#tabellenverzeichnis)
  * [Abkürzungsverzeichnis _(Acronyme)_](#abkürzungsverzeichnis)
  * [Anhang _(Appendix)_](#anhang)
  * [Änderungsverlauf](#änderungsverlauf)
  * [Vollständiger Änderungsverlauf](#vollständiger-änderungsverlauf)

# Grundlagen

Da diese Vorlage auf der HTL Weiz-Vorlage _([hampoelz/HTL_LaTeX-Template](https://github.com/hampoelz/HTL_LaTeX-Template/wiki))_ basiert und nur einige Befehle für Diplomarbeiten hinzufügt, wird vorausgesetzt, dass Sie bereits mit den Grundlagen der HTL Weiz-Vorlage vertraut sind. Auf dieser Seite werden nur die hinzugefügten Befehle dokumentiert. Die grundlegende Dokumentation der HTL Weiz-Vorlage finden Sie unter [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung).

# Projektordnerstruktur

Die Vorlage verwendet eine gängige Ordnerstruktur, um auch größere Dokumente übersichtlich zu halten. Es wird daher empfohlen, sich an diese Ordnerstruktur zu halten. Dies ist jedoch nicht unbedingt erforderlich. In der folgenden Übersicht sind nur die Ordner und Dateien aufgeführt, welche in dieser Vorlage hinzugefügt wurden. Eine Auflistung und Beschreibung der übrigen Ordner und Dateien ist in der HTL-Vorlage zu finden: [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#projektordnerstruktur)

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

Fügen Sie einen Diplomanden zu Ihrer Arbeit hinzu. Die angegebene Person wird automatisch auf dem [Deckblatt](#deckblatt) und in der [eidesstattlichen Erklärung](#eidesstattliche-erklärung) angezeigt. Sie können diesen Befehl mehrmals verwenden, um weitere Diplomanden hinzuzufügen.

Dieser Befehl ist erforderlich, wenn Sie das automatisch generierte Deckblatt oder die eidesstattliche Erklärung verwenden.

**Verwendung:** `\Diplomand{<Name>}`

## Betreuer

Fügen Sie einen Betreuer zu Ihrer Arbeit hinzu. Die angegebene Person wird automatisch auf dem [Deckblatt](#deckblatt) angezeigt. Sie können diesen Befehl mehrmals verwenden, um weitere Betreuer hinzuzufügen.

Dieser Befehl ist erforderlich, wenn Sie das automatisch generierte Deckblatt verwenden.

**Verwendung:** `\Betreuer{<Name>}`

## Partnerunternehmen

Fügen Sie ein Partnerunternehmen mit Betreuern aus dieser Firma zu Ihrer Arbeit hinzu. Die angegebene Firma und Personen werden automatisch auf dem [Deckblatt](#deckblatt) angezeigt. Sie können diese Befehle mehrmals verwenden, um weitere Firmen und Firmen-Betreuer hinzuzufügen.

Diese Befehle sind optional. Wenn Sie sie nicht verwenden, wird der entsprechende Bereich auf dem Deckblatt ausgeblendet.

- **Partnerunternehmen hinzufügen:** `\PartnerFirma{<Name>}`
- **Betreuer aus dem Partnerunternehmen hinzufügen:** `\PartnerFirmaBetreuer{<Funktion>}{<Name>}`

Um eine Firma "Firma 1" mit dem Betreuer "Person 1" und der Ansprechperson "Person 2" hinzuzufügen, können Sie die Befehle wie folgt verwenden:

```tex
\PartnerFirma{Firma 1}
\PartnerFirmaBetreuer{Betreuer}{Person 1}
\PartnerFirmaBetreuer{Ansprechperson}{Person 2}
```

## Deckblatt

Ein automatisch erstelltes Deckblatt wird an der Stelle des Befehls eingefügt. Das Deckblatt enthält den Titel Ihrer Arbeit, die angegebenen [Diplomanden](#diplomanden) sowie [Betreuer](#betreuer). Wenn Sie [Partnerunternehmen](#partner) angegeben haben, werden diese ebenfalls angezeigt, einschließlich der Betreuer und ihrer Funktion.

Optional kann ein benutzerdefiniertes Logo mit dem Befehl `\DeckblattBild{<Pfad zum Bild>}` angezeigt werden. Standardmäßig wird das Logo der HTL Weiz Emily angezeigt. Wenn Sie kein Logo benötigen, entfernen Sie den Befehl.

**Verwendung:** `\printDeckblatt`

> _Definieren Sie Diplomanden, Betreuer sowie optional Partnerunternehmen und Logo bevor Sie das Deckblatt einfügen._

Ein Beispiel für das Deckblatt finden Sie in der Test-PDF [HTL_Thesis-Template.pdf](https://github.com/hampoelz/HTL_Thesis-Template/releases/download/build/HTL_Thesis-Template.pdf).

## Eidesstattliche Erklärung

An der Stelle des Befehls wird eine automatisch generierte eidesstattliche Erklärung eingefügt. Die Seite enthält eine eidesstattliche Erklärung und eine Liste der zu unterzeichnenden Diplomanden.

**Verwendung:** `\printEidesstatt`

> _Definieren Sie Diplomanden bevor Sie die eidesstattliche Erklärung einfügen._

Ein Beispiel für die Eidesstattliche Erklärung finden Sie in der Test-PDF [HTL_Thesis-Template.pdf](https://github.com/hampoelz/HTL_Thesis-Template/releases/download/build/HTL_Thesis-Template.pdf).

## Inhaltsverzeichnis

Fügen Sie ein automatisch erstelltes Inhaltsverzeichnis ein.

**Verwendung:** `\printInhaltsverzeichnis`

Ein Beispiel für das Inhaltsverzeichnis finden Sie in der Test-PDF [HTL_Thesis-Template.pdf](https://github.com/hampoelz/HTL_Thesis-Template/releases/download/build/HTL_Thesis-Template.pdf).

## Literaturverzeichnis

Fügen Sie ein Literaturverzeichnis ein, welches alle Ihre Quellen auflistet und entsprechend formatiert.

**Verwendung:** `\printLiteratur`

Sie können Ihre Quellen zur Datei `references.bib` hinzufügen. Die Datei enthält bereits Beispiele, wie man ein Buch oder einen Wikipedia-Artikel als Quelle hinzufügt. Um ein Beispiel auszukommentieren, fügen Sie ein `@` am Anfang der Quelle ein.

Um Ihnen den Einstieg zu erleichtern, sind hier ein paar nützliche Bibtex-Befehle aufgelistet:

- `\cite{<cite_key>}`: Fügen Sie einen Verweis auf die angegebene Quelle ein. Dabei ist <cite_key> der Name Ihrer Quelle, den Sie in der Datei references.bib angegeben haben.
- `\cite[<Seite>]{<cite_key>}`: Fügen Sie einen Verweis auf die angegebene Quelle ein und verweisen Sie auf eine bestimmte Seite.

Nützliche Links:

- Bibtex-Wiki: https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management#BibTeX
- Verwendung von Bibtex: http://mirrors.ctan.org/biblio/bibtex/base/btxdoc.pdf

## Abbildungsverzeichnis

Fügen Sie ein Abbildungsverzeichnis ein, welches alle beschrifteten Abbildungen auflistet. 

**Verwendung:** `\printAbbildungen`

## Tabellenverzeichnis

Fügen Sie ein Tabellenverzeichnis ein, welches alle beschrifteten Tabellen auflistet. 

**Verwendung:** `\printTabellen`

## Abkürzungsverzeichnis

Fügen Sie ein Abkürzungsverzeichnis ein, welches alle verwendeten Abkürzungen auflistet.

**Verwendung:** `\printAkronyme`

Sie können Ihre Abkürzungen zur Datei `acronyms.tex` hinzufügen. Die Datei enthält bereits ein Beispiel. Um das Beispiel auszukommentieren, entfernen Sie das `%` am Anfang der entsprechenden Zeile.

Um festgelegte Abkürzungen im Text anzuzeigen, verwenden Sie den Befehl `\ac{<Kürzel>}`. Damit wird sicher gestellt, dass alle im Text verwendeten Abkürzungen mindestens einmal vollständig ausgeschrieben werden.

Nützliche Links:

- LaTeX Abkürzungsverzeichnis: https://de.wikibooks.org/wiki/LaTeX-Wörterbuch:_Abkürzungsverzeichnis
- Verwendung von Acronym: http://mirrors.ctan.org/macros/latex/contrib/acronym/acronym.pdf

## Anhang

Fügen Sie einen Abschnitt für Anhänge ein, in dem Sie zusätzliche Informationen wie Forschungsergebnisse, Datenauswertungen, Protokolle, umfangreiche Statistiken, E-Mails und Kopien von Briefen oder Formularen unterbringen können.

**Verwendung:** `\printAppendix`

Kennzeichnen Sie einen Abschnitt als Anhang, indem Sie diesen in die Datei `appendix.tex` schreiben. Ein Abschnitt bzw. Anhang wird wie üblich mit dem Befehl `\section{<Name des Anhangs>}` gekennzeichnet. Diese Abschnitte werden dann jedoch anstatt mit Ziffern mit Großbuchstaben nummeriert. Für Unterabschnitte wird nach wie vor der "subsection" Befehl verwendet. Unterabschnitte werden mit Römischen Ziffern nummeriert.

Auf einen Anhang können Sie genauso verweisen wie auf jedes andere Kapitel oder Objekt. Sie müssen lediglich mit `\label{<Name>}` einen Anker setzen und können dann mit `\ref{<Name>}` auf den Anhang verweisen.

Die Seitenbeschriftung erfolgt entsprechend der Nummerierung der Anhänge. Das bedeutet, wenn Sie einen Anhang "A" einfügen, der 5 Seiten umfasst, werden die entsprechenden Seiten mit "A.1" bis "A.5" beschriftet. Ein Anhang "B" wird entsprechend mit "B.1" bis "B.x" beschriftet. Nach dem Abschnitt für Anhänge ist die Seitennummerierung deaktiviert. Vergewissern Sie sich daher, dass dieser Abschnitt erst unmittelbar am Ende Ihres Dokuments eingefügt wird und dass alle nachfolgenden Seiten nicht mehr nummeriert werden.

Im Inhaltsverzeichnis würde dieser Bereich beispielsweise wie folgt aussehen:

![appendix](https://user-images.githubusercontent.com/28979769/228353753-dd0c7986-2fe2-4be4-901c-cfffb1eecfa0.png)

## Änderungsverlauf

Fügen Sie eine Zeitleiste ein, welche die letzten 5 Änderungen aus dem Git-Änderungsverlauf des Dokuments visualisiert. Die Vorlage fügt den Änderungsverlauf bereits standardmäßig in die Datei `02_Vorbemerkung.tex` ein.

**Verwendung:** `\printChangelog`

Weitere Informationen finden Sie in der HTL-Vorlage: [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#git-versionsverlauf](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#git-versionsverlauf)

## Vollständiger Änderungsverlauf

Fügen Sie eine Tabelle ein, welche die Änderungen aus dem Git-Änderungsverlauf des Dokuments visualisiert. Da diese Historie sehr lang werden kann, empfiehlt es sich, den kompletten Änderungsverlauf erst am Ende des Dokuments einzufügen.

**Verwendung:** `\printFullChangelog`

Weitere Informationen finden Sie in der HTL-Vorlage: [hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#git-versionsverlauf](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung#git-versionsverlauf)