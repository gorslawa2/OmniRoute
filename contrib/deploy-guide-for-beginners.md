# Деплой контейнеров для новичков: от WSL до VPS с Rocky Linux

Привет! Ты хочешь научиться разворачивать свои приложения, упакованные в Docker-контейнеры, на удаленном сервере (VPS) с операционной системой Rocky Linux. Это руководство поможет тебе пройти весь путь от твоего компьютера (WSL) до рабочего сервера, используя простые шаги.

## О чем это руководство?

Представь, что твое приложение — это набор инструментов, а Docker — это специальный ящик, в который ты эти инструменты складываешь так, чтобы они работали одинаково везде. Мы научимся:

1.  **Упаковывать твои инструменты** (приложения) в Docker-образы.
2.  **Хранить эти "ящики"** (образы) в надежном месте — GitHub Container Registry (GHCR).
3.  **Автоматизировать процесс** упаковки и хранения с помощью CI/CD (GitHub Actions).
4.  **Переносить "ящики" на удаленный сервер** (VPS с Rocky Linux) и запускать их там с помощью `podman quadlet`.
5.  **Настраивать сеть** с помощью `nftables` (если нужно).

## Что тебе понадобится?

*   **GitHub аккаунт:** Нужен для хранения образов (GHCR) и настройки CI/CD (GitHub Actions).
*   **VPS с Rocky Linux:** Удаленный сервер, где будет работать твое приложение. У тебя должен быть к нему доступ по SSH.
*   **WSL (Windows Subsystem for Linux):** Твоя среда разработки на Windows, где ты будешь собирать образы. У тебя там должен быть установлен **Podman**.
*   **SSH-клиент:** Для подключения к VPS.
*   **Твой код приложения:** Который ты хочешь развернуть.
*   **Dockerfile:** Инструкция для Docker, как собрать образ твоего приложения.

---

## Компоненты, которые мы будем использовать:

*   **Docker/Podman:** Инструменты для создания и запуска контейнеров. Podman — это альтернатива Docker, работающая без необходимости root-прав.
*   **Docker-образ:** "Снимок" твоего приложения и его окружения. Готовый к запуску.
*   **GitHub Container Registry (GHCR):** Реестр для хранения твоих Docker-образов на GitHub.
*   **CI/CD (GitHub Actions):** Автоматизация сборки, тестирования и развертывания. Когда ты, например, загружаешь новый код, CI/CD автоматически собирает образ и отправляет его в GHCR.
*   **VPS (Virtual Private Server):** Твой удаленный сервер в интернете.
*   **Rocky Linux:** Операционная система на твоем VPS.
*   **`podman quadlet`:** Удобный способ запуска контейнеров на Linux, который позволяет описывать их в виде `.service` и `.container` файлов.
*   **`nftables`:** Инструмент для управления сетевыми правилами, аналог `iptables`. Помогает настроить, как контейнеры будут доступны извне.

---

## Шаг 1: Упаковываем образы и загружаем их в GHCR

Сначала нам нужно убедиться, что твои образы (например, Redis и твое основное приложение) готовы и загружены в GitHub Container Registry.

### 1.1. Подготовка локальных образов

Предположим, у тебя есть два образа:
*   `redis:7-alpine` (стандартный образ Redis)
*   `localhost/omniroute:base` (твой собранный образ приложения)

Тебе нужно будет авторизоваться в GHCR и переименовать (затегировать) эти образы, чтобы их можно было туда загрузить.

**Что нужно сделать:**

1.  **Получи токен доступа GitHub:**
    *   Зайди в свой аккаунт GitHub -> Settings -> Developer settings -> Personal access tokens -> Tokens (classic).
    *   Нажми "Generate new token".
    *   Дай ему понятное имя (например, `GHCR_DEPLOY_TOKEN`).
    *   Установи срок действия (например, 30 дней).
    *   В разделе "Select scopes" отметь галочкой `write:packages`. Это даст токену права на загрузку образов.
    *   Нажми "Generate token". **ВАЖНО:** Скопируй сгенерированный токен СРАЗУ ЖЕ. Он больше не будет показан. Сохрани его в безопасном месте.

