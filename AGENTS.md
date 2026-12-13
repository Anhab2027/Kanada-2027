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

### 1.20.85 – Whistler Zeitplan und Bergwetter
whistlerTiming ersetzt ausschließlich bekannte vorherige Programmpunkte durch optimierte Zeiten (PEAK 2 PEAK 09:30), ergänzt Rückweg und einen aufklappbaren Abschnitt Bergwetter, Kleidung und Ausrüstung. Temperaturen ausdrücklich unverifizierte Planungsschätzungen für freundliches Sommerwetter, keine Klimanormalwerte oder Prognose. Bestehende eigene Texte erhalten; keine automatische Firestore-Migration. Syntax und isolierter Wiederholbarkeitstest bestanden; iPhone-Test offen. 1.20.84 Anzeige per Nutzer-Screenshot bestätigt. Highlight-Zeitangaben können noch vom neuen Tagesablauf abweichen; keine Live-Datenänderung.

### 1.20.86 – Mobile Highlight-Bearbeitung
CSS der Tageseditor-Textareas auch auf hlForm anwenden. resizeHighlightText verwendet resizeDayText beim Öffnen neuer und bestehender Highlights; delegierte input/focusin-Ereignisse passen die Höhe beim Bearbeiten an. Speicherlogik, Import und Daten unverändert. Syntaxprüfung bestanden, tatsächlicher iPhone-Test offen. Bearbeiten befindet sich bereits unter Weitere Details der jeweiligen Highlight-Karte.

### 1.20.87 – Canadian Classic
Gewählte Header-Variante 1: einheitliches Kanada-Rot #C8102E, mittleres Ahornblatt ausgeblendet, zwei kleinere weiße Seitenblätter, Playfair Display für Titel mit Georgia-Fallback. Höhe, Untertitel, Zielstreifen, Küstenfoto, Countdown, Karte und Daten unverändert. Syntaxprüfung bestanden; visuelle iPhone-Prüfung offen. 1.20.86 mobile Highlight-Bearbeitung vom Nutzer bestätigt.

### 1.20.88 – Einheitliche Startseiten-Typografie
Nach iPhone-Sichtung von 1.20.87 Titel auf Inter mit Arial-Fallback umgestellt. Farbe, Seitenblätter, Größen und übrige Gestaltung unverändert. Nur CSS und Versionsnummer geändert; Syntaxprüfung bestanden, visuelle Prüfung offen.

### 1.20.89 – App-Navigationsverlauf
Untere Leiste Zurück / Start / Mehr / Vor. appTrail und appCursor halten bis zu 60 Seitenbesuche im Arbeitsspeicher, verwerfen Vorwärtsverlauf bei neuem Seitenwechsel und werden bei Auth-Wechsel zurückgesetzt. Scrollposition und Tagesdatum bei Verlassen erfassen, beim Pfeilwechsel bei Bedarf loadDay aufrufen. Pfeile bei sichtbarem Bearbeitungsformular oder Tagesbearbeitung blockieren; bestehende andere Navigation unverändert. Kein Browser-Verlauf, keine Datenmigration. Syntaxprüfung bestanden; DOM-, Offline- und iPhone-Test offen. 1.20.88 Darstellung vom Nutzer bestätigt.

### 1.20.90 – Kontextabhängige Tagespfeile (Test)
appDayArrows=true aktiviert chronologische Tageswechsel über die vorhandenen unteren Pfeile in days; außerhalb und an Reisegrenzen bisheriger Seitenverlauf. UTC-Datumsrechnung 17.07.–09.08.2027, bestehendes loadDay und Bearbeitungsschutz. Rücknahme durch appDayArrows=false in neuer Version oder gezielte Rücknahme des Commits b62c777cc8ae17d9c1476b88131690836ece2398; keine Datenmigration. Syntax und Datumsgrenztests bestanden, iPhone/DOM/Offline offen.

### 1.20.91 – Browserartiger Verlauf inklusive Reisetagen
Ersetzt chronologische untere Tagespfeile aus 1.20.90. appRecord unterscheidet Seite und Datum, loadDay erfasst Datumswechsel in sichtbarer Tagesplanung; Wiederherstellung über appMove ohne neuen Verlaufseintrag. appCapture verändert gespeichertes Datum nicht. Neue Navigation nach Zurück verwirft Vorwärtszweig. Obere Tagespfeile unverändert. Syntax und synthetischer Verlauf-/Verzweigungstest bestanden. Keine Datenmigration. Rücknahme über Commit 5912dcfe251a80be16073c2f81922c1c569cf63b möglich. Einzelne aufgeklappte Details werden nicht separat historisiert; iPhone, Scrollposition und Offline noch praktisch prüfen.

## Meilenstein 2.0.0 – 29.11.2026
Nutzer bestätigt Test von 1.20.91 und privaten Datenexport. Vollständiger Repository-Snapshot auf Branch stable-2.0.0, Ausgangscommit 6f04597fc5a6c53424f27b0e06fe9accefa0db45; test/index.html SHA 55e827e6fc3d7b0383f3a46183170619b2db6be8 verifiziert. Meilensteinname ist keine Änderung der angezeigten App-Version. Aktive App bleibt main/test, keine zweite Veröffentlichung und keine Änderung der Firestore-Dokumente. Alte Releases 1.0 und 1.1 vorhanden; Connector erlaubt keine Release-Löschung oder -Erstellung. Root-index und alle Testassets erhalten, keine Dateien gelöscht. Historie erhalten. Offline und vollständiger End-to-End-Test weiterhin offen.

### 1.20.92 – Offline-Routenübersicht
Nutzer bestätigt Offline-Datenvorbereitung, Lesezugriff und Neustart im Flugmodus; externe Karte fehlte. Inline-SVG als schematische Übersicht aus lokalen routes, tripPoint und schematicPath auf Start und Routenseite; keine externen Kartenkacheln, keine Straßenkarte. Online-/Offline-Ereignisse schalten Darstellung um; Leaflet bleibt online erhalten. Keine Datenmigration. JS-Syntax geprüft; Darstellung, Wiederverbindung und Offline-Bearbeitung/Synchronisierung auf iPhone noch offen.

### 1.20.93 – Offline-Kartengestaltung
1.20.92 Startseiten-Fallback im Flugmodus per Screenshot bestätigt. 1.20.93 ergänzt handgezeichnete, stark generalisierte Küstenpolygone, Land-/Wasserfarben, lesbarere Beschriftungen und dauerhafte Legende. Keine externen Geodaten, keine Navigationskarte. Drei nicht zugeordnete Etappen bleiben offen, da Live-Routen nicht über GitHub einsehbar sind; keine Koordinaten raten. Syntax geprüft, visuelle iPhone-Prüfung offen. Keine Datenänderung.

### 1.20.94 – Offline-Kartenlayout
1.20.93 per Screenshot bestätigt. Kartenfläche mit eigenem SVG-Viewport begrenzt, Legende getrennt, Insel- und Ortsbeschriftungen verschoben. Auf detaillierter Offline-Routenseite aufklappbare Liste nicht zugeordneter Etappen aus lokalen Daten. Küstengeometrie unverändert und weiterhin schematisch; Koordinatenklärung offen. Syntax geprüft, iPhone-Test offen. Keine Datenänderung.

### 1.20.95 – Kanada-Kartenumfang und Flughafen
1.20.94 beide Offline-Karten per Screenshot bestätigt. Vollständigen Namen Vancouver International Airport dem vorhandenen YVR-Punkt zuordnen. canadaMapStage filtert Flüge und Troisdorf/Frankfurt nur in Karten und Kartenmarkierungen, nicht in Etappenliste. Offline-Flugzeugsymbol, abgerundetes SVG und Victoria-Beschriftung angepasst. Fehlermeldung bleibt für tatsächlich unbekannte Etappen erhalten. Syntax und isolierter Alias-/Filtertest bestanden; iPhone und Deployment offen. Keine Datenänderung.

### 1.20.96 – Dauerhafte stilisierte Startkarte
Startseite zeigt unabhängig von Netz und Leaflet die lokale SVG-Routenübersicht mit Titel West Coast Roadtrip. Detailseite weiterhin interaktiv online, SVG offline oder solange Leaflet nicht bereit ist. Keine externe Kartenanfrage allein für Startseite. Küstenpolygone vorerst unverändert, weiterhin schematisch. 1.20.95 Startkarte ohne fehlende Etappen per Screenshot bestätigt. Syntax geprüft; Veröffentlichung, Online-/Offline-Wechsel und iPhone-Test offen. Keine Datenänderung.

