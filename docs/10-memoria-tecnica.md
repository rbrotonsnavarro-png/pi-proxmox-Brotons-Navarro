# Memoria tecnica: nodo Proxmox individual

La memoria presenta el resultado tecnico por temas. Debe explicar como esta
construido el laboratorio, por que se tomaron las decisiones y con que pruebas
se demostro su funcionamiento. Usa la bitacora como fuente, pero no copies el
diario completo: resume la configuracion final, los resultados y las
limitaciones que sigan abiertas.

## Resumen

En este proyecto se está construyendo un laboratorio de virtualización utilizando Proxmox instalado dentro de una máquina virtual de VirtualBox. El objetivo es disponer de un entorno donde poder crear y administrar máquinas virtuales para realizar prácticas de administración de sistemas operativos y servicios de red.

## Necesidad y objetivos

Necesidad que atiende el laboratorio:

Disponer de un entorno controlado de virtualización donde poder instalar sistemas operativos, configurar servicios y realizar pruebas de administración de sistemas sin tener que modificar directamente el sistema operativo del equipo físico.

Objetivo comprobable 1: instalar Proxmox dentro de VirtualBox y acceder correctamente a su panel de administración mediante el navegador.

Objetivo comprobable 2: configurar las interfaces de red y el direccionamiento para permitir la comunicación entre el nodo Proxmox, el servidor ASO y el cliente Linux.

Objetivo comprobable 3: desplegar máquinas virtuales y configurar servicios de administración de sistemas, comprobando su funcionamiento mediante pruebas de conectividad y acceso.

## Alcance y criterios de aceptacion

El proyecto incluye la instalación de Proxmox virtualizado mediante VirtualBox, la configuración de las interfaces de red, la preparación de los almacenamientos y el despliegue de máquinas virtuales para realizar prácticas de ASO.

También se contempla la creación de una plantilla Linux, la instalación de servicios, la automatización de tareas mediante Bash y Ansible y la realización de copias de seguridad.

Quedan fuera del alcance la instalación de Proxmox directamente sobre el equipo físico, la utilización del laboratorio como entorno de producción y la configuración de una infraestructura empresarial completa.

Los criterios de aceptación son:

-Proxmox debe instalarse correctamente y permitir el acceso a su panel web.

-Las interfaces de red deben tener las direcciones IP previstas y permitir la conectividad necesaria.

-Las máquinas virtuales deben poder crearse y arrancar correctamente.

-El servidor y el cliente deben poder comunicarse mediante la red del laboratorio.

-Los servicios instalados deben funcionar y permitir realizar las pruebas previstas.

-Las tareas automatizadas y las copias de seguridad deben poder comprobarse mediante sus respectivas pruebas.

## Modalidad e inventario
El equipo físico analizado dispone de las siguientes características:

<table>
  <thead>
    <tr>
      <th>Elemento</th>
      <th>Características</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Procesador</td>
      <td>Intel Pentium G4560 a 3,50 GHz</td>
    </tr>
    <tr>
      <td>Núcleos e hilos</td>
      <td>2 núcleos y 4 hilos</td>
    </tr>
    <tr>
      <td>Memoria RAM</td>
      <td>8 GB DDR4 a 2400 MHz</td>
    </tr>
    <tr>
      <td>Almacenamiento</td>
      <td>Disco de aproximadamente 465,8 GB</td>
    </tr>
    <tr>
      <td>Tarjeta de red</td>
      <td>Realtek Gigabit Ethernet</td>
    </tr>
    <tr>
      <td>Placa base</td>
      <td>ASUS H110M-K</td>
    </tr>
    <tr>
      <td>Gráficos</td>
      <td>Intel HD Graphics 610</td>
    </tr>
    <tr>
      <td>Arquitectura</td>
      <td>x86-64</td>
    </tr>
    <tr>
      <td>Virtualización</td>
      <td>Intel VT-x</td>
    </tr>
  </tbody>
</table>

La principal limitación del equipo es la memoria RAM, ya que dispone de solamente 8 GB. Por este motivo, es necesario controlar los recursos asignados a Proxmox y a las máquinas virtuales.

