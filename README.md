# LernWelt

Eine eigenständige, responsive Lernplattform als statische HTML-Anwendung. Der Schwerpunkt liegt auf einer freundlichen, hellen Low-Poly-inspirierten Lernwelt und auf selbstständigem Üben.

## Start

Die App benötigt weder Node.js noch einen Build-Schritt. Öffne `index.html` lokal im Browser oder veröffentliche das Repository als statische Website.

## Enthaltene Funktionen

- Lernprofil mit Bundesland, typischen Schularten/Bildungsgängen und Jahrgang 1–13
- Fachkatalog mit 23 Fächern aus Sprachen, MINT, Gesellschaft, Kreativ- und Alltagsfächern
- Such- und Gruppenfilter
- Themenübersichten mit Lernziel, Erklärung, Beispiel, Merksatz, Suchfeld und Filtern nach Lernbereich sowie Lernstufe
- Drei-Fragen-Wissens-Checks mit sofortigem Feedback
- Wochen-Lernplan
- Lokales Fehlerheft und Merkkarten
- XP, abgeschlossene Quizze, Lerntage und Meilensteine
- Abenteuer-Missionen, XP-Ränge und tägliche Lernimpulse
- Lehrplan-Kompass: Bundesland, Schulart, Jahrgang und Fach auswählen; alle vorhandenen Lernmodule mit Themenfeld und Landesportal anzeigen
- Strukturierte Zuordnung aller 23 Fächer und 39 vorhandenen Themen zu den 16 Landesportalen (`curriculum-map.json`)
- Quellenübersicht mit Links zu den offiziellen Lehrplanportalen der 16 Länder
- Responsive Darstellung, Tastaturbedienung und Reduced-Motion-Unterstützung

## Daten und Datenschutz

Lernprofil, Lernplan und Fortschritt werden ausschließlich im `localStorage` des jeweiligen Browsers gespeichert. Es gibt in dieser Version keine Anmeldung, keinen Server, keine Datenbank und keine geräteübergreifende Synchronisierung. Das Löschen der Browserdaten kann den lokalen Fortschritt entfernen.

## Lehrplanstatus – bitte beachten

Die KMK-Übersicht der Länderportale wurde als Quelle verwendet (Stand der KMK-Seite: Oktober 2026). Die Links der 16 Landesportale sind in `curriculum-sources.json` dokumentiert und anhand der offiziellen KMK-Übersicht gegengeprüft.

**Ein verlinktes Landesportal ist noch keine vollständige Lehrplan-Zuordnung.** `curriculum-map.json` ordnet alle 23 Fächer und 39 vorhandenen Themen jedem offiziellen Länderportal zu und erfasst die internen Themenfelder. Das ist eine nachvollziehbare Recherche-Zuordnung, aber noch keine fachlich bestätigte Übereinstimmung mit den konkreten Kompetenzformulierungen. Die Lernmodule sind selbst verfasste Grundlagen-Lernhilfen. Sie sind noch nicht für jede Kombination aus Bundesland, Schulart/Bildungsgang, Jahrgang, Fach und Kompetenzbereich anhand des jeweils gültigen Originaldokuments verifiziert. Der Lehrplan-Kompass zeigt diese offenen Prüfungen ausdrücklich an. Die App kennzeichnet diesen Status sichtbar.

Für eine verifizierte Zuordnung muss pro Lernmodul mindestens gespeichert werden:
- Bundesland und zuständige Quelle
- Originaldokument-Titel und Original-URL
- Fach und Schulart/Bildungsgang
- Jahrgangsstufe bzw. Kurs-/Niveaustufe
- Kompetenzbereich und konkreter Inhaltsbezug
- Versionsstand, Gültig-ab/-bis bzw. Übergangsregelung
- Datum der Prüfung und Prüfstatus

Die Länder unterscheiden sich bei Schularten, Stufen und Fachangeboten. Die in der Profil-Auswahl angebotenen Schularten sind deshalb Orientierungshilfen und keine vollständige amtliche Schulsystem-Taxonomie.

## Veröffentlichung auf Render

