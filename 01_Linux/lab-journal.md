### Lab 1.1 — Базовая ВМ и hardening

1. Скачиваем образ Ubuntu.
2. Apt update, создайте пользователя с sudo.
3. nano /etc/ssh/sshd_config -> Отключите password SSH (ключи), смените порт опционально.
4. Для этого необходимо сгенерить ключи и пробросить на Ubuntu, а приватный хранится на хосте (не гипервизор)
6. Генерация ключа ssh-keygen -t ed25519 -C "sre-lab" "Windows-host"
7. Настройте `ufw`: разрешите SSH/HTTP/HTTPS.
8. Включите `unattended-upgrades` или политику обновлений.
