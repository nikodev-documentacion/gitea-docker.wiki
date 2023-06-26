# **Virtual Host**

###### Configuración

Esta implementación está hecha con Apache httd 

En el archivo app.ini hemos editado la siguiente linea

```bash

-----

ROOT_URL         = http://staging.smandes.gov.ar/gitea

-----

```

Esto con el fin de que sea Apache quien redirija las peticiones. 



-----



###### Creación 
 
Veamos como queda el default.conf de Apache 

```bash
<VirtualHost *:80>
        ServerName staging.smandes.gov.ar
        ServerAlias staging.smandes.gov.ar

        Alias "/inicio" "/home/appsmagob/public_html/home"

        ProxyRequests Off
        ProxyPreserveHost On


        AllowEncodedSlashes NoDecode
        ProxyPass /gitea  http://10.1.0.49:3001 nocanon
        

        DocumentRoot /home/appsmagob/public_html
        ErrorLog /home/appsmagob/public_html/logs/error.log
        CustomLog /home/appsmagob/public_html/logs/requests.log combined
</VirtualHost>


```
Recarguemos los httpd

```bash
	
    $ sudo systemctl reload httpd

```


-----



###### Acceso URL

Con esta configuración ya podemos acceder a:
- http://staging.smandes.gov.ar/gitea

<p align="center">
    <img alt="Gitea" src="http://staging.smandes.gov.ar/gitea/Documentacion/gitea/raw/branch/main/Welcome.png" width="800"/>
</p>


