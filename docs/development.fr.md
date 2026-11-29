# Développement

*[Read this page in English](development.md)*

## Tests sur un PC

```bash
pip install -r requirements-dev.txt
python -m pytest
```

`tests/test_firmware.py` vérifie les règles du dépôt, puis compile et lance les tests C++ de `tools/` contre
`firmware/core/`. Il lui faut un compilateur C++ sur l'hôte : g++ ou clang++, ou sous Windows
`pip install ziglang` (utilisé par `python -m ziglang c++`). Sans compilateur, les tests C++ sont
signalés comme sautés, jamais comme réussis. La CI les lance toujours avec g++.

Règles que les tests tiennent :

- `firmware/core/` est du C++17 pur : ni ESPHome, ni LVGL, aucune allocation. La nouvelle logique va là,
  avec un test dans `tools/test_*.cpp` (et sa ligne dans `CPP_TESTS` de `tests/test_firmware.py`).
- Un `#include "x.h"` local ne nomme jamais un dossier, et le nom d'un en-tête est unique dans `firmware/` :
  ESPHome copie à plat chaque fichier d'un `includes:` dans sa compilation.
- Chaque fichier C++ de `firmware/` est listé dans un `includes:` de `vigie.yaml` ou d'un paquet.
- Chaque icône MDI dessinée par le C++ est dans les `glyphs:` de sa police (`vigie-screen.yaml`), et
  chaque glyphe listé est dessiné : un glyphe manquant s'affiche vide, sans erreur de compilation.
- Le texte à l'écran passe par `firmware/core/vigie_text.*`, en anglais et en français.
- Aucun `api:` et aucun Home Assistant nulle part.
- Ne jamais afficher une valeur inventée : l'inconnu est caché.

## Carte du monde

`python tools/make_world_map.py` redessine un `firmware/images/world_map_<w>x<h>.png` par taille de carte d'une
disposition de carte (`board_map_width` / `board_map_height` de `firmware/packages/layout-*.yaml`), à partir des
données de Natural Earth et de la bande de latitudes de `firmware/core/vigie_text.h` ; `--check` (lancé par
pytest) échoue si une image manque, est périmée ou n'est utilisée par aucune carte.

## Ajouter une carte

1. `firmware/packages/layout-<board>.yaml` : la taille de l'écran en paysage, la taille de la dalle, la rotation
   LVGL entre les deux, l'échelle de la disposition (en pourcentage de la disposition 1024×600), une taille de
   carte en 2,5 : 1 et les tailles de police. `<board>` doit être un `device_type` que vigie-api accepte.
2. `firmware/packages/board-<board>.yaml` : le matériel, `packages: layout: !include layout-<board>.yaml`,
   `board_panel_off_mode` et `board_panel_dark_during_ota`, et les mêmes identifiants que les autres cartes
   (`panel`, `touch`, `backlight`, `ota_in_progress`, les scripts `panel_wake_up` et `panel_during_ota`).
3. `python tools/make_world_map.py`, puis `python -m pytest`.
4. Ajoutez la carte aux matrices de `.github/workflows/ci.yml` et `render.yml`, regardez son rendu, puis essayez-la
   sur la carte.

Les `static_assert` de `vigie_screen.cpp` refusent une disposition qui déborderait (ADR 0003).

## Rendu sans carte

`vigie-render.yaml` construit l'écran pour la plateforme `host` d'ESPHome (Linux ou macOS : la plateforme host
ne se construit pas sous Windows) et écrit la dalle en BMP :

```bash
esphome -s vigie_board tab5 -s vigie_language fr -s vigie_frame "$PWD/tests/fixtures/api_frame.txt" compile vigie-render.yaml
ESPHOME_SNAPSHOT_DIR="$PWD/render" "$(find .esphome/build/vigie-render -name program -type f | head -n 1)"
python tools/render_png.py render tab5
```

La CI fait la même chose pour chaque carte et chaque langue, avec une trame réelle de l'API publique
(`.github/workflows/render.yml`, artefacts `render-<board>-<language>`) ; les captures de `docs/images/` et du site
viennent de là. Avec la trame d'exemple, les âges se lisent en jours : ses dangers ont l'âge de la capture.

