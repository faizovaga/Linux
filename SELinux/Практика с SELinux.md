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
```
[root@localhost ~]# cat /var/log/audit/audit.log
type=AVC msg=audit(1796128040.336:277): avc:  denied  { name_bind } for  pid=3340 comm="nginx" src=8081 scontext=system_u:system_r:httpd_t:s0 [root@localhost ~]#

