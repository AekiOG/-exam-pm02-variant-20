# Экзамен ПМ.02 — вариант 20 (ALT Linux)

Комплект подготовлен для двух виртуальных машин ALT Linux. Имена хостов пишутся **без буквы N**.

## Переменные стенда

| Параметр | srv-1 | srv-2 |
|---|---|---|
| Hostname / FQDN | `srv-1-20.exam-pm.aitu` | `srv-2-20.exam-pm.aitu` |
| Внутренний IPv4 | `172.28.20.1/24` | `172.28.20.2/24` |
| Роль | Samba AD DC, Ansible, NGINX reverse proxy | член домена, Docker + NGINX |

Домен DNS/realm: `exam-pm.aitu`. Короткое имя домена (NetBIOS): `EXAM-PM`. DNS-клиентом обеих ВМ для внутренней сети должен быть `172.28.20.1` после развёртывания Samba. Внешний адаптер оставьте получать настройки по DHCP; не заменяйте его шлюз по умолчанию.

> Пароль `@itu.c0rp` встречается в исходной методичке одногруппника. Это учебный пример, а не безопасный пароль. Используйте его только если преподаватель ожидает именно его; иначе задайте свой и замените во всех командах.

## Перед началом

1. У обеих ВМ должны быть два сетевых адаптера: внешний (NAT/мост, DHCP) и внутренний (одна общая внутренняя сеть).
2. На обеих ВМ войдите под `root` для системной настройки. Для Ansible далее используется обычный пользователь `user`.
3. Узнайте имена интерфейсов: `ip -br link` и `ip -br address`. Ниже `enp0s8` — пример; замените его на фактическое имя внутреннего интерфейса.
4. Убедитесь, что на внутреннем интерфейсе нет DHCP-адреса из другой подсети.

## 1. Сеть и имена узлов

### 1.1 Имена (на каждой ВМ)

На srv-1:

```bash
hostnamectl set-hostname srv-1-20.exam-pm.aitu
```

На srv-2:

```bash
hostnamectl set-hostname srv-2-20.exam-pm.aitu
```

Проверьте: `hostnamectl` и `hostname -f`.

### 1.2 Статический адрес внутреннего интерфейса

Сначала определите, чем управляется сеть: `systemctl is-active NetworkManager`. Если NetworkManager активен, удобнее использовать `nmtui` (при необходимости установите `NetworkManager-tui`) или `nmcli`. Пример через `nmcli` (замените `enp0s8`):

На srv-1:

```bash
nmcli con add type ethernet ifname enp0s8 con-name exam-internal ipv4.method manual ipv4.addresses 172.28.20.1/24 ipv4.never-default yes
nmcli con up exam-internal
```

На srv-2:

```bash
nmcli con add type ethernet ifname enp0s8 con-name exam-internal ipv4.method manual ipv4.addresses 172.28.20.2/24 ipv4.never-default yes
nmcli con up exam-internal
```

Если профиль уже существует, не создавайте второй профиль вслепую: отредактируйте существующий через `nmtui`/`nmcli con mod`. Не задавайте gateway на внутреннем интерфейсе. Если NetworkManager не используется, настройте внутренний интерфейс штатными для установленной версии ALT Linux файлами в `/etc/net/ifaces/<интерфейс>/` (параметры `options` и `ipv4address`); точное имя интерфейса и формат проверьте по существующим конфигам системы.

Проверьте на обеих машинах:

```bash
ip -br address
ip route
ping -c 4 172.28.20.1   # с srv-2
ping -c 4 172.28.20.2   # с srv-1
```

### 1.3 /etc/hosts до настройки DNS Samba

На **обеих** ВМ добавьте (не дублируйте строки при повторном выполнении):

```bash
cat >> /etc/hosts <<'EOF'
172.28.20.1 srv-1-20.exam-pm.aitu srv-1-20
172.28.20.2 srv-2-20.exam-pm.aitu srv-2-20
172.28.20.1 mynewsite.aitu
EOF
```

Проверка: `getent hosts srv-1-20.exam-pm.aitu srv-2-20.exam-pm.aitu mynewsite.aitu`.

### 1.4 Wireshark на srv-2

Установите Wireshark из доступного репозитория ALT Linux (название GUI-пакета зависит от репозитория/версии; проверьте `apt-cache search wireshark`). Запустите захват на внутреннем интерфейсе, фильтр отображения `icmp`, затем с srv-2 выполните `ping -c 4 172.28.20.1`. Для проверки внешнего адреса узнайте внешний IPv4 srv-1 командой `ip -4 address` и пропингуйте его с srv-2; внешний адрес может измениться из-за DHCP. Сохраните актуальный `.pcapng` с запросами и ответами. Если проверяется внешний обмен через интернет, дополнительно проверьте доступность внешнего узла и фиксируйте именно тот обмен, который требует преподаватель.

## 2. Ansible: atop, btop и hosts

На обеих ВМ проверьте SSH-сервер и запустите его (имя службы обычно `sshd`):