Ce que le programme dessine se lit dans son environnement, pour qu'une seule compilation donne toutes les images :

| Variable | Sens |
| :--- | :--- |
| `VIGIE_RENDER_FRAME` | Trame à montrer (par défaut : la substitution `vigie_frame`) |
| `VIGIE_RENDER_CLOCK` | Secondes d'époque UTC à utiliser à la place de l'horloge de la machine |
| `VIGIE_RENDER_PAGE` | `sea` pour la page mer (par défaut : la page du monde) |
| `VIGIE_RENDER_DETAIL` | Activité dont le détail est ouvert : 0 surf, 1 kite, 2 bateau, 3 pêche du bord |
| `VIGIE_RENDER_SUFFIX` | Ajouté au nom de l'image, avant `.bmp` |

La mer d'une trame d'exemple est un jour figé (générée à 1794133609) : sa fraîcheur est jugée par rapport à
`VIGIE_RENDER_CLOCK`, que `render.yml` règle 2 minutes (fraîche), 20 minutes (vieille de quelques minutes) et
environ 6 heures (trop ancienne) après. La page mer est dessinée à partir de `tests/fixtures/api_frame_activities.txt`
et, pour le bandeau, de `api_frame_activities_warning.txt`. Les images se nomment
`vigie-<board>-<language>[-world-with-sea|-sea|-sea-detail-surf|-sea-detail-kite|-sea-warning|-sea-stale|-sea-expired].png`.
Le toucher et le balayage ne sont pas exercés : le rendu appelle `vigie_screen_show_page()` et
`vigie_screen_open_detail()`, qu'un toucher appelle aussi.

## Firmware

ESPHome 2026.9.1 ou plus récent. Sous Windows, lancez ESPHome depuis PowerShell (pas depuis Git Bash).

```bash
esphome -s vigie_board tab5 -s vigie_api_url http://<api-host>:8080 -s vigie_signing_key <key.pem> config vigie.yaml
esphome -s vigie_board tab5 -s vigie_api_url http://<api-host>:8080 -s vigie_signing_key <key.pem> compile vigie.yaml
```

`vigie_board` : `waveshare-7b` (par défaut) ou `tab5`. Le nom de l'appareil est `vigie` pour toutes les cartes :
son dossier de compilation est partagé, donc une compilation pour une autre carte remplace la précédente.

La clé de signature (RSA 3072) reste hors de git. Un appareil qui fait tourner un firmware signé avec la clé A
n'accepte par le réseau qu'une mise à jour signée avec la clé A ; avec une autre clé, flashez par USB.

Premier flash par USB, puis le Wi-Fi avec Improv (ESPHome Web) ou le point d'accès `Vigie setup`.
Mises à jour suivantes par le réseau : `esphome … upload --device <ip> vigie.yaml`.
Journal : `esphome … logs --device <COM port> vigie.yaml` (USB ; le firmware n'a pas d'API réseau).

## Rafraîchir la trame d'exemple de l'API

Quand le contrat de la trame change dans vigie-api, capturez une nouvelle trame réelle depuis ce dépôt :

```bash
python tools/capture_frame.py <path to this repo>/tests/fixtures/api_frame.txt
```

puis lancez les tests ici. La deuxième trame d'exemple, `tests/fixtures/api_frame_activities.txt`, est une trame
avec le bloc des activités d'un spot de surf (`SEA`, `ACT`, `CRIT`). Capturez-la de la même façon, avec un
spot de `GET /v1/surf/spots` et une position : `--device-type tab5 --lat <lat> --lon <lon> --marine
--spot <spot id>` (ce sont toutes des options de `capture_frame.py`). Les fichiers sont comparés octet par
octet, avec leurs fins de ligne LF (`.gitattributes`).

## CI

`.github/workflows/ci.yml` : pytest avec g++ à chaque push et chaque pull request, et une compilation ESPHome de
chaque carte (version minimale tirée de `min_version:` de `vigie.yaml`, clé de signature jetable) quand le
firmware change. `.github/workflows/render.yml` : le rendu hors appareil de chaque carte et chaque langue.
`.github/workflows/pages.yml` : la page du projet (`site/`) sur GitHub Pages.
Vérifications requises sur `main` : `changes` et `tests`.
