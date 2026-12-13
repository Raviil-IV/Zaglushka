# Study Dashboard — заглушка о переезде

Статическая страница в тёмной теме Study Dashboard, которая сообщает пользователям
о переезде сайта на новый адрес `http://213.158.1.164:8080` и о дате отключения
текущего сервера — 9 января 2027 года.

## Запуск

```sh
docker compose up -d --build
```

Страница откроется на `http://localhost:8081` (порт настраивается переменной `PORT`):

```sh
PORT=80 docker compose up -d --build
```

Остановка:

```sh
docker compose down
```

## Структура

| Файл                 | Назначение                                        |
| -------------------- | ------------------------------------------------- |
| `index.html`         | Разметка страницы                                 |
| `styles.css`         | Стили (цвета взяты из тёмной темы Study Dashboard)|
| `nginx.conf`         | Конфиг nginx: gzip, no-cache, security-заголовки  |
| `Dockerfile`         | Образ `nginx:1.27-alpine` со статикой и healthcheck |
| `docker-compose.yml` | Запуск контейнера, публикация порта               |

## Правки

- Новый адрес — ссылки в `index.html` (`.address-value` и `.button`).
- Дата отключения — блок `.warning` в `index.html`.
