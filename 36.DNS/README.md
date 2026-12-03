# DNS: настройка split-DNS (Vagrant + Ansible)

## 1\. Цель

Создать домашнюю сетевую лабораторию, изучить основы DNS и научиться настраивать Split-DNS (split-horizon) на BIND в Linux.

## 2\. Задание

1.  Взять стенд `erlong15/vagrant-bind`:
    - добавить ещё один сервер `client2`;
    - завести в зоне `dns.lab` имена: `web1` → client, `web2` → client2;
    - завести ещё одну зону `newdns.lab`, в ней запись `www` → оба клиента.
2.  Настроить split-DNS:
    - `client` видит обе зоны, но в зоне `dns.lab` только `web1`;
    - `client2` видит только зону `dns.lab`.
3.  Дополнительное задание (\*): настроить всё без выключения SELinux.

### Как требования закрываются в решении

| Требование | Реализация |
| --- | --- |
| Добавить `client2` | блок `client2` в `Vagrantfile`, хост в play для клиентов |
| `web1`, `web2` в `dns.lab` | две A-записи в `named.dns.lab` |
| Зона `newdns.lab`, `www` на оба клиента | файл `named.newdns.lab` с двумя A-записями `www` |
| `client`: обе зоны, но в `dns.lab` только `web1` | `view "client"` + урезанный `named.dns.lab.client` |
| `client2`: только `dns.lab` | `view "client2"` без зоны `newdns.lab` |
| SELinux включён (\*) | slave-зоны пишутся в `/var/named/slaves`, `restorecon`, см. раздел 9 |

* * *

## 3\. Краткая теория

**DNS** (Domain Name System) — распределённая система для сопоставления доменных имён и IP-адресов. Соответствие бывает прямое (имя → IP) и обратное (IP → имя).

**Зона и домен.** Домен — узел дерева имён вместе со всеми подчинёнными узлами. Зона — часть дерева, которую один DNS-сервер обслуживает как единое целое. Например, `otus.ru` может быть и доменом, и зоной, но поддомен `mail.otus.ru` можно выделить в отдельную зону и отдать под управление другому серверу.

**FQDN** — полное имя от корня, с точкой в конце: `mail.otus.ru.` (до 255 байт всего, до 63 байт на одну метку).

**Ресурсная запись** состоит из NAME, TTL, CLASS (почти всегда `IN`), TYPE и DATA.

| Тип | Назначение |
| --- | --- |
| A / AAAA | имя → IPv4 / IPv6 |
| CNAME | псевдоним на другое имя |
| MX  | почтовые серверы домена |
| NS  | серверы, обслуживающие зону |
| PTR | IP → имя (обратная зона) |
| SOA | начальная запись зоны: serial, refresh, retry, expire, minimum |
| SRV | серверы конкретных служб (Jabber, AD) |

Клиентские утилиты: `dig`, `host`, `nslookup`. Серверы: bind, powerdns, unbound, dnsmasq.

**Split-DNS** (split-horizon, split-brain) — конфигурация, при которой разным клиентам (по подсети, адресу или TSIG-ключу) отдаются разные версии зон. В BIND это реализуется через `view` + `acl`:

- `acl` описывает группу клиентов (адрес и/или ключ);
- `view` содержит только те зоны, которые эта группа может видеть;
- `match-clients` связывает view с acl;
- если используются view, **все** зоны обязаны находиться внутри view, а `view "default"` (`match-clients { any; }`) должен быть **последним**: BIND выбирает первый подходящий view сверху вниз.

**TSIG** — подпись запросов общим секретом. Здесь нужна, чтобы slave-сервер при трансфере зоны «представился» нужным view на master-е (иначе master не поймёт, какую версию зоны ему отдавать).

* * *

## 4\. Стенд

Общая внутренняя сеть VirtualBox `dns`, ОС на всех ВМ — CentOS 7 (`centos/7`), по 256 МБ ОЗУ.

| Хост | IP  | Роль |
| --- | --- | --- |
| ns01 | 192.168.50.10 | master DNS |
| ns02 | 192.168.50.11 | slave DNS |
| client | 192.168.50.15 | клиент №1 (`web1`) |
| client2 | 192.168.50.16 | клиент №2 (`web2`) |

Структура репозитория:

```text
.
├── Vagrantfile
├── README.md
└── provisioning/
    ├── playbook.yml
    ├── master-named.conf
    ├── slave-named.conf
    ├── servers-resolv.conf.j2
    ├── client-resolv.conf
    ├── client-motd
    ├── rndc.conf
    ├── named.zonetransfer.key
    ├── named.ddns.lab
    ├── named.dns.lab
    ├── named.dns.lab.client
    ├── named.dns.lab.rev
    └── named.newdns.lab
```

