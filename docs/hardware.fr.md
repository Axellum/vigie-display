# Matériel

*[Read this page in English](hardware.md)*

Vigie display tourne sur deux écrans tactiles ESP32-P4. Les deux utilisent un coprocesseur ESP32-C6 pour le Wi-Fi
(par SDIO) et une dalle MIPI-DSI. Choisissez-en un avec `vigie_board` :

| | Waveshare ESP32-P4-WIFI6-Touch-LCD-7B | M5Stack Tab5 |
| :--- | :--- | :--- |
| `vigie_board` | `waveshare-7b` (par défaut) | `tab5` |
| Écran | IPS 7", 1024×600, dalle en paysage | IPS 5", 1280×720, dalle en portrait tournée par LVGL (`rotation: 270`) |
| Disposition | celle de référence (échelle 100, carte 664×266) | 120 % (carte 800×320, panneau météo plus large) |
| ESP32-P4 | v3, 400 MHz, 32 Mo de flash | v1.3, 360 MHz, 16 Mo de flash |
| PSRAM | 32 Mo, hex, 200 MHz | 32 Mo, hex, 200 MHz |
| Toucher | GT911 | dans la puce de la dalle (ST7123 / ST7121) ou GT911 (ILI9881C) |
| Firmware Vigie (compilation de la CI, 28/10/2026) | 2,0 Mo (12 % de sa partition d'application), RAM 25,5 % | 2,2 Mo (27 % de sa partition d'application), RAM 29,9 % |
| État | ✅ essayé sur la carte (20/10/2026) | ✅ tourne sur un Tab5 ST7121 (28/10/2026 : Wi-Fi, trame de l'API publique en HTTPS) ; ST7123 et ILI9881C compilés |

Paquets de cartes : `firmware/packages/board-<board>.yaml` (matériel) et
`firmware/packages/layout-<board>.yaml` (taille de l'écran, rotation, carte et polices). Les faits sur les deux
cartes viennent du projet [M5-Tab5-ESPHome-LVGL](https://github.com/Axellum/M5-Tab5-ESPHome-LVGL), où ils ont été
mesurés ou essayés sur de vraies cartes ; ne changez pas une broche, un reset ou un délai sans un nouvel essai sur
la carte.

Aucune des deux cartes ne demande de soudure ni de module à brancher : de l'USB-C pour l'alimentation et le premier
flash, du Wi-Fi pour la suite.

## Waveshare ESP32-P4-WIFI6-Touch-LCD-7B

Voir `docs/waveshare-7b.md` du projet Tab5 pour la description complète (en anglais).

| Élément | Détail |
| :--- | :--- |
| SoC | ESP32-P4 v3 à 400 MHz (`engineering_sample: false`), 32 Mo de flash, 32 Mo de PSRAM hex à 200 MHz |
| Écran | IPS 7" 1024×600, EK79007 en MIPI-DSI, reset GPIO33 (piloté par le modèle `mipi_dsi` d'ESPHome), alimentation du PHY LDO3 2,5 V |
| Rétroéclairage | LEDC sur GPIO32, inversé, 5 kHz ; variation analogique qui ne devient jamais tout à fait noire (d'où `panel_power.cpp`) |
| Toucher | GT911 sur l'I²C GPIO7/GPIO8, `reset_pin: GPIO23` obligatoire, X et Y en miroir |
| Wi-Fi | ESP32-C6 en SDIO (GPIO14-19, reset GPIO54), `active_high: true` |
| Audio (pas encore utilisé) | DAC ES8311 + amplificateur NS4150B (activation GPIO53) ; `volume_max: 75%` = 0 dB, 100 % sature (+32 dB) |
| Microphones (non utilisés) | ES7210, deux microphones |
| Connecteurs pour un GPS (pas encore utilisés) | embase UART P3 (GPIO4 RX / GPIO5 TX), bornier RS485 (GPIO26/27) |
| Batterie (non utilisée) | Li-ion 1S sur J4, tension sur GPIO20 par un pont diviseur 200k/100k ; support de la pile RTC : ML1220 rechargeable seulement, jamais une CR1220 |

### Pièges connus (déjà traités)

- **ESPHome 2026.9.0** plante au démarrage de l'affichage sur un P4 v3 : 2026.9.1 ou plus récent, vérifié à la
  compilation (`board_7b_version.h`).
- **Boucle de redémarrage du lien Wi-Fi** : après quelques redémarrages logiciels, le lien SDIO vers le C6 peut ne
  pas revenir ; un reset du CPU ne l'efface pas, un reset du CORE oui (`c6_link.cpp`, 20 redémarrages de suite sans
  échec).
- **Écran éteint** : le rétroéclairage seul laisse l'image visible ; la dalle reçoit un voile noir et les commandes
  DCS « display off » + « sleep in » (`panel_power.cpp`, mode 2), et reste sombre pendant une mise à jour du
  firmware (elle scintillait).
- **Orientation** : `board_rotation: 0` est l'orientation d'origine de la dalle (pas de rotation logicielle, 69 ms
  par image complète au lieu de 83 ms avec 180). Pour une carte montée à l'envers :
  `-s board_rotation 180`.

## M5Stack Tab5

| Élément | Détail |
| :--- | :--- |
| SoC | ESP32-P4 v1.3 à 360 MHz (400 MHz demande une puce v3), 16 Mo de flash, 32 Mo de PSRAM hex à 200 MHz |
| Écran | dalle IPS 5" 720×1280 en portrait en MIPI-DSI, montrée en paysage par LVGL (`rotation: 270`) ; reset par la broche 4 de l'expandeur d'E/S `pi4ioe1` ; alimentation du PHY LDO3 2,5 V |
| Expandeurs d'E/S | deux PI4IOE5V6408 sur l'I²C (0x43, 0x44) : reset de la dalle, reset du toucher, **alimentation de l'ESP32-C6** (0x44 broche 0), rails 5 V, chargeur |
| I²C | GPIO31 (SDA) / GPIO32 (SCL), 400 kHz |
| Rétroéclairage | LEDC sur GPIO22, 1 kHz |
| Toucher | interruption GPIO23, reset `pi4ioe1` broche 5 ; la puce dépend de la révision (plus bas) |
| Wi-Fi | ESP32-C6 en SDIO (GPIO8-13, reset GPIO15), `active_high: true` |
| Non utilisé par Vigie | DAC ES8388 et haut-parleur, microphones ES7210, IMU, RTC, batterie, caméra |

### Révisions

M5Stack a livré le Tab5 avec trois contrôleurs d'affichage. La puce est imprimée sur l'autocollant au dos, au-dessus
du logo Espressif (un appareil étiqueté « ST7123 » peut porter une ST7123 ou une ST7121 : essayez les deux).

| Puce d'affichage | Appareils fabriqués | Compiler avec | État |
| :--- | :--- | :--- | :--- |
| **ST7123** (affichage et toucher dans une seule puce) | 14/10/2025 → 28/04/2026 | par défaut | compilé ; réglages de la carte utilisés tous les jours dans le projet Tab5 |
| **ST7121** (affichage et toucher dans une seule puce) | à partir du 28/04/2026 | `-s board_tab5_panel M5STACK-TAB5-ST7121` | ✅ Vigie tourne sur l'une d'elles (28/10/2026) |
| **ILI9881C** + GT911 séparé | 09/05/2025 → 14/10/2025 | `-s board_tab5_panel M5STACK-TAB5 -s board_tab5_touch gt911 -s board_tab5_touch_interval never` | compile, jamais essayé |

### Pièges connus (déjà traités)

- **Écran noir après un redémarrage logiciel** : le reset de la dalle passe par l'expandeur PI4IOE5V6408, qui a
  besoin d'environ une seconde après le démarrage. Le paquet de la carte bloque 1 s à la priorité 700 de
  `on_boot`, avant le démarrage de l'affichage. Cela doit rester un `delay()` C bloquant : une action `delay:`
  d'ESPHome ne retient pas l'initialisation de l'affichage.
- **Pas de Wi-Fi du tout (`sdmmc_card_init failed`, `esp_wifi_init failed`)** : l'ESP32-C6 est alimenté par le
  second expandeur (0x44, broche 0). Son initialisation laisse la broche éteinte, donc le paquet de la carte
  contient un interrupteur `wifi_power`, `ALWAYS_ON` (trouvé le 28/10/2026 : la première compilation sans lui n'avait
  aucun réseau sur un Tab5 ST7121).
- **Lien Wi-Fi après un redémarrage** : même lien avec le C6 que sur la 7B, même reset du CORE (`c6_link.cpp`).
- **Wi-Fi gardé d'un autre firmware ESPHome** : sans réseau écrit dans le YAML, ESPHome garde les identifiants
  donnés par Improv ou par le point d'accès sous une clé fixe, donc un Tab5 qui faisait tourner un autre firmware
  de ce genre rejoint son réseau sans qu'on le lui demande.
- **Écran éteint** : voile noir seulement (`panel_power.cpp`, mode 0). Sur la ST7123 et la ST7121, le toucher vit
  dans la puce de la dalle : « sleep in » arrêterait probablement le toucher qui réveille l'écran.
- **Pas de miroir** : un miroir de l'affichage ou du toucher abîme l'image sur une ST7121 ; la rotation est faite
  par LVGL et les touchers la suivent.
