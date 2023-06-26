# **Virtual Host**

###### Configuración

Esta implementación está hecha con Apache httd 

En el archivo app.ini hemos editado la siguiente linea

```bash

-----

ROOT_URL         = http://staging.domain.com/gitea

-----

```

Esto con el fin de que sea Apache quien redirija las peticiones. 



-----



###### Creación 
 
Veamos como queda el default.conf de Apache 

```bash
<VirtualHost *:80>
        ServerName staging.domain.com
        ServerAlias staging.domain.com

        Alias "/inicio" "/home/usertest/public_html/home"

        ProxyRequests Off
        ProxyPreserveHost On


        AllowEncodedSlashes NoDecode
        ProxyPass /gitea  http://domain.com:3001 nocanon
        

        DocumentRoot /home/usertest/public_html
        ErrorLog /home/usertest/public_html/logs/error.log
        CustomLog /home/usertest/public_html/logs/requests.log combined
</VirtualHost>


```
Recarguemos los httpd

```bash
	
    $ sudo systemctl reload httpd

```


-----



###### Acceso URL

Con esta configuración ya podemos acceder a:
- http://staging.domain.com/gitea

<p align="center">
    <img alt="Gitea" src="http://staging.domain.com/gitea/Documentacion/gitea/raw/branch/main/Welcome.png" width="800"/>
</p>


