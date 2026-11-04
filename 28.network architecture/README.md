# Архитектура сетей. Сетевая лаборатория на Vagrant (ДЗ)

Цель: научиться менять базовые сетевые настройки в Linux (адресация, маршрутизация, NAT).

## 0\. Задание

1.  Развернуть Vagrant-стенд (репозиторий `erlong15/otus-linux`, ветка `network`).
2.  Построить сетевую архитектуру из трёх сетей:

| Сеть | Подсеть | Назначение |
| --- | --- | --- |
| office1 | 192.168.2.0/26 | dev |
|     | 192.168.2.64/26 | test servers |
|     | 192.168.2.128/26 | managers |
|     | 192.168.2.192/26 | office hardware |
| office2 | 192.168.1.0/25 | dev |
|     | 192.168.1.128/26 | test servers |
|     | 192.168.1.192/26 | office hardware |
| central | 192.168.0.0/28 | directors |
|     | 192.168.0.32/28 | office hardware |
|     | 192.168.0.64/26 | wifi |

Серверы: `inetRouter`, `centralRouter`, `office1Router`, `office2Router`, `centralServer`, `office1Server`, `office2Server`.

**Теория:** найти свободные подсети, посчитать число узлов в каждой (включая свободные), указать broadcast, проверить разбиение на ошибки.

**Практика:**

- соединить офисы согласно схеме и настроить маршрутизацию;
- весь интернет-трафик идёт через `inetRouter`;
- все серверы пингуют друг друга;
- на всех новых серверах отключить маршрут по умолчанию через NAT-интерфейс `eth0` (его поднимает Vagrant);
- при необходимости добавить интерфейсы.

Настройка хостов делается **вручную, без Ansible**.

* * *

## 1\. Краткая теория

- **Directly connected networks** - сети, адреса из которых висят на интерфейсах самого хоста. Маршруты до них появляются автоматически.
- Если сеть не directly connected и нет более специфичного маршрута, пакет уходит на **шлюз по умолчанию** (default gateway).
- **Статическая маршрутизация** - маршруты задаёт администратор (просто, безопасно, плохо масштабируется). **Динамическая** - маршруты строятся протоколами (RIP, OSPF, BGP).
- В статическом маршруте всегда указывается **next hop** - адрес соседнего узла, **находящийся в directly connected сети** текущего хоста.
- **NAT (MASQUERADE)** на границе с интернетом подменяет внутренний адрес источника на внешний адрес роутера.
- **IP forwarding** - способность ядра Linux пропускать транзитный трафик между интерфейсами. По умолчанию выключен, на роутерах нужно включать.
- Для обратного трафика нужны **обратные маршруты**: ответ должен знать, как вернуться в исходную сеть.

### Глоссарий

| Термин | Значение |
| --- | --- |
| Маска / префикс | Граница между сетевой и хостовой частью адреса. `/28` = `255.255.255.240` = 28 единиц в начале |
| Broadcast | Последний адрес подсети, рассылка всем узлам. Хосту не назначается |
| Hostmin / Hostmax | Первый / последний адрес, который можно выдать узлу |
| N (узлов) | 2^(32 - маска) - 2 |
| Next hop | Адрес следующего маршрутизатора на пути пакета |
| MASQUERADE | Вид SNAT в iptables, источник подменяется адресом выходного интерфейса |
| `intnet` | Внутренняя сеть VirtualBox: изолированный L2-сегмент, общий для ВМ с одинаковым именем сети |
| netplan | Способ описания сети в Ubuntu (YAML в `/etc/netplan`), бэкенд - systemd-networkd |

* * *

## 2\. Теоретическая часть

### 2.1. Пример расчёта вручную

Сеть directors `192.168.0.0/28`:

- `/28` = `11111111.11111111.11111111.11110000` = `255.255.255.240`;
- адресов в блоке: 2^(32-28) = 16, узлов: 16 - 2 = **14**;
- сеть `192.168.0.0`, hostmin `.1`, hostmax `.14`, broadcast `192.168.0.15`.

### 2.2. Таблица топологии

