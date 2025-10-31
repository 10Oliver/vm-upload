# Indicaciones para montar la VM en Virtual box

## 💻 Montar e iniciar sesión en la VM

Una vez importen la VM en su VirtualBox, inicien sesión en la consola. El usuario root usa las siguientes credenciales:

``` bash
# Usuario
ubuntu

# Contraseña
Admin123
```


## 🤲 Obtener la ip asignada a la VIM

Ejecuten el siguiente comando en la consola.

``` bash
ip addr show enp0s3

## Ejemplo de salida

2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:83:21:94 brd ff:ff:ff:ff:ff:ff
    inet `192.168.0.9/24` metric 100 brd 192.168.0.255 scope global dynamic enp0s3
       valid_lft 2408sec preferred_lft 2408sec
    inet6 ::a00:27ff:fe83:2194/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 3598sec preferred_lft 3598sec
    inet6 fe80::a00:27ff:fe83:2194/64 scope link 
       valid_lft forever preferred_lft forever
```

En principio deben de anotar la IP que se les asignó su router, normalmente va a ser un 192.168.0.x, el ejemplo acá la IP es: `192.168.0.9`

> [!IMPORTANT]
> En la salida 192.168.0.9/24, ese `/24` no lo anoten, no es relevante


## 🐳 Reeemplazar IP en docker

Ahora, esa IP la van a cambiar.

Van a ejecutar los siguientes comandos

``` bash
cd /srv/stack

## Ejecuta modo admin con el editor (Solicitará contraseña)
sudo nvim docker-compose.yml

```

Dentro del editor, van a reemplazar la ip por la que anotaron.

Pueden ejecutar lo siguiente:

Primero, presionen la tecla esc, y luego escriben esto:

:%s/192.168.0.8/la-ip-que-copiaron

> [!NOTE]
> En este ejemplo, van a cambiar `192.168.0.9` por la ip que anotaron, no deben de haber espacio.

Para salir del editor y guardar hagan lo siguiente:

Presionen la tecla de `esc`, y escriben lo siguiente:

``` bash
:wq
```

Esto los sacará a la consola

## 🌐 Cambiar la IP en el DNS

Ejecuten el siguiente comando.

``` bash
# Redirigir a la carpeta de la configuración
cd /srv/dns/

# Abre el edtiro con la db de ip (Solicitará contraseña)
sudo nvim zones/lab.home.arpa.db
```

Y aquí vamos a reemplazar la `ip del DNS` por la `ip de ustedes`, en principio, ejecuten los siguientes comandos:

Presionen la tecla esc y  luego escriben esto:

``` bash
:%s/192.168.0.8/la-ip-que-copiaron
```

Para salir del editor y guardar hagan lo siguiente:

Para guardar los cambios, presionen la tecla esc y escriben lo siguiente:
``` bash
:wq
```
Ahora, vamos a cambiar la ip en las zonas, para ello, ejecutamos lo siguiente
``` bash
# Abre el edtiro con la db de ip (Solicitará contraseña)
sudo nvim zones/lab.home.arpa.zone
```

Y aquí también a reemplazar la `ip del DNS` por la `ip de ustedes`, ejecuten los siguientes comandos:

Presionen la tecla esc y  luego escriben esto:

``` bash
:%s/192.168.0.8/la-ip-que-copiaron
```
Para guardar los cambios, presionen la tecla esc y escriben lo siguiente:
``` bash
:wq
```

## 🐋 Activar los contenedores

Con todo lo que hemos hecho, en principio ya está todo configurado, así que vamos a levantar los servicios:

> [!IMPORTANT]
> Es posible que por el backup, los servicios ya estén en línea, para ello, vamos a ejecutar lo siguiente

``` bash
docker ps

## Ejemplo de resultado
CONTAINER ID   IMAGE                                                COMMAND                  CREATED        STATUS          PORTS                                                                                                                                                                                                 NAMES
eb57abb4f79d   fauria/vsftpd:latest                                 "/usr/sbin/run-vsftp…"   4 hours ago    Up 52 minutes   0.0.0.0:21->21/tcp, [::]:21->21/tcp, 20/tcp, 0.0.0.0:21000-21100->21000-21100/tcp, [::]:21000-21100->21000-21100/tcp                                                                                  ftp
9c3cbf150742   ghcr.io/docker-mailserver/docker-mailserver:latest   "/usr/bin/dumb-init …"   16 hours ago   Up 52 minutes   0.0.0.0:25->25/tcp, [::]:25->25/tcp, 110/tcp, 0.0.0.0:143->143/tcp, [::]:143->143/tcp, 0.0.0.0:587->587/tcp, [::]:587->587/tcp, 465/tcp, 995/tcp, 0.0.0.0:993->993/tcp, [::]:993->993/tcp, 4190/tcp   mail
4e75dab9ac26   nginx:stable                                         "/docker-entrypoint.…"   16 hours ago   Up 52 minutes   0.0.0.0:80->80/tcp, [::]:80->80/tcp                                                                                                                                                                   web
0f3b36d0fa77   coredns/coredns:latest                               "/coredns -conf /Cor…"   16 hours ago   Up 52 minutes   0.0.0.0:53->53/tcp, 0.0.0.0:53->53/udp, [::]:53->53/tcp, [::]:53->53/udp                                                                                                                              dns
```