Файлы `named.zonetransfer.key`, `named.ddns.lab`, `named.dns.lab.rev`, `client-resolv.conf`, `client-motd`, `rndc.conf` остаются такими же, как в исходном стенде `erlong15/vagrant-bind`. Ниже приведены только изменённые и новые файлы.

* * *

## 5\. Ход выполнения

### 5.1 Клонируем стенд

```bash
git clone https://github.com/erlong15/vagrant-bind.git
cd vagrant-bind
ls -l
```

### 5.2 Vagrantfile: добавляем client2

Что здесь важно:

- `vagrant-vbguest` отключён: этот плагин до провижининга пытается поставить Guest Additions через `yum`, а у CentOS 7 мёртвый mirrorlist, и `vagrant up` падает ещё до Ansible;
- общая папка `/vagrant` отключена (в боксе нет Guest Additions, а rsync на Windows нет);
- Ansible запускается **внутри ВМ** (`ansible_local`): на Windows-хосте Ansible нет. Для этого shell-провижинер чинит репозитории, ставит Ansible из архива EPEL, а провижинер `file` загружает каталог `provisioning/` в ВМ;
- `ansible.sudo` заменён на `ansible.become`, памяти по 512 МБ (на 256 МБ `yum` с метаданными EPEL работает нестабильно).

```ruby
Vagrant.configure(2) do |config|
  config.vm.box = "centos/7"

  # CentOS 7 снят с поддержки. Плагин vagrant-vbguest ещё ДО провижининга
  # пытается поставить Guest Additions через yum и падает на мёртвом mirrorlist.
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  # В боксе нет Guest Additions, а rsync на Windows нет: общую папку отключаем,
  # файлы для Ansible загружаем в ВМ провижинером "file" (см. ниже).
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider "virtualbox" do |v|
    v.memory = 512   # 256 МБ мало для yum с метаданными EPEL
  end

  # 1. Чиним репозитории и ставим Ansible внутри ВМ
  config.vm.provision "repos-and-ansible", type: "shell", inline: <<-'SHELL'
    set -e
    # CentOS 7 снят с поддержки: mirrorlist мёртв. Пишем CentOS-Base.repo сами
    # и пробуем зеркала по очереди (vault иногда отвечает 403 / ограничивает частоту).
    write_repo() {
      for r in base:os updates:updates extras:extras; do
        id=${r%%:*}; dir=${r##*:}
        printf '[%s]\nname=CentOS-7 - %s\nbaseurl=%s/%s/$basearch/\ngpgcheck=1\ngpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7\n\n' "$id" "$id" "$1" "$dir"
      done > /etc/yum.repos.d/CentOS-Base.repo
    }
    ok=0
    for base in http://vault.centos.org/centos/7 https://archive.kernel.org/centos-vault/7.9.2009; do
      write_repo "$base"
      for try in 1 2 3; do
        yum clean all >/dev/null 2>&1 || true
        if yum -q makecache; then ok=1; break 2; fi
        echo "repo $base: попытка $try не удалась, ждём 15 с"
        sleep 15
      done
    done
    [ "$ok" = 1 ] || { echo "Не удалось получить метаданные CentOS ни с одного зеркала"; exit 1; }
    # свежие корневые сертификаты, иначе HTTPS к архиву EPEL может не пройти
    yum update -y ca-certificates
    yum install -y epel-release
    # EPEL 7 тоже перенесён в архив
    sed -i -e 's|^metalink=|#metalink=|' \
           -e 's|^#[[:space:]]*baseurl=http://download.fedoraproject.org/pub/epel|baseurl=https://archive.fedoraproject.org/pub/archive/epel|' \
           /etc/yum.repos.d/epel.repo
    yum clean all
    yum install -y ansible
  SHELL

  # 2. Загружаем каталог provisioning в ВМ
  config.vm.provision "upload", type: "file", source: "provisioning", destination: "/tmp/provisioning_upload"

  config.vm.provision "place-files", type: "shell", inline: <<-'SHELL'
    set -e
    rm -rf /home/vagrant/provisioning
    mkdir -p /home/vagrant/provisioning
    src=$(dirname "$(find /tmp/provisioning_upload -name playbook.yml | head -n1)")
    cp -a "$src"/. /home/vagrant/provisioning/
    chown -R vagrant:vagrant /home/vagrant/provisioning
    rm -rf /tmp/provisioning_upload
  SHELL

  # 3. Ansible запускается внутри каждой ВМ (на Windows-хосте Ansible нет)
  config.vm.provision "ansible_local" do |ansible|
    ansible.install = false
    ansible.provisioning_path = "/home/vagrant/provisioning"
    ansible.playbook = "playbook.yml"
    ansible.become = true
    # Vagrant не определил версию Ansible и включил режим 1.8 (ключ --sudo,
    # которого в Ansible 2.9 нет). Задаём режим явно: будет --become.
    ansible.compatibility_mode = "2.0"
    ansible.verbose = "v"
  end

  config.vm.define "ns01" do |ns01|
    ns01.vm.network "private_network", ip: "192.168.50.10", virtualbox__intnet: "dns"
    ns01.vm.hostname = "ns01"
  end

  config.vm.define "ns02" do |ns02|
    ns02.vm.network "private_network", ip: "192.168.50.11", virtualbox__intnet: "dns"
    ns02.vm.hostname = "ns02"
  end

  config.vm.define "client" do |client|
    client.vm.network "private_network", ip: "192.168.50.15", virtualbox__intnet: "dns"
    client.vm.hostname = "client"
  end

  config.vm.define "client2" do |client2|
    client2.vm.network "private_network", ip: "192.168.50.16", virtualbox__intnet: "dns"
    client2.vm.hostname = "client2"
  end
end
```