### 1.20.97 – Private Detailplanung
Patch v1 erlaubt zusätzlich test-highlights ausschließlich für bestehende IDs und String-Felder Note, Parking, Description (max. 10000 Zeichen neuer Wert), keine additions. Bestehender transaktionaler Altwertvergleich bleibt unverändert. Private Reiseinhalte ausschließlich per lokaler Patchdatei, nicht im Repository. Syntax geprüft; Import und iPhone-Test offen. Offline-Lesezugriff und Tagesbearbeitung vom Nutzer bestätigt; weitere Offline-Bearbeitung nicht erforderlich, Cloud-Sync nicht unabhängig bestätigt.

### 1.20.98 – Gerätebezogener Ansicht-Modus
Nutzer bestätigt 1.20.97: sieben Patchänderungen, keine Konflikte. Dokumentenverwaltung und Suche entfallen. Gemeinsames Konto statt separater Familienkonten; Ansicht-Modus unter Mehr/Benutzerkonto mit Bestätigung und Neustart. localStorage kanada-device-view-only, Standard Bearbeitung. CSS und Ereignissperren für Bearbeitung, Checklisten, Formulare; setDoc/runTransaction, direkter Patch und automatische Warteschlangensynchronisierung gesperrt, Highlight-Migration übersprungen. Offline-Lesen und Datenvorbereitung bleiben möglich. Keine Firebase-Regeländerung; keine echte Rechtebegrenzung, jederzeit lokal abschaltbar. Bereits ausstehende Entwürfe bleiben erhalten. Syntax geprüft, vollständiger DOM-/iPhone-/Offline-Test und Deployment offen.

### 1.20.99 – Pacific Premium Startkarte
Nur Startkarten-SVG: Farbverläufe, gerundete schematische Küsten, dekorative Berge, Wälder, Wal, Nordpfeil, Ahornblatt und weiße Routenkontur. Bestehende Projektion und Etappen unverändert; keine neuen geografischen Daten. Detailkarte und Offline-Architektur unverändert. Syntax geprüft; visuelle Prüfung, Live-Routen und Deployment offen. Keine Datenmigration. Finale Freigabe 2.0.0 erst nach Sichtprüfung. Code-Commit f78a04f493411ab82357c33d435324e1199f6eb1. Ansicht-Modus vom Nutzer bestätigt; Firebase-Regeln anhand Screenshots geprüft, kein unabhängiger Zugriffstest.

### 1.20.100 – Feste Kartenillustration
Nutzer bestätigt Darstellung 1.20.99 und wählt statisches Bild statt dynamischer Startkarte. Datei test/West-Coast-Roadtrip.jpg (KI-Illustration, schematisch, keine Navigationskarte), Upload verifiziert. Nur Startseite: Bild nach erfolgreichem Laden statt SVG, bei Fehler bisheriges SVG; Detailkarte unverändert. Service Worker lädt Bild bei Installation und speichert erfolgreiche Abrufe, Offline-Fallback aus Cache. Bei Routenänderungen Bild separat aktualisieren. Keine privaten Daten oder Firebase-Änderungen. Syntaxprüfung bestanden, iPhone- und Offline-Test offen. Code a37f8656f183977ae3ca77426e9edc1be4c45056, SW 6fe3a596c8a9b5e7450dc07709fb4651d009fa76. Finale Freigabe erst nach Sichtprüfung.

### 1.20.101 – KI-Titelbilder
Nutzer bestätigt 1.20.100 online und offline. Fünf fotorealistische KI-Motive im Hauptverzeichnis, relative Pfade ../ aus test. Tagesplanung, Unterkünfte, Highlights mit Bild im Titel und zugänglicher Textüberschrift als Rückfall; Packliste und Ersteinkauf nur aufgeklappt mit Bild unter Kategorieknopf, dessen Fortschritt erhalten bleibt. Keine Bilder einzelner Tagesaktivitäten oder Unterkünfte. SW precacht fünf Dateien und nutzt vorhandene Cache-Rückfalllogik. Keine Datenänderung. Syntax geprüft; visuelle und Offline-Prüfung auf iPhone offen. Finale Freigabe nach Sichtprüfung.

### 1.20.102 – Einheitliche Titelbilder
1.20.101 alle fünf Bilder per iPhone-Screenshot bestätigt. Einheitliches CSS-Panorama 2.1:1, volle Breite, object-fit cover mit Fokus 75% vertikal (eingebettete Schrift möglichst erhalten). Packliste und Ersteinkauf bei geöffnetem Zustand Bild im Kategorieknopf, Fortschritt und Pfeil erhalten, Texttitel visuell verborgen nur bei geladenem Bild; bei Ladefehler normaler Titel. Geschlossene Kategorien kompakt. Keine neuen Dateien, keine SW- oder Datenänderung. Syntax geprüft; Bildausschnitt, Bedienung und Offline-Test auf iPhone offen.

### 1.20.103 – Vollständige Reise-Titelbilder
Nutzer bestätigt 1.20.102. Sieben zusätzliche KI-JPG im Hauptverzeichnis verifiziert: Buchungen, Reiseetappen, Reisevorbereitung, Wohnmobiluebernahme, Weiterfahrt, Wohnmobilrueckgabe, Rueckreise. Bestehendes Panorama-CSS und Ladefehler-Fallback; clPhoto für geöffnete Kategorien, Wohnmobilübernahme am Elternknopf, Rückreise mit unterem Bildfokus. SW-Bannerliste auf zwölf erweitert. Startseite, technische Bereiche, Daten und Häkchen unverändert. JS-Syntax geprüft; tatsächliche Darstellung, Offline-Cache und Deployment offen.

### 1.20.104 – Reversible Fotokacheln
Genau sechs vorhandene Startkacheln in unveränderter Reihenfolge und mit unveränderten data-go-Zielen. Vorhandene JPG plus Checklisten.jpg und Wetter.jpg aus Hauptverzeichnis, Upload verifiziert. Bildkacheln standardmäßig aktiv; lokaler Umschalter unter Kacheln, localStorage kanada-photo-tiles, klassische Darstellung und Ladefehler-Fallback erhalten. Checklisten und Wetter mit Hauptbild; Rückreise-Texttitel wieder sichtbar. SW-Bannerliste auf 14 erweitert. Keine Datenmigration, Header, Countdown, Karte und Navigation unverändert. Syntax und Kachelreihenfolge geprüft; iPhone-Bildausschnitte, Bedienung, Offline und Deployment offen.

### 1.20.105 – Separate Startkachelbilder
Sechs Kachel-*.jpg im Hauptverzeichnis verifiziert. Nur Startkacheln nutzen neue Ausschnitte ohne eingebettete Beschriftung; bestehende SVG-Symbole und Texttitel weiß auf dunkelblauem 32px-Fußstreifen, Untertitel visuell verborgen. Klassische Kacheln, lokaler Umschalter, Reihenfolge, Ziele und Ladefehler-Fallback unverändert. Titelbilder der Unterseiten unverändert. SW-Bannerliste um sechs Dateien ergänzt. Keine Datenänderung. JS-Syntax und Reihenfolge geprüft; iPhone-Layout, Offline und Deployment offen. Rücknahme über klassischen Umschalter oder gezielten Code-Revert.

### 1.20.106 – Helle Fotokachelrahmen
1.20.105 online per Screenshot und offline nach erneuter Online-Aktualisierung vom Nutzer bestätigt. Nur geladene Fotokacheln erhalten 4px Rahmen #F1F7FA und border-box; klassische Kacheln, Bilder, Navigation, Daten und SW unverändert. Syntax geprüft; visueller iPhone-Test und Deployment offen. Rücknahme durch Entfernen der Rahmenregel möglich.

### 1.20.107 – Festes Startseitendesign
Nutzer bestätigt 1.20.106 und wünscht Entfernung des Umschalters. Button und zugehörige lokale Einstellungslogik entfernt; photo-tiles dauerhaft aktiv, alte lokale Einstellung wird ignoriert. Klassische Kacheln bleiben als Ladefehler-Fallback erhalten. Keine Änderung an Bildern, Daten, Navigation oder SW. Syntax und Entfernung aller Umschalterreferenzen geprüft; Deployment und iPhone-Test offen.

### 1.20.108 – Campingplatz-Ausstattung ohne Doppelanzeige
1.20.107 online auf iPhone bestätigt. campAmenityParts und campSupplyPart teilen Ausstattung in Versorgung und weitere Merkmale. Nur Unterkunftsübersicht nutzt supplyOnly; Tagesplanung behält bisherige vollständige Kurzübersicht. Leerer Detailabschnitt entfällt. Keine Datenmigration, keine SW-Änderung. Synthetische Klassifizierung geprüft; vollständige Syntax-, DOM-, Deployment- und iPhone-Prüfung offen. Ungewöhnliche Freitextformulierungen können abweichend eingeordnet werden. Code-Commit 023ae864b15cfe31592cc4d4d6c344e2c668fa88.

