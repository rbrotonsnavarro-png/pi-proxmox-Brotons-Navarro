# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Se anade una entrada al final de cada sesion y se conservan las anteriores.

## Sesion 01 - 06/10/2026

- **Objetivo:** iniciar GitHub y la documentacion Markdown.
- **Acciones realizadas:** se creo el repositorio `pi-proxmox-Brotons-Navarro` en GitHub. Se preparo la estructura inicial de carpetas y archivos, se inicializo Git en el directorio local y se configuro el repositorio remoto. Se publico el proyecto en GitHub mediante `git push`.
- **Decisiones y motivos:** se eligio GitHub para almacenar la documentacion y mantener una copia accesible desde distintos ordenadores. Se utilizo Markdown por su sencillez y porque permite documentar el proyecto directamente en el repositorio. Se preparo una estructura separada para documentacion, evidencias, scripts y automatizacion.
- **Pruebas y resultados:** se ejecuto `git push -u origin main` y la operacion finalizo correctamente. GitHub confirmo la publicacion de la rama `main`. Se puede comprobar accediendo al repositorio y revisando los archivos publicados.
- **Documentos o evidencias:** [Ficha inicial](00-ficha-inicial.md), [README del proyecto](../README.md) y [carpeta de evidencias](../evidencias/README.md).
- **Incidencias y solucion o estado pendiente:** al principio hubo problemas de autenticacion y permisos al intentar publicar el repositorio. Se reviso el acceso a GitHub hasta conseguir completar el envio. Queda pendiente comprobar que el profesor tiene acceso al repositorio si este es privado.
- **Siguiente paso:** completar el inventario de hardware, registrar las caracteristicas del equipo y planificar los recursos que se asignaran a Proxmox y a las maquinas virtuales.

## Sesion 02 - 13/10/2026

- **Objetivo:** identificar el hardware disponible y comenzar la planificacion de recursos del proyecto.
- **Acciones realizadas:** se recopilaron las caracteristicas del equipo fisico: procesador Intel Pentium G4560 a 3,50 GHz, 2 nucleos y 4 hilos, 8 GB de RAM DDR4 a 2400 MHz, almacenamiento de aproximadamente 465,8 GB y tarjeta de red Realtek Gigabit Ethernet. Se comenzo a planificar la asignacion de recursos para Proxmox, el servidor `srv-aso`, el cliente `cli-linux` y el almacenamiento de imagenes ISO y copias locales.
- **Decisiones y motivos:** se planteo una distribucion ajustada de los recursos porque el equipo dispone de 8 GB de RAM. Se debe reservar memoria para el hipervisor y evitar asignar a las maquinas virtuales mas recursos de los que permite el equipo.
- **Pruebas y resultados:** se identificaron los componentes principales del equipo y se establecio una planificacion inicial. La asignacion definitiva de CPU, RAM y disco queda pendiente de comprobar durante la preparacion e instalacion del entorno.
- **Documentos o evidencias:** [Inventario de hardware](01-inventario-hardware.md) y [ficha inicial](00-ficha-inicial.md).
- **Incidencias y solucion o estado pendiente:** los 8 GB de RAM limitan la cantidad de memoria que se puede asignar simultaneamente a las maquinas virtuales. Queda pendiente ajustar la distribucion definitiva.
- **Siguiente paso:** completar y revisar el inventario de hardware y preparar la instalacion de Proxmox, verificando los requisitos y la distribucion de recursos.


## Sesion 03 - 20/10/2026

- **Objetivo:** Realizar el diagrama de red
- **Acciones realizadas:** he diseñado un diagrama de red para proxmox con ayuda de los apuntes 
- **Documentos o evidencias:** [Diagrama de red](02-diagrama-red.md) y [ficha inicial](00-ficha-inicial.md).
- **Siguiente paso:** Instalación del proxmox en la máquina virtual


## Sesion 04 - 27/10/2026

- **Objetivo:** Instalar Proxomox
- **Acciones realizadas:** he configurado la maquina virtual de proxmox con los pertinentes adaptadores de red señalados en la sesion anterior de diagrama de red, la he ejecutado una vez puesta a punto y he instalado proxmox [Diagrama de red](02-diagrama-red.md)
- **Documentos o evidencias:** [Instalacion de proxmox](03-instalacion-proxmox.md) y [ficha inicial](00-ficha-inicial.md).
- **Incidencias y solucion o estado pendiente:** Queda pendiente entrar en el panel proxmox, hacer capturas y ejecutar los comandos pertinentes para las evidencias
- **Siguiente paso:** Acabar la instalacion de proxmox

  
## Sesion 05 - 10/11/2026