### 5.3 Базовая настройка (Ansible)

Что делает первая часть playbook для всех хостов:

- переключает репозитории CentOS 7 на `vault.centos.org` (о причине — в разделе 10);
- ставит `bind`, `bind-utils`, `vim`;
- включает `chronyd`: на DNS-серверах время должно совпадать (иначе TSIG-подпись и трансфер зон могут не работать). Пакет `ntp` не ставим — в CentOS уже есть chrony;
- копирует ключ `named.zonetransfer.key`.

`resolv.conf` для серверов делаем шаблоном Jinja2, потому что `ns01` и `ns02` слушают каждый на своём адресе (`listen-on port 53 { 192.168.50.10; }` и `{ 192.168.50.11; }`, проверяется через `ss -tulpn`), и каждый должен ходить в DNS сам к себе:

`provisioning/servers-resolv.conf.j2`

```jinja
domain dns.lab
search dns.lab
{% if ansible_hostname == 'ns02' %}
nameserver 192.168.50.11
{% endif %}
{% if ansible_hostname == 'ns01' %}
nameserver 192.168.50.10
{% endif %}
```

### 5.4 Имена в зоне dns.lab

В конец `named.dns.lab` добавлены записи `web1` и `web2`, значение `serial` увеличено на 1 (по нему slave понимает, что зона изменилась).

`provisioning/named.dns.lab`

```dns
$TTL 3600
; описание зоны dns.lab.
$ORIGIN dns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201408 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; Web
web1            IN      A       192.168.50.15
web2            IN      A       192.168.50.16
```

### 5.5 Новая зона newdns.lab

Зона объявляется на обоих серверах (master на ns01, slave на ns02, см. `named.conf` ниже), файл зоны лежит только на ns01. Права на файл: `0660`, владелец `root`, группа `named`.

`provisioning/named.newdns.lab`

```dns
$TTL 3600
; описание зоны newdns.lab.
$ORIGIN newdns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201008 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; WWW
www             IN      A       192.168.50.15
www             IN      A       192.168.50.16
```

### 5.6 Split-DNS

**Шаг 1. Урезанная копия dns.lab для client.** Это копия `named.dns.lab` без записи `web2`. Имя файла может быть любым, имя зоны внутри остаётся `dns.lab`.

`provisioning/named.dns.lab.client`

```dns
$TTL 3600
; описание зоны dns.lab для client (только web1)
$ORIGIN dns.lab.
@               IN      SOA     ns01.dns.lab. root.dns.lab. (
                            2711201408 ; serial
                            3600       ; refresh (1 hour)
                            600        ; retry (10 minutes)
                            86400      ; expire (1 day)
                            600        ; minimum (10 minutes)
                        )

                IN      NS      ns01.dns.lab.
                IN      NS      ns02.dns.lab.

; DNS Servers
ns01            IN      A       192.168.50.10
ns02            IN      A       192.168.50.11

; Web
web1            IN      A       192.168.50.15
```

**Шаг 2. Ключи и ACL.** Генерируем два TSIG-ключа на ns01 (команда может выполняться долго из-за нехватки энтропии):

```bash
tsig-keygen client-key
tsig-keygen client2-key
```

Если нужен другой алгоритм: `tsig-keygen -a hmac-md5 <имя>`. В конфиге ключи и ACL описываются одинаково на master и slave:

```nginx
key "client-key" {
    algorithm hmac-sha256;
    secret "IQg171Ht4mdGYcjjYKhI9gSc1fhoxzHZB+h2NMtyZWY=";
};
key "client2-key" {
    algorithm hmac-sha256;
    secret "m7r7SpZ9KBcA4kOl1JHQQnUiIlpQA1IJ9xkBHwdRAHc=";
};

acl client  { !key client2-key; key client-key;  192.168.50.15; };
acl client2 { !key client-key;  key client2-key; 192.168.50.16; };
```

