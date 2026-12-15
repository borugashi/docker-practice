# Воспроизводимое окружение для веб-приложения «To-Do List»

Практическая работа по курсу «Инструменты разработчика»: контейнеризация веб-приложения и базы данных PostgreSQL с помощью Docker и Docker Compose.

## Исходное приложение и внесённые изменения

За основу взят открытый учебный проект [shanibider/CRUD-PostgreSQL-Todo-List](https://github.com/shanibider/CRUD-PostgreSQL-Todo-List) — веб-приложение «Список задач» (To-Do List) с CRUD-операциями.

- **Стек:** Node.js (Express + шаблонизатор EJS) и PostgreSQL (`pg`).
- **HTTP-интерфейс:** главная страница `GET /` (чтение списка задач) и формы `POST /add`, `POST /edit`, `POST /delete`.

### Что добавлено и изменено для контейнеризации

- **`Dockerfile`** — двухстадийная сборка на базе `node:22-alpine`:
  - стадия `dependencies` копирует только `package.json` и `package-lock.json` и устанавливает production-зависимости (`npm ci --omit=dev`);
  - стадия `runtime` переносит готовые `node_modules` через `COPY --from=dependencies` и копирует только файлы, необходимые для работы приложения (`package.json`, `index.js`, `views/`, `public/`).
- **`.dockerignore`** — исключает из контекста сборки `.git`, `.gitignore`, локальный `node_modules`, `.env*`, `compose.yaml`, `README.md`, `queries.sql`, `Dockerfile` и `.dockerignore`.
- **`compose.yaml`** — описывает два сервиса (`app` и `db` на базе `postgres:16-alpine`), внутреннюю сеть Compose (порт БД `5432` на хост не публикуется), именованный том `pgdata`, проверку готовности БД (`healthcheck` с `pg_isready`), ожидание готовности (`depends_on` с `condition: service_healthy`) и автоматическую инициализацию схемы БД из `queries.sql` через `/docker-entrypoint-initdb.d/init.sql:ro,Z`.
- **`.env.example`** — шаблон переменных окружения с учебными значениями.
- **`index.js`** — удалена отладочная строка `console.log(String(process.env.DB_PASSWORD));`, выводившая пароль от БД в логи контейнера.

## Быстрый запуск

Требования на машине: Git, Docker и Docker Compose.

```bash
git clone https://github.com/borugashi/docker-practice
cd CRUD-PostgreSQL-Todo-List
docker compose up -d --build --wait
```

После завершения команды приложение доступно по адресу `http://localhost:3000`.

### Переменные окружения

В `compose.yaml` для всех переменных заданы значения по умолчанию, поэтому проект запускается на чистой копии без ручного создания `.env`. Чтобы переопределить параметры локально, скопируйте шаблон:

```bash
cp .env.example .env
```

| Переменная | Значение по умолчанию | Назначение |
|---|---|---|
| `PORT` | `3000` | Порт HTTP-сервера приложения |
| `DB_HOST` | `db` | Имя сервиса PostgreSQL во внутренней сети Compose |
| `DB_PORT` | `5432` | Порт PostgreSQL внутри сети Compose |
| `DB_USER` | `postgres` | Пользователь PostgreSQL |
| `DB_PASSWORD` | `postgres` | Пароль пользователя PostgreSQL |
| `DB_DATABASE` | `todolist` | Имя базы данных |

## Подтверждение результата экспериментами

### 1. Запуск из чистой копии

Репозиторий клонирован в отдельный каталог и запущен под новым именем Compose-проекта `todo-clean` для создания нового пустого тома.

**Команды:**

```bash
git clone ~/CRUD-PostgreSQL-Todo-List ~/todo-clean-test
cd ~/todo-clean-test
docker compose -p todo-clean up -d --build --wait
docker compose -p todo-clean ps
docker volume ls | grep pgdata
curl -i -X POST http://localhost:3000/add --data-urlencode "newItem=Проверка чистого запуска"
curl -s http://localhost:3000/ | grep "Проверка чистого запуска"
```

**Ключевые строки вывода:**

```text
[+] up 5/5
 ✔ Image todo-clean-app       Built
 ✔ Network todo-clean_default Created
 ✔ Volume todo-clean_pgdata   Created
 ✔ Container todo-clean-db-1  Healthy
 ✔ Container todo-clean-app-1 Healthy

NAME               IMAGE                SERVICE   STATUS                    PORTS
todo-clean-app-1   todo-clean-app       app       Up 30 seconds             0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp
todo-clean-db-1    postgres:16-alpine   db        Up 36 seconds (healthy)   5432/tcp

local     crud-postgresql-todo-list_pgdata
local     todo-clean_pgdata

HTTP/1.1 302 Found
Location: /

          Проверка чистого запуска
          <input id="input3" type="text" name="updatedItemTitle" value="Проверка чистого запуска" autocomplete="off"
```

**Объяснение:** одной командой поднялись оба сервиса, создалась изолированная сеть `todo-clean_default` и свежий том `todo-clean_pgdata`, а порт PostgreSQL `5432/tcp` остался доступен только внутри сети. Скрипт `queries.sql` автоматически создал таблицу `items` и две начальные записи (`id=1` и `id=2`), поэтому новая запись получила `id=3` и успешно прочиталась через HTTP.

---

### 2. Кэш сборки

Выполнена сборка образа, затем изменена только одна строка в `index.js` (удалён вывод пароля БД в консоль), после чего сборка повторена с `--progress=plain`.

**Команды:**

```bash
docker compose --progress=plain build
# удаление строки console.log(String(process.env.DB_PASSWORD)); в index.js
docker compose --progress=plain build
```

**Ключевые строки вывода (повторная сборка после правки `index.js`):**

```text
#7 [dependencies 2/4] WORKDIR /app
#7 CACHED

#8 [dependencies 4/4] RUN npm ci --omit=dev
#8 CACHED

#9 [runtime 3/7] COPY --from=dependencies /app/node_modules ./node_modules
#9 CACHED

#10 [dependencies 3/4] COPY package.json package-lock.json ./
#10 CACHED

#11 [runtime 4/7] COPY package.json ./
#11 CACHED

#12 [runtime 5/7] COPY index.js ./
#12 DONE 0.0s

#13 [runtime 6/7] COPY views ./views
#13 DONE 0.0s

#14 [runtime 7/7] COPY public ./public
#14 DONE 0.0s
```

**Объяснение:** поскольку копирование `package.json` / `package-lock.json` и установка зависимостей (`RUN npm ci --omit=dev`) вынесены до копирования исходного кода, вся стадия `dependencies` и перенос `node_modules` взяты из кэша (`CACHED`). Заново выполнились только шаг копирования изменённого `index.js` и следующие за ним слои стадии `runtime`.

---

### 3. Пересоздание окружения (сохранение данных)

Создана запись через HTTP, затем контейнеры и сеть полностью удалены командой `docker compose down` (без флага `-v`) и запущены заново.

**Команды:**

```bash
curl -i -X POST http://localhost:3000/add --data-urlencode "newItem=Тест сохранения тома"
curl -s http://localhost:3000/ | grep "Тест сохранения тома"
docker compose down
docker compose up -d --wait
curl -s http://localhost:3000/ | grep "Тест сохранения тома"
docker volume ls | grep pgdata
```

**Ключевые строки вывода:**

```text
HTTP/1.1 302 Found
Location: /

          Тест сохранения тома
          <input id="input6" type="text" name="updatedItemTitle" value="Тест сохранения тома" autocomplete="off"

[+] down 3/3
 ✔ Container crud-postgresql-todo-list-app-1 Removed
 ✔ Container crud-postgresql-todo-list-db-1  Removed
 ✔ Network crud-postgresql-todo-list_default Removed

[+] up 3/3
 ✔ Network crud-postgresql-todo-list_default Created
 ✔ Container crud-postgresql-todo-list-db-1  Healthy
 ✔ Container crud-postgresql-todo-list-app-1 Healthy

          Тест сохранения тома
          <input id="input6" type="text" name="updatedItemTitle" value="Тест сохранения тома" autocomplete="off"

local     crud-postgresql-todo-list_pgdata
```

**Объяснение:** после полного пересоздания контейнеров и сети запись «Тест сохранения тома» (`id=6`) осталась доступна через HTTP. Данные PostgreSQL сохранил именованный том `crud-postgresql-todo-list_pgdata`, который не удаляется командой `docker compose down`.

---

### 4. Недоступность СУБД

Остановлен только сервис `db`, выполнен запрос к приложению, проведена диагностика состояния и логов, затем база запущена обратно и работа приложения восстановлена.

**Команды:**

```bash
docker compose stop db
curl -i --max-time 5 http://localhost:3000/
docker compose ps -a
docker compose logs --tail=30 app
docker compose start db
curl -i --max-time 5 http://localhost:3000/
docker compose restart app
curl -i --max-time 5 http://localhost:3000/
```

**Ключевые строки вывода:**

```text
[+] stop 1/1
 ✔ Container crud-postgresql-todo-list-db-1 Stopped

curl: (7) Failed to connect to localhost:3000 after 0 ms: Could not connect to server

NAME                              SERVICE   STATUS
crud-postgresql-todo-list-app-1   app       Exited (1) 45 seconds ago
crud-postgresql-todo-list-db-1    db        Exited (0) 45 seconds ago

app-1  |   severity: 'FATAL',
app-1  |   code: '57P01',
app-1  |   routine: 'ProcessInterrupts'

[+] start 1/1
 ✔ Container crud-postgresql-todo-list-db-1 Started

curl: (7) Failed to connect to localhost:3000 after 0 ms: Could not connect to server

# после docker compose restart app:
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
...
          Тест сохранения тома
```

**Объяснение:** исходное приложение использует одиночный `pg.Client` без обработчика ошибок соединения и автоматического переподключения. При остановке PostgreSQL сервер БД разорвал соединение с кодом `57P01` (`admin_shutdown`), необработанная ошибка завершила процесс Node.js (`Exited (1)`), и `localhost:3000` перестал принимать подключения. После запуска БД (`docker compose start db`) приложению потребовался перезапуск (`docker compose restart app`), после чего сервис снова вернул `200 OK` со всеми сохранёнными задачами.
