# BlockBoard: карта блокировок в Grafana

> Дата: 2026-12-10. Дашборд: https://grafana.apps.monitoring.test/d/blockboard-geo

## Зачем

Карта виджета Graylog тянет тайлы напрямую с `tile.openstreetmap.org`.
Часть VPN-адресов лаборатории получает от OSM HTTP 451 — карта в Graylog
у этих клиентов пустая. Карта вынесена в Grafana: там тайлы ходят через
локальный прокси, а точки подготавливает экспортер из OpenSearch Graylog.

## Компоненты

| Компонент | Где | Что делает |
|---|---|---|
| `tiles.apps.monitoring.test` | Caddy на redos-server (`~/n8n-docker-caddy/caddy_config/Caddyfile.apps`) | Проксирует `tile.openstreetmap.org` с корректным `Host`/`User-Agent`; бэкап конфига: `Caddyfile.apps.bak-tiles-20261210` |
| `~/blockboard-geo-export/export_blockboard_geo.py` | redos-server | Каждые 5 мин (cron redos) читает `graylog_*` в OpenSearch (`tool:blockboard AND action:block`), агрегирует по `indicator_geolocation` и пишет JSON |
| `geo-data.apps.monitoring.test` | Caddy (`file_server`, root `/data/staticdata`) | Отдаёт `blockboard_geo.json` (points + summary); бэкап: `Caddyfile.apps.bak-geodata-20261210` |
| Datasource `static-geo` | Grafana (Infinity, uid `static-geo`) | Базовый URL `https://geo-data.apps.monitoring.test` |
| Дашборд `blockboard-geo` | Grafana, папка «Безопасность» | JSON: `dashboards/security/blockboard-geo.json` |

Формат `blockboard_geo.json`:

```json
{
  "updated_at": 123,
  "points": [{"lat": 55.75, "lon": 37.61, "count": 4, "city": "Moscow",
              "country": "RU", "indicator_example": "1.2.3.4"}],
  "summary": {"total_blocks": 956, "unique_indicators": 956,
              "unique_countries": 45, "unblocks": 0}
}
```

## Особенности дашборда

- **Geomap**: basemap XYZ → `https://tiles.apps.monitoring.test/{z}/{x}/{y}.png`;
  маркеры из `points` (coords-режим, размер по `count`).
- **Stat-панели** (блокировки / уникальные / страны / разблокировки) читают
  `summary` через Infinity (`parser: backend`, `url_options: {data:"", method:"GET"}`).
  Сделано через экспортер, потому что datasource Elasticsearch в Grafana требует
  bucketAgg, а runtime_mappings OpenSearch не поддерживает (400).
- **Топ стран / Топ городов** — прямые ES-запросы к `graylog_*` (datasource
  «Graylog OpenSearch», uid `eg242vho5o45cc`), terms по
  `indicator_country_code` / `indicator_city_name`.

## Подводные камни (проверено)

- Infinity: `root_selector` работает только с `parser: "backend"` и
  обязательным `url_options: {"data": "", "method": "GET"}` — иначе панели пустые.
- Curl к Grafana через Caddy иногда падает с кодом 16 (HTTP/2 framing) —
  используйте `curl --http1.1`.
- Cron экспортера: `*/5 * * * * /usr/bin/python3 /home/redos/blockboard-geo-export/export_blockboard_geo.py >> /home/redos/blockboard-geo-export/cron.log 2>&1`.
- В Graylog-дашборде «🛡️ Keenetic: блокировки внешних адресов» заголовок
  карты и description содержат ссылку на Grafana-версию для клиентов по VPN.