| Name | Network | Netmask | N   | Hostmin | Hostmax | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| **Central** |     |     |     |     |     |     |
| Directors | 192.168.0.0/28 | 255.255.255.240 | 14  | 192.168.0.1 | 192.168.0.14 | 192.168.0.15 |
| Office hardware | 192.168.0.32/28 | 255.255.255.240 | 14  | 192.168.0.33 | 192.168.0.46 | 192.168.0.47 |
| Wifi (mgt) | 192.168.0.64/26 | 255.255.255.192 | 62  | 192.168.0.65 | 192.168.0.126 | 192.168.0.127 |
| **Office 1** |     |     |     |     |     |     |
| Dev | 192.168.2.0/26 | 255.255.255.192 | 62  | 192.168.2.1 | 192.168.2.62 | 192.168.2.63 |
| Test servers | 192.168.2.64/26 | 255.255.255.192 | 62  | 192.168.2.65 | 192.168.2.126 | 192.168.2.127 |
| Managers | 192.168.2.128/26 | 255.255.255.192 | 62  | 192.168.2.129 | 192.168.2.190 | 192.168.2.191 |
| Office hardware | 192.168.2.192/26 | 255.255.255.192 | 62  | 192.168.2.193 | 192.168.2.254 | 192.168.2.255 |
| **Office 2** |     |     |     |     |     |     |
| Dev | 192.168.1.0/25 | 255.255.255.128 | 126 | 192.168.1.1 | 192.168.1.126 | 192.168.1.127 |
| Test servers | 192.168.1.128/26 | 255.255.255.192 | 62  | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| Office hardware | 192.168.1.192/26 | 255.255.255.192 | 62  | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |
| **Транзитные сети между роутерами** |     |     |     |     |     |     |
| inetRouter - centralRouter | 192.168.255.0/30 | 255.255.255.252 | 2   | 192.168.255.1 | 192.168.255.2 | 192.168.255.3 |
| centralRouter - office2Router | 192.168.255.4/30 | 255.255.255.252 | 2   | 192.168.255.5 | 192.168.255.6 | 192.168.255.7 |
| centralRouter - office1Router | 192.168.255.8/30 | 255.255.255.252 | 2   | 192.168.255.9 | 192.168.255.10 | 192.168.255.11 |

Транзитные сети `.4/30` и `.8/30` в тексте задания не указаны, но они нужны для соединения офисов с центром (см. схему в практической части).

### 2.3. Свободные подсети

**В основных диапазонах:**

| Подсеть | N   | Hostmin | Hostmax | Broadcast |
| --- | --- | --- | --- | --- |
| 192.168.0.16/28 | 14  | 192.168.0.17 | 192.168.0.30 | 192.168.0.31 |
| 192.168.0.48/28 | 14  | 192.168.0.49 | 192.168.0.62 | 192.168.0.63 |
| 192.168.0.128/25 | 126 | 192.168.0.129 | 192.168.0.254 | 192.168.0.255 |

В `192.168.1.0/24` и `192.168.2.0/24` свободного места нет, оба /24 разбиты полностью.

**В диапазоне транзитных сетей `192.168.255.0/24`** (после того как заняты `.0/30`, `.4/30`, `.8/30`):

| Подсеть | N   | Hostmin | Hostmax | Broadcast |
| --- | --- | --- | --- | --- |
| 192.168.255.12/30 | 2   | 192.168.255.13 | 192.168.255.14 | 192.168.255.15 |
| 192.168.255.16/28 | 14  | 192.168.255.17 | 192.168.255.30 | 192.168.255.31 |
| 192.168.255.32/27 | 30  | 192.168.255.33 | 192.168.255.62 | 192.168.255.63 |
| 192.168.255.64/26 | 62  | 192.168.255.65 | 192.168.255.126 | 192.168.255.127 |
| 192.168.255.128/25 | 126 | 192.168.255.129 | 192.168.255.254 | 192.168.255.255 |

> В методичке список свободных сетей для `192.168.255.0/24` неточный: там указаны `192.168.255.4/30` и `192.168.255.8/29`, но эти адреса потом используются под линки office2 и office1 (в практической части), а `192.168.255.128/25` в списке пропущена. Выше список пересчитан с учётом всех трёх линков.

### 2.4. Проверка разбиения на ошибки

- Пересечений подсетей нет, каждая подсеть лежит внутри своего /24.
- Все сети выровнены по границе своего блока (адрес сети кратен размеру блока).
- Критичных ошибок в разбиении нет.
- Опечатка в методичке: в таблице серверов `office2Router` и `office2Server` указаны с `/26` (192.168.1.1/26 и 192.168.1.2/26). Подсеть dev2 - это `192.168.1.0/25`, поэтому на этих интерфейсах маска должна быть **/25**. В Vagrantfile методички стоит верное `255.255.255.128`.

* * *

## 3\. Практическая часть

### 3.1. Подготовка окружения (Windows-хост)

Образы и диски ВМ занимают много места (7 ВМ), поэтому переносим их на диск D:

```powershell
# каталог ВМ VirtualBox
VBoxManage setproperty machinefolder D:\VirtualBox_VMs

# каталог боксов Vagrant (до первого vagrant up)
setx VAGRANT_HOME D:\vagrant_home
```

После `setx` откройте новое окно терминала. Ansible не нужен.

### 3.2. Схема сети

