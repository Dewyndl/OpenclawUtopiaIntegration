
## 1. Установка OpenClaw

macOS / Linux /
```
curl -fsSL https://openclaw.ai/install.sh | bash
```

Windows (PowerShell)
```
iwr -useb https://openclaw.ai/install.ps1 | iex
```

Установщик сам проверит и установит Node.js 22+, затем установит `openclaw` глобально.

### Проверка установки

```bash
openclaw --version
openclaw doctor
```

`doctor` покажет если есть какие-то проблемы с установкой или конфигурацией.



## 2. Настройка клиента Utopia

### Включить API

1. Открыть Tools -> Settings -> API
2. Включить тумблер Enable API
3. Запомнить:
   - HTTP Port (например `20000`)
   - Listen IP (например `127.0.0.1`)
4. Нажать Add token, дать имя (например `openclaw`), скопировать токен


### Узнать свой публичный ключ

Публичный ключ нужен для добавления в список разрешённых отправителей.

1. File -> My Profile
2. Скопировать Pblic Key - строка из 64 символов

## 3. Установка плагина Utopia

Метод установки зависит от способа передачи плагина. На текущем этапе - установка из архива.

### Установка из архива

1. Скачать и распаковать архив `utopia.zip` в openclaw/extensions/utopia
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