2.  **Авторизуйся в Podman (в WSL):**
    Открой терминал WSL и выполни команду, заменив `ТВОЙ_ЛОГИН_GITHUB` на твой логин на GitHub:
    ```bash
    # WSL / Локально
    podman login ghcr.io -u ТВОЙ_ЛОГИН_GITHUB
    ```
    Когда спросят пароль, вставь твой сгенерированный Personal Access Token. Если все прошло успешно, ты увидишь сообщение об успешном входе.

3.  **Переименуй (затегируй) образы для GHCR:**
    Теперь нужно дать твоим локальным образам "адрес" в GHCR. Замени `ТВОЙ_ЛОГИН_GITHUB` на твой логин и `твой_образ_omniroute:тэг` на актуальное имя и тег твоего образа приложения.

    ```bash
    # WSL / Локально

    # Для образа Redis (используем стандартный тег alpine)
    podman tag docker.io/library/redis:7-alpine ghcr.io/ТВОЙ_ЛОГИН_GITHUB/redis:7-alpine

    # Для твоего образа приложения (замени 'твой_образ_omniroute:тэг' на актуальное имя)
    # Например, если образ называется 'omniroute:base', команда будет:
    # podman tag localhost/omniroute:base ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base
    podman tag localhost/omniroute:base ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base
    ```
    *   `podman tag <исходное_имя> <новое_имя>`: Эта команда создает "ярлык" (тег) для существующего образа.

4.  **Загрузи образы в GHCR:**
    Теперь отправляем наши "переименованные" образы в GHCR.

    ```bash
    # WSL / Локально

    # Загружаем образ Redis
    podman push ghcr.io/ТВОЙ_ЛОГИН_GITHUB/redis:7-alpine

    # Загружаем твой образ приложения
    podman push ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base
    ```
    *   `podman push <имя_образа>`: Отправляет образ в удаленный репозиторий.

    После выполнения этих команд твои образы будут доступны в твоем GitHub Container Registry.

---

## Шаг 2: Подготовка VPS с Rocky Linux

Теперь переходим к серверу, где все будет работать.

### 2.1. Подключение к VPS

Используй SSH для подключения к твоему серверу. Замени `root` на твоего пользователя, `VPS_IP_АДРЕС` на IP-адрес твоего сервера, и `ТВОЙ_SSH_КЛЮЧ` на путь к твоему приватному SSH-ключу (если ты используешь ключи, а не пароль).

```bash
# Локально / WSL
ssh -i ТВОЙ_SSH_КЛЮЧ root@VPS_IP_АДРЕС
```

### 2.2. Установка Podman и Podman-Docker

Убедись, что на VPS установлен Podman. Rocky Linux обычно использует `dnf` для установки пакетов.

```bash
# VPS / Rocky Linux
sudo dnf update -y && sudo dnf install -y podman podman-docker
```
*   `sudo`: Выполнить команду с правами администратора.
*   `dnf update -y`: Обновить списки пакетов. `-y` отвечает "да" на все вопросы.
*   `dnf install -y podman podman-docker`: Установить Podman и `podman-docker` (он нужен, чтобы Podman мог использовать команды, похожие на Docker, например, для логина).

### 2.3. Настройка сети с `nftables` (если нужно)

`podman quadlet` умеет сам управлять сетями, но иногда требуется более тонкая настройка, особенно если ты хочешь, чтобы контейнеры были доступны извне по определенным портам. `nftables` — это современный инструмент для управления сетевыми правилами.

**Простой пример:** Если ты хочешь, чтобы порт 80 твоего `omniroute` контейнера был доступен снаружи как порт 80 VPS:

1.  **Создай файл с правилами `nftables`**:
    Например, `/etc/nftables/nftables.conf` или создай отдельный файл, например, `/etc/nftables/omniroute.rules`.

    ```nftables
    # Пример /etc/nftables/omniroute.rules
    table ip nat {
        chain prerouting {
            type nat hook prerouting priority -100; policy accept;
            # Проброс порта 80 VPS на порт 80 контейнера 'omniroute'
            # Важно: нужно указать IP-адрес контейнера или использовать 'iifname' и 'oifname'
            # Для Quadlet это может быть сложнее, т.к. IP может меняться.
            # Проще использовать порт самого контейнера, если он проброшен через quadlet.
            # Пример, если контейнер omniroute пробросит порт 8080 наружу:
            # tcp dport 8080 dnat to :80 
        }
        chain output {
            type nat hook output priority -100; policy accept;
            # Исходящий трафик для контейнера, если нужно
        }
    }
    table inet filter {
        chain input {
            type filter hook input priority 0; policy drop;
            # Разрешаем SSH
            tcp dport ssh accept
            # Разрешаем порты для наших контейнеров, если они проброшены
            # tcp dport 80 ACCEPT # Если omniroute доступен на порту 80 VPS
            # tcp dport 6379 ACCEPT # Если redis доступен на порту 6379 VPS
            # ... другие нужные порты
        }
        chain forward {
            type filter hook forward priority 0; policy accept; # Для Podman может потребоваться
        }
    }
    ```
    **Примечание:** Настройка `nftables` может быть сложной. Часто `podman quadlet` сам корректно обрабатывает сетевую часть, если порты указаны в `.container` файле. Если у тебя будут проблемы с доступностью, вернемся к этой теме.

2.  **Добавь правила в основную конфигурацию `nftables`**:
    Найди файл `/etc/nftables.conf` и добавь в него `include "/etc/nftables/omniroute.rules"` (или просто вставь правила, если ты не создавал отдельный файл).
    Затем перезагрузи `nftables`:
    ```bash
    # VPS / Rocky Linux
    sudo nft -f /etc/nftables.conf
    sudo systemctl restart nftables
    ```

### 2.4. Авторизация Podman на VPS для скачивания образов

Теперь на VPS нужно авторизоваться в GHCR, чтобы Podman смог скачать образы, которые мы туда загрузили.

```bash
# VPS / Rocky Linux
# Используем тот же логин GitHub и Personal Access Token
podman login ghcr.io -u ТВОЙ_ЛОГИН_GITHUB
```
Опять же, введи свой логин GitHub и токен доступа.

---

## Шаг 3: Создание файлов `quadlet`

`podman quadlet` позволяет описывать, какие контейнеры должны быть запущены, в виде простых файлов. Эти файлы обычно помещаются в `/etc/systemd/nspawn/` или `/usr/lib/systemd/user/` (для запуска от имени пользователя). Для системных сервисов лучше использовать `/etc/systemd/nspawn/`.

### 3.1. Файл для Redis (`redis.container`)

Создай файл `/etc/systemd/nspawn/redis.container` (или рядом, в зависимости от твоих настроек):

```systemd-container
# /etc/systemd/nspawn/redis.container
[Unit]
Description=Redis Container
Wants=network-online.target
After=network-online.target

[Container]
Image=ghcr.io/ТВОЙ_ЛОГИН_GITHUB/redis:7-alpine
# Автоматически скачает образ, если его нет локально
# Проброс портов: внешний порт -> внутренний порт
PublishPort=6379:6379
# Если нужен пароль, можно добавить переменную окружения:
# Environment="REDIS_ARGS=--requirepass ТВОЙ_СЕКРЕТНЫЙ_ПАРОЛЬ_ДЛЯ_REDIS"
# Или можно использовать .env файл:
# EnvironmentFile=/etc/redis/redis.env

[Install]
# Запускать при старте системы
WantedBy=multi-user.target
```

