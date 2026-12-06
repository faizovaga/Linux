#### 1. Запустить Nginx на нестандартном порту 3-мя разными способами:
* переключатели setsebool;
* добавление нестандартного порта в имеющийся тип;
* формирование и установка модуля SELinux.
К сдаче:
* README с описанием каждого решения (скриншоты и демонстрация приветствуются). 

#### 2. Обеспечить работоспособность приложения при включенном selinux.
* развернуть приложенный стенд https://github.com/Nickmob/vagrant_selinux_dns_problems; 
* выяснить причину неработоспособности механизма обновления зоны (см. README);
* предложить решение (или решения) для данной проблемы;
* выбрать одно из решений для реализации, предварительно обосновав выбор;
* реализовать выбранное решение и продемонстрировать его работоспособность.

#### 1.  Запуск nginx на нестандартном порту 3-мя разными способами 

Подготовка стенда:
```
[root@localhost ~]# cat /etc/nginx/nginx.conf | grep 8081
        listen       8081;
        listen       [::]:8081;
```
```
[root@localhost ~]# systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
```
```
[root@localhost ~]# echo > /var/log/audit/audit.log
[root@localhost ~]# cat /var/log/audit/audit.log
```
```
[root@localhost ~]# systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.

[root@localhost ~]# cat /var/log/audit/audit.log
type=AVC msg=audit(1796128040.336:277): avc:  denied  { name_bind } for  pid=3340 comm="nginx" src=8081 scontext=system_u:system_r:httpd_t:s0 [root@localhost ~]#
```

Запустить nginx на нестандартном порту 3-мя разными способами:

##### 1. Переключатели setsebool;
```
[root@localhost ~]#   systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
```
```
Включаем перключатель  setsebool:
[root@localhost ~]# setsebool -P nis_enabled on
[root@localhost ~]# getsebool nis_enabled
nis_enabled --> on
```
```
Перекидываем на не занятый порт 8085  и пробуем запустить nginx:
[root@localhost ~]# systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
```
```
[root@localhost ~]# semanage port -l | grep 8085
[root@localhost ~]# sed -i 's/8082/8085/g' /etc/nginx/nginx.conf
[root@localhost ~]# systemctl start nginx
[root@localhost ~]# systemctl status nginx --no-pager
```
```
Проверка результатов:
root@localhost ~]# ss -tlpn | grep 8085
LISTEN 0      511          0.0.0.0:8085      0.0.0.0:*    users:(("nginx",pid=3493,fd=6),("nginx",pid=3492,fd=6),("nginx",pid=3491,fd=6))
LISTEN 0      511             [::]:8085         [::]:*    users:(("nginx",pid=3493,fd=7),("nginx",pid=3492,fd=7),("nginx",pid=3491,fd=7))
```

##### 2. Добавление нестандартного порта в имеющийся тип;
```
[root@localhost ~]# systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
```
```
[root@localhost ~]# semanage port -l | grep http_port_t
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
http_port_t                    udp      80, 443
pegasus_http_port_t            tcp      5988
```
```
[root@localhost ~]# semanage port -a -t http_port_t -p tcp 8085

[root@localhost ~]# semanage port -l | grep http_port_t
http_port_t                    tcp      8085, 80, 81, 443, 488, 8008, 8009, 8443, 9000
http_port_t                    udp      80, 443
pegasus_http_port_t            tcp      5988
```
```
[root@localhost ~]# systemctl start nginx
[root@localhost ~]# systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Tue 2026-12-01 08:14:15 EST; 12s ago
 Invocation: 8cd69ff744484f77a24b935df7b7b4ec
    Process: 3553 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCES>
    Process: 3555 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 3556 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 3558 (nginx)
```



##### 3. Формирование и установка модуля SELinux (audit2allow)
```
Включаем в SELinux режим permissive: setenforce 0:
[root@localhost ~]# setenforce 0
[root@localhost ~]# getenforce
Permissive
```
Смотрим ошибки и рекомендации в audit.log:
```
[root@localhost ~]# audit2why < /var/log/audit/audit.log
type=AVC msg=audit(1796128040.336:277): avc:  denied  { name_bind } for  pid=3340 comm="nginx" src=8081 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:transproxy_port_t:s0 tclass=tcp_socket permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

type=AVC msg=audit(1796128195.566:281): avc:  denied  { name_bind } for  pid=3354 comm="nginx" src=8081 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:transproxy_port_t:s0 tclass=tcp_socket permissive=1

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

```

 Формируем модуль с правилами для SELinux из данных лога
 ```
[root@localhost ~]# audit2allow -M httpd_add < /var/log/audit/audit.log
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i httpd_add.pp

[root@localhost ~]# semodule -i httpd_add.pp
[root@localhost ~]# semodule -l | grep httpd_add
httpd_add
[root@localhost ~]# setenforce 1
[root@localhost ~]# getenforce
Enforcing
```