```mermaid
graph TD
    NET((Internet)) ---|"eth0 NAT"| INET["inetRouter<br/>NAT"]
    INET ---|"router-net 192.168.255.0/30<br/>inetRouter eth1 192.168.255.1/30<br/>centralRouter eth1 192.168.255.2/30"| CR["centralRouter"]

    CR ---|"dir-net 192.168.0.0/28<br/>centralRouter eth2 192.168.0.1/28<br/>centralServer eth1 192.168.0.2/28"| CS["centralServer"]
    CR ---|"eth3 192.168.0.33/28"| HW(["hw-net<br/>192.168.0.32/28"])
    CR ---|"eth4 192.168.0.65/26"| MGT(["mgt-net / wifi<br/>192.168.0.64/26"])

    CR ---|"office1-central 192.168.255.8/30<br/>centralRouter eth5 192.168.255.9/30<br/>office1Router eth1 192.168.255.10/30"| O1R["office1Router"]
    CR ---|"office2-central 192.168.255.4/30<br/>centralRouter eth6 192.168.255.5/30<br/>office2Router eth1 192.168.255.6/30"| O2R["office2Router"]

    O1R ---|"eth2 192.168.2.1/26"| DEV1(["dev1-net<br/>192.168.2.0/26"])
    O1R ---|"eth3 192.168.2.65/26"| TEST1(["test1-net<br/>192.168.2.64/26"])
    O1R ---|"managers-net 192.168.2.128/26<br/>office1Router eth4 192.168.2.129/26<br/>office1Server eth1 192.168.2.130/26"| O1S["office1Server"]
    O1R ---|"eth5 192.168.2.193/26"| OFF1(["office1-net<br/>192.168.2.192/26"])

    O2R ---|"dev2-net 192.168.1.0/25<br/>office2Router eth2 192.168.1.1/25<br/>office2Server eth1 192.168.1.2/25"| O2S["office2Server"]
    O2R ---|"eth3 192.168.1.129/26"| TEST2(["test2-net<br/>192.168.1.128/26"])
    O2R ---|"eth4 192.168.1.193/26"| OFF2(["office2-net<br/>192.168.1.192/26"])
```

### 3.3. Адресация

Имя интерфейса `ethN` = номер адаптера VirtualBox минус 1 (adapter 2 = `eth1`). `eth0` - NAT-адаптер Vagrant, мы его оставляем (через него работает `vagrant ssh`).

| Хост | Интерфейс | Сеть VirtualBox (`intnet`) | IP / маска |
| --- | --- | --- | --- |
| **inetRouter** | eth0 | NAT | DHCP (10.0.2.15) |
|     | eth1 | router-net | 192.168.255.1/30 |
| **centralRouter** | eth1 | router-net | 192.168.255.2/30 |
|     | eth2 | dir-net | 192.168.0.1/28 |
|     | eth3 | hw-net | 192.168.0.33/28 |
|     | eth4 | mgt-net | 192.168.0.65/26 |
|     | eth5 | office1-central | 192.168.255.9/30 |
|     | eth6 | office2-central | 192.168.255.5/30 |
| **centralServer** | eth1 | dir-net | 192.168.0.2/28 |
| **office1Router** | eth1 | office1-central | 192.168.255.10/30 |
|     | eth2 | dev1-net | 192.168.2.1/26 |
|     | eth3 | test1-net | 192.168.2.65/26 |
|     | eth4 | managers-net | 192.168.2.129/26 |
|     | eth5 | office1-net | 192.168.2.193/26 |
| **office1Server** | eth1 | managers-net | 192.168.2.130/26 |
| **office2Router** | eth1 | office2-central | 192.168.255.6/30 |
|     | eth2 | dev2-net | 192.168.1.1/25 |
|     | eth3 | test2-net | 192.168.1.129/26 |
|     | eth4 | office2-net | 192.168.1.193/26 |
| **office2Server** | eth1 | dev2-net | 192.168.1.2/25 |

### 3.4. Vagrantfile

#### Чем отличается Vagrantfile на GitHub от методички

|     | GitHub (ветка `network`) | Методичка |
| --- | --- | --- |
| Хосты | 3: inetRouter, centralRouter, centralServer | 7: добавлены office1/2Router и office1/2Server |
| Образы | `centos/6` (inetRouter), `centos/7` | `generic/ubuntu2204` на всех |
| Формат `:net` | хэши `{ip:, adapter:, netmask:, virtualbox__intnet:}` | массивы `[ip, adapter, netmask, intnet]` |
| centralRouter | интерфейсы 2-5 | 2-7: добавлены линки `office1-central` и `office2-central` |
| centralServer | 2 лишних адаптера `auto_config: false` | убраны |
| Сеть `192.168.50.0/24` | нет | adapter 8 на каждом хосте, нужен только для Ansible |
| Ресурсы ВМ | по умолчанию | 768 МБ, 1 CPU |
| Provision на хостах | `sysctl forwarding`, `iptables MASQUERADE`, `DEFROUTE=no`, `GATEWAY=...` через `ifcfg-*` (`run: "always"`) | удалены, остаётся только копирование ssh-ключей root |
| Hostname | `boxname.to_s` | `:vm_name` |

