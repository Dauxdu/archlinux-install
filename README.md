# Установка Arch Linux

## 1. Требования к оборудованию

- **CPU:** x86_64 (64-битный)
- **RAM:** минимум 512 МБ (рекомендуется 2 ГБ)
- **Storage:** минимум 2 ГБ (рекомендуется 20 ГБ)
- **Ethernet:** обязательно

## 2. Подготовка к установке

### 2.1. Загрузка установочного образа

Переходим на [сайт](https://archlinux.org/download/) и загружаем ISO-файл. После скачивания рекомендуется проверить контрольную сумму образа для гарантии целостности.

Для записи файла на USB потребуется [Rufus](https://rufus.ie/ru) или [Etcher](https://etcher.balena.io/)

#### Rufus

1. Загрузите программу с [официального сайта](https://rufus.ie/ru/)
2. Запустите от имени администратора
3. Выберите подключенный USB-накопитель
4. Укажите загруженный ISO-образ Arch Linux
5. Нажмите **«Старт»** и подтвердите запись

#### Etcher

1. Установите [Etcher](https://etcher.balena.io/)
2. Нажмите **Select image** и выберите ISO-файл
3. Нажмите **Select drive** для выбора носителя
4. Запустите запись кнопкой **Flash!**

### 2.2. Загрузка с установочного носителя

1. Перезагрузите компьютер
2. Войдите в BIOS/UEFI (обычно F2, Del, F12)
3. Измените приоритет загрузки или выберите USB-устройство
4. Сохраните настройки и перезагрузитесь

## 3. Начало установки

### 3.1. Проверка режима загрузки

```bash
ls /sys/firmware/efi/efivars
```

Если команда выполняется без ошибок - система загружена в UEFI режиме.

### 3.2. Подключение к интернету

#### Проводное соединение

Должно работать автоматически. Проверяем:

```bash
ping archlinux.org
```

Для завершения команды `ping` необходимо нажать сочетание клавиш `Ctrl + C`

#### Беспроводное соединение

```bash
iwctl
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect <SSID>
exit
```

где *SSID* - имя сети Wi-Fi

Проверяем:

``` Bash
ping google.com
```

Для завершения команды `ping` необходимо нажать сочетание клавиш `Ctrl + C`

### 3.3 Archinstall

Здесь перед вами откроется судьбоносный выбор. Для тех, кто ценит своё время и не хочет вручную разбирать каждый байт системы, существует магическая команда. Она вызовет диалоговый скрипт, который проведёт вас через все эталы установки, как за руку.

```bash
archinstall
```

Но мы пойдем другим путём. По крайней мере, первые в этот раз, чтобы понять фундаментальные принципы установки Arch Linux.

### 3.4. Обновление системных часов

```bash
timedatectl set-ntp true
timedatectl status
```

### 3.5. Обновление ключей pacman

```bash
pacman -Syy archlinux-keyring
```

## 4. Разметка Дисков

### 4.1. Определение дисков

Посмотрим доступные диски с помощью команды `lsblk`

``` Bash
lsblk
```

``` Bash
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
/dev/sda    254:0    0    16G  0 disk
nvme0n1     259:0    0 953.9G  0 disk 
├─nvme0n1p1 259:1    0   512M  0 part /boot
└─nvme0n1p2 259:2    0 953.4G  0 part /home
```

### 4.2. Создание разделов

Для разметки диска запустим `fdisk`

``` Bash 
fdisk /dev/nvme0n1
```

Таблица 1 - Основные команды `fdisk`:

| Команда | Описание                   |
| ------- | -------------------------- |
| `p`     | Показать таблицу разделов  |
| `n`     | Создать новый раздел       |
| `d`     | Удалить раздел             |
| `t`     | Изменить тип раздела       |
| `w`     | Записать изменения и выйти |
| `m`     | Помощь                     |

1. **EFI раздел** (500M-1G):

   ```bash
   n → Enter → Enter → +1G → t → 1 (EFI System)
   ```

2. **Зашифрованный LVM раздел** (всё оставшееся место):

   ```bash
   n → Enter → Enter → Enter → t → 2 → 31 (Linux LVM)
   ```

3. **Сохраняем изменения**:

   ```bash
   w
   ```

### 4.3. Шифрование (LUKS)

```bash
# Шифруем основной раздел
cryptsetup luksFormat /dev/nvme0n1p2
cryptsetup open /dev/nvme0n1p2 cryptlvm
```

### 4.4. Создание LVM и логических томов

```bash
# Создаем физический том и группу томов
pvcreate /dev/mapper/cryptlvm
vgcreate vg0 /dev/mapper/cryptlvm

# Создаем логические тома для root и home
lvcreate -L 20G -n root vg0
lvcreate -l 100%FREE -n home vg0
```

### 4.5. Форматирование разделов

```bash
# EFI раздел
mkfs.fat -F32 -n EFI /dev/nvme0n1p1

# Логические тома в btrfs
mkfs.btrfs -L ROOT /dev/vg0/root
mkfs.btrfs -L HOME /dev/vg0/home
```

### 4.6. Монтирование файловых систем

```bash
# Монтируем корневую файловую систему
mount /dev/vg0/root /mnt

# Создаем и монтируем необходимые каталоги
mkdir -p /mnt/boot
mkdir -p /mnt/home

mount /dev/nvme0n1p1 /mnt/boot
mount /dev/vg0/home /mnt/home
```

### 4.7. Настройка zram (после установки системы)

После базовой установки добавить в систему:

```bash
# Установка zram
pacman -S zram-generator

# Создание конфигурации
echo "[zram0]" > /etc/systemd/zram-generator.conf
echo "zram-size = ram / 2" >> /etc/systemd/zram-generator.conf
```

### Проверка результата

```bash
lsblk
```

Должна отображаться следующая структура:

```
NAME                 TYPE   SIZE
nvme0n1              disk   953.9G
├─nvme0n1p1          part   1G
└─nvme0n1p2          part   952.9G
  └─cryptlvm          crypt 952.9G
    ├─vg0-root       lvm    20G
    └─vg0-home       lvm    932.9G
```

## 5. Установка базовой системы

### 5.1 Базовые утилиты

```bash
pacstrap /mnt base base-devel linux linux-firmware \
          networkmanager nano vim git wget curl \
          sudo bash-completion man-db man-pages
```

### 5.2 Для AMD систем

```bash
pacstrap /mnt amd-ucode mesa xf86-video-amdgpu
```

### 5.3 Для Intel систем

```bash  
pacstrap /mnt intel-ucode mesa xf86-video-intel
```

### 5.4 Аудио

```bash
pacstrap /mnt pipewire pipewire-alsa pipewire-pulse wireplumber
```

## 6. Настройка системы

### 6.1. Генерация fstab

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Проверяем корректность созданного файла

```bash
cat /mnt/etc/fstab
```

### 6.2. Переход в chroot

```bash
arch-chroot /mnt
```

### 6.3. Настройка pacman

```bash
nano /etc/pacman.conf
```

Раскомментируйте строки:

```
Color
ParallelDownloads = 5
```

### 6.4. Настройка initramfs

```bash
nano /etc/mkinitcpio.conf
```

Добавьте `encrypt` и `lvm2` в HOOKS:

```bash
HOOKS=(… filesystems encrypt lvm2 …)
```

Генерация initramfs:

```bash
mkinitcpio -P
```

### 6.5. Установка загрузчика (systemd-boot)

```bash
bootctl install
```

Настройка загрузчика:

``` Bash
nano /boot/loader/loader.conf
```

```
timeout 3
default arch
console-mode keep
editor no
```

```bash
nano /boot/loader/entries/arch.conf
```

```
title   Arch Linux
linux   /vmlinuz-linux
initrd  /amd-ucode.img # или /intel-ucode.img
initrd  /initramfs-linux.img
options cryptdevice=UUID=<UUID>:cryptroot root=/dev/mapper/cryptroot rw
```

Для получения UUID раздела:

```bash
blkid -s UUID -o value /dev/nvme0n1p2
```

### 6.6. Настройка времени

```bash
timedatectl set-timezone Europe/Moscow
timedatectl set-ntp true
hwclock --systohc
```

Проверяем:

```bash
timedatectl status
```

### 6.7. Локализация

```bash
nano  /etc/locale.gen
```

Раскомментируйте `en_US.UTF-8 UTF-8` & `ru_RU.UTF-8 UTF-8`

Установка системной локали:

```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

Настройка клавиатуры:

```bash
echo "KEYMAP=ru" > /etc/vconsole.conf
echo "FONT=ter-v32b" >> /etc/vconsole.conf
```

### 6.8. Настройка сети

Установка hostname:

```bash
hostnamectl set-hostname <HOSTNAME>
```

Настройка hosts:

```bash
nano /etc/hosts
```

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   <HOSTNAME>.localdomain <HOSTNAME>
```

```bash
systemctl enable NetworkManager
```

### 6.9. Создание пользователя

Установка пароля root:

```bash
passwd
```

Создание обычного пользователя:

```bash
useradd -m -G wheel -s /bin/bash <USERNAME>
passwd <USERNAME>
echo '%<USERNAME> ALL=(ALL:ALL) ALL' > /etc/sudoers.d/<USERNAME>
```

### 6.10. Настройка окружения

```bash
echo 'EDITOR=nano' >> /etc/environment
```

## 7. Установка графического окружения

### 7.1 KDE Plasma (desktop)

```bash
pacman -S plasma-meta konsole kate dolphin ark
```

```bash
systemctl enable sddm
```

### 7.2 GNOME (laptop)

```bash
pacman -S gnome gnome-tweaks
```

```bash
systemctl enable gdm
```

### 7.3 Дополнительные драйверы

```bash
#AMD
pacman -Syy xf86-video-amdgpu mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver

#INTEL
pacman -Syy mesa vulkan-intel lib32-mesa lib32-vulkan-intel

#NVIDIA
pacman -Syy nvidia nvidia-utils nvidia-settings
```

## 8. Завершение установки

Выйдите из chroot:

```bash
exit
```

Перезагрузите систему:

```bash
reboot
```

## 9. Дополнительная настройка после установки

### 9.1. Установка AUR

```bash
git clone https://aur.archlinux.org/yay-bin
cd yay-bin
makepkg -si
rm -rf yay-bin
```

### 9.2. Полезные пакеты

#### System

bluetooth.service enable

| Пакет                 | Описание                                   | Ссылка                                                                 |
| --------------------- | ------------------------------------------ | ---------------------------------------------------------------------- |
| `bluez` `bluez-utils` | Bluetooth-демоны и утилиты                 | [archlinux.org](https://archlinux.org/packages/extra/x86_64/bluez/)    |
| `pipewire`            | Современный аудиопроцессор и маршрутизатор | [archlinux.org](https://archlinux.org/packages/extra/x86_64/pipewire/) |
| `ffmpeg`              | Мощный конвертер и обработчик аудио/видео  | [archlinux.org](https://archlinux.org/packages/extra/x86_64/ffmpeg/)   |
| `cups`                | Система печати для Linux                   | [archlinux.org](https://archlinux.org/packages/extra/x86_64/cups/)     |
| `cups-pdf`            | Виртуальный принтер для создания PDF       | [archlinux.org](https://archlinux.org/packages/extra/x86_64/cups-pdf/) |

#### Мультимедиа

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `vlc` | Универсальный медиаплеер | [archlinux.org](https://archlinux.org/packages/extra/x86_64/vlc/) |
| `obs-studio` | Программа для записи и стриминга | [archlinux.org](https://archlinux.org/packages/community/x86_64/obs-studio/) |
| `audacity` | Редактор аудиофайлов | [archlinux.org](https://archlinux.org/packages/community/x86_64/audacity/) |

#### Продуктивность

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `okular` | Универсальная программа для просмотра документов | [archlinux.org](https://archlinux.org/packages/extra/x86_64/okular/) |
| `xournalpp` | Приложение для рукописных заметок и аннотаций | [archlinux.org](https://archlinux.org/packages/community/x86_64/xournalpp/) |
| `libreoffice-fresh` | Полнофункциональный офисный пакет | [archlinux.org](https://archlinux.org/packages/extra/x86_64/libreoffice-fresh/) |
| `zotero` | Менеджер библиографических ссылок | [AUR](https://aur.archlinux.org/packages/zotero) |

#### Графика и дизайн

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `gimp` | Редактор растровой графики | [archlinux.org](https://archlinux.org/packages/extra/x86_64/gimp/) |
| `inkscape` | Редактор векторной графики | [archlinux.org](https://archlinux.org/packages/extra/x86_64/inkscape/) |

#### Шрифты

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `ttf-liberation` | Замена шрифтам Arial/Times New Roman/Courier New | [archlinux.org](https://archlinux.org/packages/community/any/ttf-liberation/) |
| `ttf-jetbrains-mono` | Моноширинный шрифт для разработчиков | [archlinux.org](https://archlinux.org/packages/community/any/ttf-jetbrains-mono/) |
| `ttf-font-awesome` | Шрифт с иконками | [archlinux.org](https://archlinux.org/packages/community/any/ttf-font-awesome/) |
| `adobe-source-han-sans-cn-fonts` | Китайские шрифты от Adobe | [archlinux.org](https://archlinux.org/packages/?name=adobe-source-han-sans-cn-fonts) |

#### Базовые утилиты

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `git` | Система контроля версий | [archlinux.org](https://archlinux.org/packages/extra/x86_64/git/) |
| `tmux` | Мультиплексор терминала | [archlinux.org](https://archlinux.org/packages/community/x86_64/tmux/) |
| `htop` | Интерактивный монитор процессов | [archlinux.org](https://archlinux.org/packages/community/x86_64/htop/) |
| `zsh` | Мощная командная оболочка | [archlinux.org](https://archlinux.org/packages/community/x86_64/zsh/) |
| `curl` | Утилита для передачи данных | [archlinux.org](https://archlinux.org/packages/core/x86_64/curl/) |
| `less` | Утилита для просмотра файлов | [archlinux.org](https://archlinux.org/packages/core/x86_64/less/) |
| `openssh` | Клиент и сервер SSH | [archlinux.org](https://archlinux.org/packages/core/x86_64/openssh/) |

#### CLI инструменты

| Пакет | Описание | Ссылка |
|-------|----------|--------|
| `tree` | Отображение структуры каталогов в виде дерева | [archlinux.org](https://archlinux.org/packages/community/x86_64/tree/) |
| `jq` | Обработчик JSON в командной строке | [archlinux.org](https://archlinux.org/packages/community/x86_64/jq/) |
| `zip` | Утилиты для создания архивов ZIP | [archlinux.org](https://archlinux.org/packages/extra/x86_64/zip/) |
| `unzip` | Утилиты для распаковки архивов ZIP | [archlinux.org](https://archlinux.org/packages/extra/x86_64/unzip/) |
| `wget` | Утилита для загрузки файлов из интернета | [archlinux.org](https://archlinux.org/packages/core/x86_64/wget/) |

#### Разработка

| Пакет                             | Описание                               | Ссылка                                                                                            |
| --------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `base-devel`                      | Базовые инструменты для сборки пакетов | [archlinux.org](https://archlinux.org/groups/x86_64/base-devel/)                                  |
| `visual-studio-code-bin`          | Редактор кода от Microsoft             | [AUR](https://aur.archlinux.org/packages/visual-studio-code-bin)                                  |
| `intellij-idea-community-edition` | IDE для Java и JVM-языков              | [archlinux.org](https://archlinux.org/packages/community/x86_64/intellij-idea-community-edition/) |
| `pycharm-community-edition`       | IDE для разработки на Python           | [archlinux.org](https://archlinux.org/packages/community/x86_64/pycharm-community-edition/)       |

#### Интернет и коммуникации

| Пакет                    | Описание                                         | Ссылка                                                                              |
| ------------------------ | ------------------------------------------------ | ----------------------------------------------------------------------------------- |
| `firefox`                | Веб-браузер с открытым исходным кодом            | [archlinux.org](https://archlinux.org/packages/extra/x86_64/firefox/)               |
| `thunderbird`            | Почтовый клиент и RSS-агрегатор                  | [archlinux.org](https://archlinux.org/packages/extra/x86_64/thunderbird/)           |
| `discord`                | Приложение для голосового и текстового общения   | [archlinux.org](https://archlinux.org/packages/community/x86_64/discord/)           |
| `steam`                  | Платформа для распространения игр                | [archlinux.org](https://archlinux.org/packages/multilib/x86_64/steam/)              |
| `mattermost-desktop-bin` | Десктопный клиент для Mattermost                 | [AUR](https://aur.archlinux.org/packages/mattermost-desktop-bin)                    |
| `wireshark-qt`           | Анализатор сетевого трафика                      | [archlinux.org](https://archlinux.org/packages/community/x86_64/wireshark-qt/)      |
| `wireguard-tools`        | Утилиты для настройки и управления WireGuard VPN | \|[archlinux.org](https://archlinux.org/packages/community/x86_64/wireguard-tools/) |
