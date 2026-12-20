<p align="center">
  <img src="assets/logo.png" alt="Roomba+ Posições" width="440">
</p>

<p align="center">
  <a href="README.md">Español</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <b>Português</b>
</p>

# Roomba+ · Posições — iRobot no Home Assistant

[![Abrir no HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DIAZGZA&repository=Ha-Roomba-Plus-Posiciones&category=integration)
[![HA 2025.5+](https://img.shields.io/badge/HA-2025.5%2B-blue.svg)](https://www.home-assistant.io/)
[![Quality Scale](https://img.shields.io/badge/Quality%20Scale-Platinum-blueviolet.svg)](https://www.home-assistant.io/docs/quality_scale/)
[![Local Push](https://img.shields.io/badge/IoT%20Class-Local%20Push-green.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/)
[![Licença: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Fork de **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** (licença MIT) que **adiciona uma opção**: **«Ajuste fino da posição por divisão»**. Todo o resto (localização, mapas ao vivo, limpeza por divisão, controlo local por MQTT) funciona como no projeto original.

> **Instala apenas uma.** Esta integração usa o **mesmo domínio** `roomba_plus` do original: não tenhas as duas ao mesmo tempo no Home Assistant.

---

## ✨ O que este repositório adiciona

**Definições → Dispositivos e serviços → Roomba+ → Configurar → «Ajuste fino da posição por divisão»**

- Uma **lista pendente** com as tuas divisões e, para a escolhida, um **desvio X/Y** (em mm do quadro do mapa).
- O desvio é aplicado no *aligner*, sobre o contorno da divisão, pelo que **move ao mesmo tempo**:
  - o **mapa de divisões** (`image.<robot>_rooms_map`), e
  - a **divisão onde o robô é detetado** (`device_tracker.<robot>_position`).
- Define **0, 0** para remover o desvio de uma divisão.

Isto complementa a opção nativa **«Alinhar o percurso com as divisões»** (`live_path_turn`), que roda **todo** o mapa: usa essa para a rotação global e este ajuste fino para **reposicionar uma divisão específica**.

> Requer um **Smart Map** alinhado (confiança ≥ 0,70): normalmente após 2–4 missões com passagens de porta.

---

## 📦 Instalação (HACS)

1. Carrega no botão **«Abrir no HACS»** acima, **ou** no HACS: menu ⋮ → **Repositórios personalizados** → adiciona
   `https://github.com/DIAZGZA/Ha-Roomba-Plus-Posiciones` com a categoria **Integration**.
2. Descarrega **Roomba+ Posiciones (DIAZGZA)** e **reinicia** o Home Assistant.
3. **Definições → Dispositivos e serviços → Adicionar integração → Roomba+** e segue o assistente.

---

## 📚 Documentação

Os guias completos do projeto base estão na pasta [`docs/`](docs/) deste repositório
([Funcionalidades](docs/FEATURES.md) · [Automações](docs/AUTOMATIONS.md) · [API](docs/API.md) ·
[Resolução de problemas](docs/TROUBLESHOOTING.md) · [Cartão de mapa XVMC](docs/xiaomi-vacuum-map-card.md))
e no repositório original de [johnnyh1975](https://github.com/johnnyh1975/ha_roomba_plus).

Existe também um **pacote de extras** (dashboard com mapa, editor de posições, avisos por voz e envio do mapa)
que se instala como pacote YAML, sem tocar na integração.

---

## 🙏 Créditos e licença

- Integração base: **[johnnyh1975/ha_roomba_plus](https://github.com/johnnyh1975/ha_roomba_plus)** — © os seus autores, licença **MIT**.
- Adição «Ajuste fino da posição por divisão» e manutenção deste fork: **DIAZGZA**.

Distribuído sob a licença **MIT** (ver [`LICENSE`](LICENSE)). Este projeto não está afiliado à iRobot.
