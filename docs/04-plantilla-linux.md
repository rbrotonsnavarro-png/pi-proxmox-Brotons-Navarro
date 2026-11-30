# 04-plantilla-linux

## Objetivo
El objetivo de esta fase es crear una plantilla Linux ligera y reutilizable para desplegar las máquinas del laboratorio. Se ha elegido Debian 12 mediante un contenedor LXC no privilegiado en Proxmox VE
## Procedimiento

## Plantilla utilizada

| Característica | Configuración |
|---|---|
| Identificador | 900 |
| Nombre | plantilla-debian |
| Sistema operativo | Debian 12 Standard |
| Arquitectura | AMD64 |
| Tipo | Contenedor LXC no privilegiado |
| CPU | 1 núcleo |
| RAM | 512 MB |
| Swap | 512 MB |
| Disco | 8 GB |
| Red | vmbr1 |
| IP temporal | 192.168.56.50/24 |

## Configuración inicial

Se ha actualizado el sistema mediante apt update y apt full-upgrade.

Se han instalado los siguientes paquetes:

- openssh-server
- sudo
- curl
- vim
- nano
- rsync
- acl
- ca-certificates

La zona horaria Europe/Madrid se configuró manualmente mediante un enlace simbólico en /etc/localtime y el archivo /etc/timezone, ya que timedatectl no funciona en contenedores LXC no privilegiados (el servicio systemd-timedated no puede activarse por D-Bus y la orden termina en *timed out*).

También se ha creado el usuario administrativo adminlab, perteneciente al grupo sudo.

## Limpieza antes de convertir en plantilla

Antes de convertir el contenedor en plantilla se han realizado las siguientes operaciones:

- Vaciado del identificador de máquina /etc/machine-id.
- Eliminación de las claves de host SSH.
- Limpieza de la caché de paquetes.
- Eliminación de los registros del sistema.
- Eliminación de los historiales de terminal.

De esta manera, los contenedores clonados pueden generar su propia identidad y sus propias claves SSH.

## Conversión y clonado

El contenedor 900 se ha apagado y convertido en una plantilla reutilizable desde la interfaz web de Proxmox.

A partir de esta plantilla se han creado dos clones completos:

| Identificador | Nombre | Dirección IP | Función |
|---|---|---|---|
| 901 | srv-aso | 192.168.56.24/24 | Servidor de servicios ASO |
| 902 | cli-linux | 192.168.56.34/24 | Cliente de pruebas |

Ambos contenedores utilizan la interfaz vmbr1 y tienen como puerta de enlace 192.168.56.10.

## Comprobaciones

Se ha comprobado el arranque de los clones, sus nombres de host, sus direcciones IP y la existencia del usuario administrativo.

También se han generado nuevos identificadores de máquina y nuevas claves SSH para cada clon.


## Evidencias
[evidencias](../evidencias)

## Conclusion
La creación de una plantilla Debian permite reutilizar una configuración Linux común y reducir el tiempo necesario para desplegar nuevos contenedores. Además, el uso de clones independientes facilita la administración y las pruebas de los servicios del laboratorio

[Volver al indice](../README.md)
