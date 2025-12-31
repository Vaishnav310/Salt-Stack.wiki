Salt GUI can be downloaded from this repo or from official site [SaltGUI](https://erwindon.github.io/SaltGUI/)

And move like bellow : /srv/saltgui/saltgui/index.html

and give necessary permision and edit /etc/salt/master file 
```
sudo nano /etc/salt/master
```
Then enter following at last :
```
external_auth:
    pam:
        saltuser1:
            - .*
            - '@runner'
            - '@wheel'
            - '@jobs'

# for SaltStack 3006 and higher
netapi_enable_clients:
    - local
    - local_async
    - runner
    - wheel

rest_cherrypy:
    port: 3333
    host: 0.0.0.0
    disable_ssl: true
    app: /srv/saltgui/saltgui/index.html
    static: /srv/saltgui/saltgui/static
    static_path: /static
```
**First, check if the saltuser1 user was successfully added to the shadow group:**

```
groups salt
```
**If shadow is not listed, run the command again:**

```
sudo usermod --append --groups shadow salt
```
**Verify the PAM User Exists**
**Confirm that saltuser1 actually exists as a system user:**

```
id saltuser1
```
**If it doesn't exist, create it:**
```
sudo useradd -m -s /bin/bash saltuser1
sudo passwd saltuser1
```
```
sudo apt-get update
sudo apt-get install python3-pam
```
```
sudo systemctl restart salt-master
sudo systemctl restart salt-api
```


Access the webpage in http://ipofserver:3333