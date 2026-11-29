# Architecture

*[Read this page in English](architecture.md)*

## Flux de données

```text
public sources ──► vigie-api (PC on the LAN) ──HTTP, every 60 s──► vigie-display (ESP32-P4)
 USGS, EMSC,        merges, deduplicates,      GET /v1/embedded/frame    decodes, keeps the
 GDACS, NOAA,       computes the frame          text frame + CRC32        active zone, paints
 Open-Meteo…                                                              the LVGL screen
```

L'écran ne parle jamais directement aux sources de données : elles sont nombreuses, changent de format, et
certaines répondent avec des mégaoctets de JSON. L'API les transforme en une seule trame de quelques kilooctets
que le P4 décode sans allouer de mémoire. Contrat : [api-frame.fr.md](api-frame.fr.md).

## Couches du firmware

| Couche | Fichiers | Dépend de | Testée par |
| :--- | :--- | :--- | :--- |
| Cœur | `firmware/core/vigie_model.*` : état du monde, géométrie, NMEA, décodeur de trame, CRC32, bloc NVS, décision d'alarme | C++17 seulement | `tools/test_vigie_model.cpp` |
| | `firmware/core/vigie_sea.*` : la mer d'un spot de surf, d'après les lignes `SEA` / `ACT` / `CRIT` de la trame : verdicts par activité et par heure, critères, marée, soleil, vigilance côtière, fraîcheur | le cœur | `tools/test_vigie_sea.cpp` (trame réelle d'exemple) |
| | `firmware/core/vigie_text.*` : tous les textes à l'écran (anglais, français), nombres, dates, projection de la carte, icônes, les phrases de la mer | le cœur | `tools/test_vigie_text.cpp` |
| | `firmware/core/vigie_api_client.*` : adresse, contrôles de la réponse HTTP, état du lien | le cœur | `tools/test_vigie_api_client.cpp` (trame réelle d'exemple) |
| Affichage | `firmware/display/vigie_screen.*` : l'écran LVGL (la page du monde et la page mer, ADR 0004), construit une fois en C++, redessiné avec des écritures qui comparent d'abord ; disposition dessinée pour 1024×600 puis mise à l'échelle par carte | le cœur, LVGL, polices et images d'ESPHome | compilé par ESPHome ; dessiné hors de l'appareil (`vigie-render.yaml`) |
| | `firmware/display/panel_power.*`, `c6_link.*`, `board_7b_version.h` : outils propres aux cartes | ESP-IDF, ESPHome | compilés ; essayés sur les cartes dans le projet Tab5 |
| Paquets | `firmware/packages/*.yaml` : cartes (`board-<board>` : matériel) et leur géométrie (`layout-<board>` : écran, dalle, rotation, carte, polices), écran (polices, image, LVGL), rafraîchissement (chaque seconde), client de l'API (HTTP tous les `vigie_api_interval`) | ESPHome | `esphome compile` de chaque carte dans la CI |

`tests/test_firmware.py` tient ces frontières : les fichiers du cœur n'incluent que la bibliothèque standard et
eux-mêmes, chaque fichier C++ est listé dans un `includes:`, chaque icône MDI est dans une police, et l'affichage
ne parle jamais à Home Assistant.

## Cartes et dispositions

Un seul firmware, un seul paquet de carte choisi à la compilation (`vigie_board`). Le paquet de la carte contient
le matériel (broches, lien Wi-Fi, modèle de dalle, rétroéclairage, séquence de démarrage) et inclut son paquet de
disposition, qui ne contient que des tailles : l'écran en paysage que dessine LVGL, la dalle telle que son pilote
la voit, la rotation entre les deux, la taille de la carte, les tailles de police et une échelle de disposition.
Le paquet de l'écran passe les tailles au C++ sous forme d'options de compilation et choisit l'image de carte de
cette taille.

`vigie_screen.cpp` est dessiné une fois, pour 1024×600. Sur une autre carte, chaque longueur est multipliée par
l'échelle de la disposition, et ce qui touche un bord droit ou bas est placé depuis ce bord, si bien que la carte
(une projection fixe en 2,5 : 1) et le panneau météo se partagent ce qui reste. Des `static_assert` arrêtent une
disposition dont les lignes d'alerte ou les prévisions déborderaient. Détails : [ADR 0003](decisions/0003-one-layout-scaled-per-board.md) (en anglais).

| Carte | Écran | Échelle | Carte du monde | Rotation |
| :--- | :--- | :--- | :--- | :--- |
| Waveshare 7B | 1024×600 | 100 % | 664×266 | 0 |
| M5Stack Tab5 | 1280×720 | 120 % | 800×320 | 270 (dalle en portrait) |

`vigie-render.yaml` construit le même écran pour la plateforme `host` d'ESPHome, avec un affichage en mémoire et
une trame lue dans un fichier : la CI dessine chaque carte et chaque langue
(`.github/workflows/render.yml`), ce qui montre une disposition sans flasher de carte.

## Robustesse

- Une réponse n'est acceptée que si elle est complète : HTTP 200, plus petite que le tampon de réception,
  terminée par `END|<CRC32>` et avec un CRC qui correspond. Sinon l'écran garde les données précédentes et la
  barre d'état dit leur âge.
- La zone que l'utilisateur regarde survit à chaque rafraîchissement (retrouvée par son identifiant).
- L'heure vient de SNTP ; tant qu'elle n'est pas réglée, de l'heure du serveur de la dernière trame.
- Les valeurs inconnues (pas de météo pour une zone, probabilité de pluie ou qualité de l'air inconnues) sont
  cachées.

## Pas encore fait

Voir [roadmap.fr.md](roadmap.fr.md) : détail d'un danger et écran d'alarme avec son, cache NVS au démarrage,
réglages sur l'appareil, récepteur GPS, firmware publié et installateur web.
