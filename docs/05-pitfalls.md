# Грабли и решения

## Zabbix: 404
Путь API должен быть `/zabbix/api_jsonrpc.php`. Без `/zabbix/` веб-сервер отвечает 404. См. [04-zabbix.md](04-zabbix.md).

## «Data source not found» после уборки
Удалённый источник ломает все панели, которые на него ссылаются. Пересоздайте источник с тем же uid.

## node_exporter: порт занят
Если на хосте уже работает контейнер (rootless Podman) с публикацией порта 9100, системный node_exporter не стартует. Разведите порты или уберите дубль.

## Нужные коллекторы node_exporter
По умолчанию не включены `tcpstat`, `interrupts`, `powersupplyclass`. Роль для Ansible: `scripts/node-exporter-collectors.yml` (после рестарта пауза 5 секунд, иначе проверка порта ложно падает).

## cAdvisor при Docker с FORWARD DROP
Контейнер в мостовой сети не достаёт до хоста. Запускайте с `--network=host` и `--cgroupns=host`, иначе метрик контейнеров не будет.

## Названия контейнеров вместо хэшей
cAdvisor отдаёт `id`. Подписи добавляются relabel-правилом: `scripts/patch-prometheus-names.py`.

## Красивый instance
Prometheus в контейнере ходит на хост через `host.containers.internal`. Чтобы в метках был реальный адрес, используйте relabel из `scripts/patch-prometheus.py`. Файл `prometheus.yml`, смонтированный одним файлом, нельзя править через `sed -i`: меняется inode, и контейнер продолжает видеть старую версию. Скрипт пишет в тот же inode.

## SELinux и Fluent Bit
Fluent Bit в контейнере не читает журналы хоста. Решение: `SecurityLabelType=spc_t` в Quadlet-юните (`scripts/fix-fluentbit-selinux.sh`).

## SELinux и MongoDB
Отказы `mongod_t` на `container_var_lib_t:dir search` (FTDC) шумят в журнале. Безопасный вариант: модуль `dontaudit` (`scripts/mongod-ftdc-dontaudit.sh`), не `permissive`.

## Аннотации Graylog пустые
Нужен отдельный источник на `gl-events_*` и запрос `alert:true`, см. [03-annotations.md](03-annotations.md).

## Пустые панели
Не оставляйте их: либо найдите источник данных, либо уберите панель. Панель, пустая по смыслу («Что не отвечает»), получает понятную подпись.

## Zabbix trapper и длинный интервал

17.11.2026 плагин Zabbix вернул пустой набор для `soc.canary.*` при диапазоне `now-7d`, хотя за
`now-24h` те же запросы вернули все значения. Для дашборда «SOC canary» по умолчанию выбраны
последние 24 часа. Это ограничение запроса, а не отсутствие метрик: значения heartbeat, status и
latency проверены отдельно через `/api/ds/query`.

## Unix timestamp из Zabbix в stat-панели

16.12.2026 панель «Последний heartbeat» показывала `No data`, хотя `/api/ds/query` и сетевой ответ браузера содержали число. Метрика `soc.canary.heartbeat` хранит Unix time **в секундах**, а `dateTimeFromNow` ожидает **миллисекунды**.

Недостаточно было добавить `Value × 1000`: в Grafana 13.2.4 трансформация видит отображаемое имя поля `SOC canary heartbeat`, а не исходное `Value`. Кроме того, строковый множитель `"1000"` сработал, числовой `1000` в проверенном варианте вернул пустой набор. Рабочая трансформация:

```json
{
  "id": "calculateField",
  "options": {
    "alias": "Последний heartbeat",
    "binary": {
      "left": "SOC canary heartbeat",
      "operator": "*",
      "right": "1000"
    },
    "mode": "binary",
    "replaceFields": true
  }
}
```

После применения панель показала относительное время heartbeat, все 6 панелей «SOC canary» отобразились без `No data`. При другом названии метрики в `left` нужно подставить её отображаемое имя из ответа источника.
