# Installation

*[Read this page in English](installation.md)*

D'une carte neuve à un écran Vigie : environ 30 minutes, dont l'essentiel pour la première compilation. Rien à
souder ; il vous faut un ordinateur, un câble USB-C qui transporte les données et un réseau Wi-Fi.

1. [Ce qu'il vous faut](#1-ce-quil-vous-faut)
2. [Choisir l'API](#2-choisir-lapi)
3. [Installer ESPHome](#3-installer-esphome)
4. [Créer la clé de signature](#4-créer-la-clé-de-signature)
5. [Compiler](#5-compiler)
6. [Premier flash par USB](#6-premier-flash-par-usb)
7. [Wi-Fi](#7-wi-fi)
8. [Vérifier que ça marche](#8-vérifier-que-ça-marche)
9. [Mises à jour par Wi-Fi](#9-mises-à-jour-par-wi-fi)
10. [Si ça ne marche pas](#10-si-ça-ne-marche-pas)

## 1. Ce qu'il vous faut

| | |
| :--- | :--- |
| Un écran | une **Waveshare ESP32-P4-WIFI6-Touch-LCD-7B** ou un **M5Stack Tab5** ([matériel](hardware.fr.md)). Sur un Tab5, lisez la puce d'affichage sur l'autocollant au dos (ST7123, ST7121 ou ILI9881C) : elle change la commande de compilation |
| Un ordinateur | Windows, macOS ou Linux, avec Python 3.11 ou plus récent ; Chrome ou Edge si vous flashez depuis le navigateur |
| Un câble | USB-C qui transporte les données (un câble de charge seule n'affiche aucun port série) |
| Du Wi-Fi | 2,4 GHz ou 5 GHz (l'ESP32-C6 sait faire les deux) |
| Une vigie-api | publique ou la vôtre, à l'étape suivante |

## 2. Choisir l'API

L'écran montre ce que [vigie-api](https://github.com/Axellum/vigie-api) lui envoie : les dangers du monde et la
météo de ses zones surveillées. Il demande une trame compacte chaque minute (`GET /v1/embedded/frame`).

| | Adresse pour compiler | Zones à l'écran |
| :--- | :--- | :--- |
| **API publique** (projet personnel, sans but commercial ; débit limité, aucune garantie de service) | `https://vigie.auxfilsdesidees.fr` | les zones de démonstration de l'instance (Paris, Tokyo, Pointe-à-Pitre, San Francisco, Reykjavik en octobre 2026) |
| **Votre propre vigie-api** sur un PC, un NAS ou un Raspberry Pi de votre réseau ([Lancer](https://github.com/Axellum/vigie-api/blob/main/README.fr.md#lancer)) | `http://<son adresse>:8080` | les zones que vous y ajoutez (`POST /v1/zones`) |

L'écran ne parle jamais lui-même aux sources de données, ni à Home Assistant.
Vigie ne remplace pas les vigilances officielles : suivez les consignes de vos autorités.

## 3. Installer ESPHome

ESPHome **2026.9.1 ou plus récent** (la 2026.9.0 plante au démarrage de l'affichage sur la puce de la 7B).

```bash
python -m venv .venv
.venv/bin/pip install "esphome>=2026.9.1"          # Windows: .venv\Scripts\pip install "esphome>=2026.9.1"
git clone https://github.com/Axellum/vigie-display.git
cd vigie-display
```

Sous Windows, lancez ESPHome depuis PowerShell ou cmd, pas depuis Git Bash (ESP-IDF refuse l'environnement
MSYS). La première compilation télécharge la chaîne d'outils ESP-IDF (environ 1 Go).

## 4. Créer la clé de signature

Le firmware est signé : une fois flashé, l'écran n'accepte par Wi-Fi qu'une mise à jour signée avec la même clé.
Créez-la une fois et gardez-en une copie en lieu sûr (clé perdue = mises à jour par USB seulement).

```bash
openssl genrsa -out vigie_signing_key.pem 3072
```

Sans OpenSSL : `python -m espsecure generate-signing-key --version 2 --scheme rsa3072 vigie_signing_key.pem`
(espsecure est livré avec ESPHome). `*.pem` est ignoré par git : ne le validez jamais.

## 5. Compiler

Chaque réglage est une substitution, donnée avec `-s <nom> <valeur>`.

**Waveshare 7B :**

```bash
esphome -s vigie_api_url https://vigie.auxfilsdesidees.fr -s vigie_signing_key vigie_signing_key.pem compile vigie.yaml
```

**M5Stack Tab5 (ST7123, le cas par défaut) :**

```bash
esphome -s vigie_board tab5 -s vigie_api_url https://vigie.auxfilsdesidees.fr -s vigie_signing_key vigie_signing_key.pem compile vigie.yaml
```

Tab5 avec une puce **ST7121** : ajoutez `-s board_tab5_panel M5STACK-TAB5-ST7121`. Avec une puce **ILI9881C** :
ajoutez `-s board_tab5_panel M5STACK-TAB5 -s board_tab5_touch gt911 -s board_tab5_touch_interval never`.

| Substitution | Valeur par défaut | Sens |
| :--- | :--- | :--- |
| `vigie_board` | `waveshare-7b` | `waveshare-7b` ou `tab5` |
| `vigie_api_url` | `http://vigie-api.local:8080` | adresse de base de vigie-api, sans `/v1` |
| `vigie_language` | `en` | langue de l'écran : `en` ou `fr` |
| `vigie_api_interval` | `60s` | période de rafraîchissement |
| `vigie_spot` | vide | spot de surf de la page mer (son identifiant dans vigie-api, par exemple lu dans `/v1/surf/spots`) ; vide : pas de page mer |
| `vigie_signing_key` | `vigie_signing_key.pem` | chemin de la clé de signature |
| `vigie_version` | `0.1.0-dev` | version écrite dans le firmware |
| `board_rotation` | `0` (7B), `270` (Tab5) | une 7B montée à l'envers : `180` |

La première compilation prend plusieurs minutes, les suivantes une ou deux. Elle se termine par
`Successfully compiled program` et trois fichiers dans `.esphome/build/vigie/build/` (sous
`$ESPHOME_DATA_DIR/build/vigie/build/` si vous avez défini cette variable) : `firmware.factory.bin` (premier flash),
`firmware.ota.bin` (mises à jour) et `firmware.elf` (pour décoder un plantage ; gardez-le avec la version).

## 6. Premier flash par USB

Branchez la carte à l'ordinateur. Sur la 7B, utilisez le port USB-C de l'**ESP32-P4** (celui marqué USB ou UART,
pas celui du C6 si la vôtre en a deux). Ensuite, au choix :

- **Depuis ESPHome**, qui trouve le port :

  ```bash
  esphome -s vigie_board tab5 -s vigie_api_url https://vigie.auxfilsdesidees.fr -s vigie_signing_key vigie_signing_key.pem upload vigie.yaml
  ```

  (les mêmes `-s` que pour la compilation, afin qu'ESPHome retrouve la même compilation).
- **Depuis le navigateur** : ouvrez [ESPHome Web](https://web.esphome.io) dans Chrome ou Edge, *Connect*
  (connecter), choisissez le port (« USB JTAG/serial debug unit »), *Install* (installer), puis le fichier
  `firmware.factory.bin`.

La première installation efface ce que la carte contenait (la démo de M5Stack sur le Tab5, un autre firmware).

## 7. Wi-Fi

Le firmware ne contient aucun mot de passe Wi-Fi. Donnez-le de l'une des deux façons ; il est gardé sur la carte
et survit aux mises à jour :

- **Improv par USB**, juste après le flash : dans [ESPHome Web](https://web.esphome.io), *Connect* (connecter)
  à la carte, puis *Configure Wi-Fi* (configurer le Wi-Fi) ; le firmware répond à Improv sur son port série USB.
- **Le point d'accès** : une carte sans réseau connu ouvre `Vigie setup` au bout d'environ une minute.
  Rejoignez-le depuis un téléphone, une page s'ouvre (sinon allez sur `http://192.168.4.1`), choisissez votre
  réseau et donnez son mot de passe.

## 8. Vérifier que ça marche

Dans la minute qui suit la connexion au réseau, la barre d'état affiche « À jour · il y a 12 s » avec un point vert,
la carte se remplit de points et la liste des alertes de lignes. Touchez le panneau météo pour passer à la zone
suivante. Avec le câble USB branché, le journal le dit aussi :

```bash
esphome -s vigie_board tab5 -s vigie_signing_key vigie_signing_key.pem logs vigie.yaml
```

`[vigie.api] Frame received: 5 zones, 23 hazards` chaque minute est le signe que tout va bien.

## 9. Mises à jour par Wi-Fi

Récupérez le dépôt à jour, compilez de nouveau avec la même commande et la même clé, puis :

```bash
esphome -s vigie_board tab5 -s vigie_api_url https://vigie.auxfilsdesidees.fr -s vigie_signing_key vigie_signing_key.pem upload --device <screen IP> vigie.yaml
```

L'adresse IP est dans la liste des appareils de votre routeur (nom `vigie`). Le firmware n'a pas d'API réseau : le
journal ne sort que par l'USB.

## 10. Si ça ne marche pas

| Ce que vous voyez | Ce qu'il faut faire |
| :--- | :--- |
| `Could not find file vigie_signing_key.pem` | l'étape 4, ou donnez le chemin de la clé avec `-s vigie_signing_key` |
| `ESPHome 2026.9.1 or newer is required` | mettez ESPHome à jour (étape 3) |
| Aucun port série | un autre câble (les câbles de charge seule n'en montrent aucun), un autre port USB. Tab5 : maintenez son bouton reset environ 2 s jusqu'à ce que la LED verte clignote vite (mode téléchargement), réessayez, puis un appui court sur reset |
| L'écran reste noir après le flash | peut-être la mauvaise puce d'affichage du Tab5 : un autocollant « ST7123 » peut cacher une ST7121 ; compilez pour l'autre |
| L'image est bonne, le toucher ne fait rien (Tab5) | pareil : la puce tactile dépend de la révision |
| « En attente de l'API » qui ne finit jamais | la carte n'est pas sur le réseau (étape 7), ou l'adresse de l'API est fausse : ouvrez `<url>/v1/embedded/frame` dans un navigateur du même réseau, il doit afficher du texte qui se termine par `END|` |
| Point rouge, « API injoignable » | l'API ne répond plus : l'écran garde les dernières données et dit leur âge |
| « Sources d'alertes injoignables » | l'API a répondu, mais aucune de ses sources de dangers : un problème côté API |
| Une mise à jour par Wi-Fi est refusée | elle a été compilée avec une autre clé : flashez par USB (étape 6) |

Autre chose : [ouvrez un ticket](https://github.com/Axellum/vigie-display/issues) avec la carte, la commande et la
fin du journal.