- **Objetivo:** Reinstalar proxmox y empezar a configurar la base del nodo
- **Acciones realizadas:** He vuelto a instalar proxmox con una serie de mejoras que nos ha indicado el profesor, he vuelto a seguir el procedimiento del instalador proxmox hasta llegar a la terminal y ahi he dejado bien configuradas las interfaces de red vmbr0 y vmbr1 
- **Documentos o evidencias:** [Instalacion de proxmox](03-instalacion-proxmox.md) , [ficha inicial](00-ficha-inicial.md) y [evidencias](../evidencias).
- **Siguiente paso:** Terminar la configuración base del nodo 
[Volver al indice](../README.md)

## Sesion 06 - 17/11/2026


- **Objetivo:** Continuar la configuración de la base del nodo
- **Acciones realizadas:** hemos continuado con la configuración del nodo. Se ha verificado la versión, el nombre del nodo, las direcciones IP y el espacio en disco con pveversion, hostnamectl, ip -br addr y df -h. Se han revisado los almacenamientos local (directorio, 30,2 GiB) y local-lvm (LVM-thin, 32,7 GiB) y se ha confirmado la conectividad del nodo.
- **Documentos o evidencias:** [Instalacion de proxmox](03-instalacion-proxmox.md)  y [evidencias](../evidencias).
- **Incidencias y solucion o estado pendiente:** Queda pendiente aportar mas evidencias de esta última sesión y completar así el github del apartado
- **Siguiente paso:** Crear la plantilla linux
[Volver al indice](../README.md)

## Sesion 07 - 24/11/2026


- **Objetivo:** Terminar la configuración de la base del nodo
- **Acciones realizadas:** Se ha terminado la configuración de la base del nodo comprobando que se tiene una base estable antes de crear las máquinas. Se ha identificado el disco del nodo (sda, 80 GiB, LVM) y se han relacionado los almacenamientos local, local-lvm y copias-pi con su ruta, contenido y disco. Se han comprobado las interfaces vmbr0 y vmbr1 frente al diseño y los adaptadores de VirtualBox, junto con el reenvío IPv4 y el NAT persistentes. Se han revisado las cuentas, grupos y roles del panel (solo existe root@pam). Se ha ajustado el reparto de recursos subiendo la RAM de la VM de Proxmox de 2 a 3 GB, y se ha añadido un segundo disco virtual de 20 GiB como almacenamiento copias-disco.
- **Documentos o evidencias:** [Instalacion de proxmox](03-instalacion-proxmox.md)  y [evidencias](../evidencias).
- **Siguiente paso:** Crear la plantilla linux
[Volver al indice](../README.md)

## Sesion 08 - 1/12/2026


- **Objetivo:** Crear la plantilla Linux
- **Acciones realizadas:** Se ha descargado la plantilla Debian 12 Standard y se ha creado el contenedor 900 (plantilla-debian) en vmbr1 con la IP temporal 192.168.56.50/24. Se ha configurado el reenvío IPv4 y el NAT en el nodo Proxmox para dar salida a Internet a la red interna. Después se ha actualizado Debian, se han instalado los paquetes necesarios (openssh-server, sudo, curl, vim, nano, rsync, acl y ca-certificates) y se ha configurado la zona horaria Europe/Madrid de forma manual
- **Documentos o evidencias:** [Plantilla Linux](04-plantilla-linux.md) y [evidencias](../evidencias).
- **Incidencias y solucion o estado pendiente:** El contenedor no tenía salida a Internet porque el reenvío IPv4 estaba desactivado y no existía ninguna regla NAT en Proxmox. Se activó net.ipv4.ip_forward y se añadieron las reglas de FORWARD y MASQUERADE, haciéndolas persistentes. Además, timedatectl falló por no poder activarse systemd-timedated en un LXC no privilegiado, y se resolvió creando el enlace simbólico a /etc/localtime. Queda pendiente crear el usuario adminlab, comprobar SSH, limpiar la plantilla, convertirla y crear los clones
- **Siguiente paso:** Desplegar el servidor aso y el cliente linux
[Volver al indice](../README.md)
