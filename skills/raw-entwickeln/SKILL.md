---
name: "raw-entwickeln"
description: "Entwickelt Canon-RAWs (CR3, CR2, CRAW) über das darktable-MCP in den Looks Alpin, Urban, Herbst, Petrol, Goldlicht, Klar oder Schwarzweiss: Auswahl, Basis, Look, Kontrolle, Export. Bei «entwickle meine RAWs» oder «bearbeite meine Fotos»."
---

# RAW entwickeln mit darktable

## Auftrag

Entwickle jedes RAW so, dass Licht und Motiv am besten zur Geltung kommen. Der Look ordnet sich dem Bild unter. Eine Serie muss zusammenpassen, aber jedes Bild wird einzeln belichtet. Arbeite nur mit den darktable-Werkzeugen, erfinde keine Bildinhalte und schreibe nie in die RAW-Datei.

## Eingaben

| Angabe | Standard, wenn nichts gesagt wird |
|---|---|
| Bilder: Ordner, Filmrolle oder Dateinamen | nachfragen, falls mehrere Filmrollen infrage kommen |
| Look: `alpin`, `urban`, `herbst`, `petrol`, `goldlicht`, `klar`, `sw` oder `auto` | `auto`: pro Serie nach Motiv wählen |
| Stärke: dezent, normal, kräftig | normal |
| Auswahl: alle oder nur die besten | alle, nichts ablehnen |
| Export | JPEG, Qualität 92, volle Auflösung, neuer Unterordner `Entwickelt` neben den RAWs |

Frag höchstens einmal nach, und nur wenn die Bilder unklar sind.

## Regeln des darktable-MCP

- **`render` und `image_stats` mit `stack` speichern sofort** in die History des Bildes. Ohne `stack` ändern sie nichts.
- **`history_end` zusammen mit `stack` löscht alle späteren Einträge endgültig.** So lassen sich Varianten ab demselben Stand testen, aber nur nach der Sicherung in Schritt 1.
- **Werte sind absolut.** Ein neuer Eintrag desselben Moduls ersetzt den alten. Nicht genannte Felder fallen auf den Modulstandard zurück, also immer alle gewünschten Felder mitgeben.
- Bei `exposure` immer `black: -0.000244` und `compensate_exposure_bias: true` mitgeben. darktable setzt automatisch bereits +0.7 EV. `exposure: 1.0` heisst also 0.3 EV heller.
- Bei `crop` immer `cx`, `cy`, `cw` und `ch` angeben. `cw` und `ch` sind die rechte und untere Kante (1.0 = ganzer Rand), ihr Standard 0 ist unbrauchbar.
- **`lens` und `denoiseprofile` direkt setzen** (getestet mit dem Nightly-Build 5.7.0+2770): `lens` mit `method: DT_IOP_LENS_METHOD_LENSFUN`, `denoiseprofile` mit `mode: MODE_WAVELETS_AUTO`, `a[0]: -1`, `wavelet_color_mode: MODE_Y0U0V0`. Das Ergebnis am Bild prüfen. `channelmixerrgb` und `rawdenoise` nicht über Felder ändern. `ashift` geht für die Drehung (siehe Basis). `lut3d` nimmt keinen Dateipfad an. Nie einen Blob erraten.
- **XMP-Dateien schützen.** darktable-mcp kann beim Entwickeln und Exportieren XMP-Dateien neben den RAWs schreiben und vorhandene überschreiben. Deshalb die RAWs ohne XMP in einen Arbeitsordner kopieren (`cp -c`) und die Kopien importieren, oder den Server mit `--conf write_sidecar_files=never` starten. Vorher sagen, falls das nicht möglich ist.
- `vignette` hat keine Felder für die Position. `graduatednd` gibt es nur einmal pro Bild.
- Den Weissabgleich nicht über `temperature` ändern, weil die Farbkalibrierung davon abhängt. Leichte Farbstiche mit `global_C` und `global_H` in `colorbalancergb` ausgleichen, starke melden.
- Ein RAW immer importieren und über `imgid` ansprechen, nicht über `input.path`.
- Es darf nur ein Tone-Mapper aktiv sein. Standard ist `sigmoid`. Kein zusätzliches `filmicrgb`, `agx` oder `basecurve`.
- Unbekannte Felder zuerst mit `module_schema` nachschlagen.

