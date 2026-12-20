<p align="center">
  <img src="assets/logo.png" alt="Roomba+ Positions" width="440">
</p>

<p align="center">
  <a href="README.md">Español</a> ·
  <a href="README.en.md">English</a> ·
  <b>Français</b> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a>
</p>

# Roomba+ · Positions — iRobot dans Home Assistant

[![Ouvrir dans HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration)
[![HA 2025.5+](https://img.shields.io/badge/HA-2025.5%2B-blue.svg)](https://www.home-assistant.io/)
[![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-blueviolet.svg)](https://www.home-assistant.io/docs/quality_scale/)
[![Local Push](https://img.shields.io/badge/IoT%20Class-Local%20Push-green.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
[![Licence : MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Fork de **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** (licence MIT) qui **ajoute une option** : **« Réglage fin de la position par pièce »**. Tout le reste (localisation, cartes en direct, nettoyage par pièce, contrôle local via MQTT) fonctionne comme dans le projet d’origine.

> **N’en installez qu’une.** Cette intégration utilise le **même domaine** `roomba_plus` que l’originale : ne gardez pas les deux en même temps dans Home Assistant.

---

## ✨ Ce qu’ajoute ce dépôt

**Paramètres → Appareils et services → Roomba+ → Configurer → « Réglage fin de la position par pièce »**

- Une **liste déroulante** avec vos pièces et, pour celle choisie, un **décalage X/Y** (en mm du cadre de la carte).
- Le décalage est appliqué dans l’*aligner*, sur le contour de la pièce, il **déplace donc en même temps** :
  - la **carte des pièces** (`image.<robot>_rooms_map`), et
  - la **pièce où le robot est détecté** (`device_tracker.<robot>_position`).
- Mettez **0, 0** pour retirer le décalage d’une pièce.

Cela complète l’option native **« Aligner le parcours avec les pièces »** (`live_path_turn`), qui fait pivoter **toute** la carte : utilisez-la pour la rotation globale et ce réglage fin pour **repositionner une pièce précise**.

> Nécessite une **Smart Map** alignée (confiance ≥ 0,70) : en général après 2 à 4 missions avec des passages de porte.

---

## 📦 Installation (HACS)

1. Appuyez sur le bouton **« Ouvrir dans HACS »** ci-dessus, **ou** dans HACS : menu ⋮ → **Dépôts personnalisés** → ajoutez
   `https://github.com/DIAZGZA/Ha-Roomba-Plus-Posiciones` avec la catégorie **Integration**.
2. Téléchargez **Roomba+ Posiciones (DIAZGZA)** et **redémarrez** Home Assistant.
3. **Paramètres → Appareils et services → Ajouter une intégration → Roomba+** puis suivez l’assistant.

---

## 📚 Documentation

Les guides complets du projet de base se trouvent dans le dossier [`docs/`](docs/) de ce dépôt
([Fonctionnalités](docs/FEATURES.md) · [Automatisations](docs/AUTOMATIONS.md) · [API](docs/API.md) ·
[Dépannage](docs/TROUBLESHOOTING.md) · [Carte de carte XVMC](docs/xiaomi-vacuum-map-card.md))
et dans le dépôt original de [johnnyh1975](https://github.com/johnnyh1975/ha_roomba_plus).

Il existe aussi un **paquet d’extras** (tableau de bord avec carte, éditeur de positions, alertes vocales et envoi de la carte)
qui s’installe comme paquet YAML, sans toucher à l’intégration.

---

## 🙏 Crédits et licence

- Intégration de base : **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** — © ses auteurs, licence **MIT**.
- Ajout « Réglage fin de la position par pièce » et maintenance de ce fork : **DIAZGZA**.

Distribué sous licence **MIT** (voir [`LICENSE`](LICENSE)). Ce projet n’est pas affilié à iRobot.