### 3.2. Файл для твоего приложения (`omniroute.container`)

Создай файл `/etc/systemd/nspawn/omniroute.container`:

```systemd-container
# /etc/systemd/nspawn/omniroute.container
[Unit]
Description=Omniroute Application Container
Wants=network-online.target redis.container # Зависит от Redis
After=network-online.target redis.container

[Container]
Image=ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base
# Автоматически скачает образ
# Если нужно, укажи порты. Например, если твое приложение слушает порт 20128
PublishPort=20128:20128
PublishPort=20129:20129 # Если нужно несколько портов
# Зависимости от других контейнеров (например, Redis)
# Podman сам позаботится о порядке запуска, если указано в [Unit]
# Можно передать переменные окружения, например, для подключения к Redis:
Environment="REDIS_HOST=localhost"
Environment="REDIS_PORT=6379"
# Для других настроек, если они есть в твоем приложении
# Environment="OTHER_VAR=value"

[Install]
# Запускать при старте системы
WantedBy=multi-user.target
```

**Примечание:** Замени `redis.container` на имя файла для Redis, если ты выбрал другое. Имя образа `ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base` должно совпадать с тем, что ты загрузил.

---

## Шаг 4: Запуск контейнеров на VPS

Теперь, когда файлы `.container` готовы, осталось их "активировать" и запустить.

1.  **Активируй `podman quadlet`:**
    Эта команда автоматически найдет все `.container` файлы и создаст для них systemd-сервисы.

    ```bash
    # VPS / Rocky Linux
    sudo systemctl daemon-reload
    sudo systemctl enable podman-quadlet.service
    sudo systemctl start podman-quadlet.service
    ```
    *   `systemctl daemon-reload`: Перезагружает конфигурацию systemd, чтобы она увидела новые файлы.
    *   `systemctl enable ...`: Включает автозапуск сервиса `podman-quadlet` при старте системы.
    *   `systemctl start ...`: Запускает сервис `podman-quadlet` прямо сейчас.

2.  **Podman скачает образы и запустит контейнеры:**
    После того, как `podman quadlet` будет запущен, он автоматически:
    *   Скачает образы `ghcr.io/ТВОЙ_ЛОГИН_GITHUB/redis:7-alpine` и `ghcr.io/ТВОЙ_ЛОГИН_GITHUB/omniroute:base` (если их нет локально на VPS).
    *   Создаст и запустит контейнеры на основе этих образов, согласно настройкам в `.container` файлах.

3.  **Проверь статус:**
    Убедись, что все работает:

    ```bash
    # VPS / Rocky Linux
    podman ps
    ```
    Ты должен увидеть два запущенных контейнера: `redis` и `omniroute`.

---

## Шаг 5: Настройка CI/CD (GitHub Actions)

Чтобы не делать все эти шаги вручную каждый раз, когда ты меняешь код, настроим автоматизацию с помощью GitHub Actions.

### 5.1. Создание workflow файла

1.  В корне твоего проекта создай директорию `.github/workflows/`.
2.  Внутри этой директории создай файл `deploy.yml` (или любое другое имя с расширением `.yml`).

### 5.2. Пример файла `deploy.yml`

