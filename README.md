<p align="center">
  <h1 align="center">MTProxyMax</h1>
  <p align="center"><b>Продвинутый менеджер Telegram MTProto-прокси</b></p>
  <p align="center">
    Один скрипт. Полный контроль. Минимум лишних действий.
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/version-1.0.8-brightgreen" alt="Version"/>
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="License"/>
    <img src="https://img.shields.io/badge/engine-Rust_(telemt_3.x)-orange" alt="Engine"/>
    <img src="https://img.shields.io/badge/platform-Linux-lightgrey" alt="Platform"/>
    <img src="https://img.shields.io/badge/bash-4.2+-yellow" alt="Bash"/>
    <img src="https://img.shields.io/badge/docker-multi--arch-blue" alt="Docker"/>
  </p>
  <p align="center">
    <a href="#-быстрый-старт">Быстрый старт</a> &bull;
    <a href="#-возможности">Возможности</a> &bull;
    <a href="#-сравнение">Сравнение</a> &bull;
    <a href="#-telegram-бот-17-команд">Telegram-бот</a> &bull;
    <a href="#-справочник-cli">CLI</a> &bull;
    <a href="#-журнал-изменений">Изменения</a> &bull;
    <a href="https://www.samnet.dev/learn/networking/mtproto-proxy-telegram/">Полное руководство →</a>
  </p>
</p>

---

MTProxyMax — полнофункциональный менеджер Telegram MTProto-прокси на базе **Rust-движка telemt 3.x**. Он объединяет интерактивный TUI, полноценный CLI, Telegram-бота для удаленного управления, индивидуальный контроль доступа, мониторинг трафика, цепочки upstream-прокси, резервные копии, миграцию и автоматические обновления в одном bash-скрипте.

<img src="main.png" width="600" alt="Главное меню MTProxyMax"/>

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/SamNet-dev/MTProxyMax/main/install.sh)"
```

---

## Почему MTProxyMax?

Большинство MTProxy-инструментов дают только прокси и ссылку. MTProxyMax дает **платформу управления**:

- 🔐 **Несколько пользовательских секретов** с индивидуальными квотами, лимитами устройств и сроками действия
- 🏷️ **Теги и шаблоны** для групп пользователей и быстрого применения лимитов
- 📅 **Ежемесячный сброс квот** для подписочной модели доступа
- 🤖 **Telegram-бот с 17 командами** для управления с телефона
- 🗂️ **Репликация** конфигурации на slave-серверы через rsync+SSH
- 📦 **Миграция сервера** через export/import tarball
- 💾 **Зашифрованные бэкапы** AES-256 с политикой автоочистки
- 🖥️ **Интерактивный TUI**, чтобы не запоминать все команды
- 📊 **Prometheus-метрики** и реальные per-user счетчики трафика
- 🔗 **Proxy chaining** через SOCKS5/SOCKS4 upstream
- 🚨 **Maintenance mode и IP banlist** для мягких перезапусков и блокировок
- 🩺 **Doctor, verify, audit log** для диагностики и истории изменений
- ⚙️ **Тюнинг движка** через whitelist-параметры без ручного TOML
- 🔄 **Auto-recovery и auto-rotate** для восстановления и ротации старых ключей
- 🐳 **Готовые Docker-образы**, установка занимает секунды
- 🌐 **Переключение языка CLI/TUI**: английский или русский

---

## 🚀 Быстрый старт

### Установка одной командой

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/SamNet-dev/MTProxyMax/main/install.sh)"
```

Интерактивный мастер проведет через настройку порта, домена, первого пользовательского секрета и, при желании, Telegram-бота.

### Ручная установка

```bash
curl -fsSL https://raw.githubusercontent.com/SamNet-dev/MTProxyMax/main/mtproxymax.sh -o mtproxymax
chmod +x mtproxymax
sudo ./mtproxymax install
```

### После установки

```bash
mtproxymax             # Открыть интерактивный TUI
mtproxymax status      # Проверить состояние прокси
mtproxymax language ru # Переключить интерфейс на русский
```

---

## ✨ Возможности

### 🛡️ Обфускация FakeTLS V2

