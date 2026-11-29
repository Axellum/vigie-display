# La trame de l'API (côté écran)

*[Read this page in English](api-frame.md)*

Le contrat appartient à **vigie-api** : [`docs/embedded-frame.fr.md`](https://github.com/Axellum/vigie-api/blob/main/docs/embedded-frame.fr.md) du dépôt vigie-api est la source unique (chaque
type de ligne, chaque colonne, les unités). Cette page dit seulement comment l'écran s'en sert.

- Requête : `GET <vigie_api_url>/v1/embedded/frame?device_type=<vigie_board>` (plus
  `&lat=…&lon=…&marine=1` une fois qu'un point GPS existe), tous les `vigie_api_interval`.
- Lignes `HEAD`, `ZONE`, `RAIN5M`, `DAY`, `HAZ`, puis `END|<CRC32>` : CRC32 IEEE 802.3, 8 chiffres hexadécimaux,
  de tous les octets qui précèdent la ligne `END|`. L'écran refuse une réponse sans cette ligne, avec un CRC faux,
  avec un statut autre que 200, ou qui a rempli son tampon (`vigie_api_max_bytes`).
- Un champ vide = inconnu, et il reste inconnu à l'écran (`kVigieUnknown`, `kVigieUnknownCode`,
  `kVigieUnknownPct` dans `vigie_model.h`) ; il n'est jamais transformé en 0 :
  - une `ZONE` sans colonnes météo affiche « Pas de données météo » ;
  - une seule valeur inconnue (rafales, qualité de l'air, pluie dans l'heure, probabilité de pluie d'un jour…)
    cache sa ligne ; une température de prévision inconnue s'affiche « – » ;
  - une gravité vide dans `HEAD` veut dire qu'aucune source de dangers n'a répondu : le panneau des alertes dit
    « Sources d'alertes injoignables » et ses comptes affichent « – », jamais « Aucune alerte en cours » ;
  - une zone sans décalage UTC (la zone GPS quand aucun fournisseur n'a répondu) affiche l'heure en UTC
    et sa date le dit.
- `HEAD` compte tous les dangers en cours ; l'écran montre ces comptes, pas le nombre de lignes `HAZ`.
  Le champ 3 de `HEAD` est réservé et n'est pas lu.
- Les libellés `DAY` sont des dates ISO (`2026-10-20`) ; l'écran les transforme en noms de jours dans sa langue.
- Au plus 10 zones et 30 dangers sont gardés (`kVigieMaxZones`, `kVigieMaxHazards`), les plus graves d'abord.
- Une ligne dont l'écran ne connaît pas l'étiquette est sautée, et le CRC la couvre toujours. C'est ainsi que
  vigie-api peut ajouter des lignes sans casser un écran qui n'est pas encore à jour.

## La mer d'un spot de surf : `SEA`, `ACT`, `CRIT`

Pour une requête avec `&spot=<id>` (un spot de surf), vigie-api ajoute des lignes `SEA`, `ACT` et `CRIT` après
les lignes `HAZ` : la mer du spot (marées, soleil, la vigilance côtière la plus forte) et, pour chaque
activité (surf, kite, bateau, pêche du bord), un verdict, ses 24 notes horaires et les critères derrière. Leurs colonnes sont dans le
[`docs/embedded-frame.fr.md`](https://github.com/Axellum/vigie-api/blob/main/docs/embedded-frame.fr.md) de vigie-api.

`firmware/core/vigie_sea.*` les décode en un `VigieSea`, séparé de l'état du monde (celui-ci
est sauvegardé en NVS, la mer non). Les règles qu'il suit :

- `vigie_update_sea()` ne remplace la mer qu'avec une bonne trame qui porte le bloc. Une bonne trame sans lui
  (aucun spot demandé, ou la houle n'a pas pu être lue) est **inconnue, pas « rien à faire »** : la mer
  précédente reste et vieillit. `vigie_sea_freshness()` dit son âge : fraîche, vieillie
  (l'API sert la dernière réponse d'un fournisseur, ou les données ont plus de 10 minutes : l'écran dit
  leur âge), périmée (plus de 6 heures, ou les 24 heures des bandes sont écoulées : les verdicts ne sont
  pas montrés).
- Un champ vide reste inconnu. Des vigilances côtières qui n'ont pas pu être lues ne sont **pas** « aucune vigilance »
  (`vigie_format_warning()` dit qu'elles sont indisponibles) ; un niveau de vigilance que le firmware ne connaît pas
  compte aussi comme illisible.
- Une ligne `CRIT` appartient à la ligne `ACT` juste au-dessus, pour la même activité. Un nom ou un état
  que le firmware ne connaît pas n'est pas montré : `vigie_criterion_state_text()` n'a un texte que pour les
  couples du tableau de vocabulaire du contrat, et `tools/test_vocabulary.h` en garde une copie
  que les tests comparent au décodeur et aux textes.
- Les heures sont en UTC ; la trame n'a pas de décalage UTC pour le spot, donc l'écran utilise le décalage de la
  zone qu'il montre. Chaque verdict est une règle de Vigie, pas une règle officielle, et ne sert pas à la sécurité
  (`SEA_RULES_NOTICE`) ; le coefficient de marée est une estimation de Vigie, pas celui du SHOM.
- `vigie_build_frame_url()` prend un identifiant de spot facultatif et ajoute `&spot=<id>` ; un identifiant vide ou
  invalide (`vigie_spot_id_valid()` : a-z, 0-9, `-`, `_`) est laissé de côté, pour qu'une faute de frappe ne puisse
  pas arrêter la météo.

Le firmware demande le spot de la substitution `vigie_spot` (vide par défaut : pas de page mer) et
l'écran montre la mer sur sa deuxième page ([ADR 0004](decisions/0004-sea-page.md) (en anglais)). Un spot auquel l'API
répond 404 ou 422 n'est plus demandé jusqu'au prochain démarrage (`vigie_note_spot_status()`), pour que
la météo continue d'arriver. `vigie_sea_hour_index()`, `vigie_tide_height_at()` et
`vigie_sea_coefficient_for()` donnent à l'écran la barre horaire du moment, la hauteur de l'eau à une
heure donnée (un demi-cosinus entre les extrêmes, rien en dehors) et le coefficient de la prochaine
pleine mer.

## Trames d'exemple

- `tests/fixtures/api_frame.txt` est une trame réelle capturée sur vigie-api (son `tools/capture_frame.py`) ;
  `tools/test_vigie_api_client.cpp` la décode.
- `tests/fixtures/api_frame_activities.txt` est une trame réelle avec le bloc ci-dessus, capturée pour un
  spot de la côte des Landes. `tools/test_vigie_sea.cpp` la décode valeur par valeur ;
  `tools/test_vigie_api_client.cpp` vérifie que l'écran l'accepte, que retirer le bloc et
  signer de nouveau la trame donne le même monde décodé, et qu'altérer un octet du bloc est
  toujours refusé par le CRC. `tools/test_vigie_model.cpp` vérifie la même chose avec de petites trames et une
  étiquette inconnue.
- `tests/fixtures/api_frame_activities_warning.txt` est la trame précédente avec une vigilance côtière orange sur sa ligne `SEA`,
  signée de nouveau, pour que la CI dessine le bandeau. Ses activités sont celles de la trame
  ordinaire, pas ce que l'API répondrait sous une vigilance : elle teste l'écran, pas les
  règles. `tests/test_firmware.py` vérifie que rien d'autre ne diffère.

Rafraîchissez les deux premières trames quand le contrat change ([`docs/development.fr.md`](development.fr.md)).