Смысл ACL: `client` — это хост с адресом 192.168.50.15 **или** запрос, подписанный `client-key` (и не `client2-key`). Для `client2` — зеркально. Подпись ключом нужна для трансфера зон с master на slave: slave подписывает запрос нужным ключом и попадает в нужный view.

**Шаг 3. View.** Все зоны переносим внутрь view:

- `view "client"` — `dns.lab` (из `named.dns.lab.client`, только `web1`) и `newdns.lab`;
- `view "client2"` — `dns.lab` (полная, из `named.dns.lab`) и обратная зона `50.168.192.in-addr.arpa`; зоны `newdns.lab` здесь нет;
- `view "default"` — всё остальное, в самом конце.

#### /etc/named.conf на ns01 (master)

`provisioning/master-named.conf`

```nginx
options {
    // На каком порту и IP-адресе будет работать служба
    listen-on port 53 { 192.168.50.10; };
    listen-on-v6 port 53 { ::1; };

    directory           "/var/named";
    dump-file           "/var/named/data/cache_dump.db";
    statistics-file     "/var/named/data/named_stats.txt";
    memstatistics-file  "/var/named/data/named_mem_stats.txt";

    recursion yes;
    allow-query { any; };
    allow-transfer { any; };

    dnssec-enable yes;
    dnssec-validation yes;

    bindkeys-file "/etc/named.iscdlv.key";
    managed-keys-directory "/var/named/dynamic";
    pid-file "/run/named/named.pid";
    session-keyfile "/run/named/session.key";
};

logging {
    channel default_debug {
        file "data/named.run";
        severity dynamic;
    };
};

// RNDC Control for client
key "rndc-key" {
    algorithm hmac-md5;
    secret "GrtiE9kz16GK+OKKU/qJvQ==";
};
controls {
    inet 192.168.50.10 allow { 192.168.50.15; 192.168.50.16; } keys { "rndc-key"; };
};

key "client-key" {
    algorithm hmac-sha256;
    secret "IQg171Ht4mdGYcjjYKhI9gSc1fhoxzHZB+h2NMtyZWY=";
};
key "client2-key" {
    algorithm hmac-sha256;
    secret "m7r7SpZ9KBcA4kOl1JHQQnUiIlpQA1IJ9xkBHwdRAHc=";
};

// ZONE TRANSFER WITH TSIG
include "/etc/named.zonetransfer.key";
server 192.168.50.11 {
    keys { "zonetransfer.key"; };
};

acl client  { !key client2-key; key client-key;  192.168.50.15; };
acl client2 { !key client-key;  key client2-key; 192.168.50.16; };

view "client" {
    match-clients { client; };

    zone "dns.lab" {
        type master;
        file "/etc/named/named.dns.lab.client";
        also-notify { 192.168.50.11 key client-key; };
    };

    zone "newdns.lab" {
        type master;
        file "/etc/named/named.newdns.lab";
        also-notify { 192.168.50.11 key client-key; };
    };
};

view "client2" {
    match-clients { client2; };

    zone "dns.lab" {
        type master;
        file "/etc/named/named.dns.lab";
        also-notify { 192.168.50.11 key client2-key; };
    };

    zone "50.168.192.in-addr.arpa" {
        type master;
        file "/etc/named/named.dns.lab.rev";
        also-notify { 192.168.50.11 key client2-key; };
    };
};

// default должен быть последним
view "default" {
    match-clients { any; };

    zone "." IN {
        type hint;
        file "named.ca";
    };

    include "/etc/named.rfc1912.zones";
    include "/etc/named.root.key";

    zone "dns.lab" {
        type master;
        allow-transfer { key "zonetransfer.key"; };
        file "/etc/named/named.dns.lab";
    };

    zone "50.168.192.in-addr.arpa" {
        type master;
        allow-transfer { key "zonetransfer.key"; };
        file "/etc/named/named.dns.lab.rev";
    };

    zone "ddns.lab" {
        type master;
        allow-transfer { key "zonetransfer.key"; };
        allow-update { key "zonetransfer.key"; };
        file "/etc/named/named.ddns.lab";
    };

    zone "newdns.lab" {
        type master;
        allow-transfer { key "zonetransfer.key"; };
        file "/etc/named/named.newdns.lab";
    };
};
```

#### /etc/named.conf на ns02 (slave)

То же самое, но зоны `type slave`, а забираются они с ns01 с подписью нужным ключом. Файлы slave-зон у каждого view свои (`client.dns.lab`, `client2.dns.lab`, `default.dns.lab` и т. д.) и лежат в `/var/named/slaves`.