Трафик прокси выглядит как обычный HTTPS. Движок **FakeTLS V2** имитирует реальные TLS 1.3-сессии: профили доменов, наборы cipher suites, динамическую длину сертификатов и реалистичную фрагментацию TLS-записей. SNI указывает на маскирующий домен, например `cloudflare.com`, поэтому трафик выглядит как обычный веб-серфинг.

**Traffic masking** идет дальше: если сервер проверяет не-Telegram клиент, соединение проксируется к реальному маскирующему домену. Ответ выглядит так, как будто пришел от настоящего `cloudflare.com`.

### 👥 Управление несколькими секретами

Каждый пользователь получает отдельный **secret key** с понятной меткой:

- **Добавление и удаление** пользователей с hot-reload конфигурации
- **Временное отключение** доступа без удаления ключа
- **Ротация** секрета: новая ссылка, старая перестает работать
- **QR-коды** для быстрого шаринга в Telegram

### 🔒 Индивидуальный контроль доступа

Лимиты применяются на уровне движка:

| Лимит | Описание | Пример | Для чего полезно |
|-------|----------|--------|------------------|
| **Max Connections** | Одновременные TCP-соединения, примерно 3 на устройство | `15` | Ограничение устройств |
| **Max IPs** | Количество уникальных IP-адресов | `5` | Защита от шаринга |
| **Data Quota** | Общий лимит трафика | `10G`, `500M` | Fair usage |
| **Expiry Date** | Автоотключение после даты | `2026-12-31` | Временный доступ |

> **Совет:** одно приложение Telegram обычно открывает около **3 TCP-соединений**. Для ограничения устройств умножайте число устройств на 3: `conns 15` примерно равно 5 устройствам. IP-лимиты менее надежны из-за мобильного роуминга и общих Wi-Fi сетей, поэтому используйте их как дополнительную защиту.
>
> Трафик и квоты являются накопительными. Для ручного сброса используйте `mtproxymax secret reset-traffic <label>` или ротацию секрета.

```bash
mtproxymax secret setlimits alice 100 5 10G 2026-12-31
```

### 📋 Рецепты управления пользователями

<details>
<summary><b>Ограничить устройства на пользователя</b></summary>

```bash
mtproxymax secret setlimit alice conns 5     # Одно устройство с запасом
mtproxymax secret setlimit family conns 15   # Семья, примерно до 5 устройств
```

Если пользователь поделится ссылкой, второе устройство быстро упрется в лимит соединений.

</details>

<details>
<summary><b>Типовые уровни лимитов</b></summary>

| Сценарий | `conns` | `ips` (опционально) |
|----------|---------|---------------------|
| Один человек, одно устройство | `5` | `2` |
| Один человек, несколько устройств | `10` | `5` |
| Небольшая семья | `15` | `10` |
| Маленькая группа или офис | `30` | `50` |
| Публичная ссылка | `0` | `0` |

`0` означает без ограничений.

</details>

<details>
<summary><b>Временная ссылка</b></summary>

```bash
mtproxymax secret add shared-link
mtproxymax secret setlimits shared-link 50 30 10G 2026-06-01
```

После наступления даты истечения ссылка автоматически перестанет работать.

</details>

<details>
<summary><b>Персональные ключи</b></summary>

```bash
mtproxymax secret add alice
mtproxymax secret add bob
mtproxymax secret add charlie

# Каждый получает свою ссылку, доступ можно отозвать индивидуально
mtproxymax secret setlimit alice conns 10
mtproxymax secret setlimit bob conns 5
mtproxymax secret setlimit charlie conns 15
```

</details>

<details>
<summary><b>Отключить, перевыпустить, удалить</b></summary>

```bash
mtproxymax secret disable bob    # Временно отключить
mtproxymax secret enable bob     # Вернуть доступ

mtproxymax secret rotate alice   # Новый ключ, старая ссылка больше не работает

mtproxymax secret remove bob     # Полное удаление
```

</details>

### 🤖 Telegram-бот (17 команд)

Управление прокси с телефона. Настройка занимает около минуты:

```bash
mtproxymax telegram setup
```

