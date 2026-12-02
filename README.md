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
## Anleitung Import in QGIS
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
<br>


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

