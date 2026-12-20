# Grafana в домашней лаборатории

Опыт сборки единой панели наблюдения для домашней лаборатории на RED OS: метрики, логи, события безопасности и состояние сервисов на одном экране. Здесь лежат 20 готовых дашбордов, правила алертинга, скрипты, которые понадобились по дороге, и разбор граблей.

Репозиторий дополняет [Graylog_streams-alerts](https://github.com/ArsIS-02/Graylog_streams-alerts) (сбор логов и алерты) и [auditd-rules-redos](https://github.com/ArsIS-02/auditd-rules-redos) (правила auditd). Graylog остаётся центром логов, Grafana собирает всё в одну картину.

## Скриншоты

![Обзор лаборатории](docs/screenshots/overview.png)

![Зрелость лаборатории (Lab Score)](docs/screenshots/labscore.png)

![Реагирование (SOC)](docs/screenshots/soc-response.png)

**Температуры лаборатории** — текущие показания восьми хостов и динамика CPU, SoC, NVMe, Apple SMC, графики и thermal-зон. Данные поступают из `node_exporter`; отсутствующие датчики не заменяются статическими значениями.

![Динамика температур компонентов лаборатории](docs/screenshots/temperatures.png)

## Что внутри

| Источник | Что берём | Где в Grafana |
|---|---|---|
| Prometheus + node_exporter | CPU, память, диски, сеть, температуры, systemd | «Парк хостов», «Детали хоста», «Сеть», «Хранилище» |
| cAdvisor | контейнеры Podman/Docker | «Контейнеры» |
| blackbox_exporter | доступность сервисов и сроки сертификатов | «Сервисы» |
| Alertmanager (webhook) | активные и недавние алерты | «Алерты» |
| IRIS REST API (Infinity) | кейсы, MTTR, закрытия за 30 дней | «IRIS: оперативная сводка» |
| Graylog / OpenSearch API (Infinity) | здоровье индексации, ошибки, throughput | «Graylog: здоровье индексации» |
| Graylog (OpenSearch) | логи, события безопасности, аннотации | «Логи Graylog», «Безопасность» |
| Loki | живой поток логов | «Логи (Loki)» |
| Zabbix | хосты, не охваченные Prometheus | «Обзор Zabbix» |

## Как это выглядит

**Обзор лаборатории** — главная страница: хосты и сервисы на связи, поток логов Graylog, загрузка процессоров.

![Обзор лаборатории](docs/images/overview.jpg)

**Парк хостов** — сводка по всему парку: доступность, CPU, память, диски.

![Парк хостов](docs/images/fleet.jpg)

**Детали хоста** — разбор одного хоста: CPU, память, диски, сеть, температуры, systemd.

![Детали хоста](docs/images/node.jpg)

**Безопасность** — отказы SELinux, sudo, получение credentials и ошибки входа из Graylog.

![Безопасность](docs/images/security.jpg)

**Обзор Zabbix** — хосты, которых нет в Prometheus (Windows, часть RED OS): CPU, память, диски, сеть.

![Обзор Zabbix](docs/images/zabbix.jpg)

## Дашборды

Раскладка по папкам Grafana повторяет каталог `dashboards/`.

| Папка | Дашборд | uid |
|---|---|---|
| Главная | Обзор лаборатории | `ds-overview` |
| Инфраструктура | Парк хостов | `ds-fleet` |
| Инфраструктура | Детали хоста | `ds-node` |
| Инфраструктура | Сеть | `ds-network` |
| Инфраструктура | Хранилище и диски | `ds-storage` |
| Инфраструктура | Здоровье Prometheus | `ds-prom` |
| Инфраструктура | [Температуры лаборатории](dashboards/infrastructure/ds-temperatures.json) | `ds-temperatures` |
| Сервисы | Сервисы | `ds-services` |
| Сервисы | Контейнеры | `ds-containers` |
| Сервисы | Алерты | `ds-alerts` |
| Сервисы | Обзор Zabbix | `ds-zabbix` |
| Логи | Логи Graylog | `ds-graylog` |
| Логи | Логи (Loki) | `ds-logs` |
| Безопасность | Безопасность | `ds-security` |
| Безопасность | BlockBoard: география блокировок | `blockboard-geo` |
| SOC | Зрелость лаборатории (Lab Score) | `ds-labscore` |
| SOC | Реагирование (SOC) | `ds-response` |
| SOC | SOC canary | `ds-soc-canary` |
| SOC | [SOC: метрики и покрытие](dashboards/soc/soc-kpi-overview.json) | `soc-kpi-overview` |

Дашборды «Зрелость лаборатории» и «Реагирование» читают метрики из событий `tool=labscore`, `tool=ticketbridge` и `tool:blockboard` в OpenSearch Graylog: рост числа детектов, покрытие рунбуками HomeWiki, техники MITRE, тикеты GLPI, корреляция инцидентов, блокировки IOC. На обоих включены аннотации алертов Graylog (`gl-events_*`) — срабатывания правил видны прямо на графиках.

«SOC canary» показывает результат сквозной проверки GELF → Graylog → TicketBridge → IRIS, heartbeat
и задержку по метрикам Zabbix `soc.canary.*`. По умолчанию выбраны последние 24 часа.

«SOC: метрики и покрытие» получает из Prometheus рассчитанные по IRIS MTTA и MTTR за 30 дней,
вердикты закрытия, долю false positive, покрытие физических активов и сроки пересмотра исключений.
Синтетические canary и ATT&CK smoke в оперативные показатели не входят. MTTA измеряется до первого
события истории после создания алерта, MTTR — до `resolved_at`. Отсутствие `expires_at` у исключения
отображается отдельно и не означает бессрочное разрешение.

## Алертинг Grafana

Помимо алертов Graylog настроен собственный контур Grafana поверх Prometheus
([docs/06-alerting.md](docs/06-alerting.md)): хост молчит, веб-сервис не
отвечает, диск заполнен, контейнер пропал. Оповещения уходят в Alertmanager
и появляются на дашборде «Алерты». Экспорт правил, каналов и политик — в
`provisioning/`.

Нодовый дашборд Node Exporter Full (grafana.com, id 1860) в репозиторий не включён: он стоит рядом как справочный, а свои дашборды написаны под наши метки и русские названия.

## Как развернуть

1. Создайте источники данных по [docs/01-datasources.md](docs/01-datasources.md). Идентификаторы (uid) в дашбордах жёстко заданы, поэтому при создании источника укажите тот же uid.
2. Создайте папки (названия в [docs/02-dashboards.md](docs/02-dashboards.md)).
3. Загрузите дашборды через интерфейс (Dashboards → New → Import) или подключите каталог через provisioning: пример в [provisioning/dashboards.yml](provisioning/dashboards.yml).
4. Подключите аннотации Graylog: [docs/03-annotations.md](docs/03-annotations.md).

Если ваши uid источников другие, замените их одной командой:

```bash
sed -i 's/bg23rxlukphc0f/<ваш-uid-prometheus>/g' dashboards/*/*.json
```

## Документация

- [docs/01-datasources.md](docs/01-datasources.md) — источники данных и их uid
- [docs/02-dashboards.md](docs/02-dashboards.md) — папки, главная страница, русские названия
- [docs/03-annotations.md](docs/03-annotations.md) — события Graylog поверх графиков
- [docs/04-zabbix.md](docs/04-zabbix.md) — как правильно подключить Zabbix и настроить пользователя `grafana` (без него панели Zabbix пусты)
- [docs/05-pitfalls.md](docs/05-pitfalls.md) — грабли и решения
- [docs/06-alerting.md](docs/06-alerting.md) — свой алертинг Grafana: правила Prometheus, Alertmanager, provisioning

## Скрипты

| Файл | Зачем |
|---|---|
| `scripts/patch-prometheus.py` | красивые метки `instance` и цели cAdvisor в `prometheus.yml` |
| `scripts/patch-prometheus-names.py` | подписи контейнеров через relabel |
| `scripts/node-exporter-collectors.yml` | Ansible: включить нужные коллекторы node_exporter |
| `scripts/fix-fluentbit-selinux.sh` | Fluent Bit под SELinux в контейнере |
| `scripts/mongod-ftdc-dontaudit.sh` | убрать шум SELinux от MongoDB (FTDC) |

Перед запуском прочитайте скрипт: пути и адреса в них взяты из моей лаборатории (подсеть 192.168.1.0/24, домен `monitoring.test`).

## Версии

Grafana 13.3.1 (образ зафиксирован: в `:latest` 13.4.2 не хватает бинарников core-плагинов), Prometheus, node_exporter, cAdvisor, Graylog 7.2, плагин Zabbix 6.10.3 (Zabbix 6.4, ставится вручную из релиза на GitHub — в каталоге Grafana его нет), RED OS 8.

## Лицензия

GPL-3.0, см. [LICENSE](LICENSE).
