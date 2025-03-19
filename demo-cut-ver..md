![image](https://github.com/user-attachments/assets/e7485aff-1f4f-405d-8f19-3b5c757c3dd4)

![image](https://github.com/user-attachments/assets/b98e16b5-2f6b-4a10-bdd5-fc3c31b0f139)

# ЗАМЕТКИ
### Время на тачках???

````
timedatectl status
````
Если не Asia/Yekaterinburg то
````
timedatectl  set-timezone Asia/Yekaterinburg
````

# МОДУЛЬ 1
## HQ-RTR
```
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
````
````
echo net.ipv4.ip_forward=1 >> /etc/sysctl.conf && sysctl -p
````
```
nano /etc/network/interfaces
```
⏬ 
````
auto ens18
iface ens18 inet static
   address 172.16.4.2/28
   gateway 172.16.4.1

auto ens19
iface ens19 inet static
   address 192.168.100.1/26

auto ens20
iface ens20 inet static
   address 192.168.10.1/28

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.1
   netmask 255.255.255.252
   local 172.16.4.2
   endpoint 172.16.5.2
   ttl 255
````
````
systemctl restart networking
````
````
nano /etc/nftables.conf
````
⏬
````
chain prerouting {
   type nat hook postrouting priority filter: policy accept
   ip daddr 172.16.4.1 tcp dport 2024 dnat ip to 192.168.100.2:2024
}
````
````
oif "ens18" ip saddr { 192.168.100.0/26, 192.168.10.0/28} masquerade
````
````
systemctl enable --now nftables
````
````
/etc/nftables.conf
````
````
apt update && apt install frr -y
````
````
nano /etc/frr/daemons
````
⏬
ospfd=no >> yes
````
systemctl restart frr
````
````
vtysh
````
⏬
````
1. conf t
2. router ospf
3. network 192.168.100.0/26 area 0
4. network 192.168.10.0/28 area 0
5. network 172.16.100.0/30 area 0
6. passive-interface default
7. int tun0
8. no ip ospf passive
9. line vty
1. password P@ssw0rd
11. do wr mem
12. ex
````
````
systemctl restart frr
````
````
systemctl ENABLE --now frr
````
````
apt install -y isc-dhcp-server
````
````
nano /etc/init.d/isc-dhcp-server
````
ИЛИ⏬
````
echo INTERFACES="ens20" >> /etc/init.d/isc-dhcp-server
````
````
nano /etc/dhcp/dhcpd.conf
````
⏬
````
subnet 192.168.10.0 netmask 255.255.255.240 {
  range 192.168.10.2 192.168.10.2;
  option routers 192.168.10.1;
  option domain-name-servers 192.168.100.2;
  server-name "au-team.irpo";
  option domain-name "au-team.irpo";
}
````
````
systemctl restart isc-dhcp-server
````

### nginx hq-rtr
````
apt install -y nginx
systemctl start nginx
systemctl enable --now nginx
````
````
nano /etc/nginx/sites-available/reverse-proxy.conf
````
⏬
![image](https://github.com/user-attachments/assets/03394497-d493-471f-a6ad-a24c833968b8)
*можно копировать зажимая shift и хз что
````
ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
````

### user net_admin
````
apt install sudo
````
````
useradd -u 1010 -m -s /bin/bash net_admin
````
P@ssword
````
passwd net_admin
````
````
echo "net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````


### CHRONY
````
apt install -y chrony
````
````
nano /etc/chrony/chrony.conf
````
⏬
````
#pool 2.debian.pool.ntp.org iburst
server 127.0.0.1 iburst prefer
hwtimestamp *
local stratum 5
allow 0/0
````
````
systemctl enable --now chrony
systemctl restart chrony
````
````
chronyc sources
````

ПОСЛЕ НАСТРОЙКИ ХРОНИ НА BR-RTR/BR-SRV/HQ-SRV проверка:
````
chronyc clients
````

## BR-RTR
```
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
````
```
nano /etc/network/interfaces
```
⏬
````
auto ens18
iface ens18 inet static
   address 172.16.5.2/28
   gateway 172.16.5.1

auto ens19
   iface ens19 inet static
   address 192.168.200.1/27

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.2
   netmask 255.255.255.252
   local 172.16.5.2
   endpoint 172.16.4.2
   ttl 255
````
````
systemctl restart networking
````
````
echo net.ipv4.ip_forward=1 >> /etc/sysctl.conf && sysctl -p
````
````
nano /etc/nftables.conf
````
⏬
````
chain prerouting {
   type nat hook postrouting priority filter: policy accept
   ip daddr 172.16.5.2 tcp dport 2024 dnat ip to 192.168.200.2:2024
   ip daddr 172.16.5.2 tcp dport 80 dnat ip to 192.168.200.2:8080
}
````
````
oif "ens18" ip saddr { 192.168.200.0/27 } masquerade
````
````
systemctl enable --now nftables
````
````
/etc/nftables.conf
````
````
apt update && apt install frr -y
````
````
nano /etc/frr/daemons
````
⏬
ospfd=no  >> yes
````
systemctl restart frr
````
````
vtysh
````
⏬
````
1. conf t
2. router ospf
3. network 192.168.200.0/27 area 0
4. network 172.16.100.0/30 area 0
5. passive-interface default
6. int tun0
7. no ip ospf passive
8. line vty
9. password P@ssw0rd
10. do wr mem
11. ex
````
````
systemctl restart frr
````
````
systemctl ENABLE --now frr
````
````
apt install sudo
````
````
useradd -u 1010 -m -s /bin/bash net_admin
````
P@ssword
````
passwd net_admin
````
````
echo "net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````
````
apt install -y chrony
````
````
nano /etc/chrony/chrony.conf
````
⏬
````
#pool 2.debian.pool.ntp.org iburst
server 192.168.100.1 iburst prefer
````
````
systemctl enable --now chrony
systemctl restart chrony
````


## HQ-SRV
````
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
````
````
nano /etc/network/interfaces
````
⏬
````
auto ens18
iface ens18 inet static
   address 192.168.100.2/26
   gateway 192.168.100.1
````
````
systemctl restart networking
````
````
apt install sudo
````
````
useradd -u 1010 -m -s /bin/bash sshuser
````
````
passwd sshuser
````
````
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````
````
apt install openssh-server openssh-client
````
````
nano /etc/ssh/sshd_config
````
⏬
````
⚠️ПОКА ЧТО НЕТ⚠️Port 2025
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/issue.net
````
````
echo "Authorized access only" > /etc/issue.net
````
````
systemctl restart sshd
````
````
apt update && apt install -y dnsmasq
````
````
nano /etc/dnsmasq.conf
````
⏬
````
domain=au-team.irpo

server=/au-team.irpo/192.168.200.2

server=10.0.1.4

host-record=hq-rtr.au-team.irpo,192.168.100.1
host-record=hq-srv.au-team.irpo,192.168.100.2
host-record=hq-cli.au-team.irpo,192.168.10.2

host-record=br-rtr.au-team.irpo,192.168.200.1
host-record=br-srv.au-team.irpo,192.168.200.2

cname=wiki.au-team.irpo,hq-rtr.au-team.irpo
cname=moodle.au-team.irpo,hq-rtr.au-team.irpo
````
DNSMASQ_OPTS >> - local-service⏬
````
nano /usr/share/dnsmasq/init-system-common
````
````
systemctl restart dnsmasq
````

ДОБАВЛЯЕМ 3 ДИСКА ПО 1 ГБ
````
lsblk
````
````
apt install mdadm
````
````
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
````
````
cat /proc/mdstat
````
````
mdadm --detail --scan | tee -a /etc/mdadm.conf
mkfs.ext4 /dev/md0
mkdir -p /raid5
echo "/dev/md0 /raid5 ext4 defaults 0 0" | tee - /etc/fstab /dev/md0 /raid5 /ext4 defaults 0 0
````
````
systemctl daemon-reload
````
````
mount -a
````
````
apt install -y nfs-kernel-server
````
````
mkdir -p /raid5/nfs
chmod 777 /raid5/nfs
````
````
nano /etc/exports
````
⏬
````
/raid5/nfs *(rw,sync,no_subtree_check)
````
````
exportfs -ra
````
````
systemctl restart nfs-kernel-server
````
````
apt install -y chrony
````
````
nano /etc/chrony/chrony.conf
````
⏬
````
#pool 2.debian.pool.ntp.org iburst
server 192.168.100.1 iburst prefer
````
````
systemctl enable --now chrony
systemctl restart chrony
````


## BR-SRV
````
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
````
````
nano /etc/network/interfaces
````
⏬
````
auto ens18
iface ens18 inet static
   address 192.168.200.2/27
   gateway 192.168.200.1
````
````
systemctl restart networking
````
````
apt install -y sudo
````
````
useradd -u 1010 -m -s /bin/bash sshuser
````
````
passwd sshuser
````
````
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````
````
apt install openssh-server openssh-client
````
````
nano /etc/ssh/sshd_config
````
⏬
````
⚠️ПОКА ЧТО НЕТ⚠️Port 2025
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/issue.net
````
````
echo "Authorized access only" > /etc/issue.net
````
````
systemctl restart sshd
````

### ANSIBLE
````
apt install -y ansible
````
````
mkdir -p /etc/ansible
nano /etc/ansible/hosts
````
⏬
````
[hq]
HQ-SRV ansible_host=hq-srv.au-team.irpo
HQ-CLI ansible_host=hq-cli.au-team.irpo
HQ-RTR ansible_host=hq-rtr.au-team.irpo

[br]
BR-RTR ansible_host=br-rtr.au-team.irpo
````

### SSH-KEYGEN ПОСЛЕ НАСТРОЙКИ SSH на hq-srv и hq-cli
#### ВЕЗДЕ ПОСТАВИТЬ 192.168.100.2 в nano /etc/resolv.conf
````
ssh-keygen -t rsa -b 2048
````
````
ssh-copy-id hq-rtr.au-team.irpo
````
ЕСЛИ НЕ ДАЁТ ПОРТ НА HQSRV СТАВИТЬ 22 И УДАЛИТЬ "AllowUsers: sshuser"
либо через root (root@hq......)⏬
````
ssh-copy-id sshuser@hq-srv.au-team.irpo
````
````
ssh-copy-id hq-cli.au-team.irpo
````
````
ssh-copy-id br-rtr.au-team.irpo
````
````
ansible all -m ping
````
⏬
![image](https://github.com/user-attachments/assets/919bbb55-f321-491a-b181-9880f793cccc)


### CHRONY
````
apt install -y chrony
````
````
nano /etc/chrony/chrony.conf
````
⏬
````
#pool 2.debian.pool.ntp.org iburst
server 192.168.100.1 iburst prefer
````
````
systemctl enable --now chrony
systemctl restart chrony
````


## HQ-CLI
### ssh cli
````
nano /etc/openssh/sshd_config
````
⏬
````
port 22
````
ИЛИ
````
systemctl restart sshd
systemctl enable --now sshd
````


### CLI task-auth-ad-sssd 
````
apt-get remove alterator-datetime
````
````
apt-get update && apt-get install -y task-auth-ad-sssd
````
````
host au-team.irpo
````
![image](https://github.com/user-attachments/assets/ed2e7e8f-19cc-4cac-947e-042884cc922a)

![image](https://github.com/user-attachments/assets/ab33ede4-8355-4e8c-970e-e31972efe6be)

![image](https://github.com/user-attachments/assets/d782c86d-bd50-456d-a32f-892d5fb00abd)

![image](https://github.com/user-attachments/assets/530bcd43-0584-4429-94a3-e283a1be2deb)

![image](https://github.com/user-attachments/assets/eb27bd43-6f48-402b-ba6d-f444f091e720)
````
kinit Administrator
id
klist
````


### CLI admc
````
apt-get install -y admc
````
⚠️⚠️Если не работает то⚠️⚠️
````
nano /etc/krb5.conf
````
![image](https://github.com/user-attachments/assets/c2d2d432-cf84-4dad-b251-a0dc3d5a9f36)
````
admc
````
Создаем пять юзеров ⚠️
![image](https://github.com/user-attachments/assets/5874f564-7f1e-42b9-9a59-82c31209d9a5)
![image](https://github.com/user-attachments/assets/3af57a4c-27ab-4f24-98c9-29604a177cea)
````
nano /etc/sudoers 
````
⏬
````
%hq ALL=(ALL) NOPASSWD: /bin/cat, /bin/grep, /usr/bin/id
````


### cli ЯНДЕКС
````
apt-get install yandex-browser-stable
````
![image](https://github.com/user-attachments/assets/e7f09f65-25b9-43c5-9c70-02cf37d5ca26)

# МОДУЛЬ 2

## BR-SRV
### BR-SRV samba
````
apt install -y samba* krb5* winbind smbclient
````
````
domainname au-team.irpo
````
````
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba
rm -rf /var/cache/samba/
mkdir -p /var/lib/samba/sysvol
````
````
reboot
````
````
ip link delete docker0
````
````
samba-tool domain provision
````
в первой строчке au-team.irpo
во второй строчке hq-srv
````
reboot
````
````
samba-tool domain info 127.0.0.1
````


## HQ-CLI
### CLI монтирование
````
mkdir -p /mnt/nfs
````
````
nano /etc/fstab
````
⏬
````
hq-srv.au-team.irpo:/raid5/nfs /mnt/nfs nfs defaults 0 0
````
````
mount -a
df -h | grep /mnt/nfs
````


## BR-SRV
### brsrv DOCKER
````
resolv 1.1.1.1
````
````
apt install -y docker.io docker-compose
systemctl enable --now docker.service
````
````
nano ~/wiki.yml
````
⏬
````
version: '3'
services:
  MediaWiki:
    container_name: wiki
    image: mediawiki
    restart: always
    ports:
      - 8080:80
    links:
      - database
    volumes:
      - images:/var/www/html/images
      # - ./LocalSettings.php:/var/www/html/LocalSettings.php

  database:
    container_name: db
    image: mariadb
    restart: always
    environment:
      MYSQL_DATABASE: mediawiki
      MYSQL_USER: wiki
      MYSQL_PASSWORD: DEP@ssw0rd
      MYSQL_RANDOM_ROOT_PASSWORD: 'yes'
    volumes:
      - dbvolume:/var/lib/mariadb

volumes:
  images:
  dbvolume:
    external: true
````


### mariadb
````
apt install –y mariadb-*
````
````
docker volume create dbvolume 
docker-compose -f wiki.yml up -d
docker ps
````


### HQ-CLI
### hqcli MEDIAWIKI
````
nano /etc/hosts
````
⏬
````
192.168.200.2 mediawiki.au-team.irpo mdeiawiki
````
заходим на: **http://mediawiki.au-team.irpo:8080/install.php🚀**
![image](https://github.com/user-attachments/assets/93398004-e81d-43b2-9369-eaaa1ad26723)
![image](https://github.com/user-attachments/assets/29e02fc8-0924-43f1-abef-805bb58cc3c5)
![image](https://github.com/user-attachments/assets/3549e834-368d-4aa1-9702-70153914ede0)
![image](https://github.com/user-attachments/assets/efbcfebc-c36d-4d7e-9eac-24ebae3ba651)
![image](https://github.com/user-attachments/assets/8264beb1-9a87-4fc4-8b8d-6eea10f15d6d)
![image](https://github.com/user-attachments/assets/bfe6f4bc-5870-4854-bac2-dbf87f0ab16b)
![image](https://github.com/user-attachments/assets/8bb073f5-cf39-4136-8931-c47c050a5c78)



## BR-SRV
забираем файл
````
scp root ИЛИ user@192.168.10.2:~/Downloads/LocalSettings.php ./
````
![image](https://github.com/user-attachments/assets/a643d3b9-1761-4393-9e91-0a13727f0950)
````
ls
pwd
````
````
nano ~/wiki.yml
````
⏬
````
./LocalSettings.php:/var/wwww/html/LocalSettings.php
````
````
docker-compose -f wiki.yml stop
docker-compose -f wiki.yml up -d
````

ТЕПЕРЬ ПРОВЕРЯЕМ НА HQ-CLI: https://wiki.au-team.irpo:8080


## HQ-SRV
### hqcsrv APACHE mariadb
````
apt install -y apache* -y php php8.2 php-curl php-zip php-xml libapache2-mod-php php-mysql php-mbstring php-gd php-intl php-soap -y mariadb-*
````
````
systemctl enable --now mariadb
systemctl enable --now apache2
````
````
mysql
````
⏬
````
CREATE DATABASE moodledb DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER 'moodle'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* TO 'moodle'@'localhost';
EXIT;
````

### GIT MOODLE
````
apt install -y git
git clone git://git.moodle.org/moodle.git
cd moodle
git branch -a
````
![image](https://github.com/user-attachments/assets/5eb29c5a-83f6-493d-8718-4b3a35ed11e0)
ОБЯЗАТЕЛЬНО БЕРЁМ 403_STABLE⚠️ 
````
git branch --track MOODLE_403_STABLE origin/MOODLE_403_STABLE
git checkout MOODLE_403_STABLE
````
![image](https://github.com/user-attachments/assets/f51bb72e-50da-4c6d-a334-c0b1b613e496)
````
cd ../
cp -R moodle /var/www/html/
mkdir /var/moodledata 
chown -R www-data /var/moodledata 
chmod -R 777 /var/moodledata
chmod -R 0755 /var/www/html/moodle 
chown -R www-data:www-data /var/www/html/moodle
````

### apache
````
nano /etc/apache2/sites-available/moodle.conf
````
⏬
````
<VirtualHost *:80>
    ServerName au-team.irpo
    ServerAlias moodle.au-team.irpo
    DocumentRoot /var/www/html/moodle

    <Directory "/var/www/html/moodle">
        AllowOverride All
        Options -Indexes +FollowSymLinks
    </Directory>
</VirtualHost>
````
````
ln -s /etc/apache2/sites-available/moodle.conf /etc/apache2/sites-enabled/
apachectl configtest
````
````
sed -i "s/;max_input_vars = 1000/max_input_vars = 5000/g" /etc/php/8.0/apache2-mod_php/php.ini
````
СДЕЛАТЬ SNAPSHOT, И ЕСЛИ НЕ ЗАРАБОТАЕТ ТО ПЕРЕЗАГРУЗИТЬ НЕ КОМАНДОЙ, А В ГРАФ. ИНТЕРФЕЙСЕ
````
systemctl restart apache2
````

### HQ-CLI apache moodle
заходим на http://moodle.au-team.irpo/moodle
![image](https://github.com/user-attachments/assets/047595c9-0b88-4ee1-8da9-8659bca1bed9)
![image](https://github.com/user-attachments/assets/a82a0714-d3ad-4cde-ae1b-f303e6a932d7)
![image](https://github.com/user-attachments/assets/b2a88d46-e422-4ef0-9838-83ba53de946f)
ИМЯ БАЗЫ ДАННЫХ moodledb
ПОЛЬЗОВАТЕЛЬ moodle
ПАРОЛЬ P@ssw0rd
![image](https://github.com/user-attachments/assets/3bf5c815-e1f7-4c95-a1e8-3bf7ec5fdf17)
![image](https://github.com/user-attachments/assets/89a0d574-eef7-477c-a2d4-139f0a12d68e)
![image](https://github.com/user-attachments/assets/7cd829c6-874b-47fd-ad8d-e0fe40c62277)
![image](https://github.com/user-attachments/assets/40affca6-c281-4add-a75c-fad231cbec9b)
![image](https://github.com/user-attachments/assets/f9ea6862-f906-4e4b-91f3-428cc531b56c)
![image](https://github.com/user-attachments/assets/5df25eb3-0c44-454d-b40a-b75174b7f278)



# МОДУЛЬ 3
## EASY-RSA ключи ХЗ ГДЕ
````
apt install -y easy-rsa
cp -r /usr/share/easy-rsa/ .
ls
mkdir /home/es
mv easy-rsa/ /home/es/
chown -R root:root /home/es/easy-rsa/
chmod -R 700 /home/es/easy-rsa/
cd /home/es/easy-rsa/
nano vars.example
````
⏬
````
set_var EASYRSA_REQ_COUNTRY       "RU"
set_var EASYRSA_REQ_PROVINCE      "Moscow"
set_var EASYRSA_REQ_CITY          "Moscow City"
set_var EASYRSA_REQ_ORG           "pve test crt"
set_var EASYRSA_REQ_EMAIL         "example@mail.ru"
set_var EASYRSA_REQ_OU            "My Unit"
````
генерируем сертификат:
````
./easyrsa init-pki
./easyrsa build-ca
````
смотрим сертификат:
````
cat pki/ca.crt
````
````
cat pki/private/ca.key
````



## ipsec hqrtr brrtr
### HQ-RTR:
````
apt install -y strongswan
````
добавляем строчки на hq-rtr: 
````
nano /etc/ipsec.config???
````
⏬
````
conn gre-tunnel
    auto=start
    type=transport
    left=172.16.4.2
    leftprotoport=47
    right=172.16.5.2
    rightprotoport=47
    authby=secret
````
Настройка общего ключа
````
nano /etc/ipsec.secrets
````
⏬
````
172.16.4.2 172.16.5.2 : PSK "123qwer"
````


### BR-RTR
````
apt install -y strongswan
````
````
nano /etc/ipsec.config???
````
⏬
````
conn gre-tunnel
    auto=start
    type=transport
    left=172.16.5.2
    leftprotoport=47
    right=172.16.4.2
    rightprotoport=47
    authby=secret
````
общего ключа:
````
nano /etc/ipsec.secrets
````
⏬
````
172.16.5.2 172.16.4.2 : PSK "123qwer"
````
````
ipsec restart
ipsec status
apt install -y tcpdump
tcpdump -i ens18 ip proto 50
````
ens18 - имя внешнего сетевого интерфейса К СЕРВЕРУ⚠️
Если IPsec настроен правильно, вы должны видеть защищённый трафик между вашими серверами.