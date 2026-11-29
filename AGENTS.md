# Kanada 2027 – Entwicklungsregeln

Vor jeder Änderung die Projektquelle Kanada-2027-Entwicklerhandbuch.md und den aktuellen Code test/index.html lesen. Testversion ist maßgeblich; Hauptversion nicht ungefragt ändern. Stand bei Einrichtung: 1.20.80.

## Verbindlicher Ablauf
- Aktuelle Datei samt SHA abrufen, relevante Funktionen und Aufrufstellen prüfen, gezielt ändern, Syntax und Regressionen testen, Version erhöhen, mit aktueller SHA speichern.
- GitHub-Commit, Deployment und tatsächlichen iPhone-Test getrennt melden.
- Firebase-Daten unter users/{uid}/travel/ bleiben privat. Keine Zugangsdaten, privaten Sicherungen oder Buchungsdetails committen. IDs, persönliche Einträge und Done-Häkchen erhalten. Datenmigrationen konfliktgeprüft und wiederholbar gestalten.
- Importvalidatoren im aktuellen Code prüfen: JSON items für Highlights, Unterkünfte, Buchungen, Routen und Tage; activityCards ist ein JSON-kodierter String. Backup und Patch sind getrennte Formate. Bestehende Inhalte nicht ungefragt ersetzen.
- Tagesplanung ohne Fotos, Offline unverändert, ein Navigationsbereich pro Aktivitätskarte, verständliche Linknamen und vorsichtige Deduplizierung. Packliste und Ersteinkauf kategorisiert. Aktuelles Design erhalten.
- Möglichst selbstständig gebündelt arbeiten; Rückfragen nur bei notwendiger Entscheidung oder Freigabe.

## Laufende Pflege
Nach jeder Änderung prüfen, ob diese Datei oder das ausführliche Projekt-Handbuch aktualisiert werden muss. Wesentliche Änderungen an Architektur, Datenstrukturen, Importen, Sicherheit, Designregeln und Funktionen sowie bekannte Fehler und Testgrenzen hier dokumentieren. Bei relevanten Änderungen diese Datei direkt mitpflegen und eine aktualisierte private Projekt-Handbuchdatei bereitstellen. Vor Abschluss größerer Arbeitsschritte Dokumentationsstand prüfen. Keine Hintergrundarbeit versprechen.

## Stand
1.20.80: zentrale Navigationslisten und bekannte Ortsaliase geprüft; vollständiger Live-Firebase- und externer Linktest offen. Diese Datei ist eine kompakte GitHub-Arbeitsanweisung; das ausführliche Handbuch liegt privat in den Projektquellen.

### 1.20.81 – Highlight-Zuordnung
Vancouver Aquarium und Ucluelet Aquarium anhand eindeutiger Namen unterscheiden, nicht anhand des allgemeinen Begriffs Aquarium. Vancouver-Alternativen am 07.08. dürfen Ucluelet Aquarium weder in der Aktivitätskarte noch in der ergänzenden Highlightliste anzeigen. Bestehende Highlight-Daten nicht pauschal überschreiben. Importformate unverändert. iPhone-Test und Prüfung möglicherweise durch ältere Migrationen veränderter Datumsfelder noch offen. Dokumentationspflege vor Abschluss jeder relevanten Änderung durchführen, nicht nur ankündigen.

### 1.20.82 – Mobile Tagesbearbeitung
Textareas im Tageseditor erlauben vertikales Touch-Scrollen und wachsen mit dem Inhalt. Dynamische Aktivitätsfelder werden beim Öffnen, Fokussieren und Tippen über resizeDayText/resizeVisibleDayText angepasst. Leseansicht, Speicherlogik und Importformate unverändert. iPhone-Tastatur und Scrollverhalten praktisch noch zu prüfen.

### 1.20.83 – Whistler-Favorit in Tagesplanung
Importiertes Highlight Panorama-Rundtour am 06.08. explizit mit Whistler Bergprogramm verknüpfen, als geöffneten Plan-A-Abschnitt vor weiteren Highlight-Verweisen anzeigen; Text aus gespeichertem Highlight lesen. Keine Firestore-Schreibvorgänge oder Importänderungen. Namens- und Datumserkennung isoliert getestet; Live-Anzeige und mögliche Doppelanzeige in ergänzender Highlightliste noch prüfen. 1.20.82 mobile Bearbeitung vom Nutzer erfolgreich getestet.

### 1.20.84 – Entschiedener Reiseablauf
Gewähltes Programm direkt im Hauptablauf anzeigen; abgewählte Optionen in Highlights behalten, nicht in Tagesplanung. Whistler am 06.08.: whistlerChosenCard ergänzt bei erkanntem Favoriten und bekannten alten Programmpunkten den Hauptablauf, erhält andere Schritte und Details; alte gleichwertige Wanderoptionen und zugehörige Highlight-Verweise aus Tagesansicht entfernen. Transformation auch im Bearbeitungsentwurf, Speicherung erst durch Nutzer. Keine automatische Firestore-Migration. JS-Syntax und synthetischer Wiederholbarkeits-/Erhaltungstest bestanden; iPhone-Test offen. 09:00 aus bestehendem Tagesablauf bleibt erhalten, Zeiten vorläufig.