Render-Konfiguration für eine Static Site:
- Repository: `umbreon-exe/LernWelt`
- Branch: `main`
- Build Command: leer
- Publish Directory: `.`
- Start Command: nicht erforderlich

## Projektstruktur

```
.
├── index.html
├── README.md
└── curriculum-sources.json
```


## Größeres Deutsch-Angebot und Lehrplan-Kompass

- Der Deutsch-Katalog enthält jetzt mehr als 60 kleinschrittige Lernmodule in Grammatik, Rechtschreibung, Zeichensetzung, Schreiben, Lesen, Literatur, Sprechen und Medien.
- Jedes Modul enthält eine Erklärung, ein Beispiel, einen Merksatz sowie einen passenden Wissens-Check.
- Die Themen können innerhalb eines Faches durchsucht und nach Lernbereich sowie grober Lernstufen-Orientierung gefiltert werden.
- Offizielle Referenzen sind ergänzt: KMK-Bildungsstandards für Primarbereich, ESA/MSA und Allgemeine Hochschulreife sowie ein konkreter LehrplanPLUS-Fachlehrplan-Einstieg für Bayern/Realschule/Deutsch.
- Alle 16 Landesportale und die bisherigen Schulart-Auswahllisten bleiben verfügbar.

**Wichtig zur Genauigkeit:** Die KMK-Standards sind gemeinsame Kompetenzrahmen und ersetzen nicht den einzelnen Landeslehrplan. Die Deutsch-Themenstufen sind eine redaktionelle Lernorientierung. Eine vollständige Verknüpfung jedes Moduls mit Originaldokument, Schulart, Jahrgang, Kompetenzreferenz und Gültigkeitsstand für sämtliche 16 Länder ist noch nicht abgeschlossen. Nicht geprüfte Zuordnungen bleiben ausdrücklich als offen markiert.


## Weitere Fächer

- 22 weitere Fächer wurden um je drei fachbezogene Lernmodule mit Erklärung, Beispiel, Merksatz und Wissens-Check erweitert.
- Das sind zusätzliche Lernangebote, keine Behauptung, dass jeder einzelne Inhalt bereits einem amtlichen Landeslehrplan zugeordnet wurde.
- Im Kompass sind die offiziellen Landesportale der 16 Länder weiterhin getrennt von redaktionellen LernWelt-Inhalten ausgewiesen.


## Schulartspezifische Lehrplanprofile

- Neu: separate, quellenbasierte Lehrplanprofile für **Bayern – Englisch – Klasse 5** in Mittelschule (Regelklasse), Realschule und Gymnasium.
- Die offiziellen Einzelthemen sind nach Kompetenzbereichen gegliedert und im Lehrplan-Kompass nach Bundesland, Schulart, Klasse und Fach getrennt aufrufbar.
- Die Auswahl einer anderen Schulart zeigt ausdrücklich „Originalprüfung offen“, statt Inhalte der Mittelschule oder des Gymnasiums zu vermischen.
- Die allgemeine Lernmodul-Bibliothek mit 166 redaktionellen Lernmodulen bleibt ein zusätzliches Übungsangebot. Sie ist nicht gleichbedeutend mit einer vollständigen amtlichen Lehrplanabdeckung.
- Für weitere Länder, Fächer und Jahrgänge müssen die jeweiligen Originaldokumente einzeln ausgewertet werden. Diese Zuordnung ist noch nicht fertig und wird nicht als abgeschlossen ausgegeben.

## Antwortprüfung in Quizzen

- Die Quiz-Auswertung vergleicht die ausgewählte Antwort mit dem hinterlegten Lösungsschlüssel und gibt die richtige Lösung mit Erklärung aus.
- Die Antwortprüfung ist regelbasiert und nachvollziehbar. **Sie ist keine generative KI** und bewertet keine beliebig formulierten Freitexte semantisch.
- Ein Länderkürzel oder Schulartprofil wird nicht automatisch als Ersatz für einen anderen Lehrplan verwendet.


## Quellenregister der amtlichen Lehrpläne (Recherche-Stand 03.12.2026)

