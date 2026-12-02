# TrafficSign-Scout
an app for collecting traffic signs and export to GIS

<br><br>
*erstellt mit Gemini Neon und Claude Opus 5.5*
<br><br><br>

## Umfang
- Mit Smartphone-Kamera das Straßenbild abscannen auf Verkehrszeichen
- Verkehrszeichen werden automatisch erkannt
- Verkehrszeichen werden mit der Bildtafel der Verkehrszeichen von Wikipeda abgeglichen.
- Manuell Verkehrszeichen hinzufügen
- Verkehrszeichen mit StVO-Nr., GPS-Koordinaten, Zeitstempel als CSV-Datei speichern
- kann in ein GIS-System importiert werden
<br><br><br>

## Screenshots
![TS_Kamera.jpg](TS_Kamera.jpg)
![TS_Tabelle.jpg](TS_Tabelle.jpg)
![TS_Katalog.jpg](TS_Katalog.jpg)
![TS_Setup.jpg](TS_Setup.jpg)
<br><br><br>
## Anleitung TrafficSign-Scout
### Vorbereitung
- Gemini API-Key erstellen (https://aistudio.google.com/docs/api-key)
- HTML-Datei unter Releases herunterladen
- HTML-Datei mit Google Chrome Browser starten
- Berechtigung für Standort erteilen
- Unter "Setup" den Gemini API-Key eintragen, optional "Verbindung testen"
<br><br>
### Kamera
- Kamera starten
- "mit "Auto" die automatische Erfassung starten
- stattdessen können auch einzelne Kameraszenen (Scan) oder gespeicherte Fotos (Foto) gescannt werden.
- kurz warten, bis Scan erfolgt ist
- erkannte Verkehrszeichen werden mit der Bildatfel von Wikipedia abgeglichen, mit StVO-Nr. dargestellt und in Reiter "Tabelle" gespeichert.
<br><br>
### Tabelle
- alle Verkehrszeichen werden hier mit mehreren Attributen gespeichert 
- Verkehrszeichen können nach Nr., Name und Kategorie gesucht werden
<br><br>
#### Attribute
- Nr.
- Zeitstempel
- StVO-Nr.
- Bezeichnung
- Kategorie
- Breitengrad [Y-Koordinate]
- Längengrad [X-Koordinate]
- Genauigkeit
- Konfidenz  [Erkennungsgenauigkeit]
- Modus [KI über Gemini oder Offline]
- Bild-URL von der Wikipedia-Bildtafel 
<br><br>
### Katalog
- Übersicht über alle Verkehrszeichen der Wikipedia-Bildtafel
- Verkehrszeichen suchen
- Verkehrszeichen-Bibliothek kann aktualisiert werden
- manuell Verkehrszeichen hinzufügen


<br><br><br>
## Anleitung CSV-Import in QGIS
### 1. CSV-Datei als Punktlayer importieren
1. Öffne in QGIS Layer → Layer hinzufügen → Getrennte Textdatei als Layer hinzufügen… (Strg + Umschalt + T).
2. Wähle deine neue verkehrszeichen_....csv aus (Codierung: UTF-8, Trennzeichen: Semikolon oder Komma wie in StVO-Scout eingestellt).
3. Stelle unter Geometriedefinition → Punktkoordinaten ein:
    X-Feld: Laengengrad
    Y-Feld: Breitengrad
    Geometrie-KBS: EPSG:4326 - WGS 84
4. Klicke auf Hinzufügen und Schließen.

### 2. Verkehrszeichen-Symbole hinzufügen
1. Mache einen Doppelklick auf den neuen Layer im Bedienfeld Layer und wechsle links in den Reiter Symbolisierung.
2. Klicke oben im Symbolbaum unter "Markierung" auf "Einfache Markierung".
3. Ändere rechts das Dropdown Symbollayertyp von "Einfache Markierung" auf "Rasterbild-Markierung".
4. Klicke ganz rechts neben dem Eingabefeld für den Dateipfad/URL auf das kleine Datendefinierte Übersteuerung-Icon.
5. Wähle im Untermenü Feldtyp: Zeichenkette → Bild_URL.
    Kontrolle: Das Symbol leuchtet nun gelb/orange und zeigt an, dass QGIS für jeden Punkt automatisch die jeweilige Wikipedia-Grafik lädt.
6. Passe die Größe (Breite/Höhe) z. B. auf 7 mm oder 8 mm an und klicke auf OK.

### 3. Optional
Wenn du zusätzlich beim Überfahren mit der Maus (Kartenhinweise aktivieren in der Werkzeugleiste) eine Vorschau inkl. StVO-Nummer und Name sehen möchtest, trage unter Layereigenschaften → Anzeige → HTML-Kartenhinweis ein: <br>
```html
<div style="text-align:center; font-family:sans-serif;">
  <img src="[% "Bild_URL" %]" width="64"><br>
  <b>StVO [% "StVO_Nummer" %]</b><br>
  [% "Bezeichnung" %]
</div>
```
<br><br><br>

## Anleitung SHP-Import in QGIS
### 1: Shapefile in QGIS laden
1. Entpacke die heruntergeladene .zip-Datei vollständig in einen lokalen Ordner (wichtig: .shp, .shx, .dbf, .prj, .cpg und .qml müssen im selben Ordner liegen).
2. Ziehe die .shp-Datei per Drag & Drop aus dem Explorer in das QGIS-Kartenfenster (oder über Layer → Layer hinzufügen → Vektorlayer hinzufügen…).
3. Prüfe kurz in der Attributtabelle (F6), wie die Spalte für die Blickrichtung im Shapefile heißt (wegen der 10-Zeichen-Begrenzung von DBF-Dateien heißt sie dort in der Regel Blick_Grad oder BlickGrad).

### 2: Verkehrszeichen-Symbol nach Blick_Grad drehen
1. Öffne per Doppelklick auf den Layer die Layereigenschaften und wechsle links in den Reiter Symbologie.
2. Wähle oben im Symbolbaum deinen Symbollayer aus (z. B. Rasterbild-Markierung oder SVG-Markierung mit dem StVO-Verkehrszeichen).
    Tipp: Wenn du zusätzlich die Blickrichtung als kleinen Pfeil unter dem Schild sehen möchtest, klicke auf das grüne + (Symbollayer hinzufügen), wähle Einfache Markierung mit einer Pfeil-/Dreieck-Form und schiebe diesen Layer unter das Schild.
3. Scrolle in den Einstellungen des Symbollayers zum Feld Drehung (0,0 °).
4. Klicke ganz rechts neben Drehung auf das Symbol für die Datendefinierte Übersteuerung (⍈ / Viereck mit Pfeil) und wähle Feldtyp: int/double → Blick_Grad (bzw. BlickGrad).
    Kontrolle: Das Icon leuchtet nun gelb/orange.

### 3: Drehwinkel-Logik prüfen (Kompasskurs vs. Schild-Vorderseite)
1. Je nachdem, wie du die Ausrichtung auf der Karte darstellen möchtest, gibt es in QGIS eine hilfreiche Feinjustierung:
    Direkt ("Blick_Grad"): Das Symbol dreht sich im Uhrzeigersinn exakt in die Richtung, in die deine Smartphone-Kamera beim Fotografieren geschaut hat (0° = Norden/oben, 90° = Osten/rechts, 180° = Süden/unten, 270° = Westen/links).

2. Um 180° gedreht (("Blick_Grad" + 180) % 360): Wenn du darstellen möchtest, in welche Fahrtrichtung das Verkehrszeichen wirkt (da das Schild dir beim Fotografieren ja entgegenblickt), klicke bei Drehung → Datendefinierte Übersteuerung → Bearbeiten… und trage diesen Ausdruck ein:
```html
("Blick_Grad" + 180) % 360    
```
3. Rotationsbezug fixieren: Stelle unter Layereigenschaften → Symbologie → Erweitert (unten rechts) → Symbolrotation sicher, dass die Drehung auf Karte (nicht Anzeige) bezogen ist, falls du die Karte selbst drehst.

### 4: Übernehmen & speichern
1. Klicke auf OK. Alle Verkehrszeichen auf der Karte sind nun exakt entsprechend der gemessenen Blickrichtung ausgerichtet.
2. Optional kannst du die Ausrichtung als eigenen Layerstil sichern (Stil → Stil speichern…), um sie jederzeit wiederzuverwenden.

<br><br><br>
## Hinweise
### Datenschutz
Beim Laden der Seite werden IP-Adressen an Google Fonts / Tailwind CDN sowie bei aktiver KI-Erkennung Kamerabilder an die Google Gemini API übertragen.

### Quellen
Als Quelle für die Verkehrszeichen dient die "Bildtafel der Verkehrszeichen in der Bundesrepublik Deutschland seit 2017"
https://de.wikipedia.org/wiki/Bildtafel_der_Verkehrszeichen_in_der_Bundesrepublik_Deutschland_seit_2017
bzw. https://commons.wikimedia.org .
Die App lädt die Grafiken der Verkehrszeichen dynamisch über die MediaWiki-API und commons.wikimedia.org/wiki/Special:FilePath/.... 
Durch den eingebauten 7-Tage-Cache in der App werden die Server geschont.

