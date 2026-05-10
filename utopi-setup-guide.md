# Инструкция: OpenClaw + плагин Utopia

---

## 1. Установка OpenClaw

### Запуск установщика

**macOS / Linux / WSL2:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

Установщик сам проверит и установит Node.js 22+, затем установит `openclaw` глобально.

### Проверка установки

```bash
openclaw --version
openclaw doctor
```

`doctor` покажет если есть какие-то проблемы с установкой или конфигурацией.

---

## 2. Настройка клиента Utopia

### Включить API

1. Открыть **Tools → Settings → API**
2. Включить тумблер **Enable API**
3. Запомнить:
   - **HTTP Port** (например `20000`)
   - **Listen IP** (например `127.0.0.1`)
4. Нажать **Add token**, дать имя (например `openclaw`), скопировать токен


### Узнать свой публичный ключ

Публичный ключ нужен для добавления в список разрешённых отправителей.

1. **File → My Profile**
2. Скопировать **Public Key** — строка из 64 символов

## 3. Установка плагина Utopia

Метод установки зависит от способа передачи плагина. На текущем этапе — установка из архива.

### Установка из архива

1. Скачать и распаковать архив `utopia.zip`
2. Открыть терминал внутри папки `utopia/`
3. Установить зависимости:
```
npm install --omit=dev
```
4. Установить плагин в OpenClaw:
```
openclaw plugins install --link .
```
5. Проверить что плагин ли подключён:
```
openclaw plugins list
```
В списке должен появиться utopia


## 4. Конфигурация канала Utopia
Конфигурация может быть задана либо через конфигурационный файл openclaw.json, либо в интерактивном режиме через терминал
### Вариант 1 - через openclaw.json
Открыть `~/.openclaw/openclaw.json`
Добавить в "channels" utopia. Итого файл будет выглядеть так если не было дополнительны данных в файле
```
{
  "channels": {
    "utopia": {
      "enabled": true,
      "apiToken": "API_TOKEN",
      "host": "ХОСТ_ИЗ_НАСТРОЕК_UTOPIA",
      "port": ПОРТ_ИЗ_НАСТРОЕК_UTOPIA(HTTP),
      "wsPort": 25000,
      "dmPolicy": "allowlist",
      "allowFrom": [
        "PUBKEY"
      ]
    }
  }
}
```
### Вариант 2 - через терминал
openclaw config set channels.utopia.enabled true
openclaw config set channels.utopia.apiToken "<UTOPIA_API_TOKEN>"
openclaw config set channels.utopia.host "127.0.0.1"
openclaw config set channels.utopia.port 20000
openclaw config set channels.utopia.wsPort 25000
openclaw config set channels.utopia.dmPolicy "pairing"

Настроить список публичных ключей пользователей от которых можно будет принимать сообщения
openclaw config set channels.utopia.allowFrom '["ПОЛЬЗОВАЕТЛЬСКИЙ_PUBKEY_64_СИМВОЛА"]'

## 5. Запуск Gateway

```
openclaw gateway
```

### Проверить что канал Utopia работает

```
openclaw channels status --probe
```

Ожидаемый вывод:
```
utopia      connected  pubkey: A1B2C3D4...
```


## 6. Добавить публичный ключ пользователя в allowlist OpenClaw

### Отправить тестовое сообщение

С **другого аккаунта Utopia** отправить личное сообщение на публичный ключ бота.

Если `dmPolicy` = `allowlist` — публичный ключ отправителя должен быть в `allowFrom`.

### Проверить логи gateway

```bash
openclaw gateway logs
```

Должны появиться записи вида:
```
[default] DM from A1B2C3D4...: Привет
[default] Sending reply to A1B2C3D4...
```

### Если используется политика `pairing`

Когда неизвестный пользователь пишет — он получает код. Одобрить его:

```bash
openclaw pairing list utopia
openclaw pairing approve utopia <КОД>
```

---

## 7. Решение проблем

### "Utopia API token not configured"
- Убедиться что `apiToken` задан в конфиге
- Проверить что токен совпадает с тем что в Utopia Settings → API

### "Utopia API HTTP error: 403"
- Токен неверный или истёк
- Пересоздать токен в Utopia Settings → API и обновить конфиг

### WebSocket постоянно переподключается
- Плагин переподключается автоматически с нарастающим интервалом (5с → 60с)
- Проверить что `wsPort` не занят другим процессом:
  ```bash
  lsof -i :25000
  ```
- Убедиться что Utopia Desktop запущен

### Сообщения не приходят
- Проверить что `dmPolicy` не равен `disabled`
- При `allowlist` — проверить что публичный ключ отправителя в `allowFrom`
- Временно поставить `dmPolicy: "open"` для диагностики

### Ответы не отправляются
- Проверить логи gateway на ошибки
- Убедиться что Utopia клиент доступен по `host:port`
- Запустить `openclaw channels status --probe`

### `openclaw: command not found` после установки
```bash
export PATH="$(npm prefix -g)/bin:$PATH"
```
Добавить в `~/.bashrc` или `~/.zshrc` для постоянного эффекта.

---

## 8. Отключение / Очистка

Удалить токен из конфига:

```bash
openclaw channels logout utopia
```

Канал перестанет работать до повторной настройки токена.

---

## Безопасность

- Никогда не коммитить `apiToken` в git
- Держать `host` на `127.0.0.1` если удалённый доступ не нужен
- Использовать `allowlist` или `pairing` в продакшене — не `open`
- Токен даёт полный доступ к Utopia клиенту — хранить как пароль

---

## Схема работы

```
Пользователь (Utopia)
    │
    │  Личное сообщение
    ▼
Utopia Desktop (локально)
    │
    │  WebSocket событие: newInstantMessage (:wsPort)
    ▼
Плагин OpenClaw Utopia
    │
    │  Передаёт в pipeline OpenClaw
    ▼
OpenClaw (обрабатывает, генерирует ответ)
    │
    │  sendInstantMessage через HTTP API (:port)
    ▼
Utopia Desktop (локально)
    │
    │  Доставляет сообщение
    ▼
Пользователь (Utopia)
```