| Команда | Описание |
|---------|----------|
| `/mp_status` | Статус прокси, uptime, соединения |
| `/mp_secrets` | Список пользователей и активных соединений |
| `/mp_link` | Ссылка прокси и QR-код |
| `/mp_add <label>` | Добавить пользователя |
| `/mp_remove <label>` | Удалить пользователя |
| `/mp_rotate <label>` | Перевыпустить ключ |
| `/mp_enable <label>` | Включить пользователя |
| `/mp_disable <label>` | Отключить пользователя |
| `/mp_limits` | Показать лимиты |
| `/mp_setlimit <label> <conns> <ips> <quota> [expires]` | Задать лимиты |
| `/mp_traffic` | Сводка трафика |
| `/mp_health` | Диагностика |
| `/mp_restart` | Перезапуск прокси |
| `/mp_update` | Обновление |
| `/mp_upstreams` | Upstream-прокси |
| `/mp_backup` | Создать бэкап |
| `/mp_help` | Справка |

### 🗂️ Репликация

MTProxyMax умеет синхронизировать конфигурацию с master на slave-серверы через rsync+SSH:

```bash
# На master
mtproxymax replication setup
mtproxymax replication add slave.example.com 22 eu-slave
mtproxymax replication enable
mtproxymax replication sync

# На slave
mtproxymax replication setup
```

Что синхронизируется:

- Секреты, лимиты, теги, шаблоны, banlist, профили
- Конфигурация движка и generated TOML
- Службы перезапускаются только при изменениях
- `settings.conf`, SSH-ключи, бэкапы и логи не перетираются

### 🔗 Proxy chaining

Можно отправлять исходящий трафик через SOCKS5/SOCKS4 или direct-upstream:

```bash
# 20% через Cloudflare WARP
mtproxymax upstream add warp socks5 127.0.0.1:40000 "" "" 20

# Через резервный VPS
mtproxymax upstream add backup socks5 backup.example.com:1080 user pass 10

# Хостнеймы поддерживаются и резолвятся движком
mtproxymax upstream test backup
```

### 📊 Мониторинг трафика

```bash
mtproxymax traffic
mtproxymax connections
mtproxymax metrics
mtproxymax metrics live 5
```

Показываются активные соединения, суммарный трафик, per-user статистика, состояние upstream и health-метрики движка.

### 🌍 Геоблокировка

```bash
mtproxymax geoblock add IR
mtproxymax geoblock remove IR
mtproxymax geoblock list
mtproxymax geoblock clear
```

### 💰 Ad-tag монетизация

```bash
mtproxymax adtag set <32-hex-ad-tag>
mtproxymax adtag view
mtproxymax adtag remove
```

### ⚙️ Управление движком

```bash
mtproxymax engine status
mtproxymax engine rebuild
mtproxymax rebuild
mtproxymax update
```

### 🌐 Пользовательские Telegram URL

Полезно для регионов, где `core.telegram.org` недоступен:

```bash
mtproxymax tg-urls get
mtproxymax tg-urls set secret https://mirror.example.com/getProxySecret
mtproxymax tg-urls set config-v4 https://mirror.example.com/getProxyConfig
mtproxymax tg-urls clear
```

### 🩺 Doctor и диагностика

```bash
mtproxymax doctor
mtproxymax verify
mtproxymax health
mtproxymax port-check
mtproxymax speedtest
```

### 💾 Профили конфигурации

```bash
mtproxymax profile save production
mtproxymax profile list
mtproxymax profile load production
mtproxymax profile delete old-profile
```

### 📦 Массовые операции и поиск

```bash
mtproxymax secret add-batch alice bob charlie
mtproxymax secret remove-batch old1 old2
mtproxymax secret search alice
mtproxymax secret top traffic 10
mtproxymax secret sort traffic
mtproxymax secret generate-links html
```

### 🏷️ Теги и шаблоны

```bash
mtproxymax secret tag alice premium,eu
mtproxymax secret list --tag premium

mtproxymax template save family 15 10 50G 2026-12-31 "family plan"
mtproxymax secret add --template family alice
mtproxymax template list
```

### 📅 Ежемесячный сброс квоты и авторотация

```bash
# Сброс счетчика конкретного секрета в день N каждого месяца
mtproxymax secret quota-reset alice 1
mtproxymax secret quota-reset alice off

# Глобальная авторотация секретов старше N дней
mtproxymax auto-rotate 30
mtproxymax auto-rotate off

# Массовая ротация с preview
mtproxymax secret rotate --all --dry-run
```