```bash
systemctl enable --now sshd
```

На srv-1 установите Ansible:

```bash
apt-get update
apt-get install -y ansible git
```

Создайте/используйте обычного пользователя `user` на обеих ВМ. На обеих ВМ от root разрешите ему sudo без пароля (для учебного стенда):

```bash
install -d -m 0750 /etc/sudoers.d
echo 'user ALL=(ALL:ALL) NOPASSWD: ALL' > /etc/sudoers.d/user
chmod 0440 /etc/sudoers.d/user
visudo -cf /etc/sudoers.d/user
```

На srv-1 переключитесь на `user`, создайте ключ и скопируйте его на обе машины:

```bash
su - user
ssh-keygen -t ed25519
ssh-copy-id user@srv-1-20.exam-pm.aitu
ssh-copy-id user@srv-2-20.exam-pm.aitu
```

Скопируйте каталог `ansible/` из этого репозитория на srv-1 (или клонируйте свой GitHub-репозиторий), затем из него выполните:

```bash
cd ansible
ansible -i inventory.ini base -m ping
ansible-playbook -i inventory.ini playbook.yml
```

Проверка на обеих ВМ: `dpkg -l atop btop` (либо `apt-cache policy atop btop`) и `grep mynewsite.aitu /etc/hosts`. Если APT не находит `btop`, проверьте подключённые репозитории ALT Linux и доступность пакета для вашей версии ОС.

## 3. Samba AD Domain Controller на srv-1

**Внимание:** следующие команды подготовки удаляют старые базы/конфигурацию Samba. Выполняйте только на чистой ВМ до создания домена. Не повторяйте на уже работающем контроллере.

На srv-1 от root:

```bash
apt-get update
apt-get install -y task-samba-dc
for service in smb nmb krb5kdc slapd bind; do
  systemctl disable --now "$service" 2>/dev/null || true
done
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba /var/cache/samba
mkdir -p /var/lib/samba/sysvol
```

Разверните домен. В этой методичке используется единое короткое имя `EXAM-PM` (не `aitu`), согласованное с `--domain=EXAM-PM`:

```bash
samba-tool domain provision \
  --realm=exam-pm.aitu \
  --domain=EXAM-PM \
  --server-role=dc \
  --dns-backend=SAMBA_INTERNAL \
  --adminpass='@itu.c0rp' \
  --host-ip=172.28.20.1 \
  --option="dns forwarder=8.8.8.8"
```

После успешного provision используйте сгенерированный Kerberos-конфиг Samba:

```bash
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
```

Настройте локальный DNS-резолвер контроллера. Сначала проверьте наличие файла `/etc/resolvconf.conf`; не добавляйте параметры в опечатанный путь `/erc/...`. Для систем с resolvconf:

```bash
cat >> /etc/resolvconf.conf <<'EOF'
name_servers=127.0.0.1
search_domains=exam-pm.aitu
EOF
resolvconf -u
```

Если ваша сборка ALT Linux использует другой механизм управления `/etc/resolv.conf`, настройте его штатным способом так, чтобы DNS srv-1 указывал на `127.0.0.1` локально, а srv-2 — на `172.28.20.1`; не перезаписывайте файл, которым управляет служба, без проверки.

Запустите контроллер:

```bash
systemctl enable --now samba
systemctl status samba --no-pager
samba-tool domain info 127.0.0.1
smbclient -L localhost -U administrator
```

Проверьте DNS SRV-записи, например `host -t SRV _ldap._tcp.exam-pm.aitu` и `host -t SRV _kerberos._udp.exam-pm.aitu`. Если утилита `host` отсутствует, установите пакет с DNS-утилитами из репозитория ALT Linux.

### 3.1 Ввод srv-2 в домен

На srv-2 настройте DNS внутреннего интерфейса на `172.28.20.1` и search domain `exam-pm.aitu`. Убедитесь, что `getent hosts srv-1-20.exam-pm.aitu` и `host -t SRV _ldap._tcp.exam-pm.aitu` возвращают правильные результаты.

Установите клиентские компоненты и присоедините машину (синтаксис команды `system-auth` зависит от версии пакета; сверяйтесь с `system-auth write ad --help`, если команда отличается):

```bash
apt-get update
apt-get install -y task-auth-ad-sssd
system-auth write ad exam-pm.aitu srv-2-20 EXAM-PM administrator '@itu.c0rp'
reboot
```

После перезагрузки проверьте доменное разрешение имён и учётных записей: `getent passwd 'EXAM-PM\administrator'`, `id 'EXAM-PM\administrator'`, а также `systemctl status sssd`. Фактический формат имени пользователя может зависеть от настроек SSSD.

### 3.2 Создание учётных записей на srv-1

Создайте администратора варианта 20 и добавьте в Domain Admins. Для максимальных административных полномочий в рамках стандартных групп AD добавьте также в Enterprise Admins и Schema Admins (если группы доступны в данной конфигурации):

