# Отчет по ДЗ 5

Я нарешал на **6**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда:
```sh
INIT_DATA='{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "Client Kirill",
      "version": "1.0.0"
    }
  }
}'

curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --data "${INIT_DATA}"
```

ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:50:29 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`: моя команда:
```sh
curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --data '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
```

http статус 202

- `tools/list`: моя команда:
```sh
curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data '{"jsonrpc": "2.0", "id": 2, "method": "tools/list"}'
```

ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:50:40 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда:
```sh
CALL_DATA='{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": { "name": "ping" }
}'

curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data "${CALL_DATA}"
```

ответ:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:50:45 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

в [transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) написано про хедеры `Accept` и `Content-Type`, и что нужно делать `POST` на `/mcp`

в [overview](https://modelcontextprotocol.io/specification/2026-07-28/basic) описано, что нужны разные id у запросов (в пункте 1.1), и что notification не должен иметь id (в пункте 1.3)

в [reference](https://modelcontextprotocol.io/specification/2025-11-25/schema) смотрел, какие поля должны быть в запросах (при инициализации про `clientInfo`, при вызове инструмента про `params`)

## 6. Поиск аудитории на localhost

- Вывод тестов:
```
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:
```
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
CALL_DATA='{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": { "name": "lookup_club_room", "arguments": { "club_id": "orbit" } }
}'

curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data "${CALL_DATA}"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:26:43 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```
CALL_DATA='{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": { "name": "lookup_club_room", "arguments": { "club_id": "ORBIT" } }
}'

curl http://127.0.0.1:8000/mcp -X POST --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data "${CALL_DATA}"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:27:32 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
