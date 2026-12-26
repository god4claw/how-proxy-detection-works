# Как антифрод детектит прокси

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/god4claw/how-proxy-detection-works?style=flat-square)](https://github.com/god4claw/how-proxy-detection-works/commits/main)
[![Sections](https://img.shields.io/badge/разделов-17-informational?style=flat-square)](docs/README.md)

**Разбор сетевых и браузерных признаков, по которым риск-движки отличают прокси от живого пользователя.** С реальными скриншотами BrowserLeaks, двумя стендами (эталонным и провальным) и честными границами применимости. Слой отпечатка браузера разобран отдельно — в [«Как антифрод детектит отпечаток браузера»](https://github.com/god4claw/how-fingerprint-detection-works). Как эти слои собирает браузер — в [«Как работает антидетект-браузер»](https://github.com/god4claw/how-antidetect-browser-works).



Сначала — что делать и как выбрать exit. Потом — почему это работает: TTL, p0f/JA4T, MSS, RTT, TLS/HTTP2, QUIC, WebRTC, Client Hints, IPv6. В конце — где антифрод ошибается, чего не хватает в этой картине и почему «чистый IP» ничего не гарантирует.

![Схема: браузер → exit → сайт, две независимые машины](assets/diagram.svg)

---

## Главное в пяти строках

1. Прокси не «прячет» IP. Он разрезает одно TCP-соединение на два и подставляет на выходе чужую машину — со своим ядром, своим TTL и своим RTT.
2. Антифрод не ищет «прокси». Он ищет **противоречие** между тем, кем притворяется браузер, и тем, как ведёт себя сеть.
3. Жёсткие сигналы: WebRTC-утечка, утечка DNS мимо туннеля (домашний ISP при зарубежном exit), открытый прокси-порт, MITM-сертификат, OS ≠ UA. Мягкие: ASN-теги, MSS, RTT, джиттер, нестандартное окно.
4. Один сигнал — шум. Три независимых из разных слоёв — приговор. Поэтому «чистый residential IP» сам по себе ничего не гарантирует.
5. Самый надёжный анти-детект — не подделка стека, а **exit, у которого стек уже нужный**. Всё остальное — компромисс между правдоподобием и стабильностью.

---

## Два стенда: эталон и антипример

Все скриншоты в разборе — из двух прогонов, а не «из интернета». Это важно: на одном видно, как слои сходятся, на другом — как они расходятся.

![Эталонный прогон /tcp: Windows 11 за Starlink, стек совпадает с UA](screenshots/good/tcp-preview.png)

*Эталон: реальная Windows 11, Chrome 157, Starlink (AS14593). `Initial TTL 128`, окно `65535`, `WS 8`, JA4T `65535_2-1-3-1-1-4_1460_8`; Satori — `Windows 8` (имя профиля в его базе, к `W8` не относится), Zardaxt — Windows 54%.*

<table>
<tr><td><b>Параметр</b></td><td><b>Эталон</b></td><td><b>Антипример</b></td></tr>
<tr><td>Клиент</td><td>Windows 11, Chrome 157</td><td>Linux, Chromium 157 headless, UA override на Windows</td></tr>
<tr><td>Exit</td><td>Starlink, AS14593, США</td><td>G-Core Labs, AS199524, Токио (VPN/CDN/VPSH/TOR)</td></tr>
<tr><td>TTL / distance</td><td><code>128</code> / 11 хопов</td><td><code>64</code> / 19 хопов</td></tr>
<tr><td>Окно / WScale</td><td><code>65535</code> / 8</td><td><code>42340</code> / 11</td></tr>
<tr><td>Satori / Zardaxt</td><td>Windows 8 / Windows 54%</td><td><code>no matches</code> / Android 54%, Linux 45%</td></tr>
<tr><td>IPv6 / WebRTC</td><td>есть, public IP = HTTP IP</td><td>нет (<code>n/a</code>), No Leak</td></tr>
</table>

*Антипример целиком — в [§11. Стенд](docs/4-checks/11-stands.md) и в [screenshots/bad](screenshots/bad/). IP-адреса, hostname, города и координаты на снимках замазаны.*

---

## Структура

Разбор разбит на пять частей. README — только вход; всё остальное — в `docs/`.

| Часть | Что внутри | Разделы |
|---|---|---|
| **[Практика](docs/1-practice/README.md)** | Что брать под профиль, как выбрать провайдера и шлюз, что проверять за 10 минут | [Готовое решение](docs/1-practice/ready-solution.md) · [Провайдеры и шлюзы](docs/1-practice/providers-and-gateways.md) |
| **[Сеть](docs/2-network/README.md)** | IP/ASN, TTL, p0f/JA4T, MSS/MTU, RTT, скорость — и почему всё это свойства exit, а не пользователя | §0–§6 |
| **[Браузер](docs/3-browser/README.md)** | BrowserLeaks как рентген: WebRTC, DNS, TLS, HTTP/2, Client Hints; как сигналы складываются в скор и где он ошибается | §7–§9 |
| **[Проверка](docs/4-checks/README.md)** | Чек-лист, два стенда с числами, границы метода и подгонка стека | §10–§13 |
| **[Пробелы](docs/5-gaps/README.md)** | IPv6/dual-stack, HTTP/3 и QUIC, headless-артефакты вне сети — то, что обычно выпадает из таких разборов | §14–§16 |
| **[Эксперименты](experiments/README.md)** | Воспроизводимые измерения: зазор ACK→ClientHello на прямом пути, CONNECT и SOCKS5; что видит сервер, когда на клиенте локальный TUN | [syn-and-rtt-gap](experiments/syn-and-rtt-gap/README.md) |

Полное оглавление с описаниями — в [docs/README.md](docs/README.md). Источники — в [docs/references.md](docs/references.md).

---

## Границы и дисклеймер

> [!WARNING]
> Это разбор **механики детекта**, а не инструкция по обходу закона. Всё описанное — пассивные признаки, которые видит любой сервер. Ни один отдельный признак не является доказательством: антифрод ошибается на VPN, CGNAT, спутниковом интернете и корпоративных прокси (§9). И наоборот: согласованный стек не гарантирует, что вас не вычислят по поведению, аккаунту или репутации IP.

> [!CAUTION]
> **Про «резидентские» пулы.** Реверс-прокси на чужих устройствах — использование чужого канала без согласия владельца. Нестабильно, юридически рискованно, этически не отличается от ботнета. Строки «реверс-прокси» и «ботнет» в [«Провайдерах и шлюзах»](docs/1-practice/providers-and-gateways.md) — для полноты картины, не рекомендация.

---

## Лицензия и скриншоты

Текст и схемы — [CC BY 4.0](LICENSE): можно использовать с указанием авторства и ссылкой на репозиторий. Скриншоты — BrowserLeaks © 2011–2026, приведены как иллюстрация к разбору; все чувствительные поля замазаны. Если вы используете фрагменты — сохраняйте подпись и ссылку на первоисточник.

<sub>Репозиторий: [god4claw/how-proxy-detection-works](https://github.com/god4claw/how-proxy-detection-works) · Рядом: [отпечаток](https://github.com/god4claw/how-fingerprint-detection-works) · [антидетект](https://github.com/god4claw/how-antidetect-browser-works) · Вопросы и правки — через issue или PR.</sub>