- Neu: `curriculum-inventory.json` dokumentiert offizielle Lehrplan-/Bildungsplan-Portale und geprüfte Unterseiten aller **16 Bundesländer**.
- Die Recherche erfasst je Land die verfügbaren Einstiegsseiten, zentrale Schulformen/Bildungsgänge sowie Hinweise auf Gültigkeit und Übergangsregelungen für das Schuljahr 2026/27.
- Die Quellenkarten auf der Website verlinken jetzt zusätzlich auf recherchierte offizielle Unterseiten, etwa Primarstufe, Sekundarstufe I/II und ausgewählte Schulform-Dokumentationen.
- **Abgrenzung:** Das Register ist noch keine vollständige Auswertung jedes einzelnen Fachdokuments. Eine Lehrplan-Zuordnung bleibt solange offen, bis Originaldokument, Fach, Schulform/Bildungsgang, Jahrgang bzw. Stufenband, Niveau und Gültigkeit geprüft wurden. Es erfolgt keine Übernahme aus einer anderen Schulform oder Klasse.
- Lehrpläne können als jahrgangsübergreifende Bänder, Doppeljahrgangsstufen, Kursniveaus oder Kompetenzstufen organisiert sein. LernWelt muss diese Originalstruktur bewahren.


## Geprüfte Original-Lehrplandokumente

Die Datei `curriculum-documents.json` enthält den ersten fachlich geprüften Dokumentenbestand mit Original-PDFs/HTML-Seiten, Gültigkeitsständen, Schulformen, Jahrgangsbändern und extrahierten Inhaltsbereichen. Der aktuelle Stand umfasst 27 Dokument- und Begleitmaterialeinträge aus 16 Bundesländern, darunter auch ein offiziell gekennzeichnetes Begleitmaterial für Thüringen. Die Einträge sind absichtlich unterschiedlich detailliert: Inhalte werden nur dann als extrahiert markiert, wenn die Originalquelle tatsächlich geprüft wurde. Die Sammlung ist noch nicht vollständig für alle 16 Länder.


## Schulartspezifische Lernmodule – Stand 03.12.2026

- Das exakte Profil **Bayern · Realschule · Klasse 5 · Mathematik** ist ergänzt. Es folgt den sechs offiziellen Lernbereichen des LehrplanPLUS-Fachlehrplans und enthält sieben interaktive Lernmodule mit Lernzielen, Erklärungen, Schritt-für-Schritt-Beispielen und je drei Aufgaben mit direktem Feedback.
- Die Aufgabenfortschritte werden lokal gespeichert. Das Profil erscheint nur bei exakt passender Auswahl von Bayern, Realschule, Klasse 5 und Mathematik.
- Das Quellenregister wurde um konkrete Fachlehrplan-Fundstellen aus Baden-Württemberg, Bayern, Hessen, Mecklenburg-Vorpommern, Niedersachsen, Nordrhein-Westfalen, Saarland und Schleswig-Holstein erweitert. Die bisherigen Einträge aus Bremen, Hamburg und Sachsen bleiben erhalten.
- **Abdeckung:** Das Dokumentenregister enthält jetzt 27 Dokument- und Begleitmaterialeinträge aus 16 Bundesländern. Die offiziellen Portale aller 16 Länder sind registriert; für Thüringen ist eine amtliche Handreichung zum Lehrplan registriert, der Primärplan muss noch separat importiert werden. Sachsen-Anhalt hat nun den gültigen Grundschul-Fachlehrplan Mathematik (Stand 01.08.2026); weitere Schulformen bleiben offen. Bei mehreren Einträgen wurde bislang nur die offizielle Dokumentseite und ihre Gültigkeits-/Stufeninformation geprüft; sie sind noch keine vollständig extrahierten Lernmodule.
- Die vollständige Zuordnung aller Klassen, Schulformen und Fächer aller 16 Länder ist weiterhin nicht abgeschlossen. Ungeprüfte Inhalte werden nicht als amtlich passgenau ausgegeben. Die restlichen Länder und Profile werden erst nach Prüfung ihrer eigenen Originalpläne ergänzt.
- Die strukturierten Profile liegen in `school-curricula.json`; `school-curricula.js` stellt sie der statischen Website bereit.