`provisioning/slave-named.conf`

```nginx
options {
    listen-on port 53 { 192.168.50.11; };
    listen-on-v6 port 53 { ::1; };

    directory           "/var/named";
    dump-file           "/var/named/data/cache_dump.db";
    statistics-file     "/var/named/data/named_stats.txt";
    memstatistics-file  "/var/named/data/named_mem_stats.txt";

    recursion yes;
    allow-query { any; };
    allow-transfer { any; };

    dnssec-enable yes;
    dnssec-validation yes;

    bindkeys-file "/etc/named.iscdlv.key";
    managed-keys-directory "/var/named/dynamic";
    pid-file "/run/named/named.pid";
    session-keyfile "/run/named/session.key";
};

logging {
    channel default_debug {
        file "data/named.run";
        severity dynamic;
    };
};

// RNDC Control for client
key "rndc-key" {
    algorithm hmac-md5;
    secret "GrtiE9kz16GK+OKKU/qJvQ==";
};
controls {
    inet 192.168.50.11 allow { 192.168.50.15; 192.168.50.16; } keys { "rndc-key"; };
};

key "client-key" {
    algorithm hmac-sha256;
    secret "IQg171Ht4mdGYcjjYKhI9gSc1fhoxzHZB+h2NMtyZWY=";
};
key "client2-key" {
    algorithm hmac-sha256;
    secret "m7r7SpZ9KBcA4kOl1JHQQnUiIlpQA1IJ9xkBHwdRAHc=";
};

// ZONE TRANSFER WITH TSIG
include "/etc/named.zonetransfer.key";

acl client  { !key client2-key; key client-key;  192.168.50.15; };
acl client2 { !key client-key;  key client2-key; 192.168.50.16; };

view "client" {
    match-clients { client; };

    zone "dns.lab" {
        type slave;
        masters { 192.168.50.10 key client-key; };
        file "slaves/client.dns.lab";
    };

    zone "newdns.lab" {
        type slave;
        masters { 192.168.50.10 key client-key; };
        file "slaves/client.newdns.lab";
    };
};

view "client2" {
    match-clients { client2; };

    zone "dns.lab" {
        type slave;
        masters { 192.168.50.10 key client2-key; };
        file "slaves/client2.dns.lab";
    };

    zone "50.168.192.in-addr.arpa" {
        type slave;
        masters { 192.168.50.10 key client2-key; };
        file "slaves/client2.dns.lab.rev";
    };
};

view "default" {
    match-clients { any; };

    zone "." IN {
        type hint;
        file "named.ca";
    };

    include "/etc/named.rfc1912.zones";
    include "/etc/named.root.key";

    zone "dns.lab" {
        type slave;
        masters { 192.168.50.10 key "zonetransfer.key"; };
        file "slaves/default.dns.lab";
    };

    zone "50.168.192.in-addr.arpa" {
        type slave;
        masters { 192.168.50.10 key "zonetransfer.key"; };
        file "slaves/default.dns.lab.rev";
    };

    zone "ddns.lab" {
        type slave;
        masters { 192.168.50.10 key "zonetransfer.key"; };
        file "slaves/default.ddns.lab";
    };

    zone "newdns.lab" {
        type slave;
        masters { 192.168.50.10 key "zonetransfer.key"; };
        file "slaves/default.newdns.lab";
    };
};
```

#### Проверка синтаксиса

После правок конфигов и зон перед перезапуском службы:

```bash
named-checkconf /etc/named.conf
named-checkzone dns.lab /etc/named/named.dns.lab
named-checkzone dns.lab /etc/named/named.dns.lab.client
named-checkzone newdns.lab /etc/named/named.newdns.lab
```

### 5.7 Итоговый playbook

`provisioning/playbook.yml`