Вся настройка на GitHub-версии сделана под CentOS (`/etc/sysconfig/network-scripts`, `systemctl restart network`) и на Ubuntu 22.04 не работает, поэтому для ДЗ берём версию из методички, настройку делаем руками.

#### Итоговый Vagrantfile

В сравнении с методичкой убраны: сеть `192.168.50.0/24` (нужна только Ansible) и provision с копированием ssh-ключей root. Добавлено отключение синхронизируемой папки: на Windows с боксами `generic/*` она часто падает из-за отсутствия `rsync`, а здесь не нужна.

```ruby
# -*- mode: ruby -*-
# vim: set ft=ruby :

MACHINES = {
  :inetRouter => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "inetRouter",
    :net => [
      # ip, adapter, netmask, virtualbox__intnet
      ["192.168.255.1", 2, "255.255.255.252", "router-net"],
    ]
  },

  :centralRouter => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "centralRouter",
    :net => [
      ["192.168.255.2", 2, "255.255.255.252", "router-net"],
      ["192.168.0.1",   3, "255.255.255.240", "dir-net"],
      ["192.168.0.33",  4, "255.255.255.240", "hw-net"],
      ["192.168.0.65",  5, "255.255.255.192", "mgt-net"],
      ["192.168.255.9", 6, "255.255.255.252", "office1-central"],
      ["192.168.255.5", 7, "255.255.255.252", "office2-central"],
    ]
  },

  :centralServer => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "centralServer",
    :net => [
      ["192.168.0.2", 2, "255.255.255.240", "dir-net"],
    ]
  },

  :office1Router => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "office1Router",
    :net => [
      ["192.168.255.10", 2, "255.255.255.252", "office1-central"],
      ["192.168.2.1",    3, "255.255.255.192", "dev1-net"],
      ["192.168.2.65",   4, "255.255.255.192", "test1-net"],
      ["192.168.2.129",  5, "255.255.255.192", "managers-net"],
      ["192.168.2.193",  6, "255.255.255.192", "office1-net"],
    ]
  },

  :office1Server => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "office1Server",
    :net => [
      ["192.168.2.130", 2, "255.255.255.192", "managers-net"],
    ]
  },

  :office2Router => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "office2Router",
    :net => [
      ["192.168.255.6", 2, "255.255.255.252", "office2-central"],
      ["192.168.1.1",   3, "255.255.255.128", "dev2-net"],
      ["192.168.1.129", 4, "255.255.255.192", "test2-net"],
      ["192.168.1.193", 5, "255.255.255.192", "office2-net"],
    ]
  },

  :office2Server => {
    :box_name => "generic/ubuntu2204",
    :vm_name  => "office2Server",
    :net => [
      ["192.168.1.2", 2, "255.255.255.128", "dev2-net"],
    ]
  }
}

Vagrant.configure("2") do |config|
  # не доустанавливать Guest Additions (плагин vagrant-vbguest)
  config.vbguest.auto_update = false if Vagrant.has_plugin?("vagrant-vbguest")
  config.vbguest.no_install  = true  if Vagrant.has_plugin?("vagrant-vbguest")
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box       = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]

      box.vm.synced_folder ".", "/vagrant", disabled: true

      box.vm.provider "virtualbox" do |v|
    v.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
        v.memory = 1024
        v.cpus   = 2
      end

      boxconfig[:net].each do |ipconf|
        box.vm.network("private_network",
          ip: ipconf[0], adapter: ipconf[1],
          netmask: ipconf[2], virtualbox__intnet: ipconf[3])
      end
    end
  end
end
```

Запуск:

```powershell
vagrant up
vagrant status
```

### 3.5. Что и где настраиваем

Таблица маршрутов, которую нужно получить (кроме connected-сетей):

| Хост | Маршрут | Через (next hop) | Интерфейс |
| --- | --- | --- | --- |
| inetRouter | 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24 | 192.168.255.2 | eth1 |
|     | 192.168.255.4/30, 192.168.255.8/30 | 192.168.255.2 | eth1 |
| centralRouter | default | 192.168.255.1 | eth1 |
|     | 192.168.2.0/24 | 192.168.255.10 | eth5 |
|     | 192.168.1.0/24 | 192.168.255.6 | eth6 |
| centralServer | default | 192.168.0.1 | eth1 |
| office1Router | default | 192.168.255.9 | eth1 |
| office1Server | default | 192.168.2.129 | eth1 |
| office2Router | default | 192.168.255.5 | eth1 |
| office2Server | default | 192.168.1.1 | eth1 |

Маршруты на `inetRouter` обратные: без них ответы из интернета (после снятия NAT) не вернутся в офисные сети. Они же нужны, чтобы интернет работал и на самих роутерах, чьи адреса в `192.168.255.4/30` и `192.168.255.8/30` не входят в `/24` офисов.