- Ergänzt: Fachteil C Mathematik (2023) für Berlin und Brandenburg mit getrennten Einführungsdaten je Land sowie Teilrahmenplan Mathematik (Grundschule 1–4) für Rheinland-Pfalz.
- Sachsen-Anhalt: gültiger Grundschul-Fachlehrplan Mathematik ab 01.08.2026 ist erfasst; andere Schulformen bleiben offen. Thüringen: amtliche Handreichung 5/6 ist als Begleitmaterial registriert, nicht als Primär-Fachplan.


### Weitere Primärpläne und Lernmodule (Recherche-Stand 03.12.2026)

- **Sachsen-Anhalt · Grundschule · Mathematik · Schuljahrgänge 3/4:** Der gültige Fachlehrplan mit Stand 01.08.2026 ist als offizielles PDF hinterlegt. Die amtliche Struktur mit fünf Inhaltsbereichen und dem Doppeljahrgang 3/4 bleibt erhalten. Dazu gibt es sechs selbst verfasste Lernmodule mit Erklärungen, Schritt-für-Schritt-Beispielen und 18 Aufgaben mit direktem Feedback.
- Die Website unterstützt jetzt echte **Jahrgangsbänder**: Ein Profil für Schuljahrgänge 3/4 kann nach Auswahl von Klasse 3 oder 4 erscheinen, ohne einen gemeinsamen Lehrplan künstlich in zwei verschiedene offizielle Pläne aufzuteilen.
- **Thüringen:** Eine offizielle Handreichung zum neuen Mathematik-Lehrplan für 5/6 (Stand 19.09.2025) ist aufgenommen. Sie ist ausdrücklich Begleitmaterial/Stoffverteilungsplan, kein Ersatz für den vollständigen Primär-Fachplan.
- **Nordrhein-Westfalen:** Der ältere Realschul-Mathematiklink aus 2004 wurde entfernt. Der aktuelle Erlass Heft 3302 ist über BASS belegt und gilt seit 01.08.2022 beginnend mit Klasse 5; der direkte PDF-Link des vollständigen Mathematikplans bleibt noch offen. Deshalb wurden aus der alten Version keine Lernmodule übernommen.
- Die 16 Länderportale sind vollständig als Recherche-Einstieg erfasst. Eine vollständige Zuordnung aller Schulformen, Jahrgänge und Fächer ist noch nicht abgeschlossen.


- Insgesamt sind jetzt 13 interaktive Lernmodule mit 39 Aufgaben und unmittelbarem Feedback in zwei verifizierten Mathematik-Lehrplanprofilen enthalten (Bayern Realschule Klasse 5 sowie Sachsen-Anhalt Grundschule Schuljahrgänge 3/4).


## Saarland – Mathematik im G9 (Stand 03.12.2026)

- **Saarland · Gymnasium G9 · Klassenstufen 5–6 · Mathematik:** Der gemeinsame amtliche Lehrplan von Juli 2023 ist als 63-seitiges Originaldokument erfasst. Er enthält elf Themenfelder. Die Gewichtungsangaben sind Prozent-Richtwerte für die gesamte Unterrichtszeit der beiden Schuljahre und werden nicht als Gewichtung einer einzelnen Klasse missverstanden.
- LernWelt bildet die elf Themenfelder in elf interaktiven Lernmodulen mit jeweils drei Aufgaben ab. Jedes Modul enthält Lernziele, verständliche Erklärungen, einen gerechneten Beispielweg und direktes Feedback.
- Die Klassenstufen 5 und 6 bleiben als gemeinsames G9-Jahrgangsband erhalten. Die Website schaltet das Profil bei Auswahl von Klasse 5 oder Klasse 6 frei und zeigt das originale Band in der Anzeige.


## Berlin / Brandenburg – Mathematik an Grundschulen (Stand 03.12.2026)

