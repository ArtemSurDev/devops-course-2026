# 10. Ansible

## Расположение проекта
Проект Ansible находится в каталоге `ansible/` репозитория `devops-course-2026`.

## Узлы и inventory
- Управляющий узел: macOS (хостовая система).
- Управляемый узел: VM devops-vm (Ubuntu 24.04, IP 192.168.56.2).
- `ansible/inventory/bootstrap.ini` — первичный запуск от пользователя `student` по паролю.
- `ansible/inventory/prod.ini` — последующие запуски от пользователя `devops` по SSH-ключу `~/.ssh/devops_vm`.

## Роли
- `base`: установка Docker, базовых пакетов, репозитория Docker.
- `ssh`: создание пользователя `devops`, настройка SSH-ключа, sudo без пароля, hardening SSH, настройка UFW.
- `nginx`: установка Nginx, настройка reverse proxy на порт 5000.
- `app`: загрузка образа GHCR, запуск контейнера, проверка /health.

## Приложение
- Образ: `ghcr.io/artemsurdev/devops-ci-app`
- Версия: задается переменной `app_tag` в `ansible/group_vars/all.yml` (используется полный SHA коммита).
- Порт приложения: `127.0.0.1:5000` (доступен только локально).
- Health endpoint: `/health`.

## Команды запуска
- Первичный запуск (bootstrap):
  `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`
- Повторный запуск (prod):
  `ansible-playbook -i inventory/prod.ini site.yml`
- Аудит (read-only):
  `ansible-playbook -i inventory/prod.ini verify.yml`