### 1.20.109 – Weitere Campingplatz-Doppelungen
1.20.108 anhand Goldstream und Surf Grove vom Nutzer bestätigt. Unterkunftsdetails zeigen Room bei Campingplätzen nicht erneut; Hotelzimmer unverändert. campExtraAmenities blendet alleinstehenden Full Hookup aus, wenn Strom, Wasser und Abwasser separat aufgeführt sind. Sonstige Angaben und gespeicherte Daten unverändert. Keine SW-Änderung. Ersetzungsstellen geprüft; Syntax-, DOM-, Deployment- und iPhone-Test offen. Code-Commit 9cb2a898936195036b444542801e1dbcc1852550.

### 1.20.110 – Zentrale Importverwaltung
Handbuch 1.20.98 und AGENTS.md gelesen. Nutzer bestätigt Surf Grove 1.20.109. Bestehende Importbuttons und Vorschaupanels für Unterkünfte, Buchungen, Reiseetappen und vorbereitete Buchungen unverändert nach Mehr / Sicherung und Import verschoben; Tagesplanung, Highlights und Patch bereits dort im Verwaltungsbereich. Datensicherung bleibt separate benachbarte Karte. IDs unverändert, zentrale Position verifiziert. Keine Änderung an JS, Daten, SW oder Importformaten. DOM-/iPhone-/Deployment-Test offen. Code 1aca5ae22677a5f3b29d3da616365cef19f1dd85.

## Finaler Meilenstein 2.0.0 – 29.11.2026
Nutzer bestätigt 1.20.110 online, abschließenden Offline-Test und privaten JSON-Export. Vollständiger Snapshot auf stable-2.0.0-final, Commit 461782ab2580ca53a23999be557022d89b844cfe; Vergleich mit main zum Sicherungszeitpunkt identisch, HTML-SHA 53547d21966ef7b32ba3c75dad576d23c729e0db. Frühere Sicherung stable-2.0.0 bleibt erhalten. Aktive App weiterhin main/test mit Anzeige 1.20.110. Kein separater GitHub Release (Connector unterstützt Erstellung nicht), keine neue Veröffentlichung, keine Firebase-Änderung. Private Sicherung nicht unabhängig geprüft. Kein vollständiger automatisierter End-to-End-Test. Entwicklerhandbuch 2.0.0 separat privat bereitstellen.

### 2.0.0 – Reguläre Reise-App
Nutzer genehmigt Entfernung des Testbanners und Versionsanzeige 2.0.0. Aktive Adresse main/test und sämtliche test-* Firestore-Dokumentnamen, Backupformate, Offline-Schlüssel und SW unverändert. Nur Banner und Footer geändert; exakter Rückersetzungsvergleich bestanden. Code-Commit feda4c3699b40804632795426562b995bbf60542. Deployment und iPhone-Test offen. Frühere Sicherungsbranches unverändert lassen. Für größere künftige Änderungen separate Testumgebung mit isolierten Daten vorsehen.

### 2.0.1 – Header-Abstand
2.0.0 ohne Testbanner per iPhone-Screenshot bestätigt. WEST COAST im oberen iOS-Übergangsbereich unscharf. Letzte panorama-header-Paddingregel von 10 auf 30 CSS-Pixel plus safe-area-inset-top erhöht; Footer 2.0.1. Exakter Rückersetzungsvergleich und erneuter GitHub-Abruf bestanden. Keine JS-, SW- oder Datenänderung. Code 4e2279d4d476e608aca2893ce27ec44232c2c04c. Visuelle Prüfung und Deployment offen.

### 2.0.2 – Kompakte offene Buchungen
Nur bookingView=open: native aufklappbare booking-compact-Zeilen mit Freigabedatum, Name, Terminart und deutscher Uhrzeit; bestehende vollständige Karte bleibt im Inneren. Unbekannte Freigaben separat am Ende. Vorhandene Sortierung nach Release/ReleaseTime, andere Reiter, Daten und Importformate unverändert. Code e7d5955beb8723e642b75f2b854c2b53b77792bf. Ersetzungsstellen und erneuter Abruf geprüft; vollständige Syntax-, DOM-, Deployment- und iPhone-Prüfung offen.

### 2.0.3 – Kompakte Buchungen als Akkordeon
2.0.2 per Screenshot sichtbar. Nur offene Buchungen: initial geschlossen, CSS blendet geschlossenen Karteninhalt explizit aus, toggle schließt andere offene Zeilen, doppelter Titel entfernt. Andere Reiter und private Daten unverändert. Country Maples Terminart separat in privaten Daten ändern, keine fest codierte Ausnahme. Code 9c7441136577f9e5645eb8a2174ba449e79b44a8. Ersetzungsstellen und erneuter Abruf geprüft; Syntax-, DOM-, Deployment- und iPhone-Test offen.

### 2.0.4 – Abstand in offenen Buchungskarten
Screenshot bestätigt kompakte Übersicht; aufgeklappt fehlte unterer Abstand. Nur booking-compact: 12px unteres Panel-Padding im offenen Zustand, 4px Kartenpadding, redundanten direkten Titel zusätzlich per CSS ausblenden. Keine Datenänderung. Code 3addf79cc96f9dced61ca1b0d923d8b8b86d6ffc. Abruf geprüft; visuelle Prüfung und vollständiger Funktionstest offen.

### 2.0.5 – Campingplatzkarten
Zentrale appendCampgroundMap-Funktion für Goldstream und Englishman River Falls (PDF), Stamp River (interaktives Buchungsportal). Anzeige unter Weitere Details in Buchungen und Unterkünften. Keine Datenmigration. Code 988cde8942d4df56327242d9636a936c65277f7b; erneuter Abruf und beide Aufrufstellen geprüft. Syntax-, DOM-, Link- und iPhone-Test sowie Deployment offen. Weitere Karten nur mit belegten URLs ergänzen. Keine Buchungsstrategien, Buchungstexte oder Kalenderexport gewünscht.

### 2.0.6 – Weitere Campingplatzkarten
2.0.5 und privater Patch (9 Änderungen, 0 Konflikte) vom Nutzer bestätigt. Fünf weitere Kartenlinks für Salish Seaside, Country Maples, Surf Grove, Living Forest und Riverside ergänzt. Isolierter Funktionstest für acht Campingplatznamen und Hotel-Negativfall bestanden; erneuter Abruf geprüft. Code e0ecc8e6fa2ac223642b7f481b42776ba094de8e. Sandcut, Klahanie und Capilano sowie vollständige Buchungslinkprüfung offen; keine privaten Datenänderungen. Vollständiger Link-, Syntax-, DOM-, Deployment- und iPhone-Test offen. Privates Handbuch erst nach Abschluss des gesamten Pakets aktualisieren.

### 2.0.7 – Vollständige Campingplatzkarten
Drei vom Nutzer gelieferte Kartenlinks für Klahanie (PDF 2024), Sandcut (Webseite) und Capilano River RV Park (JPG) ergänzt. Alle elf Namenszuordnungen und zwei Negativfälle isoliert geprüft, erneuter Codeabruf identisch. Keine Datenänderung. Code c975c5538ed707ff9acc56943eca000fe88145b3. Externe Erreichbarkeit, vollständige Buchungslinkprüfung, Deployment und iPhone-Test offen. Privates Handbuch nach Abschluss des Gesamtpakets.

### 2.0.8 – Kompakte Stellplatzwünsche
2.0.7 Darstellung vom Nutzer bestätigt. Nur Unterkunftsübersicht (supplyOnly): kompakte Nummernlisten ohne Klammerhinweise; bei nicht eindeutig numerischem Freitext Verweis auf Weitere Details. Vollständige Preference dort und in Tagesplanung unverändert. Bestehende Buchungslinks behalten, fehlende nicht weiter recherchieren (Nutzerentscheidung). Keine Datenänderung. Drei isolierte Tests und identischer erneuter Abruf bestanden. Code b0a450e7c0a23582166991cd55e00a5fc3a02aed. Vollständiger Syntax-, DOM-, externer Link- und iPhone-Test offen.