### 🚨 Maintenance mode и IP banlist

```bash
mtproxymax maintenance on
mtproxymax maintenance off
mtproxymax maintenance status

mtproxymax ban 203.0.113.10
mtproxymax ban 198.51.100.0/24
mtproxymax bans
mtproxymax unban 203.0.113.10
```

### 💾 Бэкапы и миграция

```bash
mtproxymax backup
mtproxymax backup --encrypt
mtproxymax backups
mtproxymax restore <backup_file>
mtproxymax backup autoclean 30
```

```bash
# На старом сервере
mtproxymax migrate export

# На новом сервере
mtproxymax migrate import mtproxymax-migrate-YYYYMMDD.tar.gz
```

### ⚙️ Тюнинг движка

```bash
mtproxymax tune list
mtproxymax tune get fake_cert_len
mtproxymax tune set fake_cert_len 4096
mtproxymax tune clear fake_cert_len
mtproxymax tune clear all
```

### ✅ Verify и audit log

```bash
mtproxymax verify
mtproxymax history
mtproxymax history 100
```

### 🐚 Bash completion

```bash
sudo mtproxymax completion > /etc/bash_completion.d/mtproxymax
source /etc/bash_completion.d/mtproxymax

# Теперь работает: mtproxymax <TAB> и mtproxymax secret <TAB>
```

---

## 📊 Сравнение

### MTProxyMax и другие решения

| Возможность | **MTProxyMax** | **mtg v2** (Go) | **Official MTProxy** (C) | **Bash installers** |
|-------------|----------------|-----------------|--------------------------|---------------------|
| FakeTLS / TLS fronting | ✅ FakeTLS V2 | ✅ | ⚠️ ограниченно | ⚠️ зависит от сборки |
| Multi-user secrets | ✅ | ⚠️ | ⚠️ | ⚠️ |
| Per-user квоты | ✅ | ❌ | ❌ | ❌ |
| Per-user traffic stats | ✅ | ❌ | ❌ | ❌ |
| Telegram-бот | ✅ | ❌ | ❌ | ⚠️ редко |
| TUI | ✅ | ❌ | ❌ | ⚠️ базовый |
| Proxy chaining | ✅ | ⚠️ | ❌ | ❌ |
| Репликация master/slave | ✅ | ❌ | ❌ | ❌ |
| Зашифрованные бэкапы | ✅ | ❌ | ❌ | ⚠️ |
| Автообновление | ✅ | ❌ | ❌ | ⚠️ |
| Doctor/verify/audit | ✅ | ❌ | ❌ | ❌ |
| Русский/английский интерфейс | ✅ | ❌ | ❌ | ❌ |

<details>
<summary><b>Почему не mtg?</b></summary>

`mtg` — отличный компактный прокси-движок, но это не платформа управления. Если вам нужен один публичный proxy-link, его может быть достаточно. Если нужны пользователи, лимиты, квоты, бэкапы, Telegram-бот, аудит и удобное администрирование, MTProxyMax закрывает больше сценариев.

</details>

<details>
<summary><b>Почему не официальный MTProxy?</b></summary>

Официальный MTProxy важен исторически, но его сложнее администрировать, а многие современные функции придется собирать вокруг него вручную. MTProxyMax использует современный Rust-движок telemt и автоматизирует всю операционную часть.

</details>

<details>
<summary><b>Почему не простой bash-installer?</b></summary>

Обычные install-скрипты помогают стартовать, но редко помогают управлять пользователями, квотами, мониторингом, бэкапами, миграцией и диагностикой. MTProxyMax остается полезен после установки.

</details>

---

## 🏗️ Архитектура

```text
┌───────────────────────────┐
│        mtproxymax         │
│  TUI + CLI + automation   │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│     settings/secrets      │
│ limits, tags, templates   │
└─────────────┬─────────────┘
              │ generates
              ▼
┌───────────────────────────┐
│      telemt config        │
│ /opt/mtproxymax/mtproxy   │
└─────────────┬─────────────┘
              │ mounted into Docker
              ▼
┌───────────────────────────┐
│   telemt Rust engine      │
│ FakeTLS, quotas, metrics  │
└─────────────┬─────────────┘
              │
              ├── Prometheus metrics
              ├── Telegram bot worker
              ├── backups / audit log
              └── replication sync
```

