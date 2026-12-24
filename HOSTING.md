# Club Voice на VPS с Ubuntu

Этот способ подходит, если сервер должен работать круглосуточно на арендованной машине. Для запуска у себя дома есть [инструкция по Tailscale](https://github.com/kreeengvarotske/club-voice-downloads#tailscale).

## 1. Подготовьте VPS

- Выберите **Ubuntu 24.04 LTS или новее, x86_64**. Архив рассчитан на Linux x86_64 с glibc 2.34 или новее.
- В DNS создайте запись **A** для своего домена, указывающую на публичный IPv4 VPS. В командах ниже замените `voice.example.com` своим доменом. Для подключения игроки будут вводить это имя. Для варианта ниже дождитесь, пока DNS обновится.
- В firewall хостинга разрешите входящий **UDP 40772** для Club Voice и **TCP 80** для подтверждения домена и продления сертификата Certbot. Сохраните доступ по SSH. Если UFW уже включён на сервере, откройте те же порты и там.

```bash
sudo ufw allow 40772/udp
sudo ufw allow 80/tcp
```

[Справка Ubuntu по UFW](https://documentation.ubuntu.com/server/how-to/security/firewalls/)

## 2. Скачайте сервер и получите сертификат

Подключитесь к VPS по SSH. Для нового сервера, на котором порт 80 свободен, выполните:

```bash
sudo apt update
sudo apt install -y ca-certificates curl openssl certbot
install -d -m 700 ~/club-voice-install
cd ~/club-voice-install

base=https://github.com/kreeengvarotske/club-voice-downloads/releases/download/v0.1.1
curl -fLO "$base/Club-Voice-Server-Linux-x86_64.tar.gz"
curl -fLO "$base/SHA256-Linux-x86_64.txt"
sha256sum -c SHA256-Linux-x86_64.txt
tar -xzf Club-Voice-Server-Linux-x86_64.tar.gz

domain=voice.example.com
sudo certbot certonly --standalone --cert-name "$domain" -d "$domain"
```

Если VPS уже держит сайт на порту 80, используйте подходящий способ Certbot для существующего сайта. [Руководство Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html)

## 3. Установите сервер как службу

В том же SSH-сеансе, из папки `~/club-voice-install`:

```bash
sudo install -m 0755 club-voice-host /usr/local/bin/club-voice-host
sudo install -d -m 0700 /etc/club-voice
sudo sh -ec '
  umask 077
  for secret in server-password owner-password; do
    file="/etc/club-voice/$secret.txt"
    if [ ! -e "$file" ]; then openssl rand -hex 24 > "$file"; fi
  done
'
sed \
  -e "s|/etc/club-voice/fullchain.pem|/etc/letsencrypt/live/$domain/fullchain.pem|" \
  -e "s|/etc/club-voice/privkey.pem|/etc/letsencrypt/live/$domain/privkey.pem|" \
  club-voice.service > club-voice-installed.service
sudo install -m 0644 club-voice-installed.service /etc/systemd/system/club-voice.service
sudo systemd-analyze verify /etc/systemd/system/club-voice.service
sudo systemctl daemon-reload
sudo systemctl enable --now club-voice.service
sudo systemctl status club-voice.service --no-pager
sudo ss -ulnp 'sport = :40772'
```

Если в статусе `active (running)` и открыт UDP 40772, служба запущена. Она продолжит работу после закрытия SSH и запустится после перезагрузки VPS. Для диагностики используйте `sudo journalctl -u club-voice.service -n 50 --no-pager`.

## 4. Подключитесь из Club Voice

- Введите свой домен с портом, например `voice.example.com:40772`, и ник.
- Гостевой пароль можно прочитать через `sudo cat /etc/club-voice/server-password.txt`. Передавайте его лично.
- Для первого входа владельцем откройте **Дополнительные параметры подключения → Пароль владельца**. Пароль хранится в `/etc/club-voice/owner-password.txt` и читается через `sudo cat /etc/club-voice/owner-password.txt`. Берегите его. Публичный сертификат проверяется автоматически.
- Проверьте с другого подключения к интернету, например через мобильную точку доступа. Войдите в одну комнату, отправьте сообщение и проверьте голос в обе стороны.

**Открытый вход по нику.** Выполните `sudo systemctl edit club-voice.service` и добавьте:

```ini
[Service]
Environment=CLUB_VOICE_OPEN_JOIN=1
```

Затем выполните `sudo systemctl restart club-voice.service`. Гости оставляют поле пароля пустым. Пароль владельца и ограничения комнат продолжают действовать. Чтобы вернуть гостевой пароль, удалите добавленную строку из переопределения и снова перезапустите службу.

## 5. Как сменить пароль владельца

Если у кого-то могла оказаться копия привязанного профиля владельца, сначала войдите владельцем и нажмите **Управление сервером → Роли → Создать или изменить роли → Отозвать автоматический вход владельца**. Этот шаг сбрасывает сохранённую привязку. Смена пароля сама по себе её не отзывает.

На VPS выполните команды ниже. Новый пароль генерируется случайно и записывается в отдельный файл с доступом только для root. Перезапуск прервёт текущие звонки.

```bash
sudo sh -ec '
  umask 077
  file=$(mktemp /etc/club-voice/.owner-password.XXXXXX)
  openssl rand -hex 24 > "$file"
  mv -f "$file" /etc/club-voice/owner-password.txt
'
sudo systemctl restart club-voice.service
sudo systemctl is-active club-voice.service
sudo cat /etc/club-voice/owner-password.txt
```

Введите новый пароль в поле **Пароль владельца**. На личном ПК при желании снова нажмите **Запомнить этот профиль владельца**. Для смены гостевого пароля примените ту же процедуру к `server-password.txt` с другим случайным значением. При открытом входе гостевой пароль не проверяется.

## 6. Продление сертификата, резервная копия и обновление

Certbot продлевает сертификат, когда его таймер включён. Проверьте это командой `systemctl list-timers certbot.timer` и выполните `sudo certbot renew --dry-run`. Служба Club Voice получает новую копию сертификата после перезапуска.

Чтобы перезапускать службу автоматически после успешного продления, создайте файл `/etc/letsencrypt/renewal-hooks/deploy/club-voice` через `sudoedit` с таким содержимым. Замените домен своим.

```sh
#!/bin/sh
if [ "$RENEWED_LINEAGE" = /etc/letsencrypt/live/voice.example.com ]; then
    systemctl try-restart club-voice.service
fi
```

Сделайте его исполняемым командой `sudo chmod 0755 /etc/letsencrypt/renewal-hooks/deploy/club-voice`. Перезапуск отключит активных участников. [Справка Certbot о хуках](https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates)

Перед обновлением остановите службу, сохраните копию бинарника и каталогов `/etc/club-voice`, `/var/lib/club-voice` и файлов настройки службы. У systemd путь `/var/lib/club-voice` может быть ссылкой. Сохраните данные, на которые она указывает, вместе с разрешениями. В копии будут секреты и история чата, держите её закрытой. Затем установите новый бинарник через `sudo install -m 0755 club-voice-host /usr/local/bin/club-voice-host` и запустите службу командой `sudo systemctl start club-voice.service`. Проверьте вход и убедитесь, что сохранились комнаты и роли.

[Вернуться к загрузкам и инструкции](https://github.com/kreeengvarotske/club-voice-downloads)

