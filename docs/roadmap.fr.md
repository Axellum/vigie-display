# Feuille de route

*[Read this page in English](roadmap.md)*

## Fait (0.1.0, pas encore publiée)

- Le firmware compile pour la Waveshare 7B avec ESPHome 2026.9.1 ; il a tourné sur la carte le 20/10/2026.
- Vraie récupération HTTP de la trame de l'API, contrôles stricts (statut, taille, ligne END, CRC32).
- Premier écran : barre d'état, carte du monde avec les dangers et les zones, les cinq alertes les plus graves,
  météo de la zone active (toucher pour changer de zone), anglais et français.
- Cœur C++ testé sur un PC et dans la CI.
- **M5Stack Tab5** (1280×720) : paquet de carte repris du projet Tab5, disposition mise à l'échelle depuis celle de
  la 7B (ADR 0003), compilé et dessiné dans la CI, tourne sur un Tab5 ST7121.
- Écran dessiné hors de l'appareil pour chaque carte et chaque langue (`vigie-render.yaml`).
- Page mer (surf, kite, bateau, pêche du bord, marée, soleil, vigilance côtière) avec le détail de chaque
  activité, sur le spot de surf de `vigie_spot` (ADR 0004) ; compilée et dessinée dans la CI, **pas encore essayée
  sur une carte**.
- Guide d'installation et page du projet (GitHub Pages).

## À venir

1. **Finir les essais du Tab5** : sur la ST7121 (28/10/2026), le flash, le Wi-Fi et les trames sont
   vérifiés ; il reste l'écran éteint puis rallumé et une mise à jour par Wi-Fi ; ensuite un appareil ST7123.
2. **Firmware publié et installateur web** : des compilations signées jointes à une version, installées depuis
   la page du projet par USB (ESP Web Tools), avec l'API publique par défaut. Demande une décision sur
   la clé de signature des compilations publiées.
3. **Détail d'un danger** : toucher une ligne d'alerte pour voir ses détails (coordonnées, profondeur, sources,
   distance en km et en milles marins, relèvement, estimation de l'arrivée d'un tsunami quand il y a lieu).
4. **Alarme** : réveiller l'écran et jouer un son pour un danger critique pas encore acquitté, avec un bouton
   d'acquittement (la logique de décision existe : `vigie_evaluate_alarm`).
5. **Cache au démarrage** : garder la dernière trame en NVS et la montrer avant que le réseau soit là
   (`vigie_nvs_pack` / `vigie_nvs_unpack` existent).
6. **Réglages sur l'appareil** : adresse de l'API, langue et position propre sans recompiler.
7. **Récepteur GPS** (UART P3 ou RS485, NMEA 0183) : l'analyseur existe (`vigie_parse_nmea`).
8. **Autres cartes** : un fichier de disposition et un fichier de carte chacune ([development.fr.md](development.fr.md)).
