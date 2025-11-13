# Momo Store aka Пельменная №2
## Дипломный проект студента Яндекс Практикума 38 кагорты Олифир П.Г.
<img width="900" alt="image" src="https://user-images.githubusercontent.com/9394918/167876466-2c530828-d658-4efe-9064-825626cc6db5.png">

---
# Основные ресурсы

| Ресурс | Описание  |
|---------------------|-----------|
|http://130.193.53.35/catalog   | Сайт Пельменная №2 |
|http://130.193.53.35:3000 | Grafana |
|http://130.193.53.35:9090 | Prometheus|
|https://gitlab.praktikum-services.ru/std-038-17/momostore/  |Gitlab CI/CD |

---
# Структура репозитория (основные моменты для CI/CD и развертки)

```text
momostore/
 ├── README.md
 ├── backend
 │   ├── .gitlab-ci.yml
 │   ├── deploy.sh
 │   └── Dockerfile
 │
 ├── frontend
 │   ├── .gitlab-ci.yml
 │   ├── deploy.sh
 │   ├── nginx.conf
 │   └── Dockerfile
 │
 ├── infrastructure
 │   ├── grafana
 │   │   └── data
 │   │
 │   ├── prometheus
 │   │   ├── data
 │   │   └── prometheus.yml
 │   │
 │   ├── .gitlab-ci.yml
 │   └── docker-compose.monitoring.yml
 │
 ├── terraform
 └── docker-compose.yml
```





---
# Особенности разработки (ветки)

Репозиторий содержит три основные ветки:
```text
origin - Ветка с пельменной №2 от Арсения (до всех доработок, и да, origin плохое название для ветки) 
dev - Ветка в которой ведется разработка перед сливом в main ветку (Dev среда)
main - Главная мастер ветка, пром проект.
```

---
# Как установить проект

Backend, Frontend, infrastructure (Grafana, Prometheus) - Разворачиваются самостоятельно через Docker, перед установкой рекомендуется установить на ВМ последнюю версию.
Terraform запускается самостоятельно на ВМ

1. Скопировать репозиторий в Gitlab
2. Создать ВМ со статическим IP (в будущем можно сделать домен сайта, в данном проекте его нет, увы =( )
3. Задать в CI/CD необходимые переменные

| Название переменной | Описание  |
|---------------------|-----------|
|DEV_HOST  | Адресс хоста (IP или HostName) |
|DEV_USER | Пользователь под которым будет деплой |
|SSH_KNOWN_HOSTS | SSH ключи для входа |
|SSH_PRIVATE_KEY |SSH приватный ключ пользователя для авторизации  |

---
# Как установить локально

## Frontend

```bash
npm install
NODE_ENV=production VUE_APP_API_URL=http://localhost:8081 npm run serve
```
## Backend

```bash
go run ./cmd/api
go test -v ./... 
```