El inventario completo y el estudio de viabilidad se encuentran en:
[Inventario](01-inventario-hardware.md)

## Diseno de red

Se ha diseñado una red utilizando dos adaptadores de red en la máquina virtual de Proxmox. Uno utiliza NAT para proporcionar salida al exterior y el otro utiliza una red solo-anfitrión para la administración y la comunicación entre los equipos del laboratorio.

El direccionamiento utilizado es el siguiente:

<table>
  <thead>
    <tr>
      <th>Elemento</th>
      <th>Interfaz o nombre</th>
      <th>Dirección IP</th>
      <th>Función</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Equipo anfitrión</td>
      <td>Host-only</td>
      <td>192.168.56.1/24</td>
      <td>Administración</td>
    </tr>
    <tr>
      <td>Proxmox</td>
      <td>vmbr0</td>
      <td>10.0.2.15/24</td>
      <td>Salida al exterior</td>
    </tr>
    <tr>
      <td>Proxmox</td>
      <td>vmbr1</td>
      <td>192.168.56.10/24</td>
      <td>Administración y red interna</td>
    </tr>
    <tr>
      <td>Gateway NAT</td>
      <td>-</td>
      <td>10.0.2.2</td>
      <td>Salida al exterior</td>
    </tr>
    <tr>
      <td>DNS NAT</td>
      <td>-</td>
      <td>10.0.2.3</td>
      <td>Resolución de nombres</td>
    </tr>
    <tr>
      <td>Servidor ASO</td>
      <td>srv-aso</td>
      <td>192.168.56.24/24</td>
      <td>Servicios</td>
    </tr>
    <tr>
      <td>Cliente Linux</td>
      <td>cli-linux</td>
      <td>192.168.56.34/24</td>
      <td>Pruebas</td>
    </tr>
  </tbody>
</table>

El nombre del nodo Proxmox es pve-brotons y el puerto utilizado para acceder al panel de administración es el 8006.

Se ha separado la red de administración de la salida al exterior para mantener una mayor organización y controlar las comunicaciones del laboratorio.

El diseño completo se encuentra en:
[Diagrama y direccionamiento](02-diagrama-red.md)

## Instalacion y configuracion de Proxmox

Se ha instalado Proxmox VE 9.2 dentro de una máquina virtual de VirtualBox, utilizando una imagen ISO y configurando previamente los adaptadores de red. Se realizó una segunda instalación siguiendo las indicaciones del profesor para mejorar la configuración inicial. Después se terminó la configuración base del nodo y se comprobó que el entorno es estable antes de crear los contenedores.

### Recursos de la máquina virtual

<table>
  <thead>
    <tr>
      <th>Recurso</th>
      <th>Configuración</th>
      <th>Motivo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CPU</td>
      <td>2 procesadores</td>
      <td>El equipo físico tiene 4 hilos; se reserva la mitad para el anfitrión</td>
    </tr>
    <tr>
      <td>Memoria</td>
      <td>3 GB (inicialmente 2 GB)</td>
      <td>Con 2 GB y los dos contenedores en reposo quedaban solo 453 MiB disponibles; con 3 GB quedan 1,5 GiB</td>
    </tr>
    <tr>
      <td>Disco del sistema</td>
      <td>VDI de 80 GB, reserva dinámica (7,93 GB ocupados)</td>
      <td>Crece en el anfitrión solo según el uso real</td>
    </tr>
    <tr>
      <td>Disco de copias</td>
      <td>VDI de 20 GB, reserva dinámica</td>
      <td>Separar las copias del disco del sistema</td>
    </tr>
  </tbody>
</table>

### Red

El nodo tiene dos interfaces relacionadas con los adaptadores de VirtualBox:

<table>
  <thead>
    <tr>
      <th>Interfaz</th>
      <th>Adaptador VirtualBox</th>
      <th>Bridge</th>
      <th>Configuración</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>nic0</td>
      <td>Adaptador 1: NAT</td>
      <td>vmbr0</td>
      <td>10.0.2.15/24, gateway 10.0.2.2</td>
    </tr>
    <tr>
      <td>nic1</td>
      <td>Adaptador 2: solo anfitrión (vboxnet0)</td>
      <td>vmbr1</td>
      <td>192.168.56.10/24, sin gateway</td>
    </tr>
  </tbody>