- **Berlin, Klasse 5:** Niveaustufen C–D aus dem gemeinsamen Fachteil C Mathematik 2023.
- **Berlin, Klasse 6:** Niveaustufe D, teilweise E. Prozent- und negative Zahlendarstellungen werden daher ausdrücklich als E-Vertiefung markiert und nicht als allgemeines Pflichtwissen ausgegeben.
- **Brandenburg, Klassenstufen 5–6:** gemeinsames Jahrgangsband auf Niveaustufe D.
- Die Länder nutzen denselben Fachteil C, führen ihn aber zu unterschiedlichen Schuljahren ein: Brandenburg gilt ab 2024/25 für Jahrgänge 1–10, Berlin ab 2025/26. Die Stufenunterschiede bleiben in LernWelt getrennt.
- Für diese drei Profile gibt es sechs Einheiten je Profil (Berlin Klasse 6 enthält zusätzlich eine Niveau-E-Vertiefung), jeweils mit Lernzielen, Erklärungen, Schrittbeispielen und direkt bewerteten Aufgaben.


## Nordrhein-Westfalen – Realschule Mathematik (Stand 03.12.2026)

- **Aktuelle Primärquelle:** Kernlehrplan Mathematik Realschule NRW, Heft 3302, 1. Auflage 2022. Er gilt aufsteigend ab Jahrgang 5 seit dem 01.08.2022. Der frühere 2004er Plan ist außer Kraft.
- Der Lehrplan formuliert Kompetenzerwartungen ausdrücklich bis zum Ende der Doppeljahrgangsstufe **5/6** und unterscheidet vier Inhaltsfelder: Arithmetik/Algebra, Funktionen, Geometrie und Stochastik.
- LernWelt hat dazu ein eigenes Profil für **Nordrhein-Westfalen · Realschule · Mathematik · Klassen 5–6** mit sieben interaktiven Modulen und jeweils drei Aufgaben angelegt.
- Das Profil bleibt ein gemeinsames Jahrgangsband 5/6. Es behauptet nicht, dass alle Inhalte genau in Klasse 5 oder genau in Klasse 6 behandelt werden müssen.


## Schleswig-Holstein – Gymnasium Mathematik (Stand 03.12.2026)

- **Fachanforderungen Mathematik Sekundarstufe I/II, 2. überarbeitete Auflage Juni 2024:** gilt für Gemeinschaftsschulen und Gymnasien; ab Schuljahr 2024/25 aufwachsend.
- Für Jahrgang 5/6 sind natürliche Zahlen, positive Bruchzahlen und Dezimalzahlen, Grundgrößen, Rechteckflächen, Quader-Volumen, einfache Zuordnungen, Grundgeometrie, Symmetrie, Konstruktionen, statistische Erhebungen, einfache kombinatorische Fragen und einstufige Zufallsexperimente ausgewiesen.
- Das genaue Timing und die Reihenfolge innerhalb des Jahrgangsbandes werden durch das schulinterne Fachcurriculum festgelegt. LernWelt zeigt daher bewusst das gemeinsame Band 5/6 und behauptet nicht, die Inhalte auf Klasse 5 oder Klasse 6 zu verteilen.
- Fünf interaktive Lernmodule mit Lernzielen, Erklärungen, Beispielen und je drei Übungsaufgaben sind ergänzt.


## Sachsen – Mathematik Grundschule Klasse 3 (Stand 03.12.2026)

- **Aktueller Fachlehrplan Mathematik 2025:** Der aktualisierte sächsische Plan berücksichtigt die KMK-Bildungsstandards 2022 und trat am 01.08.2025 in Kraft. Er weist die Klassenstufe 3 separat aus; die Schuleingangsphase 1/2 ist ein gemeinsames Jahrgangsband.
- Das Klasse-3-Profil enthält sechs Lernmodule mit insgesamt 18 Aufgaben: Zahlen bis 1 000, Addition/Subtraktion und Multiplikation/Division, Geometrie und Körper, Geld/Länge/Zeit/Masse sowie Diagramme, Kombinatorik und Zufall.
- Die Leitidee „Muster, Strukturen und funktionaler Zusammenhang“ wird laut Lehrplan in alle Lernbereiche integriert und nicht als eigenständiger Lernbereich behandelt. LernWelt übernimmt das so.


## Bremen – Oberschule Mathematik (Stand 03.12.2026)