```bash
samba-tool user create admin20 '@itu.c0rp'
samba-tool group addmembers "Domain Admins" admin20
samba-tool group addmembers "Enterprise Admins" admin20
samba-tool group addmembers "Schema Admins" admin20
```

Создайте обычного пользователя домена:

```bash
samba-tool user create user20 '@itu.c0rp'
```

Проверьте:

```bash
samba-tool user show admin20
samba-tool user show user20
samba-tool group listmembers "Domain Admins"
```

Пользователь `user20` не должен состоять в административных группах. На srv-2 выполните вход/проверку `id user20` в формате, который настроен SSSD.

## 4. Docker + NGINX на srv-2

Скопируйте содержимое каталога `srv-2/` в `/srv/html/` на srv-2. Важно: по условию экзамена конфигурация и `index.html` должны лежать в `/srv/html/`; Dockerfile положим туда же для сборки.

```bash
apt-get update
apt-get install -y docker-engine
systemctl enable --now docker
mkdir -p /srv/html
# Из корня репозитория:
cp srv-2/Dockerfile srv-2/default.conf srv-2/index.html /srv/html/
cd /srv/html
docker build -t nginx-site .
docker run -d --name nginx-site --restart unless-stopped -p 80:80 nginx-site
docker ps
curl http://127.0.0.1
```

Ожидаемое содержимое ответа: `20 - site`. Если контейнер с таким именем уже существует, сначала изучите его состояние; при необходимости остановите и удалите именно старый учебный контейнер (`docker rm -f nginx-site`), затем запустите заново. Не удаляйте остальные контейнеры.

## 5. NGINX reverse proxy на srv-1

На srv-1 установите NGINX, разместите локальную страницу и конфигурацию. Перед установкой проверьте, какие include-файлы использует конфигурация: `nginx -T`. В типовой конфигурации ALT Linux могут использоваться `/etc/nginx/conf.d/` или `/etc/nginx/sites-enabled.d/`; поместите файл `proxy.conf` в каталог, который действительно включён директивой `include`.

Пример для `/etc/nginx/conf.d/`:

```bash
apt-get update
apt-get install -y nginx
mkdir -p /var/www/html /etc/nginx/conf.d
cp srv-1/index.html /var/www/html/index.html
cp srv-1/proxy.conf /etc/nginx/conf.d/proxy.conf
nginx -t
systemctl enable --now nginx
systemctl restart nginx
```

Проверьте, что DNS/hosts srv-1 разрешает `srv-2-20.exam-pm.aitu` в `172.28.20.2`, а контейнер на srv-2 слушает TCP/80. Затем:

```bash
curl http://srv-2-20.exam-pm.aitu
curl http://mynewsite.aitu
curl http://srv-1-20.exam-pm.aitu
```

Ожидаемые ответы соответственно: `20 - site`, `20 - site` (через reverse proxy), `20 - proxy`. Если `nginx -t` сообщает о конфликте `listen 80` или дублирующемся default server, отключите/переименуйте конфликтующий стандартный конфиг после его просмотра.

## Контрольный лист перед защитой

- [ ] srv-1: hostname `srv-1-20.exam-pm.aitu`, IP `172.28.20.1/24`.
- [ ] srv-2: hostname `srv-2-20.exam-pm.aitu`, IP `172.28.20.2/24`.
- [ ] Внутренний ping между серверами работает; внешний ping проверен отдельно.
- [ ] На srv-2 сохранён актуальный Wireshark `.pcapng` с ICMP request/reply.
- [ ] Ansible inventory содержит оба FQDN; playbook устанавливает atop/btop и добавляет `mynewsite.aitu`.
- [ ] Samba AD DC работает; srv-2 присоединён к `exam-pm.aitu`.
- [ ] Созданы `admin20` и `user20`; права admin20 проверены через членство в группах.
- [ ] Docker-контейнер `nginx-site` работает на srv-2; `/srv/html/` содержит Dockerfile, default.conf, index.html.
- [ ] `mynewsite.aitu` на srv-1 возвращает `20 - site`; FQDN srv-1 возвращает `20 - proxy`.
- [ ] Отчёт содержит ФИО, группу, дату, вариант, inventory, playbook, команду Samba provision, конфиги NGINX, HTML, Dockerfile и команды Docker.

## Важные замечания

1. На экзамене используйте номер варианта 20 везде, где в шаблонах встречается `XX` или `№XX`.
2. Сначала добейтесь корректной сети и DNS, затем разворачивайте Samba. Ошибки DNS часто ломают ввод в домен.
3. Не используйте одновременно два разных коротких имени домена. В этом комплекте выбран `EXAM-PM`; если преподаватель/образ ALT требует `aitu`, согласованно поменяйте `--domain`, параметр `system-auth` и проверки, а не только одну команду.
4. Команды установки пакетов и имена сетевых служб могут отличаться между версиями ALT Linux и наборами репозиториев. Проверяйте `apt-cache policy <пакет>`, `systemctl status <служба>` и `nginx -T`.