</table>

El DNS utilizado es 10.0.2.3. Para que los contenedores de la red 192.168.56.0/24 tengan salida a Internet, el nodo actúa como router: se activó el reenvío IPv4 (net.ipv4.ip_forward=1, en /etc/sysctl.d/99-ip-forward.conf) y se añadió una regla MASQUERADE por vmbr0, guardada con iptables-persistent en /etc/iptables/rules.v4. Ambas configuraciones están en archivos, por lo que se conservan tras reiniciar.

Se comprobó que el panel es accesible desde el anfitrión por el puerto 8006 y que apt update descarga los índices de Debian, lo que confirma la salida a Internet y la resolución DNS. Las pruebas con ping no reciben respuesta, probablemente porque el NAT de VirtualBox no devuelve ICMP. Los repositorios enterprise de Proxmox devuelven un error 401 por no disponer de suscripción.

### Discos y almacenamientos

El nodo tiene dos discos virtuales. sda (80 GiB) contiene el sistema y el grupo de volúmenes LVM pve, y sdb (20 GiB) se añadió como ampliación para las copias.

<table>
  <thead>
    <tr>
      <th>Almacenamiento</th>
      <th>Tipo</th>
      <th>Ruta o pool</th>
      <th>Disco</th>
      <th>Contenido</th>
      <th>Capacidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>local</td>
      <td>Directorio</td>
      <td>/var/lib/vz (en pve-root)</td>
      <td>sda</td>
      <td>Respaldo, importar, imágenes ISO, plantillas de contenedor</td>
      <td>30,2 GiB</td>
    </tr>
    <tr>
      <td>local-lvm</td>
      <td>LVM-Thin</td>
      <td>Grupo pve, thin pool data</td>
      <td>sda</td>
      <td>Imágenes de disco, contenedores</td>
      <td>32,7 GiB</td>
    </tr>
    <tr>
      <td>copias-pi</td>
      <td>Directorio</td>
      <td>/var/lib/pi-backups (en pve-root)</td>
      <td>sda</td>
      <td>Respaldo</td>
      <td>30,2 GiB (compartido con local)</td>
    </tr>
    <tr>
      <td>copias-disco</td>
      <td>Directorio (ext4)</td>
      <td>/mnt/pve/copias-disco</td>
      <td>sdb</td>
      <td>Respaldo</td>
      <td>19 GiB</td>
    </tr>
  </tbody>
</table>

local y copias-pi comparten el sistema de archivos pve-root, por lo que no son almacenamientos independientes. local-lvm es un thin pool de volúmenes de bloque y no admite archivos como una ISO, que solo se pueden guardar en local. Los tres contenedores (8 GiB cada uno) suman 24 GiB asignados sobre el thin pool, de los que solo ocupan unos 3 GiB reales.

### Cuentas y permisos

Solo existe la cuenta root@pam, que tiene acceso total al nodo, sin segundo factor y sin fecha de caducidad. La lista de permisos está vacía, no hay grupos y solo existen los roles predefinidos de Proxmox.

### Limitaciones

Los dos discos virtuales están en el mismo disco físico del equipo anfitrión, por lo que un fallo de ese disco afectaría al laboratorio y a sus copias a la vez. El almacenamiento copias-disco separa las copias del disco del sistema dentro del nodo, pero no protege frente a la pérdida del ordenador anfitrión.

Los comandos utilizados para comprobar la configuración han sido:

hostnamectl
ip -br addr
ip route
pveversion
df -h
lsblk
pvesm status
pvs, vgs, lvs
free -h
nano /etc/network/interfaces
ifreload

El procedimiento completo y las evidencias se encuentran en:
[Procedimiento](03-instalacion-proxmox.md)

## Plantilla Linux y despliegue

Para desplegar las máquinas del laboratorio se ha creado una plantilla Linux basada en Debian 12 Standard (AMD64), ejecutada como contenedor LXC no privilegiado. Se ha elegido un contenedor en lugar de una máquina virtual completa por su bajo consumo de recursos, ya que el equipo físico dispone de solamente 8 GB de RAM y esa memoria debe repartirse con el propio Proxmox.

