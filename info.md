# 🐳 Docker + Redis — Шпаргалка

## 📦 Основные понятия

### Image (образ)

* Это **шаблон приложения**
* Содержит всё: код, зависимости, окружение
* Пример: `redis:7-alpine`

👉 Аналог: установочный файл

---

### Container (контейнер)

* Запущенный экземпляр image
* То, что реально работает

👉 Аналог: запущенная программа

---

### Volume (том)

* Место для хранения данных
* Живёт отдельно от контейнера

👉 Контейнер удалили → данные остались

---

### Named Volume

```yaml
volumes:
  - redis_data:/data
```

* `redis_data` — имя volume в Docker
* `/data` — путь внутри контейнера

👉 Это значит:

Docker хранит данные Redis вне контейнера

---

## 🚀 Основные команды

### Запуск

```bash
docker compose up -d
```

### Проверить статус

```bash
docker compose ps
```

### Логи

```bash
docker compose logs
```

В реальном времени:

```bash
docker compose logs -f
```

---

### Проверка Redis

```bash
docker exec -it my-project-redis redis-cli ping
```

Ответ:

```bash
PONG
```

---

### Остановить

```bash
docker compose stop
```

### Запустить снова

```bash
docker compose start
```

### Перезапустить

```bash
docker compose restart
```

---

### Удалить контейнеры

```bash
docker compose down
```

### Удалить вместе с данными

```bash
docker compose down -v
```

---

## 💾 Работа с volume

### Список volume

```bash
docker volume ls
```

### Информация о volume

```bash
docker volume inspect redis_data
```

### Размер данных

```bash
docker run --rm -v redis_data:/data alpine du -sh /data
```

---

## 🧹 Очистка

### Удалить неиспользуемые контейнеры

```bash
docker container prune
```

### Удалить неиспользуемые образы

```bash
docker image prune
```

### Удалить неиспользуемые volume

```bash
docker volume prune
```

### Общая очистка

```bash
docker system prune
```

⚠️ Осторожно:

```bash
docker system prune -a --volumes
```

Удалит почти всё

---

## 🌐 Подключение к Redis

### Если приложение на Mac

```env
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Если приложение в Docker

```env
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## 🔌 Порты

```yaml
ports:
  - "6379:6379"
```

Формат:

```
HOST:CONTAINER
```

---

## 🧠 Ключевые идеи

* image → шаблон
* container → запущенный процесс
* volume → хранение данных
* service name (`redis`) → для связи контейнеров
* localhost ≠ docker container

---

## 📍 Где лежат данные

Docker сам управляет volume

Посмотреть путь:

```bash
docker volume inspect redis_data
```

---

## ⚡ Быстрый чек-лист

Запуск:

```bash
docker compose up -d
```

Проверка:

```bash
docker compose ps
```

Логи:

```bash
docker compose logs -f
```

Стоп:

```bash
docker compose down
```

Удалить всё:

```bash
docker compose down -v
```