Проверка результатов:

```
[root@localhost ~]# systemctl restart nginx
[root@localhost ~]# ss -tlpn | grep nginx
LISTEN 0      511          0.0.0.0:8081      0.0.0.0:*    users:(("nginx",pid=3398,fd=6),( nginx",pid=3397,fd=6),("nginx",pid=3396,fd=6))
LISTEN 0      511             [::]:8081         [::]:*    users:(("nginx",pid=3398,fd=7),( nginx",pid=3397,fd=7),("nginx",pid=3396,fd=7))
```

<img width="1485" height="778" alt="image" src="https://github.com/user-attachments/assets/80d498d4-5dbc-4a48-8e84-6e8d12b97d14" />

#### 2. Обеспечить работоспособность приложения при включенном selinux.

При попытке удалённо с клиента внести новую A-запись в зону ddns.lab на сервере ns01  возникает ошибка SERVFAIL:
```
[vagrant@client ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
update failed: SERVFAIL
> quit
```
Процесс DNS-сервера (named_t) пытается создать файл журнала динамического обновления (named.ddns.lab.view1.jnl) внутри каталога /etc/named/dynamic (или /etc/named),
но установлен тип контекста etc_t, в котором процессу named_t запрещено создавать и изменять файлы.
```
[vagrant@ns01 ~]$ sudo -i
[root@ns01 ~]# audit2why < /var/log/audit/audit.log
type=AVC msg=audit(1796203727.308:1703): avc:  denied  { create } for  pid=5125 comm="isc-worker0000" name="named.ddns.lab.view1.jnl" scontext=system_u:system_r:named_t:s0 tcontext=system_u:object_r:etc_t:s0 tclass=file permissive=0
```

* Вариант решения проблемы:

1. **Изменение контекста безопасности SELinux на каталоге `/etc/named` (назначение типа `named_zone_t`):**
   Добавить правило в политику файловых контекстов через `semanage fcontext` и применить его командой `restorecon`.

Добавление правила контекста для /etc/named и всех вложенных объектов:
```
[root@ns01 ~]# semanage fcontext -a -t named_zone_t "/etc/named(/.*)?"
```
Применение нового контекста к файловой системе:
```
[root@ns01 ~]# restorecon -Rv /etc/named
restorecon reset /etc/named context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/named.dns.lab context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/named.dns.lab.view1 context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/dynamic context unconfined_u:object_r:etc_t:s0->unconfined_u:object_r:named_zone_t:s0
restorecon reset /etc/named/dynamic/named.ddns.lab context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/dynamic/named.ddns.lab.view1 context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/named.newdns.lab context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
restorecon reset /etc/named/named.50.168.192.rev context system_u:object_r:etc_t:s0->system_u:object_r:named_zone_t:s0
```
```
[root@ns01 ~]# ls -laZ /etc/named
drw-rwx---. root named system_u:object_r:named_zone_t:s0 .
drwxr-xr-x. root root  system_u:object_r:etc_t:s0       ..
drw-rwx---. root named unconfined_u:object_r:named_zone_t:s0 dynamic
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.50.168.192.rev
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab.view1
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.newdns.lab
```


```
[vagrant@client ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> quit
```

# SELinux: проблема с удаленным обновлением зоны DNS

## 1. Воспроизведение проблемы и диагностика

При попытке удалённо (с рабочей станции `client` `192.168.50.15`) внести новую A-запись в зону `ddns.lab` на DNS-сервере `ns01` (`192.168.50.10`) с помощью утилиты `nsupdate` возникает ошибка `SERVFAIL`:

```bash
[vagrant@client ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
update failed: SERVFAIL
> quit
```

### Анализ логов SELinux на сервере `ns01`

Проверка журнала аудита с помощью `audit2why < /var/log/audit/audit.log` выявила блокировку со стороны SELinux:

```text
type=AVC msg=audit(1796203727.308:1703): avc:  denied  { create } for  pid=5125 comm="isc-worker0000" name="named.ddns.lab.view1.jnl" scontext=system_u:system_r:named_t:s0 tcontext=system_u:object_r:etc_t:s0 tclass=file permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.
```

