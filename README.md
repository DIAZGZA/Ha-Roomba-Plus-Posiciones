<p align="center">
  <img src="assets/logo.png" alt="Roomba+ Posiciones" width="440">
</p>

<p align="center">
  <b>Español</b> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a>
</p>

# Roomba+ · Posiciones — iRobot en Home Assistant

[![Abrir en HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration)
[![HA 2025.5+](https://img.shields.io/badge/HA-2025.5%2B-blue.svg)](https://www.home-assistant.io/)
[![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-blueviolet.svg)](https://www.home-assistant.io/docs/quality_scale/)
[![Local Push](https://img.shields.io/badge/IoT%20Class-Local%20Push-green.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Fork de **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** (licencia MIT) que **añade una opción**: **«Ajuste fino de posición por habitación»**. Todo lo demás (localización, mapas en vivo, limpieza por habitación, control local por MQTT) funciona igual que en el proyecto original.

> **Instala solo una.** Esta integración usa el **mismo dominio** `roomba_plus` que el original: no las tengas las dos a la vez en Home Assistant.

---

## ✨ Qué añade este repositorio

**Ajustes → Dispositivos y servicios → Roomba+ → Configurar → «Ajuste fino de posición por habitación»**

- Un **desplegable** con tus habitaciones y, para la elegida, un **ajuste X/Y** (en mm del marco del mapa).
- El desfase se aplica en el *aligner*, sobre el contorno de la habitación, así que **mueve a la vez**:
  - el **mapa de habitaciones** (`image.<robot>_rooms_map`), y
  - la **habitación en la que se detecta** al robot (`device_tracker.<robot>_position`).
- Pon **0, 0** para quitar el ajuste de una habitación.

Esto complementa a la opción nativa **«Alinear el recorrido con las habitaciones»** (`live_path_turn`), que gira **todo** el mapa: usa esa para el giro global y este ajuste fino para **recolocar una sala concreta**.

> Requiere un **Smart Map** alineado (confianza ≥ 0,70): normalmente tras 2–4 misiones con cruces de puerta.

---

## 📦 Instalación (HACS)

1. Pulsa el botón **«Abrir en HACS»** de arriba, **o** en HACS: menú ⋮ → **Repositorios personalizados** → añade
   `https://github.com/DIAZGZA/Ha-Roomba-Plus-Posiciones` con categoría **Integration**.
2. Descarga **Roomba+ Posiciones (DIAZGZA)** y **reinicia** Home Assistant.
3. **Ajustes → Dispositivos y servicios → Añadir integración → Roomba+** y sigue el asistente.

---

## 📚 Documentación

Las guías completas del proyecto base están en la carpeta [`docs/`](docs/) de este repositorio
([Características](docs/FEATURES.md) · [Automatizaciones](docs/AUTOMATIONS.md) · [API](docs/API.md) ·
[Solución de problemas](docs/TROUBLESHOOTING.md) · [Tarjeta de mapa XVMC](docs/xiaomi-vacuum-map-card.md))
y en el repositorio original de [johnnyh1975](https://github.com/johnnyh1975/ha_roomba_plus).

Hay además un **paquete de extras** (dashboard con mapa, editor de posiciones, avisos por voz y envío del mapa)
que se instala como paquete YAML, sin tocar la integración.

---

## 🙏 Créditos y licencia

- Integración base: **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** — © sus autores, licencia **MIT**.
- Añadido «Ajuste fino de posición por habitación» y mantenimiento de este fork: **DIAZGZA**.

Distribuido bajo licencia **MIT** (ver [`LICENSE`](LICENSE)). Este proyecto no está afiliado a iRobot.