```yaml
---
# ---------- Все хосты: репозитории, пакеты, время, ключ для трансфера зон ----------
- hosts: all
  become: yes
  tasks:
    # CentOS 7 снят с поддержки: mirrorlist больше не работает, переключаем на vault
    - name: disable dead mirrorlist
      replace:
        path: /etc/yum.repos.d/CentOS-Base.repo
        regexp: '^mirrorlist='
        replace: '#mirrorlist='

    - name: use vault.centos.org as baseurl
      replace:
        path: /etc/yum.repos.d/CentOS-Base.repo
        regexp: '^#\s*baseurl=http://mirror.centos.org'
        replace: 'baseurl=http://vault.centos.org'

    - name: install packages
      yum:
        name:
          - bind
          - bind-utils
          - vim
        state: latest
        update_cache: true

    - name: start chronyd
      service:
        name: chronyd
        state: started
        enabled: true

    - name: copy transferkey to all servers and the client
      copy:
        src: named.zonetransfer.key
        dest: /etc/named.zonetransfer.key
        owner: root
        group: named
        mode: "0644"

# ---------- ns01 (master) ----------
- hosts: ns01
  become: yes
  tasks:
    - name: copy named.conf
      copy:
        src: master-named.conf
        dest: /etc/named.conf
        owner: root
        group: named
        mode: "0640"

    - name: copy zones
      copy:
        src: "{{ item }}"
        dest: /etc/named/
        owner: root
        group: named
        mode: "0660"
      with_items:
        - named.ddns.lab
        - named.dns.lab
        - named.dns.lab.client
        - named.dns.lab.rev
        - named.newdns.lab

    - name: copy resolv.conf to the servers
      template:
        src: servers-resolv.conf.j2
        dest: /etc/resolv.conf
        owner: root
        group: root
        mode: "0644"

    - name: set /etc/named permissions
      file:
        path: /etc/named
        owner: root
        group: named
        mode: "0670"

    # SELinux остаётся Enforcing: возвращаем штатные контексты файлов
    - name: restore SELinux contexts
      command: restorecon -R /etc/named.conf /etc/named /etc/named.zonetransfer.key
      changed_when: false

    - name: check named.conf syntax
      command: named-checkconf /etc/named.conf
      changed_when: false

    - name: ensure named is running and enabled
      service:
        name: named
        state: restarted
        enabled: yes

# ---------- ns02 (slave) ----------
- hosts: ns02
  become: yes
  tasks:
    - name: copy named.conf
      copy:
        src: slave-named.conf
        dest: /etc/named.conf
        owner: root
        group: named
        mode: "0640"

    - name: copy resolv.conf to the servers
      template:
        src: servers-resolv.conf.j2
        dest: /etc/resolv.conf
        owner: root
        group: root
        mode: "0644"

    - name: set /etc/named permissions
      file:
        path: /etc/named
        owner: root
        group: named
        mode: "0670"

    # файлы slave-зон named пишет только сюда (контекст named_cache_t)
    - name: ensure /var/named/slaves exists
      file:
        path: /var/named/slaves
        state: directory
        owner: named
        group: named
        mode: "0770"

    - name: restore SELinux contexts
      command: restorecon -R /etc/named.conf /etc/named /etc/named.zonetransfer.key /var/named/slaves
      changed_when: false

    - name: check named.conf syntax
      command: named-checkconf /etc/named.conf
      changed_when: false

    - name: ensure named is running and enabled
      service:
        name: named
        state: restarted
        enabled: yes

# ---------- client, client2 ----------
- hosts: client,client2
  become: yes
  tasks:
    - name: copy resolv.conf to the client
      copy:
        src: client-resolv.conf
        dest: /etc/resolv.conf
        owner: root
        group: root
        mode: "0644"

    - name: copy rndc conf file
      copy:
        src: rndc.conf
        dest: /home/vagrant/rndc.conf
        owner: vagrant
        group: vagrant
        mode: "0644"

    - name: copy motd to the client
      copy:
        src: client-motd
        dest: /etc/motd
        owner: root
        group: root
        mode: "0644"
```

* * *

## 6\. Запуск

```bash
vagrant up                 # создать ВМ и выполнить provisioning
vagrant provision          # повторно применить playbook после правок
vagrant ssh client         # зайти на клиента
```

ВМ поднимаются по порядку `ns01`, `ns02`, `client`, `client2`: сначала должен стартовать master, потом slave.

Если `vagrant up` уже падал, начните с чистого листа (скачанный бокс останется в кэше):

```bash
vagrant destroy -f
vagrant up
```

Ansible выполняется внутри каждой ВМ, поэтому `vagrant up` работает и на Windows-хосте без WSL.

* * *

## 7\. Проверка

| Хост | `www.newdns.lab` | `web1.dns.lab` | `web2.dns.lab` |
| --- | --- | --- | --- |
| client | 192.168.50.15, 192.168.50.16 | 192.168.50.15 | нет ответа |
| client2 | нет ответа | 192.168.50.15 | 192.168.50.16 |

### На client

```bash
dig @192.168.50.10 www.newdns.lab +short
dig @192.168.50.10 web1.dns.lab   +short
dig @192.168.50.10 web2.dns.lab                 # NXDOMAIN, ANSWER: 0

ping -c2 www.newdns.lab        # отвечает
ping -c2 web1.dns.lab          # 192.168.50.15
ping -c2 web2.dns.lab          # ping: web2.dns.lab: Name or service not known
```

Вывод `ping` :