### 2.0.9 – Unterkunft und Buchung verknüpfen
linkedStay ordnet anhand normalisierter Namen und optionaler Aliasse eindeutig zu, bevorzugt eindeutiges Anreisedatum; mehrdeutige Treffer ohne Link. Buchungsdetails lesen Aufenthalt, Stellplatzwünsche, Ausstattung, Zeiten, Hinweise und vorhandene Links direkt aus Unterkunft. Gegenseitige Sprungbuttons mit bestehender Seitennavigation, keine Datenmigration. Ansichten bei Laden und Speichern aktualisiert. Isolierter Zuordnungstest und erneuter Abruf bestanden. Code 9e322f72efbd824fdbacc5c7974e9ffbe9c3800a. Vollständiger DOM-, Syntax-, Live-Daten- und iPhone-Test offen; private Handbuchfassung nach Nutzerprüfung.

### 2.0.10 – Country Maples Kopierfunktion
2.0.9 vom Nutzer erfolgreich getestet. Ausnahmsweise englische Buchungsanfrage für Country Maples gewünscht. countryMaplesCopy kopiert ausschließlich dort den privaten Preference-Wert in Unterkunfts- und Buchungsdetails; manueller Fallback bei Clipboard-Fehler. Anfrage selbst privat über Unterkunft bearbeiten, nicht im Repository speichern. Keine Datenmigration. Syntaxprüfung (Imports entfernt) und identischer Abruf bestanden. Code eb427bd25497d6f482c53e097b46c5d8c481fa75. iPhone-Clipboard und private Texteingabe noch offen.

### 2.0.11 – Anfrageformatierung
Screenshot bestätigt gespeicherten Country-Maples-Text, bisherige Satzaufteilung erzeugt unerwünschte Listenpunkte. Nur dessen Preference in Unterkunftsdetails als unveränderter Freitext mit pre-wrap; Kopierbutton in beiden Ansichten direkt unter Preference. Andere Listen und private Daten unverändert. Syntaxprüfung und identischer Abruf bestanden. Code c0f5d78561d4ab7ed8531ab5b43c8e71f852a13d. Darstellung und Clipboard auf iPhone noch prüfen.

### Abschluss Entwicklungspaket 2.0.11 – 30.11.2026
Nutzer bestätigt Darstellung und Kopierfunktion erfolgreich. Aktive Version main/test 2.0.11, HTML-Blob 702c2926f53790dc1f96a492d9d753504661e328. Keine weitere Buchungslinkrecherche, keine allgemeinen Buchungstexte (Country Maples einzige Ausnahme). Private Handbuchfassung 2.0.11 bereitstellen. Keine vollständige automatisierte End-to-End-, externe Link- oder erneute Offline-Prüfung; keine neue stabile Sicherung ohne Auftrag.

### 2.0.12 – Wetter und Checklisten Titelbilder
Screenshots zeigen weiße Streifen und abgeschnittene eingebettete Beschriftung. Nur diese beiden Unterseiten verwenden vorhandene beschriftungsfreie Kachel-JPG mit CSS-Titel im unteren Verlauf. Panoramaformat und Fallback erhalten, Startkacheln unverändert. Andere Banner-Markup geprüft, visuelle Prüfung weiterer Motive offen. Keine neuen Assets, SW- oder Datenänderungen. Syntaxprüfung und erneuter Abruf bestanden. Code 2d6eebf66ecbb499a1feac0f5c04b6bb342ae06f. iPhone-Darstellung und Deployment offen.

### 2.0.13 – Hochauflösende Titelbilder
Nutzer lud Banner-Wetter.jpg und Banner-Checklisten.jpg ins Hauptverzeichnis; beide visuell geprüft. Nur diese Unterseiten nutzen neue KI-Panoramen, weiße SVG-Symbole und responsive CSS-Titel. Startkacheln und alte Assets unverändert. SW-Bannerliste um beide ergänzt, Cache-Name und Datenlogik unverändert. Syntax und erneuter Abruf beider Dateien bestanden. HTML 8ae016e260aa4a45d0c022e44ccac2de56f5f022, SW 0a37442f1e1f619e0ceb7d61e1735584ceb64072. iPhone- und Offline-Test offen; privates Handbuch nach Bestätigung aktualisieren.

### Abschluss 2.0.13
Nutzer bestätigt am 30.11.2026 die Darstellung beider neuen Titelbilder und den Offline-Test. Bildkorrekturen abgeschlossen. Kein vollständiger erneuter End-to-End-Test; keine Änderung privater Daten oder Sicherungsbranches.

### 2.0.14 – Kompakte Importverwaltung
Nur Menüstruktur Mehr / Sicherung und Import: Aktualisierte Reiseplanung übernehmen und Highlights importieren direkt sichtbar; Unterkünfte, Buchungen, Reiseetappen, vorbereitete Buchungen und Tagesplanung unter initial geschlossenem Abschnitt Erweiterte Importfunktionen. Highlight-Bereinigung bleibt im Highlight-Bereich. Alle IDs und JavaScript unverändert, Datensicherung separat unverändert. ID-Vergleich, identischer Skriptbereich und erneuter HTML-Abruf bestanden. Keine Datenmigration, keine SW-Änderung. Code-Commit b5cc62ca6430e15c2c235ffc26fce062529980fd. Deployment, iPhone- und DOM-Funktionstest offen.

### 2.0.15 – Einheitliche Fährkarten
Nur Leseansicht: ferryCardLayout übernimmt am 04.08. die bekannte morgendliche Fährzeile in die vorhandene strukturierte Zeitdarstellung, sofern noch keine separaten Strecken- oder Zeitfelder vorhanden sind. Abfahrt Morgens, Ankunft Offen; keine unbestätigten Uhrzeiten erfinden. Andere Schritte, Details, Links, Status und vorhandene strukturierte Angaben bleiben erhalten. Keine Firestore-, Import- oder SW-Änderung. Isolierter Transformations-, Erhaltungs-, Wiederholungs- und Datumstest sowie erneuter HTML-Abruf bestanden; vollständige Skriptsyntax, DOM, Deployment und iPhone-Test offen. Code ff07d593c23afb8364cb32d1da91c35d363b8b04.

### 2.0.16 – Vorläufige Fährzeiten
FerryCardLayout zeigt bei unveränderter bekannter Rückfahrt-Freitextzeile vorläufige Planungszeiten und Terminalhinweis statt Morgens/Offen. Buchungsstatus und bestehende strukturierte Zeitangaben bleiben unverändert. Keine Fahrplanbestätigung, keine Firestore- oder SW-Änderung. Isolierter Transformations- und Erhaltungstest sowie erneuter Abruf bestanden. Vollständige Syntaxprüfung, Deployment und iPhone-Test offen. Code 868f3d21a5985b5737a14edd8da8d66431d732e7.

### 2.0.17 – Flexibles Fährzeitfenster
FerryCardLayout zeigt ein gewünschtes Abfahrtsfenster mit daraus abgeleiteter Ankunftsspanne, bevorzugter Verbindung unter Fahrplanvorbehalt und relativem Terminalhinweis. ferryBookingWish ergänzt den Hinweis in der Buchungsansicht ausschließlich für die offene Rückfahrt ohne gespeicherte separate Uhrzeit. Vorhandene strukturierte Angaben, Buchungsstatus, Nutzertexte, Firestore, Import und SW bleiben unverändert. Isolierte Transformations- und Zuordnungstests sowie erneuter HTML-Abruf bestanden. Vollständige Syntaxprüfung, Deployment und iPhone-Test offen. Code d8ad2698eeba2384801b4b848895c2a1bf74ad08.

### 2.0.18 – Fährkarten mit persönlichen Untertiteln
Screenshot zeigte unveränderte Rückfahrtkarte: bisheriges Erkennungskriterium schloss Karten mit vorhandenem subtitle aus. ferryCardLayout erlaubt nun vorhandene Untertitel, verschiebt deren Inhalt verlustfrei in die Programmschritte und stellt die Strecke als Untertitel dar. Bereits gespeicherte strukturierte Zeiten bleiben geschützt. Bekannte Fährzeile toleriert zusätzliche Leerzeichen und Strichvarianten. Synthetischer Regressionstest mit vorhandenem Untertitel, Erhaltung von Details, Wiederholbarkeit, Datum und vorhandenen Zeitfeldern bestanden. Erneuter Abruf verifiziert. Keine Firestore-, Import- oder SW-Änderung. Vollständige Skriptsyntax, Deployment und iPhone-Test offen. Code e1b1c54f19724ab0aee201996d02b2f44af9c4d1.