Acá lo que nos interesa es la columna de `STATUS`, todos tienen que decir `UP`, la hora no nos importa.

> [!NOTE]
> Si aparecen los 4 (dtp, mail, web y dns) entonces damos por finalizado el proceso y ya no es necesario seguir.

> [!WARNING]
> Si si aparecen, y alguno dice restarting o algún otro estado, es necesario arreglar algo, en ese caso me pueden escribir.

> [!IMPORTANT]
> Si no aparece nada, está bien, vamos a levantarlos

``` bash
## Nos dirigimos a la carpeta de docker
cd /srv/stack

Ejecutamos el docker
docker compose up -d
``` 

Este proceso puede durar algunos minutos, incluso unos 10 minutos o más, así que tiene que esperar.

Cuando ya haya finalizado, revisamos el estado.

``` bash
docker ps

## Ejemplo de resultado
CONTAINER ID   IMAGE                                                COMMAND                  CREATED        STATUS          PORTS                                                                                                                                                                                                 NAMES
eb57abb4f79d   fauria/vsftpd:latest                                 "/usr/sbin/run-vsftp…"   4 hours ago    Up 52 minutes   0.0.0.0:21->21/tcp, [::]:21->21/tcp, 20/tcp, 0.0.0.0:21000-21100->21000-21100/tcp, [::]:21000-21100->21000-21100/tcp                                                                                  ftp
9c3cbf150742   ghcr.io/docker-mailserver/docker-mailserver:latest   "/usr/bin/dumb-init …"   16 hours ago   Up 52 minutes   0.0.0.0:25->25/tcp, [::]:25->25/tcp, 110/tcp, 0.0.0.0:143->143/tcp, [::]:143->143/tcp, 0.0.0.0:587->587/tcp, [::]:587->587/tcp, 465/tcp, 995/tcp, 0.0.0.0:993->993/tcp, [::]:993->993/tcp, 4190/tcp   mail
4e75dab9ac26   nginx:stable                                         "/docker-entrypoint.…"   16 hours ago   Up 52 minutes   0.0.0.0:80->80/tcp, [::]:80->80/tcp                                                                                                                                                                   web
0f3b36d0fa77   coredns/coredns:latest                               "/coredns -conf /Cor…"   16 hours ago   Up 52 minutes   0.0.0.0:53->53/tcp, 0.0.0.0:53->53/udp, [::]:53->53/tcp, [::]:53->53/udp                                                                                                                              dns
```

Si todo está en `UP`, entonces ya finalizamos.

## 🔧

Si todo salió bien, tenemos que cambiar el DNS de nuestra conexión a Internet, dependiendo de si estamos conectados por WIFI o por Ethernet.

[Cambiar DNS en Windows 10](https://www.xataka.com/basics/como-cambiar-o-configurar-los-dns-en-windows-10)

Cuando el cambio ya se haya aplicado, tenemos que verificar si aún tenemos conexión a Internet, pueden buscar algo en el navegador.

Si todo está bien, podemos probar los servicios.

### ⛵Navegar a la web

Simplemente, con ingresar al siguiente enlace debería de funcionar:

[Sitio dela VM](http://web.lab.home.arpa/)

> [!NOTE]
> El sitio no tiene certificado, así que es muy probable que los nevegadores lo tachen como no seguro, así que digan que si quieren continuar.

Si todo sale bien, deberíá de mostrarles la página, es solo 2 textos, así que no se preocupen por ese detalle.

### 🗃️ Servidor FTP

Se recomienda el uso de [Filezila](https://filezilla-project.org/) para probar.

Acá solo es necesario colocar la ip, el usuario y contraseña del usuario root (el mismo que se detalló al inicio)

Si todo está bien, deberíá de mostrar los archivos que tiene, con mover archivos o descargarlos es suficiente

### ✉️ Servidor de correos

En principio, es la prueba más complicada, de manera gráfica, se puede usar cualquier software relacionado, un ejemplo es es [Thunderbird](https://www.thunderbird.net/es-ES/)

Acá lo importante es configurar bien la conexión:

Las credenciales para los dos usuarios (Uno para enviar correos y el otro para recibirlos) serán los siguientes:

#### Usuario 1
``` bash
# Para el servicio SMPT
host o dominio: mail.lab.home.arpa
Puerto: 587 (Puerto de SMPT)
Usuario: usuario1@lab.home.arpa
Nombre: usuario1@lab.home.arpa
Contraseñá: Admin123

# Para el servidor IMAP
host o dominio: mail.lab.home.arpa
Puerto: 143 (puerto IMAP)
Usuario: usuario1@lab.home.arpa
Nombre: usuario1@lab.home.arpa
Contraseñá: Admin123
```

#### Usuario 2
``` bash
# Para el servicio SMPT
host o dominio: mail.lab.home.arpa
Puerto: 587 (Puerto de SMPT)
Usuario: usuario2@lab.home.arpa
Nombre: usuario2@lab.home.arpa
Contraseñá: Admin123

# Para el servidor IMAP
host o dominio: mail.lab.home.arpa
Puerto: 143 (puerto IMAP)
Usuario: usuario2@lab.home.arpa
Nombre: usuario2@lab.home.arpa
Contraseñá: Admin123
```

