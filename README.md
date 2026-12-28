# RAW entwickeln mit Claude und darktable

Ein Skill für Claude, der Canon-RAWs (CR3, CR2, CRAW) über den MCP-Server von
darktable entwickelt: von der Bestandsaufnahme bis zum fertigen JPEG.

## Was der Skill macht

- **Basis:** Belichtung pro Bild, Objektivkorrektur, Profil-Entrauschung,
  dezentes Schärfen
- **Schwierige Lichtsituationen:** dunkle Motive aufhellen, helle Himmel mit
  Verlaufsfilter dämpfen
- **Begradigen:** schiefe Horizonte korrigieren, inklusive passendem Beschnitt
- **Looks:** passend zum Motiv oder auf Wunsch
- **Kontrolle:** Prüfung auf Rauschen, Halos, ausgefressene Lichter und flache
  Tonwerte
- **Sorgfalt:** RAW-Dateien bleiben unverändert, vorhandene XMP-Dateien und
  Exporte werden geschützt

## Looks

| Look | Charakter | Passt zu |
|---|---|---|
| `alpin` | kühle Schatten, warmes Streiflicht | Berge, Seen, Küste |
| `urban` | dunkel, filmisch, matt | Menschen, Stadt, Architektur |
| `herbst` | goldenes Moos, Rost, tiefes Schwarz | Schluchten, trübes Licht |
| `petrol` | blaugrüne Schatten, wenig Farbe | Gletscher, Nebel, Regen |
| `goldlicht` | warmer Dunst, dunkler Vordergrund | tiefe Sonne |
| `klar` | hell und luftig, türkis und rot | Eis, Wasser, Menschen |
| `bergwald` | tiefes Petrol, blaugrüne Bäume, kühles Weiss | Wald, Bergstrassen, Schnee |
| `sw` | Schwarzweiss | starke Formen, Gewitter |

## Voraussetzungen

- Claude (Desktop-App oder Claude Code)
- darktable mit `darktable-mcp`. Getestet mit dem Nightly-Build 5.7.0+2770 auf
  macOS; das Paket von darktable 5.8.0 für macOS enthält den Server nicht.
- In der MCP-Konfiguration am besten `--conf write_sidecar_files=never` setzen

## Verwendung

    /raw-entwickeln Ordner ~/Pictures/Island, nur die besten 20
    /raw-entwickeln IMG_1234.CR3, Look petrol
    /raw-entwickeln IMG_1234.CR3, zeig mir alpin und urban im Vergleich

## Grenzen

- Stürzende Linien (Perspektive) korrigiert der Skill nicht.
- Vollständig ausgefressene Flächen lassen sich nicht zurückholen.
- Die Looks sind Startwerte und müssen pro Bild nachgeregelt werden.
- Die Looks sind eigene Annäherungen an Bildstile, keine Kopien fremder Presets.