### 2.0.19 – Zielankunft Klahanie
klahanieArrivalCard ergänzt ausschließlich in der Leseansicht des 04.08. einen vorläufigen Ankunftshinweis, sofern keine eigenen Ankunfts- oder strukturierten Zeitangaben vorhanden sind. Bestehende Untertitel, Schritte, Details und Buchungsstatus bleiben erhalten. Keine Änderung der Fährplanung, Firestore-Daten, Importe oder SW. Isolierter Erhaltungs-, Datums- und Wiederholbarkeitstest sowie erneuter HTML-Abruf bestanden. Vollständige Skriptsyntax, Deployment und iPhone-Test offen. Code 9a98c8423518bb8575d0e515b8e237f95fac2e61.

### 2.0.20 – Check-in-Zeit Hinfähre
outboundFerryTiming korrigiert nur in der Leseansicht des 20.07. die bekannte Terminalzeit bei unveränderter Abfahrt 17:00 sowie die bekannte Ersteinkaufszeit. Check-in-Zeitfenster bei Buchung erneut prüfen. Abweichende eigene Texte, andere Tage, Firestore, Importe und SW unverändert. Isolierter Transformations-, Erhaltungs- und Wiederholbarkeitstest sowie erneuter HTML-Abruf bestanden. Vollständige Skriptsyntax, Deployment und iPhone-Test offen. Code 096713f39a604fc9eee06473a481479cb731e1c7.

### 2.0.21 – Reihenfolge der Reiseetappen
orderedRoutes sortiert nach Datum und innerhalb eines Tages nur bei einer eindeutigen vollständigen Kette aus Start/Ziel (normalisierte exakte Namen). Bei mehrdeutigen, unterbrochenen oder zyklischen Ketten bleibt die bisherige Reihenfolge erhalten. Etappenliste, Tagesübersicht und Karten verwenden dieselbe Sortierung; Bearbeitung behält die Arrayposition. Keine Migration oder Änderung gespeicherter persönlicher Daten, Importformate und SW unverändert. Isolierter Ketten-, Erhaltungs- und Fallbacktest sowie erneuter HTML-Abruf bestanden; vollständige Skriptsyntax, Live-Daten, Deployment und iPhone-Test offen. HTML-Offlineexport separat unverändert. Code 7ae61b1dd9933c910d2929ed7ba709c289617012.

### 2.0.22 – Ergänzende Tagesplanung sichtbar
Bei strukturierten Aktivitätskarten zeigt appendAdditionalDayParts zusätzliche nichtleere Morgen-/Mittag-/Nachmittag-/Abendtexte in einer sichtbaren Karte. missingDayParts entfernt nur normalisierte exakte Wiederholungen bereits gerenderter Texte; sinngleiche Varianten können weiterhin erscheinen. Keine Migration, keine Änderungen an Speicherlogik, Importen, Häkchen oder SW. Skriptsyntax (ohne Modulimporte), drei isolierte Texttests und erneuter HTML-Abruf bestanden. Code 28eb8468f729c741c0036475429d6ca5b6206738. Deployment, DOM- und iPhone-Test offen.

### 2.0.23 – Tagesablauf
Nutzer wählt Tagesablauf als Überschrift der ergänzenden Tageskarte. Nur Überschrift und Versionsnummer geändert; Daten, Filterung und Speicherlogik unverändert. Skriptsyntax ohne Modulimporte und identischer erneuter Abruf bestanden. Code 8e340359c5def35fed90709388214b575c23efe1. Deployment und iPhone-Test offen.

### 2.0.24 – Tagesablauf unter Unterkunft
appendAdditionalDayParts fügt die Karte nach unveränderter Duplikatprüfung am Anfang der Aktivitätsliste ein, direkt nach der Unterkunft. Gilt zentral für alle Tage mit ergänzenden Tagesabschnitten; leere Karte entfällt. Nur append zu prepend und Versionsnummer geändert. Daten, Filter, Editor, SW und übrige Kartenreihenfolge unverändert. Skriptsyntax ohne Modulimporte, exakter Rückersetzungsvergleich und erneuter Abruf bestanden. Code be2baa8e400783dd554a839efa029b9e2963e01b. Deployment und iPhone-Test offen.

### 2.0.25 – Einheitliche Aufzählungen in der Tagesplanung
Tagesablauf, strukturierte Programmpunkte und normale Detail-/Alternativtexte nutzen Listen auch bei Einzelpunkten; ältere Tageszeilen erhalten einen CSS-Aufzählungspunkt, außer Unterkunft und Flugdarstellung. Überschriften, Status, strukturierte Zeiten und Navigationslinks unverändert. Keine Datenmigration, keine Änderung an Editor, Import oder SW. Skriptsyntax ohne Modulimporte, fünf isolierte dayReadText-Tests und erneuter HTML-Abruf bestanden; vollständiger DOM- und iPhone-Test sowie Deployment offen. Code a2fe1279c224044710a7529a7537bd7ad47ee4d6.

### 2.0.26 – Tagesablauf im Bearbeitungsmodus
Ort/Etappe oben, danach echte initial geschlossene Details-Karte Tagesablauf bearbeiten mit den vier unveränderten Eingabefeldern samt Links, danach Aktivitäten bearbeiten. Früherer funktionsloser Details-Hinweis entfernt. Optionen, verstecktes Planfeld, Speicher-/Abbrechen-Funktionen und alle IDs unverändert. Bestehende automatische Textarea-Größenanpassung reagiert auf toggle. Keine Datenmigration, JS- oder SW-Änderung. ID-Vergleich, Reihenfolge, Skriptsyntax ohne Modulimporte und erneuter Abruf bestanden. Code d01392fe22e21da4fb3a6915f00759cf699e73ff. Deployment, iPhone- und tatsächlicher Speichertest offen.

### 2.0.27 – Vollständiger Tagesablauf
Alle nichtleeren gespeicherten Tagesabschnitte werden in der Tagesablaufkarte auch dann angezeigt, wenn dieselben Inhalte in Aktivitätskarten stehen. Frühere Duplikatfilterung missingDayParts entfernt; Wiederholung zwischen Übersicht und Details bewusst erlaubt. Leere Abschnitte bleiben ausgeblendet. Position, Listenformat, Bearbeitung, gespeicherte Daten und SW unverändert. Skriptsyntax ohne Modulimporte, isolierte Tests für wiederholte Abendtexte und leere Abschnitte sowie erneuter Abruf bestanden. HTML-Blob 47d212166fa6d83a5b239a705d3d5725fc3d4355. Deployment und iPhone-Test offen.

### 2.0.28 – Sichtbare datierte Highlights
Nicht bereits in Aktivitätskarten verlinkte Tageshighlights erscheinen in einer sichtbaren Karte Weitere Highlights vor Alternativen; beide Tagesdarstellungszweige nutzen appendUnlinkedDayHighlights. dayHighlightCandidates übernimmt bisherige Datums- und Sonderfilter, inklusive Dates und highlightDayMap. Deduplizierung anhand vorhandener data-linked-highlight-ID. Alter versteckter Bereich dayHighlights wird geleert, Rücksprung findet neue Karte über bestehende ID. Keine Datenmigration oder Änderung an Import, SW, persönlichen Texten. Skriptsyntax ohne Modulimporte, isolierte Tests für zwei Datumszuordnungen, fremdes Datum und bestehende Verlinkung, erneuter Abruf bestanden. HTML-Blob b50d9ab8bce8e820634fc5080c129ced45483227. Deployment, vollständiger DOM- und iPhone-Test offen.

### 2.0.29 – Highlights in vorhandenen Aktivitätskarten
Robson Street am 18.07. explizit Abend, am 19.07. Big Bus Vancouver über highlightDayMap zugeordnet. highlightMatches berücksichtigt Dates auch bei Namensübereinstimmung. Keine separate Weitere-Highlights-Karte: übrige nicht verlinkte Kandidaten erscheinen dedupliziert im bestehenden aufklappbaren Bereich Buchungen und Reisedetails. Keine Datenmigration, keine Änderung von Importen oder SW. Skriptsyntax ohne Modulimporte, fünf isolierte Zuordnungstests und erneuter Abruf bestanden. Code 30bb4b98d4951565edbd607988c888322f934ae4; HTML-Blob 769ae43b8c4cda6133d488133d1bec1989dd6b11. Deployment und iPhone-Test offen.

