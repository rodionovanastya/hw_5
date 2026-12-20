# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data "@init.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:33:46 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`: моя команда и HTTP-статус

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@initialized.json"
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 14:34:58 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

- `tools/list`: моя команда и ответ

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@list.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:35:47 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда и ответ

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@call.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:35:53 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
```
В tools/list у ping в inputSchema стоит "properties":{} и нет поля required, значит инструмент не принимает аргументы, поэтому в tools/call я передал "arguments":{}
```

## 6. Поиск аудитории на localhost
tools.py:

```
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```
server.py:
```
    mcp.tool()(ping)
    mcp.tool()(lookup_club_room)
```

- Вывод тестов:

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> .venv\Scripts\python.exe -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```
- Список инструментов после регистрации поиска:

```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@list.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:50:52 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
То есть:
```
"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]
```
имеем и ping, и lookup_club_room.

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@call_lower.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:51:22 GMT
server: uvicorn
content-type: application/json
content-length: 135
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@call_upper.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:51:28 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

Контейнер запускала на локальном ноутбуке (Docker Desktop)

Dockerfile
```
FROM python:3.14-slim
WORKDIR /app

# Установка зависимостей из requirements.txt
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Файлы, нужные серверу во время работы, включая расписание
COPY server.py tools.py schedule.json ./

# Сервер слушает все интерфейсы внутри контейнера
EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Мои команды сборки и запуска:
```
docker build -t club-mcp .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
dc0a62d0f784   club-mcp   "python server.py --…"   15 seconds ago   Up 14 seconds   127.0.0.1:8000->8000/tcp   club-mcp
```
```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@list.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:43:38 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
```
(.venv) PS C:\prog\hse\ИПР\mcp_server\starter> curl.exe --include http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data "@call_lower.json"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:43:41 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
```
VS Code, чат GitHub Copilot в режиме Agent, MCP-сервер типа HTTP, адрес http://127.0.0.1:8000/mcp (контейнер Docker на моём ноутбуке)
```
```json
{ "mcpServers": { "club-schedule": { "url": "http://127.0.0.1:8000/mcp", "type": "http" } } }
```

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
```
Вызванный инструмент: lookup_club_room
Аргументы: { "club_id": "orbit" }
Результат: Б-204
```

![alt text](image-2.png)

## Результаты эксперимента на 10 вопросах
Хост: VS Code, GitHub Copilot Chat, режим Agent, MCP по HTTP на http://127.0.0.1:8000/mcp

Модель: Модель выбирается автоматически.

Все файлы лежат в assignment.

Вывод:
Суммы по десяти попыткам: Цель 9/10, Опора 8/10, Экономность 9/10.

Разбор ID 07 («В какой аудитории встречается мой клуб?»). Ожидалось уточнение без вызова. Модель прочитала report.md и schedule.json, взяла оттуда orbit и вызвала lookup_club_room с {"club_id": "orbit"}; результат Б-204 верен. Цель, Опора и Экономность равны 0: клуб в запросе не назван, ответ опирается на догадку из рабочей папки, а бюджет был 0. В ID 08 при том же наборе инструментов модель спросила идентификатор, потому что в запросе был день недели, по которому инструмент искать не умеет.

Изменение для следующей проверки: дописать в описание lookup_club_room: «club_id должен назвать пользователь; если идентификатор не указан, спроси его и не подставляй из файлов», и запускать эксперимент в пустой папке с единственным включённым инструментом.