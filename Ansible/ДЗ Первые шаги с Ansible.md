#### ДЗ Первые шаги с Ansible
* Подготовить стенд на Vagrant как минимум с одним сервером. На этом сервере, используя Ansible, необходимо развернуть nginx со следующими условиями:

* необходимо использовать модуль yum/apt;
* конфигурационные файлы должны быть взяты из шаблона jinja2 с переменными;
* после установки nginx должен быть в режиме enabled в systemd;
* должен быть использован notify для старта nginx после установки;
* сайт должен слушать на нестандартном порту — 8080, для этого использовать переменные в Ansible.

-------------------------------------------------------------------------------------------------

Для подготовки стенда сначала разворачиваем ВМ с помощью Vagrant. \
Далее подключаемся по ssh и начинfем настройку nginx

Создаем inventory файл /vagrant/staging/hosts  и в носим следующие параметры подключения :
```
vagrant@nginx:/vagrant/staging$ cat hosts
[web]
nginx ansible_host=127.0.0.1 ansible_port=2222 ansible_user=vagrant ansible_private_key_file=~/.ssh/vagrant_key
```
Проверка со стороны  Ansible доступности хоста по шаблону nginx:
```
vagrant@nginx:/vagrant$ ansible nginx -i staging/hosts -m ping
nginx | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```
Создаем и заполняем файл конфигурации ansible.cfg:
```
vagrant@nginx:/vagrant$ touch ansible.cfg
vagrant@nginx:/vagrant$ nano ansible.cfg
vagrant@nginx:/vagrant$ cat ansible.cfg
[defaults]
inventory = staging/hosts
remote_user = vagrant
host_key_checking = False
retry_files_enabled = False
```

Проверка со стороны  Ansible доступности хоста - без указания inventory файла:
```
vagrant@nginx:/vagrant$ ansible nginx -m ping
nginx | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```
Далее переходим к созданию и заполнению Playbook nginx.yml:
```
vagrant@nginx:/vagrant$ cat nginx.yml
---
- name: NGINX | Install and configure NGINX
  hosts: nginx
  become: true

  tasks:
    - name: update
      apt:
        update_cache: yes

    - name: NGINX | Install NGINX
      apt:
        name: nginx
        state: latest
```
Пробуем запустить 
```
vagrant@nginx:/vagrant$ ansible-playbook nginx.yml

PLAY [NGINX | Install and configure NGINX] *****************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [nginx]

TASK [update] **********************************************************************************************************
changed: [nginx]

TASK [NGINX | Install NGINX] *******************************************************************************************
changed: [nginx]

PLAY RECAP *************************************************************************************************************
nginx                      : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Запуск Playbook выполнен успешно, далее переходим к внесению настроек, согласно заданиям ДЗ:
```
vagrant@nginx:/vagrant$ mkdir -p /vagrant/templates
vagrant@nginx:/vagrant$
vagrant@nginx:/vagrant$ cat << 'EOF' > /vagrant/templates/nginx.conf.j2
> events {
>   worker_connections 1024;
> }
>
> http {
>   server {
>     listen {{ nginx_listen_port }} default_server;
>     server_name default_server;
>     root /usr/share/nginx/html;
>
>     location / {
>     }
>   }
> }
> EOF
```

vagrant@nginx:/vagrant$ cat /vagrant/templates/nginx.conf.j2
events {
  worker_connections 1024;
}

http {
  server {
    listen {{ nginx_listen_port }} default_server;
    server_name default_server;
    root /usr/share/nginx/html;

    location / {
    }
  }
}
```
Итоговый  Playbook :
```
vagrant@nginx:/vagrant$ cat nginx.yml
---
- name: NGINX | Install and configure NGINX
  hosts: nginx
  become: true
# ДЗ:сайт должен слушать на нестандартном порту — 8080, для этого использовать переменные в Ansible.
  vars:
    nginx_listen_port: 8080 


  tasks:
    - name: update
      apt:
        update_cache: yes

# ДЗ: необходимо использовать модуль yum/apt;
    - name: NGINX | Install NGINX
      apt:
        name: nginx
        state: latest
      notify: 
        - restart nginx
      tags:
        - nginx-package

# ДЗ:конфигурационные файлы должны быть взяты из шаблона jinja2 с переменными;
    - name: NGINX | Create NGINX config file from template
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
 # ДЗ:должен быть использован notify для старта nginx после установки;
      notify:
        - reload nginx
      tags:
        - nginx-configuration

# ДЗ:должен быть использован notify для старта nginx после установки;
  handlers:
    - name: restart nginx
      systemd:
        name: nginx
        state: restarted
        enabled: yes
    - name: reload nginx
      systemd:
        name: nginx
        state: reloaded
```
Запускаем:

```
vagrant@nginx:/vagrant$ ansible-playbook nginx.yml

PLAY [NGINX | Install and configure NGINX] *****************************************************************************

TASK [Gathering Facts] *************************************************************************************************
ok: [nginx]

TASK [update] **********************************************************************************************************
changed: [nginx]

TASK [NGINX | Install NGINX] *******************************************************************************************
ok: [nginx]

TASK [NGINX | Create NGINX config file from template] ******************************************************************
changed: [nginx]

RUNNING HANDLER [reload nginx] *****************************************************************************************
changed: [nginx]

PLAY RECAP *************************************************************************************************************
nginx                      : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Проверка результатов:
```
vagrant@nginx:/vagrant$ curl http://192.168.11.150:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```