### 2.0.30 – Kompakte Unterkunftsdarstellung
Obere Unterkunft bleibt maßgeblich; dayStayTarget ordnet eindeutige Titel einschließlich bekannter Namensvarianten den tatsächlich angezeigten Unterkünften zu. Englishman River Falls als Ausflugsziel bleibt separat. compactDayStayCard entfernt ausschließlich exakt normalisierte Wiederholungen von Programmschritten in den vier Tagesfeldern, verschiebt Status, Buchungslinks und Navigations-/Webseitenbereich in die obere Unterkunft (identische URLs/Status/IDs dedupliziert); Karten ohne verbleibende Inhalte entfallen, zusätzliche Schritte, Zeiten, Hinweise und Highlight-Verweise bleiben im Tagesprogramm. Früherer pauschaler Innenaufenthaltsfilter entfällt; alter Tageszweig erzeugt keine reine Unterkunftskarte mehr. Obere Unterkunft wird bei jeder Tagesleseansicht neu aufgebaut. Keine Änderung gespeicherter Inhalte, Editor, Import oder SW. Private Sicherung nur lokal zur Sichtung aller 24 Reisetage verwendet. Skriptsyntax ohne Modulimporte, sieben isolierte Zuordnungstests und erneuter HTML-Abruf bestanden; vollständiger DOM-, Deployment- und iPhone-Test offen. HTML-Blob 2dbbc1393776e00b4e24b712bc8cd14cf2f93825.

### 2.0.31 – Gezielt zusammengeführte Unterkünfte und Rückfähre
Neun vom Nutzer ausgewählte Datum-/Unterkunftspaare über requestedStayConsolidation in der Leseansicht zusammenführen. Restliche Inhalte der unteren Karte nach bisheriger Deduplizierung in obere Unterkunft unter Ergänzende Tageshinweise verschieben; nur bei eindeutig vorhandenem Ziel, sonst Karte erhalten. Aktivitäten anderer Tage und gleichnamige Ausflugsziele geschützt. Highlight-Deduplizierung und Rücksprung berücksichtigen obere Unterkunft. Rückfahrt BC Ferries am 04.08. auch ohne alte Freitextzeile mit Strecke und vorläufigem Abfahrtsfenster 10–11 Uhr, Ankunft 11:40–12:40, bevorzugt 10:55 sofern angeboten, Terminalhinweis und vorhandenen Texten darstellen; bereits strukturierte Zeiten und bestätigter Kartenstatus geschützt. Kein bestätigter Fahrplan. Keine Firestore-, Import-, Editor- oder SW-Änderung. Skriptsyntax, isolierte Datum-/Namens- und Fährtransformationstests und erneuter HTML-Abruf bestanden. DOM-, Deployment- und iPhone-Test offen. HTML-Blob 664872aa9d9cc698d01538fe49e14fb53e4fec85.

### 2.0.32 – Klahanie am 04.08.
Zehntes ausdrücklich ausgewähltes Datum-/Unterkunftspaar in requestedStayConsolidation ergänzt: Klahanie Campground am 04.08.2027. Restinhalte in oberer Unterkunft erhalten; bei fehlender eindeutiger Zuordnung bleibt Karte erhalten. Keine Änderung privater Daten, Editor, Import oder SW. Skriptsyntax und erneuter HTML-Abruf bestätigt. HTML-Blob 2d1e3b3bef10de578fdc78291a05426d439de85a. Deployment und iPhone-Test offen.

### 2.0.33 – Entspannter Nachmittag am 31.07.
Nur in renderStructuredActivities die Karte mit exakt passendem Titel Entspannter Nachmittag am 31.07.2027 auslassen (Groß-/Kleinschreibung und äußere Leerzeichen toleriert). Gespeicherte activityCards, Editor, Tagesfelder, übrige Karten, Häkchen, Importe und SW unverändert. Skriptsyntax ohne Modulimporte und identischer erneuter HTML-Abruf bestanden. Code-Commit 1b85082bb3bfb5d71e711ea273399e56013ff956; HTML-Blob 023a3944a7ebf8c829b177e386ad68afe59d3d74. Deployment und iPhone-Test offen.

### 2.0.34 – Kompakte Fahrt- und Ankunftskarten
Vier ausdrücklich ausgewählte Datum-/Titelpaare (05.08. Fahrt nach Whistler, 06.08. Fahrt nach Vancouver, 09.08. Ankunft Frankfurt und Heimfahrt) werden in renderStructuredActivities als geschlossene Unterabschnitte in den bestehenden Bereich Buchungen und Reisedetails verschoben. dayTravelDetails wird bei jedem Rendern geleert; Highlight-Deduplizierung und Rücksprung sowie Buchungsrücksprung berücksichtigen den neuen Bereich. Alle gerenderten Inhalte bleiben erreichbar; Tagesfelder und abweichende persönliche Uhrzeiten werden nicht überschrieben. Keine Firestore-, Import-, Editor- oder SW-Änderung. Skriptsyntax ohne Modulimporte, isolierte positive und negative Titel-/Datumstests und identischer erneuter Abruf bestanden. Code-Commit c602df76c15a94640c21cc46396a82650629407d; HTML-Blob 9bff42cd335d6f6cb98bef06929402db3133c4cb. Deployment und iPhone-Test offen.


### 2.0.35 – Reiseetappen in der Tagesplanung
Gemeinsame sichtbare Karte dayRoute direkt nach Unterkunft und vor Tagesablauf; bisherige versteckte Etappenliste entfällt. renderDayRoute liest vorhandene routes nach Datum und orderedRoutes, zeigt Verkehrsmittel, Kilometer, Dauer und Navigationslink für Landstrecken; fehlende Werte ausdrücklich offen. Bei mehreren Wohnmobiletappen Summe nur aus vollständig vorhandenen Kilometer- bzw. eindeutig interpretierbaren Zeitwerten; andere Verkehrsmittel, Stopps und Wartezeiten ausgeschlossen. Tage ohne Etappen ausblenden. Bestehende Tagesfelder, Aktivitäten, Routen, Häkchen, Importe, Firestore und SW unverändert. Skriptsyntax ohne Modulimporte, isolierte Summen-/Zeitformatprüfung und erneuter Abruf bestanden. HTML-Blob 4b5593558e609c4989cda782ea6b2fb2783122c0; Code-Commit d5e2e8988c32d33f6da276f9ecc1e8ced38030c2. Deployment, iPhone-Darstellung, vollständiger DOM- und Offline-Test offen; separater HTML-Offlineexport unverändert.

### 2.0.36 – Doppelte Unterkunftslinks
In der strukturierten Tagesplanung nach Zusammenführung der Unterkunftskarten dedupeStayLinks auf die obere Unterkunft anwenden. Direkte Navigation und Homepage haben Vorrang; URL-Duplikate und gleichnamige Google-Maps-Suchen mit bekannten regionalen Suffixen bzw. Namensvarianten aus Navigation und Webseiten ausblenden. Andere Ziele und zusätzliche Webseiten erhalten; leere Linkbereiche entfernen. Keine Änderung privater Daten, Häkchen, Importe oder SW. Goldstream-Namensnormalisierung isoliert geprüft; vollständige Skriptsyntax, DOM, externe Linkziele, Deployment und iPhone-Test offen. HTML-Blob 6f43f2e58bfcfc7e7b5f333fbe539330f3b6423b.

### 2.0.37 – Abstand vor Unterkunftsnavigation
In der Tagesplanung 12px oberer Abstand für direkte stay-navigation-Links nach einem Absatz in dayStay. Homepage-Abstand unverändert; Unterkunftsübersicht und Highlights besitzen bereits eigene Abstände. Nur CSS und Versionsnummer geändert, exakter Rückersetzungsvergleich und erneuter Abruf bestanden. Keine JS-, Daten-, Import- oder SW-Änderung. Screenshot zeigt Goldstream am 22.07. ohne zusätzlichen Navigationsbereich; vollständige Deduplizierungsprüfung bleibt offen. Deployment und visuelle iPhone-Prüfung der neuen Version offen. HTML-Blob 5f6aaef11d000373c0ca58f56573733880491b8b.

### 2.0.38 – Doppelte Stellplatzwünsche
Nutzer bestätigt 2.0.37 optisch auf iPhone. redundantCampWish blendet in campSummary (ohne gebuchten Stellplatz) und campExtraAmenities ausschließlich numerische Wunsch-Kurzzeilen mit gleicher Nummernfolge wie Preference aus, optional mit s.u.-Verweis. Abweichende Nummern, zusätzliche Hinweise und fehlende Preference bleiben erhalten. Keine Änderung gespeicherter Daten, Editor, Import oder SW. Sechs isolierte Vergleichstests und erneuter Abruf bestanden; vollständige Skriptsyntax, Deployment und iPhone-Test offen. HTML-Blob 8daaf75ba751ba2c04e8afc2f4b7c4908abfaa85.