Основные данные хранятся в `/opt/mtproxymax`. Скрипт генерирует TOML-конфиг для telemt и запускает движок в Docker-контейнере.

---

## 📖 Справочник CLI

<details>
<summary><b>Управление прокси</b></summary>

```bash
mtproxymax start
mtproxymax stop
mtproxymax restart
mtproxymax status
mtproxymax status --json
mtproxymax logs
mtproxymax health
```

</details>

<details>
<summary><b>Пользовательские секреты</b></summary>

```bash
mtproxymax secret add <label> [secret]
mtproxymax secret add-batch <label1> <label2> ...
mtproxymax secret remove <label>
mtproxymax secret remove-batch <label1> <label2> ...
mtproxymax secret list
mtproxymax secret list --csv
mtproxymax secret rotate <label>
mtproxymax secret rotate --all [--dry-run]
mtproxymax secret link [label]
mtproxymax secret qr [label]
mtproxymax secret enable <label>
mtproxymax secret disable <label>
mtproxymax secret reenable <label>
```

```bash
mtproxymax secret limits [label]
mtproxymax secret setlimit <label> conns|ips|quota|expires <value> [--no-restart]
mtproxymax secret setlimits <label> <conns> <ips> <quota> [expires] [--no-restart]
mtproxymax secret reset-traffic <label|all>
mtproxymax secret quota-reset <label> <day|off>
```

```bash
mtproxymax secret info <label>
mtproxymax secret stats
mtproxymax secret sort [traffic|conns|date|name]
mtproxymax secret top [traffic|conns] [N]
mtproxymax secret search <query>
mtproxymax secret logs <label> [lines]
```

```bash
mtproxymax secret rename <old> <new>
mtproxymax secret clone <source> <new-label>
mtproxymax secret extend <label> <days>
mtproxymax secret bulk-extend <days>
mtproxymax secret disable-expired
mtproxymax secret export
mtproxymax secret import <file>
mtproxymax secret generate-links [txt|html]
mtproxymax secret archive <label>
mtproxymax secret unarchive <label>
mtproxymax secret archives
mtproxymax secret tag <label> <tag1,tag2>
mtproxymax secret untag <label>
mtproxymax secret tags [label]
```

</details>

<details>
<summary><b>Конфигурация</b></summary>

```bash
mtproxymax port [get|<number>]
mtproxymax ip [get|auto|<address>]
mtproxymax domain [get|clear|<host>]
mtproxymax language [get|set <en|ru>]
mtproxymax language ru
mtproxymax mask-backend [host:port]
mtproxymax mask-relay-bytes [N|0|clear]
mtproxymax tg-urls [get|set <field> <url>|clear]
mtproxymax adtag [set <hex>|remove|view]
mtproxymax config
```

</details>

<details>
<summary><b>Профили</b></summary>

```bash
mtproxymax profile save <name>
mtproxymax profile load <name>
mtproxymax profile list
mtproxymax profile delete <name>
```

</details>

<details>
<summary><b>Бэкапы, восстановление и миграция</b></summary>

```bash
mtproxymax backup
mtproxymax backups
mtproxymax restore <backup_file>

mtproxymax backup --encrypt
mtproxymax backup restore-encrypted <file.tar.gz.enc>
mtproxymax backup autoclean [days]

mtproxymax migrate export [file]
mtproxymax migrate import <file>
```

</details>

<details>
<summary><b>Telegram</b></summary>

```bash
mtproxymax telegram setup
mtproxymax telegram status
mtproxymax telegram test
mtproxymax telegram interval <hours>
mtproxymax telegram label <name>
mtproxymax telegram alerts <on|off>
mtproxymax telegram disable
mtproxymax telegram remove
mtproxymax notify <message>
```

</details>

<details>
<summary><b>Периодическое обслуживание</b></summary>

```bash
mtproxymax sweep
mtproxymax auto-rotate [N|off]
mtproxymax backup autoclean [days]
```

</details>

<details>
<summary><b>Репликация</b></summary>

