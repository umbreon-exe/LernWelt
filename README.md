# LernWelt

Eine eigenständige, responsive Lernplattform als statische HTML-Anwendung. Der Schwerpunkt liegt auf einer freundlichen, hellen Low-Poly-inspirierten Lernwelt und auf selbstständigem Üben.

## Start

Die App benötigt weder Node.js noch einen Build-Schritt. Öffne `index.html` lokal im Browser oder veröffentliche das Repository als statische Website.

## Enthaltene Funktionen

- Lernprofil mit Bundesland, typischen Schularten/Bildungsgängen und Jahrgang 1–13
- Fachkatalog mit 21 Fächern aus Sprachen, MINT, Gesellschaft, Kreativ- und Alltagsfächern
- Such- und Gruppenfilter
- Themenübersichten mit Lernziel, Erklärung, Beispiel, Merksatz und Selbstlernimpuls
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