Что делаем на каких хостах:

| Действие | Где |
| --- | --- |
| Отключить default-маршрут через `eth0` | все, **кроме** inetRouter |
| Включить IP forwarding | все 4 роутера |
| NAT (MASQUERADE) | только inetRouter |
| Статические маршруты | все 7 хостов |

#### Принципы настройки

1.  Сначала узнаём реальные имена интерфейсов и текущий netplan:

```bash
vagrant ssh centralRouter


vagrant@centralRouter:~$ sudo -i
root@centralRouter:~# ip -br a
lo               UNKNOWN        127.0.0.1/8
eth0             UP             10.0.2.15/24 metric 100 fe80::a00:27ff:fe8c:6941/64
eth1             UP             192.168.255.2/30 fe80::a00:27ff:fe03:1d9c/64
eth2             UP             192.168.0.1/28 fe80::a00:27ff:fef1:f474/64
eth3             UP             192.168.0.33/28 fe80::a00:27ff:fe49:24dc/64
eth4             UP             192.168.0.65/26 fe80::a00:27ff:fe09:625d/64
eth5             UP             192.168.255.9/30 fe80::a00:27ff:fe11:247f/64
eth6             UP             192.168.255.5/30 fe80::a00:27ff:fe5b:a18e/64
root@centralRouter:~# ls /etc/netplan
00-installer-config.yaml  01-netcfg.yaml  50-vagrant.yaml
root@centralRouter:~# cat /etc/netplan/*.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: false
  version: 2
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: false
      optional: true
      nameservers:
        addresses: [4.2.2.1, 4.2.2.2, 208.67.220.220]
---
network:
  version: 2
  renderer: networkd
  ethernets:
    eth1:
      addresses:
      - 192.168.255.2/30
    eth2:
      addresses:
      - 192.168.0.1/28
    eth3:
      addresses:
      - 192.168.0.33/28
    eth4:
      addresses:
      - 192.168.0.65/26
    eth5:
      addresses:
      - 192.168.255.9/30
    eth6:
      addresses:
      - 192.168.255.5/30
root@centralRouter:~#
```

Имена интерфейсов в боксе `eth0..ethN` (проверено на centralRouter); в `/etc/netplan` лежат `00-installer-config.yaml`, `01-netcfg.yaml` (оба описывают `eth0`) и `50-vagrant.yaml`. Если у вас имена другие (например `enp0s8`), подставьте свои.

2.  Настройки кладём в **отдельный** файл `/etc/netplan/60-lab.yaml`, а `50-vagrant.yaml` не трогаем. Причина: Vagrant перезаписывает `50-vagrant.yaml` при каждом `vagrant up/reload`, и маршруты, добавленные туда руками, пропадут. Netplan склеивает все файлы из `/etc/netplan`, поэтому маршруты из `60-lab.yaml` добавляются к интерфейсам, описанным в других файлах.
3.  Файлы netplan должны иметь права `600`, иначе netplan ругается.
4.  `vagrant ssh` ходит через проброшенный порт NAT-адаптера, и connected-маршрут `10.0.2.0/24` остаётся, поэтому отключение default через `eth0` связь с ВМ не рвёт.
5.  Применять изменения: `netplan try` (откат через 120 секунд, если не подтвердить Enter) или `netplan apply`.
6.  Порядок: **inetRouter - centralRouter - office1Router/office2Router - серверы**, чтобы к моменту настройки очередного хоста у него уже был путь в интернет.

### 3.6. inetRouter

```bash
vagrant ssh inetRouter
sudo -i
```

**Forwarding:**

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-forwarding.conf
sysctl --system
sysctl net.ipv4.ip_forward        # ожидаем: net.ipv4.ip_forward = 1