```bash
mtproxymax replication setup
mtproxymax replication status
mtproxymax replication add <host> [port] [label]
mtproxymax replication remove <host_or_label>
mtproxymax replication list
mtproxymax replication enable
mtproxymax replication disable
mtproxymax replication sync
mtproxymax replication test [host_or_label]
mtproxymax replication logs
mtproxymax replication reset
mtproxymax replication promote
```

</details>

<details>
<summary><b>Безопасность и маршрутизация</b></summary>

```bash
mtproxymax upstream list
mtproxymax upstream add <name> <type> <host:port> [user] [pass] [weight] [iface]
mtproxymax upstream remove <name>
mtproxymax upstream enable <name>
mtproxymax upstream disable <name>
mtproxymax upstream test <name>
```

```bash
mtproxymax maintenance [on|off|status]
mtproxymax ban <ip|cidr>
mtproxymax unban <ip|cidr>
mtproxymax bans
```

```bash
mtproxymax geoblock add <country_code>
mtproxymax geoblock remove <country_code>
mtproxymax geoblock list
mtproxymax geoblock clear
mtproxymax sni-policy [mask|drop]
```

</details>

<details>
<summary><b>Мониторинг</b></summary>

```bash
mtproxymax traffic
mtproxymax connections
mtproxymax metrics
mtproxymax metrics live [seconds]
mtproxymax doctor
mtproxymax verify
mtproxymax port-check
mtproxymax speedtest
mtproxymax uptime
mtproxymax info
mtproxymax history [lines]
```

</details>

<details>
<summary><b>Движок и обновления</b></summary>

```bash
mtproxymax engine status
mtproxymax engine rebuild
mtproxymax rebuild
mtproxymax update
mtproxymax tune list|get|set|clear
mtproxymax completion
```

</details>

---

## 💻 Системные требования

| Требование | Детали |
|------------|--------|
| **ОС** | Ubuntu, Debian, CentOS, RHEL, Fedora, Rocky, AlmaLinux, Alpine |
| **Docker** | Устанавливается автоматически, если отсутствует |
| **RAM** | Минимум 256 MB |
| **Доступ** | Требуется root |
| **Bash** | 4.2+ |

---

## 📁 Файлы конфигурации

| Файл | Назначение |
|------|------------|
| `/opt/mtproxymax/settings.conf` | Настройки прокси, язык интерфейса, порты, домены, политики |
| `/opt/mtproxymax/secrets.conf` | Пользовательские ключи, лимиты, даты истечения |
| `/opt/mtproxymax/secrets_archive.conf` | Архивированные секреты |
| `/opt/mtproxymax/secrets_tags.conf` | Теги пользователей |
| `/opt/mtproxymax/secrets_quota_reset.conf` | Дни ежемесячного сброса квоты |
| `/opt/mtproxymax/templates.conf` | Шаблоны лимитов |
| `/opt/mtproxymax/tunings.conf` | Переопределения параметров движка |
| `/opt/mtproxymax/banlist.conf` | Заблокированные IP/CIDR |
| `/opt/mtproxymax/upstreams.conf` | Правила upstream-маршрутизации |
| `/opt/mtproxymax/instances.conf` | Конфиг multi-port инстансов |
| `/opt/mtproxymax/profiles/` | Сохраненные профили конфигурации |
| `/opt/mtproxymax/audit.log` | История изменений |
| `/opt/mtproxymax/connection.log` | Журнал активности пользователей |
| `/opt/mtproxymax/mtproxy/config.toml` | Сгенерированный конфиг telemt |
| `/opt/mtproxymax/backups/` | Автоматические бэкапы |

---

## 📋 Журнал изменений

### v1.0.8 — Engine v3.4.11, security hardening, persistent quotas

- Движок telemt v3.4.11: улучшения безопасности, производительности и наблюдаемости.
- Постоянное состояние per-user квот (`quota_state_path`) и endpoint runtime-сброса квоты.
- Улучшения TLS fronting: учет certificate budget, multi-domain TLS fetcher, health-метрики профилей.
- Защита API и metrics: constant-time авторизация, таймауты HTTP, bounded-соединения.
- `telegram interval <hours>` — изменение интервала отчетов после установки.
- `telegram label <name>` — изменение имени сервера в уведомлениях.
- `telegram alerts <on|off>` — включение и отключение down/recovery alert.
- TUI Telegram Bot menu получил настройки interval, label и alerts.
- Добавлена локализация README на русский и переключатель языка CLI/TUI: `mtproxymax language [get|set <en|ru>]`.

