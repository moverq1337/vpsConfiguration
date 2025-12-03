# vpsConfiguration


# 🛠 Первоначальная настройка VPS (Ubuntu)

## 1. Обновление системы

``` bash
sudo apt update && sudo apt upgrade -y
```

## 2. Удаление старых версий Docker/Containerd

``` bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)
```

## 3. Установка Docker (официальный репозиторий)

### Добавляем зависимости и репозиторий

``` bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

```

### Устанавливаем Docker

``` bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Проверяем работу Docker

``` bash
sudo systemctl status docker
```

## 4. Установка Portainer

``` bash
docker volume create portainer_data
docker run -d   -p 8000:8000   -p 9443:9443   --name portainer   --restart=always   -v /var/run/docker.sock:/var/run/docker.sock   -v portainer_data:/data   portainer/portainer-ce:lts
```

## 5. Установка nvm + Node.js

``` bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
 ```
 ``` bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```
``` bash
nvm install 23
```

## 6. Глобальные пакеты

``` bash
npm install -g yarn
npm install -g pm2
```

## 7. Установка Nginx Proxy Manager

``` yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      - '81:81'
    environment:
      TZ: "Australia/Brisbane"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

``` bash
docker compose up -d
```

## 📁 Где что находится на сервере
portainer - 8089

nginx - 81