### 2.0.39 – Durchgehende Etappennummerierung
routeMarkerLabels nummeriert alle kanadischen Etappen in orderedRoutes-Reihenfolge unabhängig vom Verkehrsmittel. Liste, Leaflet-Zielmarker und Offline-Detailkarte verwenden dieselben Nummern; wiederholte Zielkoordinaten erhalten seitlich versetzte Marker. Klick auf Listennummer öffnet den zur Etappen-ID passenden Kartenmarker. Unbekannte Koordinaten bleiben in der Liste nummeriert, Kartenklick deaktiviert; Offline-Hinweise enthalten Nummern. Deutsche Abschnitte und Flüge bleiben unnummeriert. Fährlinien, Verkehrsmittelsymbole, Startillustration, Daten, Importe und SW unverändert. Erneuter Abruf und statische Prüfung der gemeinsamen Nummerierungslogik bestanden; vollständige Skriptsyntax, DOM, Markerüberlappung, Deployment und iPhone-Test offen. HTML-Blob 2e9afbf285e1dddc9089c09ac592dd04c76de45c.


### 2.0.40–2.0.42 – Kartenmarker und Unterkunftstelefone
spreadRouteLabels entzerrt Zielmarker in Bildschirmkoordinaten, online mit Neuberechnung bei Zoom, Bewegung und Größe, offline mit SVG-Verbindungslinien. 2.0.42 verwendet feinere radiale Suchschritte und zIndexOffset 10000 für Nummernmarker. Screenshot 2.0.40 bestätigt verbesserte Abstände, aber Überdeckung bei Victoria; erneute Sichtprüfung offen. stayPhoneLink zeigt vorhandene Telefonnummern in Tagesplanung und Unterkunftsdetails als tel-Link, sofern plausibel; gespeicherte Werte bleiben unverändert. Fehlende Nummern separat ergänzen, keine privaten Daten im Repository. Keine Firestore-, Import- oder SW-Änderung. Erneuter Abruf 2.0.42 bestätigt; vollständige Syntax-, DOM-, iPhone- und Offline-Prüfung offen. HTML-Blob b111642d6de63f394523c1eb8407ff6186bded28.


### 2.0.43 – Ergänzende Unterkunftstelefone
Screenshot bestätigt Lesbarkeit aller 19 Nummern in 2.0.42. publicStayPhone ergänzt in der Leseansicht fehlende Telefonnummern für 14 bekannte Unterkunftsnamensgruppen anhand normalisierter Namen; gespeicherte Phone-Werte haben Vorrang. Öffentliche Kontaktangaben mit Quellenhinweisen im Code; keine Änderung privater Firestore-Daten, Importe oder SW. Unbekannte Namensvarianten und Aktualität der Telefonnummern bei Reisebeginn erneut prüfen. Keine vollständige Live-Daten-, Syntax-, DOM- oder Offline-Prüfung. HTML-Blob 355fb40a3132fa49af1a51f962c2f964b8598b7a.


### 2.0.44 – Buchungsdetails
Code-Commit 8584fb93f062b460ba96061c3f6278141e4ee717: Aufzählungen in Buchungsdetails und redundante Stellplatzwünsche ausblenden. Vorgängerversion 2.0.44, HTML-Blob 18e12cacda70d31151b123982725a0259cc033f2. Kein zusätzlicher Funktionstest in diesem Entwicklungsschritt.

### 2.0.45 – Integrierter Reisemodus (Tagesplanung)
openRegularPage unterscheidet reguläre Navigation über data-go/data-page von gezielten Sprüngen und dem App-Verlauf, die weiterhin showPage direkt verwenden. travelToday ermittelt das Datum in der Geräte-Ortszeitzone (in Kanada bei automatischer Zeitzoneneinstellung kanadische Ortszeit), begrenzt auf 17.07.–09.08.2027. Außerhalb bleibt die bisherige Auswahl erhalten. Bei geöffnetem Editor oder laufender Tagesoperation keine automatische Datumsänderung. Rote Tageskarte ergänzt nur für heute den Text Heute, bei Simulation Heute (Test). Unter Mehr / Reisemodus testen kann ein beliebiger Reisetag simuliert werden; Testdatum nur im Arbeitsspeicher, Rücksetzen oder Neustart beendet Simulation. Kein neues Layout, keine Änderung an Firestore, Häkchen, Importen, SW oder separatem HTML-Offlineexport. Bestehende lokale Offline-Leselogik genutzt, tatsächlicher Offline-Test offen. Fünf isolierte Datumsfälle anhand gleichwertiger Logik und erneuter HTML-Abruf bestanden; vollständige Skriptsyntax, DOM, Zeitzonenwechsel auf iPhone, Deployment und gezielte Rücksprünge praktisch offen. Code-Commit 381535b67d5192e1dc6cc1c0f30a34c0026f99a4; HTML-Blob 618a1c18a0b2d15848c8a2f595870614376b80c1. Weitere Reisemodus-Erweiterungen und Notfallübersicht separat.


### 2.0.46 – Reisemodus auf der Startseite
Nutzer bestätigt 2.0.45 auf iPhone; Datumsleiste funktioniert wie gewünscht, Wischen bleibt unverändert. renderHomeTravel ersetzt nur die Countdown-Karte während 17.07.–09.08.2027 oder bei aktivem Testdatum durch Reisetag, Datum, gespeicherten Tagesnamen und Link zur regulären Tagesplanung. Vorher Countdown bis 18.07., danach Abschlussanzeige. Geräte-Ortsdatum, Aktualisierung beim Öffnen der Startseite und Wiederaktivieren der sichtbaren App. Tagesname aus geladenem Tag oder lokaler Offline-Kopie und getDoc, ausstehender Tagespatch berücksichtigt; fehlender Titel bleibt verborgen. Request- und UID-Prüfung gegen verspätete Ergebnisse. Kein zusätzlicher Datenabruf außerhalb des Reisemodus. Keine Änderung an Karte, Kacheln, Datumsleiste, Firebase-Daten, Importen, Häkchen oder SW. Geschwindigkeitsoptimierung auf Nutzerwunsch zurückgestellt. Erneuter Abruf und statische Prüfung bestanden; vollständige Syntax, DOM, iPhone, Deployment und Offline-Test offen. Code-Commit b0f7faaa85555cb8bc4ace558c25c86901116cb1; HTML-Blob e6d094496f55bd32fbeb002e90c6d4dc95a5e315. Notfallübersicht nächster Schritt.


### 2.0.47 – Datumsleiste automatisch ausrichten
2.0.46 Startseite und direkter Tageslink per iPhone bestätigt; Nutzer meldet fehlende horizontale Ausrichtung. focusDayInList zentriert die ausgewählte Datumskachel nach loadDay bei sichtbarer Tagesplanung sowie beim regulären Reisemodus-Einstieg mit bereits geladenem Tag. Begrenzung auf Scrollbereich; kein vertikales Scrollen, freies Wischen bleibt möglich. Vier synthetische Berechnungstests bestanden, erneuter Abruf bestätigt. Vollständige Syntax-, DOM-, iPhone- und Offline-Prüfung offen. Keine Daten-, CSS-, Import- oder SW-Änderung. Code aeabab2fb984afb9d202d0ceadab0a40b5396ec1; HTML-Blob 253d6e57b7c48bacfa20ec34d81dc55b58c02b6e.


### 2.0.48 – Kleine Startoptimierung
2.0.47 Veröffentlichung laut Nutzer bestätigt, verzögertes Laden und zeitweise fehlendes Küstenbild beobachtet. SW behält bestehenden Cache-Namen; Bildabrufe liefern Cache-Treffer sofort, aktualisieren im Hintergrund per no-cache, bei fehlendem Treffer Netzwerkabruf; Installation ergänzt fehlende Bilder statt vorhandene erneut zu laden. HTML-Navigation und Firebase-SDK-Cache unverändert. scheduleOffline(15000) bei Auth-Start und Online-Ereignis, Standard 1500 ms nach Schreibvorgängen unverändert; manuelle Vorbereitung unverändert. Keine Änderung privater Daten, Auth, Importe, Häkchen oder Design. HTML und SW erneut abgerufen; vollständige Syntax-, Service-Worker-Laufzeit-, Deployment-, iPhone- und Offline-Prüfung sowie tatsächliche Zeitmessung offen. HTML-Commit 61e990855222d9b82c6ebf7ad27a0373b1016d96, Blob a6bd0efc6d5decd87eadf0fffb64891d9fea1e1a; SW-Commit 7a07fc6aeb007b21404048b19a6c9001bef27871, Blob 5fe68feaac500a11239886547ec3d39dbee5455e.


