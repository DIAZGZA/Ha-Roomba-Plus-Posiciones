<p align="center">
  <img src="assets/logo.png" alt="Roomba+ Posizioni" width="440">
</p>

<p align="center">
  <a href="README.md">Español</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <b>Italiano</b> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a>
</p>

# Roomba+ · Posizioni — iRobot in Home Assistant

[![Apri in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration)
[![HA 2025.5+](https://img.shields.io/badge/HA-2025.5%2B-blue.svg)](https://www.home-assistant.io/)
[![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-blueviolet.svg)](https://www.home-assistant.io/docs/quality_scale/)
[![Local Push](https://img.shields.io/badge/IoT%20Class-Local%20Push-green.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
[![Licenza: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Fork di **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** (licenza MIT) che **aggiunge un’opzione**: **«Regolazione fine della posizione per stanza»**. Tutto il resto (localizzazione, mappe in tempo reale, pulizia per stanza, controllo locale via MQTT) funziona come nel progetto originale.

> **Installane solo una.** Questa integrazione usa lo **stesso dominio** `roomba_plus` dell’originale: non tenerle entrambe contemporaneamente in Home Assistant.

---

## ✨ Cosa aggiunge questo repository

**Impostazioni → Dispositivi e servizi → Roomba+ → Configura → «Regolazione fine della posizione per stanza»**

- Un **menu a tendina** con le tue stanze e, per quella scelta, uno **scostamento X/Y** (in mm del riquadro della mappa).
- Lo scostamento viene applicato nell’*aligner*, sul contorno della stanza, quindi **sposta allo stesso tempo**:
  - la **mappa delle stanze** (`image.<robot>_rooms_map`), e
  - la **stanza in cui viene rilevato** il robot (`device_tracker.<robot>_position`).
- Imposta **0, 0** per rimuovere lo scostamento di una stanza.

Questo completa l’opzione nativa **«Allinea il percorso con le stanze»** (`live_path_turn`), che ruota **l’intera** mappa: usa quella per la rotazione globale e questa regolazione fine per **riposizionare una singola stanza**.

> Richiede una **Smart Map** allineata (affidabilità ≥ 0,70): di solito dopo 2–4 missioni con attraversamenti di porte.

---

## 📦 Installazione (HACS)

1. Premi il pulsante **«Apri in HACS»** qui sopra, **oppure** in HACS: menu ⋮ → **Repository personalizzati** → aggiungi
   `https://github.com/DIAZGZA/Ha-Roomba-Plus-Posiciones` con categoria **Integration**.
2. Scarica **Roomba+ Posiciones (DIAZGZA)** e **riavvia** Home Assistant.
3. **Impostazioni → Dispositivi e servizi → Aggiungi integrazione → Roomba+** e segui la procedura guidata.

---

## 📚 Documentazione

Le guide complete del progetto base sono nella cartella [`docs/`](docs/) di questo repository
([Funzionalità](docs/FEATURES.md) · [Automazioni](docs/AUTOMATIONS.md) · [API](docs/API.md) ·
[Risoluzione dei problemi](docs/TROUBLESHOOTING.md) · [Scheda mappa XVMC](docs/xiaomi-vacuum-map-card.md))
e nel repository originale di [johnnyh1975](https://github.com/johnnyh1975/ha_roomba_plus).

C’è anche un **pacchetto di extra** (dashboard con mappa, editor delle posizioni, avvisi vocali e invio della mappa)
che si installa come pacchetto YAML, senza toccare l’integrazione.

---

## 🙏 Crediti e licenza

- Integrazione di base: **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** — © i suoi autori, licenza **MIT**.
- Aggiunta «Regolazione fine della posizione per stanza» e manutenzione di questo fork: **DIAZGZA**.

Distribuito con licenza **MIT** (vedi [`LICENSE`](LICENSE)). Questo progetto non è affiliato a iRobot.
