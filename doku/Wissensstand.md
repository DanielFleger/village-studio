# Wissensstand: Stronghold Crusader, KI-Dörfer und Speicher

Alles, was wir über das AIV-System herausgefunden haben — mit Beleglage. Der
Sinn dieser Datei: nichts zweimal herausfinden, und nie eine Vermutung für
gesichert halten.

**Stand: 29.08.2026**

## Wie zu lesen

| Marke | Bedeutung |
|---|---|
| **belegt** | Aus zwei unabhängigen Quellen bestätigt, oder an vielen echten Dateien gemessen. Darauf kann man bauen. |
| **gemessen** | An echten Dateien nachgezählt, aber ohne zweite Quelle. Sehr zuverlässig, könnte in Sonderfällen abweichen. |
| **abgelesen** | Steht so in der Ghidra-Referenz oder in der exe. Zuverlässig, aber im laufenden Spiel nicht gegengeprüft. |
| **vermutet** | Plausibel hergeleitet, aber nicht geprüft. **Nicht darauf verlassen.** |
| **widerlegt** | War einmal unsere Annahme und ist falsch. Steht hier, damit der Irrtum nicht wiederkommt. |

---

## 1. Das Dateiformat

| Aussage | Marke | Beleg |
|---|---|---|
| 2036 Byte Verzeichnis, dann Abschnitte; je Abschnitt Länge, ID, Gepackt-Kennung, Offset | **belegt** | Sourcehold-Projekt und alle 152 Dateien hier gelesen |
| Immer 14 Abschnitte, IDs 2001–2014 | **gemessen** | 152 Dateien |
| Packung ist PKWare-DCL-Implode, nicht zlib; 12 Byte Kopf mit Länge, Länge, CRC32 | **belegt** | Sourcehold plus eigener Ent- und Packer, Rundlauf über 152 Dateien |
| Abschnitte 2004, 2005, 2007, 2008, 2013 sind **immer** gepackt, alle anderen roh | **gemessen** | 129 Originaldateien, davon 111 aus dem Spiel — kein Gegenbeispiel |
| Abschnitt 2009 ist der größte benutzte Bauschritt **plus eins** | **gemessen** | 146 von 148 Dateien; die zwei Ausnahmen hatte unser eigenes Werkzeug falsch geschrieben |
| Abschnitt 2010 ist der Schritt, den der Editor beim Öffnen zeigt; meist gleich 2009 | **belegt** | 100 von 128 Dateien. Die Abweichler sind offenbar der Stand, bei dem der Autor zuletzt aufgehört hat. **Wer 2009 ändert, muss 2010 mitziehen** — sonst meldet der Editor eine Schrittzahl, die es in der Datei gar nicht gibt |
| Lücken in der Bauschritt-Folge sind erlaubt | **belegt** | `nocturne_rat1.aiv` hat 562 Lücken, `Brandon.aiv` 86 — beides echte, benutzte Dateien |
| Bauschritt 1 enthält Kartenrand, Bergfried und Baufläche zusammen | **gemessen** | 144 von 152 Dateien. Ausnahmen: 5-mal ohne Kartenrand, 2-mal `[1,20]`, 1-mal nur `[1]` |
| Die Baufläche (Nr. 2) trägt eigene Bauschrittnummern, in Rotkäppchen bis 961 | **gemessen** | Wer eine KI bei Schritt N stoppen will, muss sie mitstreichen |
| Ein Bauschritt ist ein Bauwerk, keine Kachel | **belegt** | 81 Schritte mit Nr. 93 belegen je genau 4 Felder; ein Mauerzug dagegen 1 bis 27 |
| Pausenmuster ohne Pause: erster Eintrag 0, Rest -1 | **gemessen** | alle Abbot-Dateien |
| Der Bergfried steht im Gitter auf (43,43) bis (49,49) | **belegt** | 142 von 147 Dateien, und `setKeepOffsetAndOrientation` rechnet `keepX - 0x2B` = 43 |
| **Abschnitt 2004 ist die Kantenlänge des Bauwerks**, auf jedem seiner Felder — Wachturm 3, Hütte 4, Marktplatz 5, Bergfried 7, Kirche 9, Kathedrale 13 | **belegt** | 128 Dateien, für echte Gebäude ohne eine einzige Abweichung. Der bisherige Name „Gebäudegruppen" war irreführend |
| **Abschnitt 2005 ist die Lage des Feldes im Bauwerk**, als Ziffer 1–9: 1 oben links, 2 oben rechts, 3 unten rechts, 4 unten links, 5 obere Kante, 6 rechte, 7 untere, 8 linke, 9 innen | **belegt** | dieselbe Messung; bisher „Mauerkanten" genannt |
| Ohne passende 2004/2005 zerfällt ein Gebäude in Einzelfelder — ein 3×3-Holzfäller wird zu neun Holzfällern | **belegt** | im Editor gesehen, und nach der Korrektur im Editor gegengeprüft: Gebäude erscheinen wieder als ein Stück, die Schrittzahl bleibt über mehrfaches Öffnen und Blättern stabil |
| Mauerwerk trägt in 2004 mal 0, mal 1 — die Regel dahinter ist unbekannt | **offen** | Zwei Hypothesen gemessen und beide widerlegt: es hängt weder an der Länge des Mauerzugs noch an der Position darin (37,7 % Treffer). Über 128 Dateien überwiegt die 1. Bedeutungslos ist der Wert nicht — `applyAIV`, `rotateAIV` und `computeAIVPlacementFit` lesen ihn. Die Umriss-Prüfung im Werkzeug lässt hier deshalb beides gelten |
| Gräben und Baufläche folgen in 2004/2005 einer eigenen Logik | **offen** | Gräben tragen 2 oder 3 und haben einen Umriss |

## 1b. Das Kartenformat (.map)

| Aussage | Marke | Beleg |
|---|---|---|
| `.map` beginnt mit `FFFFFFFF`, dann u32 Größe der Vorschau, dann die Vorschau als gepackter Abschnitt (entpackt, gepackt, CRC32, Daten) | **belegt** | Sourcehold `structure/map_structure.h`, an 113 Spielkarten nachgelesen |
| Die Packung ist dieselbe PKWare-DCL-Implode wie bei `.aiv` — `lib/blast.js` liest sie unverändert | **gemessen** | alle 113 Karten des Spiels entpackt, entpackte Länge stimmt jedes Mal mit der angekündigten überein |
| Die Vorschau ist **200×200 Punkte senkrecht von oben**: 512 Byte Farbtafel (256 Einträge zu 16 Bit, 5-5-5) und danach 40.000 Byte Punktnummern | **gemessen** | 40.512 Byte entpackt bei allen 113 Karten; das Bild ist im Werkzeug sichtbar richtig (Sand, Gras, Fels, Oasen an plausibler Stelle) |
| Danach folgen Beschreibung, vier einfache Abschnitte und ein Verzeichnis mit 150 Plätzen | **abgelesen** | `map_structure.h`; selbst noch nicht durchgelesen — meine eigene Abtastung der Kette bricht nach der Vorschau ab |
| Eine Karte hat **114 Abschnitte**, IDs 1001–1118, im Verzeichnis mit 150 Plätzen (4 Byte Verwaltung mehr als in `map_structure.h` steht: 3036 statt 3032) | **gemessen** | `A Friend Indeed.map` durchgezählt |
| Das Kachelgitter der Karte hat **80.400 Felder**, nicht 400×400. Die Abschnitte sind genau 80.400 · 1, · 2 oder · 4 Byte groß | **gemessen** | Alle Abschnittslängen sind 80.400, 160.800 oder 321.600. 80.400 = 400 · 201 |
| Wie das 100×100-Dorfraster auf der Karte liegt | **belegt** (06.09.2026) | Aus dem Programm gelesen und an 10,3 Millionen Dorffeldern durchgerechnet — siehe den Abschnitt „1b5. Wo das Dorf auf der Karte liegt". Die alte Zeile stand hier als offen und ist damit erledigt |

Nutzbar gemacht in `lib/karte.js` (`leseVorschau`, `vorschauAlsPng`) und in der
Oberfläche unter *Vorlage → Karte des Spiels wählen*. Der Server findet 189
Karten, die des Spiels und die der Plugins.

## 1b6. Das Gelände einer Karte zeichnen (06.09.2026)

**belegt**, aus dem Programm gelesen, von einem zweiten Leser mit einer
Blindprobe bestätigt.

> **Abschnitt 1001 trägt die fertige Bildnummer je Feld**, keinen Geländetyp.
> 2 Byte je Feld, 160.800 Byte = 80.400 Felder. Im Spiel ist das
> `TileMapState.GfxLayer`.

**Wie das belegt ist, ohne Raten:** In der EXE steht eine Adresstabelle
`DAT_MapSectionAddressArray` (`0x00b92a58`, 123 Einträge zu 16 Byte), die zu
jeder Abschnitts-ID die **Zieladresse im Speicher** nennt. Für 1001 steht dort
`0x01ae5688`; `DAT_TileMapState` liegt bei `0x01a93208`, `GfxLayer` bei
`+0x52480` — zusammen genau diese Adresse. Gegenprobe mit 1005:
`0x01a93208 + 0x29fa30 = 0x01d32c38`, und genau das steht in der Tabelle.
Damit sind alle Schichten benannt, nicht nur geraten.

| ID | Name im Spiel | Byte | was drinsteht |
|---|---|---|---|
| **1001** | `GfxLayer` | 2 | **die gezeichnete Bildnummer** |
| 1033 | `AlphaGFXLayer` | 2 | zweites Bild zum Überblenden; meist null |
| 1002 | `PillarGFXLayer` | 2 | Steilkanten, fast überall `tile_cliffs#0` |
| 1003 | `LogicLayer` | 4 | Art des Feldes als Bitfeld (Wasser, Fels, Erz) |
| 1037 | `Logic2Layer` | 1 | dasselbe, zweiter Satz |
| 1036 | `MacroLayer` | 2 | zu welchem Geländefleck ein Feld gehört — **keine** Bildnummer |
| 1005 / 1045 | `HeightLayer` / `DefaultHeightLayer` | je 1 | Höhe |
| 1008 | `RandomLayer` | — | steht in der Tabelle, wird aber in **keiner** der 143 Karten gespeichert |

Dass der Zufallswert fehlt, passt ins Bild: **Die Karte legt das Ergebnis ab,
nicht die Zutaten.** Deshalb steht in 1001 schon die fertige Nummer.

**Vom Wert zum Bild.** Die Nummer zählt über **alle** `.gm1` durch, in der
Ladereihenfolge der EXE:

* `loadGmFiles` (`0x00455c60`) geht die Namensliste ab `0xb601c0` durch
  (Schrittweite 1000 Byte, Abbruch beim Namen „null"), setzt
  `GMTotalPicturesProcessed[gmID]` auf den bisherigen Zähler und addiert die
  Bildzahl aus dem Dateikopf (@12). **Der Zähler startet bei 1.**
* `renderGM` (`0x00455300`) greift auf `GMTotalPicturesProcessed[gmID] + bildNr − 1` zu.
* Daraus: **0-basierter Platz = Wert aus 1001 minus 1.** Die Datei ist die,
  deren Summenbereich den Platz enthält; die Bildnummer ist Platz minus
  Summenanfang. Wert 0 heißt „kein Bild".
* Gezeichnet wird wie ein Gebäudeteil (Datenart 3): die ersten 512 Byte sind
  die Rautenkachel 30×16, der Rest ein TGX-Aufbau, den `kachelVersatz` anhebt
  (Fels, Busch). Lage: `x = 15·(sx−sy)`, `y = 8·(sx+sy)`, von hinten nach vorn.

**Verteilung über 143 Karten und 11.497.200 Felder:** keine Bildnummer außerhalb
ihrer Datei, kein Feld ohne Bildplatz. `tile_land_macros` 6.866.151,
`tile_land8` 3.167.958, `tile_sea_new_01` 435.802, `tile_sea8` 372.060,
`tile_rocks8` 366.766, `tile_land3` 176.379.

**Die Blindprobe, die es entscheidet:** Eine Karte hat **elf** Abschnitte mit
2 Byte je Feld — die Größe allein beweist nichts. Derselbe Ausschnitt aus 1002,
1033, 1036 und 1004 gezeichnet ergibt Steilkanten, Nullen, Farbrauschen mit
zufälligen Soldatenbildern und Gebäudekacheln. **Nur 1001 gibt Gelände.**

**Das Verzeichnis der `.map`**, nebenbei mitgemessen: Es beginnt beim u32-Wert
1001 und hat drei Felder zu je 150 u32 (IDs, Ja/Nein, Versätze), dann 4 Byte,
dann die Daten; je Abschnitt 12 Byte Kopf (entpackt, gepackt, Prüfsumme). Das
Ja/Nein-Feld ist verlässlich: 6781 von 6781 Ja-Abschnitten ließen sich
entpacken, kein einziger Nein-Abschnitt. Von 114 Verzeichniseinträgen tragen
über alle Karten nur **50 IDs** wirklich Daten.

**Zwei offene Stellen, ehrlich getrennt:**

1. **Der Versatz 21.** Ab Listenplatz 149 liegt der Zähler des Spiels um 21
   Bilder unter der Summe aus EXE-Liste und Dateiköpfen. Die Zahl ist an
   11,5 Millionen Feldern angepasst und ein scharfes Minimum (20 → 26.833
   unpassende Felder, 21 → 2.064, 22 → 2.096), und sie tut nachweislich Arbeit:
   ohne sie landen Meeresfelder in Menügrafik. **Warum 21, ist ungeklärt.**
2. **Der Vorschau-Versatz.** Die Zuordnung Vorschaupunkt → Feld
   (`x = px+py`, `y = py−px+199`) stimmt auf **82 von 113** Karten. Auf 31
   sitzt das Feld zwei Spalten weiter (`x = px+py+2`), darunter Rock Face,
   Cyclades, The Dunes, Edessa, Antioch. Das ist vermutlich derselbe Versatz,
   der in Abschnitt 1b5 offenblieb.

Nutzbar in `lib/gelaende.js` und `lib/karte.js` (`leseAbschnitte`,
`abschnittsDaten`, `leseGfxSchicht`); zum Ansehen
`node _zeige_gelaende.js "<karte.map>" <px0> <py0> <kante> "<ziel.png>"`.

**Wozu das gut ist, über die Anzeige hinaus:** Wer einen eigenen Karteneditor
bauen will, braucht genau diese Zuordnungen — welche Schicht was trägt und wie
eine Zahl zu einem Bild wird.

---

## 1b7. Das echte Gelände unter der 2.5D-Ansicht des Toolkits (07.09.2026)

**gemessen.** Das Zeichnen selbst steht in 1b6 und ist dort **belegt**; neu ist
hier nur, wie es in die Burgansicht des AI-Toolkits kommt und wie groß es dabei
werden darf.

Im Toolkit steht neben der Kartenauswahl ein Knopf, der zwischen zwei Böden
umschaltet — er zeigt an, was gerade liegt:

| Knopf | was darunterliegt | woher |
|---|---|---|
| **Preview** | ein Farbpunkt je Feld | das 200×200-Vorschaubild, das in jeder `.map` steckt |
| **Terrain** | die echten Kacheln des Spiels | Abschnitt 1001 plus die Baumliste, wie in 1b6 |

### Die Größe war der Knackpunkt

Ein Feld ist beim Spiel 30 Punkte breit und 16 hoch, und ein Vorschaupunkt ist
genau ein Feld. Daraus folgt die Rechnung, die vor dem Bauen stand:

| Was | Punkte | roh | als PNG |
|---|---|---|---|
| ganze Karte in Kachelauflösung | 6000×3200 = 19,2 Mio | 76,8 MB | nicht machbar |
| Rahmen um das 100×100-Dorf | 3030×1616 = 4,90 Mio | 18,7 MB | **5,07 MB** gemessen |
| nur die Raute darin, Rest durchsichtig | 2,45 Mio sichtbar | — | **3,02 MB** gemessen |

Die Raute reicht, weil die Ansicht den Grund ohnehin an ihr abschneidet
(`paintGround` klippt auf das 100×100-Viereck). Alles außerhalb wäre gemalt und
nie zu sehen. Das Dorf deckt 5.000 der 40.000 Vorschaupunkte einer Karte ab —
ein Achtel.

**Warum ein Bild und nicht viele Kacheln:** in 10×10-Punkt-Kacheln zerlegt
bräuchte man 76 der 100 Kacheln (eine fällt nur weg, wenn sie ganz außerhalb
der Raute liegt). Das spart ein Viertel der Punkte und kostet 76 Bilder statt
einem. Nicht die Mühe wert.

Gemessen über fünf Karten (A Friend Indeed 3,02 · Crete Peninsula 2,77 ·
Cactus Valley 3,60 · A Mighty Oasis 3,58 · Canyons 3,25 MB): Zeichnen
197–317 ms, Packen 193–254 ms. Im Toolkit von Anfang bis Ende
**383–411 ms** je Ruf, die `data:`-Adresse **4,10–4,31 MB**. Deflate-Stufe 9
brachte gegenüber Stufe 6 keinen messbaren Gewinn (gleiche Größe auf zwei
Nachkommastellen), also bleibt es beim vorhandenen PNG-Schreiber.

> **Das Bild darf nicht in `localStorage`.** 3 MB PNG sind gut 4 MB Text,
> `localStorage` hält üblicherweise 5 MB für alles zusammen — die gemerkte
> Karte läge danach nicht mehr drin. Gemerkt wird nur, **dass** der Nutzer das
> Gelände sehen will; das Bild wird beim nächsten Start neu geholt.

### Dass es an derselben Stelle liegt wie die Vorschau

Vorschau und Gelände sind Ausschnitte **desselben** Rasters. Beide werden
darum von einer einzigen Rechnung hingelegt (`mapImageRect`), und die Vorschau
ist nur ihr Sonderfall „Ausschnitt ab 0,0 über 200 Punkte". Ein Feld des
Geländes sitzt bei `15·(x−y)` / `8·(x+y)`; für den Vorschaupunkt `(px,py)` sind
das `30·px−2985` und `16·py+1592`, also genau der Punkt `(px−px0, py−py0)` im
Bild.

Nachgemessen, nicht geglaubt — Wasser ist das scharfe Merkmal, weil es in
beiden Quellen eindeutig ist:

1. **Mein Bild gegen den GfxLayer.** Für jeden 30×16-Block wird gefragt, ob er
   ganz Wasser ist, und mit der gm-Datei des Feldes verglichen, das die Formel
   dort nennt. Ergebnis auf vier Karten (Cyclades, A New Land, Antioch, Crete
   Peninsula): Versatz (0,0) gewinnt jedes Mal — auf Cyclades mit 96,51 %. Der
   Test in `tests/iso-view.test.js` fordert zusätzlich, dass **jeder** der
   sechs Versätze um ein Feld schlechter abschneidet; sonst misst er nichts.
2. **Der Bergfried als Maßstab.** Seine 7×7 Felder stehen auf den Punkt genau
   im Gebäudefeld, und er sieht auf jeder Karte gleich aus. Über 486
   Bergfriede auf 96 Karten, 11.900 Vorschaupunkte: bei Versatz (0,0) haben
   **57,1 %** dieser Punkte dieselbe Farbe, beim nächstbesten der 49 geprüften
   Versätze nur 48,0 %. Die Formel aus 1b5 ist also die richtige.

### Was dabei offenblieb

**offen.** Der in 1b6 notierte Versatz von zwei Spalten auf 31 Karten ist von
dieser Seite noch einmal bestätigt worden, aus einer anderen Richtung: misst
man, wie gut die Farbnummer der Vorschau die gm-Datei des Feldes vorhersagt
(Reinheit der Kreuztabelle, ohne jeden Schwellwert), so gewinnt auf **55 von
113** Karten der Versatz (0,0) und auf **31** der Versatz „zwei Spalten
weiter" — dieselbe Zahl 31 wie in 1b6, und dieselben Karten (Cyclades,
Antioch). Der Sieger ist je Karte deutlich, 3 bis 5 Punkte vor dem Zweiten.

Was das für den Umschalter heißt: **auf diesen 31 Karten liegen Preview und
Terrain um ein Feld auseinander.** Das Gelände ist dabei das richtige — es kommt
aus derselben Schicht, aus der das Spiel zeichnet, und passt zum Startplatz aus
dem Gebäudefeld. Die Vorschau ist die, die daneben liegt. Woher der Versatz
kommt, ist weiter unbekannt.

Zwei Sackgassen, damit sie niemand zweimal geht:

* **Mittlere Farben vergleichen sagt nichts.** Vorschau und Gelände haben
  eigene Farbtafeln; der Abstand wird von einem festen Farbstich beherrscht,
  und Nachbarfelder sehen einander ohnehin ähnlich. Der Unterschied zwischen
  richtigem und falschem Versatz lag unter 2 %, mit falschem Sieger.
* **„Wie stark hebt sich der Bergfried von seinem Ring ab" ist der falsche
  Maßstab.** Das belohnt jede Farbkante, nicht den Bergfried: der Sieger lag am
  Rand des Suchfensters (41 % der Blöcke bei (2,2)). Erst die Frage „ist die
  Farbe **über alle Karten hinweg dieselbe**" trennt sauber.

### Wo der Code steht

`AI-Toolkit/src/node/game-map.js` (`readMapTerrain`, `renderTerrain` — das
Lesen der gm-Dateien ist aus `VillageStudio/lib/gm1.js` und `lib/gelaende.js`
übernommen, damit das Toolkit kein Fremdmodul nachlädt),
`src/js/iso-geometry.js` (`mapImageRect`, `villageWindow`),
`src/js/iso-view.js` (`setMapMode`, `setTerrain`, `groundPicture`),
`src/js/castle-editor.js` (`ensureTerrain`).

Der Abschnittsleser des Toolkits (`readSection`) und der von VillageStudio
(`abschnittsDaten`) liefern **byteweise dasselbe**: geprüft an den Abschnitten
1001, 1004 und 1014 über alle 113 Karten, 339 von 339 gleich, keine Abweichung.
Deshalb gibt es im Toolkit nur einen Leser und keine zweite Kopie.

---

## 1b8. Gegenprobe zu 1b7: was von außen nachgemessen wurde (07.09.2026)

**gemessen.** Abschnitt 1b7 ist von einer zweiten Seite geprüft worden, mit
eigenen Verfahren, anderen Karten und anderen Startplätzen. Was dabei hielt und
was noch offen ist:

### Was hielt

* **Der Anker sitzt richtig.** Auf allen 21 geprüften Startplätzen von
  Cyclades, Antioch, A Friend Indeed und Crete Peninsula tragen die 49 Felder
  ab `(keep.x, keep.y)` im GfxLayer **49 von 49** Bildern aus `tile_castle`.
  Der Bergfried, den die Karte mitbringt, liegt also genau auf Dorffeld
  (43,43)–(49,49). Im gezeichneten Bild liegt er innerhalb der vier
  eingezeichneten Eckpunkte (Cyclades, Startplatz 2).
* **Der Versatz auf 31 Karten stimmt, und das Gelände ist die richtige Seite.**
  Unabhängig nachgemessen mit gegenseitiger Information zwischen dem Farbwert
  eines Vorschaupunkts und der gm-Datei des Feldes, das die Formel dort nennt —
  alle 113 Karten, alle 40.000 Punkte, ohne Schwellwert und ohne Wasser als
  Merkmal. Ergebnis: auf **33** Karten gewinnt ein anderer Versatz als (0,0)
  mit mehr als 5 % Abstand, davon **31** der Versatz „zwei Spalten weiter",
  Cyclades und Antioch darunter. Dieselbe Zahl, dieselben Karten wie in 1b6
  und 1b7.
* **Ein Rahmen für alle Karten.** Über **503** Fälle (113 Karten × jeder
  Startplatz, Karten ohne Startplatz mit der Mitte) ist das Bild **immer**
  3030×1616 Punkte. Eine „größte Karte" gibt es nicht — jede `.map` hat
  dieselbe 200×200-Vorschau, und das Dorffenster ist immer 101 Punkte breit.
* **Der Sitzungsspeicher bleibt klein.** Im laufenden Programm gemessen: nur
  `castle.panels.v2` und `castleIsoMapMode` (7 Byte). Das Gelände liegt nicht
  darin.
* **Tests:** 233 Tests, 206 grün, 20 rot. Alle 20 sind ENOENT auf die
  fehlenden Ordner `web/`, `ucp-module/`, `tools/`, `examples/`, `dist/`,
  `ucp-ai-editor/`. `iso-view` + `iso-geometry` + `game-map` allein: 52 von 52
  grün.

### Was dabei aufgefallen ist

* **offen — Speicher.** Kontrollversuch im laufenden Programm, dieselbe Karte
  zehnmal neu gewählt: nur mit Vorschau wächst der Arbeitsspeicher aller
  Prozesse um **55 MB**, mit Gelände um **190 MB** (rund 19 MB je Kartenwahl).
  Das x und fünf erzwungene Aufräumläufe geben davon nur etwa **37 MB**
  zurück; nach zehn Kartenwechseln liegt das Programm rund **200 MB** über dem
  Start. Zweimal gemessen, gleiches Ergebnis. Arbeitsspeicher ist kein Beweis
  für festgehaltene Objekte — Chromium gibt Seiten nicht sofort zurück —, aber
  der Abstand zur Vorschau ist das Dreieinhalbfache und wächst gleichmäßig.
  Wer viele Karten durchsieht, sollte das im Blick behalten.
* **gemessen — „0 Felder ohne Bild" gilt nur für A Friend Indeed.** Über die
  503 Fälle haben **51** Felder, die der GfxLayer leer lässt (Wert 0), bis zu
  463 Stück (2,09 %). Die meisten liegen außerhalb der gezeichneten Raute; auf
  Cyclades, Startplatz 2, liegen **17** davon im 100×100-Dorf und bleiben dort
  durchsichtig.
* **gemessen — die Zeitspanne ist weiter als in 1b7 genannt.** Über alle 503
  Fälle: **233–525 ms** (Mittel 382 ms), `data:`-Adresse **2,07–4,93 MB**
  (Mittel 3,94 MB). Im laufenden Programm einmal 539 ms gemessen (Crete
  Peninsula, Startplatz 5).
* **vermutet — der Statustext bleibt stehen.** Schaltet man auf ein Gelände
  zurück, das schon geladen ist, meldet die Statuszeile weiter „Ground back to
  the quick preview of the map", obwohl das Gelände liegt. Kosmetisch.
* **Sackgasse, damit sie niemand zweimal geht:** zwei Aufnahmen des Fensters
  (einmal Vorschau, einmal Gelände) gegeneinander zu verschieben und die
  kleinste Abweichung zu suchen, misst **nicht** die Lage des Bodens — die
  Burg steht in beiden Aufnahmen an derselben Stelle und zieht das Ergebnis
  auf (0,0), auch auf einer der 31 verschobenen Karten. Ebenso stumpf ist der
  Vergleich mittlerer Helligkeiten zwischen Vorschaubild und Gelände: die
  Sieger wechselten bei unter 3 % Abstand.

---

## 1b9. Zeichenreihenfolge, Geländehöhe und die Frage nach dem Drehen (07.09.2026)

Anlass: drei Punkte aus dem Discord — Monsterfish sah in der 2.5D-Ansicht des
AI-Toolkits ein Torhaus vor einer Treppe liegen, wünschte sich eine drehbare
Ansicht und merkte an, dass die Höhen nicht wiedergegeben werden. Was davon
gebaut ist, was gemessen und was offenblieb, steht hier getrennt.

### Wie das Spiel sortiert — und warum ein Torhaus die Treppe verdeckte

**belegt**, aus dem Programm gelesen.

> `renderMap` (`0x004e8cf0`) sortiert **gar nichts**. Es läuft den Bildschirm
> Feld für Feld ab (`screenPointToTileNumber`, von hinten nach vorn) und malt
> je Feld, was dessen Schichten sagen. Ein mehrfeldriges Gebäude ist dabei
> kein Bild, sondern **n·n Bilder** — eines je Feld, jedes mit eigener Tiefe.

Der Beweis steht in `updateBuildingGraphicsLayer` (`0x00506370`): die Funktion
läuft über `constructionTileCount` Felder, holt zu jedem über
`getBuildingSizeIndexMappingData(feldNr, größe)` den Versatz
(`buildingX`/`buildingY`) und schreibt `GfxLayer[Feld]` **einzeln**. Und
`getBuildingSizeIndexMappingData` (`0x004f9880`) selbst gelesen:

```
constructionTileCount        = größe * größe
buildingX / buildingY        = DAT_BuildingSizeIndexMapping[größe][feldNr][0..1]
buildingRotationRelatedValue = [...][2] bei mapOrientation 0, [3] bei 2,
                               [4] bei 4, [5] bei 6
```

Die Bildnummer ist dann `GMTotal[Blatt] + spriteID + buildingRotationRelatedValue
+ größe² · ((variation − mapOrientation) & 7) − 1`. Also: **je Feld ein eigenes
Bild, und je Kartendrehung ein eigener Satz davon.**

**Was das für das Toolkit heißt.** Unsere Bilder sind ganze Gebäude, nicht
Teilbilder — Feld für Feld malen geht also nicht. Gebraucht wird eine Zahl je
Gegenstand, die dieselbe Reihenfolge ergibt. Bis zum 07.09.2026 stand in
`iso-geometry.js` `tiefe = gx + gy + 2·(n−1)` — die Diagonale durch die
**vordere Spitze** des Grundrisses. Richtig ist

```
tiefe = gx + gy + (n − 1)
```

also die Diagonale durch die **Ost- und die Südecke**, die breiteste Zeile des
Gebäudes. Durchgerechnet für quadratische Grundrisse: Gegenstand A (n Felder ab
x,y) liegt hinter B (Feld a,b), wenn a ≤ x−1 oder b ≤ y−1. Im ersten Fall ist
b ≤ y+n−1 (sonst berühren sich die Bilder auf dem Bildschirm gar nicht), also
a+b ≤ x+y+n−2 < x+y+n−1. Liegt B davor (a ≥ x+n), ist a+b ≥ x+y+n > x+y+n−1.
Für die y-Achse dasselbe, für zwei mehrfeldrige Bauten ebenso. Die Fälle, in
denen beide Richtungen zugleich gälten, sind genau die ohne Überlappung auf dem
Bildschirm — dort ist die Reihenfolge gleichgültig.

Das trägt, **weil ein Bild genau so breit ist wie sein Grundriss**: der Katalog
führt `breite = 32·n − 2`, an allen **322 Bildern** der 73 Einträge
nachgezählt, keine einzige Abweichung. Ein Bild, das
seitlich über seine Felder hinausragte, wäre davon nicht gedeckt.

**Am Bild bestätigt**, selbst angesehen: eine Szene aus großem Torhaus (7×7),
Treppe an seiner Ostseite und eckigem Turm (6×6) mit einer Mauer davor, durch
die echte `iso-view.js` gemalt. Vorher war die ganze Treppe hinter dem Torhaus
verschwunden und die Mauer vom Turm halb abgeschnitten; nachher stehen beide
davor. Bilder: `scratchpad/1_sortierung_vorher.png` und `…nachher.png`.
Test: „ein Bau verdeckt nichts mehr, was seitlich davor steht" in
`tests/iso-view.test.js`, mit Gegenprobe gegen die alte Zahl.

### Die Höhe des Geländes — die Tabelle ist gemessen

**belegt** (aus dem Programm) und **gemessen** (an allen Karten).

`renderMap` hebt jede Kachel um `heightBasedScreenYOffset[HeightLayer[Feld]]`
Punkte an. Was in dieser Tabelle steht, war offen — sie wird erst beim Laden
gefüllt, von `updateShowHiLayerOrResetChangedLayer` (`0x00501a20`). Diese
Funktion läuft über alle 256 Plätze und kennt vier Betriebsarten
(`DAT_TileMapState.refreshCertainTileMap`):

| Wert | was die Tabelle bekommt |
|---|---|
| 1 | `(h >> 2) + 1` — die abgesenkte Ansicht |
| **2** | **`h`** — die normale Ansicht |
| 3 / 4 | die Zwischenschritte, die von der einen zur anderen wandern |

**Welche gilt normalerweise: 2.** `Constructor_TileMapState` (`0x00515f40`)
setzt `refreshCertainTileMap = 2`, und geschrieben wird das Feld außer dort nur
noch von `triggerLoweredView` (`0x004f6fd0`). Also:

> **Hebung in Bildpunkten = HeightLayer[Feld], eins zu eins.**

Gegenprobe im selben Programm: dieselbe Funktion schreibt danach
`ShowHiLayer[i] = tabelle[HeightLayer[i]]`, und die Zieladresse liegt `0x4e840`
über dem HeightLayer — genau der Abstand der beiden Felder in der Struktur
(`HeightLayer +0x29fa30`, `ShowHiLayer +0x2ee270`).

**Gemessen an allen 189 Karten, 15.195.600 Feldern:** Höhe 8 auf 72,9 % (der
ebene Grund), 130 auf 7,1 %, 0 auf 7,1 %, 80 auf 3,0 %; größter Wert 140 auf
Rock Face. Über **878 Startplätze** ist der Unterschied zwischen höchstem und
tiefstem Feld im 100×100-Dorf im Mittel **64 Punkte** — vier Kachelhöhen —, und
**genau ein** Startplatz von 878 ist völlig flach. Flach zeichnen war also
nicht „fast richtig", sondern falsch. (Die ältere Angabe „79,4 % auf Höhe 8,
7,2 % auf 0" aus 1b6 bezog sich auf einen kleineren Kartensatz; die
Größenordnung stimmt.)

**Die Steilkante gehört dazu.** Ohne sie stünde jede erhöhte Kachel auf nichts.
`renderMap` zeichnet dafür `PillarGFXLayer` (Abschnitt 1002), aber nur wo die
Hebung nicht null ist, mit `BlitMapImageWithVerticalClip` (`0x00453b00`): ein
30 Punkte breiter Streifen, der **9 Punkte** unter der gehobenen Kachel
anfängt und genau so viele Zeilen hoch ist wie die Hebung; reicht das Bild
nicht, fängt es von vorn an. Die Streifen liegen in `tile_cliffs` — 30×167,
9600 Byte = 160 Zeilen zu 60 Byte, also **unverpackt** zwei Byte je Punkt, und
`imh.height − 7 = 160` geht genau auf.

**gemessen:** Von 4.611.642 erhöhten Feldern auf 60 Karten nennen 66 % ein Bild
aus `tile_cliffs`, 12 % eines aus `tile_land8`, 9 % aus `tile_chevrons`, 12 %
gar keines. Nur die aus `tile_cliffs` sind unverpackte Streifen; für alle
anderen nimmt das Werkzeug `tile_cliffs #0`. **Das ist ein Ersatz, keine
Messung** — sichtbar ist die Kante ohnehin nur an einer Stufe.

**Eingebaut** in `AI-Toolkit/src/node/game-map.js` (`renderTerrain`) und
`src/js/iso-view.js`. Gelände, Bäume, Felsen und die Burg benutzen **dieselbe**
Zahl: das Bild bringt ein Byte je Dorffeld mit (`terrain.village`, 10.000 Byte
als Text), und die Ansicht hebt jedes Bauwerk um die Höhe **seiner vorderen
Ecke** — derselben Ecke, auf der auch sein Bild sitzt.

Drei Stellen, an denen es sonst schiefginge, alle gelöst:

* **Das Bild braucht oben Luft.** Es ist jetzt `cells·16 + top` Punkte hoch,
  `top` = höchstes Feld des Dorfes; sonst sägte der Bildrand die Bergkuppe ab.
  `mapImageRect` setzt es um genau dieses Maß höher an.
* **Der Beschnitt ist kein Viereck mehr.** Die Ansicht schneidet den Grund an
  der Raute des Dorfes ab; der Boden liegt aber zwischen `floor` (tiefstes
  Feld) und `top` darüber. Aus der Raute wird ein Sechseck — oben um `top`
  angehoben, unten um `floor`. Ohne den unteren Teil blieb am Südrand ein
  dunkler Saum.
* **Die Maus muss zurückrechnen.** Ein Punkt gehört zu dem Feld, das bei
  **seiner** Höhe dorthin fällt. Geraten wird nicht, sondern durchprobiert: 64
  Schritte zu 4 Punkten decken jede Höhe von 0 bis 255 ab. An einer Steilkante
  passen zwei Felder — genommen wird das **vordere**, das ein Mensch dort
  sieht.

**Gemessen, was es kostet:** Rock Face 653 ms und 4,69 MB, Canyons 595 ms und
4,31 MB (vorher 293 bzw. 333 ms). Die Steilkanten werden nur gemalt, wo
mindestens ein Nachbar tiefer liegt — auf einer Hochebene fällt die Arbeit ganz
weg (Rock Face: 2163 von rund 28.000 Kacheln). Nur nach vorn zu sehen reicht
dabei nicht: fällt das Gelände nach hinten ab, schaut man von oben in die
Lücke. Mit dem Blick nur nach vorn blieben auf Rock Face 8066 durchsichtige
Punkte mitten im Dorf stehen.

**offen:**

* **Der Rand des Dorfes franst aus.** Die Raute ist ein Schnitt durch eine
  Fläche, die jetzt Höhen hat; an der Schnittkante fehlt die Seitenwand.
  Gemessen auf Rock Face: 3524 durchsichtige Punkte innerhalb von drei Feldern
  am Rand, 2099 weiter innen — zusammen unter 1 % der Dorffläche. Vorher waren
  es 274.
* **Der Auswahlkasten bleibt flach.** `marqueeOutline` rechnet ohne Höhe; über
  einem Hang liegt der Rahmen darum neben dem Boden. Auf ebenem Grund — und
  Startplätze liegen fast immer eben — fällt es nicht auf.
* **Das Spiel lief auch hier nicht.** Belegt ist der Weg im Programm und das
  Bild im Werkzeug, nicht der Vergleich mit einem laufenden Gefecht.

### Die Ansicht drehen — gemessen, aber NICHT gebaut

**gemessen.** Der Wunsch war ein Knopf, der die 2.5D-Ansicht um 90 Grad dreht,
vier Stellungen. Was sich dabei mitdrehen muss, ist nachgesehen worden — und
daran scheitert es vorerst:

| was | dreht sich mit? |
|---|---|
| die Lage der Felder | ja, `rotateGrid`/`unrotateGrid` gibt es schon |
| die Zeichenreihenfolge | ja, sie hängt nur an gx+gy und dreht automatisch mit |
| die Höhe | ja, sie hängt am Dorffeld |
| Mauern (längs/quer) und Treppen (r0/r2/r4/r6) | **ja**, der Katalog führt je Richtung ein Bild |
| **alle Gebäude** | **nein — es gibt nur EIN Bild je Gebäude** |

Das Spiel hat die anderen Ansichten: `getBuildingSizeIndexMappingData` liefert
je Kartendrehung eine andere Feldnummer, und die Bildnummer enthält
`größe² · ((variation − mapOrientation) & 7)`. In den `.gm1` liegen also
**4 · n·n** Bilder je Gebäude. Unser Bildvorrat hat davon eine Stellung.

**Wie groß der Schaden wäre**, an allen 128 mitgelieferten `.aiv` gezählt:
113.555 gesetzte Felder, davon **51.287 (45,2 %) Mauern und Treppen** — die
drehen sich von allein — und **62.268 (54,8 %) Gebäude**, die stehen bleiben
würden, wie sie sind. Mehr als die halbe Burg sähe nach dem Drehen falsch aus.
Von 73 Katalogeinträgen tragen 10 Bilder je Richtung, 63 nur eines.

**Darum ist der Knopf nicht gebaut.** Er wäre eine halbe Sache. Was fehlt, ist
kein Code, sondern der Bildvorrat: die Gebäudebilder müssen für alle vier
Stellungen neu aus den `.gm1` geschnitten und der Katalog um drei weitere
Bilder je Eintrag ergänzt werden. Die Rechnung dafür steht oben und ist
belegt. Erst danach lohnt der Knopf — und dann ist er klein, weil Lage,
Reihenfolge und Höhe schon mitdrehen.

### Wo der Code steht

`AI-Toolkit/src/js/iso-geometry.js` (`depth`, `isoPoint`, `tileFromPoint`,
`spriteRect`, `mapImageRect`), `src/node/game-map.js` (`renderTerrain`, die
Abschnitte 1005 und 1002), `src/js/iso-view.js` (`bodenHoehe`, `bauHoehe`,
`paintGameMap`). Tests in `tests/iso-view.test.js`, **59 von 59 grün**. Im
Gesamtlauf (`node --test "tests/*.test.js"`) 240 von 267 grün, 20 rot — 18 mit
`ENOENT` und 2 mit „definition.yml is missing", alle wegen der fehlenden Ordner
`web/`, `ucp-module/`, `dist/`, `examples/`, `tools/`, `ucp-ai-editor/`.
Dieselben 20 wie in 1b8; keiner davon fasst `iso-view`, `iso-geometry` oder
`game-map` an.

---

## 1b5. Wo das Dorf auf der Karte liegt (06.09.2026)

**belegt**, aus dem Programm gelesen, von einem zweiten Leser unabhängig
nachgebaut und an Millionen Feldern durchgerechnet.

**Das Spielfeld ist eine Raute, kein Rechteck.** Die 80.400 Felder sind nicht
400 × 201, sondern die Fläche einer Raute in einem 400 × 400 großen Rahmen:
Zeile y trägt 2·(y+1) Felder für y ≤ 199 und 800 − 2·y darunter. Aufsummiert
40.200 + 40.200 = **80.400**. Damit ist die krumme Zahl erklärt.

**Die Umrechnung**, in drei Schritten:

```
1) Dorfkoordinate:  vx = versatz % 100      vy = versatz / 100
1a) Dreht die KI (rotateAIV 0x004ed0b0), wird das ganze Raster VORHER gedreht:
      0: vx, vy    2: 99-vy, vx    4: 99-vx, 99-vy    6: vy, 99-vx
2) Kartenkoordinate: mx = keepX - 43 + vx     my = keepY - 43 + vy
3) Kachelnummer:     addX(y) = y*y + 2*y - 199              fuer y <= 199
                     addX(y) = 40200 + 400*k - k*k, k=y-200 fuer y >= 200
                     kachel = addX(my) + mx
```

Die `−43` steht wörtlich in `setKeepOffsetAndOrientation` (`0x004ecf70`):
**Dorffeld (43,43) sitzt auf dem Startplatz der Karte.** Der bisherige
„Ansatzpunkt" war also nicht nur eine Vermutung, sondern die Rechenregel
selbst. Die Zeilentabelle füllt `setTileSystemMemoryLookupArrays`
(`0x004e2050`), das Abschreiten des Rasters macht `applyAIV` (`0x004ef0d0`).

**Die Vorschau ist die um 45 Grad gedrehte Raute** — Punkt für Punkt, ohne
Verkleinerung:

```
nur fuer x+y ungerade:   px = (x - y + 199) / 2      py = (x + y - 199) / 2
zurueck:                 x  = px + py                y  = py - px + 199
```

Von den 80.400 Kacheln haben genau 40.200 ein ungerades x+y; davon liegen
40.000 = 200 × 200 im Bild, ohne eine Doppelbelegung und ohne einen leeren
Punkt. Die anderen liegen zwischen den Punkten. **Ein 100×100-Dorf erscheint
auf der Vorschau darum als Raute mit rund 99 Punkten Diagonale, nicht als
Quadrat** — wer es als Quadrat einpasst, liegt zwangsläufig schief.

**Wie belastbar das ist:** Bergfried auf (43,43)–(49,49) in **128 von 128**
AIV-Dateien; sechs 7×7-Bergfriede in der Bautyp-Schicht einer echten Karte
gefunden; Bijektion über alle 80.400 Felder ohne Lücke und ohne Doppelung;
Belastungsprobe über sechs Karten × 128 Burgen = 4096 Aufstellungen und
**10.266.592 Dorffelder** — keine Kachel außerhalb, kein zerrissenes Gebäude,
Bergfried trifft den Startplatz 4096 von 4096 Mal. Auch die Extremwerte
(Versatz 0, 99, 9900, 9999, Bergfried an der Rautenspitze, `keepX` kleiner 43).

**Offen geblieben:** Bei 19 der 113 Karten — den kleinen Formaten 98×99 und
78×79 — ist nicht entschieden, ob die Vorschau um zwei Punkte versetzt liegt.
Dort reicht das Bild bis an den Rand, es gibt keinen schwarzen Rahmen zum
Vergleichen. Der Zusammenhang ist gemessen (volle Karte → 0, 300er-Karte → 2),
die Regel dahinter nicht gefunden.

### Nachtrag 07.09.2026: Der Bergfried wird mitgedreht — und landet daneben

Anlass: bei 633 von 861 Startplätzen lag der gezeichnete Bergfried **nicht**
auf dem 7×7-Block, den die Karte selbst trägt, sondern um 7 Felder daneben.
Die Vermutung war, er sei ein Kartengebäude und dürfe deshalb nicht mitgedreht
werden. **Diese Vermutung ist widerlegt.**

**belegt** (aus dem Programm gelesen, Adressen unten):

* `applyAIV` (`0x004ef0d0`) baut den Bergfried **nicht als Bauschritt**.
  Bauwert **38 = `AIVBT_KEEP2`** hat einen eigenen Zweig, der nur zwei Zahlen
  setzt und das Feld als erledigt abhakt:
  `DAT_AIVState.keepX/keepY = keepXOffset/keepYOffset + dem ERSTEN Feld mit
  Wert 38 im GEDREHTEN Raster, zeilenweise gesucht`.
  Schreibbefehle `0x004ef199` → `0x018a5b60` und `0x004ef1ae` → `0x018a5b64`.
* `LaunchSkirmishGame` (`0x00441270`) liest genau diese beiden Zellen bei
  `0x00441eb4` / `0x00441eb9` und ruft damit
  `placeBuilding(spieler, keepX, keepY, M_MAPPER_KEEP2, 7, keepOrientation)`.
  **Der Bergfried wird also sehr wohl gesetzt — an den gedrehten Platz.**
* Den Bergfried, den die **Karte** mitbringt, hat es vorher zerstört:
  dieselbe Schleife merkt sich `buildings[keep.id].x/y` als Startplatz und ruft
  dann `destroyBuildingAndLinkedDuplicates`. Der grüne 7×7-Block der .map ist
  also nur die Marke für `keepX/keepY`, nicht der spätere Standort.
* Scheitert die Aufstellung (`aivSubType == 0`), setzt es den Bergfried
  stattdessen auf die Marke der Karte, mit Ausrichtung `0xf`. Ein Mensch
  bekommt seinen Bergfried immer so.

**Warum 7 Felder.** Gedreht wird um die **Mitte des 100×100-Rasters**, nicht um
den Bergfried. Der Bergfried belegt (43,43)–(49,49) — gemessen an allen 128
mitgelieferten `.aiv`, je genau 49 Felder mit Wert 38, Rahmen immer
(43,43)–(49,49) — und seine Mitte liegt damit 3,5 Felder neben der
Rastermitte. Nach einer Vierteldrehung sitzt seine Ecke auf

| Drehung | Ecke im Raster | Versatz zum Block der Karte |
|---|---|---|
| 0 | (43,43) | 0 / 0 |
| 2 | (43,50) | 0 / +7 |
| 4 | (50,50) | +7 / +7 |
| 6 | (50,43) | +7 / 0 |

`keepXOffset = keepX − 43` wird **einmal** in `setKeepOffsetAndOrientation`
(`0x004ecf70`) gesetzt und danach von niemandem mehr angefasst — nachgesehen an
allen Verweisen auf `aivs[].keepXOffset/keepYOffset` im ganzen Programm:
geschrieben nur dort, gelesen nur in `applyAIV` und `computeAIVPlacementFit`
(`0x004ef8c0`). Es gibt also **keine** Korrektur nach der Drehung. Der Versatz
ist keine Rechenpanne des Werkzeugs, sondern das Verhalten des Spiels.

**gemessen** (07.09.2026, über den echten Code-Weg des AI-Toolkits:
`parseAiv` → `verzeichnis.json` → `geo.collectItems` → `geo.rotateGrid` →
`geo.mapTileForGrid`, verglichen gegen den Schleifen-Nachbau von `rotateAIV`
plus die Suche aus `applyAIV`):

* 189 Karten, **861 Startplätze**, 128 Burgen → **110.208 Vergleiche, 0 Abweichungen.**
* Versatz zum 7×7-Block der Karte: `0/0` 228× (alle Drehung 0), `0/7` 188×
  (Drehung 2), `7/0` 214× (Drehung 6), `7/7` 231× (Drehung 4). Zusammen 861.
* Auf dem Block liegt er also **228 von 861** Mal — vorher wie nachher, denn
  genau das tut das Spiel. Wer auf 861 von 861 „korrigiert", baut den Fehler
  erst ein.
* Gegenprobe, dass der Test etwas taugt: mit einem absichtlichen Fehler in
  `rotateGrid` (7-Feld-Bauten nicht drehen) schlägt er sofort fehl.

**Achtung bei der Tabelle in 1a oben.** Sie ist die **Rückwärts**-Lesart
(woher kommt der Wert im gedrehten Feld). **Vorwärts** — wohin wandert ein Feld —
lauten dieselben vier Fälle:

```
0: (x, y)      2: (y, 99-x)      4: (99-x, 99-y)      6: (99-y, x)
```

Wer die Rückwärts-Tabelle vorwärts benutzt, vertauscht 2 und 6 und stellt die
halbe Karte quer. Und: ein Bauwerk aus n Feldern hängt an seiner Ecke mit dem
kleinsten x und y; nach der Drehung ist das eine **andere** Ecke, also rechnet
die Drehung mit `last = 100 − n` statt 99 (Bergfried: 93).

**offen:** Ob die 7 Felder im laufenden Spiel wirklich so aussehen, ist hier
**nicht** nachgesehen worden — das Spiel wurde nicht gestartet. Belegt ist der
Weg im Programm und die Rechnung, nicht das Bild auf dem Bildschirm.

Probebilder je Drehung (grün = 7×7 der Karte, magenta = gezeichneter
Bergfried), Sitzung 07.09.2026, im Sitzungsordner unter
`…/scratchpad/dreh0.png`, `dreh2.png`, `dreh4.png`, `dreh6.png`.
Festgehalten im Werkzeug: `AI-Toolkit/src/js/iso-geometry.js` (Kommentar über
`rotateGrid`), `AI-Toolkit/src/node/game-map.js` (über `findKeeps`) und der
Test „der Bergfried landet dort, wo LaunchSkirmishGame ihn hinsetzt" in
`AI-Toolkit/tests/iso-view.test.js`.

### Gegenprobe 07.09.2026 (zweite, unabhängige Sitzung): der Befund hält

Auftrag war, den Befund oben zu **widerlegen**. Er hält. Alles hier ist selbst
gelesen und selbst gemessen, nicht vom ersten Durchgang übernommen — die
Ghidra-Läufe sind eigene Skripte auf demselben Programm, die Messung geht
einen anderen Weg als seine.

**belegt (selbst aus dem Programm gelesen, `~/ghidra-scripts/PruefRot.java`,
`PruefApply.java`, `PruefKeep.java`, `PruefOff.java`):**

* `rotateAIV` (0x004ed0b0) — die drei Kopierschleifen aus der Zeigerarithmetik
  zurückgerechnet. Zielbasis der gedrehten Bauwerte ist in allen drei Zweigen
  dieselbe: 0x018B45D0 (aus 0x018b4696 − 99·2 und 0x018b9328 − 9900·2
  unabhängig gerechnet). Daraus **vorwärts**
  `0:(x,y) 2:(y,99−x) 4:(99−x,99−y) 6:(99−y,x)` — genau die Tabelle oben.
* Gegenprobe im selben Programm, an einer **anderen** Stelle: der
  Truppenplatz-Zweig in `applyAIV` rechnet dieselben vier Fälle offen aus
  (Dekompilat-Zeilen 191–213: `4: 99−y/99−x`, `6: y'=x, x'=99−y`,
  `2: y'=99−x, x'=y`). Zwei unabhängige Ableitungen, dasselbe Ergebnis.
* Welche Schleife x ist und welche y: in `applyAIV` läuft der **innere** Zähler
  0…99 und schiebt den `constructions`-Zeiger um 1 weiter (also x), der äußere
  ist y. Damit ist `constructions[y·100+x]` belegt, nicht angenommen.
* `setKeepOffsetAndOrientation` (0x004ecf70): `keepXOffset = keepX − 0x2b`,
  Drehung `& 0xfffe` und danach der Tausch 2↔6 — Zeile für Zeile gegen
  `iso-geometry.keepOrientation` gehalten, stimmt überein, einschließlich der
  vier Diagonalfälle aus `calculatePreferredRelativeOrientation` (0x0046c9e0).
* `applyAIV` (0x004ef0d0), Zeilen 61–68: Bauwert 38 legt **keinen** Bauschritt
  an, sondern setzt einmalig `keepX/keepY = keepXOffset/keepYOffset + (x,y)`
  des ersten 38ers im gedrehten Raster.
* **Eigene Referenzsuche über alle 4581 Funktionen** des Programms:
  `keepXOffset`/`keepYOffset` der AIV-Struktur kommen in genau drei Funktionen
  vor — geschrieben nur in `setKeepOffsetAndOrientation`, gelesen nur in
  `applyAIV` und `computeAIVPlacementFit` (0x004ef8c0). (Ein vierter Treffer,
  `renderWideText` 0x004742f0, ist ein gleichnamiger Parameter, keine
  AIV-Struktur.) Der Versatz wird also nirgends nachkorrigiert.
* `DAT_AIVState.keepX` (0x018a5b60) / `keepY` (0x018a5b64): genau ein Schreiber
  und ein Leser, aus der Referenzliste des Programms —
  WRITE 0x004ef199 / 0x004ef1ae in `applyAIV`, READ 0x00441eb9 / 0x00441eb4 in
  `LaunchSkirmishGame`.
* `LaunchSkirmishGame` (0x00441270) selbst gelesen: es merkt sich
  `buildings[keep.id].x/y`, **zerstört** das Kartengebäude
  (`destroyBuildingAndLinkedDuplicates`), ruft damit
  `setKeepOffsetAndOrientation`, dann `applyAIV`, dann
  `placeBuilding(Spieler, DAT_AIVState.keepX, DAT_AIVState.keepY,
  M_MAPPER_KEEP2, 7, keepOrientation)`. Der **menschliche** Spieler und der
  Notfall „AIV-Aufstellung misslungen" bekommen stattdessen die Marke der
  Karte mit Ausrichtung 0xf.
* Die offene Stelle Nr. 2 des ersten Durchgangs ist damit geschlossen:
  `placeKeep` (0x005146d0) holt die 49 Fußabdruck-Versätze aus
  `getBuildingSizeIndexMappingData(index, size)` — **ohne** den
  Orientierungswert; der geht erst später in die Grafikwahl
  (`orientation / 2`). Der Anker ist für alle vier Drehungen dieselbe Ecke.

**gemessen (eigener Weg, `scratchpad/P_gegen.mjs`):** Verglichen wird der echte
Code-Weg des Werkzeugs (`parseAiv` → `verzeichnis.json` → `geo.collectItems` →
`geo.rotateGrid` → `geo.mapTileForGrid`) gegen eine Nachbildung von `applyAIV`,
die auf dem **rohen** 100×100-Raster arbeitet: alle Felder drehen, zeilenweise
durchgehen, je Bauschritt gewinnt das erste Feld (das ist die
`quantity < 1`-Sperre in `applyAIV`). Das ist bewusst ein anderer Weg als der
des ersten Durchgangs, der nur die Formel „Ecke (43,43), 7 Felder" nachrechnet.

* **861 Startplätze** auf **172** Karten mit Startplatz (189 `.map`-Dateien
  gescannt — die Zahl „189 Karten" oben ist die Dateizahl, nicht die Zahl der
  Karten mit Startplatz). Drehungen: 0 → 228, 2 → 188, 4 → 231, 6 → 214.
* Bergfried **auf** dem 7×7-Block der Karte: **228 von 861**. Versatz
  `0/0` 228×, `0/7` 188×, `7/0` 214×, `7/7` 231×. Bestätigt.
* Bergfried gegen die Spielregel: **110 208 Vergleiche, 0 Abweichungen**
  (861 Startplätze × 128 Burgen).
* **Die ganze Burg**, nicht nur der Bergfried: 128 Burgen × 4 Drehungen =
  512 Vergleiche der **vollständigen** Feldliste (600–1100 Bauwerke je Burg).
  **506 davon deckungsgleich**, Feld für Feld.
* Das jeweils **entfernteste** Bauwerk vom Bergfried (bis zu 50 Felder weg):
  512 Vergleiche, **0 Abweichungen**. Der Rest der Burg wird also mitgedreht,
  und er wird richtig gedreht.
* Alle 128 `.aiv` haben genau 49 Felder mit Bauwert 38, Rahmen immer
  (43,43)–(49,49) — selbst nachgezählt.
* `AI-Toolkit/src/js/iso-geometry.js` ist gegenüber der Sicherung
  `scratchpad/iso-geometry.bak.js` **ohne Kommentare zeichengleich**: am
  Rechenweg wurde nichts geändert, es kann also nichts „gerettet" und dabei
  anderes verschoben worden sein.
* Testlauf: `tests/iso-view.test.js` 47 von 47 grün. Im Gesamtlauf
  (`node --test "tests/*.test.js"`) 201 von 228 grün, 20 rot — alle 20 mit
  `ENOENT` in acht anderen Dateien, weil `examples/`, `web/`, `ucp-module/`,
  `ucp-ai-editor/` und `dist/` fehlen. Keiner fasst `iso-geometry`,
  `iso-view` oder `game-map` an.

Eigene Probebilder, **andere Karte** (Arnon River statt A Friend Indeed),
selbst angesehen: `scratchpad/Q_dreh0.png`, `Q_dreh2.png`, `Q_dreh4.png`,
`Q_dreh6.png`. Grün = 7×7-Block der Karte, Magenta = gezeichneter Bergfried,
Cyan = wohin die `applyAIV`-Nachbildung ihn setzt, Orange + weißer Umriss = ein
5×5-Bauwerk 46 Felder vom Bergfried entfernt (Werkzeug bzw. Nachbildung). Bei
Drehung 0 liegen Grün, Cyan und Magenta ineinander; bei 2, 4 und 6 stoßen Grün
und Magenta Kante an Kante aneinander, und Cyan liegt in jedem der vier Bilder
**im** Magenta. Das ferne Bauwerk wandert je Drehung in eine völlig andere
Ecke — bei Arnon River von (221,305) über (346,171) und (200,18) nach
(126,145) — und Orange und Weiß decken sich jedes Mal.

**gemessen, aber ein anderer Fund — kleine echte Abweichung bei Treppen.**
Die 6 von 512 Burg-Vergleichen, die nicht deckungsgleich sind, haben nichts mit
dem Bergfried zu tun: In `frederick2.aiv`, `saladin2.aiv` und `snake1.aiv`
teilen sich **vier** Bauschritte je **zwei** Treppenfelder (4 Felder
auseinander, Bauwerte 14 und 18). Von 725 Treppenfeldern in 721 Bauschritten
sind das die einzigen vier. `parseAiv` behält je Bauschritt das erste Feld in
der **ungedrehten** Reihenfolge, `applyAIV` nimmt das erste in der
**gedrehten** — bei Drehung 2/4/6 sind das verschiedene Enden. Folge: das
Werkzeug zeichnet dort die falsche Treppenstufe, bis zu 4 Felder daneben.
Tritt nur bei Drehung ≠ 0 auf, in 3 von 128 Burgen. **Nicht behoben** — der
Auftrag war die Gegenprobe, nicht der Umbau; der Ort wäre `parseAiv` in
`AI-Toolkit/src/node/aiv-codec.mjs`, nicht `rotateGrid`.

**offen:**

* **Das Spiel lief auch in dieser Sitzung nicht.** Die ganze Kette ist am
  ruhenden Programm gelesen. Wer sie schließen will: ein Gefecht auf einer
  Karte mit Drehung 4 starten und `DAT_AIVState.keepX` (0x018a5b60) sowie
  `buildings[keep.id].x/y` der KI gegen den 7×7-Block der Karte halten.
* Bauwert **1** ist der Randring des 100×100-Rasters (396 Felder, alle
  Bauschritt 1). `parseAiv` lässt ihn weg. Was `applyAIV` daraus macht, ist
  **nicht** nachgesehen — `convertAIVBuildingTypeToCommandBuildingType(1)`
  wurde nicht gelesen. Ohne Belang für die Drehung, aber offen.
* Ein Startplatz genau auf (200,200) ergäbe Drehung 0xf; `rotateAIV` kennt den
  Fall nicht und kopierte dann ein **stehengebliebenes** Raster zurück. Auf den
  861 gemessenen Startplätzen kommt nur 0/2/4/6 vor, auf einer selbstgebauten
  Karte könnte es anders sein.
* Die Zahl **7** gilt nur, solange der Bergfried in der `.aiv` auf
  (43,43)–(49,49) sitzt. Die Regel („um die Rastermitte drehen, dann erstes
  Feld zeilenweise") gilt allgemein, die Zahl nicht.

---

## 1b2. Die Treppen (06.09.2026)

**gemessen**, an allen 128 mitgelieferten AIV-Dateien:

* **62 von 128** Burgen haben Treppen.
* Eine Treppe ist immer ein **Fünfersatz 14, 15, 16, 17, 18** — in jeder Datei
  kommen die fünf Nummern gleich oft vor, nie einzeln. Über alle Dateien je
  **145 Felder**.
* **Treppe 6 (AIV 19, Mapper 186) kommt in keiner einzigen Datei vor.**
* Jedes Treppenfeld liegt **an einer Steinmauer (Bau 10)**, in drei
  nachgesehenen Dateien ausnahmslos; nie an Holz.

Nachzuvollziehen mit `lib/aiv.js` → `decode(...).bauten`, Nummern 14–18 zählen.

**Was daraus folgt und was nicht:** Der Fünfersatz erklärt, warum
Schlossgespensts AI-Toolkit die Treppe als *Rezept* führt (High Stair =
181–185, das sind die Mapper zu 14–18). Welche **Grafik** das Spiel dafür
zeichnet, ist damit nicht entschieden.

### Die Treppengrafik — gefunden (06.09.2026)

**belegt**, aus dem Programm gelesen und im Bild bestätigt:

> Die AIV-Treppe wird aus **`tile_land3.gm1`** gezeichnet, Bilder
> **#133, #134, #135, #136** — eine je Blickrichtung — und **#104** für ein
> Treppenfeld, neben dem nichts Höheres steht.

Die Kette, jedes Glied nachprüfbar:

1. `convertCommandBuildingTypeToBuildingType` (`0x00409370`) bildet Mapper auf
   Bautypen ab. Die Sprungtabelle bei `0x004097c4` liefert für die Mapper
   **181–189 den Wert 91**, die Funktion hat aber nur die Fälle 0–90.
   **Treppen sind also keine Gebäude** und haben keine Sprite-ID.
2. Stattdessen sind sie eine Eigenschaft der Kachel: `LogicLayer & 0x800`,
   in `hasHigherNeighborWithStairs` (`0x004f8a40`) als `L_STAIRS` kommentiert.
3. Diese Funktion wird an genau vier Stellen gerufen, alle in
   **`updateGfxLayer`** (`0x00509180`) — mit den Richtungen 0, 2, 4, 6.
4. Dort steht die Zuweisung
   `GfxLayer[kachel] = GMTotalPicturesProcessed[0xc] + {104, 133, 134, 135, 136}`.
5. `GMTotalPicturesProcessed[i]` ist der laufende Bildindex je Grafikdatei;
   `i` ist die **GmID**, und die Aufzählung ist **1-basiert**:
   `GID_TILE_LAND_3 = 12`. Also `tile_land3.gm1`.
6. **Gegenprobe**, unabhängig: Im selben `updateGfxLayer` steht Datei **5**
   (`GID_TILE_SEA_8 = tile_sea8`) mit Versätzen ab **204**. Genau dort liegen
   unsere Wassergraben-Bilder (`tile_sea8#204`–`#235`, seit dem 05.09. im
   Bildvorrat). Zwei Wege, dieselbe Rechnung.
7. **Augenschein**: `node _bogen.js tile_land3 133 136 <ziel.png> 4` zeigt vier
   hölzerne Treppen in vier Richtungen, `104` ein flaches Holzpodest.

**Was das für die Anzeige heißt:** Die Grafik hängt an der **Richtung**, nicht
an der Stufennummer. Die fünf AIV-Nummern 14–18 sind kein Bildersatz von hoch
nach niedrig — sie bekommen alle dieselben vier Bilder, ausgewählt danach, auf
welcher Seite die höhere Nachbarkachel liegt.

**widerlegt** damit: die Kandidaten aus `tile_castle` (#1550–#1554,
#1563–#1567), die ich am selben Tag über die Höhenstaffelung gefunden hatte —
sie sehen aus wie Treppen, werden für AIV-Treppen aber nicht benutzt. Ebenso
die alte Backlog-Spur `tile_buildings1` 390–393 (Bodenkacheln).

Der Weg dorthin war reines Lesen: Ghidra headless auf `OpenSHC-ref`, kein
Spielstart, keine Sperre. Skripte in `werkzeug/`, Aufruf in Abschnitt
„So findet man das selbst".

---

## 1b3. Die Zinnenmauer (06.09.2026)

**belegt**, aus dem Programm gelesen und an den Bildern nachgemessen.

Die Zinnenmauer hat **kein fertiges Einzelbild**. Das Spiel setzt sie aus zwei
Teilen zusammen:

* **Flanke** aus `anim_castle.gm1` — `#48`–`#61` glatt, `#62`–`#75` mit
  Zinnenkranz. Der Aufschlag von genau `0x0e` kommt, wenn zwei Nachbarkacheln
  `L_CRENEL` tragen.
* **Krone** aus `tile_land3` — `#112`–`#119` eine flache Platte (die Scharte),
  `#120`–`#127` ein aufgesetzter Klotz (die Zinne). Welche von beiden kommt,
  entscheidet allein die **x/y-Parität** der Kachel (`L_CRENEL_VARIATIONUnk`,
  `0x400000`). Darum wechseln Zinne und Scharte im Schachbrett entlang der
  Mauer — das ist der Zinnenkranz.

**Daniels „flache Version, einer der 4: 195–198" ist die Flachansicht**, die
das Spiel auf die Leertaste legt (`toggleFlatView` `0x004f70b0`, gerufen aus
`WindowMsgProcessingFunc` bei `VK_SPACE`). Dort steht in `renderMap`
(`0x004e8cf0`) wörtlich `Bild = flatties + 0x24 + (RandomLayer & 3)`, also
`tile_flatties#36`–`#39`; beschädigt `+0x2c` = `#44`/`#45`.

**Warum er nur „einer der 4" sagen konnte:** die vier Bilder sind
**punktgleich** — 0 von 274 Punkten verschieden, selbst nachgemessen. Es ist
gleichgültig welches, und sie gelten für **12 wie 13**.

**Der Unterschied zwischen hoch (12) und niedrig (13)** ist eine einzige Zahl.
`placeDefensiveStructureTile` (`0x005034a0`) setzt bei Mapper 26 die Höhe
`+98`, bei Mapper 35 `+68`; alle Bits sind gleich. Die Höhe wirkt aber
**mittelbar doch auf ein Bild**: `isWallConnectionHeightValid` (`0x004f8840`)
vergleicht `HeightLayer[Kachel] − 0x10` gegen den Nachbarn, und daraus wählt
`computeWallCornerRenderRotation` das Verbindungsbild. Eine Steinmauer neben
einer niedrigen Zinne verbindet also anders als neben einer hohen.

**Was die fuenf Mauerbilder in `tile_buildings1` wirklich sind** — Daniel am
06.09.2026, beim Durchsehen von `#0`–`#4`: „Nummer 1 zeigt leichtes
Grundgeruest, waehrend man es bei 3 mehr sieht, bei 2 sieht man es noch mehr,
aber die Hoehe ist geringer; bei Bild 4 ist wieder gleiche Groesse wie 1 und 3,
aber unten sieht man eben noch das Konstrukt darunter; und bei 5 sieht man
alles x-ray, aber es ist groesser und wahrscheinlich eine Zinne. **Aber das ist
was da steht, wenn man sie AUFZIEHT** — dieses x-ray. Beim Loslassen und
tatsaechlich Bauen ist es dann eine echte Zinne."

Das deckt sich mit `renderWallDragPreview`: Die Bilder `#0`–`#4` sind
**Vorschaubilder fuer das Ziehen**, keine gebauten Mauern. `#4` (30x117) ist
die Zinnenmauer, wie sie unter dem Mauszeiger haengt — durchscheinend, mit
Geruest. Wer eines davon als Bild eines fertigen Bauwerks nimmt, zeigt eine
Baustelle.

**Im Spiel gegengeprueft** (Daniel, 06.09.2026, mit Bildern): Eine gebaute
Mauer ist oben **glatt** - die Zacken auf `tile_buildings1#0`/`#2` sind das
Gitter der Vorschau, keine Zinnen. Die Zinnenmauer ist dieselbe Mauer mit einem
**Zackenkranz obendrauf** und dadurch sichtbar hoeher. Und: „Es ist egal, ob
kleine oder grosse Mauern - wenn ich nur eine Zinne ziehen will, kommt dieses
Graue als Vorschau", also `tile_buildings1#4`. Das bestaetigt am laufenden
Spiel, was aus `renderWallDragPreview` (`0x004f8bd0`) gelesen war: fuer den
Zinnenbefehl `0x1a` steht dort genau ein Bild, und fuer die niedrige Zinne
(Mapper 35) gibt es gar keinen Menuebefehl - darum ist die Vorschau immer
dieselbe.

**Dazu passen die Masse in `anim_castle`**: `#48`-`#61` sind 32x99 und oben
schraeg abgeschlossen (glatte Mauer), `#62`-`#75` sind 32x130 und tragen ueber
einer Trennlinie einen abgesetzten Block - den Kranz. Die Differenz von 31
Punkten ist genau das, was im Spielbild obendrauf sitzt.

**Eine gebaute Mauer besteht immer aus Koerper und Krone.** Gemessen an den
Bildern: ohne Zinnen ist die Krone eine flache Platte (`tile_land3#96`–`#111`,
30x18), mit Zinnen wechseln im Schachbrett flache Scharte (`#112`–`#119`,
30x22) und aufgesetzter Klotz (`#120`–`#127`, 30x37/38). Der Zinnenkranz ist
also **Feld fuer Feld gebaut**, nicht ein Bild.

**Korrektur am selben Tag:** Ich hatte `anim_castle#48`–`#75` erst fuer blosse
Texturstreifen gehalten — ein Fehlschluss aus einem zu kleinen Bogen. Gross
angesehen sind es **Mauerflanken**: `#48`–`#61` (32x99) mit schraegem Abschluss
oben, `#62`–`#75` (32x130) mit einem abgesetzten Block darueber — dem
Zinnenkranz. Die 31 Punkte Unterschied sind genau das, was im Spielbild
obendrauf sitzt.

**Am Bild bestaetigt, mit einer Ausnahme, die im Code noch fehlt** — Daniel,
06.09.2026: „Die Zinnen sind nicht auf jedem, sondern wirklich nur auf manchen,
jedem 2. — bis auf die Ecken, die sind immer hoch.“

Der Wechsel jede zweite Kachel ist die x/y-Paritaet aus
`placeDefensiveStructureTile`, die war gelesen. **Die Ecken-Ausnahme ist neu**
und aus dem Code bisher NICHT belegt. Sie passt aber zu
`computeWallCornerRenderRotation` (`0x004fc650`), die je Kachel beide Nachbarn
prueft — eine Ecke hat andere Nachbarn als ein gerades Stueck. Wer den
Zinnenkranz nachbaut, braucht beide Regeln: **Ecke immer Klotz**, dazwischen
Klotz und Scharte im Wechsel.

**Folge fuer den Editor:** Ein einzelnes fertiges Bild einer Zinnenmauer gibt
es nirgends. Wer eines zeigen will, muss es zusammensetzen — und wer eine ganze
Mauer zeichnet, braucht dazu die Paritaet und die Ecken-Ausnahme.

**Nebenbefund:** Bau 13 kann der Spieler gar nicht ziehen — für Mapper 35 gibt
es keinen Menübefehl. Nur die KI setzt sie. Gemessen an 749 AIV-Dateien: Bau 12
kommt 73.464-mal in 535 Dateien vor, Bau 13 17.989-mal in 188.

**Nicht widerlegt**, obwohl im ersten Anlauf so gemeldet: der Eintrag zur
Seitenfläche aus `anim_castle.gm1`. Die Gegenprobe hat ihn im Code bestätigt
(`renderGM(..., GM_CASTLE_ANIMS, ...)`, `GID_ANIM_CASTLE = 54`). Wer hier nur
`WallGFXLayer = GMTotal[10] + …` liest, hält ihn fälschlich für überholt —
`WallGFXLayer` trägt an anderer Stelle eine Höhe statt einer Bildnummer.

---

## 1b4. Die Vorplätze sind eigene Gebäude (06.09.2026)

**belegt**, aus dem Programm gelesen, von einem zweiten Leser Glied für Glied
nachgeprüft.

> Ein Vorplatz ist kein Bodenbelag und kein Teil des Gebäudebildes, sondern ein
> **eigenes zweites Gebäude**, das das Spiel beim Setzen des Hauptgebäudes
> automatisch mit anlegt.

| Hauptgebäude | Setz-Funktion | legt an | Größe | Lage | Bild |
|---|---|---|---|---|---|
| Ölbrennerei (35) | `placeOilsmelter` `0x00508030` | `BT_CAMPFIRE` (51) | 4×4 | (0, 4) | `tile_buildings1#296` |
| Kaserne (55), Söldnerposten (39) | `placeBarracks` `0x005076a0` | 57 / 58 / 56 | je 5×5 | (5,0) (0,5) (5,5) | `#72` `#122` `#97` |
| Ingenieursgilde (57) | `placeEngineersguild` `0x00507bd0` | `BT_PARADEGROUND` (53) | 5×5 | (0, 5) | `#147` |
| Tunnelgräbergilde (58) | `placeTunnelersguild` `0x00507e00` | `BT_PARADEGROUND5` (59) | 5×5 | (0, 5) | `#172` |
| Bergfried (38) | `placeKeep` `0x005146d0` | `BT_CAMPGROUND` (55) | 7×7 | (0, 8) | `#23` |

Bild und Lage stehen in `DAT_BuildingDefinedData` (`0x005b7974`) und
`DAT_TerrainDefinedData` (`0x00b48f54`, Feld `field63_0x19c`). **Die
Sprite-Nummern des Programms sind 1-basiert, unsere Bildnummern 0-basiert** —
die abziehende Zeile steht in `updateBuildingGraphicsLayer` (`0x00506370`).
Zwei unabhängige Anker: Ölbrennerei Sprite 708 → `tile_buildings2#707`,
Steinbergfried Sprite 714 → `tile_castle#713`.

**Was das wert ist:** Die Vorplatz-Tabelle in `lib/webbilder.js` war am
05.09.2026 aus Bildähnlichkeit und aus der Zählung an 163 AIV-Dateien
entstanden. Der Code bestätigt sie Feld für Feld — mit **einer Korrektur**: die
Tunnelgräbergilde trug das Bild der Ingenieursgilde (`#147` statt `#172`; die
beiden sind punktweise verschieden). Und mit **einer Ergänzung**: der 4×4-Platz
der Ölbrennerei, der bis dahin leer blieb.

Damit ist auch der offene Punkt bei **Bau 2 (Baufläche)** geschlossen: Es ist
keine Bodentextur, sondern je nach Nachbargebäude eines von sieben
Gebäudebildern.

**Offen geblieben:** Auf `#296` ist kein Feuer zu sehen, obwohl der Typ
`BT_CAMPFIRE` heißt. Feuer und Ölpresse kommen aus `anim_boiled_oil.gm1` (138
Bilder zu 100×100) und hängen am Gebäude, nicht am Platz. Wo genau die
Feuerstelle sitzt, die man im Spiel sieht, ist damit **nicht** geklärt.

**Beide Befunde ohne Spielstart**, reines Lesen in Ghidra plus Nachmessen an
den `.gm1`-Dateien. Am laufenden Bildschirm gesehen ist keiner von beiden.

---

## 1c. Die Bildersammlungen (.gm1)

| Aussage | Marke | Beleg |
|---|---|---|
| Kopf 88 Byte; @12 Anzahl Bilder, @20 Datenart, @80 Datengröße. Danach 10 Farbtafeln zu 256 Farben (je 2 Byte, 5-5-5), dann je Bild Offset, Größe und ein 16-Byte-Kopf | **belegt** | Stronghold-Wiki und die Umsetzung von LordVonAdel; alle 199 `.gm1` im `gm`-Ordner lesen ihren Kopf fehlerfrei |
| Datenart 3 sind Gebäude und Kacheln. Davon gibt es 20 Dateien | **gemessen** | 118 Bewegtbilder, 33 gepackte, 20 Oberflächen, 20 der Art 3, 4 ungepackte, 3 Schriften |
| **Ein Eintrag ist immer genau eine Kachel breit (30 Punkte).** Ein Gebäude besteht aus mehreren | **gemessen** | In allen vier Gebäude-Dateien ist jede Breite 30 |
| **`teile` ist eine Quadratzahl und nennt die Grundfläche: `teile = n·n` bei n×n Kacheln** | **belegt** | Nur Quadratzahlen kommen vor (1, 4, 9, 16, 25, 36, 49, 81, 121, 169). Summe über alle Bauten ergibt genau die Bildanzahl der Datei. Gegenprobe `tile_churches`: 36, 81, 169 — und die Tabelle sagt Kapelle 6×6, Kirche 9×9, Kathedrale 13×13 |
| `versatzX`/`versatzY` sind Punkte auf einer gemeinsamen Fläche der ganzen Datei, nicht im Gebäude — je Bau den kleinsten Wert abziehen | **gemessen** | Ohne Abzug wachsen die Bildbreiten monoton über die Datei |
| Das Feld bei +14 (früher „Baubreite" genannt) sagt über die Größe nichts | **widerlegt** | Es trägt in allen 20 Dateien nur 0 oder 30 |
| **Wie die Teile eines Gebäudes zueinander liegen: gelöst.** Die Lage steht *nicht* in der Datei, sie wird gerechnet. Die Teile füllen eine Raute von der untersten Spitze nach oben — erst 1 Kachel, dann 2, 3 … bis n, danach wieder abwärts. Je Kachel 32 Punkte nach rechts, je Zeile 8 nach oben und 16 nach links; ab der Mitte 16 nach rechts. Startpunkt: `y = Höhe − 16`, `x = ⌊n/2⌋·30 + (n−1) − (n gerade ? 15 : 0)`. Bildgröße `n·30 + (n−1)·2` breit | **belegt** | Nachgebaut nach Gm1KonverterCrossPlatform; im Bild geprüft: Kathedrale, Kirche, Kapelle und zerstörte Kathedrale stehen richtig zusammen |
| **`kachelVersatz` hebt den Aufbau über seine Kachel.** Ohne dieses Feld schwebt das Dach. Bei `richtung` 3 kommen 14 Punkte nach rechts dazu | **belegt** | dieselbe Quelle, dasselbe Bild |
| `versatzX`/`versatzY` sind für den Zusammenbau **nicht** zu gebrauchen — wer sie als Lage im Gebäude liest, bekommt bei der Kapelle eine senkrechte Spanne von 192 statt 96 | **widerlegt** | eigener Fehlversuch, an der Kapelle gemessen |
| Dass `teile` die Grundfläche nennt: `n = √teile` | **belegt** | Die Rechenvorschrift des fremden Werkzeugs kommt über ihre Eckenzählung auf denselben Wert; Gegenprobe an den drei Kirchen |
| **Die gm1-Dateien enthalten Altbestand aus Stronghold 1**, den Crusader nicht benutzt — etwa Holzpalisaden statt Steinmauern. Wer nach Grundfläche filtert, zieht ihn mit | **belegt** | Von Daniel im gerenderten Beispieldorf erkannt: die 1×1-Bauten kamen als Holzwälle heraus, die es in Crusader nicht gibt |
| **Jedes Gebaeude liegt mehrfach vor: je Ausrichtung und je Zustand** (offen mit Arbeiter, geschlossen ohne). Eine Bau-Nummer zeigt darum auf eine Gruppe von Bildern, nicht auf eines | **belegt** | Von Daniel an den Baeckereien im 4x4-Bogen erkannt. Erklaert die Zahl: 154 Bilder fuer 16 Werkstaetten sind rund zehn Fassungen je Gebaeude |
| **Eine Werkstatt hat 18 Fassungen** — Ausrichtungen und Zustaende zusammen | **gemessen** | Daniel beim Durchgang durch den 4x4-Bogen: „das geht 18 Gebaeude weiter", und dieselbe Schrittweite bei Schwertmacher, Ruestungsschmied und Lederharnischmacher |
| **Welche Bau-Nummer welches Bild hat: für 74 der 82 quadratischen Nummern eingetragen. Daniel hat alle 74 selbst durchgesehen** — 52 bestätigt, 13 als richtiges Gebäude ohne einen Teil, 9 widerlegt | **belegt** (65) / **widerlegt** (9) | `lib/gebaeude_bilder.json`, dazu sein Urteil je Nummer in `lib/zuordnung_urteil.json`. Gesichtet wurden alle 549 Gebäudebilder der zehn Dateien |
| Widerlegt sind: Zinnenmauer hoch, Treppe 1 bis 4, Wassergraben a bis d. Die dafür gewählten Bilder erkennt Daniel nicht als das Gebäude | **gemessen** | sein Durchgang am 05.09.2026 |
| **Die Mauern werden aus zwei Teilen zusammengesetzt**: die Kachel mit der Oberseite aus `tile_buildings1` (Bilder 0 bis 3) und die **Seitenfläche aus `anim_castle.gm1`** — glatt (Bilder 48–61, 32×99) oder mit Zinnenkranz obendrauf (62–74, 32×130) | **gemessen** | Beide Gruppen gezeichnet und angesehen. Erklärt Daniels Satz zur Zinnenmauer: „das ist normalerweise die Steinmauer aber mit noch etwas oben drauf" |
| **In der AIV steht keine Ausrichtung.** Von den vierzehn Abschnitten trägt keiner ein Richtungsfeld; nur bei den Torhäusern ist die Richtung eine eigene Bau-Nummer (40/41 und 42/43). Alle anderen Bauten richtet das Spiel selbst aus | **gemessen** | Abschnittsliste in `lib/aiv.js`, an Emir3 nachgesehen |
| **Bei den Torhäusern gehört das O-W-Bild zur N-S-Nummer und umgekehrt** — die beiden Paare waren getauscht | **gemessen** | Von Daniel am 05.09.2026 im Editor gesehen („die Torhäuser O-W sind eigentlich 90 Grad gedreht"). Unabhängig dazu passend: das einzige in allen AIV-Dateien verbaute Torhaus sitzt in einer Mauerlinie längs x, seine Durchfahrt läuft also längs y |
| **Die Torhaus-Nummern in der Durchfahrtsrichtung: 40 und 42 laufen N–S, 41 und 43 laufen O–W** | **gemessen** | Drei unabhängige Belege: der Torbogen im Bild (`tile_castle#394` und `#468` öffnen nach links-unten = Süden, `#369` und `#419` nach rechts-unten = Osten), die Etiketten im AI-Toolkit (144 „Small Gate NS", 145 „EW", 146 „Large Gate NS", 147 „EW") und Daniels Beobachtung im Editor. Unsere alten Namen hießen genau umgekehrt und sind darum auf „Durchfahrt N-S/O-W" geändert |
| **Die 90 Bilder aus Schlossgespensts AI-Toolkit sind KEINE Spielgrafiken**, sondern beschriftete Farbquadrate in Draufsicht — deckend, quadratisch, Kantenlänge n·64, mit dem englischen Gebäudenamen darauf. Für die schräge Ansicht taugen sie nicht; in der Rasteransicht sind sie die Beschriftung, die der AIV-Editor dort nie hatte | **gemessen** | Alle 90 als Montage gezeichnet und angesehen (05.09.2026). Kein einziges hat einen durchsichtigen Rand; die ersten 20 Nummern sind Einheiten-Sprites und gehören zu keinem unserer Bauten |
| **Die Namen decken sich: 72 von 72 Bau-Nummern mit Toolkit-Kachel tragen dort denselben Namen wie bei uns** — die einzige Abweichung waren die vier Torhäuser, und die ist geklärt | **gemessen** | Kachel für Kachel gegen `lib/gebaeude.json` gelesen. Damit ist unsere Nummernliste unabhängig bestätigt |
| **Der Wassergraben hat kein Gebäudebild.** Kein einziges 1×1-Bild der zehn Dateien hat nennenswert blaugrüne Punkte; im Spiel ist der Graben eine ausgehobene Mulde voll türkisem Wasser, das als **Gelände** gemalt wird | **gemessen** | Farbsuche über alle 549 Bilder, Schwelle 10 Prozent: ein einziger Treffer, und das ist der 6×6-Teich |
| **Drei Bergfried-Stufen, aber nur eine AIV-Nummer.** Das Spiel kennt Herrenhaus, steinernen Bergfried und Bollwerk; die Tabelle hat nur Nr. 38 (`M_MAPPER_KEEP2`, `BT_STONEKEEP`) — den mittleren. Der ist das 7×7-Bild `tile_castle#713`. Der große Bergfried ist das 11×11-Bild `tile_castle#1071`, das ummauerte Gehöft mit zwei Ecktürmen sind die 7×7-Bilder auf den Plätzen 5 und 6 | **abgelesen** | Von Daniel am Baumenü und am 11×11-Bild benannt (05.09.2026) |
| **Der Vorplatz gehört nicht zum Gebäudebild.** Beim Bergfried liegen Eingangsvorbau, gepflasterter Vorplatz und Feuerstelle daneben, nicht im 7×7-Bild; dasselbe bei Kaserne, Söldnerposten, Ölbrennerei und den beiden Gilden. In der AIV steht davon nichts — sie kennt nur die Kantenlänge des Bauwerks | **gemessen** | Alle zwölf 7×7-Bilder angesehen; keines enthält Vorbau oder Vorplatz. Daniels Spielbilder zeigen beides |
| **Die Vorplätze in Feldern, an 163 AIV-Dateien gemessen**: Bergfried 7×7-Hof bei dy 8, davor eine Übergangsreihe aus 3 Feldern (dx 2–4, dy 7), dazu das Lager 5×5 rechts oben (dx 7, dy 2) · Söldnerposten und Kaserne stehen oben links in einem 10×10-Quadrat · beide Gilden 5×5 darunter (dy 5) · Ölbrennerei 4×4 darunter (dy 4) | **gemessen** | Für jedes Vorkommen gezählt, welche Nachbarfelder Bauflächen (Nr. 2) sind; aufgenommen wurde nur, was bei mindestens vier von fünf Vorkommen so aussieht. 162 Bergfriede, 110 Kasernen, 132 Ingenieursgilden. Dieselben Formen stehen unabhängig davon in Schlossgespensts `config/aiv_templates.json` |
| Die Gegenprobe: von 30.788 Feldern, die unsere Vorplatz-Bilder abdecken, sind **30.713 auch in der Datei als Baufläche eingetragen** (99,8 %). Die 75 Ausnahmen sind drei Dörfer, die ihren Bergfried ohne Hof gesetzt haben | **gemessen** | Seitdem wird eine Platte nur noch auf ein Feld gezeichnet, das wirklich Nr. 2 trägt |
| **Die Lage im Bauwerk (Abschnitt 2005) ist ein Positionscode**: 1–4 sind die vier Ecken (oben links, oben rechts, unten rechts, unten links), 5–8 die Ränder (oben, rechts, unten, links), 9 innen, 0 gehört nicht dazu | **abgelesen** | Aus `config/aiv_templates.json` des AI-Toolkits, das für 68 Gebäude fertige Vorlagen der Abschnitte 2004, 2005 und 2007 mitbringt |
| **Ein Gebäudebild ist nicht das ganze Gebäude.** Was sich bewegt, liegt in einer eigenen Datei `anim_<gebäude>.gm1` — es gibt 45 davon, praktisch eine je Gebäudeart | **gemessen** | Alle `.gm1` durchgezählt; an `anim_windmill` (75 Bilder) im Bild geprüft: 0–14 Flügel, 15–29 drehbares Dach, 30–44 Mahlwerk, 45–74 der Müller mit dem Sack. Die Kachel `tile_buildings2#218` zeigt nur den Bock mit dem Mühlenkasten |
| Von Daniels 13 „unvollständig" haben sechs eine gleichnamige Bewegtbild-Datei: Ölbrennerei, Fallgrube, Bergfried (`anim_castle`), Tunnelgräbergilde, Mühle, Maibaum, Tanzbär | **gemessen** | Namensvergleich gegen alle `anim_*.gm1` |
| Für die **Außenbereiche** (Trainingsplatz an Kaserne und Söldnerposten, Versammlungsplatz an den Gilden) gibt es **keine** gleichnamige Datei — sie sind also weder Teil der Gebäudekachel noch ein eigenes Bewegtbild | **gemessen** | dieselbe Suche; wo sie stattdessen liegen, ist **offen** |
| **Eine Werkstatt hat 18 Fassungen = 2 Innenzustände × 9 Dachzustände.** Die erste Neunerreihe zeigt den Bau ohne Betrieb (kein Ofen, kein Feuer, keine Haut), die zweite mit | **gemessen** | An Bäckerei (Bogenplätze 41–58), Brauerei (77–94) und Gerberei (131–148) je gleich. Bestätigt Daniels „das geht 18 Gebäude weiter" |
| **`tile_walls.gm1` enthält die Mauern — aber als Datenart 5 (ungepackt), nicht als Datenart 3.** Wer nur die Gebäude-Dateien liest, findet nie eine Mauer | **gemessen** | 72 Bilder: 63× 30×186, 8× 30×87, 1× 30×75 |
| In Datenart 5 stehen 2 Byte je Punkt, aber nur `hoehe − 7` Zeilen — bei allen drei Höhen exakt | **gemessen** | 10740/2/30 = 179 bei Höhe 186; 4800/2/30 = 80 bei 87; 4080/2/30 = 68 bei 75 |
| Der Inhalt von `tile_walls.gm1` sind **Mauertexturen**, senkrechte Streifen in Sandstein, Graustein und Holz — keine fertigen Mauerbilder. Die einzelnen Mauerkacheln stehen als Datenart 3 in `tile_buildings1` | **gemessen** | Bogen aus allen 72 gezeichnet und angesehen |
| Die hohe Mauerkachel ist 30×97 Punkte, die niedrige 30×70; **beide tragen denselben Zinnenkranz**. Zwei der hohen Bilder unterscheiden sich in nur 278 von 2910 Punkten | **gemessen** | `tile_buildings1#0`, `#1`, `#2`, punktweiser Vergleich |
| **Für Getreidefarm, Hopfenfarm, Apfelplantage und Milchviehhof gibt es in KEINER Datei ein Gebäudebild.** Kein Bild hat 10×10 Kacheln, und die drei 9×9-Bilder sind ein europäischer Bergfried, sein Fundament und die Kirche | **gemessen** | alle 20 Dateien der Datenart 3 durchgezählt |
| Von den 20 Dateien der Datenart 3 tragen nur zehn Bauten. Die übrigen sind Gelände (`tile_land*`, `tile_sea*`, `tile_rocks8`, `tile_land_macros`), Brandflecken (`tile_burnt`), Kacheldaten (`tile_data`) und **die Waren auf dem Lagerplatz** (`tile_goods`, 258 Stück zu 2×2) | **gemessen** | dieselbe Zählung |

Leser: `lib/gm1.js` (`leseGm1`, `bildVon`, `ganzesGebaeude`).

## 2. Die drei Nummernsätze

Die häufigste Fehlerquelle. Dasselbe Bauwerk hat drei verschiedene Nummern.

| Satz | Wo er gilt | Quelle | Marke |
|---|---|---|---|
| **AIV-Typ** | in der Datei, Abschnitt 2007 | `BUILDING_TYPE_AIV_FILES_KV` in `sourcehold/tool/convert/aiv/info.py` | **belegt** — 59 benutzte Nummern gegen die gemessenen Grundflächen aller Dateien geprüft, keine Abweichung |
| **Mapper-Typ** | im Speicher, `AIVBuildingStep.buildingType` | Datentabelle der exe ab `0x00B46218`, 79 Werte für AIV 30–108; AIV 10–24 im Schalter davor | **belegt** — aus der exe gelesen und mit den `.variant`-Dateien von `kolunmi/gtk-crusader-village` gegengeprüft |
| **Laufzeit-Typ** | Gebäude-Array, `destroyBuilding` | Sprungtabelle `0x5B79A8`, gleich `sourcehold/data/shc.py` | **belegt** — sieben Anker aus der `PROTECTED`-Liste des Hot-Swap-Moduls stimmen |

Beispiel Bogenmacher: **AIV 51**, im Speicher **50**, zum Abreißen **12**.

Umrechnung im Spiel: `AIVState::convertAIVBuildingTypeToCommandBuildingType` (`0x4ECFE0`).

| Aussage | Marke |
|---|---|
| Mauern, Zinnen und Treppen haben **keine** Laufzeit-Nummer — sie sind keine Gebäude, sondern Kachelbits | **belegt** (Sprungtabelle enthält keinen Mauertyp; `destroyWall` arbeitet auf Kacheln) |
| Lord-Reihenfolge (`aiType`): 0 Rat, 1 Snake, 2 Pig, 3 Wolf, **4 Saladin**, 5 Caliph, 6 Sultan, 7 Richard, 8 Frederick, 9 Phillip, 10 Wazir, 11 Emir, 12 Nizar, 13 Sheriff, 14 Marshal, 15 Abbot | **belegt** — Dateinamenstabelle ab `0x00B46358` |

## 3. Adressen

Alle aus der Ghidra-Referenz `OpenSHC-ref` **abgelesen**.

| Was | Adresse |
|---|---|
| `DAT_AIVState` | `0x01866AB0` |
| `DAT_BuildingsState` | `0x00F98520` |
| `DAT_TileMapState` | `0x01A93208` |
| `DAT_GameState` | `0x0112B0B8` |
| `DAT_AICState` | `0x023FC8E8` |
| `DAT_WallAndPitchState` | `0x00EE19D0` |
| `DAT_GameSynchronyState` | `0x0191D768` |
| `DAT_AIVDefinedData` | `0x00B46124` |

### Bauliste

```
AIVState  +0x04  aivs[9], je AIVSpec = 28056 Byte (0x6D98)
AIVSpec   +0x00 playerID   +0x04 aiType   +0x0C castleID
          +0x14 currentStepGoal          +0x1C buildInterval (Kopie aus der AIC)
          +0x20 totalSteps
          +0x24/0x28 keepXOffset / keepYOffset   +0x2C/0x30 keepX / keepY
          +0x34 aivBuildingSteps[1000], je 12 Byte
          +0x2F14 locationsArray[4000]    +0x6D94 wallLocationsArrayIndex
Schritt   +0x00 buildStatus  +0x01 wait  +0x02 buildingType (Mapper)
          +0x04 quantity     +0x06 flag3 +0x08 location
```

| Aussage | Marke | Beleg |
|---|---|---|
| Ein Baulisten-Eintrag je **Bauschritt**, nicht je Kachel | **belegt** | King1 hat 2600 belegte Kacheln, ein Slot fasst nur 0x922 = 2338 Einträge — je Kachel passt nicht hinein, je Schritt (645) schon |
| Schritte sind 1-basiert, Index 0 bleibt leer | **abgelesen** | der Spielcode läuft `n = 1` bis `totalSteps` |
| Höchstens 999 Bauschritte | **abgelesen** | `aivBuildingSteps[1000]`; größter Wert in echten Dateien ist 991 (`nocturne_rat1`) |
| Zustände: 0 aus, 1 ungebaut, 3 gebaut, 4 kein Platz, 5 keine Rohstoffe | **abgelesen** | Enum `AIVBuildingStepStatus` |
| Zustand 4 wirkt wie 0 — beide überspringen den Schritt | **belegt** | `aiPlaceAIVBuilding` prüft bei `0x4ED461` auf 0 und `0x4ED465` auf 4; im Spiel bestätigt |

### Gebäude

```
BuildingsState +0x00 structCount  +0x08 maxBuildingsCount
               +0x14 buildings[2000], je 812 Byte
Building  +0x08C xPosition  +0x08D yPosition
          +0x0D0 logicalState  +0x0D2 buildingType (Laufzeit)  +0x0D6 owner
          +0x0D8 uid  +0x10C currentHealth  +0x10E maxHealth
```

### Karte

```
TileMapState  LogicLayer          0x01BF8368   int  [80400]
              HeightLayer         0x01D32C38   byte [80400]
              DefaultHeightLayer  0x01D46648   byte [80400]
              WallOwnerLayer      0x01D5A058   byte [80400]
              DamageLayer         0x01DBC2A8   byte [80400]
              BuildingLayer       0x01C95BB8   ushort[80400]
              Logic2Layer         0x01C471E8   byte [80400]
```

**80400 Kacheln, nicht 160000.** Index 0 bis 80399.

### Waren

```
GameState  +0x030D40  playerDataArray = 0x0115BDF8, je Spieler 0x39F4 Byte
PlayerData +0x46C startResources int[25]   +0x4D0 currentResources int[25]
           +0x3864 aivCurrentPauseIndex  +0x3868 aivCurrentPause
           +0x386C aivPauses short[20]    +0x3894 aivPauseDelay
```

`ResourceType`: 1 Holzstämme, 2 Holz, 3 Hopfen, 4 Stein, 5 Teilstein, 6 Eisen,
7 Pech, 8 Teilpech, 9 Weizen, 10 Brot, 11 Käse, 12 Fleisch, 13 Apfel, 14 Bier,
**15 Gold**, 16 Mehl, 17 Bogen, 18 Armbrust, 19 Speer, 20 Pike, 21 Keule,
22 Schwert, 23 Lederrüstung, 24 Eisenrüstung.

### Zeit

`totalGameTicksUnk` = `0x0117CADC`, `dayTicks` = `0x011BC680`, danach Woche und Monat.

**Die Kalenderzähler sind Restwerte des Tickzählers**, keine eigenständigen Uhren:

| Einheit | Ticks | entspricht | Marke |
|---|---|---|---|
| Tag | 50 | — | **belegt** |
| Woche | 200 | 4 Tage | **belegt** |
| Monat | 800 | 4 Wochen | **belegt** |
| Jahr | 9.600 | 12 Monate | **gemessen** (Monat belegt, 12 aus der Anzeige) |

Beleg (Sitzung danie-02, 29.08.2026, laufendes Gefecht): Aus `totalGameTicksUnk` wurden Tag, Woche und Monat **vorhergesagt** und gegen `0x011BC680`/`+4`/`+8` geprüft — sechs Messpunkte, drei unabhängige Vorhersagen, keine Abweichung. `dayTicks = Tick mod 50`, `weekTicks = Tick mod 200`, `monthTicks = Tick mod 800`.

Warnung aus dem eigenen Irrtum: Mit nur zwei Messpunkten ergab sich fälschlich 1600 für den Monat — der dritte Punkt hat es widerlegt. Bei Modulo-Werten braucht es mindestens drei Punkte.

Das erklärt auch die 50er-Schrittweite im Bauprotokoll: **Die KI baut auf Tagesgrenzen.**

### Bautempo

| Aussage | Marke | Beleg |
|---|---|---|
| **Ein Bauschritt dauert genau 50 Ticks — also einen Spieltag** | **belegt** | Messburg `Burg_left_1` (450 Einzelmauern), 445 gebaute Schritte, Formel `Tick = 2153 + (Schritt-2)*50` trifft **alle 445 ohne eine einzige Abweichung** |
| Ein Schritt, der nicht gebaut werden kann, verbraucht seinen Tag trotzdem | **belegt** | 5 Schritte blieben aus (116, 131, 225, 346, 437), die Formel gilt danach unverändert weiter — die Uhr läuft also mit |
| `wait = 20` bei Mauern bedeutet **nicht** 20 Ticks | **belegt** | Mauern entstanden im Abstand von 50 Ticks, nicht 20. Der Zähler sinkt je Baudurchgang, nicht je Tick |
| Es gibt **keinen** Anlaufpuffer am Anfang | **belegt** | Der erste Abstand ist wie alle anderen 50 Ticks (offene Frage 4 damit beantwortet) |

Messbedingungen: Tempo 100, Gold auf 50.000 gesetzt (sonst greift die Armutsbremse — Spieler 3 hatte vorher nur 1.358), Mauern als Messfühler, weil sie beim ersten Bau nichts kosten.

Daraus folgt für die Praxis: Eine Burg mit *n* Bauschritten braucht *n* Spieltage. 450 Mauern = 449 Tage = 22.450 Ticks; bei Tempo 100 sind das 224 Sekunden, im Spiel gut 28 Monate.

Warum 5 Schritte ausblieben, ist **offen** — vermutlich Gelände (Fels, Baum) auf
genau diesen Rasterplätzen. Ihre Lage im Gitter, aus `Burg_left_1.aiv` nachgerechnet:

| Schritt | Kachel | Rasterzeile / Spalte |
|---|---|---|
| 116 | 24, 34 | 7 / 9 |
| 131 | 24, 36 | 8 / 9 |
| 225 | 32, 48 | 14 / 13 |
| 346 | 34, 64 | 22 / 14 |
| 437 | 6, 78 | 29 / 0 |

**116 und 131 liegen im Raster direkt untereinander** — dieselbe Spalte, zwei
Kacheln Abstand. Bei fünf zufällig verteilten Ausfällen unter 450 Plätzen wäre
ein benachbartes Paar unwahrscheinlich; ein Hindernis, das zwei Rasterplätze
gleichzeitig verdeckt, erklärt es dagegen zwanglos. Die Schrittnummern selbst
zeigen kein Muster (Abstände 15, 94, 121, 91).

### Die Gegenprobe: `Burg_left_2`

Ein identischer Wiederholungslauf hält Gelände *und* Schrittnummer konstant und
kann beides deshalb nicht trennen. `Burg_left_2.aiv` löst das: **exakt dieselben
450 Kacheln, aber die Bauschritte in umgekehrter Reihenfolge vergeben.**

Damit schließen sich die beiden Erklärungen gegenseitig aus:

| Ursache | Ausfälle bei Schritt | an Kachel |
|---|---|---|
| **Gelände** | 337, 322, 228, 107, 16 | denselben wie vorher |
| **Schrittnummer** | 116, 131, 225, 346, 437 | 16/64, 16/62, 8/50, 6/34, 34/20 |

Kommt etwas Drittes heraus, war keine der beiden Erklärungen richtig — dann
wäre es tatsächlich Zufall, und der wäre damit auch belegt.

### Spieltempo

`gameSpeed` = `0x01FE7DD8` (Vorgabewert 0x28 = 40, gesetzt in `determineGameTicksToPerform` `0x00487A30`).

| Aussage | Marke | Beleg |
|---|---|---|
| **Ticks pro Sekunde = Tempowert** | **belegt** | Formel bei `0x487B42`: `1000 / gameSpeed` = Millisekunden je Tick. Gemessen im Spiel bei 20/50/100/200 → 20,0 / 50,0 / 99,8 / 199,8 Ticks/s |
| Höchstens 11 Ticks je Bild | **abgelesen** | `0x487BFF`: bei mehr als 10 Tickzeiten Rückstand wird 0xB zurückgegeben. Die Bildrate ist damit die zweite Grenze — bei 60 fps rund 660 Ticks/s |
| Der Wert ist zur Laufzeit frei schreibbar | **belegt** | `core.writeInteger(0x1FE7DD8, n)` wirkt sofort, ohne Nebenwirkungen (Sitzung danie-02) |

### Baukosten

```
in der exe        0x005C21D0   int[110][5]   (BuildingDefinedData +0xA85C)
im laufenden Spiel 0x01124CF4  dieselbe Tabelle (BuildingsState +0x18C7D4)
je Eintrag 20 Byte: Holz, Stein, Eisen, Pech, Gold
Index = Laufzeit-Gebaeudenummer
```

| Aussage | Marke | Beleg |
|---|---|---|
| Die Tabelle ist nach **Laufzeit**-Nummer indiziert | **belegt** | Die gelesenen Werte decken sich mit den bekannten Spielkosten: Hütte 6 Holz, Holzfäller 3 Holz, Brunnen 30 Gold, Stall 400, Kapelle 250, Kirche 500, Kathedrale 1000 — sieben unabhängige Treffer |
| `initBuildingCosts` (`0x00419780`) kopiert sie beim Start aus der exe in den Speicher | **abgelesen** | Wer im laufenden Spiel ändern will, muss die Kopie bei `0x01124CF4` beschreiben, nicht die exe |
| Adresse eines Gebäudes: `0x01124CF4 + laufzeitNr * 20` | **belegt** | aus der Struktur; die fertige Liste steht in `lib/kosten.json` |
| `getBuildingCost` (`0x0040C5F0`) nimmt dagegen die **Mapper**-Nummer | **abgelesen** | Signatur `(BuildingsState*, MappersEnum, int* pStone, int* pGold)` — rechnet intern um |

Die vollständige Tabelle mit Namen und Einzeladressen liegt in `lib/kosten.json`,
erzeugt von `_baue_kostentabelle.js`. 80 Einträge, davon 60 mit Namen; die
übrigen sind Laufzeit-Nummern, die in keiner AIV vorkommen.

### Einheiten

```
DAT_UnitsState = 0x01387F38
  +0x000  maxUnitCount           uint
  +0x004  DAT_UnitCount          uint      <- wie viele Einheiten es gibt
  +0x00C  DAT_LastSelectedUnitID
  +0x020  totalUnitsInSelection
  +0x024  unitCountOfSelection   int[9]    je Spieler
  +0x074  DAT_SelectedUnitsBitFlags byte[400]
  +0x614  units[2500]            Unit, je 1168 Byte   = 0x0138854C

Unit  +0x010 calculatedOwnerPlayerIndex int
      +0x038 healthbar        short      Anzeige
      +0x044 animationSpeed   int
      +0x08C logicalState     short
      +0x08E unitType         short      <- der Typ
      +0x096 owner            short      <- der Spieler
      +0x098 uid              int
      +0x0A0 targetUID        int
      +0x0B6/0x0B8 microXPosition / microYPosition  short
      +0x0C8/0x0CA destinationXPosition / Y         short
      +0x0D4 tile             int        <- Kachel, passt zu den Kartenschichten
      +0x0D8 destinationTilePosition int
      +0x0FA currentIndexInPathPlan   short
      +0x0FC totalSizeOfPathPlan      short
      +0x0FE pathPlanStart    byte[400]  <- der Wegplan
      +0x2D4 healthPercentage short
      +0x33E attackedUnitID   short
      +0x3AE attackedBy       short
      +0x3C8 health           int        <- Lebenspunkte
      +0x3CC maxHealth        int
      +0x3E8/0x3EA attackAtTileX / Y     short
      +0x3F0 killedFlagUnk    short
```

Adresse von Einheit `i`: `0x0138854C + i * 1168`.

| Aussage | Marke | Beleg |
|---|---|---|
| **Grundadresse `0x0138854C`, Schrittweite 1168** | **belegt (Code)** | Am 30.08. aus dem Maschinencode von `spawnUnit` gelesen, nicht aus der Struktur abgeleitet: `0053e44b LEA EAX,[EBX+0xb30]` → `units[1].logicalState` = `0x01388A68`; `0053e465 ADD EAX,0x490` und `0053e482 IMUL EDX,EDX,0x490` → Schrittweite 1168. Gegenprobe: `0x0138854C + 1168 + 0x8C` = `0x01388A68` ✓ |
| Suchgrenze ist `maxUnitCount` = `0x01387F38` (`UnitsState+0x00`) | **belegt (Code)** | `0053e472 CMP EDI,dword ptr [EBX]` mit EBX = UnitsState-Basis. **Nicht** `0x01387F3C` — das ist `DAT_UnitCount` und etwas anderes |
| **Belegt heißt `logicalState` (+0x8C) ≠ 0**, nicht `unitType` ≠ 0 | **belegt (Code)** | `spawnUnit` sucht den freien Platz mit `if (*pUVar3 == ULS_INVISIBLE) break;` auf genau diesem Feld. Ein freier Slot behält den Typ der gestorbenen Einheit |
| Slot 0 wird nie belegt, Vergabe beginnt bei 1 | **belegt (Code)** | `unitID = 1` und `&DAT_UnitsState.units[1]` am Schleifenkopf |
| `units[2500]`, nicht 3000 | **belegt (Code)** | `CMP EDI,0x9c4` = 2500, und die Struktur sagt `Unit[2500]` bei `+0x614` |
| Die Aussage vom 30.08., die Basis oder Schrittweite sei falsch | **zurückgenommen** | Beide waren richtig. Die drei Fehler steckten alle in der Schleife: Belegt-Test über `unitType`, Start bei 0, falsches Zählfeld |
| **Im Spiel bestätigt — alle fünf Tests grün** | **gemessen** | 30.08. um 23:35, Gefechtspfad-Mission 0: `maxUnitCount` 48, **48 belegte Plätze**, **null** Ausreißer bei Typ und Besitzer, Spieler 2 mit genau **einem** Lord (Typ 55) und einem Narren (57). Der Testlauf wurde ohne Menü und ohne Maus gefahren |
| Platz 0 **wird** belegt — die Schleife läuft ab 0 | **gemessen** | `logicalState[0] = 2` bei `maxUnitCount` 48 und 47 Plätzen ab Index 1: 47 + 1 = 48. `spawnUnit` sucht zwar ab 1, aber Platz 0 wird auf anderem Weg belegt. Der Satz „Platz 0 ist nie belegt" war eine Aussage über `spawnUnit`, nicht über das Array |
| (frühere Messung vom selben Abend) | **gemessen** | Der Beleg lag schon vor. Messung vom 30.08. um 21:36 (`ucp3.log`): Besitzer 0 → 258 Einheiten, **0 Lords**; Spieler 1 → 41 Einheiten, **1 Lord**; Spieler 2 → 210 Einheiten, **1 Lord**. Zwei Spieler mit exakt einem Lord — bei falscher Basis praktisch ausgeschlossen |
| Der Test galt als „fehlgeschlagen", weil **Besitzer 0 mitgeprüft** wurde | **Fehler im Testsatz** | Besitzer 0 ist die neutrale Seite: Tiere und herrenlose Bauern. Die hat nie einen Lord. Der Satz hätte „jeder Spieler **ab 1**" heißen müssen |

**Die schärfste Lehre des Tages:** Ein Totschlagtest ist nur so gut wie sein
Satz. Dieser hier war hart formuliert, sah aus wie ein Beweis — und hat einen
Tag lang die richtige Adresse verworfen, weil ein einziges Wort zu weit
gefasst war. Vor der Messung gehört deshalb nicht nur der Widerlegungssatz
aufgeschrieben, sondern auch **wofür er gilt und wofür nicht**.

**Was daraus zu lernen ist:** Der Lord-Test hat richtig angezeigt, dass die Kette
falsch ist. Die Zuweisung *„also stimmt die Basis nicht"* war danach aber
geraten — und hat einen Tag gekostet. **Ein Totschlagtest widerlegt die Kette,
nicht das einzelne Glied.** Nach einem roten Test muss jedes Glied einzeln
gemessen werden, sonst wird das gesunde weggeworfen und das kranke behalten.

`UnitType`: 1 Bauer, 2 brennender Mann, 3 Holzfäller, 4 Bogenmacher, 5 Tunnelgräber,
6 Jäger, 7 Steinmetz, 8 Steinbrucharbeiter, 9 Steinochse, 10 Pechmann,
11–14 die vier Bauernhoftypen — die Kampfeinheiten folgen weiter hinten.

**Was das aufschließt:** Einheiten befehligen (Ziel und Wegplan), Leben und
Werte steuern, Einheiten verwandeln (`unitType` überschreiben), Positionen
tauschen (`tile` tauschen). Für das Ausweichen fehlt noch die Geschossverwaltung.

### Geschosse und andere Objekte

```
DAT_EntityState = 0x02350300
  +0x000000  totalEntityCount
  +0x000004  maxEntityCount
  +0x000010  fireCount
  +0x000014  entityArray[3000]   je 232 Byte   = 0x02350314

Entity  +0x02A entityType  short   <- 1 Pfeil, 7 Armbrustbolzen, 9 Feuer,
        +0x02C owner       short      34/36 Feuerwerfer, 37 Feuerballiste
        +0x030 uid         int
        +0x03E targetX  +0x040 targetY  +0x042 targetZ   short
        +0x044 xPosition +0x046 yPosition                short
        +0x04C tile        int
        +0x078 speedUnk    int
        +0x0D4 unitUID     int     <- welche Einheit es abgeschossen hat
```

Geschoss `i`: `0x02350314 + i * 232`.

**Für das Ausweichen** ist damit alles da, was man braucht: über die Objekte
laufen, die mit `entityType` 1 oder 7 als Geschoss erkennen, aus `xPosition`,
`yPosition` und `targetX`/`targetY` die Flugbahn lesen — und die eigene Einheit
aus dem Zielfeld herausbewegen. Ob die Zeit dafür reicht, ist die offene Frage:
Ein Tick ist bei Tempo 40 gerade 25 Millisekunden, aber das Spieltempo ist
schreibbar.

**Marke: abgelesen.** Im Spiel nicht ausprobiert.

### Einheitentyp umschreiben aendert das AUSSEHEN nicht (02.09.2026)

| Aussage | Marke | Beleg |
|---|---|---|
| `unitType` (+0x8E) laesst sich schreiben, und die Zaehlung folgt sofort | **belegt** | 49 Einheiten von Typ 22 auf 24 gesetzt: Typ 22 verschwindet, Typ 24 steigt von 29 auf exakt 78. Dreimal wiederholt, immer aufs Stueck genau |
| **Die Darstellung aendert sich dabei NICHT** | **belegt** | Dieselbe Gruppe am Bergfried vor und nach dem Tausch: Schleuderer bleiben Schleuderer. Auch als ALLE Einheiten der Karte auf Typ 27 gesetzt wurden - inklusive der Lords - blieb jede Figur, wie sie war |
| `unitType` steuert also die Logik, nicht die Grafik | **belegt** | siehe oben |
| Beim Tausch aendert sich **kein einziges anderes Feld** | **belegt** | Die ganze Struktur (1168 Byte) vor und nach dem Schreiben verglichen: nur das Wort bei +0x08C ist anders - genau das, in das geschrieben wird. Kein Grafikzeiger, kein Animationsfeld, nichts reagiert |
| Ob sich das **Verhalten** aendert | **UNBELEGT** | Bisher wurde nur eine Zahl geschrieben und dieselbe Zahl zurueckgelesen. Weder Reichweite noch Angriffsart noch Wegverhalten wurden gemessen. Daniels Einwand am 02.09.: „ob du das Einheitenverhalten abgeaendert hast, laesst sich auch nur vermuten" - richtig |
| Wo die Darstellung haengt | **offen** | Nicht in der Einheitenstruktur. Entweder liest die Zeichenroutine `unitType` gar nicht, oder es gibt eine getrennte Liste, die beim Erzeugen gefuellt wird |

**Was das fuer Tests bedeutet - unbequem, aber ehrlich:** Vom Einheitentausch
ist bisher NUR belegt, dass sich die Zahl aendert. Weder Aussehen noch
Verhalten. Solange das so ist, taugt er nicht als Werkzeug, sondern nur als
Beobachtung: `unitType` laesst sich schreiben, und die Zaehlung folgt.

### Geloest: Die Figur haengt an spriteID, nicht am Typ

Die Zeichenroutine `renderMap` (0x004E8CF0) liest fuer die Figur **nicht**
`unitType`, sondern:

| Feld | Offset | Bedeutung |
|---|---|---|
| `spriteID` | **+0x0C** | welcher Grafiksatz (die Figur) |
| `gfxNumber` | +0x04 | Bildnummer darin |
| `gmIDUnk` | +0x7E | zweite Ebene (Pferd, Geruest) |

Die Zuordnung Typ zu Grafiksatz steht in `DAT_SPRITE_ID` (**0x00B4E0A0**,
int[80]) - und wird im ganzen Programm nur an **zwei** Stellen gelesen:
`setUnitValues` (0x0053B8E0) beim Erzeugen und beim Umwandeln. **Danach steht
die Figur im Feld und wird nie wieder aus dem Typ abgeleitet.** Genau deshalb
bleibt ein per Direktschreiben umgestellter Schleuderer ein Schleuderer.

### Das Rezept fuer eine ECHTE Umwandlung - gemessen und im Bild belegt

Das Spiel hat einen eigenen Umwandlungs-Pfad (so wird ein arbeitsloser
Handwerker wieder Bauer): `changeUnitType` (0x0053E6C0) ruft im naechsten
Tick `setUnitValues` - dieselbe Funktion wie beim Erzeugen.

**Drei Felder anstossen, den Rest macht das Spiel:**

| Reihenfolge | Offset | Wert |
|---|---|---|
| 1 | +0x2CC `state_2` | 0 |
| 2 | +0x2CA `unitTypeToChangeInto` | Zieltyp |
| 3 | +0x8C `logicalState` | **4** = ULS_TRANSITIONING |

`unitType` (+0x8E) dabei **nicht** anfassen - `setUnitValues` schreibt ihn.

**Belegt am 02.09.2026:** 46 Schleuderer von Spieler 1 umgewandelt; im Bild
standen danach weisse Kreuzritter mit rotem Kreuz, wo vorher Schleuderer
waren. Befehl: `{ "wandle": { "von": 72, "nach": 27, "spieler": 1 } }`.

**Nebenwirkung:** Leben, Tempo und Sichtweite werden auf die Werte des neuen
Typs gesetzt. Das ist gewollt - es ist eine echte Umwandlung, kein Etikett.

### Das Verhalten folgt dem Typ - sofort

`updateUnits` (0x00579300) holt die Update-Funktion **jeden Tick** aus der
Zeigertabelle `PTR_UpdateUnitFunctions` (**0x00B4DF60**, 80 Zeiger, Index =
unitType). Wer nur `unitType` schreibt, aendert also sehr wohl das Verhalten -
ein Schleuderer mit Typ 27 wird ab dem naechsten Tick von `UpdateSwordsman`
gesteuert und sieht dabei weiter aus wie ein Schleuderer.

Auch der Nahkampfschaden folgt dem Typ: `DAT_MELEE_DAMAGE` (0x00B4EE60,
int[80][80]) wird bei jedem Treffer mit Angreifer- und Zieltyp gelesen.

**Damit ist die Bilanz vom Vormittag korrigiert:** Der Typwechsel ist NICHT
wirkungslos - er wirkt auf Verhalten und Schaden, nur nicht auf die Figur.

### Kachelnummer ist NICHT `x = k % 400`

Die Umrechnung, die im Werkzeug stand, ist falsch. Gemessen an einer Gruppe,
die im Bild dicht beieinandersteht:

```
Lord              Kachel 67433
Gruppe daneben    68109, 68327, 68329, 68331, 68545, 68547, 68549, 68764, 68767
```

Innerhalb einer Bildreihe betraegt der Abstand **2**, zwischen den Reihen rund
**215**. Mit der Annahme `x = k % 400` lagen Lord und Gruppe rechnerisch fast
hundert Kacheln auseinander - im Bild stehen sie nebeneinander.

**Folge:** Jede Bereichssuche ueber `x`/`y` liefert falsche Ergebnisse. Am
02.09. fand sie am Bergfried zehn Einheiten, waehrend im Bild rund
fuenfundzwanzig standen. Bis die Geometrie geklaert ist, mit **rohen
Kachelnummern** arbeiten, nicht mit umgerechneten Koordinaten.

### Der Lord

`UT_LORD = 55` im `UnitType`. Damit ist die Todeserkennung einfacher als über
einen Haken in `checkSkirmishGameDefeat`: über das Einheiten-Array laufen und
prüfen, ob es noch eine Einheit mit `unitType == 55`, `owner == spieler` und
`health > 0` gibt. Verschwindet sie oder fällt `health` auf 0, ist der Lord tot.

Kampfeinheiten im selben Enum: 22 europäischer Bogenschütze, 24 Speerträger,
25 Pikenier, 26 Keulenträger, 27 Schwertkämpfer, 28 Ritter; 70 arabischer
Bogenschütze, 71 Sklave, 73 Assassine, 74 berittener Bogenschütze,
75 arabischer Schwertkämpfer.

### Einheitenkosten

```
DAT_BarracksUnitCost   0x00AB9114   uint[7]   Gold, europaeische Kaserne
DAT_NonEuroUnitCost    0x00AB913C   int[11]   Gold, arabischer Soeldnerposten
DAT_EuroUnitResourceCosts 0x00B55260 int[7][4] Waffen und Ruestung je Euro-Einheit
```

Gelesene Goldpreise, europäisch: 12, 20, 8, 20, 20, 40, 40.
Arabisch: 75, 5, 12, 60, 80, 80, 100, 50, 75, 75, 0.

| Aussage | Marke | Beleg |
|---|---|---|
| Das sind die Goldpreise der Einheiten | **belegt** | Die europäischen Werte decken sich mit den Spielpreisen: Bogenschütze 12, Speerträger 8, Armbrustschütze 20, Pikenier 20, Keulenträger 20, Schwertkämpfer 40, Ritter 40 |
| **Welcher Index welche arabische Einheit ist, ist offen** | **vermutet** | Die Zahlen stimmen mit bekannten Preisen überein, aber die Reihenfolge ist geraten. Wer sie braucht, muss einen Preis im Spiel ändern und schauen, wer teurer wird |
| Ob die Tabellen im laufenden Spiel wirken | **offen** | Im Gegensatz zu den Baukosten ist hier **keine** Kopie in einen Zustandsblock bekannt — diese Adressen liegen in der exe selbst |

### Handelspreise

```
MapAndTimeState +0x848  buyAndSalesPriceArray  BuySellPair[25]  (Kauf, Verkauf je Ware)
MapAndTimeState +0x780  copyOfBuyAndSalesPrice BuySellPair[25]
```

Für „alle Ressourcen verkaufen" der richtige Anlaufpunkt, zusammen mit dem
Befehl `GCT_BUY_OR_SELL` (38).

### Balance-Dateien (JSON): Feldnamen und Kostenreihenfolge (SBA, 04.09.2026)

*gemessen von SBA. Quelle: `DanielFleger/shc-vergleichstabelle`, `doku/Bedienungsanleitung.md` Abschnitt 5 - hier nur der Auszug, nicht doppelt gepflegt.*

Die Balance-JSON (Ascension, Team-Liga) bildet ihre Felder so auf die Spielwerte ab - **106 Treffer gegen 2 Abweichungen**, und die zwei waren Fehler in der Tabelle (Katapult/Tribok mit falschen Lebenspunkten), nicht in der Abbildung:

| Tabellenspalte | JSON-Feld |
|---|---|
| Health | `health` |
| Arrow | `arrowDamage` |
| Crossbow | `xbowDamage` |
| Sling | `stoneDamage` |
| Unit base | `baseMeleeDamage` |
| Buildings | `buildingDamage` |
| Towers and gates | `fortificationDamage` |
| Walls | `wallDamage` |

Die Kostenliste ist ein Feld mit fuenf Zahlen, deren Bedeutung nirgends in der Datei steht. Reihenfolge ueber Abgleich mit bekannten Werten ermittelt, **213 Treffer gegen 2**: **Holz, Stein, Eisen, Pech, Gold**. Deckt sich mit der Reihenfolge der Laufzeit-Kostentabelle aus Abschnitt 3 - zwei unabhaengige Quellen.

### Einheiten befehligen: Ziel-Felder reichen nicht, die Funktion muss gerufen werden (04.09.2026)

*gemessen im laufenden Gefecht (Pfad 2, 266 Einheiten) ueber peek/poke.*

Die Bewegungsfelder einer Einheit sind bestaetigt (Einheit i = 0x0138854C + i*1168):
`+0xC4/0xC6` Position x/y, `+0xC8/0xCA` Zielkoordinaten, `+0xD4` Kachel, `+0xD8` Zielkachel (int), `+0xFA` Wegplan-Index, `+0xFC` Wegplan-Laenge, `+0xFE` Wegplan (byte[400]), `+0x374` destinationNeeded (short).

An einer laufenden KI-Einheit abgelesen (Holzfaeller, Spieler 3): Position (199,361), Zielkoordinaten (168,318), Kachel 78878 -> Zielkachel 73644, Wegplan-Laenge 59, Index 13. So sieht "laeuft zu fernem Ziel" aus.

| Aussage | Marke | Beleg |
|---|---|---|
| **Das Schreiben der Ziel-Felder (Zielkachel, Zielkoordinaten, destinationNeeded) bewegt eine Einheit NICHT** | **gemessen** | Poke kam an (Zielkachel wechselte auf den neuen Wert), aber: ein ruhendes Tier blieb stehen, und eine laufende Einheit behielt ihren ALTEN Wegplan (Index/Laenge unveraendert 13/59) statt umzuleiten. destinationNeeded 1/2/4 durchprobiert, kein Effekt |
| destinationNeeded ist ein fluechtiger Ausloeser, kein stehendes Flag | **gemessen** | bei Laeufern wie Ruhenden immer 0 - der Wegfinder verbraucht ihn sofort |
| Der Wegplan (+0xFE) wird in `setDestinationForUnit` berechnet, der Tick-Update FOLGT ihm nur | **abgelesen** | Dekompilat von 0x0053D3D0: teleportUnitToUnitXAndY, dann Pfadberechnung ueber PathConnectionLayer/translationMatrix inline. Kein deferred-Flag |

**Folge fuer das Modul (gehoert SVS):** Einheiten befehligen braucht einen Aufruf von `setDestinationForUnit` (0x0053D3D0). Signatur laut Dekompilat: `BOOLEnum setDestinationForUnit(UnitsState *this, int unitID, uint x, uint y, int reusePathingInfo)` - thiscall, `this` = UnitsState 0x01387F38 (die Funktion nutzt ohnehin die Globale). Also `core.exposeCode(0x0053D3D0, 5, 1)` (this + 4 Argumente), Aufrufart wie bei tryPlaceAIV am ret-imm gegenpruefen. Dann ein Befehl der Art `{ "einheit_ziel": { "nr": N, "x": X, "y": Y } }`. Koordinaten 0..399; ist die Zielkachel kein Spielfeld, liefert die Funktion FALSE (Gueltigkeitskarte 0x21AEC98).

### Mauer nachbauen kostet keinen Stein - halb wie ganz (05.09.2026)

*gemessen im Gefecht (Pfad 2), Mauerkachel 50004 (Steinmauer, volle Hoehe 98).*

Frage aus der Wunschliste: kostet das Nachbauen einer halbkaputten Mauer so viel Stein wie einer ganz kaputten? Antwort: **beide kosten nichts.**

| Aussage | Marke | Beleg |
|---|---|---|
| Der reaktive Nachbau (Hoehe direkt zurueckschreiben) kostet 0 Stein, egal wie stark beschaedigt | **gemessen** | Spieler 4 hatte 122 Stein. Kachel von Hoehe 49 (halb) auf 98 zurueck: 122->122. Von Hoehe 0 (ganz) auf 98 zurueck: 122->122. Gesamtdifferenz 0 |
| Grund: der Nachbau schreibt die Hoehe in den Speicher und geht am Rohstoffsystem vorbei | **belegt** | eine Speicherschreibung hat keine Rohstoff-Nebenwirkung; deckt sich mit Abschnitt 5 |
| Auch der spieleigene KI-Bauweg zieht fuer Mauern keinen Stein ab | **abgelesen** | Abschnitt 5: kein Abzug im Mauerzweig; nur die Pruefung "mind. 1 Stein vorhanden" bei einem schon gebauten Schritt |

**Einschraenkung:** Gemessen am Endstand des Gefechts (Uhr eingefroren); die Wirkung (Hoehenschreiben aendert Stein nicht) ist aber phasenunabhaengig. Der Menue-Bau eines Menschen ueber die Bauleiste zahlt Stein - das ist aber nicht der reaktive Nachbau-Weg.

### Lord-Tod erkennen: der Ausloeser fuer die Kettenreaktion (05.09.2026)

*gemessen im Gefecht (Pfad 2).*

Die Erkennungsregel aus Abschnitt 3 ist bestaetigt: Der Lord ist die Einheit mit unitType == 55, und jeder AKTIVE Spieler hat genau einen. Gemessen: Spieler 2 (Einheit 5, 165000 Leben), Spieler 3 (Einheit 17, 150000), Spieler 4 (Einheit 19, 150000); Spieler 1 (Mensch) hat keinen - in diesem Aufbau nicht besetzt.

| Aussage | Marke | Beleg |
|---|---|---|
| Ein Lord je aktivem Spieler, Typ 55, Leben bei +0x3C8 | **gemessen** | 3 Lords, je genau einer, Leben 165000/150000 (voll) |
| Der Ausloeser ist das Leben, nicht der logicalState | **gemessen** | Lord-Leben 165000 -> 0 gepoked: Leben=0, aber logicalState blieb 2 (Einheit noch da). Wie bei Gebaeuden entfernt das Spiel die Einheit erst beim toedlichen Treffer, nicht beim Erreichen von 0 |
| Robuster Trigger: je Tick das Lord-Leben lesen; faellt es auf <=0 (oder Einheit verschwindet, logicalState 0), ist der Lord tot | **abgeleitet** | folgt aus dem Obigen |

**Fuer die Kettenreaktion:** Der Trigger steht. Die Reaktion selbst (alles abreissen ausser Lager/Markt, Ressourcen verkaufen, Geld an den Verbuendeten) baut auf schon belegten Bausteinen auf (Abriss mit Gruppenschutz, Geld/Waren verschicken) und ist der naechste Schritt.

### Einheiten befehligen: GELOEST - eine Einheit gehorcht (05.09.2026)

*Befehl ins Modul eingebaut (logik.lua, Lua-Sitzung) und live getestet.*

Der Aufruf von `setDestinationForUnit` (0x0053D3D0) ueber den Befehlskanal bewegt eine Einheit zuverlaessig auf eine Kachel - das blosse Schreiben der Ziel-Felder reichte nicht.

| Aussage | Marke | Beleg |
|---|---|---|
| `{ "einheit_ziel": { "nr": N, "x": X, "y": Y } }` schickt Einheit N auf (X,Y) | **belegt** | Einheit 6 von (240,209) auf die befohlene (235,283) gelaufen, Rueckgabe 1 (TRUE) |
| Signatur | **belegt** | `core.exposeCode(0x0053D3D0, 5, 1)` - thiscall, dreimal RET 0x10 = 4 Argumente; Aufruf `(this=0x01387F38, nr, x, y, reusePathing=0)` |
| Koordinaten 0..399; ungueltiges Ziel -> FALSE | **abgelesen** | Gueltigkeitskarte 0x21AEC98 |

Handler in logik.lua:

```lua
if cmd.einheit_ziel ~= nil then
  local z = cmd.einheit_ziel
  local nr, x, y = tonumber(z.nr), tonumber(z.x), tonumber(z.y)
  if nr == nil or x == nil or y == nil then log(WARNING, "EINHEIT: nr/x/y fehlt.") return false end
  _setDest = _setDest or core.exposeCode(0x0053D3D0, 5, 1)  -- lazy
  local ok, r = pcall(_setDest, 0x01387F38, nr, x, y, 0)
  -- r vorzeichenlos zuruecknehmen, dann loggen
end
```

**Schaltet Platz 2 auf** (mehrere Einheiten + Ausweichen): mehrere `einheit_ziel` in einem `befehle`-Batch; fuers Ausweichen Geschosse je Tick lesen und die bedrohte Einheit versetzen.

**Hinweis zur Repo-Angleichung:** Die Aenderung liegt in der deployten logik.lua (getestet). Der Repo-Zweig sgm-lua (24e54f6) ist weit hinter dem deployten Stand; ein Committen der ganzen Datei wuerde fremde Zeilen mitnehmen. Der isolierte Handler oben ist der Patch; die Angleichung des deployten Moduls in den Zweig ist eine eigene Aufgabe.

## 4. Verhalten

| Aussage | Marke | Beleg |
|---|---|---|
| `applyAIV` (`0x004EF0D0`) **liest** keepXOffset/keepYOffset/keepOrientation, setzt sie nicht — der stehende Bergfried bleibt der Anker | **abgelesen** | im Spiel noch nicht gegengeprüft |
| `applyAIV` setzt **alle** Bauschritte auf `unbuilt` zurück | **abgelesen** | Sperren gehören also *nach* den Bauplanwechsel |
| `applyAIV` setzt `currentStepGoal` **nicht** zurück, nur `aivCurrentPauseIndex = 1` | **abgelesen** | |
| **Die Bauschleife beginnt in jedem Durchgang bei Schritt 1** und läuft bis `currentStepGoal`; sie bricht ab, sobald ein Schritt gebaut wurde | **abgelesen** | `aiDecideOnNewBuildings` (`0x4F15C0`): `iVar3 = 1; while (iVar3 <= currentStepGoal) { ... }`. **Damit werden frühe Schritte strukturell nicht übersprungen** |
| `currentStepGoal` ist eine Ober-, keine Untergrenze, und wächst pro Durchgang | **abgelesen** | |
| **Das Bautempo hängt am Gold.** Unter 5001 Gold zählt `aivPoorCounter` hoch, und solange er kleiner als `buildInterval` ist, baut die KI in diesem Durchgang gar nicht | **abgelesen** | `aiDecideOnNewBuildings`, Zeilen 35–44. Deshalb heißt das Feld `aivPoorLimit_OR_AIC_buildInterval` — es ist beides |
| `resourceRebuildDelay` bremst zusätzlich | **abgelesen** | dieselbe Funktion, Zeilen 26–34 |
| `applyAIV` deaktiviert Schritte, deren Mapper-Typ 0 ist (`M_MAPPER_NULL`), ebenso KEEP3 und die Teiche | **abgelesen** | Ein Bauschritt ohne Felder im Gitter bekommt Typ 0 und landet auf `disabled` |
| `applyAIV` wählt die Datei über `aiType` und `castleID`: Index = `castleID - 0x10 + aiType * 8` | **abgelesen** | |
| AIC-Slot = `aiType + 1`, also Saladin = `aics[5]` | **belegt** | `flagType` steht auf genau den Slots 5,6,7,11,12,13 auf 10 — das sind exakt die sechs arabischen Lords. 16 von 16 passen |
| `buildInterval` (AIC `+0x78`) ist 1 bis 5; Rat und Nizar am schnellsten, Sultan am langsamsten | **abgelesen** | aus allen 16 `setAICParameters` gelesen |
| Was `buildInterval` in Ticks bedeutet | **offen** | dafür sind die Messburgen gebaut |
| Ob `buildInterval = 0` erlaubt ist | **offen** | könnte in eine Division laufen — vorsichtig testen |

## 5. Kacheln und Mauern

Bits im `LogicLayer`, Enum `Logic1` — **abgelesen**:

| Wert | Name |
|---|---|
| `0x100` | `L_WALL_OR_GATEHOUSE` |
| `0x200` | `L_CRENEL` (Zinne) |
| `0x400` | `L_BUILDING` |
| `0x800` | `L_STAIRS` |
| `0x4000` | `L_MOAT_DUG_OR_PLANNED` |
| `0x10000` | `L_UNKNOWN_WALL_RELATED` |
| `0x100000` | `L_RIVER` |
| `0x400000` | `L_CRENEL_VARIATION` |
| `0x40000000` | `L_MOAT` |

| Aussage | Marke | Beleg |
|---|---|---|
| `destroyWall` löscht `0x00470B00` — das ist genau die Summe der Mauer- und Schuttbits | **belegt** | Maske und Bit-Namen bestätigen sich gegenseitig |
| Mauerkacheln entfernt man mit `damage = 0`, `height = DefaultHeightLayer[tile]`, `logic = 0` | **vermutet** | aus `destroyWall` rückwärts erschlossen, im Spiel **nicht** geprüft |
| **Mauern kosten die KI nichts** — im Mauerzweig von `aiPlaceAIVBuilding` steht kein einziger Abzug | **abgelesen** | `processPlacementResourceLossForBuildingType` (`0x41BFD0`) wird nur von `placeBuilding`, `aiCreateSiegeUnits` und `ClickPlaceSiegeTent` gerufen, nicht aus dem Mauerpfad |
| **Aber:** war ein Mauerschritt schon einmal gebaut, verlangt die KI mindestens 1 Stein im Lager, sonst fordert sie 5 Stein an und baut nicht | **abgelesen** | `aiPlaceAIVBuilding` Zeile 129: `if (currentResources[4] < 1)`. Beim **ersten** Bau greift die Prüfung nicht |
| Nach dem Bau setzt die KI einen Wartezähler: Mauer 20, Treppe 1, Pechgraben 200 | **abgelesen** | `wait`-Feld im Bauschritt. Das sind **keine Ticks** — siehe Abschnitt *Bautempo* |
| Gold steht in `currentResources[15]` | **vermutet** | aus der Struktur geschlossen, Anzeige nicht verglichen |

## 5b. Im laufenden Gefecht erprobt

Alles hier wurde am 28./29.08.2026 im laufenden Spiel gemacht und von Daniel im Bild bestätigt (Sitzung danie-02, Modul `villagestudio` mit nachladbarer `logik.lua`).

| Aussage | Marke | Beleg |
|---|---|---|
| Eine AIV lässt sich **mitten im Gefecht** auf eine KI legen und wirkt sofort | **belegt** | `setAIVFileForAI` + `tryPlaceAIV` (`0x4F14F0`) + `applyAIV` (`0x4EF0D0`) in einem Tick. Sichtbar: die KI baut ab dem nächsten Tick nach dem neuen Plan |
| `tryPlaceAIV` liefert mitten im Gefecht fast immer `-2` | **belegt** | `computeAIVPlacementFit` (`0x4EF8C0`) prüft jede Kachel mit `isBuildingPlacementAllowedAtTile`; bebauter Boden zählt als Fehlschlag. Die Prüfung ist für den Gefechtsaufbau gedacht — der Rückgabewert muss **ignoriert** werden, sonst wirkt nichts |
| Rückgabewerte kommen **vorzeichenlos** aus `core.exposeCode` | **belegt** | `-2` erschien als 4294967294. Ohne Rückrechnung wird ein Fehlschlag als Erfolg gelesen |
| Bauschritte lassen sich zur Laufzeit gezielt abschalten | **belegt** | `buildStatus = 4` bei `0x4ED465`, geprüft mit 74 Mauer-/Turm-/Torhausschritten: die KI baut ihr Dorf, aber keine Mauer mehr |
| `destroyBuilding` (`0x41A7A0`) reißt **immer die ganze Gruppe** bei `+0x2BC` mit ab | **belegt** | Schleife ab `0x41A80F`. Ohne Gruppenschutz fiel der Bergfried, obwohl sein Typ geschont war: 52 abgerissen, 17 „verschont", danach war er trotzdem weg |
| Der Mauerabriss über `destroyWall` funktioniert | **belegt** | 421 Kacheln in 5 Paketen entfernt, im Bild bestätigt. Damit ist offene Frage 6 beantwortet |
| Die Kachel-Ebenen haben **80.400** Einträge | **belegt** | Lesen bis 160.000 liefert Zufallswerte — 108 „Mauerkacheln" waren frei erfunden |
| Das Spiel lässt sich per Speicherschreiben pausieren | **belegt** | `0x1FEA054` auf 1; `processGameTick+0x116` prüft den Wert. Der Schriftzug „Spiel pausiert" bleibt aus, der Takt steht trotzdem |
| Ein UCP3-Modulhaken am Anfang von `processGameTick` läuft **auch während der Pause** | **belegt** | Der Haken sitzt vor der Pausenprüfung. Befehle kommen also auch im pausierten Zustand an |
| `applyAIV` überschreibt einen Bauschritt nur, wenn dessen Mengenfeld leer ist | **vermutet** | Nach dem Nullen von Zustand, Menge, Typ und Position kamen die frühen Schritte durch. Welches der vier Felder es war, ist nicht einzeln geprüft |
| Der Bauzeiger muss nach `applyAIV` selbst genullt werden | **belegt** | Im Log stand vor dem Reset der alte Wert (41), das Spiel setzt ihn nicht zurück |

### Zwei Fallen, die uns Stunden gekostet haben

**Die Bauliste hat 1000 Einträge, nicht 0x922.** Eine Nullungsschleife über 0x922 Einträge überschreibt den Kopf des Folgeslots — der betroffene Spieler verliert seinen AIV-Slot und baut nie wieder. Sichtbar nur als `kein AIV-Slot fuer Spieler N` im Log.

**Die Feld-Offsets zählen ab dem Slot, nicht ab dem Eintrag.** `entryAddr(slot, nr)` liefert die Basis; Zustand, Typ und Position liegen bei `+0x38`, `+0x3A`, `+0x40`. Wer ab `+0` nullt, trifft die Spielernummer im Slotkopf.

---

## 5c. Auslöser und Live-Eingriffe (30.08.2026)

| Aussage | Marke | Beleg |
|---|---|---|
| Geld lässt sich zwischen Spielern verschieben, laufend und regelbasiert | **belegt** | Regel „ab 200 Gold an Verbündeten", sieben Buchungen ohne Zutun, im Spiel an der Rangliste bestätigt (4802 beim Empfänger) |
| Die Baukosten-Tabelle bei `0x01124CF4` ist im Spiel les- und schreibbar | **belegt** | Hütte (Laufzeit-Typ 1) liest 5 Holz. Adresse von Sitzung danie-2a, im Spiel gegengeprüft |
| **Die Kostentabelle ist vor dem Gefecht leer** | **belegt** | Beim Programmstart liest sie überall 0; `initBuildingCosts` füllt sie erst beim Kartenstart. Wer vorher liest, misst Nullen und hält die Adresse für falsch |
| **Die Schadens-Ebene `0x1DBC2A8` führt KEINE Mauer-Gesundheit** | **belegt** | Bei sichtbar zerschossenen Mauern steht dort für alle fünf Spieler 0. `destroyWall` beschreibt sie, aber sie trägt etwas anderes |
| Mauerverlust ist über die **Anzahl** der Mauerkacheln erkennbar | **belegt** | Zählung je Besitzerwert liefert stabile Werte (510 / 486 / 511 / 509); fällt die Zahl, ist Mauerwerk weg |
| Die Besitzer-Ebene zählt ab 0 | **belegt** | Spieler 3 steht dort als Wert 2 |

**Offen:** Wo Teilschaden an Mauern steht. Bekannt ist nur, wo er *nicht* steht.

---

## 5d. Mauerschaden und die Höhen-Ebene (30.08.2026)

**Der wichtigste Fund des Tages.** Er widerlegt drei Annahmen auf einmal, mit
denen wir stundenlang gearbeitet haben.

| Aussage | Marke | Beleg |
|---|---|---|
| **Beschuss ändert die Logikbits einer Mauerkachel NICHT** | **belegt** | Gemessen im Treffer-Moment: `Logik 0x100 -> 0x100`, weg 0x0, dazu 0x0 |
| **Die HÖHE ist die Gesundheit einer Mauerkachel** | **belegt** | Derselbe Treffer: `Hoehe 98 -> 77`. Gesunde Steinmauer hat 98 |
| Der Schadenswert steigt beim Treffer | **belegt** | `Schaden 0 -> 1` im selben Moment |
| Die Logikbits verschwinden erst, wenn die Kachel **ganz** fällt | **belegt** | Zählung über die Bits sinkt nur bei vollständiger Zerstörung |
| Eine Mauerkachel lässt sich durch Zurückschreiben der Höhe im **selben Tick** heilen | **belegt** | Über 8.700 Heilungen in einem Gefecht, Mauer blieb unter Dauerbeschuss intakt |
| Das funktioniert auch, **während feindliche Einheiten davorstehen** | **belegt** | Im Bild bestätigt — die Sperre der KI („baut nicht bei Feinden in der Nähe") gilt nur für den Bauschritt-Weg |
| Die Höhe darf **nicht** über den Ursprungswert der Kachel gehoben werden | **belegt** | Wer allen Kacheln mit Mauerbit die maximale Mauerhöhe gibt, hebt auch den Lagerplatz an — der trägt dasselbe Bit `0x100` |

### Warum alle früheren Versuche scheitern mussten

Drei unabhängige Gründe, jeder allein hätte gereicht:

1. **Falsches Merkmal.** Wir haben auf verschwundene Mauerbits geprüft. Die
   verschwinden beim Beschuss nicht.
2. **Zu grobe Zeitauflösung.** Eine Prüfung alle 25 Ticks kann einen Treffer
   nicht im selben Tick beantworten.
3. **Der Umweg über die Bauliste.** Selbst ein sofort geöffneter Bauschritt
   wird erst im nächsten Baudurchgang abgearbeitet — das sind 50 Ticks, ein
   Spieltag. Ein Nachbau „im nächsten Tick" ist über die Bauliste
   **prinzipiell unmöglich**.

Der Weg, der funktioniert, geht an der KI vorbei: Kachelhöhe direkt schreiben.

### Das Rezept

```lua
-- Beim Scharfstellen: alle Mauerkacheln merken, je Mauerart die groesste
-- Hoehe als "gesund" nehmen. Untergrenze = halbe gesunde Hoehe.
local gesund = hoechstJeArt[logik & MAUERBIT]
local grenze = math.floor(gesund / 2)
if grenze > ursprungsHoehe then grenze = ursprungsHoehe end   -- nie anheben

-- In jedem Tick: faellt die Hoehe unter die Grenze, zurueckschreiben.
if core.readByte(HOEHE + k) < grenze then
  core.writeByte(HOEHE + k, grenze)
end
```

Mit der Untergrenze bei der Hälfte bröckelt die Mauer sichtbar, hält aber —
das ist der beste Sichtbeweis, weil man Schaden **und** Wirkung gleichzeitig
sieht.

---

## 5e. Kacheln, Gebaeude, Einheiten (30.08.2026 abends)

| Aussage | Marke | Beleg |
|---|---|---|
| **Ein Mauerbit auf einer Kachel heisst NICHT, dass dort eine Mauer steht** | **belegt** | Dasselbe Bit sitzt unter Lagerplaetzen, Torhaeusern und geplanten Bauten. Wer deren flache Kachel auf Mauerhoehe hebt, erzeugt Erhebungen, ueber die niemand laeuft - Softlock. Zweimal am selben Tag passiert |
| Eine Kachel darf **nie ueber ihre Ursprungshoehe** angehoben werden | **belegt** | Einzig verlaessliche Sicherung. Aufnahme nur, wenn die eigene Hoehe ueber dem Ziel liegt |
| Wer Logikbits schreibt, **erzeugt** Mauern statt sie zu erhalten | **belegt** | Phantommauern ueber die halbe Karte. Eine Wacht, die nur Hoehe und Schaden schreibt, kann das prinzipiell nicht |
| Der Schadenswert muss mitzurueckgesetzt werden | **belegt** | Sonst laeuft er hoch und das Spiel zerstoert die Kachel trotz gehaltener Hoehe - Einheiten kamen nach einer Weile durch |
| **Gebaeude-Leben liegt bei +0x120, Maximum bei +0x122** (Basis `0xF98520 + i*0x32C`) | **belegt** | Die Ghidra-Referenz zaehlt ab Gebaeude+0x14; ohne diesen Versatz liest man falsche Bytes und die Wacht sieht nie Schaden. Beleg: `Leben 180/350 -> 1` |
| Ein Gebaeude auf 1 Leben stirbt am naechsten Treffer | **belegt** | Extremwert-Test von Daniel. Erst das Zuruecknehmen von Zustand 3 haelt es am Leben |
| Angreifer merken die Auferstehung nicht | **belegt** | Sie hoeren die Zerstoerung, ziehen zum naechsten Ziel und kommen zurueck - Endlosschleife |
| ~~Das Einheiten-Array bei `0x0138854C` ist widerlegt~~ **Diese Schlussfolgerung war falsch** | **korrigiert 30.08. abends** | Der Lord-Test war richtig und zeigte richtig an, dass die Kette falsch ist (258 Einheiten ohne Lord). Mein Schluss daraus - "also stimmt die Grundadresse" - war jedoch **geraten**. Basis und Schrittweite sind aus dem Maschinencode von `spawnUnit` belegt; krank waren drei andere Glieder: der Belegt-Test (`logicalState` bei +0x8C statt `unitType`), der Startindex (ab 1, nicht 0) und das Zaehlfeld. Siehe Abschnitt 3 |

### Die teuerste Lehre des Tages

**Ein Totschlagtest widerlegt die KETTE, nicht das einzelne GLIED.**

Der Lord-Test war richtig und schlug richtig an. Der Fehler kam danach: aus
"die Kette ist falsch" wurde ohne Pruefung "also ist die Grundadresse falsch".
Tatsaechlich waren Basis und Schrittweite gesund, und drei andere Glieder
krank. Ergebnis: sieben Versatz-Varianten durchprobiert, die alle scheitern
mussten, und eine richtige Adresse faelschlich als widerlegt gemeldet.

Nach einem roten Test gehoert **jedes Glied einzeln geprueft** - sonst wirft
man das gesunde weg und behaelt das kranke. Der erste Einzeltest muss dabei so
klein sein, dass er nur EIN Glied prueft: "Slot 0 hat logicalState 0" haengt
weder von Typnummern noch von Lord-Regeln noch von Schleifenlogik ab.

### Methodik, die sich bewaehrt hat

**Extremwerte statt mittlerer Werte.** Daniel setzte die Gebaeude auf **1**
Lebenspunkt - dadurch kam sofort heraus, dass die Wacht den Todesfall gar
nicht erwischt. Bei 50 Leben haette das Gebaeude ueberlebt und der Test waere
faelschlich als bestanden gewertet worden.

**Totschlagtest vorher festlegen.** Beim Einheiten-Array war die Bedingung
"genau ein Lord je Spieler" vor der Messung aufgeschrieben. Zufallsdaten
erfuellen so etwas praktisch nie - der Test hat die These sauber gekippt,
statt sie zu bestaetigen.

**Falsifikation statt Bestaetigung.** Wer zeigen will, dass etwas immer gilt,
sucht das eine Gegenbeispiel statt weiterer Belege.

---

## 5f. Ein Bild vom laufenden Spiel, ohne Fokus (31.08.2026)

Die Aufgabe: ein Bild vom Spielinhalt, waehrend das Fenster im Hintergrund
liegt und Daniel weiterarbeitet. Geloest — mit einem Weg, der ohne Fenster,
ohne Fokus und ohne jeden Zeichenaufruf auskommt.

| Aussage | Marke | Beleg |
|---|---|---|
| **`PostMessage` an das Spielfenster ist von hier aus unmoeglich** | **belegt** | `PostMessage(hwnd, WM_KEYDOWN, VK_Q, ...)` liefert `false`, `GetLastError` = 5. `IsWindow` sagt gleichzeitig `true`. Das Spiel laeuft erhoeht, unsere Sitzung nicht — Windows (UIPI) sperrt jede Nachricht an ein hoeher berechtigtes Fenster. Der Q-Weg ist damit **nicht** widerlegt, sondern von aussen schlicht nicht erreichbar |
| **`takeScreenshot` toetet den Prozess auch im laufenden Gefecht** | **belegt** | `{ "foto": 1 }` ueber den Dateikanal: Prozess weg, zurueck bleibt `screen_capture_001.bmp` mit 0 Byte. Die Vermutung, es liege am fehlenden Gefecht, ist damit widerlegt — es liegt am Aufrufort |
| **Der Grund steht im Dekompilat**: `takeScreenshot` ruft als Erstes `bltMapGameSurfaceToScreenMenuSurfaceComplete` | **belegt** | Dekompilat von `0x00479540`, Zeile 107. Aus dem Zeichenhaken heraus ist das ein Wiedereintritt. Das Dekompilat liegt als `doku/takeScreenshot_dekompilat.c` daneben |
| **Die Zeichenflaeche ist roher Speicher und laesst sich direkt lesen** | **belegt** | Aus demselben Dekompilat: `puVar10 = surfacePointer_screenMenu + resolutionX * y`, `ushort` je Pixel. Also Zeilenlaenge genau `Breite * 2` Byte, **kein Rand**, Zeile 0 oben. Farbe: B=`(v&0x1F)<<3`, G=`((v>>5)&0x3F)<<2`, R=`(v>>11)<<3` |
| **Das Lua-Modul kann die BMP selbst schreiben** | **belegt** | 1920x1080 aus dem Speicher gelesen und als 6.220.854-Byte-BMP geschrieben, **in 0,36 Sekunden**. Das Bild zeigt lesbar die Spieloberflaeche. Weder Fenster noch Fokus noch Sichtbarkeit spielen eine Rolle |
| Die Flaeche ist **1920x1080**, obwohl das Fenster 1600x900 misst | **gemessen** | `+0x38`/`+0x3C` lesen 1920/1080, `+0x4C` liest 6.220.800 = 1920*3*1080. Passt exakt |
| `io.open` im UCP-Sandkasten schreibt **nur innerhalb des Spielordners** | **belegt** | Absoluter Pfad in die Dokumente: `Invalid path`. Relativ (`ucp/villagestudio/...`) geht |
| **Die Kartenflaeche `+0xD8` hat einen anderen Zeilenabstand** | **gemessen** | Mit `Breite*2` gelesen ergibt sie Rauschen. Die Oberflaechen-Flaeche `+0xD4` dagegen ein sauberes Bild. Welcher Abstand fuer die Karte gilt, ist **offen** — und dank des Blt-Aufrufs auch nicht mehr noetig |
| **Das Format ist RGB555, NICHT RGB565** | **gemessen** | Mit 565 gelesen ist das ganze Bild rotstichig, mit 555 einwandfrei (Versionszeile „V1.41 UCP 3.0.7" lesbar). Das Dekompilat rechnet zwar 565 — unter `graphicsApiReplacer 1.3.0` kommt aber 555 aus dem Speicher. **Messung schlaegt Ableitung**: Der Code der exe beschreibt, was die exe tut, nicht was der Ersatztreiber in den Puffer legt |
| **Der Blt ist aus dem SPIELTICK harmlos** | **belegt** | `bltMapGameSurfaceToScreenMenuSurfaceComplete` (`0x00470610`, thiscall, nur `this`) aus dem Tick-Poll gerufen: Prozess lebt weiter, Bild danach vollstaendig. Toedlich ist nicht die Funktion, sondern **der Aufrufort** — aus dem Zeichenhaken ist sie ein Wiedereintritt |
| Ohne den Blt zeigt die Flaeche ein **Mischbild** | **belegt** | Von Daniel im Bild erkannt: oben das alte Hauptmenue, unten der startende Spielbildschirm. Die Menueflaeche wird nicht von selbst nachgefuehrt — genau deshalb ruft `takeScreenshot` den Blt zuerst |

**Der Befehl:** `{ "id": <neu>, "bild": "menue" }` — schreibt
`ucp/villagestudio/vs_menue.bmp`. Kein `player` noetig, der Zweig liegt vor der
Spielerpruefung. Ein zweiter Zweig `{ "peek": <Adresse>, "worte": <n> }` liest
beliebigen Speicher ins Log.

### Warum die Spielzeit bei ~4010 Ticks stehenbleibt

Die Uebergabe nannte zwei moegliche Erklaerungen: Gefechtsende oder fehlender
Fokus. **Beide waren geraten, und das Bild beantwortet die Frage direkt.**

| Aussage | Marke | Beleg |
|---|---|---|
| Nach `SetupSkirmishMode(0)` steht das Spiel im Auswertungsbildschirm **„Maechtigster Fuerst"** | **belegt** | Bild aus dem Speicher, `doku/bilder/speicherbild_auswertung.png`. Der Lord liegt aufgebahrt — das ist der Niederlage-Bildschirm |
| `currentMenuViewType` steht auf **30 = `MVT_GAME_LOSTUnk`** | **gemessen** | `GameCore+0x0C` gelesen. **Das Spiel ist verloren**, nicht pausiert |
| `currentGameMode` (`0x0191DD80`) liest gleichzeitig **99** | **gemessen** | Der Wert taugt also **nicht** als Anzeige dafuer, ob noch gespielt wird. Wer nur ihn prueft, haelt ein verlorenes Spiel fuer ein laufendes |
| **Der Grund: es ist gar kein vollstaendiges Match** | **belegt** | Daniels Beobachtung am Bild: in der Rangliste steht **nur ein Spieler**, Spieler 1 (rot) fehlt komplett. Ein Gefecht braucht mindestens zwei. `SetupSkirmishMode(0)` setzt die Karte auf, aber besetzt die Spielerplaetze nicht — deshalb ist nach rund 80 Spieltagen Schluss |
| Dreimal wiederholt, dreimal dasselbe | **gemessen** | Zeitraeume Jan.–Mai 1100 und Jan.–Juni 1100; die Uhr blieb bei 3815 bzw. 4008 Ticks stehen |

**Damit ist die Ursachenkette fuer die zweite Aufgabe geklaert, aber noch nicht
behoben:** Solange kein zweiter Spieler besetzt ist, laeuft kein Gefecht lange
genug fuer einen Bau-Messlauf. Der naechste Schritt ist die Spielerbesetzung,
nicht der Gefechtsstart.

### Aus einem Menuebildschirm herauskommen, ohne zu klicken

**Geht** — im Spiel erprobt:

```json
{ "id": <neu>, "menue": 41 }
```

| Was | Wert |
|---|---|
| `DAT_GameCore` | `0x01FE7D10` (Ghidra-Symbol) |
| `menuSwitchDelay` / `currentMenuViewType` / `menuViewToSwitchTo` | `+0x04` / `+0x0C` / `+0x18` |
| `switchToMenuView` | `0x0046B340`, thiscall, `this` + 2 Argumente |
| Ansichtsnummern | 12 Landschaftseditor, 14 Baumenue, **16 Gebaeude-/Statusleiste**, 30 Spiel verloren, **41 Hauptmenue**, 58 Rangliste |

`getAreWeInAInGameMenu` (`0x0046BB60`) ist genau dann wahr, wenn die Ansicht
12, 14 oder 16 ist — das ist die Bedingung, an der auch die Taste Q haengt.

Zweimal ausgefuehrt (30 -> 41), beide Male sauber: das Spiel stand danach im
Hauptmenue und nahm einen neuen Gefechtsbefehl an.

## 5g. Der aiSwapper: was beim Einbau einer KI still scheitert (03.09.2026)

*belegt — im Quelltext von `ucp/modules/aiSwapper-1.2.1.zip` gelesen, danach an
Karl und Franz in der Team-Liga nachgeprueft.*

Wer eine eigene KI in einen Vanilla-Platz haengt, merkt Fehler nicht im Spiel,
sondern gar nicht. Der Swapper laesst den Eintrag weg und schreibt eine Warnung
ins Log. Vier Stellen, an denen das passiert:

**Burgen (`aiv/mapping.json`).** `scripts/aiv.lua` geht `CASTLE_1` bis
`CASTLE_8` durch. Fehlt ein Eintrag, setzt es `castlesToSet[i] = ""` — im
Quelltext steht dahinter der Kommentar `disables castle`. Die Burg faellt also
**nicht** auf die Vorlage des ersetzten Charakters zurueck, sie ist weg. Wer nur
`castle_1` eintraegt, hat auf sieben von acht Plaetzen keine Burg. Dasselbe
passiert, wenn die genannte .aiv-Datei fehlt.

**Sprache (`speech/mapping.json`).** `scripts/sfx.lua` prueft jede genannte
Datei einzeln und setzt den Eintrag auf `nil`, wenn sie fehlt. Es wird **keine**
Endung ersetzt: Ein Verweis auf `Held_plead.wav` findet die daneben liegende
`Held_plead.mp3` nicht. Genau das kostete bei Franz 33 von 34 Spruechen — im
Spiel hoert man dann die Vanilla-Stimme des ersetzten Charakters und sucht den
Fehler im Charakter statt im Dateinamen. Zielformat ist echtes WAV; die
uebrigen Liga-KIs liegen alle als `pcm_s16le`, 44100 Hz, mono vor.

**Videos (`binks/mapping.json`).** Hier gibt es einen ausdruecklichen Sonderweg:
Der Wert `null.bik` wird gesetzt, **ohne** dass die Datei existieren muss
(`bink.lua`, Zeile 41). Das ist der vorgesehene Weg fuer "diese KI hat kein
Video" — besser als der Eintrag wegzulassen.

**Bilder.** `portrait.lua` laedt `portrait.png` und `portrait_small.png` aus dem
KI-Ordner. Die Groessen sind 72x72 und 36x36; alle 18 Liga-KIs halten sich
daran. Fehlt eine Datei, steht `<Name> has no portrait` im Log.

Merksatz: Nach jedem Einbau einmal `ucp3.log` nach `Problems with` und
`has no portrait` durchsehen. Das ist billiger als jede Sichtpruefung im Spiel.

## 5h. Spielerbesetzung: warum ein Gefecht frueh endet, und wie es lange laeuft (03.09.2026)

*gemessen -- im laufenden Spiel ueber den `peek`-Befehl des Moduls.*

Abschnitt 5f schloss aus dem ~4010-Tick-Stopp, `SetupSkirmishMode` besetze die
Spielerplaetze nicht. Die Messung verfeinert das: **die KI-Gegner stehen sehr
wohl im Array -- der fruehe Abbruch haengt an der Zahl der aktiven Spieler.**

`currentAIArray` (int[9], `0x0191DE7C`, in `GameSynchronyState+0x714`) traegt je
Platz die KI-Art: Platz 0 = neutral, Platz 1 = Mensch (Wert 0, also keine KI),
Platz 2..8 = KI-Gegner. Nach `{ "gefecht": N }` gemessen:

| Missionspfad N | currentAIArray[0..8] | KI-Gegner |
|---|---|---|
| 0, 1, 3 | z. B. `[0,0,7,0,0,0,0,0,0]` | **1** (Platz 2) |
| 2, 4 | `[0,0,8,6,6,0,0,0,0]` bzw. `[0,0,2,2,2,0,0,0,0]` | **3** (Plaetze 2-4) |
| 5 | `[0,0,8,4,0,0,0,0,0]` | 2 (Plaetze 2-3) |

Der Abbruch haengt an der Gegnerzahl, nicht an fehlender Besetzung:

| Aussage | Marke | Beleg |
|---|---|---|
| Pfad 0 (1 Gegner) friert bei ~4010 Ticks ein, `currentMenuViewType` = 30 (verloren) | **gemessen** | deckt sich mit 5f |
| Pfad 2 (3 Gegner) laeuft bis **22066 Ticks / 654 Einheiten**, dann ebenfalls `currentMenuViewType` = 30 | **gemessen** | 75 s beobachtet, Uhr 0 -> 672 -> 8665 -> 22066 |
| Der Mensch (Platz 1) hat keinen Bergfried, wir verlieren deshalb immer -- nur spaeter, je mehr KIs sich gegenseitig beschaeftigen | **vermutet** | erklaert beide Endzustaende (view 30); die fehlende Bergfried-Setzung des Menschen ist nicht direkt gemessen |

**Rezept fuer einen Messlauf**, der lange genug laeuft (ein voller 450-Schritt-Bau
braucht 22500 Ticks): `{ "id": <neu>, "gefecht": 2 }` (oder 4) -- drei KI-Gegner,
rund 22000 Ticks echtes Spiel statt der ~4010 bei Pfad 0. Zwischen Laeufen mit
`{ "menue": 41 }` ins Hauptmenue zurueck.

Adressen: `GameSynchronyState`-Basis `0x0191D768` (aus `currentGameMode` 0x0191DD80
minus 0x618), `currentAIArray` +0x714, `SEC_AIVariationArray` +0x738,
`DAT_PlayerSlotArraySomeValue` +0x106db0. `CampaignTrailMission` (0x90 Byte):
`numberOfPlayers` +0xc, `player2AI` +0x14; die Missions-Arrays liegen in
`SkirmishDefinedData` (+0x114 Skirmish-, +0x2e14 Extreme-Pfad).

## 5i. Der Live-Swap erzeugt einen nicht baubaren Plan (03.09.2026)

*gemessen im laufenden Gefecht (Pfad 2) ueber den `peek`-Befehl, mit dem
Vanilla-Nachbarn als Kontrolle.*

Frage 1 (warum bleiben nach einem Umbau Bauschritte ungebaut) hat eine
handfeste, aber unerwartete Teilantwort. Nach einem **Live-Swap mitten im
Gefecht** (`{ "player": 2, "file": "Burg_left_2.aiv" }`) ist der neue Plan
nicht funktionsfaehig -- und zwar KEIN Schritt, nicht nur die fruehen.

Wichtig zur Adressierung, sonst misst man den falschen Spieler:
**`AIVState.aivs[]` ist nach aktiver Reihenfolge gepackt, NICHT nach playerID.**
Gemessen: aivs[1].playerID = 2, aivs[2].playerID = 3, aivs[3].playerID = 4,
aivs[4] = neutral. Der Swap "player 2" landet in aivs-Slot 1. `PlayerData`
dagegen ist nach playerID indiziert (`0x0115BDF8 + playerID*0x39F4`).

| Aussage | Marke | Beleg |
|---|---|---|
| Nach dem Swap: totalSteps korrekt (451 fuer Burg_left_2), currentStepGoal steigt normal (81 -> 148), aivPoorCounter 0, Gold 9975 | **gemessen** | Header von aivs[1] ueber ~60 s verfolgt |
| Aber JEDER Schritt: buildStatus 0 (aus), buildingType 0, quantity 0; nur `location` traegt kleine Rohwerte (309, 333, 357 ...) | **gemessen** | Detail-Dump aivs[1], Schritte 1-30 |
| Die KI baut deshalb nichts -- buildStatus bleibt ueber den ganzen Lauf 0 | **gemessen** | 9 Messpunkte, "000...0" unveraendert |
| Der Vanilla-Nachbar (aivs[2], Spieler 3) baut zeitgleich normal: buildStatus 3, buildingType 50-80, quantity 1, location 74289 (echte Kachel) | **gemessen** | Kontrolle, gleiche Ausleseroutine -- das Layout stimmt, der Fehler ist swap-spezifisch |
| Es liegt NICHT an den drei vermuteten Ursachen aus Frage 1 (Schritt aus / Ziel zu klein / Armutsbremse) | **gemessen** | Ziel steigt, poorCounter 0, Gold ueber 5001 |

**Vermutlicher Grund (ungeprueft):** Der Live-Swap (`swapLive` -> `applyAIV`)
schreibt Gebaeudetyp/Menge/Status nicht in das Layout, das der Spielcode liest.
Massgeblich ist `aivs[slot].aivBuildingSteps[step]` (Stride 0x6D98, Schritt
+0x00 Status, +0x02 Typ) -- so liest es `aiPlaceAIVBuilding` (0x4ED410) Tick
fuer Tick, und so zeigt es der Vanilla-Nachbar. Der Kommentar in init.lua
beschreibt applyAIV dagegen mit dem ALTEN Layout (Stride 0x922, +0x38 Status,
+0x3a Typ). Schreibt der Swap dorthin, sieht der Spielcode 0. Zu pruefen im
Swap-Code (gehoert SVS).

**Abgrenzung:** Das betrifft den Live-Swap. Der normale Startweg
(Dateiumleitung + Neustart -> `LaunchSkirmishGame` -> `applyAIV`) ist davon
nicht zwingend betroffen -- der frueher gemessene Erfolg "Burg_left_1 baut
445/450" (Frage 5, 29.08.) lief ueber diesen Weg, nicht ueber den Live-Swap.

## 6. Widerlegtes

Damit die Irrtümer nicht wiederkommen.

| Was wir glaubten | Was stimmt |
|---|---|
| `0x100000` ist das Mauerbit | Es ist `L_RIVER`. Die Mauerbits sind `0x100`, `0x200`, `0x800`. Aufgefallen beim Nachrechnen: die Maske von `destroyWall` lässt `0x100000` unangetastet |
| `0x4BD` ist die Befehlsnummer für den Mauerabriss | Es ist die Befehls**länge** in Byte (4+4+4+1+1200) |
| Die Adressrechnung des Hot-Swap-Moduls liegt um 4 Byte daneben | Sie stimmt. Der Irrtum entstand aus einer falschen Annahme über dessen Basisadresse |
| `sourcehold/data/shc.py` passt nicht auf die AIV | Es ist die **Laufzeit**-Tabelle und damit richtig — nur eben nicht für die Zahlen in der Datei |
| Abschnitte dürfen roh zurückgeschrieben werden | Kein Beleg dafür. In 129 Originaldateien ist keiner der fünf gepackten Abschnitte roh |
| Abschnitt 2009 ist der größte Bauschritt | Er ist der größte **plus eins** |
| Ein zweites Vorratslager ist als Keimzelle nötig | Jede KI startet mit einem |
| Die frühen Bauschritte werden nach einem Umbau strukturell übersprungen | Die Schleife startet in jedem Durchgang bei Schritt 1. Was aussieht wie Überspringen, ist entweder ein deaktivierter Schritt, ein zu kleines `currentStepGoal` oder die Armutsbremse |
| Bergfried und Vorratslager kann man überbauen | Beide sind eigene Gebäude und lassen sich nicht überbauen. Das Startlager steht nicht in der AIV, ist im Bauplan also unsichtbar |
| Es reicht, die Bauten (2007) und Bauschritte (2008) zu schreiben | Es reicht nicht. Ohne passende 2004 und 2005 zerfällt jedes Gebäude in Einzelfelder, und ohne 2010 zeigt der Editor die Schrittzahl der Vorlage. Alle vor dem 29.08. mit diesem Werkzeug erzeugten AIVs waren davon betroffen |
| Ein verdecktes Fenster laesst sich mit PrintWindow oder der DWM-Vorschau abfotografieren | Nein, **bei aktivem `graphicsApiReplacer`**: beide liefern durchgehend Schwarz (gemessen, 3720 Proben, genau 1 Farbe). Der Ersatztreiber praesentiert nicht in einen von aussen abgreifbaren Puffer -- fuer ein Bild ohne Vordergrund taugt nur der Speicher-Weg aus 5f |
| `CopyFromScreen` des Fensterbereichs liefert das Spielbild | Nur wenn das Fenster obenauf liegt. Im Hintergrund oder verdeckt greift es das **darueberliegende** Fenster ab (gemessen: statt SHC ein fremdes Programm im Bild) |

## 7. Offene Fragen

1. **Warum bleiben nach dem Umbau frühe Schritte ungebaut?** Die Bauschleife startet nachweislich bei 1, überspringt also nichts. Bleiben drei Erklärungen: der Schritt steht auf `disabled` (Mapper-Typ 0), `currentStepGoal` ist zu klein, oder die Armutsbremse greift. Messung: `currentStepGoal`, `aivPoorCounter` und der `buildStatus` der ersten Schritte. **Teilweise beantwortet (03.09.2026), siehe 5i:** Beim Live-Swap bleiben ALLE Schritte ungebaut, weil der Swap den Plan nicht baubar macht (buildStatus/Typ/Menge = 0); keine der drei Erklaerungen trifft. Ob der Startweg dasselbe Bild zeigt, ist offen.
2. ~~**Wie viele Ticks braucht ein Bauschritt?**~~ **Beantwortet** am 29.08.2026: genau 50 Ticks, also ein Spieltag. Siehe Abschnitt *Bautempo*.
3. ~~**Wie viele Ticks hat eine Sekunde?**~~ **Beantwortet** am 29.08.2026: Ticks pro Sekunde = Tempowert, siehe Abschnitt *Spieltempo*. Ein Jahr sind 9.600 Ticks.
4. ~~**Gibt es einen Anlaufpuffer am Anfang?**~~ **Beantwortet** am 29.08.2026: nein. Der erste Abstand ist wie alle anderen 50 Ticks.
5. ~~**Baut das Spiel eine von Village Studio geschriebene AIV wirklich?**~~ **Beantwortet** am 29.08.2026: ja. `Burg_left_1` wurde im laufenden Gefecht aufgelegt und zu 445 von 450 Schritten gebaut. Der Schreiber ist damit im Spiel bestätigt.
6. ~~**Greift der Mauerabriss?**~~ **Beantwortet** am 29.08.2026: Ja, 421 Kacheln entfernt, im Bild bestätigt. Zwei Korrekturen am Rezept: die echten Mauerbits sind `0x100|0x200|0x800|0x10000|0x400000`, und die Besitzer-Ebene zählt **ab 0** — Spieler 3 steht dort als 2.

## Wie man selbst nachsieht

Ghidra ohne Oberfläche:

```
~/ghidra/ghidra_12.1.2_PUBLIC/support/analyzeHeadless.bat \
  %USERPROFILE%/ghidra-projects OpenSHC-ref \
  -process -noanalysis \
  -scriptPath %USERPROFILE%/ghidra-scripts \
  -postScript <Skript>.java
```

Die Skripte liegen in `doku/ghidra/`. Zwei Stolpersteine: `Enum` ist mehrdeutig
(immer `ghidra.program.model.data.Enum` ausschreiben), und die Ausgabe braucht
`| sed 's/^INFO  <Skript>.java> //; s/ (GhidraScript)  $//'`.

An den Dateien messen: `_pruefe_gebaeude.js`, `_pruefe_schreiben.js`,
`_untersuche_nummer.js <Nr>`.

---

## 8. Kosten, Zeit und Bevölkerung je Bauschritt im AI-Toolkit (07.09.2026)

*Auftrag von Krarilotus aus dem Discord: „ich möchte zu einem Bauschritt gehen
und sehen, was die Burg bis hierhin gekostet hat, wie viel Bevölkerung ich habe
und wie viel Zeit vergangen ist." Monsterfish ergänzte: die Balance muss
einlesbar sein. Gebaut ist Punkt 1 und 2 sowie die Zeit aus Punkt 3; die
Produktionsschätzung ist offen und steht unten begründet.*

### 8a. Die Brücke zwischen zwei Nummernsätzen — der eigentliche Fund

Das AI-Toolkit nummeriert seine Bauarten **nicht** nach dem AIV-Typ aus
Abschnitt 2, sondern nach dem **Mapper-Typ**. `config/aiv_constants.json` sagt
61 = Keep; die AIV-Nummer 61 ist dagegen die Holzfällerhütte. Wer die
Kostentabelle direkt an die Editornummer hängt, rechnet systematisch falsch,
ohne dass es auffällt — die Zahlen sehen plausibel aus.

| Aussage | Marke | Beleg |
|---|---|---|
| Die Typnummern des AI-Toolkits sind Mapper-Nummern | **gemessen** | Über `gebaeude.json` (Mapper→AIV) auf `kosten.json` gelegt: 34 unabhängige Namenspaare decken sich vollständig — Fletcher/Bogenmacher, House/Hütte, Stables/Stall, Windmill/Mühle, Healers/Apotheke, Keep/Bergfried, Stockpile/Lagerplatz, High Wall/Steinmauer, Stair/Treppe, Tower3/Geschützturm … keine einzige Abweichung |
| Der Rechenweg Editor-Typ → AIV-Nummer → Baukosten trägt | **gemessen** | 128 AIV-Dateien aus `SHC KCC 2024/aiv` gelesen, 65 verschiedene Bauarten. 64 davon sind bepreist oder ausdrücklich als kostenlos begründet |
| Beide Torhaus-Durchfahrten teilen sich einen Preis | **abgeleitet** | Die Laufzeit-Kostentabelle hat je Torhausgröße nur **eine** Nummer (rt 45, rt 46), die AIV kennt zwei Ausrichtungen (40/41, 42/43). N-S bekommt darum den Preis von O-W |
| **Der Stadtgarten (AIV 94, Mapper 169) hat keinen Preis** | **offen** | In der Laufzeit-Kostentabelle ist ihm kein Eintrag zugeordnet. Es gibt zwei namenlose Zeilen mit je 30 Gold (rt 102, rt 105), aber nichts entscheidet zwischen ihnen. Nicht geraten: die Anzeige meldet „Price unknown, not counted: 2x Town Garden" |

### 8b. Was die Anzeige rechnet, und woher jede Zahl kommt

| Zahl | Quelle | Marke |
|---|---|---|
| Holz / Stein / Eisen / Pech / Gold bis Schritt N | Kostentabelle aus der exe bei `0x005C21D0`, Summe über die Schritte 1..N | **belegt** (Tabelle), **gerechnet** (Summe) |
| Mauern, Zinnen, Treppen, Wassergraben | kosten die KI nichts, siehe Abschnitt 5 | **abgelesen** |
| Bergfried, Lagerplatz | stehen beim Start schon da, kein Abzug | **abgeleitet** |
| Vergangene Spielzeit | `Tage = Schritte − 1`, ein Schritt = 50 Ticks = ein Spieltag; Monat = 16 Tage, Jahr = 192 Tage | **belegt** (Bautempo, 445 von 445 Schritten) |
| Bevölkerung gestellt / gebraucht | `config/aiv_gamedata.json`, nur bis Schritt N gezählt | **übernommen** aus dem Toolkit |
| Arbeiterbedarf der AIC | der vorhandene Rechenweg der Figuren-Seite (`window.characterPopulation.calculateAt`), gefüttert mit der Bevölkerung **bis zu diesem Schritt** statt mit der Gesamtzahl | **übernommen** |
| Hopfenfarmen | Anzahl aus demselben Rechenweg, Art aus `Farm1..Farm8` der AIC | **abgeleitet** |

Die Zeitangabe ist ausdrücklich eine **Untergrenze**: ein Schritt, der nicht
gebaut werden kann, verbraucht seinen Tag zwar trotzdem (belegt), aber eine
klamme KI wartet. Das steht auch so in der Oberfläche, damit niemand die Zahl
für eine Zusage hält.

### 8c. Balance-Dateien einlesen

Die Oberfläche liest eine Balance-JSON (Ascension, Team-Liga) im Browser ein —
`<input type="file">` plus `FileReader`, ohne Änderung am Hauptprozess — und
merkt sie sich im `localStorage`. Gebraucht wird nur der Abschnitt `buildings`:
je Gebäudename ein Feld `cost` mit fünf Zahlen in der Reihenfolge Holz, Stein,
Eisen, Pech, Gold (siehe Abschnitt 3, *Balance-Dateien*).

**Die Falle, die der Test gefunden hat:** ein Gebäude kann in der Balance stehen
und trotzdem **kein** `cost` haben — in `ascension.json` gilt das für sechs
Gebäude (Fletcher, Mill, Hunters hut, Armory, Drawbridge, Water pot), sie haben
dort nur `health`. Dann bleibt der Vanilla-Preis stehen. Wer das übersieht,
rechnet diese Gebäude als kostenlos.

Die Namenszuordnung Editor → Balance ist von Hand gemacht, weil sie sich nicht
ableiten lässt: House/Hovel, Healers/Apothecary, Windmill/Mill, Trading
Post/Marketplace, Rack/Stretching rack, Dunking Pool/Dunking stool. **49 Namen,
alle 49 in beiden Balance-Dateien wiedergefunden** — hätte ich Namen erfunden,
wären sie nicht in zwei unabhängig gepflegten Dateien vollständig vorhanden.

### 8d. Ein Totschlagtest, der zuerst danebengriff

Vorher aufgeschrieben war unter anderem: *„Für die Namenszuordnung müssen die
Balance-Werte in der Mehrheit mit Vanilla übereinstimmen; unter 50 Prozent
verwerfe ich die Zuordnung."* Ergebnis: Ascension 5 von 45, Team-Liga 3 von 48.
Nach dem eigenen Maßstab: durchgefallen.

Der Test war falsch gebaut, nicht die Zuordnung — **beide Balancen ändern fast
jeden Preis**, der Test konnte „Zuordnung richtig, Balance stark verändert"
nicht von „Zuordnung falsch" unterscheiden. Das ist genau der Fehler aus dem
Fehlerhub mp-16, nur beim Test statt beim Urteil: sauber gemessen, aber eine
andere Frage beantwortet als die gestellte.

Der Ersatz unterscheidet: **geordnete Familien.** Kapelle < Kirche < Kathedrale
(Gold), kleines < großes Torhaus (Stein), Turm3 < Turm4 < Turm5 (Stein) — in
Vanilla **und** in beiden Balancen, 12 Ordnungsvergleiche. Eine verwürfelte
Zuordnung überlebt das nicht. Dazu die Handnachrechnung an `Abbot1.aiv`: ein
zweiter, unabhängiger Zählweg im Test selbst trifft an vier Stellen der
Bauliste aufs Stück genau dieselbe Summe.

Am Bildschirm nachgezählt (Schritt 40 von `Abbot1.aiv`, Vanilla): Holz
9×6 + 3×10 + 20 + 20 + 20 + 5 + 5 = **154**, Stein 15, Gold 1000 + 7×50 + 100 +
100 + 2×60 + 45 = **1.715**. Die Anzeige nennt dieselben Zahlen.

### 8e. Was NICHT gebaut ist, und warum

**Punkt 3 aus dem Auftrag ist nur zur Hälfte beantwortet.** Die vergangene Zeit
steht da, der Produktionswert nicht.

- **Produktionsraten sind nirgends gemessen.** Wie viel Stein ein Steinbruch je
  Spieltag liefert, wie lange ein Holzfäller für eine Ladung braucht, wie stark
  ein Ochsenkarren das ändert — dazu steht in diesem Wissensstand keine Zahl.
  Ohne Messung wäre jede Produktionsangabe geraten.
- **Das Kartenfitting fehlt.** „Auf einer konkreten Karte" heißt: wie viele
  Stein- und Baumfelder in Reichweite des Dorfes liegen. Die Kartendaten sind
  im Toolkit vorhanden (`iso-view`, `game-map`), aber die Auswertung ist eine
  eigene Baustelle.
- **Der „Hopfarm fix on/off"**, den Krarilotus nennt, ist hier nicht abgebildet.
  Sichtbar ist nur, wie viele der geöffneten Farmen laut `Farm1..Farm8`
  Hopfenfarmen sind. Was der Fix am Verhalten ändert, ist ungemessen.

Der nächste Schritt für die Produktion wäre eine Messung im laufenden Spiel:
Warenstand eines Spielers über eine feste Zahl Ticks mitschreiben, bei bekannter
Gebäudezahl — dieselbe Methode wie beim Bautempo.

### 8f. Wo der Code steht

Alles im AI-Toolkit unter `Tools/AI-Toolkit`:

| Datei | Was drin ist |
|---|---|
| `src/js/castle-cost-data.js` | **erzeugte** Tabelle: je Editor-Typ Vanilla-Preis, Balance-Name, Begründung bei Nullpreis |
| `src/js/castle-cost-model.js` | der Rechenteil, ohne Oberfläche — deshalb ohne Fenster testbar |
| `src/js/castle-cost-panel.js` | die Anzeige; hängt sich selbst in die Bauleiste |
| `src/css/castle-cost-panel.css` | eigene Stildatei |
| `tests/castle-cost-panel.test.js` | die Totschlagtests, 11 Stück |

`castle-editor.js` ist nur an zwei Stellen angefasst: ein Nachlader für die drei
Dateien und ein Aufruf am Ende von `renderBuildList()`. `index.html` und
`combined.css` bleiben unberührt — die Oberfläche wird im Code gebaut und
eingehängt, das Stylesheet per `<link>` nachgeladen.

Die Tabelle erzeugt `src/js/castle-cost-data.build.js` — ein Node-Skript, das
die Oberfläche nie lädt — aus `aiv_constants.json`, `gebaeude.json` und
`kosten.json`. Ändert sich eine der drei Quellen, wird die Tabelle neu erzeugt
statt von Hand nachgepflegt: `node src/js/castle-cost-data.build.js`.

## 9. Gruppen, Kopierspeicher und Tastenkürzel im Burgeneditor (07.09.2026)

Aus Krarilotus' Wunschliste; alles im AI-Toolkit, alles neben `castle-editor.js`
statt darin.

### 9a. Die Tastenkürzel ließen sich nie speichern

Das Fenster zum Umlegen gab es schon (Menü *Edit → Customize Castle
Shortcuts…*, nur solange der Burgeneditor vorn ist), samt Merken im `localStorage` unter `aiv.castleToolShortcuts.v1`.
Nur speichern ließ es sich nie: `DEFAULT_TOOL_SHORTCUTS` in `castle-editor.js`
kennt **sieben** Werkzeuge, das Gitter in `index.html` zeigt **sechs** — das
Füllwerkzeug (`bucket`) fehlt. Beim Speichern läuft `validateToolShortcuts`
über alle sieben und wirft für das fehlende `bucket` "needs a primary
shortcut". Die Meldung nennt sogar nur den nackten Schlüssel `bucket`, weil
`toolLabel()` diesen Namen gar nicht kennt — ein Hinweis darauf, dass die Zeile
beim Nachrüsten des Füllwerkzeugs schlicht vergessen wurde.

Repariert wird das von außen: `editor-extras.js` hängt die fehlende Zeile beim
Start ins Gitter, mit demselben Tastenverhalten wie die vorhandenen Felder
(Buchstabe/Ziffer schreibt, Rücktaste leert). Danach speichert das vorhandene
Fenster, und die Wahl überlebt das Schließen — das erledigt der Editor selbst.

### 9b. Gruppen

Mehrfachauswahl und gemeinsames Verschieben gab es schon; es fehlte der Name
und das Wiederfinden. Eine Gruppe merkt sich **Bautyp und Feld** ihrer
Mitglieder, nicht die Nummer des Bauschritts — die verschiebt sich beim
Umsortieren, das Feld nicht. Abgelegt wird je Burg unter
`aiv.castleGroups.v1`, Schlüssel ist der Dateipfad in Kleinschrift mit
Schrägstrichen (sonst wären derselbe Pfad in zwei Schreibweisen zwei Burgen).
Wird eine noch ungespeicherte Burg gespeichert, wandern ihre Gruppen mit.

Nach einem Zug prüft das Modul, ob **alle** Mitglieder um denselben Betrag
gewandert sind. Nur dann lernt die Gruppe die neuen Felder. Wurde stattdessen
gelöscht, ersetzt oder umsortiert, bleibt sie unverändert stehen, statt sich
still etwas Falsches zu merken.

### 9c. Kopieren zwischen zwei Burgen

`state.copyBuffer` wird beim Laden einer anderen Burg auf `null` gesetzt
(`loadDocument`, `newFile`), dazu bei Rückgängig, bei Escape und bei jedem
Werkzeugwechsel weg vom Kopierwerkzeug. Der Kopierspeicher liegt deshalb
zusätzlich unter `aiv.castleClipboard.v1` und wird vor dem Einfügen
zurückgereicht — in der **Anfassphase** des `keydown`, damit er dem Editor
schon vorliegt, wenn dessen eigener Hörer am Fenster drankommt. Eingefügt wird
danach von ihm selbst über `placeCopy`, also mit denselben Prüfungen wie beim
Setzen: Kartenrand, Höchstzahl, Überlappung, gesperrte Bauschritte. Das Modul
baut keinen zweiten Einfügeweg.

Was aus dem Speicher zurückkommt, wird vorher Feld für Feld geprüft
(`sanitizeClipboard`); passt etwas nicht, gilt der Speicher als leer.

### 9d. Die flache Ansicht gibt es schon

Krarilotus' "flache Ansicht" ist die vorhandene Kartenansicht: `screenToTile`
rechnet mit `(x - panX) / cell` in einem geraden Quadratraster, ohne jede
Schrägstellung. Der Knopf **Map** in der Werkzeugleiste schaltet sie ein und
aus, sie steht beim Start offen. Gebaut wurde dafür nichts.

### 9e. Wo der Code steht

| Datei | Was drin ist |
|---|---|
| `src/js/editor-extras.js` | Gruppen, Kopierspeicher, die fehlende Kürzel-Zeile; Rechenteile ohne Fenster, deshalb testbar |
| `src/css/editor-extras.css` | eigene Stildatei, per `<link>` nachgeladen |
| `tests/editor-extras.test.js` | 7 Tests auf die Rechenteile und die Einhängepunkte |

`castle-editor.js` ist an genau zwei Zeilen angefasst: `extras: { … }` im
`window.castleEditor`-Block und ein Nachlader für `editor-extras.js` am Ende.
`index.html` und `combined.css` bleiben unberührt.

## 10. Gegenprüfung der 2.5D-Ansicht: Zeichenreihenfolge und Geländehöhe (07.09.2026)

Nachgeprüft wurde die Arbeit an `src/js/iso-geometry.js` und `src/js/iso-view.js`
im AI-Toolkit — unabhängig gemessen, nicht nachgelesen. Nichts hier ist geändert
worden, das ist ein Prüfbericht.

### 10a. Die neue Tiefenzahl trägt — in allen vier Kartendrehungen

`depth(item) = gx + gy + (kacheln − 1)` (vorher `+ 2·(kacheln − 1)`).

Ausgezählt über alle 128 mitgelieferten `.aiv` mit 113.555 gesetzten Feldern, je
Datei in allen vier Drehungen (`rotateGrid` 0/2/4/6), also so, wie die Ansicht
eine Burg auf einen Startplatz legt:

| Drehung | Paare „b liegt vor a" | alt falsch | neu falsch | Paare „b liegt hinter a" | alt falsch | neu falsch |
|---|---|---|---|---|---|---|
| 0 | 275.869 | 6.689 | 0 | 312.471 | 217 | 0 |
| 2 | 280.541 | 7.031 | 0 | 311.024 | 229 | 0 |
| 4 | 312.471 | 7.271 | 0 | 275.869 | 257 | 0 |
| 6 | 311.024 | 6.903 | 0 | 280.541 | 219 | 0 |

Maßstab: zwei Gegenstände zählen nur, wenn sich ihre Bilder auf dem Bildschirm
seitlich überhaupt berühren; „vor" heißt, der eine hat ein größeres gx oder gy
als der ganze Grundriss des anderen. Die Voraussetzung dafür — jedes Bild ist so
breit wie sein Grundriss, `breite = 32·n − 2` — an allen 311 Bildern und 11
Bodenplatten des Katalogs nachgezählt, null Abweichungen.

Im Bild: ein 7×7-Torhaus mit je einer Zinnenmauer an allen vier Seiten. Mit der
alten Zahl verschwinden **alle vier** Mauern hinter dem Torhaus; mit der neuen
verdecken die beiden vorderen das Torhaus, die beiden hinteren bleiben dahinter —
und das in jeder der vier Drehungen gleich.

### 10b. Die Höhentabelle ist richtig gelesen

Selbst dekompiliert, nicht übernommen:

* `Constructor_TileMapState` (0x00515f40) setzt `refreshCertainTileMap = 2`.
* In `updateShowHiLayerOrResetChangedLayer` (0x00501a20) heißt Betriebsart 2
  `tabelle[h] = h`, Betriebsart 1 `tabelle[h] = (h>>2)+1`; 3 und 4 fahren die
  Tabelle zwischen beiden hin und her (das ist die „gesenkte Ansicht").
* `renderMap` (0x004e8cf0) setzt `DAT_RenderMap_YOffset =
  heightBasedScreenYOffset[HeightLayer[Feld]]` und **zieht** ihn von der
  Bildschirmzeile ab.

Die normale Gefechtsansicht hebt eine Kachel also um genau so viele Bildpunkte,
wie ihr HeightLayer-Byte sagt. Auf *Rock Face* sind das im Dorf 130 gegen 8 —
122 Punkte, gut siebeneinhalb Kachelhöhen.

### 10c. WAS NICHT STIMMT: ein Bauwerk kennt nur EINE Bodenhöhe

`bauHoehe` in `iso-view.js` nimmt die Höhe **eines** Feldes — der Südecke — für
das ganze Bauwerk. Der Kommentar dort begründet das mit „das Spiel lässt auf
einer Kante ohnehin nicht bauen". Das ist eine Annahme über die Bauregeln des
**Spiels**; die Ansicht legt aber eine `.aiv` auf eine **rohe** Karte und ebnet
den Boden nicht ein. Gemessen über alle 128 Burgen auf allen Startplätzen:

| Karte | mehrfeldrige Bauten | auf unebenem Boden | davon Stufe ≥ 16 Punkte |
|---|---|---|---|
| Rock Face | 41.225 | 3.166 (7,7 %) | 2.537 (6,2 %) |
| Craggy Cliffs + Crete Peninsula + A Friend Indeed | 181.390 | 6.338 (3,5 %) | 409 (0,2 %) |

Größter Unterschied unter einem einzigen Grundriss: 130 Punkte. Im Bild hängt
eine Hütte dann zur Hälfte in der Luft über der Steilkante, die nächste steckt
zur Hälfte im Fels. Auf felsigen Karten ist das ein sichtbarer Fehler, auf
sanften Karten selten.

Einzelfeldrige Sachen sind davon nicht betroffen, und Bäume erst recht nicht:
die malt `game-map.js` mit der Hebung **ihrer eigenen** Kachel ins Geländebild
(`paintTree(sx, sy, hit, hebung)`), sie können gar nicht schweben.

### 10d. Was sonst geprüft wurde und hält

* **Maus über Höhen.** Für jedes der 10.000 Dorffelder den Bildpunkt seiner Mitte
  ausgerechnet, dort geklickt und nachgesehen, welches Feld der Editor bekommt:
  Drehung 0 → 9.787 genau richtig, 211 richtig verdeckt (an einer Steilkante
  liegt das tiefe Feld hinter einem höheren), 2 echte Fehltreffer um ein Feld.
  Drehung 4 → 9.377 / 614 / 9.
* **Löcher im Gelände.** An der Mitte jeder Dorfkachel geprüft: Rock Face
  0,00–0,33 % ohne Boden, Craggy Cliffs und Crete Peninsula 0,00 %.

### 10e. Wo die Prüfstücke liegen

Skripte und Bilder im Ablageordner der Sitzung, Unterordner `pruef2`:
`scan2.mjs` / `scan3.mjs` (Reihenfolge in vier Drehungen), `uneben.mjs`
(unebener Boden unter Bauten), `loecher.mjs`, `maus.html` (Maus-Gegenprobe),
`probe.html` + `srv.js` (zeichnet durch die **echte** `iso-view.js` im Browser).

## 11. Die drei Rahmen der Drehung, und wo der Bergfried sitzt (17.09.2026)

Beim Bauen der Startplatz-Marken im AI-Toolkit hätte ich mich fast verrannt:
zwei Rechenwege für dieselbe Frage, und der eine sah falsch aus. Er war es
nicht — ich hatte die Drehungen verwechselt. Damit das niemandem noch einmal
passiert, stehen die Rahmen hier.

### 11a. Drei Rahmen, nicht zwei

* **Weltfeld** — so steht es in der `.aiv`, ungedreht. Der Bergfried sitzt dort
  immer auf (43,43) und ist 7×7 Felder groß.
* **Kartenlage** — dasselbe Feld, gedreht wie das Spiel das Dorf auf die Karte
  legt. Die Drehung bringt der Startplatz mit (`keepOrientation`, Spielwerte
  0/2/4/6); die `.aiv` weiß nichts davon.
* **Anzeigefeld** — was auf dem Schirm an dieser Stelle liegt: Kartenlage plus
  die Handdrehung (Taste C nach links, X nach rechts).

**Ohne Handdrehung sind Kartenlage und Anzeigefeld dasselbe.** Genau deshalb
fällt eine Verwechslung so lange nicht auf: der Standardfall verdeckt sie.

Die beiden Seiten rechnen unterschiedlich, und das muss man wissen:

| Was | Rechnung | Feldzahl in `rotateGrid` |
|---|---|---|
| Bauwerke (`turnedTiles`) | EIN Schritt: Karte + Hand | die des Bauwerks (7 beim Bergfried) |
| Kachelgrund (`mapTileForView`) | ZWEI Schritte: Handdrehung heraus, dann auf den Startplatz schieben | die des Bergfrieds (7), über `keepAnchor` |

`rotateGrid` rechnet mit `last = 100 - Feldzahl`, `unrotateGrid` immer mit
`last = 99`. Dass beide Wege trotzdem aufeinandertreffen, folgt **nicht** aus
der Formel — es ist gemessen.

### 11b. GEMESSEN: der Bergfried sitzt auf jedem Startplatz richtig

Alle 861 Startplätze der 189 Karten, mal vier Handdrehungen = 3.444 Fälle. Für
jeden: das Anzeigefeld, auf dem der Bergfried des Dokuments sitzt, durch
`mapTileForView` geschickt und in Schicht 1049 nachgesehen.

* **3.444 von 3.444** landen auf Bautyp 41 — dem Bergfried der Karte.
* Die Ecke wandert mit der Handdrehung (0/0, 6/0, 6/6, 0/6), die 7×7-Fläche
  bleibt dieselbe.
* Hin- und Rückweg (`mapTileForView` / `viewTileForMap`) treffen in allen 3.444
  Fällen dasselbe Feld — auch für Kartenfelder weit außerhalb des Dorfes, auf
  denen die Marken der anderen Startplätze hängen.

Am Bild gegengelesen: die 49 Felder des Kartenbergfrieds als Punkte über die
Ansicht gelegt, „A Friend Indeed" Startplatz 1 (84/223, Drehung 6) — die Raute
deckt den Turmfuß.

### 11c. GEMESSEN: der Bergfriedblock ist flach, der Ring darum nicht

Zu Abschnitt 10c (ein Bauwerk kennt nur EINE Bodenhöhe): den Bergfried trifft
das nicht.

* **0 von 861** Startplätzen haben einen unebenen Bergfriedblock — die 49
  Felder tragen immer dieselbe Höhe.
* **847 von 861** haben im Ring rings um den Block eine andere Höhe. Auf
  „A Friend Indeed" steigt es unmittelbar östlich von 8 auf 18, und dort liegt
  der Lagerplatz der Karte (Bautyp 10, 5×5).

Die Stufe direkt neben dem Bergfried ist also der Normalfall, nicht die
Ausnahme. Was im Bild wie ein Fehler am Bergfried aussieht, ist meist diese
Kante.

### 11d. Wo der Code steht

`src/js/iso-geometry.js`: `mapTileForGrid` (Kartenlage → Kartenfeld),
`mapTileForView` (Anzeigefeld → Kartenfeld), `viewTileForMap` (zurück),
`mapTileHeight` (nimmt ohne `viewRotation` Kartenlage, mit ihr Anzeigefeld).
Sonst rechnet das keine Stelle mehr selbst. Die Prüfung steht in
`tests/iso-view.test.js` unter „der Grund liegt unter der Burg".

## 12. Die dunklen Flächen im Boden — und was wirklich fehlt (17.09.2026)

Daniel sah auf den Bildern der 2.5D-Ansicht dunkle Flecken rings um die Burg,
die wie ein Fehler aussehen. Sie sind keiner. Was an derselben Stelle wirklich
fehlt, sind Kakteen.

### 12a. GEMESSEN: die dunklen Flecken stecken in der Karte

Für jede vorkommende Bildnummer der Schicht 1001 die mittlere Helligkeit ihrer
Kachel aus der gm1 gerechnet („A Friend Indeed", 956 Bildnummern, keine
unlesbar):

| Gruppe | Felder | woher die Bodenkachel kommt |
|---|---|---|
| dunkel (Helligkeit < 60) | 1.220 | `tile_land_macros` 1.196×, `tile_castle` 24× |
| Felsfeld (Organismus ≥ 2000) | 314 | `tile_rocks8` 314× |
| Rest | 78.866 | `tile_land_macros` 73.341×, `tile_land3` 3.251×, `tile_land8` 1.596× |

Die dunklen Kacheln sind also gewöhnliche Bodenkacheln des Spiels mit
eingebackenem Schatten. Mit Kontrollgruppe: **81,0 %** der dunklen Felder haben
einen Organismus im Umkreis von zwei Feldern, aber nur **15,9 %** der hellen
(> 100). Der Schatten gehört zum Gewächs daneben. Die Ansicht malt die Kachel
1:1 wie das Spiel — hier ist nichts zu reparieren.

**Und die Felsen fehlen nicht.** Alle 314 Felsfelder bekommen ihre Kachel aus
`tile_rocks8`, sind also Teil des Bodens. Die Pfeilerschicht 1002 trägt auf
4.668 Feldern („A Friend Indeed") einen Wert ohne Höhenkante, gleichmäßig über
`tile_cliffs#1..30` gestreut — ein Vorratswert für den Fall einer Kante, kein
Objekt. `buildTileAtlas` liest ihn deshalb richtig nur an echten Kanten (dort
85 Felder auf dieser Karte, 3.508 auf „Rock Face").

### 12b. WAS FEHLT: 15 % der Gewächse werden übersprungen

Die Liste 1014 hat **genau 2000 Einträge** — Kennungen ab 2000 (FIRST_ROCK)
sind Felsen und haben dort keinen Eintrag. Von den Einträgen darunter:

* `picture` (Versatz 0x00) ist die Bildnummer in der gm1 der Art — bei 1.014
  von 1.014 Baumeinträgen stimmt das Wort bei 0x00 mit ihr überein.
* Versatz 0x46 ist die **Art**, 0x44 die Gattung (2 = Baum, 4 = Kaktus).
* Kakteen gehören zu `tree_cactii` (gmId 200, 17 Bilder). Über alle 189 Karten:

| Art (0x46) | Bildnummern | Einträge mit Bild | ohne Bild |
|---|---|---|---|
| 16 | 10–17 | 15.491 | 2.274 |
| 17 | 1, 2, 3 | 9.959 | 1.486 |
| 18 | 4, 5, 6 | 24.876 | 4.578 |
| 19 | 7, 8, 9 | 17.577 | 1.831 |

Je Art kommt die höchste Bildnummer doppelt so oft vor wie die anderen — das
sieht nach Wachstumsstufen aus (ausgewachsen häufiger).

**10.169 Kaktus-Einträge (15 %) haben `picture = 0`** und werden von
`buildTileAtlas` übersprungen (`if (!tree || !tree.alive || !tree.picture)`).
Auf „A Friend Indeed" sind das 412 von 961 Gewächsfeldern; gemalt werden 549.

### 12c. Was belegt ist und was nicht

**Belegt:** An diesen Feldern malt das Spiel in seine eigene Kartenvorschau
Grün. Die Vorschaufarbe je Gruppe („A Friend Indeed", nur Felder mit eigenem
Vorschaupunkt):

| Gruppe | Felder | deutlich grün |
|---|---|---|
| Kaktus ohne Bildnummer | 198 | 100,0 % |
| Kaktus mit Bildnummer | 20 | 100,0 % |
| Baum | 260 | 100,0 % |
| Felsen | 149 | 4,0 % |
| leeres Feld | 39.373 | 4,1 % |

Am Bild gegengelesen: zwei markierte Kaktusfelder bei (75,249) und (78,253)
zeigen leeren Boden, ein markiertes Baumfeld bei (59,223) zeigt den Baum.

**Am 17.09.2026 im Spielcode aufgelöst** (war bis dahin offen): `picture = 0`
heißt „noch nicht gewürfelt". Siehe 12e.

### 12d. Wo die Prüfstücke liegen

Ablageordner der Sitzung: `dunkel.js` (Helligkeit je Bildnummer),
`baeume_felsen.js` (Organismen gegen treeSprites, mit Kontrollgruppe),
`kaktus_art.js` (Art → Bildnummer über alle Karten), `vorschau_probe.js`
(Vorschaufarbe je Gruppe), `quelle.js` (woher jede Kachel kommt).

### 12e. AUFGELÖST: Kakteen würfeln ihr Bild aus dem gemerkten Zufallswert

Im Ghidra-Projekt OpenSHC-ref steht die Antwort in vier winzigen Funktionen.
Die Struktur `Tree` (156 Byte) ist dort benannt — `animationFrameUnk` bei
0x00 (unser `picture`), `treeType` bei 0x46, `state` bei 0x44, **`rng1` bei
0x88**. Und:

| Funktion | Adresse | Rechnung | Bilder |
|---|---|---|---|
| `Map::Trees::UpdateTree16` | 0x004f28f0 | `(rng1 & 7) + 10` | 10–17 |
| `Map::Trees::UpdateTree17` | 0x004f2920 | `(rng1 & 3) + 1`, 4 → 3 | 1–3 |
| `Map::Trees::UpdateTree18` | 0x004f2970 | `(rng1 & 3) + 4`, 7 → 6 | 4–6 |
| `Map::Trees::UpdateTree19` | 0x004f29c0 | `(rng1 & 3) + 7`, 10 → 9 | 7–9 |

Das Bild steht also nicht in der Datei, sondern entsteht beim ersten Zug aus
dem gespeicherten Zufallswert. Die Deckelung erklärt auch die Häufigkeiten aus
12b: das höchste Bild einer Art kommt doppelt so oft heraus wie die anderen.

**Totschlagtest vor dem Einbau, über alle 189 Karten:** wo die Bildnummer
gespeichert IST, muss die Rechnung genau sie treffen — **67.903 von 67.903,
also 100,00 %**. Erst danach auf die 10.169 ohne Nummer angewandt.

Gebaut in `game-map.js` (`cactusPicture`, aufgerufen in `readTrees`), geprüft
in `tests/iso-view.test.js` („Kakteen holen ihr Bild aus dem Zufallswert" und
„jedes Gewächsfeld der Karte bekommt sein Bild"). Wirkung auf
„A Friend Indeed": 961 statt 549 gemalte Gewächse, also jedes Gewächsfeld der
Karte; der Vorrat bleibt gleich groß. Am Bild gegengelesen: auf (75,249) und
(78,253) steht jetzt ein Kaktus, vorher lag dort nur sein Schatten.

**Merksatz für andere Schichten:** eine fehlende Zahl in der Kartendatei muss
nicht fehlen — sie kann auch erst im Spiel entstehen. Wer sie überspringt,
verliert ein Sechstel der Landschaft, ohne dass ein Fehler auffällt.

### 12f. Wie man dieselbe Frage wieder stellt

Ghidra headless, ohne die Analyse anzufassen (`-readOnly -noanalysis`):

```
set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-21.0.12.8-hotspot
analyzeHeadless.bat C:\Users\danie\ghidra-projects OpenSHC-ref ^
  -process StrongholdCrusader.exe -readOnly -noanalysis ^
  -scriptPath C:\Users\danie\ghidra-scripts -postScript DekompGewaechs.java <adresse...>
```

`FindTree.java` sucht Funktionen nach Namensmuster, `GewaechsStruktur.java`
druckt die Strukturen samt Versätzen, `DekompGewaechs.java` dekompiliert
Adressen. Alle drei liegen in `C:\Users\danie\ghidra-scripts`.

---

## 13. Selfaware-AI Schritt 0: Tempo, Neustart und drei Fallen (30.09.2026)

*gemessen von SGM im laufenden Spiel über den Dateikanal. Config: Mod-KI-Team-Liga
2.0.2. Messweise: zweimal `{ "zeit": true }`, Ticks und Zeitstempel aus den
ZEIT-Logzeilen, Ticks je Sekunde = Tickdifferenz / Zeitdifferenz.*

| Aussage | Marke | Beleg |
|---|---|---|
| Tempo 40 ergibt 40,0 Ticks/s, Tempo 100 ergibt 99,9 Ticks/s | **gemessen** | je ein Fenster von 6,3 s; deckt sich mit „Ticks je Sekunde = Tempowert" aus Abschnitt 3 |
| Tempo 1000 ergibt 1009 bis 1201 Ticks/s, im Mittel rund 1100 (etwa 27-mal Echtzeit) | **gemessen** | vier Fenster zu 4,4 s in einem frischen Gefecht: 1182 / 1009 / 1033 / 1201 |
| Tempo 400 ergab einmal 490 Ticks/s — mehr als der eingestellte Wert | **gemessen, offen** | ein einziger Lauf; Ursache ungeklärt, nicht wiederholt |
| Oberhalb von Tempo 1000 ist nichts sauber gemessen | **offen** | der Lauf mit 3000 fiel ins Gefechtsende |
| `{ "gefecht": 2 }` ist eine **Kampagnen-Mission** („3. Trockenes Land", Roller / Konrad I. / Florentin II.), kein eigenes Spiel | **belegt** | von Daniel im Bild erkannt |
| Diese Mission läuft bis rund 24.000–25.000 Ticks, dann steht die Uhr — das Modul meldet trotzdem weiter „Gefecht laeuft" | **gemessen** | ZUSTAND-Zeilen über Minuten bei 24179 bzw. 25184 |
| Neustart ohne Spiel-Neustart: `{ "menue": 41 }`, dann `{ "gefecht": 2, "trotzdem": true }` — die Uhr sprang von 24179 auf 3470 | **gemessen** | ein Lauf |
| **Falle:** Das Modul überspringt jeden Befehl, dessen `id` es schon kennt („0 von 0 Befehlen ausgefuehrt, 1 schon erledigt"). IDs müssen über alle Läufe hinweg steigen, z. B. aus der Uhrzeit | **gemessen** | zwei Messläufe blieben wirkungslos, weil jedes Skript wieder bei derselben Nummer begann |
| **Falle:** Eine offene UCP3-GUI hat `villagestudio` erneut aus der `ucp-config.yml` geworfen (3 → 0 Treffer) | **gemessen** | `grep -c villagestudio` vor und nach dem Öffnen der GUI |
| Das Modul verlangt laut `definition.yml` nur `aivloader` und `files`; es lädt ohne `luajit`/`cffi` in der Ladeliste | **gemessen** | Logzeile „villagestudio aktiv" am 30.09. um 19:53 |
| `eigenesGefecht` setzt **immer** einen Menschen auf Platz 1 und daneben N KIs **desselben** Typs (`ki` = aiType+1; 1 = Rattenplatz, in diesem Mod Rotkäppchen) | **abgelesen** | `logik.lua`, Handler `eigenesGefecht` |
| Die Startpositionen verteilt `eigenesGefecht` **zufällig** (`playerPositionsArray` 0x01A275D0 auf 0xF6, dann „zufällig platzieren" je Platz) — feste Positionen oben/unten sind damit noch nicht möglich | **abgelesen** | derselbe Handler |
| Die Karte „Liga_Grumpy Neighbors" liegt als Datei in `ucp/plugins/Mod-KI-Team-Liga-2.0.2/resources/maps/`; der Kartenlader ist auf diesen Ordner eingestellt | **gemessen** | Dateisuche und `ucp-config.yml` |
| **Die UCP3-GUI schreibt die Config beim Spielstart aus der GUI** — Änderungszeit der `ucp-config.yml` 20:21:34 = Startzeit des Spiels, auf die Sekunde | **gemessen** | `LastWriteTime` der Config gegen `StartTime` des Spielprozesses |
| **Beim Schließen schreibt die GUI die Config nicht** — Prüfsumme vorher und nachher gleich (`58591298a2e027cc`) | **gemessen** | `Selfaware-AI/src/selfaware/tools/setup/gui.py schliessen`, 20:59 |
| Die GUI läuft auf derselben Rechtestufe wie die Claude-Sitzung (Pfad lesbar) und lässt sich freundlich schließen (`CloseMainWindow`) | **gemessen** | ein Lauf, Prozess nach < 15 s weg |
| Ein **aus der GUI gestartetes Spiel** hat unser Modul nicht (0 × `villagestudio` im Log) und läuft auf höherer Rechtestufe — von hier aus also **weder per Befehl noch von außen beendbar** | **gemessen** | Log ohne `villagestudio`; Programmpfad des Prozesses nicht lesbar |
| Die installierte `liga_ai.json` ist inhaltlich identisch mit SBAs Quelle (Commit 5e9a83f): 942 von 942 Werten gleich, nur die Schreibweise der Datei weicht ab. Das Startgold steht nicht darin, sondern in der Erweiterung `startResources` | **gemessen** | Vergleich aller Blattwerte beider Dateien |
| **Hohe Rechte gibt es hier ohne Klick:** Windows steht auf „Erhöhen ohne Nachfrage" (`ConsentPromptBehaviorAdmin = 0`), Daniels Konto ist Administrator. Ein Helfer mit `Start-Process -Verb RunAs` läuft still auf hoher Stufe (S-1-16-12288), ohne Dialog, fertig nach 0,3 s — und kann den Programmpfad des Spiels lesen, den eine normale Sitzung nicht lesen kann | **gemessen** | Probe-Skript, 21:04 |
| **Damit ist ein Spiel ohne unser Modul doch von hier beendbar:** der erhöhte Helfer bat das Fenster zu schließen (`CloseMainWindow`), das Spiel ging sauber zu — kein harter Abbruch nötig. Der Fehlerhub-Eintrag mp-18 („von keiner Sitzung zu beenden") ist damit überholt | **gemessen** | `Selfaware-AI/src/selfaware/tools/setup/spiel.py beenden`, 21:06; Gegenprobe `tasklist` |
| Die GUI setzt beim Spielstart auch `continueOutOfFocus` auf `pause` — im Hintergrund hält das Spiel dann an, und **kein einziger Befehl kommt an** (Log endete eine Sekunde nach dem Start) | **gemessen** | Lauf 1, 21:07; `ucp-config.yml` und Sicherung von 21:07 |
| **Erstes eigenes Spiel per Befehl** (Lauf 1, 21:10): `eigenesGefecht` mit `karte: "Liga_Grumpy Neighbors"`, `ki: 1`, `gegner: 2` → Kartenname im Speicher stimmt, KI-Liste `[0,0,1,1,0,…]`, `isSkirmishTrail` 0, Spielmodus 99, Ansicht 14 | **gemessen** | `peek` im pausierten Spiel |
| `{ "pause": true }` hält die Uhr an (Tick 4691 vor und nach dem Messen), `{ "pause": false }` setzt fort | **gemessen** | Lauf 1 |
| Nach dem Start eines eigenen Spiels steht das Tempo auf **3000**, ein Tempo-Befehl davor verpufft. Bei Tempo 3000 kamen nur rund 780 Ticks/s heraus | **gemessen** | Logzeile „TEMPO: 3000 -> 90"; Tickstände |
| `eigenesGefecht` setzt einen **echten Menschen** ein: Spieler 1 hatte Lord, 12 Einheiten, 4000 Gold und eine Burg. Über die Lobby ist der Mensch in der Team-Liga dagegen nur ein Geist (Daniel) | **gemessen** | Einheitenbericht, Warenfelder |
| Von zwei Rotkäppchen (Spieler 2 und 3) hatte **Spieler 2 keinen Lord**, 0 Gold, 0 Holz, 4 Einheiten; Startplatz-Liste `[246,0,246,2,1,246,246,246]` (246 = frei). Vermutet, ungeprüft: Spieler 2 landete auf Startplatz 4, den die Karte nicht hat | **gemessen, Ursache vermutet** | Einheitenbericht, `peek 0x01A275D0` |
| `peek` gibt negative Speicherwörter 16-stellig aus (LuaJIT `%08X` auf eine negative Zahl) — beim Auswerten auf 32 Bit kürzen | **gemessen** | Lauf 1 |
| **Tick-genaue Pause:** Ein Wächter in `everyTick()` (läuft jeden Tick) schreibt die Pause, sobald der Tickzähler das Ziel erreicht. Bei Tempo 100 und 1000 hält das Spiel **exakt** beim Ziel-Tick an (+0) — das Modul läuft also wirklich jeden Tick mit, auch wenn das Spiel 11 Ticks je Bild rechnet | **gemessen** | `{ "tickpause": { "bei": N, "alle": 100 } }`, je dreimal |
| Im Hauptmenü kommen **nur Startbefehle** durch (`menue`, `eigenesGefecht`); `tickpause` und `pause` werden dort stillschweigend verworfen | **gemessen** | Log ohne jede Antwort |
| Während des Gefechtsaufbaus liefert der Tickzähler kurz **Unsinn** (7.807.163), danach 0, 1, 2 … | **gemessen** | Wächter löste mit diesem Wert aus |
| Spielbeginn im Selbstspiel, tick-genau: Tick 1–25 nur 133 neutrale Einheiten; Tick 50 je Spieler 1 Einheit ohne Lord; **Tick 100 je ein Lord**; Tick 400 rund 20 Einheiten je Spieler | **gemessen** | Pausen bei 2/5/10/25/50/100/200/400 |
| Der Selbstspiel-Start nach Lobby-Rezept ist **wiederholbar**: drei Starts, Burgen jedes Mal bei (162,104) und (224,282), gleiche Einheitenzahlen | **gemessen** | `Selfaware-AI/src/selfaware/tools/experiments/selbstspiel.py 3` |
| Warum das Spiel überhaupt hoch läuft, ist **offen**: kein Kompatibilitäts-Häkchen „Als Administrator ausführen" (nur XP-SP3-Modus, 16-Bit-Farben, DPI), kein `requestedExecutionLevel` im Programm | **gemessen, Ursache offen** | Registry `AppCompatFlags\Layers` (HKCU/HKLM), Programmdatei durchsucht |

**Was daraus für die Lernschleife folgt:** Eine Spielinstanz schafft — gerechnet
aus rund 22 s Gefecht bei Tempo 1000 plus Neustart — grob 100 bis 120 Spiele pro
Stunde. Das ist **gerechnet, nicht gemessen**; gemessen wird es erst mit einem
vollständigen eigenen Spiel.

### 13b. Spielstand speichern ohne Klick (30.09.2026, 22:03)

Rezept als Werkzeug: `Selfaware-AI/src/selfaware/game/ucp/speichern.py "<Name>"`.

| Aussage | Marke | Beleg |
|---|---|---|
| `{ "optionen": 3 }` öffnet im laufenden Spiel den **Speichern-Dialog**; die Ansichtsnummer bleibt dabei 14 (ein Dialog legt sich nur darüber) | **gemessen** | Bild `{ "bild": "karte" }`; Daniel live gesehen 21:58 |
| `DAT_UserTextHandlerState` liegt bei **0x01652740**: +0x0 aktives Textfeld, Längen ab **0x016527D0** (int[16]), Cursor ab **0x01652810**, Texte ab **0x01652890** (16 × 250 Byte) | **gemessen** (aus `strukturen.txt` abgeleitet, dann bestätigt: aktives Feld = 2 bei offenem Dialog) | `peek 0x01652740` |
| Speichern ohne Klick: Name ins aktive Feld schreiben, Länge und Cursor auf die Namenslänge, dann `{ "laden": 3 }` (Knopf Speichern) → neue `.sav` in `Dokumente\Stronghold Crusader\Saves` | **gemessen** | Datei „M7-01 Speichertest Grumpy T1100.sav", 1.056.101 Byte |
| Gegenlauf: Name sichtbar im Feld, **Länge 0** → Knopf Speichern tut nichts, keine Datei. Die Länge ist die einzige Sperre des Knopfs | **gemessen** | 31 Dateien vorher und nachher |
| Gibt es den Namen schon, fragt das Spiel „Datei überschreiben?" — `{ "dialogJa": true }` beantwortet das, die Datei wird neu geschrieben | **gemessen** | Dateizeit 22:03 → 22:07 |
| Speichern klappt **in der Pause**: der Knopf reiht einen Spielbefehl (Speichern, mit Tick und Prüfsumme der Einheiten) ein, der sofort ausgeführt wird; der Tick bleibt stehen | **gemessen** (Befehlsart abgelesen im Dekompilat) | Tick 1100 vor und nach dem Speichern |
| **Widerlegt:** „Beim Öffnen leert das Spiel das Namensfeld." Nach einem Speichern steht der alte Name beim nächsten Öffnen noch drin | **gemessen** | Länge 31 nach erneutem Öffnen |
| Die Liste im Dialog zeigt **Weltzeit** (zwei Stunden hinter der Ortszeit im Sommer) | **gemessen** | Datei 22:08, Liste 20:08 |
| Derselbe pausierte Stand, dreimal gespeichert: 1.056.101 / 1.056.104 / 1.056.104 Byte — die Datei ist nicht immer gleich lang. Verlustfreiheit also im Speicher prüfen (Schnappschuss nach dem Laden), nicht an der Datei | **gemessen, Ursache offen** | Dateigrößen |

### 13c. Spielstand laden per Name, mit Lade-Pause (30.09.2026, 22:16)

Rezept als Werkzeug: `Selfaware-AI/src/selfaware/game/ucp/laden.py "<Name>"` (Grundlage: Menü-Handbuch, „Einen bestimmten Spielstand laden").

| Aussage | Marke | Beleg |
|---|---|---|
| `{ "optionen": 2 }` öffnet im laufenden Spiel den Lade-Dialog | **gemessen** | Liste danach lesbar |
| Die Liste im Speicher: Anzahl `0x0112661C`; Eintrag n (0 = oben) = Namensnummer k bei **`0x01126E28 + 4n`**; Name bei **`0x11BFCF8 + k × 0x3E9`** (`getLoadedMapNameForIndex` 0x0046C2E0). Die Strukturliste nennt `DAT_ArrayOfMapIndices` bei `0x01126E2C` — das Spiel liest aber Feld[n−1], die Liste beginnt also effektiv 4 Byte davor | **gemessen** (Funktion abgelesen) | 30 Namen gelesen, Reihenfolge = Liste im Dialog |
| Die Liste ist nach einem **eigenen Datum** sortiert, nicht nach der Dateizeit (Walltest 3: Datei 19:21, Liste 17:28 Weltzeit) — Zeilen also aus dem Speicher lesen, nicht aus dem Ordner ableiten | **gemessen** | Bild der Liste gegen `ls` |
| Der **Tickzähler** steht nach dem Laden auf der gespeicherten Spielzeit (M7-01 gespeichert bei 1100 → geladen bei 1100). **Die Welt aber nicht** — siehe 13d: Einheiten, Gebäude und Spieler sind einen Tick weiter | **gemessen** | Logzeile „LADEPAUSE: Spielzeit sprang um −17888 auf Tick 1100"; 13d |
| **Lade-Pause** `{ "ladepause": true }`: hält beim ersten Tick an, an dem die Spielzeit springt (beide Richtungen) **oder** die Pause aufgehoben ist (scharf gemacht im pausierten Spiel; Laden hebt die Pause auf). Das zweite Zeichen braucht es beim Wiederladen eines Stands mit gleicher Spielzeit. Die Tick-Pause „jetzt + 1" taugt nicht: sie greift nur, wenn der geladene Stand später liegt | **gemessen** | vier Ladevorgänge per Sprung; Wiederladen M7-01 über M7-01 per „Pause aufgehoben"; Gegenlauf 3 s ohne Laden löst nicht aus |
| Geladen: Walltest 4 → Tick 18.988; Waffengebäude_test → 24.604; Tiberias 4 LUL (ältester, 12.04.2020) → 83.339 — alle ohne Absturz | **gemessen** | Bilder `Tools/_archiv/2026-11-15/Tools_Selfaware-AI-alter-stand/daten/bilder/m7-02_*` (nicht im Repo) |
| Das Menü-Handbuch nennt für „Wallrest 4" 40.524 Ticks; der erste Tick nach dem Laden von Walltest 4 ist 18.988. Vermutlich wurde damals nach dem Weiterlaufen gemessen (die Pause kam zu spät) | **gemessen / Ursache vermutet** | `laden.py "Walltest 4"` |
| Nach dem Anhalten kommen noch drei Tick-Aufrufe mit **derselben** Spielzeit an. Erklärt (23:26:48): **der Taktgeber `processGameTick` läuft auch in der Pause**, nur die Spielzeit rückt nicht vor — eine Tick-Pause auf den aktuellen Tick löste im pausierten Spiel sofort aus | **gemessen** | dreimal „LADEPAUSE: nachgehalten bei Tick …" je Ladevorgang; Tick-Pause-Probe |
| Nach dem Laden von Tiberias stand das Tempo auf **20** — vermutlich bringt der Spielstand sein Tempo mit | **gemessen, Ursache vermutet** | `peek` GameCore+0xC8 |
| Im **Hauptmenü** reicht das Modul nur Listen (`{ "befehle": [...] }`) und wenige Einzelbefehle (`peek`, `poke`, `menue`, `bild` …) an die Logik durch; `optionen`, `laden`, `ladepause` einzeln kommen dort nie an, in einer Liste schon. Laden aus dem Hauptmenü: `hauptmenue: 8`, dann `optionen: 2` | **gemessen** (Filter abgelesen in `init.lua`) | Spielstart + Laden M7-01 = Tick 1100 in rund 20 s |

### 13d. Verliert Speichern und Laden etwas? (30.09.2026, 23:28)

Werkzeuge: `Selfaware-AI/src/selfaware/tools/experiments/verlusttest.py`, `verlust_eingrenzen.py`; Berichte `Selfaware-AI/data/research/verlusttest_232853.json`, `verlust_eingrenzen_233135.json`. Je Schnappschuss 11 Bereiche (3,6 MB). A = M7-01 geladen + genau 100 Ticks (Tick 1200), vor dem Speichern; B = derselbe Stand nach Speichern und Wiederladen.

| Aussage | Marke | Beleg |
|---|---|---|
| Speichern verändert den laufenden Stand nicht (A gegen A nach dem Speichern: 0 Abweichungen außer Rauschen) | **gemessen** | verlusttest |
| Zweimal dieselbe Datei laden ergibt denselben Stand (1 Abweichung: Kern +0xB0, ein Zähler) — **Laden ist wiederholbar** | **gemessen** | B gegen B2 |
| Zweimal „M7-01 laden + 100 Ticks" ergibt denselben Stand (2 Abweichungen im Kern) | **gemessen**, nur dieses Fenster | A gegen A' |
| **Der geladene Stand ist die Welt einen Tick weiter**, der Tickzähler zeigt aber den gespeicherten Wert: A gegen B 1.655 Abweichungen, B gegen „A plus ein Tick" nur 60; einen Tick später bleibt der Versatz (76) | **gemessen**; ob Speichern oder Laden den Tick dazugibt: **offen** | verlust_eingrenzen |
| Die 60 Reststellen: Kopf der Gebäudeliste (+0x8 nach jedem Laden 2000, im Lauf 69; +0x10), Zähler an vier Gebäuden, +0x2AE4 bei allen Spielern (2 statt 1), Spieler 2/3 +0x6C/+0x2AEC/+0x2B08, ein Einheitenfeld, Kern +0x98/+0xA0/+0xB8, 23 Stellen Grafikschicht. **Gold, Vorräte und die übrigen Einheitendaten gleich** | **gemessen** | verlust_eingrenzen_233135.json |
| Kern +0xA0 = Tick des letzten Ladens + 1 (Lade-Merker, kein Spielzustand) | **gemessen** (zwei Fälle: 1101, 1201) | A und B |

### 13e. Navigation auf der Karte per Befehl (30.09.2026, 23:47)

Werkzeug `Selfaware-AI/src/selfaware/tools/experiments/navigation.py`; Dekompilate `Selfaware-AI/research/native/dekomp_navigation*.c`. Tasten: `WindowMsgProcessingFunc` 0x004B2AE0; Rechtsklick-Menü: `MenuItemActionHandler_InGameMenu_PeasantBuildAndRightClickMenuSelection` 0x00434350.

| Aussage | Marke | Beleg |
|---|---|---|
| **Tab** ruft `hideOrUnhideUI` (0x00471AA0, ECX = GameCore); `{ "leiste": true }` schaltet um: Menüreiter (GameCore+0x10) 48 ↔ 60, sichtbare Breite (ViewportState+0x8C) 246 ↔ 278 Felder | **gemessen** | Kartenbild nach Kamera-Anstoß: Beraterkapuze unten weg und wieder da (gleicher Ausschnitt oben 0,0 %, unten 1,7 % anders) |
| **Drehen:** `setMapRotation` (0x004F70E0) setzt nur den Auftrag (TileMapState+0x5548A0); Ausrichtung steht bei 0x01FE7AA4. Strg+Links = +2, Strg+Rechts = +6 (mod 8), Rechtsklick oben = +6. `{ "drehen": "links" \| "rechts" }` | **gemessen** (0 → 6 → 0, Bild > 60 % anders) | navigation_234749.json |
| **Abflachen** (Leertaste, Rechtsklick links): `toggleFlatView` (0x004F70B0) mit Wert 0/1, Stand bei 0x01FE7AD4. Das Spiel stellt dabei die Absenk-Stufe selbst auf 2 bzw. zurück auf 4 | **gemessen** | Bild 14 % anders |
| **Zoom** (Strg+Hoch, Rechtsklick rechts): `resetupViewport` (0x004E7770, ECX = 0x021AEBD8) mit 1 = raus, 0 = rein, danach WindowAndDirectDraw+0xC0 (0x00F983F8) = 2 und MenuView_TriggerInitial (0x00B48EE4) = 1. Raus = 246 × 130 Felder sichtbar, rein = 123 × 65; Stand bei 0x021AEC68 | **gemessen** | Bild 70 % anders |
| **Abgesenkte Ansicht** (Rechtsklick unten, Strg+Runter): `triggerLoweredView` (0x004F6FD0) mit 3; normal = 4. Der Auftrag bei 0x01FE7AC0 wird sofort verbraucht, der Stand steht bei 0x01FE7AC4. Das Rechtsklick-Menü setzt in jedem Bild auf 4 zurück, solange nichts gehalten wird → per Befehl bisher nur einen Augenblick | **abgelesen / gemessen** (Modul las 3, danach 4) | navigation_234749.json |
| Die Kamerafelder ViewportState+0x9C/+0xA0 (0x021AEC74/78) sind nicht dieselben Koordinaten wie `kamera [x, y]` (Befehl (162,104) → Felder (138,133)) | **gemessen** | ein Fall |
| `{ "bild": "menue" }` zeigt im Spiel nur die zuletzt gezeichnete Leiste — als Beleg für „Leiste weg" untauglich | **gemessen** | Vorher-/Nachher-Bild gleich |

### 13f. Lord-Duell: befehligen, festhalten, Treffer, Tod, Endbildschirm (01.10.2026, 00:00–00:14)

Werkzeug `Selfaware-AI/src/selfaware/tools/experiments/lordduell.py`; Modulbefehle `lords`, `lordwacht` (Ziel festhalten, Treffen, erster Treffer, Tod, Halt), `zielsuche`. Karte Liga_Grumpy Neighbors, Start `M7-01 Speichertest Grumpy T1100`.

| Aussage | Marke | Beleg |
|---|---|---|
| **Ort einer Einheit = Mikro-Position / 8** (+0xB6/+0xB8, short) — dasselbe System wie `einheit_ziel` und das Einheitenziel (+0xC8/+0xCA). Das Feld +0xD4 („Kachel") ist **nicht** y × 400 + x; so gelesen „sprang" ein Lord in 50 Ticks um 270 Felder | **gemessen** | Lords stehen bei (172,113) und (227,284) = ihr KI-Ziel; laufen dann Feld für Feld zum befohlenen Ziel |
| **Widerlegt/zu prüfen:** `woSind` und `dichteste` im Modul rechnen mit +0xD4 als y × 400 + x — deren Ortsangaben sind auf dieser Karte vermutlich falsch | **abgeleitet** | gleiche Umrechnung wie oben |
| Die **KI holt ihre Lords zurück**: ein einmaliges `einheit_ziel` hält nur kurz, danach steht wieder die Burg als Ziel | **gemessen** | Ziel nach dem Lauf (172,113) bzw. (230,287) statt (170,100) |
| `setDestinationForUnit` trägt das Ziel in der **Pause** nicht in +0xC8 ein (erst mit dem nächsten Tick) — wer in der Pause „bis es stimmt" nachsetzt, ruft es tausendfach | **gemessen** | über 21.000 Aufrufe bei Tick 1106 |
| Platz 0 der Einheitenliste kann eine Lord-Kopie (Typ 55) halten — kein echter Lord | **gemessen** | `lords` fand drei, darunter Platz 0 |
| Die Kartenmitte von Grumpy (200,199) ist kein gültiges Ziel (Oase); das nächste gültige Feld ist (194,193) | **gemessen** | `zielsuche`, Rückgabe 0 bzw. 1 |
| Weg zur Mitte: Lord 137 (Spieler 3) 1.917 Ticks, Lord 3 (Spieler 2) 2.277 Ticks (Umweg). Mit 360 Ticks Versatz treffen sie sich bei Tick 3329 nahezu gleichzeitig | **gemessen** | lordduell_probe*.txt, lordduell_duell.txt |
| Zwei gleiche Lords (Rotkäppchen, 150.000 Leben): **beide treffen im selben Tick**, 150 Leben je Tick, im Gleichschritt; Lord 137 stirbt bei Tick 4353, Lord 3 überlebt mit **150** — Sieg um einen Schlag | **gemessen** (Grund der Reihenfolge vermutet: kleinere Einheitennummer zuerst) | Lord-Wacht |
| Aus dem Spielstand beim ersten Treffer (`M4-04 Lordduell Treffer T3354`) wiederholt sich der Kampf **exakt** (Tod wieder bei Tick 4353) | **gemessen** | zweiter Lauf |
| Endbildschirm **„Mächtigster Fürst"** (Ansicht 30) kam erst **6.906 Ticks nach dem Lord-Tod** (Tick 11.259); Ursache offen | **gemessen** | Ansicht 14 → 30; Bild `m4-04_BEWEIS_endbildschirm_maechtigster_fuerst.png` |
| Nach dem Tod wird der Platz des Lords neu vergeben (später Typ 44, 2.500 Leben) | **gemessen** | Platz 137 |

### 13g. Was nach dem Lord-Tod passiert (01.10.2026, 00:18)

| Aussage | Marke | Beleg |
|---|---|---|
| `checkSkirmishGameDefeat` (0x00486600, aus `processGameTick`) zählt je Team die toten Lords; lebt höchstens noch ein Team, setzt es sofort `MapAndTime.gameOver` (**0x0117D500**) = 1, `gameOverTime` (**0x0117C888**) = `timeGetTime()` (Rechneruhr, ms) und `playerIsAlive[9]` (short, ab **0x0117EF40**); das Sieg/Niederlage-Fenster erscheint | **abgelesen** | `Selfaware-AI/research/native/dekomp_spielende.c` |
| Der Endbildschirm (Ansicht 30, „Mächtigster Fürst") folgt **rund 9–10 s Rechnerzeit** nach „Spiel vorbei", unabhängig vom Tempo: Tempo 1000 → 4.844 Ticks / 9.245 ms, Tempo 300 → 1.799 Ticks / 9.698 ms | **gemessen** (Ticks grob, Abfrage etwa sekündlich) | `Selfaware-AI/src/selfaware/tools/experiments/spielende.py` |
| Sieger aus dem Speicher: `playerIsAlive` = [0, 0, 1, 0 …] → Spieler 2; das Fenster im Spiel nennt denselben („Niederlage – Rotkäppchen, & die Großmutter gewinnt", aus Sicht des Geist-Menschen) | **gemessen** | Bild `m4-04_BEWEIS_sieg_fenster_im_spiel.png` |

### 13h. Einheiten steuern: wer gehorcht, was haelt, wie schnell (04.10.2026)

Werkzeuge in `Selfaware-AI/src/selfaware/` (`einheiten_steuern.py`, `gruppe_halten.py`, `arbeit_pruefen.py`, `aufloesen_ersetzen.py`, `zickzack.py`), Ergebnisse in `Selfaware-AI/data/research/`, Tabelle in `Selfaware-AI/docs/research/Meilensteine.md` (M10).

| Aussage | Marke | Beleg |
|---|---|---|
| `setDestinationForUnit` wird von **allen 32 Einheitentypen** in Walltest 4 angenommen (erstes Ziel danach = befohlenes) | **gemessen** | Einheiten-Wacht je Tick |
| `setDestinationForUnit` schreibt das Ziel (+0xC8/+0xCA) **sofort** - wer das alte Ziel braucht, muss es VORHER lesen | **gemessen** | gemerktes "altes Ziel" war sonst schon das neue |
| Lords laufen nach ~65-135 Ticks von selbst zur Burg zurück - **auch der Lord des Menschen** (kein KI-Spieler) | **gemessen** | M10.01/M10.02 |
| Einheiten des Menschen (Bauer, Bogenschütze, Speerträger, Narr) bleiben am befohlenen Ort; KI-Soldaten werden zurückgeschickt, KI-Arbeiter bekommen neue Arbeitswege | **gemessen** | M10.01/M10.02 |
| Einheit +0x338 = **Arbeitsgebäude** (Gebäudenummer); +0x2C0 Zustand; +0x388 getragene Ware (>0 = trägt); +0x98 Kennnummer (wechselt bei Neubelegung des Platzes) | **gemessen** (+0x338: 24 Apfelbauern → Apfelplantagen, Milchbauern → Milchhöfe, Holzfäller → Hütten) | `arbeitsplatz` |
| Gebäudeeintrag (Basis 0xF98520 + i·0x32C, Referenz-Offsets + 0x14): Ort x/y +0x102/+0x104, **Eingang +0x112/+0x114**; Typen: Kornspeicher 19, Lager 10, Apfelplantage 32, Milchhof 33 | **gemessen/abgelesen** | `gebaeude` |
| Warenvorrat je Spieler: PlayerData + 0x4D0 + Ware·4, Ware = `ResourceType` (Apfel 13, Gold 15) | **abgelesen + Gegenprobe Gold** | Enum aus der Referenz |
| Nach Zurückrufen + Loslassen nimmt die KI ihre Arbeiter **nicht** neu in Dienst; zum eigenen Arbeitsgebäude (+0x338) geschickt arbeiten alle wieder, Lieferungen nach ~1200 Ticks wieder im Takt | **gemessen** | M10.03 |
| `disbandUnit` (0x0052EDC0, thiscall UnitsState, 1 Argument): mit Lagerfeuer → Bauer, sonst verschwindet die Einheit. Die KI wirbt Verluste in ~100 Ticks je Einheit nach | **abgelesen + gemessen** | `aufloesen`, M10.04 |
| **Eine laufende Einheit liest ihr Ziel nur an Feldgrenzen** (Bogenschütze: 16 Ticks je Feld). Zielwechsel schneller als ein Feld verpuffen; Reaktionszeit 0-16 Ticks | **gemessen, Totschlagtest bestanden** (Wechsel alle 8 Ticks: 0 Umkehrungen; alle 16: Umkehr an jeder Grenze; alle 3: unregelmäßig) | `zickzack` |
| Nach dem Laden von `M7-04 Mensch Grumpy T600` bewegte sich der Bogenschütze erst ab Tick 50 | **gemessen, Ursache offen** | alle Zickzack-Läufe |

### 13i. Bauen und Anwerben per Befehl - wie ein Klick des Menschen (04.10.2026, 19:55)

Werkzeug `Selfaware-AI/src/selfaware/game/ucp/bauen.py`; Modulbefehle `baue`, `werbe`, `vorrat`, `eigenerPlatz`.

| Aussage | Marke | Beleg |
|---|---|---|
| Spielbefehle absetzen: Werte nach `GameCommandParam0..5` (**0x01997FB8 … 0x01997FCC**, je 4 Byte), dann `queueCommand(0x0191D768, Nr)` (0x00489100, thiscall, 1 Argument). Der Befehl kommt mit Zeit „jetzt + commandDelay" (hier 0 → nächster Tick) in die Liste `GameCommandArray` (+0x3C67C, 200 × 0x4F8) | **abgelesen + gemessen** (Eintrag gelesen: Typ 28, x 178, y 112, Bau-Nummer 51, Größe 3, Zeit 661) | `daten/dekomp_queuecommand.c` |
| **Bauen** = Befehl 28 `ClickPlaceBuilding`: P0 x, P1 y, P2 Bau-Nummer (Mapper), P3 Größe, P4 Drehung, P5 Trupp → `placeBuilding`; im Gefecht vorher Kostenprüfung | **gemessen** | 5 Holzfällerhütten, Holz −5 je Hütte = Kostentabelle |
| **Anwerben** = Befehl 31 `ClickRecruitUnit`: P0 Einheitentyp, P1 Gebäudenummer → `ProcessRecruitUnit(Spieler, Typ, Gebäude)` | **gemessen** | 1 arabischer Bogenschütze im Söldnerposten |
| **Falle:** Nach unserem `eigenesGefecht` steht `currentPlayerSlotID` (0x01A275DC) auf **0**; Befehle laufen dann still für Spieler 0. Auf 1 setzen | **gemessen** | ohne: nichts gebaut; mit: gebaut |
| Kosten im Spiel: Holzfällerhütte 5 Holz, Söldnerposten 120 Gold, Kaserne 12 Stein (Tabelle 0x01124CF4) | **gemessen** (Abzug stimmte) | `bauen.py` |
| Belegter Platz → kein Gebäude, kein Abzug | **gemessen** | Gegenlauf auf dem Lager |
| Eine neue Holzfällerhütte wird sofort besetzt (Bauer → Holzfäller) | **gemessen** | Typen-Zählung |

### 13i-2. Fuer WEN ein Spielbefehl gilt (19.10.2026, Selfaware-AI B-114)

| Aussage | Marke | Beleg |
|---|---|---|
| Jeder eingereihte Befehl traegt seinen Absender (`playerUnk`); `queueCommand` traegt die eigene Netzkennung `DPLAYX_PlayerHandle` ein, `scheduleReceivedCommand` (`0x00480210`) eine mitgegebene | **abgelesen** | `Selfaware-AI/research/native/dekomp_queuecommand.c`, `dekomp_befehl_ausfuehren.c` |
| `processWaitingCommands` (`0x004892F0`) setzt vor jedem Ausfuehren `protocolInvokerPlayerID` (`0x01A275D8`) = `translateMultiplayerIDsIntoPlayerIDs(playerUnk)`; die Ausfuehrer lesen diesen Ausloeser (z. B. `ProcessRecruitUnit(protocolInvokerPlayerID, Typ, Gebaeude)`), 43 Funktionen unter `Commands::` | **abgelesen** | `dekomp_befehl_ausfuehren.c`, `dekomp_absender.c` |
| `translateMultiplayerIDsIntoPlayerIDs` (`0x0047EAF0`): im Mehrspieler Absender -> Platz ueber `currentPlayerFullIDArray[1..8]` (`0x0191DE10`); im Einzelspieler/Gefecht gegen Computer IMMER `currentPlayerSlotID` (`0x01A275DC`) - der Absender wird nicht beachtet. Darum gilt jeder Befehl fuer den, der bei der Ausfuehrung "ich" ist (passt zur Messung 18.10., logik.lua `alsSpieler`) | **abgelesen + passt zur Messung** | `dekomp_absender.c`; Spielkarte: `Selfaware-AI/docs/research/Spielkarte.md` Abschnitt 1 |
| **Folge fuer Mensch + KI-Lenker:** Haelt das Modul "ich" einen Takt lang auf dem Platz des Lenkers, gehen Klicks des Menschen in diesem Takt an den Lenker. Weg ohne Umschalten: Absender je Befehl (Kennung 0x53414D00+Platz, eigener Code an 0x00489387) - **GEBAUT 19.10.2026**, siehe Betriebsregeln "HINWEIS AN DIE LUA-SITZUNG" | **gemessen** (im Spiel 8/8 + Gegenprobe) | Selfaware-AI B-94, `werkzeug/absender_live_pruefen.py` |

### 13j. Bauplatz pruefen ohne zu bauen (04.10.2026, 20:04)

| Aussage | Marke | Beleg |
|---|---|---|
| `checkBuildingCanBePlacedHere` (0x005037B0, thiscall TileMapState 0x01A93208; Spieler, x, y, Bau-Nummer, Groesse) setzt `buildingPlacementFail` (0x01FE7B3C; 0 = geht). **Vorher die Bau-Drehung (0x01FE7BBC) setzen** wie `placeBuilding` - sonst prueft es einen anderen Grundriss | **gemessen**: 12 von 12 Stellen stimmen mit echtem Bauen ueberein | `Selfaware-AI/data/research/platzpruefung_gegenprobe.txt`; Modulbefehle `platz`, `platzsuche` |
| Beliebtheit = PlayerData + 0x60 in Hundertsteln | **abgelesen, plausibel** (93,25 / 98,25), gegen die Anzeige noch nicht verglichen | M13 |
| Gebaeude lassen sich nicht drehen; Ein-/Ausgang nur ueber Blockieren des ueblichen Platzes lenkbar | **Daniel** (Spielkenntnis) | Spielwissen.md |

### 13k. Steuern, Rationen, Handel per Spielbefehl; Beliebtheit (04.10.2026, 20:10)

| Aussage | Marke | Beleg |
|---|---|---|
| Befehlsnummern = Lage in der Handler-Tabelle 0x00B38E10 + 4·Nr: 28 Bauen, 31 Anwerben, **34 Steuern** (`ChangeTaxes(Spieler, Stufe)`), **35 Rationen** (`ChangeRations`), **38 Kaufen/Verkaufen** (`ProcessBuyOrSell(Spieler, 0 kaufen / 1 verkaufen, Ware)`) | **abgelesen**; 38 **gemessen** | `Selfaware-AI/research/native/dekomp_handel_steuer.c`, `dekomp_kaufen.c` |
| Ein Kauf bringt 5 Stück, nur mit genug Gold **und** freiem Lager (Essen → Kornspeicher) | **gemessen** | ohne Kornspeicher keine Wirkung |
| Beliebtheits-Teilwerte (PlayerData +): Bier 0x2110, Religion 0x2114, Angst 0x2118, Steuer 0x215C, Essen 0x2160, Enge 0x2164, Jahrmarkt 0x222C; Steuerstufe 0x2188, Rationen 0x218C | **abgelesen + gemessen** (Essen −250 → +125 nach Apfelkauf) | M13a |
| Kornspeicher + 50 Äpfel: Beliebtheit 93,25 → 95,25 nach 600 Ticks → 100 nach 1500 Ticks | **gemessen** | `Selfaware-AI/data/research/beliebtheit_95.txt` |

### 13l. Farmland, Platzkarte, Hoechstzahl Farmen; Spielende nach dem Laden (04.10.2026, 20:15–21:22)

| Aussage | Marke | Beleg |
|---|---|---|
| Farmen (Weizen, Hopfen, Apfel, Kuehe): jedes Feld fruchtbar (Logic2Layer 0x10 Gras, 0x80 dichtes, 0x01 duennes Gestruepp; nicht bei LogicLayer 0x100000) und >= 50 Felder Gras/dichtes Gestruepp | **abgelesen** + **gemessen** (Modell deckt alle 658 Spiel-Stellen) | `Selfaware-AI/research/native/dekomp_platzpruefung.c` |
| Bau-Stelle = obere linke Ecke des Grundrisses (Apfel 10x10: x..x+9, y..y+9) | **gemessen** (einziger Versatz ohne Abweichung) | `Selfaware-AI/data/research/platzkarte_apfel_M7-04_basis.txt` |
| Je Feld sperren ausserdem (isBuildingPlacementAllowedAtTile 0x004F9A60): Hoehe/Hang, Gebaeude, Wasser, Fluss, Baeume (LogicLayer 0x3000 + Baum), **jede Einheit ausser Huehnern** (bei Menschen; bei KI nur Lords und fremde Einheiten) | **abgelesen**; Einheit **gemessen** + Daniel bestaetigt | `Selfaware-AI/research/native/dekomp_feld_bauerlaubnis.c`, `farm_ueber_einheit.txt` |
| Der Grund-Speicher 0x01FE7B40 wird bei diesen Feld-Sperren nicht neu gesetzt - er zeigt dann einen alten Wert | **abgelesen** | dieselbe Datei, Zeilen 356-360 |
| Modulbefehl `platzkarte`: Spielpruefung fuer jede Stelle eines Rechtecks; ganze Karte (160.000 Stellen) unter 1 s; Wiederholung deckungsgleich | **gemessen** | Selfaware-AI M13b |
| Farmen duerfen sich lueckenlos beruehren | **gemessen** (9 von 9 gebaut, 5 Paare beruehren sich) | Selfaware-AI M13b, 21:20 |
| 9 Apfelplantagen: erste Aepfel gut 2.000 Ticks nach dem Bau, Kornspeicher 14 -> 93 in 4.000 Ticks, Beliebtheit 100 | **gemessen** | `Selfaware-AI/data/research/apfel_lauf_9_gepackt.txt` |
| **Geladener Spielstand: Mensch fehlt in currentPlayerFullIDArray (0x0191DE10, alles -1)** -> Platz zaehlt nicht als Teilnehmer -> checkSkirmishGameDefeat sieht nur eine Mannschaft -> gameOver im ersten Takt. Abhilfe: fullID[Platz] = 1 (wie `eigenesGefecht`), jetzt im Modulbefehl `eigenerPlatz` | **gemessen** (3 von 3 nachgestellt; mit Abhilfe 2.020 Ticks ohne Ende) | Selfaware-AI M13b „FEHLER GEFUNDEN“ |
| Mannschaften der Spieler: int[9] bei 0x0117D548 (Grumpy-Stand: Spieler 1 -> 2, Spieler 2 -> 1) | **abgelesen** (aus checkSkirmishGameDefeat errechnet) + gelesen | `Selfaware-AI/research/native/dekomp_spielende.c` |
| 9x9-Farmen (Weizen, Hopfen): Bau-Stelle oben links, dieselbe 50-Gras-Regel; 9er und 10er Farmen duerfen sich beruehren | **gemessen** (Modellvergleich; 13 von 13 gemischt gebaut) | Selfaware-AI M13c |
| Beste Farm-Mischung je Karte: OR-Tools CP-SAT ueber die Platzkarten, ganze Karte (12.744 Stellen) OPTIMAL in 2,7 s; Gegenprobe mit eigener Suche 5 von 5 gleich | **gemessen** | `Selfaware-AI/src/selfaware/macro/farmen_mischen.py` |
| Hopfen: erster Ertrag gut 7.000 Ticks nach dem Bau (Aepfel gut 2.000) | **gemessen** (3 Farmen, 1 Lauf) | `Selfaware-AI/data/research/mischung_apfel_hopfen_lauf.txt` |

### 13m. Truppen wie der Mensch befehligen, Lagebild, Lenker-Takt (04.10.2026, 22:40-23:03)

| Aussage | Marke | Beleg |
|---|---|---|
| Befehlstabelle 0x00B38E10: 16 Auswahl, 17 Bewegen (Gruppe), 29 Gebaeude abreissen (Nr, Rueckgabe-%, uid; Besitzer wird NICHT geprueft), 31 Anwerben, 36 Einheiten-Befehl (Gruppe, Art 4 Einheit / 9 Gebaeude / 31 Halt, Ziel-Nr, Ziel-uid) | **abgelesen** | `Selfaware-AI/data/research/befehlstabelle.txt`, `dekomp_befehl_16/36.c`, `dekomp_abreissen.c` |
| Auswahl: Bits bei UnitsState 0x01387F38 +116 (Bit je Einheitennummer); Befehl 16 legt die Gruppe unter der mitgegebenen Nummer an (createPlayerTribe); freie Gruppe = tribeState (+24) 0, Gruppen ab 0x01667F78 + 40, je 0x334 Byte | **abgelesen + gemessen** (8 Speertraeger toeten 2 Angreifer ohne Verlust) | `Selfaware-AI/data/research/angriff_probe.txt` |
| KI-Angriffe stehen nicht in den Befehlsfeldern der Einheit (+924/+926/+928 = 0), sondern im Laufziel (+0xC8/+0xCA) - so erkennt man frueh, welches Gebaeude angegriffen wird | **gemessen** | `Selfaware-AI/data/research/lagebild_T14719.txt` |
| Holzfaeller nimmt nur Baeume mit Zustand 2, Stufe < 4, Holz (+120) > 0 (findTree 0x004F3B90) | **abgelesen** + Beobachtung Daniel | `Selfaware-AI/research/native/dekomp_baum_004f3b90.c` |
| Modulbefehle `status` (alles in einer Zeile) + `lagebild` (Einheiten + Gebaeude als Dateien) in EINER Liste und Warten bis zur Antwortzeile: eine Lenker-Runde 0,04 s (vorher 1,1 s mit fester Wartezeit) | **gemessen** | Selfaware-AI M15 |
| Ein geladener Spielstand traegt den Menschen nicht ein -> gameOver im ersten Takt; Abhilfe `eigenerPlatz` (siehe 13l, Betriebsregel) | **gemessen** | Selfaware-AI M13b |

### 13n. Auswahl bleibt haengen; Angriffe nacheinander (05.10.2026, 00:00-00:10)
- **gemessen:** `playerMakeUnitSelection` (0x00535BC0) setzt bei jeder ausgewaehlten Einheit `ifSelectedThenPlayerID` (+178) und `selectionRelatedFlag` (+180). Nichts im Spiel loescht diese Marken, wenn das Modul die Auswahl-Bits (UnitsState +116) selbst setzt. Folge in Partie 9c: 78 Assassinen, 6 Bogenschuetzen, 5 Speertraeger und der Lord standen in **einer** Gruppe (1249) und folgten einem Befehl, der nur einem Assassinen galt. **Abhilfe (belegt):** vor jeder Auswahl die Marken aller eigenen Einheiten auf 0 setzen.
- **gemessen:** Mehrere Befehle 16+36 im selben Takt landen alle in der zuletzt angelegten Gruppe und laufen zum letzten Ziel (Test `Selfaware-AI/src/selfaware/tools/experiments/pruefe_einzelbefehl.py`, rot). **Abhilfe (belegt, gruen):** Modul-Warteschlange `angriffSchlangeTick` - der naechste Angriff erst, wenn die Einheiten des vorigen in ihrer Gruppe stehen (Einheit +728 `tribeID`), hoechstens 20 Ticks. Ergebnis: je Takt ein Angriff, jede Einheit in eigener Gruppe, keine andere mitgerissen.
- **abgelesen:** Gruppen werden frei (`tribeState` +24 = 0), sobald keine Einheit mehr darin ist - deshalb nahm das Modul in Partie 9c immer wieder 1249/1247: jeder Befehl riss alle Einheiten in die neue Gruppe und leerte die alte.
- **gemessen:** Bei einem Gebaeudeangriff (Art 9) steht das Laufziel (+0xC8/+0xCA) 1-2 Felder neben dem Gebaeude; `targetingType` (+924) bleibt dabei 0. Fuer die Kontrolle "laeuft er wirklich hin" taugt das Laufziel, die Zielart nicht.
- Lagebild hat vier neue Spalten: `auswahlvon auswahlmarke gruppe gruppenuid`.

### 13o. Apfelbaeume, Lieferwunsch, Wegnetz-Pruefung (05.10.2026, 00:10-00:40)
- **abgelesen + gemessen:** Apfelbaum-Stufen 0-5 im Kreis, Dauer 500/300/200/1000/40/40 Ticks (Tabelle 0x00B484C0 je Stufe; UpdateAppleTree 0x004F26C0; ein Schritt je Spieltick gemessen). Geerntet wird nur in Stufe 3 (UpdateAppleFarmer 0x00553AE0). Stufe am Baum: LandscapeState-Baum (0x00F2CC54 + Nr*156) +0x80, Zaehler +0x84.
- **gemessen:** Die Baeume einer Apfelplantage entstehen beim Bau (placeAppleTree 0x004F3560), Stufe 0, Zaehler 0-31 zufaellig.
- **abgelesen:** selectClosestTree (0x004F3610) nimmt jeden Apfelbaum in Zustand 2 und Stufe 3 naeher als 30 Felder - ohne Pruefung von Plantage oder Besitzer. Ohne reifen Baum wird der Bauer untaetig (Zustand 1). Gemessen: untaetig 40 % ohne Seasoning, 11-17 % mit zwei versetzten Gruppen.
- **abgelesen:** UpdateWoodcutter (0x0054C710): mit fertigem Holz Zustand 7, alle 21 Ticks Lagersuche; ohne Lager bleibt er in Zustand 7. Kommt er an und das Lager fasst nichts mehr, wird seine Ladung (+904) auf 0 gesetzt. Gemessen: 18 Holz je Gang.
- **BERICHTIGT 21.10.2026 (13w): die Adresse war falsch, die Ebene liegt bei 0x01DF70D8.** **gemessen (Gegenprobe rot):** PathConnectionLayer 0x01DF6FD8 + calculateCanPlayerUnitsNavigateToAreaFromArea 0x004A5320 melden Wasser, Kartenrand und Gebaeudefelder als erreichbar - als Begehbarkeits-/Erreichbarkeitspruefung UNBRAUCHBAR (Spalte `erreichbar` in gebaeude.txt/lagebild.txt damit nicht belegt). Begehbarkeit ersatzweise aus der Rohstoffkarte (G/s/. samt Nachbarn).
- Lagebild-Spalten neu: `ladung arbeitsplatz erreichbar`.

### 13p. Wegtest ueber den Wegfinder des Spiels (05.10.2026, 18:33)
- **gemessen (Gegenprobe gruen):** setDestinationForUnit (0x0053D3D0, thiscall UnitsState 0x01387F38, Einheit, x, y, 0) gibt FALSE, wenn es fuer diese Einheit keinen Weg gibt: Wasser 2/2 und Gebaeudefelder 2/2 -> FALSE, freies Feld -> TRUE. Modulbefehl `wegtest` {nr, punkte} setzt danach das alte Laufziel zurueck. Das ist die brauchbare Erreichbarkeitspruefung (die Wegnetz-Pruefung aus 13o ist es nicht).

### 13q. Zweite Spielinstanz gleichzeitig (05.10.2026, 19:30-19:44)
- **abgelesen:** Das Spiel prueft beim Start eine systemweite Sperrmarke (benannter Mutex, Import `CreateMutexA`) mit festem Namen `Global\FireflyStrongholdCrusadersExtreme` (Text in .rdata bei 0x5ABF6C, Dateiversatz 0x1ABF6C), dahinter der Text "Stronghold Crusader is already running.". Der Name haengt nicht am Ordner. Kein `steam_api` im Programm - Steam selbst verhindert nichts.
- **gemessen:** Kopie `...\Stronghold Crusader Extreme Instanz2` mit EINEM geaenderten Byte (Dateiversatz 0x1ABF93, `e` -> `2`, Marke `...Extrem2`) laeuft neben Instanz 1: zwei Prozesse, beide Fenstertitel `Crusader`, beide ucp3.log mit `villagestudio aktiv`; Instanz 2 zaehlt Bilder im Menue und antwortet ueber ihren eigenen Befehlskanal (peek Ansicht = 41), die Befehlsnummer erscheint nicht im Log von Instanz 1. Instanz 1 spielte waehrenddessen weiter (Gefecht, Tick 28.731).
- **abgelesen + gemessen:** UCP3 nimmt die geaenderte Spieldatei an - es erkennt die Version am Text `V1.%d` (code.zip `data/version.lua`), nicht an einer Pruefsumme.
- **gemessen (Gegenprobe):** Dieselbe Kopie ein zweites Mal gestartet -> Fenster `Stronghold Crusader Error` (Dialog "already running"), 18 s stehend, waehrend Instanz 1 und 2 weiterliefen. Die umbenannte Marke wirkt. **Abgeleitet:** eine Kopie ohne Umbenennung haengt ebenso an Instanz 1 (fuer denselben Ordner seit 31.08. gemessen).
- **gemessen:** Instanz 2 laeuft OHNE erhoehte Rechte (Programmpfad lesbar, Stop-Process auf einen Prozess derselben Kopie wirkt), Instanz 1 mit. **Vermutet:** die Kompatibilitaetseintraege (AppCompatFlags `WINXPSP3 16BITCOLOR ...`) haengen am Pfad von Instanz 1 - nicht geprueft.
- **gemessen:** UCP legt `ucp-pid-<nummer>` 0,06-0,12 s nach Prozessstart in den Spielordner und raeumt die Datei beim sauberen Beenden weg. Die Werkzeuge erkennen ihre Instanz daran, mit 30-s-Zeitpruefung gegen neu vergebene Nummern (Negativlauf ohne Pruefung: eine falsche `ucp-pid-2604` in Instanz 2 griff den Prozess von Instanz 1).
- Beleg: `Selfaware-AI/data/research/instanz2_einrichtung_20261005.txt`. Handhabung: Betriebsregeln, "Zwei Spielinstanzen gleichzeitig".

### 13r. Welches Spiel gehoert zu welcher Instanz (05.10.2026, 19:55-20:03)
- **gemessen:** Den Programmpfad des ERHOEHTEN Spiels liest eine normale Sitzung mit `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` + `QueryFullProcessImageNameW` (Prozess 2604; tasklist und Abfrage zusammen 56 bzw. 60 ms in zwei Laeufen, Beleg unten). `Get-Process ... .Path` bleibt beim erhoehten Spiel dagegen leer. Damit ist jede Instanz an ihrem Ordner erkennbar - `werkzeug/instanz.py` / `instanz.ps1`; die Hilfskruecke ueber `ucp-pid-<nr>` + Zeitpruefung (13q) ist abgeloest.
- **gemessen (Negativlauf):** Mit beiden Instanzen laufend zaehlten die alten Werkzeuge (shc, starte_spiel, bis_menue, menue_erkunden, bild, lauf_burg2) je **2** Spiele; nach der Umstellung je 1, mit verschiedenen Fenstern (Instanz 1: 788524, Instanz 2: 1641010).
- **gemessen:** `lauf_burg2.prozesse_weg()` mit SHC_INSTANZ=2 beendete nur Instanz 2 (29080); Instanz 1 (2604) lief weiter.
- **gemessen:** `fenster_foto.ps1` (PrintWindow, Flag 0x2) liefert bei der NICHT erhoehten Instanz 2 ein echtes Bild (Hauptmenue, 2560x1440). Fuer Instanz 1 nicht neu geprueft; `bild.py` vermerkt dort seit 31.08. nur einen leeren Rahmen.
- **gemessen:** Die zwei Spielfenster draengen sich ueber ihre Wacht im Modul abwechselnd nach ganz unten - zwei Abfragen nacheinander koennen beide "Platz 8" melden; im selben Augenblick lagen sie auf 8 und 9 von 10.
- Beleg: `Selfaware-AI/data/research/sif_altwerkzeuge_20261005.txt`.

### 13s. Tasten von aussen an Instanz 2; fuenf Instanzen gleichzeitig (05.10.2026, 20:08-20:13)
- **gemessen:** Tastendruecke per `PostMessage` (WM_KEYDOWN/WM_CHAR/WM_KEYUP, Taste P) kommen bei der NICHT erhoehten Instanz 2 an: aus der Pause (Pause-Merker 0x01FEA054 = 1, Spielzeit 600 steht) -> erstes P: Pause 0, Spielzeit 1.415 -> 2.262; zweites P: Pause 1, Spielzeit steht bei 2.349. Vorher festgelegt: jede Taste dreht die Pause um, die Spielzeit folgt. Bei Instanz 1 (erhoeht) scheitert derselbe Weg mit Fehler 5 (gemessen 31.08.).
- **gemessen:** Ein erster Versuch war ungueltig: Nach Laden direkt aus dem Start meldete `eigenerPlatz` gameOver 1, das Spiel lief bis Tick 1.093 und zeigte dann den Endbildschirm (Ansicht 30) - die Taste ging an den Endbildschirm. Nach `{"menue": 41}` und erneutem Laden stand gameOver auf 0. **Vermutet:** Zustand aus dem vorher abgesetzten `{"gefecht": 0}`.
- **gemessen (berichtigt 20:17):** `{"gefecht": 0}` (werkzeug/gefecht.py) startet ein Gefecht, wenn das Hauptmenue steht: zweiter Versuch, Instanz 2 frisch, Ansicht 41 nach 26 s abgewartet -> Gefecht lief (Spielzeit 4.488 -> 6.611), danach Endbildschirm (Ansicht 30). Der erste Versuch rund 10 s nach dem Start meldete "MENUE: starte", es entstand aber keine Partie. **Vermutet:** das Spiel war noch im Vorspann. Die fruehere Aussage hier ("startet heute keine Partie mehr") war falsch.
- **gemessen:** Fuenf Instanzen gleichzeitig (Prozesse 2604, 16020, 20848, 27144, 26984), jede Kopie mit eigener Sperrmarke (`...Extrem3/4/5`, je ein Byte an 0x1ABF93), jeder Log mit `villagestudio aktiv`, Instanzen 2-5 antworten ueber ihren eigenen Kanal. Rechenzeit ueber 5 s: Gefecht ~0,9 Kern, Menue/Pause ~0,1 Kern je Spiel (16 Kerne); Speicher 208-242 MB je Spiel; je Kopie 1,5 GB, Anlegen 4 s.
- Belege: `Selfaware-AI/data/research/tasten_instanz2_20261005.txt`, `Selfaware-AI/data/research/fuenf_instanzen_20261005.txt`.

### 13t. Vorrat in Gebaeuden, Steinhaufen am Steinbruch; Baukosten und Ertrag im Liga-Spiel (05.10.2026, 19:52-20:35)
- **gemessen:** Gebaeude-Datensatz `0xF98520 + 0x14 + i*0x32C` (Ghidra-Offsets ab dieser Stelle): `+0x184 currentNumberOfResource` und `+0x188 currentLimitOfResource` tragen den Vorrat im Gebaeude. Eisenmine: 1-2 von 48. **Der Steinbruch selbst zeigt 0** - seine Bloecke liegen auf dem Steinhaufen daneben (Gebaeudetyp 21): gemessen 7, 47, 42 und 34 von 48 an vier Steinbruechen (Selfaware-AI, Ende Lauf x4, Tick 28.754); die drei fernen hatten je 1 Ochsenjoch und standen fast voll. `+0x192 quarryStockpileID` am Steinbruch zeigt auf diesen Haufen (gemessen: Nummer + 1). `+0x130 resourceStone` liest am Haufen denselben Wert wie +0x184.
- **gemessen:** Gegenprobe zweier Wege: direktes Lesen und die neuen Lagebild-Spalten `vorrat grenze verbund` (logik.lua, `abzug/gebaeude.txt`) liefern dieselben Zahlen.
- **abgelesen, nicht gemessen:** `+0x2ca quarryLinkedOxTethers short[3]` (hoechstens 3 Ochsenjoche je Steinbruch) und `+0x2d0 oxtetherLinkedQuarryID` - gelesen standen beide in diesem Stand auf 0; wo das Spiel die Zuordnung wirklich fuehrt, ist **offen**.
- **gemessen:** Baukostentabelle im laufenden Liga-Spiel (`0x01124CF4 + Typ*20`): Eisenmine 20 Holz + 6 Stein, Holzfaeller/Huette/Ochsenjoch/Kornspeicher je 5 Holz, Steinbruch 25 Holz, Jaeger 3 Holz + 60 Gold, Apfelplantage 3 Holz + 15 Gold, Soeldnerposten 120 Gold, Lager und Markt 0.
- **gemessen:** Ertrag je besetztem Betrieb und 1.000 Ticks, Mittel aus 10 Liga-Partien (Selfaware-AI `daten/ertrag_startwerte_M19.json`): Eisenmine 0,61 (Anlauf bis zum ersten Eisen ~6.660 Ticks), Steinbruch 6,7 (durch fehlende Ochsen gedeckelt), Apfelplantage 3,3, Jaeger 3,1.

### 13u. Mauern, Fallgruben und Burggraben bauen wie ein Mensch (18./19.10.2026, Selfaware-AI, Instanz 4)

*Eingetragen von der Selfaware-AI-Sitzung, die gemessen hat (Desktop-PC). Belege und Pruefwerkzeuge im Repo Selfaware-AI: `Wissensregister.md` Zeilen L123-L126, `werkzeug/mauer_pruefen.py`, `grube_pruefen.py`, `graben_pruefen.py`, Dekompilate `daten/dekomp_mauer_*.c`, `dekomp_placeWalls.c`, `dekomp_fallgrube.c`, `dekomp_graben*.c`.*

- **gemessen:** Mauern setzt Spielbefehl 25 `ClickPlaceWall` (Handler `0x004819D0`) mit den Werten x1, y1, x2, y2 (Strecke), Mapper, Kachelzahl -> `TileMapState::placeWalls` fuer den Absender, mit Kostenpruefung. Hohe Steinmauer (Mapper 25): Hoehe 98, 4 Kacheln = 2 Stein. Niedrige Mauer (Mapper 46, `M_MAPPER_WOODWALL`): 4 Kacheln = 1 Stein, **kein Holz** - der Name taeuscht. Spielstaende "Walltest 4" und "Gute Wirtschaft". Damit ist die offene Frage aus `Abreissen.md` ("keine Spielfunktion gefunden, die `wallPlacementInfoArray` fuellt") fuer das SETZEN beantwortet: Befehl 25 braucht die Liste nicht.
- **abgelesen:** `processWallBuildingLoss` (`0x0041C190`): hohe Kachel 2 Viertel Stein, niedrige 1 Viertel, der Rest wird im Spieler (`partialStoneCounter`) uebertragen; `getWallTilesThatCanBeBuilt` (`0x00457E80`) = Stein x 2 (-1 bei Rest).
- **gemessen, FALLE:** mit 0 Stein setzt das Spiel trotzdem EINE Kachel kostenlos (die Kostenschleife prueft erst nach der ersten Kachel). Wer Mauern setzt, prueft den Stein vorher selbst.
- **abgelesen:** `validateWallBuildPath` (`0x005029D0`) lehnt die GANZE Strecke ab, wenn eine Kachel Gebaeude, Baum, Wasser, Fluss/Furt traegt, jemand darauf steht, ein Feind naeher als 15 Felder (Gefecht; Solo 30) oder ein feindliches Gebaeude naeher als 7 Felder ist.
- **gemessen:** die Zinnenmauer (Mapper 26) laesst sich so NICHT setzen - weder auf freiem Boden noch auf einer Steinmauer (der Code verlangt `isTileEnclosedByWalls`).
- **abgelesen + gemessen:** Fallgrube (Typ 67, Mapper 98, 1x1) kostet im Ascension-Spiel 4 Holz und entsteht ueber den normalen Baubefehl. `processDamageFromKillingPit` (`0x00419800`): eine SCHARFE Grube (Zustand 0) zieht jeder FEINDLICHEN Einheit auf ihrem Feld 18.000 Leben ab (Haendler ausgenommen), danach ist sie ausgeloest (Zustand 1 -> 2) und wird spaeter abgerissen (`UpdateKillingPit`) - einmal je Grube. Gemessen: erste feindliche Assassine starb auf dem Grubenfeld, zweite lief heil darueber, eigene Assassine heil. Setzen nur nahe der eigenen Gebaeude (Platzsuche: am Kornspeicher ja, 90 Felder von der Burg nein).
- **gemessen:** Burggraben PLANEN = Spielbefehl 21 `ClickSetTerrain` (`0x004813C0`) mit x, y, Pinsel, Flag 1 = `L_MOAT` (`0x40000000`), Flag 2 = `L2_NONE` (0). Beim Graben ist der Pinsel egal: immer 9 Felder, 3x3 um x, y (`setTerrain` `_size = 9`). Geplant = LogicLayer-Bit `0x4000`, ausgehoben = `0x40000000`. Flag 2 = `L2_SCRUB` (1) loescht die Planung. Kostet im Gefecht nichts.
- **abgelesen, VERBOTEN:** Flag 2 = `L2_EARTH_AND_STONES` (2) legt SOFORT einen fertig ausgehobenen Graben an (Editorweg, ohne Graeber und Kosten) - in Partien nie senden.
- **gemessen:** AUSHEBEN = Spielbefehl 36 mit Art 6 (`UIT_DIG_MOAT`) und Ziel x, y - so schickt `AICState::digNearestMoat` (`0x004CD160`) seine Graeber. 4 Bogenschuetzen hoben einen geplanten 3x3-Block in ~1.200 Ticks ganz aus; danach graben sie von selbst im naechsten geplanten Block des Spielers weiter (`findNearestFriendlyMoatTileForDigging`); nach "Halt" (Art 31) blieb ein neu geplanter Block 6.570 Ticks unberuehrt. Graben koennen Speer, Pike, Streitkolben, Sklave, Ingenieur, (Kreuzfahrer-)Bogen - Assassinen nicht.
- **abgelesen:** `UnitInstructionType`: 3 nichts/laufen, 4 Einheit angreifen, 5 Land angreifen, 6 Graben ausheben, 7 Graben zuschuetten, 9 Gebaeude angreifen, 15-17 Belagerungsgeraet, 20 Oel, 22 Kuh werfen, 23 Mauer angreifen, 24 Leiter, 30 aufloesen, 31 Halt, 33 Ziel beschiessen, 34 Pech anzuenden.
- **Modul:** die laufende `logik.lua` in Instanz 4 (sha256 `18811be8a6e6e8ec`, Kopie Selfaware-AI `werkzeug/logik_stand_20261019.lua`) kennt im Befehl `angriff` den Fall `"graben": [x, y]` (Art 6). Die beiden `logik.lua` in DIESEM Repo (`modul/`, `ucp/`) sind aeltere Grundstaende ohne den Befehl `angriff` - die gueltige Fassung fuehrt die Lua-/Selfaware-Sitzung im Selfaware-Repo.

### 13v. Bevoelkerung und Holzfaeller im 1v1: Feuer-Deckel, Anlaufzeit, Lagebild-Spalte arbeitsplatz (19.10.2026, Selfaware-AI, Instanz 4)

*Eingetragen von der Selfaware-AI-Sitzung, die gemessen hat. Belege im Repo Selfaware-AI: `Wissensregister.md` Zeilen 1018j und L129, Lageprotokolle `daten/lage_20261019_110344/110345/121535_i4*.jsonl.gz`, Werkzeug `werkzeug/partie_vergleich.py`.*

- **gemessen:** Neue Leute kommen nur, solange hoechstens etwa 23 untaetig am Lagerfeuer warten (Selfaware L27, Daniel 07.10.). Vier Lageprotokolle (1v1 1018i und 1018j, je beide Spieler), nur Schritte mit freiem Wohnplatz und Beliebtheit ab 50: bis 20 Wartende stieg die Bevoelkerung in 379 von 796 Schritten, bei 21-23 in 306 von 2.144, bei 24-26 in 24 von 2.225, ab 27 in keinem von 586. Folge: Leute = Arbeitsplaetze + etwa 24; freie Wohnplaetze allein bringen niemanden (1018j Spieler 2: 50 Leute bei 90 Plaetzen und Beliebtheit 100).
- **gemessen:** Holzfaellerhuette: vom ersten Auftauchen bis zum ersten Holz IN der Huette (Lagebild-Spalte `vorrat` > 0) Median 3.402 Ticks (Spieler 1, n=22) bzw. 2.294 (Spieler 2, n=30), 1018j bis Tick 40.000. 111 Huetten (52 + 59) wurden zerstoert, bevor je Holz darin lag (Lebensdauer Median 496 bzw. 769 Ticks).
- **gemessen, FALLE:** die Lagebild-Spalte `arbeitsplatz` ist auch bei Bauern am Feuer (Typ 1) und Truppen (Typ 70, 73, 75) gesetzt - sie sagt nicht "arbeitet": 1018j Tick 60.073, Spieler 1: 324 Einheiten mit Wert bei 110 Leuten laut Statuszeile.

### 13w. Wegnetz-Ebene liegt bei 0x01DF70D8, nicht 0x01DF6FD8 - Erreichbarkeit und Mauer-Aufhacken (21.10.2026, Selfaware-AI, Instanz 5)

*Eingetragen von der Selfaware-AI-Sitzung (SamurAI-Kern, B-147/B-148). Belege: Selfaware-AI-kern `docs/research/Wissensregister_Fortsetzung.md` L174.*

- **abgelesen:** Das Spiel liest die Wegnetz-Ebene (`TileMapState.PathConnectionLayer`, ushort je Feld) bei **0x01DF70D8** (TileMapState 0x01A93208 + 0x363ED0) - 228 Stellen im Spielcode, z. B. `findFreeSpaceNextToEnemyDefensiveStructureInSameAreaWithinDistance` 0x004A80CA `MOVSX EAX,word ptr [EDI*0x2 + 0x1df70d8]`. Die bisher benutzte Adresse 0x01DF6FD8 ("+0x363DD0") kommt im Spielcode kein einziges Mal vor; sie liest 128 Felder daneben.
- **gemessen:** Prüfstand-Spielstand gegen Franz, Takt 40.474: an 60 Feldern, auf denen Einheiten stehen, zeigt 0x01DF70D8 bei 1 von 60 Gebiet 0, die alte Adresse bei 11 von 60. Die 102 Mauerkacheln um Franz' Lord liegen laut alter Adresse alle in Gebiet 1 (= offenes Feld draußen), laut neuer in eigenen Gebieten 31/39/45 (Wehrgänge) bzw. 0.
- **Folge:** Die Gegenprobe aus 13o ("Wasser, Kartenrand, Gebäude als erreichbar") war ein Lesefehler der Adresse, nicht des Spiels. Erreichbarkeit über Gebiet + `calculateCanPlayerUnitsNavigateToAreaFromArea` ist mit 0x01DF70D8 neu zu prüfen, bevor sie wieder als unbrauchbar gilt.
- **gemessen:** Mauer aufhacken = Spielbefehl 36 Art 23 (`UIT_ATTACK_WALL`), Ziel = Feldnummer einer Mauerkachel. Das Spiel sucht freie Felder neben feindlicher Mauer nur im Gebiet der Leiteinheit der Gruppe (`selectionTargetUnitID` = erste aufgenommene Einheit). Mit der richtigen Adresse bekamen 12 von 12 Nahkämpfern sofort ein Ziel (Einheit +0x3A8 Mauerfeld, +0x3E8/+0x3EA Mauer x/y, Laufziel +0x2DC daneben; `targetingType` +0x39C bleibt dabei 0); nach 1.500 Takten Mauer (184,118) Höhe 88 -> 62, Schaden 6, Mauer (177,121) 98 -> 77. Mit der falschen Adresse: 0 von 12.
- **abgelesen:** Mauern aufhacken dürfen Speer, Pike, Streitkolben, Schwert, Ritter, Mönch, Lord, Sklave, arab. Schwert; Bogen, Armbrust, Assassine, Schleuder, Feuerwerfer nicht (`giveTribeAnInstruction` 0x00527C80); im Mehrspieler mit "starken Mauern" zählen nur Rammen.
- **abgelesen:** Gebäude-Ebene `BuildingLayer` (ushort je Feld, Gebäudenummer) bei 0x01C95BB8 - gemessen: Turm 241 und 240 stimmen, unter Franz' Lord liegt Gebäude 10 (Bergfried).

### 13x. Drehen der Ansicht berechnet das Bodenbild neu - Zufallsschicht fuellt das Spiel selbst (26.10.2026, GRA, Grafikfehler beim Drehen)

*Anlass: Daniel sah am 26.10. 23:13 auf Instanz 5 den Boden in jeder gedrehten Ansicht als Schachbrett aus helleren und dunkleren Flecken; die Start-Drehung ist richtig. Belege: `messungen/20261026_gra_drehen/`, Skripte `doku/ghidra/DumpLayerRefs.java`, `DumpRandomLayer.java`, `DumpUpdateGfx.java` (Ghidra-Referenz OpenSHC-ref, Basis-exe).*

- **abgelesen:** `DAT_MapSectionAddressArray` (`0x00b92a58`) in der Extreme-exe, Eintrag je 16 Byte = Adresse, 0, Groesse, (ID<<16)|Flag. RandomLayer 1008 = `0x01BD0F48`, 0x27420 Byte, **Flag 0** (die anderen Schichten 1) - passt zu "wird in keiner Karte gespeichert" (Abschnitt 1001 oben). MacroLayer 1036 = `0x01DCFCB8`.
- **abgelesen:** Die Zufallsschicht hat genau **einen** Schreiber: `setupTileMapSections` (`0x00511df0`) fuellt alle 80.400 Felder mit `nextRandomNumber2`. Aufgerufen ueber `setupAllMapSections` aus `loadMap`, `LaunchSkirmishGame`, Spielstand-Laden und Editor. Die Schicht ist im laufenden Spiel also **nicht leer** - die Vermutung "leere Zufallsschicht macht das Schachbrett" ist damit **widerlegt** (sofern niemand sie nachher ueberschreibt; ungemessen).
- **abgelesen:** Drehen = `setMapRotation` (`0x004f70e0`) setzt nur `FutureMapOrientation`. Im naechsten Takt laufen in `processGameTick` (`0x0045cd10`) nacheinander `processMapOrientationChange`, `updateMacroLayer`, `updateGfxLayer` (`0x00509180`) und `updateGFXLayers`. `updateGfxLayer` schreibt die Bildschicht an 103 Stellen und liest dabei die Zufallsschicht an 54 Stellen und `mapOrientation` vielfach. Die Start-Drehung zeigt dagegen die Bildnummern, wie sie in der Karte gespeichert sind.
- **Folge fuer den Fehler (vermutet):** In der Start-Drehung sieht man das gespeicherte Bild der Karte, gedreht das vom Spiel neu berechnete. Ein Unterschied entsteht, wenn die Zutaten der Neuberechnung (Makro-, Logik-, Zufallsschicht) nicht zum gespeicherten Bild passen - durch die Karte selbst oder durch etwas, das im Lauf in diese Schichten schreibt. Das Grafikmodul `graphicsApiReplacer` zeigt nur das fertige Bild an und kennt die Drehung nicht (README des Moduls).
- **offen:** Messung im laufenden Spiel (Bildschicht vor/nach Drehen und Zurueckdrehen, Zufallsschicht, Bild aus dem Speicher). Instanz 2 und 3 laden `villagestudio` seit 24.10. nicht mehr (`ucp_start_reparieren.py` der Selfaware-App hat es aus der Ladeliste genommen, Sicherung `ucp-config.yml.before-startup-repair-20261024_095848`), Instanz 4 hat nur `selfaware-bridge` - der Befehlskanal fehlt dort.
- **gemessen (27.10.2026, Instanz 2, nur villagestudio, keine SamurAI-Laufzeit):** Karte `!KOphase Map 1` ueber `eigenesGefecht` gestartet, pausiert, Speicher direkt gelesen (`messungen/20261026_gra_drehen/messen.py`, Instanz 2 laeuft ohne erhoehte Rechte). Ausrichtung 0 -> 2 -> 0: Bildschicht 0 gegen 0 nach dem Zurueckdrehen nur an **13 von 80.400** Feldern verschieden, 0 gegen 2 an 48.827; Zufalls- und Makroschicht in allen drei Schritten **unveraendert** (15.024 verschiedene Zufallswerte). Das Spiel rechnet das Bodenbild beim Drehen also stimmig nach.
- **gesehen (Bild aus der Zeichenflaeche "karte", am Grafikmodul vorbei):** Die rautenfoermigen helleren und dunkleren Bodenstuecke (Gras gegen Erde) stehen in Ausrichtung 0 und 2 gleich da (`vergleich_vier.png`). Daniels Foto 23:06:25 zeigt dieselbe Lage wie Ausrichtung 0 (Stein/Eisen links oben vom Bergfried) und hat die Flecken ebenfalls. **Folge (vermutet, stark gestuetzt):** Das "Schachbrett" ist die Bodengrafik dieser Karte (`tile_land_macros`/`tile_land8`, unveraendert gegen das Original), kein Drehfehler. In der gedrehten Ansicht faellt es eher auf, weil andere Flaechen ins Bild kommen.
- **FALLE:** `bild` schreibt nur unterhalb des Spielordners (absoluter Pfad -> "Invalid path"); im Gefecht steht das Kartenbild auf "karte" (4056x2076, gezeichnet nur 0..2246 x 0..1112), "menue" haelt das alte Menuebild. Die Datei ist ~25 MB - erst kopieren, wenn ihre Groesse steht.
- **offen:** Instanz 5 mit SamurAI-Laufzeit wurde NICHT gemessen (Daniels Instanz). Grafik-Einstellungen von Instanz 2 und 5 sind laut ucp3.log gleich.

### 13y. KORREKTUR zu 13x: Kaputt sind die GEBAEUDE, Ursache ist der Drehwert 0 beim Bauen (27.10.2026, GRA)

*Daniel 27.10. 18:01 mit zwei Bildern: "das Gras ist mit das Einzige, was NICHT kaputt ist, zusammen mit den Mauern - es geht um die Gebaeude", z. B. Haeuser, Steinbrueche, Apfelplantagen. Die Gras-Folgerung in 13x beantwortet also eine Frage, die niemand gestellt hat; die Messwerte dort (Bodenbild wird stimmig nachgerechnet) bleiben richtig.*

- **abgelesen:** Ein Mausklick baut normale Gebaeude mit Drehwert **15 (0xF)**: `checkBuildingCanBePlacedHere` setzt `uiBuildingRotation = 0xF`, `ClickPlaceBuilding` gibt das als Param4 von GCT_PLACE_BUILDING (28) weiter. Ebenso `LaunchSkirmishGame` (Bergfried) und `processDamageToBuilding`: `placeBuilding(..., 0xf)`. `placeBuilding` (`0x005162d0`): bei 0xF `TempBuildingRotation = 0`, sonst `Drehung / 2`. Feste Werte nur bei Toren (Holz 0/2/4/6, Stein 0x50/0x51). Beleg `messungen/20261026_gra_drehen/09_bau_drehung.txt`, Skript `doku/ghidra/DumpBauDrehung.java`.
- **gemessen:** Selfaware-`logik.lua` schickt `b.richtung or 0`; im ucp3.log von Instanz 5 (27.10.) tragen **alle 243** BAUE-Zeilen "Drehung 0".
- **gemessen (Gegenprobe, Instanz 2 ohne SamurAI-Laufzeit):** zwei Huetten (Mapper 54, Groesse 4) neben dem Lord, eine mit Drehwert 0, eine mit 15. In Stellung 0 und 6 stehen beide richtig da. In Stellung 2 und 4 ist die 0er-Huette nur ein flacher brauner Fleck, die 15er steht in allen vier Stellungen (`haus_vergleich.png`, `mitte_haus0_r2.png`, `mitte_haus15_r2.png`). Apfelplantagen liessen sich auf dem Wuestenboden dort nicht setzen - fuer sie ist der Befund abgeleitet, nicht gemessen.
- **Fix (vorgeschlagen, liegt bei SAI):** normale Gebaeude mit Drehwert 15 bauen, nicht mit 0. Selfaware lenkt Eingaenge absichtlich mit 0/2/4/6 (`eingang_messen.py`, `aufbau_planer.py`, Daniel 06.10.) - das kostet die Grafik in zwei von vier Ansichten. Schon gebaute Gebaeude bleiben falsch.
- **Daniel (27.10. 18:30), bestaetigt:** "ja sowas passiert und auch bei anderen gebäuden. hier wurde ein haus ja zu einem seuchenfeld (negativer angsfaktor)". Der braune Fleck ist also das Bild eines anderen Gebaeudes (Seuchenfeld, negativer Angstfaktor), das bei festem Drehwert gezogen wird. Fix in Selfaware-AI als B-271 (c02b0cd, lokal) - Uebernahme in die App macht SAI.
- **gemessen (27.10. 19:31):** In der App-Partie ab 19:28 (Instanz 5) bauten alle 143 BAUE mit "Drehung 15" - der Fix wirkt ueber die Python-Bauwege (Selfaware c02b0cd/e321c3f). **FALLE:** Instanz 5 laedt `logik.lua` NICHT aus `ucp/villagestudio/`, sondern aus dem Modul-Zip `ucp/modules/selfaware-runtime-0.1.0.zip` (`bridge.lua` LOGIC_FILE). Das Zip haelt das laufende Spiel fest (Ersetzen -> Zugriff verweigert). Nach Spielende 19:32 getauscht: nur `logik.lua` geaendert (Drehung 15 ausser Toren/Zugbruecke, wie Selfaware 9fac1a0), Sicherung `selfaware-runtime-0.1.0.zip.vor-B271-20261027_1842`. Ob das Spiel das neue Zip laedt, zeigt erst der naechste Start (ucp3.log).


### 13z. Burgenbau ohne Mausklick: Kalender, Waren, Bauen (02.11.2026, SRE)

*Quelle: Lauf F des Auges, Instanz 2, Karte "A Mighty Oasis", plus Proben. Belege und Skripte: Selfaware-AI `data/research/auge_plan/ursachen_lauf_f/` (Commit d1fa572, lokal).*

- **gemessen + abgelesen:** Im Burgenbau steht der Kalender, solange Anzeige 20 (`DEID_KEEP_AND_GRANERY_PLACEMENT_INFO`) ungleich 0 ist (`updateDateAndTime`). Ohne Kornspeicher stand sie auf 2: 284.885 Takte, kein Monat um. Kornspeicher per Befehl 28 gesetzt: Anzeige 0, Reiter wechselt von selbst, Woche laeuft. Kein Menuewechsel noetig. Dieselbe Anzeige haelt im Einzelspiel auch `updateTreeStage` an (abgelesen).
- **gemessen:** 1 Woche = 200 Takte (3 Wochen in 600 Takten). **abgeleitet + abgelesen:** 1 Jahr = 9.600 Takte (4 Wochen, 12 Monate).
- **gemessen + abgelesen:** `{"ware": ...}` schreibt `currentResources` (+0x4D0), das ist nur die Summe der Lager. Bei der ersten Einbuchung ruft das Spiel `countPlayerResources`, das zaehlt neu und laesst nur Gold (Nummer 15) stehen: alle Waren 50 -> 0, fuenf Takte nach der Burg. Dauerhaft wirken `startResources` (+0x46C) oder der Kauf (Befehl 38, wirkt ohne Marktplatz, gemessen).
- **gemessen + abgelesen:** Ein Lagerfeld nimmt nur eine Warenart (`buildingHasSpaceForResource`), gemessen hoechstens 48 Stein oder Holz je Feld. Ein Lager-Befehl legt 4 Felder an, die Burg legt selbst 4 an (Takt 4.888). Sind alle Felder von Holz belegt, bleibt Stein in `startResources` liegen; mit einem neuen Lager kamen 100 Stein an.
- **gemessen:** Mit vorheriger Spielpruefung (`platzkarte`) standen 52 von 52 Arten mit erlaubter Stelle. Der Pechgraben steht nicht in der Gebaeudeliste, sondern in `pitchDitches` (ab 0x01FD228C, 20 Bytes je Eintrag, 4000 Eintraege, Besitzer +8). Pechgrube (`BT_PITCHRIG`, Typ 6; "Pechgraeber" ist ihr Arbeiter): 0 von 78.804 Feldern dieser Karte tragen Pechvorkommen (Bit `L_OIL`).
- **gemessen + abgelesen:** Befehl 28 prueft im Einzelspiel keine Kosten (`ClickPlaceBuilding`): Kaserne steht bei 0 Stein, Stein bleibt 0.
- **gemessen:** Tempo 1000 ergibt 825 Takte je Sekunde: 11 Takte je Bild, 75 Bilder je Sekunde (Log: 600 Bilder in 8,004 s, 6.600 Takte). Woher die 75 kommen, ist offen. Tempo 40: gesamt 40,0, Median einzelner Abstaende 37,6, weil Takte auf Bildgrenzen liegen (**abgeleitet**).
- **gemessen:** Burgenbau, Beliebtheit 87,75, freier Wohnplatz: 1 neuer Bewohner je rund 250 Takte. Deckel 10 mit Burg, 18 nach der ersten Huette. Arbeiter je Typ: `DAT_EmployeeCountPerBuildingType` (0x005B8B58, 4 Bytes je Typ), ueber alle 63 baubaren Arten 34 Arbeitsplaetze. Die Beliebtheit steht mit dem Kalender still: 87,75 ueber 280.000 Takte, nach Kalenderstart ohne Essen 3.480 Takte spaeter 0.
- **gemessen + abgelesen, KORREKTUR zu 13y ("schon gebaute Gebaeude bleiben falsch"):** Sie lassen sich heilen. Der Drehwert steht in `buildings[].buildingVariation` (Eintrag +0x116, 2 Bytes). 15 setzen, Karte einmal im Kreis drehen (das Spiel zeichnet erst beim Drehen neu), speichern: alle vier Drehungen normal, auch nach dem Laden. Fuer normale Arten haengt ausser dem Bild kein Feld am Wert (je Art 15/15/0 im selben Takt, 323 Felder, 43 Arten). Ausgenommen: Werkstaetten rechnen den Wert selbst aus (alle 256 Takte), Tore und Zugbruecke haben eigene Regeln (Klick: Stein 0x50/0x51, Holz 0/2/4/6). Werkzeug: Selfaware-AI `anzeige_reparieren`. Belege: `data/research/auge_plan/anzeigefehler/`.
- **gemessen:** Eine Drehung laesst auch im angehaltenen Spiel genau 1 Takt laufen (4 Drehungen, Takt 532.360 auf 532.364). Tempo-Stufen 800 bis 1000 ergeben alle 825 bis 827 Takte je Sekunde.
- **abgelesen + gemessen, klaert "Platz 0 wird auf anderem Weg belegt" (Abschnitt Einheiten) und die Lord-Kopie:** Platz 0 der Einheitenliste ist ein Merkplatz. `setDestinationForUnit` (0x0053D3D0) und `computeLadderClimbPath` (0x00533A10) kopieren mit `copyData(0x490, units + unitID, units)` die ganze Einheit dorthin, bevor sie ihren Wegplan leeren. Messung 02.11.2026 20:31 (Instanz 2, Tempo 40, jeder Takt gelesen, Takt 532.447 bis 534.453): In 19 Takten aenderte sich Platz 0, jedes Mal stand dieselbe uid auch auf genau einem echten Platz, 12 bis 36 Bytes wichen zum Original ab, darunter Lord (Typ 55). Wer Einheiten zaehlt oder eine uid sucht, beginnt bei Platz 1.
- **abgelesen + gemessen:** `updateTaxing` (0x0045BF50) laeuft bei jedem Wochenwechsel (`processSingleTimeTick`, Bedingung `weekChanged`) und addiert die Wochensteuer auf `taxIncomeMonthlyAccumulator` (+0x2158) oder bei Bestechung auf `taxBribeMonthlyAccumulator` (+0x2144). Beim Monatswechsel kommt ein Zehntel davon aufs Gold (`currentResources[15]`, +0x50C; nie unter 0), die Sammelfelder werden 0. Messung 02.11.2026 20:31: Gold +16 bei Takt 532.964 und 533.764, Abstand genau 800 Takte (1 Monat), das Sammelfeld aendert sich jeweils im selben Takt.
- **abgelesen + gemessen, FALLE:** `updatePopularity` (0x0045B830) rechnet nur bei `weekChanged`, aber die Zahlen im Code gelten auf unseren Instanzen nicht: Der Rebalancer ersetzt sie aus `liga_ai.json` (Selfaware-Wissensregister L22, L34). Nachgelesen 02.11.2026 21:05, Instanz 2: Steuerstufe 11 ergibt `popularityChangeBasedOnTax` -1000, im Code stuende -600. Liga-Werte in Hundertstel-Punkten je Woche: Steuer 0 bis 11: +225, +125, +25, -25, -75, -125, -200, -275, -375, -500, -750, -1000, zwoelf Stufen je eine Woche also zusammen -2.950. Rationen 0 bis 4: -250, -125, 0, +125, +250. Zwei, drei, vier Essenssorten: +25, +75, +125. Zuzug `gathering_rate_skirmish` je 5 Punkte Beliebtheit: -40 (0-4) bis -1 (45-49), +5 (50-54) bis +40; die gemessenen 250 Takte je Bewohner gelten also nur bei hoher Beliebtheit.
- **gemessen (Aufzeichnung lauf_f_20261102_184744):** Burgenbau beginnt mit Beliebtheit 90,00, Steuer 2, Ration 2. Die "87,75" sind schon eine Woche ohne Essen (-250 Essen, +25 Steuer).
- **Korrektur zu "nach Kalenderstart ohne Essen 3.480 Takte spaeter 0" (oben in 13z), gelesen 02.11.2026 21:05 im Spielstand danach:** Steuer 11, Ration 4, 4 Leute. Der alte Lauf liess die letzte Stufe seines Steuertests stehen. Wochenposten dort: Essen -250, Steuer -1000, Religion +75, Furcht -125, zusammen -1.300. **abgeleitet:** Die Steuer war die Hauptursache, nicht das fehlende Essen. Der neue Lauf stellt beide Einstellungen zurueck und prueft das.
- **abgelesen + gemessen (Lauf F 02.11.2026 21:30):** Ein Waffenlager fasst 50 Stueck ueber alle Waffen zusammen (`getArmoryIDIfSpaceLeft` 0x0040C060), nicht 50 je Art. Bei 20 je Art standen 7+7+6x6 = 50 im Lager, 110 blieben in `startResources` haengen.
- **gemessen (Lauf F 21:30, Instanz 2, Liga-Balance, Burgenbau):** Alle Startwaren zugleich: Lagerwaren 1 Stueck je 4,1 Takte ueber alle Arten zusammen, Kornspeicher und Waffenlager parallel dazu. Jede Huette +8 Wohnplaetze (10 bis 58 mit 6 Huetten). Zuzug 1 Bewohner je rund 222 Takte bei Beliebtheit 90 bis 99. Vier Essenssorten +125, Steuer 2 +25, zusammen +150 je Woche.
- **gemessen, FALLE (Lauf F 21:30, Takt 3244):** `populationCap`, `availablePeasantsAtFire`, `totalFood` und `foodTypesInStock` stehen mitten im Takt kurz auf 0, das Spiel rechnet sie neu auf (`updateBuildings` addiert `numberOfPopulationProvided` Gebaeude fuer Gebaeude). Wer diese Felder einzeln von aussen liest, kann die Null treffen: einer von 345 Rahmen auf Tempo 1000, und zwar ein als gemischt erkannter. Auf Tempo 40 keiner von 9.607 Rahmen (Probe 20:51). Nie ein einziges Lesen als Urteil nehmen.
- **abgelesen, offen fuers Auge:** Der Taktzaehler `totalGameTicksUnk` steigt mitten in `processSingleTimeTick` (Zeile 133 von 243), danach folgen noch `updateDateAndTime` und die Wochenrechnung. "Rein" heisst deshalb nur: Der Zaehler ist vor und nach dem Lesen derselbe, nicht: Der Takt ist fertig gerechnet. Ob das je einen Rahmen verfaelscht, ist nicht gemessen.
- **gemessen (Lauf F 02.11.2026 21:42, Instanz 2, Liga-Balance; Ergebnis im Selfaware-Repo unter `data/research/auge_plan/lauf_f_20261102/`):** `vclock` ist die Zuzugsuhr, nicht die Beliebtheit. Sie laeuft von 2000 bis 4000, je Takt um `gathering_rate`/4 (+9 bei Beliebtheit 90 bis 94, +10 ab 95). Ueber 4000 kommt ein Bewohner und sie faellt um 2000, ohne freien Platz steht sie auf 4000. Also 1 Bewohner je 8000/`gathering_rate` Takte: 250, 222, 200.
- **gemessen + abgelesen (Lauf F):** Verkaufsmenge (`getSellResourceAmount`): unter 50 Stueck 5, unter 100 Stueck 10, unter 200 Stueck 20, sonst 50; Preis je 5 Stueck. Kauf aller Waren -3.420 Gold, Verkauf +1.610, Anwerben von 18 Einheiten -850: alle drei auf das Gold genau wie die Liga-Tabelle.
- **gemessen (Lauf F):** Die Steuer steigt je Woche um Leute x Gold-Tabelle x 2,5 im Sammelfeld. 4 Pechgraeben kosten 2 Pech. `commandDelay` ist im Einzelspiel 0. Tor: Zustand 10 und 11 werden nach dem Umschalten zu 12. `countSlingers2` zaehlt keine Schleuderer, sondern seit Takt 16.541 je Takt +1. `moatsOwned` zaehlt nur `updateAIBehaviour`, ohne KI bleibt es 0. Tempo: Auf den Stufen 1 bis 1000 zieht das Lesen kein Tempo ab, jeden Takt gelesen bis Tempo 40.
- **abgelesen:** `UpdateKeepStoneKeep` (ebenso ManorHouse und Stronghold) bucht `startResources[15]` nach und nach aufs Gold (ab 101 Rest 10 je Schritt, ab 1.001 Rest 100). Weitere Stellen, die das Feld namentlich schreiben: `ProcessBuyOrSell`, `buyGoods`, `sellGoods`, `euroRecruit`, `nonEuroRecruit`, `shareGoldAmongTeamMembers`, `ProcessAllyGoodsRequest`, `UpdateLord`, `countPlayerResources`, `recomputePlayerDataStocksBasedOnStorageBuildings`, `LaunchSinglePlayerGameUnk`, Cheat-Taste X. **Grenze dieser Liste:** Gesucht wurde der Feldname im entschluesselten Code. Schreibwege ueber Zeiger findet das nicht, `updateTaxing` selbst stand nur wegen des Lesens von Hand fest.

### 13aa. Gefecht, KI und Laden: was Lauf K belegt (03.11.2026, SRE)

*Quelle: Lauf K des Auges 02.11.2026 23:49, Instanz 2, Karte `Green Haven` ("Der gruene Punkt"), 8 KI ohne Menschen, Liga-Balance, 133.512 Takte Kampf bis zum letzten Lord. Belege und Skripte: Selfaware-AI `data/research/auge_plan/lauf_k_20261102/` (lokal). Urteile je Punkt: `Punkte_Lauf_K.md`.*

- **FALLE, abgelesen + gemessen:** Laden ist nicht "derselbe Stand". `prepareMap` (0x00512450) rechnet einmal `processGameTick` mit `gamePausedLogical = -1`: Einheiten und Gebaeude einen Schritt, Takt und Zufall stehen. `upgradeMapFormatForUnits` (0x0053E390) setzt bei jedem Laden Tempo, Grafik und Reichweite aus den Tabellen und bei vollem Leben auch das Leben: KI-Lords verlieren so ihren Faktor (gemessen 75.000 bis 180.000 werden alle 150.000), Verwundete behalten ihr Leben. Baeume, Zonenkarten und `keepPositions` entstehen neu.
- **gemessen:** Das Spiel rechnet festgelegt, wenn zwei Eingaenge gleich sind: `mapAndTime.counterForUpdatingSeparateAreaTileMaps` (0x0117CAD8, laeuft auch in der Pause, stand nach dem Laden bei 12, 36 oder 43) und `DAT_EntityState.every10Ticks`. Der Name ist falsch: Das ist der Suchzeiger fuer den naechsten freien Geschossplatz (`spawnProjectileEntity` 0x00404AE0), das Laden setzt ihn nicht zurueck. Mit beiden gleich: 2.001 Takte Frieden und 2.001 Takte Kampf Byte fuer Byte gleich in den Bytes der Spiel-Pruefsumme.
- **gemessen, FALLE:** Der Taktzaehler steigt vor der Rechnung. Auf Tempo 40 liegen die Takte 26 ms auseinander, die Spielfelder aendern sich in den ersten 5 ms, im Kampf auch spaeter: Die zwei einzelnen Abweichungen im Kampf sind Lesungen mitten im Takt (Takt 605: 457 von 458 Bytes haben noch den alten Wert; `someCounter2` zaehlt im Takt 65 bis 75 und wurde bei 70 und 71 gelesen). Auf Tempo 1000 ist jede Lesung moeglicherweise ein halber Takt.
- **abgelesen + gemessen:** Zwei Zufallsstroeme. Strom 2 ist das Spiel. Strom 1 ziehen Ton, Musik, Oberflaeche, Moewen und Feuereffekte je Bild, er haengt also an der echten Zeit; `UpdateSwordsman`, `UpdateLord`, `UpdateArabianSwordsman`, `processFireDamageToUnit`, `chooseHusbandAndWife` lesen ihn trotzdem. In den gemessenen Fenstern hat das nichts geaendert. Die Pruefsumme des Spiels enthaelt ihn nicht.
- **bestaetigt:** `HASH_HashTotal` wird im Gefecht fuer einen Spieler nur beim Start gerechnet. Nachgerechnet aus Takt 0: Einheiten 2.500, Gebaeude 2.000, Baeume 2.000, Gruppen 1.250, Spieler 9, alle gleich. Damit sagen die Masken, welche Bytes das Spiel als Zustand ansieht.
- **abgelesen + gemessen, Code im Speicher ist nicht die Datei:** 309 Stellen in 158 Funktionen sind geaendert (`code_aenderungen.csv`). Fuer die KI (Modul `ucp2-legacy`, Werte aus `ucp-config.yml` der Instanz): `ai_addattack` relativ und `ai_attacklimit` 3000 ersetzen `setCurrentAttackStrength`: Staerke = AttForceBase x Welle + 5, kein Zufall, kein Deckel 200. `ai_assaultswitch` (0x004D477B): Ab Zustand 3 bleibt das Ziel, solange dessen Lord lebt. `ai_attackwave` Stufe 7 (0x00524633): Ziel 1010 sucht reihum 4 x Mauern, 2 x Tuerme und Tore, 1 x Gebaeude; gemessen 548, 192, 155 von 896. `ai_recruitstate_initialtimer` 0: keine 4.800 Takte Pflicht-Verteidigung (0x004D34B1). 0x004D20A2 hebt die Grenze von 3 Geraeten in `aiCreateSiegeUnits` auf. Das Funktionswissen beschreibt die Datei: Wo diese Stellen liegen, gilt das Gemessene.
- **abgelesen + gemessen:** `gameMode_2`: 0 Kampagnenmission, 1 Editor, 2 Burgenbau, 3 Gefecht und Mehrspieler, 4 Tutorial, 5 Wirtschaftskampagne, 6 Belagerung, 11 und 13 Trail. Das Wellen-System `aiControlNonSkirmishUnitMovement` (0x00520F70) laeuft nicht in 1, 3 und 6: `attackInfo.value3Array01`, `attackWaveTicker`, `attacker`, `macemenTribeCount`, `tentPoints`, `aiTribeSizesPerTribeType` bleiben im Gefecht 0. Die KI im Gefecht laeuft ueber `updateAIBehaviour` (Tag, Woche, Monat je Spieler) und `attackInfo.playerInfo[]`.
- **gemessen:** Takt der KI: `dayTicks == Spieler` Anwerben, Handel, Raubzug; `weekTicks == Spieler` Angriffszustand; `monthTicks == Spieler` Staerke, Nervositaet, Ziel. Zustand im Kampf nur 0, 2, 3, 4, 5, 6, 7, 9. Staerke-Formel und Gefuehl 52 von 52, Nervositaet 52 von 52, Ziel 52 von 52 Monatsaufrufen.
- **gemessen, warum nur 4 von 8 KI angreifen:** Das liegt an der KI, nicht am Platz (umgekehrte Reihenfolge: dieselben vier). KI 2 und 5 haben Angriffs-Wahrscheinlichkeit 0, 0, 25 (normal, schwach, stark) und werden nie stark (Staerke hoechstens 6, stark ab 8). KI 4 will (50 % der Zeit), hat aber in 3 % der Zeit 100 Gold. KI 7 faellt zu frueh.
- **gemessen:** Was die KI zahlt (Liga), allein gemessen: Art 22 10, 23 30, 24 10, 25 40, 28 120, 37 10, 70 60, 71 10, 72 15, 75 100, Ingenieur 50. Das Gold faellt, wenn der Bauer die neue Art bekommt (`unitTypeToChangeInto`), nicht wenn der Soldat erscheint.
- **gemessen:** Belagerungsbauten: Am Wellenende gehen die noch stehenden Bauten der Welle im selben Takt auf `BLS_REMOVE`, Bauten mit `attackWave` 0 (Belaestigung, Ballisten) bleiben. Flaggen `ET_FLAG_1`, `_2`, `_4` (Arten 10, 12, 11): 0 Verteidigung, 1 Raubzug, 2 sonst, 3 nervoes, erst am Ende der Animation, 814 von 814 Wechseln. `attackVectors` hat 800 Bytes je Spieler (die Feldkarte nennt nur 16): bis 50 Eintraege, der erste ist der Burgeingang. `noRubble` heisst falsch: 1 heisst, Schutt bleibt.
- **FALLE fuer Auswertungen:** Platz 0 der Einheiten taeuscht weiter: In den Rohzaehlungen sahen 788 von 1.777 Zielwechseln und alle "kostenlosen" Soldaten wie echte Ereignisse aus, es waren Kopien. Immer ab Platz 1 zaehlen.

### 13ab. Kampfregeln: Was Lauf S misst (03.11.2026, SRE)

Instanz 2, `Liga_Grumpy Neighbors`, Karteneditor und Gefecht (zwei Mensch-Plaetze ohne KI). Belege: `Selfaware-AI`, Zweig `funktionswissen`, `data/research/auge_plan/lauf_s_20261103/Ergebnis_Lauf_S.md`.

- **gemessen:** Tempo haengt am Befehl: Direktbefehl `setDestinationForUnit` 8 x (Tempo-Wert + 1) = 16, 24, 32 Takte je Feld; Truppen- oder Angriffsbefehl 12 fuer die meisten schnellen Arten, Ritter und Berittener Bogenschuetze rund 10,5, Ingenieur und Assassine 16. Alle Geraete 77. Editor und Gefecht gleich.
- **gemessen:** Reichweite am Boden: Pfeil 40 (Tabelle 0x5B6358 sagt 54), Bolzen 40, Stein 18, Feuer 11, Ballista 68, Feuerballiste 39. Auf `UIT_UNIT_ATTACK_UNIT` laufen Schuetzen nicht los.
- **gemessen:** Geschoss in `DAT_EntityState`: Schuetze `unitID_OR_seaGullID`, Ziel `unitID`, Zielpunkt `targetX/Y`, fliegt bei `logicalState` 2. Pfeil 5,75 Mikro je Takt, Bolzen 6,2, Stein 5,6, Feuer 3,8. Das Spiel schiesst voraus, laufendes Ziel 67 von 70 getroffen.
- **gemessen:** Nahkampf: mehrere Angreifer addieren sich, 2.417 von 2.417 Faellen. Einheiten stapeln sich bis 54 je Feld.
- **gemessen, mit Spielbefehl 70 (Gruppe, Haltung):** aggressiv reagiert auf 24 Felder, nicht 26; defensiv auf 4, nicht 6; stehen nie.
- **gemessen:** Besatzung wie `getRemainingRequiredEngineers`; mit einem Mann zu wenig steigt keiner ein. Schusstakt Katapult 130, Trebuchet 296, Ballista 155, Feuerballiste 100.
- **gemessen und aus dem Speicher erklaert:** Stein am Gebaeude mit UCP: Katapult 40 direkt, 15 je Nebenfeld, Trebuchet 120 und 30, voller Treffer 6 Nebenfelder, also 130 und 300 (0x407CD5, 0x407CE5, 0x407A96). Der Export zeigt 20, 10, 60, 30.
- **abgelesen:** Spielbefehle stehen in der Sprungtabelle 0xB38DC0: Nummer = Tabellenplatz minus 20, Liste `lauf_s_plan/befehl_nummern.txt`. 70 Haltung, 74 Hunde, 45 Tor.
- **Falle:** `liste` im Kanal des Auge-Werkzeugs schrieb jeden Befehl auf Spieler 1 um, behoben. Karteneditor: `ClickSetTerrain` plant keinen Graben wie im Spiel, dort im Gefecht pruefen.
- **gemessen:** Burgbereich: Im Gefecht gehen Mauer, Graben, Pechgraben, Kaefig und Turm nur nahe der eigenen Burg (`getCastleBuildRangeForMapSize`), bis 45 Felder war fast alles erlaubt; der Befehl meldet auch sonst Erfolg.
- **gemessen:** Graben rund 260 Takte je Feld und Sklave. Leiter (Anweisung 24) und Mauerangriff (23) nehmen die Feldnummer. Oben auf der Mauer kein Mehr an Reichweite: Pfeil auf 38 ja, auf 42 nein.
- **gemessen:** Kochoel: Anweisung 15, Pech in der Schmelze (`resourcePitch`), dann 20, der Werfer verbrennt selbst. Pechgraben zuendet der Feuerwerfer, Bogenschuetze nicht. Kuhwurf: Anweisung 22 mit `playerDataArray[].counter`.
- **gemessen:** Tunnel: Bauen (Befehl 28) mit Mapper 66, Groesse 3 und dem Trupp des Graebers. Laut Code (`algTunnelerFindTarget`) erlaubt nur mit feindlicher Mauer oder Turm Art 74 bis 76 binnen 76 Schritten; ohne beides in der Probe keine erlaubte Stelle. Ein Graeber je Eingang, rund 572 Takte Eingang (Art 85, dann Art 50 mit 100 Leben), 223 Vorbereitung, 48 je Feld, 65 am Ziel. Wachturm faellt ganz, von der Mauer ein Stueck, der Gang wird zur Grube. Faellt der Eingang, stuerzt der Gang ein und das Ziel bleibt.
- **gemessen:** Hunde (Art 67): 4 kommen von selbst bei 8 Feinden, bei 3 nicht (Code `UpdateCageDog`: mehr als 5 oder Truppenwert ueber 24 binnen 16 Schritten). 80 Leben je Takt und Hund. Befehl 74 setzt 4 weitere auf den Kaefig, die feststecken.
- **gemessen:** Zuschuetten (Anweisung 7) nur beim Graben eines anderen Teams, rund 220 Takte je Feld und Sklave.
- **gemessen:** Starttruppen im Gefecht: je Spieler 6 Bogenschuetzen bei Takt 202, 8 Speertraeger bei Takt 403. Messlaeufe raeumen erst danach.
- **gemessen:** Besatzung: Zaehler springt von 0 auf die Sollzahl, mit zu wenig Ingenieuren bleibt er 0. huntedBy steigt nicht beim Angriffsbefehl. countArabianArcher summiert die Lebenden je Takt. Giftwolke 828 Takte. Ramme 125 je Treffer (Code 50, Faktor ungeklaert). Mauer: Tunnelgraeber Mitte 20 Schaden und Hoehe, Ende 30, erster Treffer 20 Hoehe mehr.
- **gemessen:** Mauer je Schlag: Tunnelgraeber 20, Ritter und Schwert 10 (Ritter am 04.11. berichtigt), Pike und Keule 5, Speer 2, Sklave und Assassine 0; Ende 1,5-fach, Kreuzung halb. Lord: Toeter bekommt 25 % des Goldes. Belagerungsturm legt nur mit Anweisung 23 an. Tor reagiert bei 3 bis 16 Feldern, nicht bei 24. Menschliches Katapult laedt nicht selbst nach. Oeltraeger wirft nicht von selbst.
- **gemessen (04.11.):** Das laufende Spiel ist nicht der Export: 814 von 428.114 Befehlen in 157 Funktionen weichen ab (UCP3), Abgleich `code_abgleich.py` in Selfaware-AI. Tor 140 Mikro und 100 Takte (17 Felder ja, 18 nein), Ramme 125, Pfeil hoechstens 40 Felder, Munition 10, Angst Tabelle 80 bis 140 Prozent. Weg auf den Turm: Treppe als Linie von der Mauer weg, Ziel Turmmitte, Ecken gesperrt, Laufbefehl wirkt sofort. Grenze 5 auf dem Wachturm nur beim Mausklick, SamurAI darf per Befehl mehr und allgemein alles, was ein Mensch auch kann, etwa Einheiten auf einen Punkt packen (Daniel 04.11.). Mauerlinie ganz oder gar nicht. Loeschen mit Brunnen 221 bis 254 Takte statt 960 bis 980. Befehl 86: Wert 1 fuellt bis 10, Wert 0 gibt +10 fuer 10 Stein.
- **gemessen (04.11.):** Hunde ab Truppenwert 16 (Export 25), Befehl 74 ist ReleaseDogs. Mauerluecke begehbar. Lager nimmt im Nahkampf keinen Schaden.
- **gemessen (04.11.):** Kuhwurf: Anweisung 22 wirft je Befehl eine Kuh. Einzeln befohlen stehen 8 Mann rund 240 Takte auf einem Feld, dann gehen sie auseinander. Buendnis: Gold geht genau an den Partner. Bau-Reichweite 45, 50, 60, 70 je Kartengroesse. Leitertraeger 20 Gold, die Pruefung der Oberflaeche sagt 4. Pike 1 Holz. KI kauft Holz ab Zaehler 3, nicht 37. Mapper 192 ist das Zelt fuer den Belagerungsturm. Tempo wird ueber rund 825 Takte je Sekunde nicht schneller. Spielbefehl 113 Unterart 2 verschiebt Gold und Waren zwischen Spielern.
- **gemessen (04.11.):** Streuung entziffert (Selfaware-AI `data/research/auge_plan/streuung_20261104/Ergebnis_Streuung.md`): Der Zufall ist eine feste Tabelle aus 20.000 Zahlen. Schuss auf Einheit zielt auf die Feldmitte plus Vorhalt und streut nur nach oben (Hoehenunterschied / 300, ab 75 Hoehe 1,5-fach). Getroffen wird der Erste auf dem Weg unter Boden + 42, kein festes Opfer. Bodenschuss je Waffe: Bogen +-48 laengs, +-40 quer; Katapult -96 bis 31, im Mittel 4 Felder zu weit; Mangonel 7 Steine als Kette. 1.977 Schussenden ohne Fehler nachgebaut, 83.840 Direktaufrufe gleich.
- **gemessen (04.11.):** Feuer: Versatz aus 64 Eintraegen um den Landepunkt, Stufe 2 zuendet 4 Nachbarn, jede Einheit auf dem Feuerfeld verliert jeden Takt 37 (Flamme) oder 75 (Gebaeude). Pfeil an Mauer: Tempo durch 8, trifft danach nichts mehr. Huette brennt rund 1.000 Takte. Berichtigt: 75 und 112 sind der erste Takt eines Feuers, nicht mehrere Flammen.
- **gemessen (04.11.):** Pfeil an Mauer: gespiegelt, Tempo durch 8, 68 Fluege nachgebaut. Katapult und Trebuchet treffen eigene Leute, ausser Schild, Turm, Ramme; Mangonel nur beim Menschen. Grosse Geraete werden vom diagonalen Nachbarfeld getroffen. Schuss nach oben: ein Drittel Schaden und Streuung. Mauer zaehlt als Gelaende, Turm als Gebaeude. Brandpfeil gleicher Schaden, Pech zuendet nur mit Korb, im Gefecht. Grosser Baum zuendet die Felder rundum an.
- **gemessen (04.11.):** Feuerkorb mit Befehl 69 bleibt auf jedem Feld von Bergfried, 5 Turmarten und kleinem Torhaus, auch fremdem Bergfried, auf Mauer, Treppe und Zinne an der Mauer, nicht auf Huette, Boden und ausserhalb der Karte (241 Felder, keine Abweichung vom Code). Das Menue fragt vorher `getHeightAtTileIncludingOwnersBuildings`: Bergfried und Turm nur innere Felder, kleines Torhaus alle, nur der eigene Spieler. Zinne: Felder mit Bit 0x400000 nein, ohne ja (8 KI-Burgen 230 nein, 88 ja), das Menue ist nicht geklickt, Daniel sagt keine Zinnen. Siege That 5 Gold aus startResources, auf verbotenem Feld am Ende 0, im Gefecht 0.
- **gemessen (04.11.), Falle:** x und y ausserhalb der Raute liefern die Feldnummer eines anderen, echten Feldes, die Abtastung 0 bis 399 trifft 40.002 von 80.400 Nummern mehrfach. Das war der Grund fuer "kein Korb auf Bergfried". Im Gefecht baut eine Befehlsliste nicht alle Mauerlinien (im ersten Versuch 1 oder 2, danach je hoechstens 1), gesetzter Stein faellt auf den Lagerbestand zurueck, wann genau, ist nicht gemessen. Zinne nur mit Mauer daneben.
- **Daniel (04.11.):** Holzwand und Holztor sind im echten SHC nicht baubar. Code noch da: Befehl 25 Mapper 46 baut die Holzwand, Hoehe +60.
- **gemessen (08.11.):** Zickzack gegen Pfeile wirkt (Selfaware-AI `data/research/auge_plan/ausweichen_20261108/Ergebnis_Ausweichen.md`). Sklave mit Truppenbefehl, Bogenschuetzen, je moeglichem Schusstakt: gerade auf den Schuetzen zu 92/86/78 % Treffer bei 8/12/16 Feldern, quer 89/58/35 %, Zickzack auf den Schuetzen zu mit Wechsel je Feld 25/2/1 %, bei 94 bis 97 % der Strecke. Preis: ein Befehl je Gruppe und Feld. Vorhalt bei Truppenbefehl doppelt so weit wie beim Direktbefehl.
- **gemessen (08.11.):** Zickzack einer ganzen Gruppe im Gefecht (Selfaware-AI `data/research/auge_plan/zickzack_20261108/Ergebnis_Zickzack.md`): 8 Sklaven gegen 8 Bogenschuetzen, Treffer ab 12 Feldern je moeglichem Schusstakt: gerade 87 %, dicht 38 bis 61 %, breit (2 Reihen, 5 Felder Luecke, je Einheit ein Befehl) 4,5 %, Strecke gleich. Dicht faengt der Nachbar den verfehlten Pfeil, quer 2 bis 3 Felder neben dem Ziel liegt die Gefahr bis 23 %, ab 5 Feldern unter 2 %.
- **gemessen (09.11.):** Brandtrupp im Zickzack (Selfaware-AI `data/research/auge_plan/zickzack_20261108/Ergebnis_Zickzack.md`): je 8 Sklaven an 8 seitlich stehenden Bogenschuetzen vorbei, bis zur Ankunft 6,5 Treffer je Sklave gerade, 3,1 im Zickzack, tot waeren 8 von 8 gegen 6 von 8, gleich schnell. Ein Pfeil nimmt auf Instanz 2 einem Sklaven 7.000 von 15.000 Leben.
- **gemessen (09.11.):** Ausweichen nur unter Beschuss, ganze Partie mit nur Raids auf Instanz 2 (Selfaware-AI `data/research/raid_frueh_20261109/Ergebnis_Raid_frueh.md`): 535 Wegpunkte statt 8.826, an 12 von 63 Messstellen aktiv statt 74 von 81. Ob jeder einzelne Fall wirklich Beschuss war, ist in der Partie nicht einzeln gemessen. Bei gleichzeitiger Werbung kam von 13 bestellten Berittenen Bogenschuetzen (A_HARCHER 74) nur 3 an, das Gold ging in derselben Runde an die Assassine.
- **abgelesen (08.11.):** Gruppenbefehl: Jede Einheit bekommt ein eigenes Zielfeld, die Felder der Suche um den Zielpunkt mit geradem |dx|+|dy|, die erste den Zielpunkt selbst (`giveTribeMoveInstruction`).
- **gemessen (10.11.):** Anwerben am Soeldnerposten: Der Bauer behaelt seine Einheitennummer, nur die Art wechselt (Bauer 565 wurde Typ 75, Arabischer Schwertkaempfer). Wer nur neue Nummern als neue Soldaten nimmt, sieht ihn nie (Selfaware-AI Wissensregister S91, Instanz 2).
- **gemessen (10.11.):** Team-Liga-Karten auf Instanz 2: Liga_Grumpy Neighbors stellt ohne Platzliste nur einen Gegner auf; auf Liga_Green Trench lehnte das Spiel rund 175 Bauten der Lenker-Eroeffnung ab (kein Platz), darunter Lager und Apfelplantagen (Selfaware-AI S92, S93).
- **offen:** Feuerkorb auf Zinne im Menue nicht geklickt; grosses Torhaus und Bergfried-Arten 42 bis 44 nur Code. Ausweichen gegen andere Schuetzen und Laeufer nicht gemessen, Zickzack nur auf Achsen-Zielen und freiem Feld.

### 13ac. Gruene Karte, Burgenbau laden, Kalender und Messlauf (29.11.2026, SAI)

*Quelle: Selfaware-AI #367, Team-Liga-Instanz. Belege: `data/research/gruene_karte_20261129/`, `szenario_nahrung_20261129/`, `messlauf_tempo_20261129/` (Commits eecc40dc, b1488325, 1799cad6, fe7c0879, lokal).*

- **gemessen, bestaetigt 13z:** Ein Spieljahr hat 12 Monate zu 800 Takten. Messlauf Burgenbau: Jahreswechsel bei Takt 9.600 und 19.200. Jahr bei `0x0117CAB8` (Wert 1181 = "Jan. 1181" im Bild; gefunden im Code von `RenderScribeFrame` 0x00433260), Monat bei `0x0117CAB4`, laeuft 0 bis 11.
- **gemessen:** Tempo 1000 mit Halt im Spiel jeden Monat (`tickpause` alle 800): zwei Spieljahre in 37,5 s Uhrzeit, 567,6 Takte je Sekunde waehrend des Laufens (ohne Halte laut 13z 825).
- **gemessen + abgelesen:** Gras malen wie der Editor: Befehl 21 `ClickSetTerrain` mit x, y, Pinsel, Logic1 0, Logic2 0x10 (Knopf `M_MAPPER_GRASS`, Handler 0x00443A30). Pinselgroessen `BrushSizeArray` 0x00B48FF4: 0, 1, 5, 13, 25, 41, 85, 145. Ganze 400er-Karte mit Pinsel 7 im Raster 8 plus 66 Einzelfelder: 78.804 von 78.804 freien Feldern gruen, der Rand (1.596 Felder = 4 x 399) bleibt.
- **abgelesen + gemessen:** Neue Editor-Karte hat Startbeliebtheit 100 (`SEC_StartingPopularity`, `setStartingYearAndStartingResources` 0x004BE590); Probespiel und Start rechnen x10 x10 = 10000. Mit 20 Aepfeln Startnahrung und 10 Apfelplantagen blieb sie im Burgenbau zwei Jahre bei 10000. Die 90,00 in 13z kamen von der Karte "A Mighty Oasis".
- **abgelesen:** Die Burgenbau-Kartenliste (Hauptmenue 3, `SingleplayerMapChoice`) liest den Kartenordner nur beim Spielstart (`loadMapHeaders` aus `WinMain`) oder nach dem Speicher-Dialog. Eine hineinkopierte Karte erscheint erst nach einem Neustart. Probespielen schreibt die Karte mit `writeMapOrSaveFile` als `auto_backup_map.map` in `Dokumente\Stronghold Crusader\Maps`.
- **gemessen:** Knoepfe der Kartenauswahl: `MapTable` 0x00442C30 (Zeile), `ButtonsAndHands` 0x0042D640 (0x41 = Start, 0x42/0x4C = Kartenart). `tickpause` im selben Befehl vor dem Start greift waehrend des Ladens (Zaehler kurz 26, Herkunft offen); das Spiel steht danach bei Takt 0, Startgueter noch nicht ausgezahlt (zweimal gemessen 20:08).
- **gemessen:** Kosten im Burgenbau (Team-Liga): Apfelplantage 3 Holz + 15 Gold, Kornspeicher 5 Holz, Huette 5 Holz, Markt 0. Abgezogen wird also auch das Gold der Kostentabelle (13z: Befehl 28 *prueft* keine Kosten, *abziehen* tut er sie).
- **gemessen:** Burg (Typ 41) hat 10 Wohnplaetze, Huette 8 (`BuildingDefinedData` 0x005B7974 + 10948, gegengeprueft: Burg + Huette = 18 gemessen).
- **abgelesen + gemessen:** `finalResults.finalFoodProduced[Spieler]` liegt bei `0x01A2722C` (Spieler 1: `0x01A27230`). Im Code von `UpdateAppleFarmer` direkt nach `addResourceToStockpile` (0x0055422F): `add [ecx*4 + 0x01A2722C], ebp`; `UpdateDairyFarmer` nutzt dieselbe Adresse. Nach dem Messlauf 252; Gegenprobe 252 + 20 Startaepfel - 120 verkauft - 116 Vorrat = 36 gegessen, nach der Verbrauchsregel (Leute x 3 je Takt bis 15000) etwa 38. Der Burgenbau-Start setzt ihn auf 0 (252 -> 0 gemessen).
- **gemessen:** Reife eines Apfelbaums = `stageTracker` im Baum-Eintrag (+0x84, `LandscapeState.trees` 0x00F2CC38 + 28 + i*156, 156 Bytes). Beim Pflanzen `rng1 & 31` (+0x88), danach +1 je Takt (8 Baeume, Takt 41 -> 50: alle +9); `appleFarmID` +0x8C nennt die Plantage. Seit 29.11. in der logik.lua-Baumliste (`baeume.txt`, Spalten `reife`, `plantage`), im Spiel 8 von 8 gleich dem direkten Lesen (Selfaware-AI 4f3475a8).
- **abgelesen:** Gebaeude abreissen ist Befehl 29 `ClickDestroyBuilding` [buildingID, Prozent, uid]; Befehl 41 `ClickDestroy` raeumt nur Mauerfelder (Stein zurueck, halbiert unter Hoehe 0x3D). Die Prozent schickt der Absender: das Abreiss-Werkzeug des Menschen 50 (`MenuItemActionHandler_BuildMenu_DeleteAction` 0x004387D0), das Rueckgaengig-Fenster kurz nach dem Setzen 100 (`confirmAndQueueDestructionCommand` 0x005118C0), nur ausserhalb von Gefecht und Siege That, nur bei voller Gesundheit und leerem Lager (`updateDestructionConfirmationCountdown` 0x00500F40). Laenge des Fensters im Dekompilat nicht gefunden. In Siege That gibt `giveBackResourceForDestroyedBuilding` (0x00421D70) immer 100.
- **abgelesen:** Kaufen ist Befehl 38 `ClickBuyOrSell` [0, Ware]: +5 Stueck fuer `getBatchBuyPrice` Gold (`ProcessBuyOrSell` 0x00465E60). Die Funktion prueft nicht, ob ein Markt steht (nur die Oberflaeche). Verkaufen [1, Ware] zaehlt das Gold zusaetzlich in `finalResults.finalGold`.
- **abgelesen + gemessen:** Einheiten sperren den Bauplatz eines Menschen. Befehl 28 -> `placeBuilding` (0x005162D0) -> `checkBuildingCanBePlacedHere` (0x005037B0) -> `isBuildingPlacementAllowedAtTile` (0x004F9A60): steht auf einem Feld des Bauplatzes eine Einheit ausser Huhn, wird nicht gebaut (fuer KI-Spieler nur Lord oder fremde waehlbare Einheiten). Das Loeschen von Einheiten in `placeBuilding` kommt erst nach bestandener Pruefung. Gemessen 29.11.2026 21:57 (Burgenbau, Apfelfarm 10x10): zwei Bauauftraege mit `abgesetzt=true` nie gebaut, jedes Mal stand genau ein Apfelbauer (Typ 13) auf dem Bauplatz, die Spielpruefung (`platzkarte`) meldete gesperrt; 8 weitere Auftraege ohne Einheit frei. Bit 0x100000 der LogicLayer ist Fluss (zaehlt nicht als fruchtbar).
- **gemessen:** Apfelbaum-Stufen `TreeStageLevels[15]` bei 0x00B484BC: 0, 500, 300, 200, 1000, 40, 40 (Kreislauf 2080 Takte, gepflueckt nur in Stufe 3, `UpdateAppleFarmer` 0x00553AE0). Ein Apfelbauer nimmt jeden reifen Apfelbaum unter 30 Feldern, auch den einer anderen Farm (`selectClosestAppleTree` 0x004F3610), pflueckt 4 Baeume und traegt 3 Aepfel. Versetzt gebaute Farmen nebeneinander: 411 statt 252 in zwei Jahren (Selfaware-AI #367).
- **gemessen:** Ein Apfelbauer (Typ 13) geht 16 Takte je Feld (29.11.2026 22:06, Burgenbau, Tempo 1000: Feld fuer Feld von (194,330) nach (194,322), Abstaende 16/16/16/16/16/16/16 Takte). Laeuft er der Laenge nach durch einen 10x10-Bauplatz, sperrt er ihn rund 130 Takte; Nachklicken je Takt brauchte 134 Versuche.
- **gemessen:** Das Spiel ist bei gleichem Plan wiederholbar: fester Plan zweimal (29.11.2026 20:57) 252 und 252 Nahrung, alle 24 Monatszeilen gleich, alle 80 Apfelbaeume mit gleicher Lage und gleichem `rng1`. Auch mit zusaetzlichen Lese-Abfragen (`lagebild`, `platzkarte`) je Halt gleich (282/282, 387/387). Ein Lauf je Plan reicht.
- **gemessen:** Neustart des Burgenbau-Szenarios ueber das Menue bis "angehalten bei Takt 0": 1,92 / 1,75 / 1,82 s (29.11.2026 20:56). Ein Lauf ueber zwei Spieljahre mit Halt je Monat 36,6 bis 41,6 s, mit Nachklicken je Takt bis 77,6 s.
- **gemessen:** Burgenbau mit Beliebtheit 100: 4 / 8 / 10 Leute an den Monatshalten 1 / 2 / 3 (nachgesehen in den vier Spannweiten-Laeufen A-D, 29.11.2026 21:03-21:05). Bauer n arbeitet erst, wenn er da ist und seine Farm steht.
- **abgelesen + gemessen:** Lagen im Lagebild: Kornspeicher an (190,336) hat den Eingang (192,340); Apfelfarm an (x,y) hat den Eingang (x+1,y+3) und 8 Baeume an (x+1+4i, y+1+4j), i,j = 0..2 ohne (0,0). Der Bauer bringt die Aepfel zum Eingang (`buildingEntryX/Y`, Building +0xFE/+0x100) und legt je 5 Takte einen ab (`updateTickTracker > 4`, `UpdateAppleFarmer`). Er traegt `ComputeGoodsProduced(3)` = 3; der Bonus +50 gilt nur ausserhalb von `GM_SOLITARY` - im Burgenbau waren alle gemessenen Zuwaechse Vielfache von 3. Kommt er an einen Baum, der nicht mehr in Stufe 3 ist, geht er ohne Aepfel zurueck.
- **abgelesen:** Ein neuer Apfelbaum beginnt in Stufe 0 mit Zaehler `rng1 & 31` (`placeAppleTree` 0x004F3560); erste Reife also rund 1000 Takte nach dem Bau, dann je Kreislauf 1000 von 2080 Takten.
- **gemessen (Nahrung in zwei Jahren, 10 Apfelfarmen, Burgenbau, 29.11.2026 21:03-21:57):** alle sofort nah am Kornspeicher 252; eine je Monat nah 330; fern (328 Felder) 30 sofort wie versetzt; drei Modell-Bestplaene 396 / 402 / 402; zwei Reihen a 5, in jeder Reihe versetzt, obere spaeter **411**; Schachbrett (erst 5 Felder versetzt, die anderen 5 auf einen Schlag spaeter) **411**; ganze Reihen versetzt 402. Plaene und Protokolle: Selfaware-AI `data/research/stufe1_messung_20261129/`.
- **gemessen (29.11.2026 22:37-22:38):** Kornspeicher mitten zwischen den 10 Apfelfarmen (Kornspeicher 193/320, Farmen dicht darum, Plan Selfaware-AI `volle_suche2_seed3/best.json`): **510** Nahrung in zwei Jahren, 99 mehr als der beste Plan mit Kornspeicher am Rand (411). Erste Haelfte nah am Kornspeicher sofort, zweite Haelfte aussen herum 920 Takte spaeter (Kornspeicher am Rand): 405 und **keine** einzige Bau-Ablehnung, waehrend Plaene mit spaeten Farmen auf dem Weg zum Kornspeicher 2-12 Ablehnungen hatten.
- **gemessen (29.11.2026 22:58):** Kornspeicher in der Mitte plus Daniels Regel (5 Farmen am Kornspeicher sofort, 5 aeussere auf einen Schlag 1036 Takte spaeter, Plan Selfaware-AI `kombiniert/suche_seed3/best.json`): **507** Nahrung, keine Bau-Ablehnung - gleichauf mit dem 510er-Plan (10 einzelne Bauzeiten, 12 Ablehnungen), aber mit nur zwei Baumomenten.
- **gemessen (29.11.2026 23:08):** Strenger Block (alle 10 Farmen Rand an Rand im 10er-Raster um den Kornspeicher, naeher an der Burg, Plan Selfaware-AI `kombiniert/block.json`): **504** - gleichauf mit 507 und 510. Mit Kornspeicher in der Mitte liegen drei verschiedene Lagen bei 504 bis 510; dichter oder naeher am Pennerhof bringt nichts Messbares. Eine aeussere Farm des Blocks war 127 Takte gesperrt (126 Ablehnungen), wer sperrte, nicht gemessen.
- **gemessen (29.11.2026 23:1x):** Preise im laufenden Burgenbau (`mapAndTime.buyAndSalesPriceArray`, GameState 0x0112B0B8 + 0x516D4 + 0x848 = 0x0117CFD4, je Ware Kauf/Verkauf fuer 5 Stueck): Holz (2) 15/5, Aepfel (13) 40/15, Hopfen (3) 180/90, Stein (4) 50/25, Eisen (6) 270/135, Pech (7) 200/75; Warennummern wie die Statuszeile der logik.lua (Selfaware-AI bridge/snapshots/logik_stand_20261129.lua:2958), Holz = 2 bestaetigt durch holz=40 = Startholz. Gegenprobe: 400 verkaufte Aepfel = 1200 Gold, gemessener Zuwachs 1065 + 60 (letzter Verkauf) + 75 (5 Farmen) = 1200.
- **gemessen (29.11.2026, ucp3.log STATUS):** Was im Burgenbau bei Takt 0 gebaut wird (vor dem Auszahlen der Startgueter), kostet Gold, aber kein Holz: Kornspeicher + 5 Apfelfarmen bei Takt 0 -> Takt 800 holz=40, gold=75 (Start 40/150); 5 Farmen bei Takt 1036 -> Takt 1600 holz=25.
- **gemessen (29.11.2026 23:21-23:23):** Mehr Apfelfarmen mit Apfelgold (Kornspeicher in der Mitte, erste 10 wie 507, Zusatzfarmen sobald Gold und Holz reichen, Holz gekauft, Huetten): 20 Farmen **614**, 40 Farmen **768** Nahrung in zwei Jahren; Beliebtheit blieb 100, Leute 26 / 42. Die Zusatzfarmen entstanden erst ab etwa Takt 6400 bzw. 8000, weil das Gold aus dem Verkauf ueber 100 spaet kommt; mit 40 Farmen 503 Bau-Ablehnungen durch laufende Bauern.
- **gemessen (30.11.2026 17:32, Halt je 40 Takte):** Burgenbau, 5 Apfelfarmen bei Takt 0: bei Takt 1000 stehen 39 von 40 Baeumen in Stufe 3 (wie TreeStageLevels). Der erste Apfelbauer (Typ 13) erscheint bei Takt 560, danach etwa alle 200 Takte einer (760, 960, 1156 ... 2356). Mit Halt alle 40 Takte lief das Spiel nicht genau wie ohne (Nahrung 3/18/30/54 statt 0/12/21/51 bei 1600/2400/3200/4000).
- **gemessen (30.11.2026, Messlauf 17:32):** Pfluecken leert einen Apfelbaum nicht: ein bepflueckter Baum blieb volle 1000 Takte in Stufe 3 (Reifezaehler 99 bei Takt 1076 bis 939 bei 1916, Stufe 5 bei 2036).
- **offen:** woher der Zaehlerwert 26 beim Laden kommt; ob jede neue Karte eine andere Zufallsebene (`RandomLayer`) bekommt; ob Jaeger und Baecker dieselbe Adresse schreiben (im gelesenen Codeabschnitt nicht gefunden).

### 13ad. Siege That: Start, Budget, Bau-Menue, Mange auf dem Turm (29.11.2026, SAI)

*Quelle: Selfaware-AI #367, Team-Liga-Instanz. Belege: `data/research/lauf4_siegethat_20261129/`, `siegethat_kosten_20261129/`, `siegethat_nullkosten_20261129/`, `siegethat_menue_20261129/`, `siegethat_mange_20261129/` (Commits 55591afd, b89f7d58, 69ee56d2, 4239e4c3, 095c2bb1, 7ea25eaa, lokal).*

- **gemessen:** Siege That startet ueber den versteckten Knopf `UnusedCreateSiege_SiegeThat` (Handler 0x004437E0), Nr. 6 auf der offenen Editor-Karte: `gameMode_2` = 6, Ansicht 14. Nr. 4 braucht `mission22.map`, die es nicht gibt.
- **gemessen:** Gebaut wird aus dem Budget (`startResources`), nicht aus dem Lager. Radieren (Befehl 41) auf leerem Feld: `startResources[4]` +1, Lager unveraendert. Bei Budget 1000 Stein / 1500 Gold kosten Huette (54) und Holzfaellerhuette (51) nichts, der viereckige Turm 35 Stein.
- **abgelesen + gemessen:** Kosten aus der Kostentabelle des laufenden Spiels (0x00F98520 + 0x18C7D4, 110 x 5), feste Preise aus `getBuildingCost` 0x0040C5F0 (Sprungtabelle in der exe dekodiert; Sturmbock liest Eintrag 83, Belagerungsturm 82). Gold stimmt mit Daniels Bild (Jaeger 60, Kaeserei/Obstgarten/Getreide 15, Hopfen 35).
- **abgelesen + gemessen:** Das Bau-Menue fragt `isMapperAvailable` 0x004BB010; ausserhalb des Editors liest es die Gebaeudeliste der Karte (`buildingAvailabilityRelatedFlags`, 0x01653858 + 0x228, gefuellt von `commitBuildingAvailability`), Siege That hat keine eigene Sperre. Im laufenden Siege That alle 78 bekannten Gebaeudearten freigegeben.
- **abgelesen + gemessen:** Mange und Balliste setzt Befehl 42 `ClickPlaceSiegeTent` [x*8+4, y*8+4, Hoehe, Einheitenart 0x29 / 0x3D], nur auf `BT_TOWER4`/`BT_TOWER5`. Mit `baue` (Befehl 28) auf 5 Turmfeldern nie gesetzt. Befehl 42 mit [1780, 1700, 8, 0x29] auf Turm Nr. 12 (BT_TOWER4): eine Mange, Gold-Budget 1500 -> 1420 = Tabellenpreis 80 (Eintrag 86).
- **offen:** Mauer mit 4 Feldern bei Budget 0 setzte kein Feld, Budget trotzdem 0 -> -1; ob der Feuerkorb (Befehl 69) steht, nicht gelesen; der Warenzaehler der SamurAI sieht das Siege-That-Budget nicht.

### 13ae. Baukosten-Tabelle, Preisliste und Zuzugs-Uhr im Speicher (30.11.2026, SAI)

*Quelle: Selfaware-AI #367, Team-Liga-Instanz, gelesen per `peek` im laufenden Spiel 30.11.2026 18:2x. Gebraucht vom Takt-Bauer im Kern (Fassung 182, `crates/samurai-kern/src/bauen.rs`).*

- **gelesen:** `buildingCosts[110]` (BuildingCostStruct, 20 Byte: Holz +0, Stein +4, Eisen +8, Pech +12, Gold +16) liegt bei `DAT_BuildingsState` 0x00F98520 + 0x18C7D4 = **0x01124CF4**, Index = BuildingType. *(Berichtigt 30.11.2026 23:5x, SAI: hier stand zuerst 0x011249F4 - Rechenfehler; an 0x011249F4 liest man die Tabelle um 38 Typen und 2 Felder verschoben. Gemessen auf der Oase: an 0x01124CF4 Huette 5 Holz, Holzfaeller 5, Eisenmine 20 Holz + 6 Stein, Getreidefarm 13 Holz + 15 Gold - gleich liga_ai.json.)* Werte: Huette (1) 5 Holz, Kornspeicher (19) 5 Holz, Markt (26) 0, Apfelfarm (32) 3 Holz + 15 Gold - gleich den am 29.11. gemessenen Kosten (13ac).
- **gelesen:** `buyAndSalesPriceArray` 0x0117CFD4 = je Ware ein Paar (Kaufpreis, Verkaufspreis) als i32, je 5 Stueck: Holz (2) 15/5, Hopfen (3) 180/90, Stein (4) 50/25, Eisen (6) 270/135, Pech (7) 200/75, Weizen (9) 115/50, Brot (10) 40/20, Kaese (11) 55/30, Fleisch (12) 40/5, Apfel (13) 40/15, Bier (14) 240/120, Mehl (16) 145/75.
- **abgelesen:** Die Zuzugs-Uhr (13z) ist `campgroundVclock`, Gebaeude-Feld +72 (`struktur_Building.txt`) des eigenen Lagerplatzes (BuildingType 55 `BT_CAMPGROUND`); im Datensatz-Raster von logik.lua/Kern also +0x5C.
- **gelesen:** Statuszeile `platz=` (PlayerData +116) = Wohnplaetze: 10 bei 0 Huetten (Burg), passt zu 13z.
- **gemessen (Lauf 40b, 30.11.2026 19:24-19:26, Team-Liga, Bau-Zaehler Kern 184):** Muetter (UnitType 63 `UT_MOTHER`) und Kinder (64 `UT_CHILD`) halten sich an ihrer Huette auf und sperren angrenzende Bauflaechen dauerhaft: Apfelfarm (217,312) direkt unter der Huette (217,308) wurde 6077-mal abgelehnt (Takt 4097-10173), jedes Mal mit Mutter/Kind auf der Flaeche, in 96 Faellen zusaetzlich ein Apfelbauer. Die Feld-Pruefung sperrt jede Einheit ausser Huhn (0x004F9A60).
- **abgelesen (30.11.2026):** Holzfaellerhuette, Ochsenjoch, Steinbruch, Tunnel, die vier Farmen, Eisenmine, Pechgrube und Steinhalde ueberspringen in checkBuildingCanBePlacedHere (0x005037B0) "Feind zu nah" (0x11), "Wegweiser" (0x15), den Burgbereich (0x12, nur Mehrspieler) und findSomeSuitableLocationUnk - darum gefuehlt ueberall baubar. Befehl 28 prueft Rohstoffe nur im Mehrspieler.

### 13af. Apfelbauer Schritt fuer Schritt: Baumwahl, Plaetze, Wege, Untaetig (30.11.2026, SAI)

Team-Liga, Karte `SAI Gruen 10 Farmen`, Burgenbau, Kern 187-190 (Schritt- und Zustandszeilen je Apfelbauer). Belege: `Selfaware-AI`,
`data/research/stufe1_messung_20261129/takt_bauer/lauf10q`, `lauf40o`, `lauf40r` und `schraeg_probe/`; Nachbau `crates/samurai-kern/src/bauer_sim.rs`.

- **gemessen:** Das Spiel wiederholt sich Takt fuer Takt: derselbe Plan gab 1318 in 40m/40n/40o/40p/40q/40r (alle Bau- und Liefertakte gleich), der Plan von lauf_r2 402 wie am 29.11.
- **abgelesen + gemessen:** Apfelbaum: Stufe 0 beim Pflanzen, Zaehler = rng1 & 31 (`placeAppleTree` 0x004F3560), je Takt +1, Stufenwechsel nach `TreeStageLevels[15]`. 80 von 80 Baeumen von lauf10q enden genau in der gelesenen Stufe (Alter = Takt - Bautakt - 1).
- **abgelesen:** `selectClosestTree` 0x004F3610: reifer Apfelbaum (Zustand 2, Stufe 3) mit kleinstem Achsenabstand, bei Gleichstand die kleinste Baumnummer, nur unter 30. Ziel 2 Felder neben dem Baum je nach Pflueckzaehler. Pfluecken aendert den Baum nicht.
- **gemessen:** Ein Bauer pflueckt meist viermal **denselben** Baum, von den Plaetzen (+2,+2), (0,+2), (+2,0), (0,-2) relativ zum Baum (83 von 134 Runden in lauf10q, 186 von 440 in lauf40o; der Rest wechselt den Baum nach derselben Regel). Der erste Platz liegt gemessen bei (+2,+2), der Code sagt x-2 - nicht verstanden.
- **gemessen:** Pfluecken 75 Takte je Baum (Median 75,25 in lauf10q und lauf40o); Laufen 16 Takte je Feld; Apfelbauer erscheint am Lagerfeuer (176,356) 43 Takte nach dem Arbeitsbeginn.
- **gemessen:** Gesperrt fuer Wege sind nur die Grundflaechen (LogicLayer 0x400): Bauernhaus 3x3 in der Ecke der Farm, Kornspeicher 4x4, Markt 5x5, Huette 4x4. Baeume sperren nicht. Kuerzester 8er-Weg um diese Flaechen trifft 439 Tragewege im Median auf 0 Takte (gerade Linie: im Mittel 13,7 daneben).
- **gemessen + abgelesen:** Liegt der erste Pflueckplatz auf einem Gebaeude (78 von 111) oder dem Feld eines anderen Baums (31 von 111), kann das Spiel kein Ziel setzen: der Bauer ist **untaetig (Zustand 1) fuer genau 395 Takte** (107 von 107 Faellen) und entscheidet neu. Ging er los, war der Platz in 548 von 552 Faellen frei. Benachbarte Farmen setzen Baeume genau 2 Felder versetzt.
- **abgelesen:** Pausen (`ConsiderHavingABreakNow` 0x00530C40, `SetRestingForUnit` 0x00549B30) nur bei Produktivitaet unter 100 und nur zu Gebaeuden mit positivem Angstfaktor - ohne solche gibt es keine Pause.
- **gemessen:** Nachbau mit diesen Regeln (bauer_sim) gegen 10 Laeufe: hoechstens 1,9 % daneben (40o 1316 statt 1318); als Vorhersage nur aus dem Plan hoechstens 1,4 % (vorher 6-8 %).