```text
[vagrant@client ~]$ ping -c2 www.newdns.lab
PING www.newdns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from client (192.168.50.15): icmp_seq=1 ttl=64 time=0.009 ms
64 bytes from client (192.168.50.15): icmp_seq=2 ttl=64 time=0.018 ms

--- www.newdns.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.009/0.013/0.018/0.005 ms
[vagrant@client ~]$ ping -c2 web1.dns.lab
PING web1.dns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from client (192.168.50.15): icmp_seq=1 ttl=64 time=0.007 ms
64 bytes from client (192.168.50.15): icmp_seq=2 ttl=64 time=0.018 ms

--- web1.dns.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.007/0.012/0.018/0.006 ms
[vagrant@client ~]$ ping -c2 web2.dns.lab
ping: web2.dns.lab: Name or service not known
[vagrant@client ~]$
```

Вывод: client видит обе зоны, но в `dns.lab` ему доступна только запись `web1`.

### На client2

```bash
dig @192.168.50.10 web1.dns.lab   +short
dig @192.168.50.10 web2.dns.lab   +short
dig @192.168.50.10 www.newdns.lab               # нет ответа (NXDOMAIN или SERVFAIL)

ping -c2 www.newdns.lab        # ping: www.newdns.lab: Name or service not known
ping -c2 web1.dns.lab          # 192.168.50.15
ping -c2 web2.dns.lab          # 192.168.50.16
```

Вывод: client2 видит всю зону `dns.lab` и не видит `newdns.lab`.

Вывод ping

```bash
[vagrant@client2 ~]$
[vagrant@client2 ~]$ ping -c2 www.newdns.lab
ping: www.newdns.lab: Name or service not known
[vagrant@client2 ~]$ ping -c2 web1.dns.lab
PING web1.dns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from 192.168.50.15 (192.168.50.15): icmp_seq=1 ttl=64 time=0.875 ms
64 bytes from 192.168.50.15 (192.168.50.15): icmp_seq=2 ttl=64 time=0.372 ms

--- web1.dns.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.372/0.623/0.875/0.252 ms
[vagrant@client2 ~]$ ping -c2 web2.dns.lab
PING web2.dns.lab (192.168.50.16) 56(84) bytes of data.
64 bytes from client2 (192.168.50.16): icmp_seq=1 ttl=64 time=0.010 ms
64 bytes from client2 (192.168.50.16): icmp_seq=2 ttl=64 time=0.020 ms

--- web2.dns.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.010/0.015/0.020/0.005 ms
[vagrant@client2 ~]$
```

### Master и slave отдают одинаковое

Повторите все проверки, обращаясь к slave (`@192.168.50.11`), либо временно уберите `nameserver 192.168.50.10` из `/etc/resolv.conf` на клиенте. Результат должен быть идентичным.

Что смотреть на ns02, если ответы отличаются:

```bash
ls -l /var/named/slaves/              # файлы зон по каждому view
journalctl -u named --no-pager | grep -i -E 'transfer|denied|refused'
ss -tulpn | grep :53                  # named слушает 192.168.50.11:53
```

* * *

## 8\. Повторяемость (Ansible)

Playbook идемпотентен: при повторном `vagrant provision` меняются только изменённые файлы, `named` перезапускается. Если правите зону вручную, увеличивайте `serial`, иначе slave не обновит свою копию.

* * *

## 9\. Особенности реализации и заметки