## Ablauf

### 1. Bestand aufnehmen und sichern

1. `list_film_rolls` und `list_images` aufrufen. Fehlende Bilder mit `import_images` hinzufügen.
2. `get_conf` mit `plugins/darkroom/workflow` prüfen. Erwartet wird `scene-referred (sigmoid)`. Bei einem anderen Wert melden und den Tone-Mapper entsprechend anpassen.
3. Pro Bild `get_metadata` und `get_history` lesen.
4. Enthält die History mehr als die automatischen Einträge (Zusatz `_builtin_…` und Basismodule), ist das Bild schon bearbeitet. Dann zuerst `save_style` mit dem Namen `Backup | DATEINAME | JJJJ-MM-TT` ausführen. Frag danach einmal für die ganze Serie, ob du auf der Bearbeitung aufbauen oder neu beginnen sollst. `reset_history` nur nach einem Ja.

### 2. Ansehen und einordnen

Jedes Bild ohne `stack` mit etwa 1000 px rendern, dazu `image_stats`. Halte pro Bild fest: Motiv, Lichtstimmung, Hauptproblem, Look. Achte auf:

- ausgefressene Lichter, abgesoffene Schatten
- dunkle Ecken durch das Objektiv
- schiefen Horizont (bei jedem Bild mit Meer oder Ufer prüfen), Farbstich, Rauschen ab etwa ISO 1600
- **zu dunkle Motive:** Vordergrund, Gesichter, dunkle Felle und Fels müssen Zeichnung zeigen
- **grosser Kontrast innerhalb des Bildes:** heller Himmel oder Öffnung oben, dunkler Vordergrund unten

Bei `nur die besten`: Schärfe, Licht und Komposition beurteilen, bei fast gleichen Bildern das stärkste nehmen und mit `set_rating` 1 bis 5 Sterne vergeben. Nie `reject` setzen, ausser es wird verlangt.

### 3. Basis korrigieren

1. Gibt es laut `list_styles` (Filter `Basis`) einen eigenen Basis-Stil, wende ihn zuerst an. Er liefert Objektivkorrektur und Profil-Entrauschung.
2. `exposure`: das Hauptmotiv richtig belichten, nicht den Himmel. **Im Zweifel heller:** Die Bilder sollen aussehen wie von einem guten Fotografen, nicht gedrückt. Die mittlere Helligkeit allein genügt nicht, weil ein heller Himmel ein dunkles Motiv verdeckt. Jedes Bild ansehen.
3. **Zuerst über `exposure` aufhellen, nicht über `toneequal`.** Dunkle Motive vertragen 0.5 bis 1 EV mehr Belichtung; die Lichter fängt `sigmoid` ab (`contrast_skewness -0.3`, `display_black_target 0.05`, `middle_grey_contrast 1.65`). `toneequal` nur leicht: `deep_blacks 0.2`, `blacks 0.3`, `shadows 0.3`, `midtones 0.1`, `highlights -0.2`, `whites -0.3`. Starke Werte (etwa `shadows` ab 0.7 oder `whites` ab -0.8) erzeugen dunkle, verschmierte Höfe an Felskanten und Graten und machen Wände grau und flach.
4. **Oben zu hell, unten zu dunkel:** `graduatednd` (`density 1.0`, `hardness 0`, `rotation 0`, `offset 45`) und die Belichtung anheben. Reicht das nicht, `density` bis 2 und `hardness 40`, `offset 30`. Erst zuletzt `highlights`, `whites` und `speculars` in `toneequal` stärker senken und die Kanten prüfen. Die Wirkungsrichtung von `rotation` hängt von der Bildausrichtung ab, deshalb am Rendering prüfen. Ausgefressene Flächen bleiben weiss, das im Bericht sagen.
5. Objektivkorrektur und Entrauschung ohne Basis-Stil: `lens` und `denoiseprofile` direkt setzen (siehe Regeln). Bleiben Ecken dunkel, mit `crop` knapp wegschneiden.
6. **Rauschen richtet sich nach ISO und Aufhellung.** Auch ein ISO-100-Bild rauscht, wenn es um mehr als etwa 1 EV oder stark in den Schatten aufgehellt wird. Grundwert `overshooting 1.0`, ab ISO 800 `1.2`, ab ISO 3200 `1.6`. Nach starkem Aufhellen `strength 1.6`, `overshooting 3.0`, `shadows 1.3`, `sharpen` abschalten (`enabled: false`), `bilat` `detail` auf 0.1 und `deep_blacks` und `blacks` zurücknehmen.
7. Schärfen nur dezent (`sharpen` `amount 0.4`), ab ISO 1600 nicht.
8. **Schiefer Horizont: mit `ashift` begradigen.** `rotation` in Grad, positiv dreht gegen den Uhrzeigersinn (rechtes Ende zu tief: positiv, rechtes Ende zu hoch: negativ). Neigung am Meer- oder Uferhorizont messen, nicht an Berggraten oder schrägen Ufern. Über das MCP wird nicht automatisch beschnitten, deshalb `cropmode: ASHIFT_CROP_LARGEST` und `cl`, `cr`, `ct`, `cb` selbst berechnen: mit Bildbreite B, Höhe H und Winkel w ist `Bd = B·cos|w| + H·sin|w|`, `Hd = B·sin|w| + H·cos|w|`, `k = min(B/Bd, H/Hd)`, `fx = k·B/Bd`, `fy = k·H/Hd`, `cl = (1-fx)/2`, `cr = (1+fx)/2`, `ct = (1-fy)/2`, `cb = (1+fy)/2`. Danach am Rendering prüfen: Horizont waagrecht, keine leeren Ecken. Bei Gebäuden mit den Senkrechten gegenprüfen; stürzende Linien sind Perspektive und kein Fall für die Drehung.

