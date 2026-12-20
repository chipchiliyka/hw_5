# Отчет по ДЗ 5

Я нарешал на **8**

Во всех запросах: `U=http://127.0.0.1:8000/mcp`, заголовки `Content-Type: application/json`, `Accept: application/json, text/event-stream`, после `initialize` еще `MCP-Protocol-Version: 2025-11-25`.

## 4. Готовый инструмент на localhost

- `initialize`:
  `curl -si $U -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'`
  Ответ: HTTP 200, `"protocolVersion":"2025-11-25"`
- `notifications/initialized`:
  `curl -si $U -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'`
  Ответ: `HTTP/1.1 202 Accepted`, тела нет
- `tools/list`:
  `curl -s $U -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'`
  Ответ: у `ping` `"inputSchema":{"properties":{},"type":"object","title":"pingArguments"}`
- `tools/call`:
  `curl -s $U -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'`
  Ответ: `{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}`
- В `inputSchema` у `ping` нет `properties` и `required`, поэтому аргументы не нужны, передаю `{}`.

## 6. Поиск аудитории на localhost

- Тесты (`.venv/bin/python -m unittest discover -s tests -v`): `Ran 4 tests`, `OK`
- `tools/list` после регистрации: `ping`, `lookup_club_room` (аргумент `club_id`, тип string)
- Вызовы `tools/call` с `"name":"lookup_club_room"`:
  - `"arguments":{"club_id":"orbit"}` → `"text":"Б-204"`, `"isError":false`
  - `"arguments":{"club_id":"ORBIT"}` → `"text":"Клуб не найден"`, `"isError":false`

Код: `starter/tools.py`, `starter/server.py`.

## 8. Контейнер (на ноутбуке вместо ВМ)

- Сборка и запуск, из каталога `starter` (`Dockerfile` там же):
  `docker build -t club-mcp .`
  `docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp`
- `docker ps`:
  `club-mcp   Up 3 seconds   127.0.0.1:8000->8000/tcp`
- Список инструментов из контейнера: `ping`, `lookup_club_room`
- Вызов поиска из контейнера, `orbit`: `"text":"Б-204"`, `"isError":false`