root@inetRouter:~# echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-forwarding.conf
root@inetRouter:~# sysctl --system
* Applying /etc/sysctl.d/10-console-messages.conf ...
kernel.printk = 4 4 1 7
* Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2
* Applying /etc/sysctl.d/10-kernel-hardening.conf ...
kernel.kptr_restrict = 1
* Applying /etc/sysctl.d/10-magic-sysrq.conf ...
kernel.sysrq = 176
* Applying /etc/sysctl.d/10-network-security.conf ...
net.ipv4.conf.default.rp_filter = 2
net.ipv4.conf.all.rp_filter = 2
* Applying /etc/sysctl.d/10-ptrace.conf ...
kernel.yama.ptrace_scope = 1
* Applying /etc/sysctl.d/10-zeropage.conf ...
vm.mmap_min_addr = 65536
* Applying /usr/lib/sysctl.d/50-default.conf ...
kernel.core_uses_pid = 1
net.ipv4.conf.default.rp_filter = 2
net.ipv4.conf.default.accept_source_route = 0
sysctl: setting key "net.ipv4.conf.all.accept_source_route": Invalid argument
net.ipv4.conf.default.promote_secondaries = 1
sysctl: setting key "net.ipv4.conf.all.promote_secondaries": Invalid argument
net.ipv4.ping_group_range = 0 2147483647
net.core.default_qdisc = fq_codel
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.protected_regular = 1
fs.protected_fifos = 1
* Applying /usr/lib/sysctl.d/50-pid-max.conf ...
kernel.pid_max = 4194304
* Applying /etc/sysctl.d/99-forwarding.conf ...
net.ipv4.ip_forward = 1
* Applying /usr/lib/sysctl.d/99-protect-links.conf ...
fs.protected_fifos = 1
fs.protected_hardlinks = 1
fs.protected_regular = 2
fs.protected_symlinks = 1
* Applying /etc/sysctl.d/99-sysctl.conf ...
net.ipv6.conf.all.disable_ipv6 = 1
* Applying /etc/sysctl.conf ...
net.ipv6.conf.all.disable_ipv6 = 1
root@inetRouter:~# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
root@inetRouter:~#
```

**Маршруты** (default остаётся на eth0 через VirtualBox NAT):

```bash
cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth1:
      routes:
        - to: 192.168.0.0/24
          via: 192.168.255.2
        - to: 192.168.1.0/24
          via: 192.168.255.2
        - to: 192.168.2.0/24
          via: 192.168.255.2
        - to: 192.168.255.4/30
          via: 192.168.255.2
        - to: 192.168.255.8/30
          via: 192.168.255.2
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try

root@inetRouter:~# netplan try

** (process:7074): WARNING **: 07:43:16.959: Permissions for /etc/netplan/00-installer-config.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:16.959: Permissions for /etc/netplan/01-netcfg.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:16.959: Permissions for /etc/netplan/50-vagrant.yaml are too open. Netplan configuration should NOT be accessible by others.

** (generate:7076): WARNING **: 07:43:16.963: Permissions for /etc/netplan/00-installer-config.yaml are too open. Netplan configuration should NOT be accessible by others.

** (generate:7076): WARNING **: 07:43:16.964: Permissions for /etc/netplan/01-netcfg.yaml are too open. Netplan configuration should NOT be accessible by others.

** (generate:7076): WARNING **: 07:43:16.965: Permissions for /etc/netplan/50-vagrant.yaml are too open. Netplan configuration should NOT be accessible by others.
WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.

** (process:7074): WARNING **: 07:43:17.165: Permissions for /etc/netplan/00-installer-config.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.165: Permissions for /etc/netplan/01-netcfg.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.166: Permissions for /etc/netplan/50-vagrant.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.264: Permissions for /etc/netplan/00-installer-config.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.264: Permissions for /etc/netplan/01-netcfg.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.265: Permissions for /etc/netplan/50-vagrant.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.265: Permissions for /etc/netplan/00-installer-config.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.265: Permissions for /etc/netplan/01-netcfg.yaml are too open. Netplan configuration should NOT be accessible by others.

** (process:7074): WARNING **: 07:43:17.265: Permissions for /etc/netplan/50-vagrant.yaml are too open. Netplan configuration should NOT be accessible by others.
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in  69 seconds
Configuration accepted.
root@inetRouter:~#
```

**NAT.** Одиночная команда `iptables -t nat -A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE` пропадёт после перезагрузки, поэтому сохраняем правила.

Сначала проверяем, что не мешает другой файервол:

```bash
systemctl status ufw
# если active, то:
systemctl stop ufw
systemctl disable ufw

root@inetRouter:~# systemctl status ufw
● ufw.service - Uncomplicated firewall
     Loaded: loaded (/lib/systemd/system/ufw.service; enabled; vendor preset: enabled)
     Active: active (exited) since Wed 2026-10-28 18:15:50 UTC; 2 days ago
       Docs: man:ufw(8)
   Main PID: 546 (code=exited, status=0/SUCCESS)
        CPU: 1ms

Oct 28 18:15:50 ubuntu2204.localdomain systemd[1]: Starting Uncomplicated firewall...
Oct 28 18:15:50 ubuntu2204.localdomain systemd[1]: Finished Uncomplicated firewall.
root@inetRouter:~# systemctl stop ufw
root@inetRouter:~# systemctl disable ufw
Synchronizing state of ufw.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install disable ufw
Removed /etc/systemd/system/multi-user.target.wants/ufw.service.
root@inetRouter:~#
```

Ставим `iptables-persistent` (он восстанавливает правила из `/etc/iptables/rules.v4` при загрузке) и кладём правила:

3.6.1 DNS в боксе (выполнить на каждом хосте до установки пакетов)

Если `apt update` пишет `Temporary failure resolving`, а `ping 8.8.8.8` проходит, проблема в DNS. Убираем зашитые в бокс публичные DNS и отключаем DNSSEC:

```bash
grep -rn "4.2.2" /etc/netplan /etc/systemd /etc/resolv.conf 2>/dev/null   # где прописаны

