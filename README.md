# Kuromi Settings

![Kuromi](icon.png)

## Deutsch

Kuromi Settings zeigt dir für jedes Spiel die optimalen Grafik-
Einstellungen für deinen PC: Grafikkarte, CPU, Monitor-Auflösung und
Hz werden automatisch erkannt, du wählst Spiel, Auflösung
(1080p/1440p/4K) und Modus – und siehst alle Einstellungen sauber
auf Deutsch mit Menüpfad, groß den geschätzten FPS-Bereich und den
Vergleich für alle Auflösungen. Jede Einstellung kannst du ändern,
der geschätzte Bereich passt sich sofort an.

Modi: Mehr FPS ohne Bildgenerierung (niedrige Settings, hohe native
FPS), Hohe Qualität ohne Bildgenerierung (maximale Settings, Basis
min. 50, ca. 50–60 Render-FPS), Hohe Qualität mit
Bildgenerierung (konstantes Fundament ca. 50–60 Render-FPS, darauf
maximale Bildqualität, Bildgenerierung höchstens 2x) und Raytracing
(Fundament ca. 50–60 Render-FPS, maximale Settings darauf).

Eine startbare Windows-EXE ohne Installation, kein Admin. Tabs Suche
(alle Spiele, neueste + bestbewertet zuerst) und Bibliothek
(installierte Spiele). Datenbank mit 183 Grafikkarten, 189 CPUs und
558 Spielen, bei jedem Programmstart automatisch still im Hintergrund
aktualisiert – die Dateien in `data/` sind diese Online-Datenbank
(v1.0.0, Cover-URL für 555/558 Spiele, 92 Benchmark-Anker für 31 Spiele inkl. GameGPU (de.gamegpu.com, aktive Quellenlinks) + Notebookcheck, gegengeprüft, RTX 5070 bevorzugt; Presets als Fundament, bestes Preset für PC + Auflösung vorab ausgewählt). Cover kommen mehrstufig:
lokaler Cache, Datenbank, Steam, Wikipedia, optional eigene
RAWG-/SteamGridDB-/IGDB-Keys (nur lokal).

FPS-Limit = Monitor-Hz minus 6 (144 Hz → 138, G-Sync/FreeSync), Anisotrop immer 16x; Forza/Rennspiele leichter kalibriert, höhere Render-FPS wenn das Spiel leicht läuft.

Kontakt / Impressum: kuromi@mail.ch · github.com/kuromi-dev

## English

Kuromi Settings shows you the optimal graphics settings for every
game on your PC: GPU, CPU, monitor resolution and Hz are detected
automatically, you pick a game, resolution (1080p/1440p/4K) and mode
– and see all settings clearly with menu paths, the big estimated FPS
range and the comparison for all resolutions. Change any setting and
the estimated range updates right away.

Modes: More FPS without frame generation (low settings, high native
FPS), High quality without frame generation (maximum settings,
foundation min. 50, approx. 50–60 rendered FPS), High quality
with frame generation (constant foundation approx. 50–60 rendered
FPS, maximum image quality on top, frame generation at most 2x) and
Ray tracing (foundation approx. 50–60 rendered FPS, maximum settings
on top).

One runnable Windows EXE, no installation, no admin. Tabs Search
(all games, newest + best rated first) and Library (installed games).
Database with 183 GPUs, 189 CPUs and 558 games, automatically updated
silently in the background on every program start – the files in
`data/` are this online database (v1.0.0, cover URL for 555/558
games, 92 benchmark anchors for 31 games incl. GameGPU (de.gamegpu.com, active source links) + Notebookcheck, cross-checked, RTX 5070 preferred; presets as the foundation, best preset for your PC + resolution preselected). Covers resolve in stages: local cache, database, Steam,
Wikipedia, optional personal RAWG/SteamGridDB/IGDB keys (local only).

FPS limit = monitor Hz minus 6 (144 Hz → 138, G-Sync/FreeSync), anisotropic always 16x; Forza/racing calibrated lighter, higher rendered FPS when a game runs light.

Contact / imprint: kuromi@mail.ch · github.com/kuromi-dev

Merksatz: 45–50 Render-FPS = Minimum für 2x Bildgenerierung (Story direkt, kaum Bildfehler); 55–60 = Sweetspot für 3x/4x MFG, unter 55 entkoppelt MFG. Empfehlung bleibt max. 2x, MFG nur optional/manuell. / Rule of thumb: 45-50 rendered FPS = minimum for 2x frame generation; 55-60 = sweet spot for 3x/4x MFG, below 55 MFG decouples. Recommendation max. 2x.

Tool-Logik v1.11: echter Benchmark-Anker (PCGH/ComputerBase/TechPowerUp/Notebookcheck/GameGPU) -> GPU-Rohleistung als Prozent (RTX 4070=100 %, RTX 5070=116 %) -> Einzel-Regler-Kosten (Optimized Settings, Digital Foundry/Hardware Unboxed/PCGH) -> DLSS Quality 4K +40 % (Band +35 bis +45 %), 2x Frame Generation Faktor 1,70 (Band 1,65-1,75 statt 2,0). Ziel ca. ±3 FPS nur bei nahem Anker, sonst ehrlich ±5-10 FPS mit Konfidenz.
Tool logic v1.11: real benchmark anchor (PCGH/ComputerBase/TechPowerUp/Notebookcheck/GameGPU) -> raw GPU performance as a percentage (RTX 4070=100%, RTX 5070=116%) -> individual slider costs (optimized settings, Digital Foundry/Hardware Unboxed/PCGH) -> DLSS Quality 4K +40% (band +35 to +45%), 2x frame generation factor 1.70 (band 1.65-1.75 instead of 2.0). Target approx. ±3 FPS only for a close anchor, otherwise honestly ±5-10 FPS with confidence.

## v1.12 / DB v1.1.0
3 Tabellen: `data/tables.json` mit gpu_tier_index (183), game_anchors (97 Anker/35 Spiele), setting_weights. Smart Preset ab Hoch, kostenlose Regler Ultra bei 1,2 GB VRAM-Reserve, teure Regler senken, Puffer max. 5-8 %, DLSS Qualität 1,38 / Ausgewogen 1,55 / FG 2x 1,70, Konsistenz-Check vor PDF, Feedback „Echte FPS melden“ + QR nur lokal. / 3 tables in `data/tables.json`: gpu_tier_index (183), game_anchors (97 anchors/35 games), setting_weights. Smart Preset from High, free sliders Ultra with 1.2 GB VRAM headroom, lower expensive sliders, buffer max. 5-8%, DLSS Quality 1.38 / Balanced 1.55 / FG 2x 1.70, consistency check before PDF, “Report real FPS” feedback + QR local only.
Kontakt / Contact: kuromi@mail.ch