Danach `get_history` aufrufen und die Anzahl Einträge als **N** merken. Das ist der gemeinsame Stand für alle Varianten.

### 4. Look anwenden

Die Werte unten sind Startwerte. Wende sie als `stack` mit `history_end: N` an, sieh das Ergebnis an und passe es an. Für dezent etwa 60 Prozent der Abweichung vom Standard verwenden, für kräftig etwa 130 Prozent.

### 5. Referenzbild abstimmen

Stimme bei einer Serie zuerst **ein** typisches Bild pro Lichtstimmung ab. Zeig Vorher und Nachher und warte auf Rückmeldung, wenn mehr als fünf Bilder folgen. Übertrage danach nur die Look-Module auf die anderen Bilder. Belichtung, Tonwerte und Beschnitt bleiben pro Bild eigen.

### 6. Kontrollieren

Pro Bild höchstens drei Korrekturrunden, ausser der Benutzer verlangt an einem Bild mehr. Prüfe das gerenderte Bild und `image_stats`:

- **Rauschen in 100 % ansehen:** nach jedem Aufhellen in voller Auflösung exportieren (Arbeitsordner) und Ausschnitte aus dunklen Flächen prüfen, bevor das Bild abgegeben wird
- kein Motiv säuft ab, keine helle Fläche überstrahlt
- **nicht grau und flach:** aufgehellte Felsen, Moos und Wasser brauchen Struktur und Farbe. Bewährt bei trübem Licht: `colorequal` `sat_orange 1.2`, `sat_yellow 1.1`, `sat_green 1.0`, `bright_orange 1.1`; `colorbalancergb` `vibrance 0.3`, `brilliance_shadows 0.2`, `contrast 0.12`; `bilat` `detail 0.3`. Gras darf dabei nicht gelb kippen.
- `clip_hi` und `clip_lo` praktisch null, ausser bei Sonne, Spitzlichtern oder gewollter Silhouette
- Schnee, Wolken und weisse Wände sind hell und neutral, nicht grau oder gelb
- Hauttöne natürlich, Grün nicht giftig, Himmel ohne Abrisse
- keine Halos an Graten und Dachkanten
- Tiefe vorhanden, das Bild wirkt nicht flach
- Serie nebeneinander stimmig in Helligkeit und Farbtemperatur

Wirkt das Bild schlechter als die Basis, nimm den Look zurück.

**Rückmeldungen auf die ganze Serie anwenden.** Nennt der Benutzer Beispiele («z.B. 2798 oder 3692 sind dunkel»), alle Bilder auf dasselbe Problem prüfen, die betroffenen aufzählen und mit korrigieren.