```yaml
# .github/workflows/deploy.yml

name: Deploy to VPS # Название нашего CI/CD процесса

on:
  push:
    branches:
      - main # Запускать при пуше в ветку main (или master)
    # Можно добавить триггер на теги, если используешь версионирование
    # tags:
    #   - 'v*.*.*'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest # Используем виртуальную машину Ubuntu для сборки

    steps:
      # 1. Получение кода проекта
      - name: Checkout code
        uses: actions/checkout@v4

      # 2. Настройка Podman (или Docker) для сборки
      #    В GitHub Actions обычно используют Docker, но можно настроить и Podman
      - name: Set up Podman
        uses: redhat-actions/podman-setup-action@v1 # Используем официальный экшен для Podman

      # 3. Сборка Docker-образа (если нужно пересобирать)
      #    ВАЖНО: Если ты хочешь деплоить *уже собранный* образ, этот шаг можно пропустить,
      #    но тогда нужно будет менять логику для загрузки именно твоего текущего образа.
      #    Для простоты, предположим, мы все еще собираем образ здесь.
      - name: Build image
        run: |
          # Авторизация в GHCR перед сборкой и пушем
          podman login ghcr.io -u ${{ github.actor }} -p ${{ secrets.GHCR_TOKEN }}
          # Сборка образа (замени 'omniroute:latest' на твое имя образа и тег)
          podman build -t ghcr.io/${{ github.repository_owner }}/omniroute:latest .
          # Если у тебя есть Redis, который тоже нужно собирать (обычно берут готовый)
          # podman build -t ghcr.io/${{ github.repository_owner }}/redis:alpine .

      # 4. Загрузка образа в GHCR
      - name: Push image to GHCR
        run: |
          # Авторизация уже выполнена на шаге сборки
          podman push ghcr.io/${{ github.repository_owner }}/omniroute:latest
          # podman push ghcr.io/${{ github.repository_owner }}/redis:alpine

      # 5. Деплой на VPS
      - name: Deploy to VPS
        uses: appleboy/ssh-action@master # Используем экшен для SSH-соединения
        with:
          host: ${{ secrets.VPS_HOST }} # IP адрес твоего VPS
          username: ${{ secrets.VPS_USER }} # Пользователь для SSH (например, root)
          key: ${{ secrets.VPS_SSH_PRIVATE_KEY }} # Твой приватный SSH-ключ
          port: ${{ secrets.VPS_SSH_PORT || 22 }} # Порт SSH (обычно 22)
          script: |
            # Команды, которые будут выполнены на VPS
            sudo podman login ghcr.io -u ${{ github.repository_owner }} -p ${{ secrets.GHCR_TOKEN }}
            sudo podman pull ghcr.io/${{ github.repository_owner }}/omniroute:latest
            sudo podman pull ghcr.io/${{ github.repository_owner }}/redis:7-alpine

            # Перезагрузка systemd и перезапуск quadlet, чтобы он подхватил новые образы
            sudo systemctl daemon-reload
            sudo systemctl restart podman-quadlet.service

            # Проверка статуса (опционально)
            podman ps
```

### 5.3. Настройка секретов в GitHub

Тебе нужно будет добавить секретные ключи в настройки твоего GitHub репозитория:

1.  Зайди в свой репозиторий на GitHub -> Settings -> Secrets and variables -> Actions.
2.  Нажми "New repository secret" и добавь следующие секреты:
    *   `GHCR_TOKEN`: Твой Personal Access Token для GHCR.
    *   `VPS_HOST`: IP-адрес твоего VPS.
    *   `VPS_USER`: Имя пользователя для SSH-подключения к VPS (например, `root`).
    *   `VPS_SSH_PRIVATE_KEY`: Содержимое твоего приватного SSH-ключа. **Используй `-----BEGIN PRIVATE KEY-----` и `-----END PRIVATE KEY-----` включительно.**
    *   `VPS_SSH_PORT`: Порт SSH (если он отличается от стандартного 22).

---

## Заключение

Поздравляю! Теперь у тебя есть подробная инструкция, которая поможет развернуть твои контейнеры на VPS.

*   При изменении кода **push'и** его в ветку `main` в твоем репозитории.
*   GitHub Actions автоматически соберет новый образ, загрузит его в GHCR.
*   Затем он подключится к твоему VPS и обновит контейнеры, скачав свежие образы.

Помни, что примеры SSH-ключей и настроек `nftables` могут потребовать адаптации под твою конкретную конфигурацию. Удачи!