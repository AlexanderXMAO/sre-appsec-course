# Модуль 3. Виртуализация и создание виртуальных машин

**Недели:** 5–6  
**Цель:** спроектировать и поднять воспроизводимую лабораторную инфраструктуру на гипервизоре.

---

## 1. Теория

### 1.1 Зачем виртуализация SRE

- Изоляция blast radius
- Быстрые песочницы для инцидентов и тестов
- Имитация prod-like топологий (несколько сетей/нод)
- Снимки (snapshots) перед опасными изменениями

### 1.2 Типы гипервизоров

| Тип | Описание | Примеры |
|-----|----------|---------|
| Type 1 (bare metal) | Гипервизор на железе | Proxmox (KVM), ESXi, Hyper-V Server |
| Type 2 (hosted) | Поверх ОС хоста | VirtualBox, VMware Workstation |

**KVM + QEMU:** KVM — модуль ядра (аппаратные расширения VT-x/AMD-V), QEMU — эмуляция устройств.  
**libvirt** — API/обёртка управления доменами.

### 1.3 CPU / RAM / Disk / Nesting

- **vCPU overcommit** возможен, но вреден для latency-sensitive нагрузок
- **Ballooning** vs reserved memory
- Диски: IDE/SATA/VirtIO (VirtIO быстрее)
- Тонкие (thin) vs толстые (thick) диски
- **Nested virtualization** — ВМ внутри ВМ (нужно для некоторых lab с k8s)

### 1.4 Сети гипервизора

| Режим | Смысл | Когда |
|-------|-------|-------|
| NAT | ВМ выходит в интернет через хост; снаружи недоступна без port-forward | Ноутбук, простая lab |
| Bridged | ВМ как отдельный хост в LAN | Нужен доступ из сети |
| Host-only / internal | Только между ВМ/хостом | Изолированные стенды |
| Macvlan/SR-IOV | Продвинутая производительность | DC/prod |

### 1.5 Образы и cloud-init

- Cloud images (Ubuntu cloud img) + **cloud-init**: hostname, users, ssh keys, packages, write_files
- Шаблоны (templates) в Proxmox: клонирование за секунды
- Packer — сборка золотых образов as code

### 1.6 Infrastructure as Code (обзор)

- Terraform/OpenTofu — декларативное создание ВМ/сетей
- Ansible — конфигурация внутри гостя
- Для курса достаточно: cloud-init + скрипты + позже Compose

---

## 2. Практический трек A: VirtualBox (Windows-friendly)

### 2.1 Установка

1. Установите VirtualBox + Extension Pack
2. В BIOS/UEFI включите Virtualization
3. Скачайте Ubuntu Server 24.04 ISO или cloud image

### 2.2 Создание ВМ (GUI checklist)

- Type: Linux, Ubuntu 64-bit
- RAM: 4 GB (lab), 8 GB (если Docker heavy)
- CPU: 2–4
- Disk: 40–60 GB dynamically allocated, VDI
- Network Adapter 1: NAT (плюс port forwarding 2222→22, 8080→80)
- Adapter 2: Host-Only (для связи между ВМ)

### 2.3 Port forwarding пример

```
Rule: ssh   TCP 127.0.0.1:2222 → 10.0.2.15:22
Rule: http  TCP 127.0.0.1:8080 → guest:80
Rule: n8n   TCP 127.0.0.1:5678 → guest:5678
```

Подключение:
```bash
ssh -p 2222 user@127.0.0.1
```

### 2.4 VBoxManage (CLI)

```bash
VBoxManage list vms
VBoxManage startvm "linux-lab" --type headless
VBoxManage controlvm "linux-lab" acpipowerbutton
VBoxManage snapshot "linux-lab" take "clean-after-base"
VBoxManage snapshot "linux-lab" restore "clean-after-base"
```

---

## 3. Практический трек B: Proxmox VE (рекомендуется для серьёзной lab)

### 3.1 Установка

- Отдельный хост/ПК или вложенный стенд
- ISO Proxmox VE → установка на диск
- Web UI: `https://<ip>:8006`

### 3.2 Сеть Proxmox

Типично: `vmbr0` bridge на физический NIC.  
Доп. bridges: `vmbr1` для lab-only сети без выхода наружу.

### 3.3 Шаблон Ubuntu через cloud-init

```bash
# На ноде Proxmox (пример)
qm create 9000 --name ubuntu-2404-cloud --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0
qm importdisk 9000 ubuntu-24.04-server-cloudimg-amd64.img local-lvm
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot c --bootdisk scsi0
qm set 9000 --serial0 socket --vga serial0
qm set 9000 --ipconfig0 ip=dhcp
qm template 9000
```

Клон:
```bash
qm clone 9000 101 --name vm-linux-lab --full
qm set 101 --sshkey ~/.ssh/id_ed25519.pub --ciuser sre
qm start 101
```

### 3.4 Снапшоты и бэкапы

- Snapshot перед апгрейдом Docker/GitLab
- vzdump backup по расписанию на lab-данных

---

## 4. Первый bootstrap гостевой ОС

После первого входа:

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install ca-certificates curl git jq htop net-tools traceroute mtr-tiny tcpdump
sudo timedatectl set-timezone Asia/Yekaterinburg   # или ваш TZ
# Создайте ssh-ключ только на management-хосте; в ВМ — authorized_keys
```

Минимальный `cloud-init` user-data:

```yaml
#cloud-config
hostname: vm-linux-lab
users:
  - name: sre
    groups: [sudo]
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... yourkey
package_update: true
packages: [qemu-guest-agent, curl, git, jq, htop]
runcmd:
  - systemctl enable --now qemu-guest-agent
```

---

## 5. Лабораторные работы

### Lab 3.1 — Две ВМ + host-only сеть

1. `vm-linux-lab` и `vm-target`
2. Host-only: `192.168.56.0/24`
3. Проверьте ping/ssh между ними
4. Сделайте snapshot «baseline»

### Lab 3.2 — Воспроизводимый rebuild

1. Удалите ВМ
2. Поднимите заново только по своим заметкам/скриптам
3. Цель: ≤ 45–60 минут до SSH-ready

### Lab 3.3 — Ресурсы и наблюдаемость гипервизора

1. Нагрузите guest (`stress-ng`)
2. Сравните метрики внутри guest и на hypervisor
3. Зафиксируйте, как выглядит CPU steal (`st` в `vmstat`) при overcommit

---

## 6. Самопроверка

1. NAT vs Bridged — когда что?
2. Зачем VirtIO?
3. Что даёт cloud-init по сравнению с ручной установкой?
4. Чем snapshot отличается от backup?
5. Какие риски nested virtualization?

---

## 7. Чеклист

- [ ] Выбран и установлен гипервизор
- [ ] Есть минимум 1 golden path создания ВМ
- [ ] SSH по ключу работает
- [ ] Snapshot baseline создан
- [ ] Документирован IP-план lab-сети