La plantilla se ha creado con las siguientes características:

<table>
  <thead>
    <tr>
      <th>Característica</th>
      <th>Configuración</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Identificador y nombre</td>
      <td>900 - plantilla-debian</td>
    </tr>
    <tr>
      <td>Sistema operativo</td>
      <td>Debian 12 Standard (AMD64)</td>
    </tr>
    <tr>
      <td>Tipo</td>
      <td>Contenedor LXC no privilegiado</td>
    </tr>
    <tr>
      <td>Recursos</td>
      <td>1 núcleo, 512 MB de RAM, 512 MB de swap y 8 GB de disco (local-lvm)</td>
    </tr>
    <tr>
      <td>Red</td>
      <td>vmbr1, con la IP temporal 192.168.56.50/24</td>
    </tr>
  </tbody>
</table>

### Salida a Internet de la red interna

Al probar la conectividad del contenedor se comprobó que se comunicaba con Proxmox (192.168.56.10), pero no tenía salida a Internet. La causa era que el nodo no actuaba como router entre vmbr1 y vmbr0: el reenvío IPv4 estaba desactivado y no existía ninguna regla NAT.

Se resolvió activando `net.ipv4.ip_forward` de forma permanente y añadiendo reglas de `FORWARD` y `MASQUERADE` en el nodo, guardadas con `iptables-persistent`. De esta forma, los contenedores de la red 192.168.56.0/24 salen a Internet a través de vmbr0 sin cambiar el direccionamiento del diseño de red.

### Configuración de la plantilla

Se actualizó el sistema con `apt update` y `apt full-upgrade` y se instalaron los paquetes `openssh-server`, `sudo`, `curl`, `vim`, `nano`, `rsync`, `acl` y `ca-certificates`. Se creó el usuario administrativo `adminlab`, perteneciente al grupo `sudo`, para no trabajar habitualmente como root, y se activó el servicio SSH.

La zona horaria Europe/Madrid se configuró manualmente mediante un enlace simbólico en `/etc/localtime`, ya que `timedatectl` no funciona en contenedores LXC no privilegiados (el servicio `systemd-timedated` no puede activarse y la orden agota el tiempo de espera).

### Preparación y clonado

Antes de convertir el contenedor en plantilla se vació el identificador de máquina, se eliminaron las claves de host SSH, la caché de paquetes, los registros y los historiales de terminal. Así, cada clon genera su propia identidad y sus propias claves SSH.

A partir de la plantilla se han creado dos clones completos:

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Nombre</th>
      <th>Dirección IP</th>
      <th>RAM</th>
      <th>Función</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>901</td>
      <td>srv-aso</td>
      <td>192.168.56.24/24</td>
      <td>1024 MB</td>
      <td>Servidor de servicios ASO</td>
    </tr>
    <tr>
      <td>902</td>
      <td>cli-linux</td>
      <td>192.168.56.34/24</td>
      <td>512 MB</td>
      <td>Cliente de pruebas</td>
    </tr>
  </tbody>
</table>

Ambos contenedores utilizan vmbr1 y la puerta de enlace 192.168.56.10. Se comprobó que cada clon tiene su propio nombre de host, dirección IP, identificador de máquina y claves SSH, y que se puede acceder a ellos por SSH con el usuario `adminlab`.

El procedimiento completo y las evidencias se encuentran en:
[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)
[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)

## Servicio ASO

[Instalacion y pruebas](06-servicio-aso.md)

## Automatizacion con Bash y Ansible

[Automatizacion](07-automatizacion.md)

## Copias y restauracion

[Procedimiento y validacion](08-copias-restauracion.md)

## Rendimiento y seguridad

[Resultados](09-rendimiento-seguridad.md)

## Incidencias y decisiones

[Bitacora](00-bitacora.md)

## Presupuesto y sostenibilidad

## Conclusiones

## Fuentes y anexos

[Evidencias](../evidencias/README.md) y [volver al indice](../README.md)
