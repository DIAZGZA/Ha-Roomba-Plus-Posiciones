<p align="center">
  <img src="assets/logo.png" alt="Roomba+ Positionen" width="440">
</p>

<p align="center">
  <a href="README.md">Español</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.it.md">Italiano</a> ·
  <b>Deutsch</b> ·
  <a href="README.pt.md">Português</a>
</p>

# Roomba+ · Positionen — iRobot in Home Assistant

[![In HACS öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration)
[![HA 2025.5+](https://img.shields.io/badge/HA-2025.5%2B-blue.svg)](https://www.home-assistant.io/)
[![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-blueviolet.svg)](https://www.home-assistant.io/docs/quality_scale/)
[![Local Push](https://img.shields.io/badge/IoT%20Class-Local%20Push-green.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
[![Lizenz: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Fork von **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** (MIT-Lizenz), der **eine Option hinzufügt**: **„Feinabstimmung der Position je Raum“**. Alles andere (Lokalisierung, Live-Karten, raumweise Reinigung, lokale Steuerung über MQTT) funktioniert wie im Originalprojekt.

> **Installiere nur eine.** Diese Integration nutzt dieselbe **Domain** `roomba_plus` wie das Original: betreibe nicht beide gleichzeitig in Home Assistant.

---

## ✨ Was dieses Repository hinzufügt

**Einstellungen → Geräte & Dienste → Roomba+ → Konfigurieren → „Feinabstimmung der Position je Raum“**

- Ein **Auswahlmenü** mit deinen Räumen und, für den gewählten, ein **X/Y-Versatz** (in mm des Kartenrahmens).
- Der Versatz wird im *Aligner* auf die Raumkontur angewendet und **verschiebt somit gleichzeitig**:
  - die **Raumkarte** (`image.<robot>_rooms_map`) und
  - den **Raum, in dem der Roboter erkannt wird** (`device_tracker.<robot>_position`).
- Setze **0, 0**, um den Versatz eines Raums zu entfernen.

Dies ergänzt die native Option **„Den Weg an den Räumen ausrichten“** (`live_path_turn`), die die **gesamte** Karte dreht: nutze diese für die globale Drehung und die Feinabstimmung, um **einen einzelnen Raum neu zu positionieren**.

> Erfordert eine ausgerichtete **Smart Map** (Konfidenz ≥ 0,70): meist nach 2–4 Missionen mit Türdurchgängen.

---

## 📦 Installation (HACS)

1. Drücke oben den Button **„In HACS öffnen“**, **oder** in HACS: Menü ⋮ → **Benutzerdefinierte Repositories** → füge
   `https://github.com/DIAZGZA/Ha-Roomba-Plus-Posiciones` mit Kategorie **Integration** hinzu.
2. Lade **Roomba+ Posiciones (DIAZGZA)** herunter und **starte** Home Assistant neu.
3. **Einstellungen → Geräte & Dienste → Integration hinzufügen → Roomba+** und folge dem Assistenten.

---

## 📚 Dokumentation

Die vollständigen Anleitungen des Basisprojekts befinden sich im Ordner [`docs/`](docs/) dieses Repositorys
([Funktionen](docs/FEATURES.md) · [Automationen](docs/AUTOMATIONS.md) · [API](docs/API.md) ·
[Fehlerbehebung](docs/TROUBLESHOOTING.md) · [XVMC-Kartenkarte](docs/xiaomi-vacuum-map-card.md))
und im Original-Repository von [johnnyh1975](https://github.com/johnnyh1975/ha_roomba_plus).

Es gibt außerdem ein **Extras-Paket** (Dashboard mit Karte, Positions-Editor, Sprachhinweise und Kartenversand),
das als YAML-Paket installiert wird, ohne die Integration zu verändern.

---

## 🙏 Danksagung und Lizenz

- Basis-Integration: **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** — © ihre Autoren, **MIT**-Lizenz.
- Ergänzung „Feinabstimmung der Position je Raum“ und Pflege dieses Forks: **DIAZGZA**.

Veröffentlicht unter der **MIT**-Lizenz (siehe [`LICENSE`](LICENSE)). Dieses Projekt ist nicht mit iRobot verbunden.