**Feinschliff für ein einzelnes Bild:** etwas satterer Himmel (`bright_blue` 0.82 bis 0.9), bei Motiven im Vordergrund eine leichte Vignette (`brightness -0.18`, `scale 90`, `falloff_scale 80`, `autoratio true`) und höchstens ein knapper Beschnitt, der den Hintergrund als Ebene erhält.

### 7. Exportieren und berichten

1. Zielordner vorher anlegen, dann `export_images` mit `imgids`, `out_dir`, `format: jpeg`, `quality: 92`, `high_quality: true`. Für Web zusätzlich `width` und `height` 2400. Übersprungene Dateien aus `skipped_paths` nennen und nichts überschreiben: eine neue Fassung in den Unterordner `v2` oder mit Zusatz `_b` speichern. Nach dem Export prüfen, dass die Dateien vorhanden sind.
2. Fertige Bilder mit `set_color_label` grün markieren, Bilder mit offenem Problem gelb.
3. Bericht als Tabelle: Datei, Look, wichtigste Eingriffe, offene Punkte. Dazu der Exportordner und die Namen der Backups.
4. Gefällt ein Look, biete an, ihn mit `save_style` als `Eigen | Alpin` oder `Eigen | Urban` zu speichern. Der Stil übernimmt auch Belichtung und Beschnitt des Bildes, deshalb danach pro Bild nachregeln.

## Looks

Die Looks sind eigene Annäherungen an die Bildsprache der Vorbilder, keine Kopien ihrer Presets.

### `alpin`, Vorbild the-alpinists.ch

Für Berge, Seen, Küste, Wald, goldene und blaue Stunde.

**Merkmale:** kühle, blaugraue Schatten gegen warmes Streiflicht. Tiefe, aber gezeichnete Schatten. Himmel zurückhaltend und leicht entsättigt. Grün gedämpft und olivfarben, Orange und Gold dürfen leuchten. Dunst und Luftperspektive bleiben erhalten. Oft ein kleiner Mensch als Massstab.

| Modul | Startwerte |
|---|---|
| `sigmoid` | `middle_grey_contrast 1.7`, `contrast_skewness -0.1`, `display_black_target 0.1` |
| `colorequal` | `sat_orange 1.1`, `sat_yellow 0.95`, `sat_green 0.75`, `hue_green -10`, `bright_green 0.9`, `sat_cyan 1.1`, `sat_blue 1.15`, `hue_blue -5`, `bright_blue 0.88` |
| `colorbalancergb` | `shadows_C 0.03`, `shadows_H 240`, `midtones_C 0.008`, `midtones_H 240`, `highlights_C 0.008`, `highlights_H 75`, `contrast 0.12`, `vibrance 0.15` |
| `bilat` | `mode s_mode_local_laplacian`, `sigma_r 0.5`, `sigma_s 0.5`, `detail 0.3`, `midtone 0.5` |

**Anpassen:**
- Goldene Stunde: Lichter nicht neutralisieren. Ist das Licht schon warm, `highlights_C` bei 0.008 lassen, sonst bis 0.02. Zu viel macht auch den Himmel beige.
- Kräftig blauer Mittagshimmel: `sat_blue` und `sat_cyan` auf 0.85 bis 0.95 senken.
- Blaue Stunde: dunkel lassen, `highlights_C` auf 0.005, `sat_blue` auf 1.0.
- Bedeckt oder Nebel: kein `bilat`, Kontrast tiefer, warme Lichter fast weglassen.
- Störender Dunst: `hazeremoval` mit `strength` 0.1 bis 0.2. Stimmungsnebel nie entfernen.
- Schnee: heller belichten und `highlights_C` höchstens 0.008.

### `urban`, Vorbild nicorauchenwald.com

Für Menschen, Stadt, Architektur, Autos, Sport, Details.

**Merkmale:** dunkel, filmisch, matt. Wenige, gedämpfte Farben: Petrol, Steingrau, Beige, Sand. Schwarz leicht angehoben, Lichter weich, Hauttöne warm und natürlich.