- **`vagrant-vbguest` ломает `vagrant up`.** Ошибка `Could not resolve host: mirrorlist.centos.org` на команде `yum install -y centos-release` — это плагин, а не playbook. Решение: `config.vbguest.auto_update = false` (или `vagrant plugin uninstall vagrant-vbguest`).
- **`ansible-playbook: error: unrecognized arguments: --sudo`.** Vagrant не определил версию Ansible внутри ВМ и включил режим совместимости 1.8, который передаёт устаревший `--sudo`. Лечится строкой `ansible.compatibility_mode = "2.0"` в Vagrantfile.
- **`HTTPS Error 403 - Forbidden` от `vault.centos.org`.** Vault иногда ограничивает частоту запросов, из-за чего на одной из ВМ не скачиваются метаданные. Shell-провижинер сам пишет `CentOS-Base.repo`, делает до трёх попыток и при неудаче переключается на запасное зеркало `archive.kernel.org/centos-vault/7.9.2009`. Если упало, повторите `vagrant provision <имя ВМ>`.
- **`ansible_local` вместо `ansible`.** На Windows-хосте нет Ansible, поэтому он ставится в ВМ (EPEL 7 тоже в архиве, адрес переписывается на `archive.fedoraproject.org`), а каталог `provisioning/` загружается провижинером `file`.
- **CentOS 7 снят с поддержки.** `mirrorlist.centos.org` больше не отвечает, `yum` не находит пакеты. В playbook репозитории `CentOS-Base.repo` переводятся на `vault.centos.org` (две задачи `replace`).
- **chrony вместо ntp.** В CentOS 7 уже есть `chronyd`, его достаточно включить. Если ставить `ntp`, `chronyd` нужно остановить и убрать из автозагрузки.
- **Файлы slave-зон по одному на view.** Два view не могут писать в один и тот же файл, поэтому имена различаются (`client.dns.lab`, `client2.dns.lab`, `default.dns.lab`). Это же нужно для SELinux (раздел 9).
- **Ключи трансфера привязаны к view.** На slave `masters { 192.168.50.10 key client-key; }` в view `client`, `... key client2-key; }` в `client2` и `key "zonetransfer.key"` в `default`. Поэтому на slave нет общего `server ... keys {...}`: он бы подписывал все запросы одним ключом.
- **`dnssec-enable yes`** допустима в BIND 9.11 (CentOS 7). В новых версиях BIND эту опцию нужно удалить.
- **`view "default"` всегда последний**, зон вне view быть не должно.
- **serial** увеличивается при каждой правке зоны (`2711201407` → `2711201408` для `dns.lab`, `2711201007` → `2711201008` для `newdns.lab`).
- **Права:** `/etc/named` — `0670 root:named`, файлы зон — `0660 root:named`.
- В методичке `client1` — это хост `client`.
- Конфиги проверяются `named-checkconf`, зоны — `named-checkzone`.

* * *

## 10\. Глоссарий

| Термин | Значение |
| --- | --- |
| DNS | система доменных имён, сопоставляет имена и IP |
| Зона | часть пространства имён, обслуживаемая как единое целое одним сервером |
| Домен | узел дерева имён со всеми подчинёнными узлами |
| FQDN | полное имя от корня с точкой в конце |
| Ресурсная запись (RR) | строка зоны: NAME, TTL, CLASS, TYPE, DATA |
| A / AAAA | запись имени на IPv4 / IPv6 |
| NS  | запись об обслуживающем зону сервере |
| SOA | начальная запись зоны (serial, refresh, retry, expire, minimum) |
| PTR | обратная запись (IP → имя) |
| CNAME | псевдоним |
| TTL | время жизни записи в кэше |
| serial | номер версии зоны; рост serial сигнализирует slave об изменении |
| Master / Slave | основной сервер зоны и сервер, копирующий зону с master |
| Трансфер зоны (AXFR) | передача файла зоны с master на slave |
| Рекурсия | опрос других серверов от имени клиента для получения ответа |
| TSIG | подпись DNS-сообщений общим секретом |
| ACL | именованный список адресов/ключей в named.conf |
| View | представление: набор зон для клиентов, подходящих под `match-clients` |
| Split-DNS | выдача разных версий зон разным клиентам |
| rndc | утилита удалённого управления named |
| named_cache_t | SELinux-тип каталогов, куда named разрешено писать |

* * *

## 11\. Вопросы для самопроверки

1.  Чем зона отличается от домена? Приведите пример, когда они не совпадают.
2.  Что такое FQDN и зачем нужна точка в конце имени?
3.  Какие поля есть у ресурсной записи DNS и что означает класс `IN`?
4.  Для чего нужна SOA-запись и что произойдёт, если изменить зону, но не увеличить `serial`?
5.  Что такое split-DNS и в каких ситуациях он применяется?
6.  Как BIND выбирает `view` для входящего запроса? Почему `view "default"` должен идти последним?
7.  Почему при использовании view нельзя оставлять зоны вне view?
8.  Зачем нужны TSIG-ключи в ACL и как slave «попадает» в нужный view на master?
9.  Почему два view на slave не могут писать зону в один и тот же файл?
10. Почему в каталоге `/etc/named` slave не может сохранять файлы зон при включённом SELinux и куда их нужно писать?
11. Как проверить синтаксис `named.conf` и файла зоны до перезапуска службы?
12. Как убедиться, что master и slave отдают одинаковые ответы?

* * *

## 12\. Источники

- Методичка OTUS «Vagrant-стенд c DNS»
- Стенд: https://github.com/erlong15/vagrant-bind
- Статья о DNS: https://ru.wikipedia.org/wiki/DNS
- DNS сервер BIND (теория): https://habr.com/ru/post/137587/
- Настройка Split DNS на одном сервере BIND: https://www.dmosk.ru/miniinstruktions.php?mini=split-dns-bind
- Split DNS: заставим BIND работать на два фронта: http://samag.ru/archive/article/771
- DNS BIND Zone Transfers and Updates: https://www.zytrax.com/books/dns/ch7/xfer.html