### v1.0.7 — tags, templates, migration, maintenance, IP banlist

- `secret tag/untag/tags` и `secret list --tag` для групп пользователей.
- `secret logs <label>` для per-user активности.
- `secret rotate --all` и `--dry-run` для массовой ротации.
- `secret quota-reset <label> <day>` для ежемесячного сброса квоты.
- CSV-вывод, шаблоны лимитов, авторотация, миграция, maintenance mode.
- IP banlist, AES-256 бэкапы, автоочистка бэкапов, `sweep`.
- `info`, `changelog`, `tune`, `verify`, `history`, `completion`, `speedtest`.

### v1.0.6 — profiles, archive, search, info, port-check

- `secret info`, `secret search`, `secret archive/unarchive`, `secret top`.
- Bulk export ссылок, `config`, `uptime`, `notify`, `port-check`.
- Профили конфигурации и `mask-backend`.
- Улучшения Telegram-бота, метрик и обработки non-TTY.

### v1.0.5 — Engine v3.4.8, clone, bulk-extend, doctor, stats

- Движок v3.4.8: bounded relay queues, TLS correctness, инфраструктурные URL Telegram.
- `secret clone`, `secret bulk-extend`, `secret extend`, import/export, stats.
- `connections`, `doctor`, предупреждения об истечении сроков, Fedora Docker fix.

### v1.0.4 — replication, Engine v3.3.39, metrics dashboard

- Master/slave репликация через rsync+SSH.
- Метрики движка: `mtproxymax metrics` и `metrics live`.
- Unknown SNI policy: `mask` или `drop`.
- `secret reset-traffic <label|all>`.

### v1.0.3 — quota enforcement, multi-port, hot-reload

- Notes, expiry warnings, quota auto-disable, JSON status.
- Connection log, backup/restore, multi-port instances, hot-reload.

### v1.0.2 — persistent traffic

- Счетчики трафика переживают перезапуски.
- Atomic writes, pre-stop flush, batched stats loading.

### v1.0.1 — batch secrets

- `secret add-batch` и `secret remove-batch`.

### v1.0.0 — первый релиз

- telemt 3.x Rust engine, TUI + CLI, multi-user secrets, FakeTLS, Telegram bot, proxy chaining, geo-blocking.

---

## 🙏 Благодарности

Проект построен поверх **telemt** — производительного MTProto proxy engine на Rust/Tokio. Обработка протокола, FakeTLS, traffic masking и enforcement per-user лимитов выполняются движком telemt.

---

## 📖 Документация и руководства

Подробные пошаговые материалы со скриншотами доступны на SamNet:

- **[Complete MTProto Proxy Setup Guide](https://www.samnet.dev/learn/networking/mtproto-proxy-telegram/)** — установка, пользователи, FakeTLS, Telegram-бот, proxy chaining, geo-blocking, replication, ad-tag.
- **[3X-UI Panel Setup Guide](https://www.samnet.dev/learn/networking/xui-setup/)** — если нужны VLESS/VMess/Reality/Trojan рядом с MTProto.
- **[Server Hardening Guide](https://www.samnet.dev/learn/security/server-hardening/)** — SSH hardening, firewall rules, fail2ban.
- **[iptables Cheat Sheet](https://www.samnet.dev/learn/cheatsheets/iptables-guide/)** — справочник firewall-правил.
- **[VPN Leak Test](https://www.samnet.dev/tools/vpn-leak-test/)** — проверка утечек IP.
- **[Port Scanner](https://www.samnet.dev/tools/port-scanner/)** — проверка доступности порта из интернета.

---

## 💖 Поддержать проект

Если MTProxyMax оказался полезен, можно поддержать разработку:

[**samnet.dev/donate**](https://www.samnet.dev/donate/)

---

## 📄 Лицензия

MIT License — подробности в [LICENSE](LICENSE).

**Движок telemt** (в составе Docker-образа) распространяется под [Telemt Public License 3 (TPL-3)](https://github.com/telemt/telemt/blob/main/LICENSE). Лицензия разрешает использование, распространение и модификацию с указанием авторства.

Copyright (c) 2026 SamNet Technologies