Проверка контекстов безопасности каталога с файлами зон (`ls -laZ /etc/named`):

```text
drw-rwx---. root named system_u:object_r:etc_t:s0       .
drwxr-xr-x. root root  system_u:object_r:etc_t:s0       ..
drw-rwx---. root named unconfined_u:object_r:etc_t:s0   dynamic
-rw-rw----. root named system_u:object_r:etc_t:s0       named.50.168.192.rev
-rw-rw----. root named system_u:object_r:etc_t:s0       named.dns.lab
-rw-rw----. root named system_u:object_r:etc_t:s0       named.dns.lab.view1
-rw-rw----. root named system_u:object_r:etc_t:s0       named.newdns.lab
```

### Причина неработоспособности
Для динамического обновления DNS-зоны служба `named` (работающая в домене `named_t`) должна создать файл журнала изменений `named.ddns.lab.view1.jnl` внутри каталога `/etc/named/dynamic`. Однако каталог `/etc/named` и вложенные в него файлы имеют тип контекста SELinux `etc_t`. Согласно политике SELinux, процесс `named_t` имеет права только на чтение объектов с типом `etc_t`, а создание и модификация файлов в таких каталогах запрещены (`avc: denied { create }`).

---

## 2. Варианты решения проблемы

1. **Изменение контекста безопасности SELinux на каталоге `/etc/named` (назначение типа `named_zone_t`):**
   Добавить правило в политику файловых контекстов через `semanage fcontext` и применить его командой `restorecon`.
2. **Генерация локального разрешающего модуля политики с помощью `audit2allow`:**
   Создать и загрузить кастомный модуль SELinux, разрешающий домену `named_t` создавать и изменять файлы с типом `etc_t`.
3. **Перенос файлов динамических зон в штатный каталог `/var/named`:**
   Переместить файлы зон в `/var/named/dynamic` (который по умолчанию уже имеет контекст `named_zone_t`) и скорректировать пути в `/etc/named.conf`.
4. **Отключение SELinux или перевод в режим `Permissive` (`setenforce 0`):**
   Отключение принудительной блокировки нарушений политики.

---

## 3. Выбор решения и обоснование

Для реализации выбран **Вариант 1 — назначение контекста `named_zone_t` каталогу `/etc/named` и его содержимому**.

**Обоснование выбора:**
* **Безопасность (принцип наименьших привилегий):** В отличие от генерации правила через `audit2allow` (Вариант 2), которое дало бы процессу `named_t` право создавать и перезаписывать любые системные файлы с меткой `etc_t` во всём каталоге `/etc`, назначение `named_zone_t` открывает доступ на запись строго к каталогу зон DNS.
* **Сохранение исходной конфигурации сервиса:** В отличие от переноса файлов в `/var/named` (Вариант 3), не требуется вносить изменения в проверенные конфигурационные файлы `named.conf`.
* **Соблюдение требований безопасности и персистентность:** SELinux остаётся включённым в режиме `Enforcing` (в отличие от Варианта 4), а правило, добавленное через `semanage fcontext`, сохраняется после перезагрузки и выполнения `restorecon`.

---

## 4. Реализация выбранного решения

На сервере `ns01` выполнены следующие команды:

```bash
# Добавление правила контекста для /etc/named и всех вложенных объектов
semanage fcontext -a -t named_zone_t "/etc/named(/.*)?"

# Применение нового контекста к файловой системе
restorecon -Rv /etc/named
```

Проверка обновлённых контекстов (`ls -laZ /etc/named`):
```text
drw-rwx---. root named system_u:object_r:named_zone_t:s0 .
drwxr-xr-x. root root  system_u:object_r:etc_t:s0        ..
drw-rwx---. root named unconfined_u:object_r:named_zone_t:s0 dynamic
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.50.168.192.rev
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab.view1
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.newdns.lab
```

---

## 5. Проверка работоспособности

1. На сервере `ns01` проверен режим работы SELinux (`getenforce` -> `Enforcing`).
2. С клиентской машины `client` повторно выполнено динамическое добавление A-записи `www.ddns.lab` через `nsupdate` — команда `send` отработала без ошибок:

```bash
[vagrant@client ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> quit
```

3. Выполнена проверка разрешения имени через `dig @192.168.50.10 www.ddns.lab`:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20017
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15
```

Динамическое обновление DNS-зоны функционирует корректно при активном SELinux в режиме `Enforcing`.