### 2.0.49 – Wichtige Reisekontakte
Nutzer bestätigt erheblich schnelleren Start in 2.0.48. Neue Seite contacts unter Mehr und im aktiven Reisemodus (auch Simulation). Statische BC-Notrufnummern 911, 811, Giftnotruf und englische Sprachhilfe; private Kontakte im UID-geschützten Dokument test-contacts mit items, stabiler id und String-Feldern Name, Category, Phone, Phone2, Email, Number, Address, Website, Note, Links. Max. 80 Kontakte/500000 serialisierte Zeichen. Import format kanada-2027-contacts, version 1, items; nur Ergänzung nach ID und normalisiertem Namen, transaktional. Bearbeitung prüft Altwerte, Ansicht-Modus und Offline sperren Schreiben. Lazy Load beim Seitenaufruf, UID/Epoch-Schutz, vorhandene Offline-Kopie bevorzugt zur Anzeige und bei Erfolg aktualisiert. prepareOffline, downloadTravel und restoreKeys umfassen 31 Dokumente; alte Sicherungen weiter zulässig, Wiederherstellung nur fehlender Dokumente. HTML-Offlineexport enthält neue Rubrik. Keine Kreditkartensperre oder Wildfire, keine privaten Angaben im Repository, keine SW- oder Regeländerung. Syntaxprüfung beider Skripte ohne Modulimporte und erneuter Abruf bestanden. Live-Firebase-Berechtigung, Import, DOM, iPhone, Offline und Deployment offen. Code 8d830a2a5616857b23acf23ce84a0f4f4bb8339c; Blob 440e418026776aac2c4a7c89c665b957da9a529b.


### 2.0.50 – Einheitliches Reisekontakt-Design
2.0.49 per Nutzer-Screenshot mit importierter Versicherungskarte auf iPhone bestätigt. Reisekontakte optisch an Highlights angepasst: Kategorienüberschriften, rote SVG-Symbole, Inter-Titel, helle kompakte Karten, rote Links, beschriftete Felder, Details mit Trennlinien und Chevron, hervorgehobene 911. Unbekannte Kategorien bleiben sichtbar. Keine Änderung an gespeicherten Daten, Import, Offline-Logik, SW oder anderen Seitenlayouts. Syntaxprüfung ohne Modulimporte und erneuter Abruf bestanden; visuelle iPhone-Prüfung, Deployment und Offline-Test offen. Code ee0aa3ea2a2ebea5daea59d110f947561258d746; Blob 0408f0630fa267c4ff977e09711516686854724e.


### 2.0.51 – Stichpunkte bei Reisekontakten
2.0.50 optisch per Nutzer-Screenshot bestätigt. rcNoteLines stellt jede nichtleere Hinweiszeile als Listenpunkt dar, entfernt vorhandene führende Aufzählungszeichen mit nachfolgendem Leerraum nur in der Anzeige und erhält automatische Zeilenumbrüche innerhalb eines Punktes. Auch Einzelhinweise als Stichpunkt; separate Links bleiben unverändert. Keine Änderung an gespeicherten Kontakten, Import, Offline-Logik, SW oder anderen Ansichten. Skriptsyntax ohne Modulimporte, fünf isolierte Textfälle und erneuter Abruf bestanden. Veröffentlichung, tatsächliche iPhone-Darstellung und Offline-Test offen. Code c7accac865dbacef87ba3cacb81d42e8895de9fb; Blob 73985d676f29ca2f59453cab97bd0e68921c9a88.


### 2.0.52 – Reisekontakt-Patch
Patch v1 erlaubt zusätzlich test-contacts ausschließlich für bestehende IDs und String-Feld Note (alter und neuer Wert String, neuer Wert max. 10000 Zeichen); keine Neuanlage oder Änderung anderer Kontaktfelder. Vor transaktionalem Schreiben validContacts auf Gesamtdokument anwenden; UID und Ansicht-Modus erneut prüfen. Altwertvergleich, Wiederholbarkeit und bestehende Patchformate erhalten. Keine privaten Daten im Repository, kein SW-Eingriff. Syntaxprüfung ohne Modulimporte, fünf isolierte Validierungsfälle und erneuter Abruf bestanden. Live-Import, Deployment und iPhone-Test offen. Code cd70a0da0ac22beab11ff2dcb157b06885506c63; Blob dc1ee5964543d45bf99e530e09c42d605eb27d5c. Private Inhaltsänderungen ausschließlich separat per Patch.


### 2.0.53 – Reisekontakte unter Checklisten
Erster Kategoriebutton vor clList, ohne Häkchen und Fortschrittszählung, öffnet bestehende Kontaktseite. Zugang unter Mehr entfernt; Startseitenlink im Reisemodus bleibt. Keine zusätzlichen Querverweise. Kontaktseite markiert Checklisten-Navigation aktiv. Bestehende Kontaktseite, Firebase, Import, Offline-Logik und SW unverändert. Syntaxprüfung ohne Modulimporte, statische Prüfung der zwei Zugänge, Reihenfolge, unveränderte Kontaktseite und erneuter Abruf bestanden. Deployment, iPhone- und Offline-Test offen. Code f417e48df197579b699a9d3b011b7d9dcaff88e1; Blob 70d79d3432ee99953e7869e102a5927f8b6f69ff.


### 2.0.54 – Check & Help
Startkacheltitel und textuelle Seitenüberschrift auf Check & Help geändert. Bilddateien, Kategorien, Kontaktzugänge, technische IDs, Fortschritt, Daten, Import, Offlineexport und SW unverändert. Eingebettete Schrift im bisherigen Banner nicht geändert. Exakter Rückersetzungsvergleich, Syntaxprüfung beider Skripte ohne Modulimporte und erneuter Abruf bestanden. Veröffentlichung und visuelle iPhone-Prüfung offen. Code fee9a95fa7e95ecd37e686eb8aae226b4e9bea92; Blob 4416d9e6a4361605e4daeac49de51e0904f714ea.


### 2.0.55 – Check & Help mit Reitern
Checklisten und Reisekontakte als zwei Reiter im vorhandenen booking-views-Design innerhalb der Checklisten-Seite. Standard Checklisten; Fortschritt und Aufgabenformular nur dort. Kontaktbereich mit unveränderten IDs verschoben; statischer Notruf und dynamische vorhandene Kategorien einzeln aufklappbar, rote Symbole, offene Gruppen bei Neurendern erhalten, bei Auth-Wechsel zurückgesetzt. Startseiten-Kontaktlink und bisheriger separater Zugang entfernt. Reiterwechsel bei sichtbaren Editoren oder laufender Kontakttransaktion gesperrt. Keine Daten-, Import-, SW- oder Regeländerung. Syntax beider Skripte und erneuter Abruf bestanden; vollständiger DOM-, Deployment-, iPhone- und Offline-Test offen. Code 8bda1abb2e0ecdbb988c36a25cadd82eca29873c; Blob fd92d6341c3ad1a4a509a97b023f33ead743705c.


### 2.0.56 – Feinschliff Reisekontakte
2.0.55 Kontaktreiter per iPhone-Screenshot sichtbar. Notruf & Soforthilfe mit explizit dimensioniertem rotem Telefon-SVG; Medizinische Hilfe nur in der Anzeige als Krankenhäuser & Ärzte bezeichnet (gespeicherte Kategorie unverändert). Kontakt-hinzufügen-Button volle Breite. Kontaktimport nach Mehr / Sicherung und Import / Erweiterte Importfunktionen verschoben, eigene Statusanzeige, ohne vorherigen Kontaktseitenabruf nutzbar; weiterhin transaktional ausschließlich fehlende Kontakte ergänzen, UID/Epoch, Online- und Ansicht-Modus-Schutz erhalten. Keine Änderung privater Daten, Häkchen, Importformat oder SW. Syntax beider Skripte und statische ID-/Positionsprüfung bestanden, HTML erneut abgerufen. Veröffentlichung, iPhone-Anzeige, tatsächlicher zentraler Import und Offline-Test offen. Code 1916bade19b2b1949aea13b57d911c58783ead8d; Blob 4567785fb91ed77cb811382c0bb4ded095cc311f.


### 2.0.57 – Notfall & Kontakte
Reiterbeschriftung in Check & Help von Reisekontakte auf Notfall & Kontakte geändert. Technische IDs, Importbezeichnung, Daten, Häkchen und Offline-Logik unverändert vorgesehen. HTML erneut abgerufen, beide Skripte syntaktisch geprüft (ohne Modulimporte). Veröffentlichung und iPhone-Sichtprüfung offen. HTML-Blob 7179b3536a10f32535e15b7d0031e2878b6b1361.