| Modul | Startwerte |
|---|---|
| `exposure` | etwa 0.3 bis 0.4 EV dunkler als bei `alpin` |
| `sigmoid` | `middle_grey_contrast 1.7`, `contrast_skewness -0.15`, `display_black_target 0.55` |
| `colorequal` | `sat_red 0.9`, `sat_orange 0.92`, `sat_yellow 0.72`, `hue_yellow -8`, `sat_green 0.6`, `hue_green -22`, `bright_green 0.9`, `sat_cyan 0.75`, `sat_blue 0.75`, `hue_blue -12`, `bright_blue 0.88`, `sat_lavender 0.6`, `sat_magenta 0.7` |
| `colorbalancergb` | `shadows_C 0.03`, `shadows_H 215`, `midtones_C 0.01`, `midtones_H 215`, `highlights_C 0.012`, `highlights_H 80`, `saturation_highlights -0.05`, `contrast 0.1` |

**Anpassen:**
- Menschen: `sat_orange` nicht unter 0.9, `midtones_C` auf 0 bis 0.004 senken, damit die Haut nicht grünlich wird, kein `bilat` im Gesicht.
- Weisse Architektur: `highlights_C` höchstens 0.01, `display_black_target` 0.2.
- Wärmer und sandiger statt Petrol: `shadows_C 0.004`, `shadows_H 70`, `midtones_C 0.004`, `midtones_H 65`, `highlights_C 0.028`, `sat_blue 0.6`, `sat_cyan 0.6`.
- Grauer Himmel: `highlights_C` senken, sonst wirkt er schmutzig gelb.

### Looks nach eigenen Vorlagen (Island-Reise)

Abgeleitet aus in Lightroom bearbeiteten Fotos im Ordner `~/Downloads/Island JTC Tour August`. Ist der Ordner vorhanden, zum Vergleich ein bis zwei passende Bilder daraus ansehen, nur lesen. Die Werte wurden je an einem RAW nachgebaut und danach an 20 Bildern auf eine alltagstaugliche Stärke zurückgenommen. Kommt ein Motiv der Vorlage sehr nahe (trübes Licht, Gletscher, Eis mit roten Jacken), darf der Look kräftiger sein. Bei sonnigem Gras und blauem Himmel besonders auf senfgelbes Grün und übersättigtes Blau achten. `exposure` ist pro Bild neu zu bestimmen; die Zahl nennt nur den Testwert. Dazu kommen wie üblich `denoiseprofile`, `lens`, `sharpen` und `bilat` (`detail 0.3`).

**`herbst`** – goldenes Moos, Rost und Ocker, gedämpftes Blau, tiefe Schwarztöne, heller cremiger Himmel. Für Moos, Schluchten, Wanderer in kräftigen Jacken, trübes Licht.

| Modul | Werte |
|---|---|
| `exposure` | Test 1.05 |
| `sigmoid` | `middle_grey_contrast 1.82`, `contrast_skewness -0.15`, `display_black_target 0.02` |
| `colorequal` | `sat_green 0.9`, `hue_green -22`, `bright_green 0.95`, `sat_yellow 1.05`, `hue_yellow -8`, `sat_orange 1.25`, `sat_red 1.15`, `sat_blue 0.82`, `sat_cyan 0.85` |
| `colorbalancergb` | `shadows_C 0.014`, `shadows_H 220`, `midtones_C 0.012`, `midtones_H 58`, `highlights_C 0.01`, `highlights_H 70`, `contrast 0.15`, `vibrance 0.15` |

**`petrol`** – kühle blaugrüne Schatten und Mitten, wenig übrige Farbe, filmisch. Für Gletscher, Küste, Nebel, Regen.

| Modul | Werte |
|---|---|
| `exposure` | Test 1.05 |
| `sigmoid` | `middle_grey_contrast 1.95`, `contrast_skewness -0.1`, `display_black_target 0.15` |
| `colorequal` | `sat_green 0.65`, `sat_yellow 0.75`, `sat_orange 0.9`, `sat_red 0.95`, `sat_blue 0.82`, `hue_blue -18`, `sat_cyan 0.95` |
| `colorbalancergb` | `shadows_C 0.028`, `shadows_H 215`, `midtones_C 0.008`, `midtones_H 215`, `highlights_C 0.008`, `highlights_H 200`, `contrast 0.18` |