cp -a /etc/netplan/01-netcfg.yaml /root/01-netcfg.yaml.bak
sed -i '/nameservers:/,/addresses:/d' /etc/netplan/01-netcfg.yaml
cat /etc/netplan/01-netcfg.yaml        # блока nameservers быть не должно

mkdir -p /etc/systemd/resolved.conf.d
cat > /etc/systemd/resolved.conf.d/99-lab-dns.conf <<'EOF'
[Resolve]
DNS=
DNSSEC=no
EOF

netplan apply
systemctl restart systemd-resolved
resolvectl status
resolvectl query ya.ru
```

```bash
root@inetRouter:~# ping ya.ru
ping: ya.ru: Temporary failure in name resolution

root@inetRouter:~# ping -c2 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=114 time=27.6 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=114 time=26.2 ms

root@inetRouter:~# resolvectl status
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=yes/supported
  resolv.conf mode: stub
Current DNS Server: 4.2.2.2
       DNS Servers: 4.2.2.1 4.2.2.2 208.67.220.220

Link 2 (eth0)
    Current Scopes: DNS
         Protocols: +DefaultRoute +LLMNR -mDNS -DNSOverTLS DNSSEC=yes/supported
Current DNS Server: 4.2.2.2
       DNS Servers: 4.2.2.1 4.2.2.2 208.67.220.220 10.0.2.3

Link 3 (eth1)
Current Scopes: none
     Protocols: -DefaultRoute +LLMNR -mDNS -DNSOverTLS DNSSEC=yes/supported
root@inetRouter:~# resolvectl query ya.ru
ya.ru: resolve call failed: DNSSEC validation failed: missing-key


root@inetRouter:~# resolvectl status
Global
       Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
resolv.conf mode: stub

Link 2 (eth0)
Current Scopes: DNS
     Protocols: +DefaultRoute +LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
   DNS Servers: 8.8.8.8 77.88.8.8 10.0.2.3

Link 3 (eth1)
Current Scopes: none
     Protocols: -DefaultRoute +LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
root@inetRouter:~# resolvectl query ya.ru
ya.ru: 5.255.255.242                           -- link: eth0
       77.88.44.242                            -- link: eth0
       77.88.55.242                            -- link: eth0
       2a02:6b8::2:242                         -- link: eth0

-- Information acquired via protocol DNS in 5.6ms.
-- Data is authenticated: no; Data was acquired via local or encrypted transport: no
-- Data from: network
root@inetRouter:~# ping ya.ru
PING ya.ru (77.88.44.242) 56(84) bytes of data.
64 bytes from ya.ru (77.88.44.242): icmp_seq=1 ttl=53 time=6.43 ms
64 bytes from ya.ru (77.88.44.242): icmp_seq=2 ttl=53 time=5.92 ms
```

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt install -y iptables-persistent

cat > /etc/iptables/rules.v4 <<'EOF'
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
COMMIT
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE
COMMIT
EOF

netfilter-persistent reload
iptables -t nat -S POSTROUTING     # должно быть правило MASQUERADE
root@inetRouter:~# iptables -t nat -S POSTROUTING
-P POSTROUTING ACCEPT
-A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE
systemctl is-enabled netfilter-persistent
```

### 3.7. centralRouter

```bash
vagrant ssh centralRouter
sudo -i

echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-forwarding.conf
sysctl --system

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.255.1
    eth5:
      routes:
        - to: 192.168.2.0/24
          via: 192.168.255.10
    eth6:
      routes:
        - to: 192.168.1.0/24
          via: 192.168.255.6
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

### 3.8. office1Router

```bash
vagrant ssh office1Router
sudo -i

echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-forwarding.conf
sysctl --system

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.255.9
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

### 3.9. office2Router

```bash
vagrant ssh office2Router
sudo -i

echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-forwarding.conf
sysctl --system

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.255.5
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

### 3.10. centralServer

```bash
vagrant ssh centralServer
sudo -i

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.0.1
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

### 3.11. office1Server

```bash
vagrant ssh office1Server
sudo -i

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.2.129
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

&nbsp;

```bash
vagrant ssh office2Server
sudo -i

cat > /etc/netplan/60-lab.yaml <<'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
        use-routes: false
    eth1:
      routes:
        - to: 0.0.0.0/0
          via: 192.168.1.1