- **Bildungsplan Mathematik Oberschule 5–10, Stand August 2026:** Verbindliche Standards werden am Ende der Klassenstufen 6, 8 und 10 ausgewiesen. Am Ende der Klasse 6 gibt es ein gemeinsames Anforderungsniveau; G-/E-Niveaus werden erst für die Endpunkte 8 und 10 beschrieben.
- Das LernWelt-Profil bildet ausschließlich das Ende der Jahrgangsstufe 6 ab. Es umfasst sieben Module: natürliche Zahlen/Teilbarkeit, Brüche, Dezimalzahlen, Größen/Maßstab, Figuren/Körper/Winkel, Flächen/Quader und Daten/Zufall.
- Die genaue Unterrichtsreihenfolge innerhalb des Doppeljahrgangs 5/6 bleibt dem schulinternen Curriculum überlassen. Die Lernmodule sind daher als Übungsfolge und nicht als amtlich festgelegte Reihenfolge gekennzeichnet.


## Aktueller Ausbau – 03.12.2026

- Die schulartspezifische Sammlung umfasst jetzt 23 Profile. Davon enthalten 20 Profile interaktive LernWelt-Module mit insgesamt 98 Lektionen.
- Neu ausgewertet und ergänzt wurden Mathematik-Profile für Baden-Württemberg (Klassen 1/2 und 3/4), Mecklenburg-Vorpommern (Schuleingangsphase sowie Jahrgangsstufen 3 und 4), Schleswig-Holstein (Eingangsphase und Jahrgangsstufen 3/4), Rheinland-Pfalz (Kompetenzerwartungen am Ende des 2. und 4. Schuljahres) und Niedersachsen (Grundschulband 1–4).
- Jahrgangsbänder, Schuleingangsphasen und Kompetenz-Erwartungshorizonte werden so angezeigt, wie sie im Originalplan organisiert sind. Die niedersächsische Übersichtsseite erläutert fünf Leitideen; LernWelt behauptet dort keine nicht belegte Verteilung auf Einzelklassen.
- Erklärungen, Beispiele und Multiple-Choice-Übungen sind redaktionell von LernWelt verfasst. Die Lehrplan-Themen und Gültigkeitsinformationen verweisen auf die offiziellen Originalquellen.
- **Noch nicht vollständig:** Das sind gezielte, geprüfte Erweiterungen – keine vollständige Abdeckung aller Kombinationen aus 16 Bundesländern, sämtlichen Schulformen, Fächern und Jahrgängen. Nicht eingepflegte Profile bleiben sichtbar als „Originalprüfung offen“ und erhalten keine Inhalte anderer Schularten als Ersatz.


## Realschule-Ausbau – höhere Jahrgänge (Recherche-Stand 03.12.2026)

- Die Sammlung umfasst jetzt 33 schulartspezifische Profile, darunter 13 Realschulprofile. Insgesamt enthalten 30 Profile 124 interaktive LernWelt-Lektionen.
- **Nordrhein-Westfalen · Realschule:** Mathematik und Deutsch sind zusätzlich für die offiziellen Doppeljahrgangsstufen 7/8 und 9/10 erfasst. Die Originalstruktur der Kernlehrpläne (Heft 3302 und Heft 3315, 2022) bleibt erhalten.
- **Bayern · Realschule · Klasse 10:** Ergänzt sind Mathematik, Deutsch, Englisch, Biologie, Chemie und Physik. Die in den offiziellen Jahrgangsstufenprofilen ausgewiesenen Wahlpflichtfächergruppen in Mathematik, Chemie und Physik werden getrennt dargestellt.
- Für jedes neue Profil gibt es fachbezogene Erklärungen, Beispiele und interaktive Übungsfragen. Die Aufgaben sind von LernWelt verfasst; die fachlichen Themen orientieren sich an den jeweils verlinkten amtlichen Quellen.
- **Weiterer Ausbau erforderlich:** Das ist ein gezielter Schwerpunkt-Ausbau, keine vollständige Abdeckung aller Realschul-Fächer, Bundesländer und Jahrgänge. Noch nicht geprüfte Kombinationen bleiben als offen markiert.