**`goldlicht`** – pfirsich- bis orangefarbene Lichter im Dunst gegen fast schwarzen, leicht violettblauen Vordergrund. Nur bei tiefer Sonne.

| Modul | Werte |
|---|---|
| `exposure` | Test 1.4 |
| `sigmoid` | `middle_grey_contrast 1.85`, `contrast_skewness -0.2`, `display_black_target 0.02` |
| `colorequal` | `sat_orange 1.35`, `sat_yellow 1.15`, `hue_yellow -15`, `sat_red 1.2`, `sat_blue 0.9` |
| `colorbalancergb` | `shadows_C 0.022`, `shadows_H 260`, `midtones_C 0.028`, `midtones_H 50`, `highlights_C 0.06`, `highlights_H 62`, `contrast 0.18`, `vibrance 0.2` |

**`klar`** – hell und luftig, neutrales Weiss, türkises Eis und Wasser, kräftiges Rot und Orange. Für Eis, Kajak, Menschen auf hellem Grund.

| Modul | Werte |
|---|---|
| `exposure` | Test 1.85 |
| `sigmoid` | `middle_grey_contrast 1.7`, `contrast_skewness -0.2`, `display_black_target 0.08` |
| `colorequal` | `sat_cyan 1.25`, `bright_cyan 1.05`, `sat_blue 1.05`, `hue_blue -8`, `sat_red 1.4`, `sat_orange 1.3`, `sat_green 0.7` |
| `colorbalancergb` | `shadows_C 0.018`, `shadows_H 220`, `midtones_C 0.008`, `midtones_H 220`, `highlights_C 0.006`, `highlights_H 220`, `contrast 0.12`, `vibrance 0.18` |

### `sw`

Nur bei starken Formen, Schnee, Gewitter oder auf Wunsch. Erst die Basis, dann `monochrome` mit `a 0`, `b 0`, `size 2`, `highlights 0.2` und `sigmoid` mit `middle_grey_contrast` 1.7 bis 1.9. Schnee hell mit Zeichnung, Himmel dunkel. `colorequal` und Farbtönung weglassen.

### `auto`

Landschaft und Natur: `alpin`. Menschen, Stadt, Technik: `urban`. Mischserie: ein Look für die ganze Serie, nach dem häufigsten Motiv. `sw` nie automatisch, höchstens vorschlagen. `herbst`, `petrol`, `goldlicht` und `klar` nur auf Wunsch oder als Vorschlag mit einem Vergleichsbild.

### Referenzbilder

Nennt der Benutzer ein Vorbild, dessen Website **und** Social-Media-Profil (z.B. Instagram) ansehen, soweit ohne Anmeldung möglich. Bei Unsicherheit eines davon im Browser ansehen und nur Licht, Kontrast und Farbe vergleichen:

- Goldene Stunde: https://the-alpinists.ch/assets/images/aletsch-glacier-hiker-aerial-hd.jpg
- Herbst: https://the-alpinists.ch/assets/images/golden-larch-lake-reflection-hd.jpg
- Blaue Stunde: https://the-alpinists.ch/assets/images/ridge-hiker-fog-dusk-hd.jpg
- Küste, bedeckt: https://the-alpinists.ch/assets/images/sea-cliffs-atlantic.jpg
- Schwarzweiss: https://the-alpinists.ch/assets/images/ski-tourers-bw.jpg
- Urban: https://nicorauchenwald.com/collections/all

## Eigene oder gekaufte Presets

- `.dtstyle`: mit `import_style` laden, mit `apply_style` anwenden. Danach die Belichtung pro Bild prüfen.
- `.cube`: in darktable von Hand im Modul «3D-LUT» laden und als Stil speichern. Danach wie jeder Stil nutzbar.
- Lightroom-`.xmp` oder `.dng`: das MCP hat dafür keinen Import. Eine Umwandlung in `.cube` überträgt nur globale Farbe und Tonwerte.
- Hat der Benutzer ein Preset genannt, geht es den Startwerten oben vor.

## Beispiele

- `/raw-entwickeln Filmrolle Archiv, Look alpin`
- `/raw-entwickeln Ordner ~/Pictures/Lappland, nur die besten 20, dezent, Web-Export`
- `/raw-entwickeln IMG_2625.CR3, zeig mir alpin und urban im Vergleich`