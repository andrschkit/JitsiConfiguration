# Jitsi Meet в Docker для `calls.uaz-rosatom.ru`

Ниже приведен рабочий вариант развертывания Jitsi Meet в Docker на отдельной виртуальной машине, которая находится на сервере. Схема предполагает:

- внешний `nginx` на сервере с публичным IP;
- отдельную ВМ с Docker, где запускается Jitsi;
- домен `calls.uaz-rosatom.ru`, который смотрит на внешний `nginx`;
- проксирование HTTP/HTTPS через `nginx` на ВМ;
- отдельный проброс медиатрафика `UDP/10000` до ВМ.

## 1. Что потребуется

- Linux ВМ под Jitsi;
- установленный `docker` и `docker compose plugin`;
- внешний сервер с публичным IP и `nginx`;
- DNS-запись `A` для `calls.uaz-rosatom.ru`;
- возможность настроить firewall/NAT между интернетом, сервером и ВМ;
- открытый `UDP/10000` до ВМ.

## 2. Рекомендуемая схема сети

Пример:

- `calls.uaz-rosatom.ru` -> публичный IP сервера с `nginx`;
- `nginx` на сервере -> прокси на ВМ `10.10.10.20:8000`;
- медиатрафик `UDP/10000` из интернета -> проброс/NAT до ВМ `10.10.10.20:10000/udp`.

Это важный момент: `nginx` обрабатывает только веб-трафик (`80/443`). Аудио и видео Jitsi идут не через `nginx`, а напрямую в `JVB` по `UDP/10000`. Если не настроить этот проброс, интерфейс Jitsi будет открываться, но у внешних пользователей могут не работать звук и видео.

## 3. Какие файлы уже подготовлены

В каталоге проекта созданы:

- `docker-compose.yml` — стек Jitsi;
- `.env` — переменные окружения;
- `JITSI_DOCKER_GUIDE.md` — эта инструкция.

## 4. Что обязательно изменить в `.env`

Перед запуском проверьте и при необходимости скорректируйте:

- `PUBLIC_URL=https://calls.uaz-rosatom.ru`
- `JVB_ADVERTISE_IPS=203.0.113.10`

`JVB_ADVERTISE_IPS` должен содержать именно тот внешний публичный IP, по которому браузеры пользователей будут отправлять медиатрафик. Если у вас схема `Интернет -> сервер -> NAT -> ВМ`, то здесь указывается внешний IP сервера, а не внутренний IP ВМ.

Остальные XMPP-домены уже настроены под `calls.uaz-rosatom.ru`.

## 5. Установка Docker на ВМ

Если Docker еще не установлен, на Ubuntu/Debian можно использовать:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

## 6. Развертывание на ВМ

Скопируйте файлы в каталог на ВМ, например `/opt/jitsi`, затем выполните:

```bash
cd /opt/jitsi
docker compose pull
docker compose up -d
docker compose ps
```

Для просмотра логов:

```bash
docker compose logs -f
```

## 7. Регистрация пользователей

В текущей конфигурации включена внутренняя аутентификация:

- `ENABLE_AUTH=1`
- `AUTH_TYPE=internal`
- `ENABLE_GUESTS=1`

Это означает:

- зарегистрированные пользователи могут создавать и открывать комнаты;
- незарегистрированные пользователи смогут зайти только после того, как в комнату войдет авторизованный пользователь.

### Создание первого администратора

После запуска контейнеров выполните на ВМ:

```bash
cd /opt/jitsi
docker compose exec prosody prosodyctl --config /config/prosody.cfg.lua register admin calls.uaz-rosatom.ru "StrongAdminPasswordHere"
```

### Создание обычного пользователя

```bash
cd /opt/jitsi
docker compose exec prosody prosodyctl --config /config/prosody.cfg.lua register ivanov calls.uaz-rosatom.ru "StrongUserPasswordHere"
```

### Удаление пользователя

```bash
cd /opt/jitsi
docker compose exec prosody prosodyctl --config /config/prosody.cfg.lua unregister ivanov calls.uaz-rosatom.ru
```

Если нужно запретить вход гостям совсем, установите в `.env`:

```env
ENABLE_GUESTS=0
```

и затем перезапустите стек:

```bash
docker compose up -d
```

## 8. Настройка firewall и сетевых правил

На уровне ВМ:

- открыть `8000/tcp` только от IP сервера с `nginx`;
- открыть `10000/udp` для внешнего трафика;
- не публиковать наружу лишние порты.

Пример для `ufw` на ВМ:

```bash
sudo ufw allow from 10.10.10.10 to any port 8000 proto tcp
sudo ufw allow 10000/udp
sudo ufw enable
```

Где `10.10.10.10` — внутренний IP сервера с `nginx`.

Если между интернетом и ВМ есть NAT/маршрутизация на основном сервере или гипервизоре, дополнительно нужен проброс:

- `80/tcp` и `443/tcp` не на ВМ, а на внешний `nginx`;
- `10000/udp` на публичном сервере -> на ВМ `10000/udp`.

Именно этот проброс критичен для работы звонков из внешней сети.

## 9. Настройка DNS

Создайте DNS-запись:

```text
calls.uaz-rosatom.ru  A  <PUBLIC_IP_СЕРВЕРА_С_NGINX>
```

Важно:

- домен должен смотреть на сервер с `nginx`, а не напрямую на ВМ;
- `JVB_ADVERTISE_IPS` должен содержать тот же публичный IP, по которому клиенты смогут достучаться до медиапорта `UDP/10000`.

## 10. Конфигурация `nginx` на внешнем сервере

Ниже пример конфигурации, в которой:

- `nginx` принимает внешний HTTPS;
- TLS завершается на `nginx`;
- запросы проксируются на ВМ `10.10.10.20:8000`;
- корректно проксируются WebSocket-маршруты `/xmpp-websocket` и `/colibri-ws`.

Пример файла `/etc/nginx/conf.d/calls.uaz-rosatom.ru.conf`:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name calls.uaz-rosatom.ru;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name calls.uaz-rosatom.ru;

    ssl_certificate     /etc/letsencrypt/live/calls.uaz-rosatom.ru/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/calls.uaz-rosatom.ru/privkey.pem;

    proxy_read_timeout 3600;
    proxy_send_timeout 3600;
    proxy_connect_timeout 60;

    location /xmpp-websocket {
        proxy_pass http://10.10.10.20:8000/xmpp-websocket;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_buffering off;
    }

    location /colibri-ws {
        proxy_pass http://10.10.10.20:8000/colibri-ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_buffering off;
    }

    location / {
        proxy_pass http://10.10.10.20:8000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

После добавления конфигурации:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 11. Что еще нужно сделать на внешнем сервере

Кроме `nginx`, на внешнем сервере надо обеспечить прохождение `UDP/10000` до ВМ. Сам `nginx` это не делает.

То есть должна быть отдельная сетевая настройка:

- DNAT/port-forward `PUBLIC_IP:10000/udp` -> `10.10.10.20:10000/udp`;
- разрешение forwarding/firewall для этого трафика.

Без этого веб-интерфейс откроется, но реальный медиатрафик конференций будет работать нестабильно или не будет работать вообще.

## 12. Проверка после запуска

Проверьте по шагам:

1. `https://calls.uaz-rosatom.ru` открывается снаружи.
2. Авторизация проходит под зарегистрированным пользователем.
3. Создается новая комната.
4. Два внешних пользователя видят и слышат друг друга.
5. В браузере нет ошибок WebSocket по `/xmpp-websocket` и `/colibri-ws`.
6. На ВМ слушается `UDP/10000`.

Проверка прослушивания порта на ВМ:

```bash
sudo ss -ulpn | grep 10000
```

## 13. Возможные проблемы

### Открывается сайт, но нет аудио/видео

Чаще всего причины такие:

- не настроен проброс `UDP/10000` до ВМ;
- в `JVB_ADVERTISE_IPS` указан не тот внешний IP;
- firewall режет `UDP/10000`.

### Открывается сайт, но ошибки подключения в консоли браузера

Проверьте:

- корректно ли проксируются `/xmpp-websocket`;
- корректно ли проксируются `/colibri-ws`;
- передает ли `nginx` заголовок `X-Forwarded-Proto https`.

### Не удается войти под пользователем

Проверьте:

- действительно ли пользователь создан через `prosodyctl`;
- правильный ли домен использован при регистрации: `calls.uaz-rosatom.ru`;
- не забыли ли вы перезапустить контейнеры после изменения `.env`.

## 14. Команды сопровождения

Обновление образов:

```bash
cd /opt/jitsi
docker compose pull
docker compose up -d
```

Остановка:

```bash
cd /opt/jitsi
docker compose down
```

Перезапуск:

```bash
cd /opt/jitsi
docker compose restart
```

---

Если потребуется, следующим шагом можно добавить:

- отдельный `coturn` для клиентов из жестких корпоративных сетей;
- резервное копирование каталога `${CONFIG}`;
- ограничение доступа к `8000/tcp` только от IP reverse proxy.
