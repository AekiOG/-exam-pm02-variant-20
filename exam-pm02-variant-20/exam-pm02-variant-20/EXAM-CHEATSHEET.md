# Шпаргалка — вариант 20

## Адреса и имена
- srv-1: `srv-1-20.exam-pm.aitu` — `172.28.20.1/24`
- srv-2: `srv-2-20.exam-pm.aitu` — `172.28.20.2/24`
- Домен: `exam-pm.aitu`; NetBIOS: `EXAM-PM`
- `mynewsite.aitu` → `172.28.20.1`

## Сеть
```bash
ip -br a
ip route
hostnamectl set-hostname srv-1-20.exam-pm.aitu # на srv-1
hostnamectl set-hostname srv-2-20.exam-pm.aitu # на srv-2
```
Настроить внутренний интерфейс статически, внешний оставить DHCP. Проверить `ping -c 4 172.28.20.1` / `.2`.

## Ansible (srv-1, пользователь user)
```bash
ansible -i inventory.ini base -m ping
ansible-playbook -i inventory.ini playbook.yml
```

## Samba (srv-1, root; только чистая ВМ)
```bash
apt-get install -y task-samba-dc
for s in smb nmb krb5kdc slapd bind; do systemctl disable --now "$s" 2>/dev/null || true; done
rm -f /etc/samba/smb.conf; rm -rf /var/lib/samba /var/cache/samba
mkdir -p /var/lib/samba/sysvol
samba-tool domain provision --realm=exam-pm.aitu --domain=EXAM-PM --server-role=dc --dns-backend=SAMBA_INTERNAL --adminpass='@itu.c0rp' --host-ip=172.28.20.1 --option='dns forwarder=8.8.8.8'
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
# Настроить локальный DNS 127.0.0.1 и search exam-pm.aitu через механизм resolvconf этой ОС
systemctl enable --now samba
samba-tool domain info 127.0.0.1
```

## Присоединение srv-2
```bash
apt-get install -y task-auth-ad-sssd
# DNS srv-2 = 172.28.20.1; search domain = exam-pm.aitu
system-auth write ad exam-pm.aitu srv-2-20 EXAM-PM administrator '@itu.c0rp'
reboot
```

## Учётные записи (srv-1)
```bash
samba-tool user create admin20 '@itu.c0rp'
samba-tool group addmembers 'Domain Admins' admin20
samba-tool group addmembers 'Enterprise Admins' admin20
samba-tool group addmembers 'Schema Admins' admin20
samba-tool user create user20 '@itu.c0rp'
```

## Docker (srv-2)
```bash
apt-get install -y docker-engine
systemctl enable --now docker
mkdir -p /srv/html
# Скопировать Dockerfile, default.conf, index.html из srv-2/ в /srv/html
cd /srv/html && docker build -t nginx-site .
docker run -d --name nginx-site --restart unless-stopped -p 80:80 nginx-site
curl http://127.0.0.1
```

## Proxy (srv-1)
Скопировать `srv-1/index.html` в `/var/www/html/index.html`, `srv-1/proxy.conf` в активный include-каталог NGINX (`nginx -T`), затем:
```bash
nginx -t && systemctl enable --now nginx && systemctl restart nginx
curl http://mynewsite.aitu        # ожидается: 20 - site
curl http://srv-1-20.exam-pm.aitu # ожидается: 20 - proxy
```
