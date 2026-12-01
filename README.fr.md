<img src="site/favicon.svg" alt="" width="72" height="72">

# Vigie display

*[Read this document in English](README.md)*

> **Mis de côté depuis novembre 2026.** L'écran de Vigie est maintenant [Meridien](https://github.com/Axellum/meridien),
> un firmware ESP-IDF natif (début de projet) pour la Waveshare 7B et le M5Stack Tab5, qui lit l'API Vigie. Ce
> code reste ici tel quel ; il n'est plus développé.

Les dangers du monde et la météo locale sur un écran tactile ESP32-P4, sans Home Assistant.

**[Page du projet](https://axellum.github.io/vigie-display/)** ·
**[Installation](docs/installation.fr.md)** · [Matériel](docs/hardware.fr.md) ·
[vigie-api](https://github.com/Axellum/vigie-api) · [Vigie sur le web](https://vigie.auxfilsdesidees.fr)

![Vigie sur le M5Stack Tab5 (1280×720), dessiné par le firmware](docs/images/vigie-tab5-fr.png)

Vigie est un projet personnel, sans but commercial, en deux parties :

- **vigie-api** : un service Python qui rassemble les séismes, les tsunamis, les volcans, les cyclones, les
  inondations, les feux de forêt, la météo spatiale et les prévisions météo à partir de sources publiques, les
  fusionne et sert une trame texte compacte.
- **vigie-display** (ce dépôt) : un firmware ESPHome + LVGL qui va chercher cette trame par le réseau chaque
  minute et l'affiche.

Vigie ne remplace pas les vigilances officielles : suivez les consignes de vos autorités.

## Ce que l'écran montre

| Zone | Contenu |
| :--- | :--- |
| Barre d'état | Lien avec l'API (à jour, en attente, injoignable, avec l'âge des données), date et heure de la zone active |
| Carte du monde | Les dangers en cours (couleur du point = gravité : rouge, orange, jaune, vert) et les zones surveillées |
| Liste des alertes | Les cinq dangers les plus graves : type, magnitude quand elle existe, titre de la source, distance et direction depuis la zone active, âge |
| Panneau météo | Zone active : météo du moment, vent, rafales, humidité, pluie dans l'heure, qualité de l'air, vagues (zones côtières), prévisions sur cinq jours. Touchez-le pour passer à la zone suivante |

Les textes sont en anglais, ou en français avec `-s vigie_language fr`. Les valeurs que l'API ne connaît pas sont
laissées de côté, jamais inventées.

## Matériel

| Carte | Écran | `vigie_board` | État |
| :--- | :--- | :--- | :--- |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B | 7", 1024×600 | `waveshare-7b` (par défaut) | ✅ Essayé sur la carte |
| M5Stack Tab5 (ST7123, ST7121, ILI9881C) | 5", 1280×720 | `tab5` | ✅ Tourne sur un Tab5 ST7121 ; ST7123 et ILI9881C compilés |

| Waveshare 7B, 1024×600 | M5Stack Tab5, 1280×720 |
| :---: | :---: |
| ![Vigie sur la Waveshare 7B, en français](docs/images/vigie-waveshare-7b-fr.png) | ![Vigie sur le M5Stack Tab5, en français](docs/images/vigie-tab5-fr.png) |

Captures dessinées par le firmware lui-même, dans la CI (`vigie-render.yaml`), avec une trame réelle de l'API
publique. Notes sur les cartes : [docs/hardware.fr.md](docs/hardware.fr.md).

Avec un spot de surf (`vigie_spot`), l'écran a une deuxième page, la mer : pour le surf, le kite, le bateau et la
pêche du bord, un verdict, le meilleur créneau et les heures des 24 prochaines, la marée, le soleil et la
vigilance côtière. Touchez la pastille de la barre de titre ou balayez pour changer de page ; touchez une activité
pour voir les critères derrière son verdict. Les verdicts suivent les règles propres à Vigie, pas des règles
officielles, et ne servent pas à la sécurité ([ADR 0004](docs/decisions/0004-sea-page.md) (en anglais)).

## Installer

Pas à pas, à partir d'une carte neuve : **[docs/installation.fr.md](docs/installation.fr.md)**. En bref, avec
ESPHome 2026.9.1 ou plus récent et une clé de signature RSA 3072 (`openssl genrsa -out vigie_signing_key.pem 3072` ;
`*.pem` est ignoré par git, gardez-la en lieu sûr : chaque mise à jour ultérieure doit être signée avec la même clé) :

```bash
esphome -s vigie_board tab5 -s vigie_api_url https://vigie.auxfilsdesidees.fr -s vigie_signing_key vigie_signing_key.pem run vigie.yaml
```

| Substitution | Valeur par défaut | Sens |
| :--- | :--- | :--- |
| `vigie_board` | `waveshare-7b` | Carte : `waveshare-7b` ou `tab5` (`firmware/packages/board-<name>.yaml`) |
| `vigie_api_url` | `http://vigie-api.local:8080` | Adresse de base de vigie-api : l'API publique, `https://vigie.auxfilsdesidees.fr`, ou la vôtre |
| `vigie_api_interval` | `60s` | Période de rafraîchissement |
| `vigie_language` | `en` | Langue de l'écran : `en` ou `fr` |
| `vigie_spot` | vide | Spot de surf de la page mer (son identifiant dans vigie-api) ; vide : pas de page mer |
| `vigie_signing_key` | `vigie_signing_key.pem` | Clé de signature du firmware |
| `vigie_version` | `0.1.0-dev` | Version du firmware (l'étiquette de la version) |
| `board_tab5_panel`, `board_tab5_touch`, `board_tab5_touch_interval` | ST7123 | Révision du Tab5 ([matériel](docs/hardware.fr.md#révisions)) |
| `board_rotation` | `0` (7B), `270` (Tab5) | `180` pour une 7B montée à l'envers |

Les identifiants Wi-Fi ne sont pas dans la configuration : donnez-les après le premier flash avec Improv
(USB, par exemple [ESPHome Web](https://web.esphome.io)) ou par le point d'accès `Vigie setup`.

## Organisation du dépôt

| Chemin | Contenu |
| :--- | :--- |
| `vigie.yaml` | Point d'entrée ESPHome |
| `vigie-render.yaml` | Le même écran, construit pour la plateforme `host` d'ESPHome : des captures sans carte |
| `firmware/core/` | C++ pur (ni ESPHome, ni LVGL), testé sur un PC : état du monde, décodage de la trame, textes et mise en forme, logique du client de l'API |
| `firmware/display/` | L'écran LVGL et les outils propres aux cartes (alimentation de la dalle, lien Wi-Fi du C6) |
| `firmware/packages/` | Les paquets ESPHome : cartes (`board-*`), leur géométrie d'écran (`layout-*`), écran, rafraîchissement, client de l'API |
| `firmware/fonts/`, `firmware/images/` | Les polices (licences dans `LICENSES.md`) et les cartes du monde, une par taille de carte |
| `tools/` | Tests C++, générateur de la carte du monde et ses données, convertisseur des captures |
| `tests/` | Garde-fous pytest et la trame d'exemple de l'API |
| `docs/` | Installation, matériel, architecture, contrat de la trame, développement, décisions |
| `site/` | La page du projet (GitHub Pages) |

## Licences et données

Code : MIT ([LICENSE](LICENSE)). Polices : voir [firmware/fonts/LICENSES.md](firmware/fonts/LICENSES.md) (en anglais).
Carte : Natural Earth (domaine public, [tools/data/SOURCES.md](tools/data/SOURCES.md) (en anglais)). Les données
de dangers et de météo viennent des sources listées par [vigie-api](https://github.com/Axellum/vigie-api/blob/main/README.fr.md#sources-de-données),
selon leurs propres conditions.