EOF
chmod 600 /etc/netplan/60-lab.yaml
netplan try
```

* * *

## 4\. Проверка

### 4.1. Маршруты и итоговый netplan

На каждом хосте:

```bash
ip -br a            # адреса интерфейсов
ip r                # таблица маршрутов
netplan get         # итоговая конфигурация после склейки файлов
sysctl net.ipv4.ip_forward      # на роутерах = 1
ip route get 8.8.8.8            # через какой next hop уйдёт трафик
```

Ожидаемый вид `ip r` на `office1Server`: нет default через `eth0` (`10.0.2.2`), есть `default via 192.168.2.129 dev eth1`, connected-сети `10.0.2.0/24` и `192.168.2.128/26`.

`ip route get 8.8.8.8` на `office1Server` должен показать `8.8.8.8 via 192.168.2.129 dev eth1 src 192.168.2.130`.

### 4.2. Ping между всеми хостами и в интернет

Прогон по всем адресам стенда (выполняется на каждом из 7 хостов, ожидаем `OK` везде):

```bash
for ip in 192.168.255.1 192.168.255.2 192.168.255.5 192.168.255.6 192.168.255.9 192.168.255.10 \
          192.168.0.1 192.168.0.33 192.168.0.65 192.168.0.2 \
          192.168.2.1 192.168.2.65 192.168.2.129 192.168.2.193 192.168.2.130 \
          192.168.1.1 192.168.1.129 192.168.1.193 192.168.1.2 8.8.8.8; do
  ping -c1 -W1 -q $ip >/dev/null && echo OK $ip || echo FAIL $ip
done

# На каждом из хостов вижу ok:

done
OK 192.168.255.1
OK 192.168.255.2
OK 192.168.255.5
OK 192.168.255.6
OK 192.168.255.9
OK 192.168.255.10
OK 192.168.0.1
OK 192.168.0.33
OK 192.168.0.65
OK 192.168.0.2
OK 192.168.2.1
OK 192.168.2.65
OK 192.168.2.129
OK 192.168.2.193
OK 192.168.2.130
OK 192.168.1.1
OK 192.168.1.129
OK 192.168.1.193
OK 192.168.1.2
OK 8.8.8.8

...
```

### 4.3. Трафик в интернет идёт через inetRouter

Ставим `traceroute` (после настройки маршрутов интернет на хостах уже есть):

```bash
apt-get install -y traceroute
traceroute -n 8.8.8.8
```

Ожидаемые первые прыжки с `office1Server`: `192.168.2.129` (office1Router), `192.168.255.9` (centralRouter), `192.168.255.1` (inetRouter), дальше уже внешняя сеть. С `office2Server`: `192.168.1.1`, `192.168.255.5`, `192.168.255.1`.

Дополнительно на `inetRouter` можно увидеть трафик остальных хостов:

```bash
root@office1Server:~# traceroute -n 8.8.8.8
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.2.129  0.749 ms  0.698 ms  0.654 ms
 2  192.168.255.9  5.073 ms  5.489 ms  5.761 ms
 3  192.168.255.1  5.732 ms  6.334 ms  6.305 ms
 4  10.0.2.2  6.275 ms  6.563 ms  6.533 ms
 5  * * *
 6  * * *
 ...
29  * * *
30  * * *
root@office1Server:~# exit

root@office2Server:~# traceroute -n 8.8.8.8
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.1.1  0.746 ms  0.253 ms  0.252 ms
 2  192.168.255.5  0.864 ms  0.943 ms  0.772 ms
 3  192.168.255.1  2.657 ms  3.127 ms  2.464 ms
 4  10.0.2.2  4.270 ms  4.010 ms  4.147 ms
 5  * * *
 6  * * *
 7  * * *
...
29  * * *
30  * * *
root@office2Server:~#

```

```bash
tcpdump -ni eth1 icmp
# параллельно на любом другом хосте: ping 8.8.8.8
```

### 4.4. Проверка после перезагрузки

Правила и маршруты должны переживать перезагрузку. Для проверки именно через Vagrant (он при старте заново пишет `50-vagrant.yaml`, и наш `60-lab.yaml` должен это пережить):

```powershell
vagrant reload
```

Затем повторить 4.1-4.3, а на `inetRouter` дополнительно:

```bash
iptables -t nat -S POSTROUTING
sysctl net.ipv4.ip_forward
```

* * *

## 5\. Вопросы для самопроверки

1.  Почему при подсчёте узлов в подсети вычитают 2? Сколько узлов в `/27`, `/29`, `/30`?
2.  Чем directly connected сеть отличается от удалённой? Что делает хост, если маршрута до сети нет?
3.  Почему `ping` с `office1Server` до `centralRouter` не пройдёт без обратного маршрута, хотя запрос дойдёт?
4.  Зачем нужен `net.ipv4.ip_forward` и на каких хостах его включают?
5.  Что делает правило `iptables -t nat -A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE` и почему из NAT исключено назначение `192.168.0.0/16`?
6.  Почему команда `ip route add ...` не подходит для постоянной настройки и как сделать маршрут постоянным в Ubuntu?
7.  Почему нельзя просто удалить интерфейс `eth0`, а нужно только отключить на нём default-маршрут?
8.  Почему настройки маршрутов вынесены из `50-vagrant.yaml` в отдельный файл?