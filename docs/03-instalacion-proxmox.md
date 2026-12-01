# 03-instalacion-proxmox

## Objetivo
Instalar proxmox y configurar la red
## Procedimiento


Para Proxmox virtualizado

-Abrir VirtualBox en tu equipo y registrar su version.  

-Crear una VM Linux de 64 bits para Proxmox con CPU, RAM y VDI del diseno.  

-Reservar recursos para el sistema anfitrion; no usar toda su RAM para la VM.  

-Configurar los adaptadores NAT y solo-anfitrion conforme al diseno local. 

-Con la VM apagada, habilitar virtualizacion anidada si esta disponible y necesitas VMs KVM internas; comprobar luego su funcionamiento real.  

-Montar la ISO autorizada e instalar Proxmox dentro del VDI, no sobre el host. 

-Configurar IP de gestion, hostname y DNS; abrir el panel desde el navegador del mismo equipo anfitrion.  

-Desplegar srv-aso y cli-linux dentro de Proxmox, no como dos VMs independientes de VirtualBox. Documentar la alternativa LXC si KVM anidado no esta disponible.  

## Configuración base del nodo

### Identificación de discos y volúmenes

| Dispositivo | Tamaño | Tipo | Uso | Observaciones | VDI |
|---|---|---|---|---|---|
| sda | 80 GiB | Disco | VDI de la VM Proxmox | Único disco del nodo |
| sda1 | 1 MiB | Partición | BIOS boot | |
| sda2 | 512 MiB | Partición (vfat) | EFI | |
| sda3 | 79,5 GiB | Partición LVM | Volumen físico del grupo pve | |
| pve-swap | 4 GiB | LV lineal | Swap | |
| pve-root | 30,87 GiB | LV lineal (ext4) | Sistema raíz / y almacenamiento local | 4,3 GiB usados (15 %) |
| pve-data (thin pool) | 32,75 GiB | LV thin pool | Almacenamiento local-lvm | 8,53 % datos, 1,68 % metadatos |
| Espacio libre en VG | 9,88 GiB | Sin asignar | Margen | |


### Ampliación: segundo disco virtual

Se añadió a la VM de Proxmox un segundo disco virtual (`pve-datos.vdi`, 20 GiB, reserva dinámica) para separar el almacenamiento de copias del disco del sistema. Antes del cambio `lsblk` solo mostraba `sda`; después apareció `sdb` (20 GiB, sin particiones). Se creó un sistema de archivos ext4 desde Nodo → Discos → Directorio, que quedó montado en `/mnt/pve/copias-disco` y registrado como almacenamiento `copias-disco` con contenido *Respaldo*, limitado al nodo y sin compartir.

| Dispositivo | Tamaño | Sistema de archivos | Montaje | VDI |
|---|---|---|---|---|
| sda | 80 GiB | LVM (grupo pve) | / y thin pool | Proxmox mejora.vdi |
| sdb1 | 20 GiB | ext4 | /mnt/pve/copias-disco | pve-datos.vdi |

Limitación: ambos VDI están en el mismo disco físico del anfitrión. El ejercicio separa el almacenamiento dentro del nodo, pero no protege frente a la pérdida del ordenador anfitrión.


1. Almacenamiento local-lvm

- Tipo: LVM-Thin.
- ID: local-lvm.
- Grupo de volúmenes: pve.
- Thin Pool: data.
- Contenido: imagen del disco y contenedor.

  -Este almacenamiento permite guardar imágenes ISO, plantillas y copias de seguridad del laboratorio.

2. Almacenamiento local

- Tipo: Directorio.
- ID: local.
- Directorio: /var/lib/vz.
- Contenido: plantillas de contenedor (entre otros posibles contenidos).

  -Este almacenamiento está destinado principalmente a los discos virtuales de las máquinas y los contenedores.


| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| local | Directory | /var/lib/vz (en pve-root) | sda (Proxmox mejora.vdi) | Respaldo, Importar, Imagen ISO, Plantilla de contenedor | 24,4 GiB de 30,2 GiB |
| local-lvm | LVM-thin | Grupo pve, thin pool data | sda (Proxmox mejora.vdi) | Imagen del disco, Contenedor | 29,9 GiB de 32,7 GiB |
| copias-pi | Directory | /var/lib/pi-backups (en pve-root) | sda (Proxmox mejora.vdi) | Respaldo | 24,4 GiB de 30,2 GiB |



### Relación de interfaces con el diseño

| Interfaz | Adaptador VirtualBox | MAC | Configuración | Función |
|---|---|---|---|---|
| nic0 | Adaptador 1: NAT | 08:00:27:F4:63:16 | Puerto de vmbr0 | Salida al exterior |
| nic1 | Adaptador 2: solo anfitrión (vboxnet0) | 08:00:27:A1:8C:FB | Puerto de vmbr1 | Administración y red interna |
| vmbr0 | - | - | 10.0.2.15/24, gateway 10.0.2.2 | Salida al exterior |
| vmbr1 | - | - | 192.168.56.10/24, sin gateway | Gestión e invitados |

El DNS de referencia es 10.0.2.3. El nodo reenvía tráfico (net.ipv4.ip_forward = 1) y aplica NAT (MASQUERADE) a la red 192.168.56.0/24 por vmbr0.

**Comprobaciones:** el panel es accesible desde el anfitrión en https://192.168.56.10:8006. apt update descarga los índices de Debian, por lo que hay salida a Internet y resolución DNS.

### Cuentas de administración del nodo

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesito |
|---|---|---|---|---|
| root@pam | Panel de Proxmox y consola del nodo | Superusuario (acceso total implícito, sin asignación en la lista de permisos) | Todo el nodo | Preparación, configuración y recuperación del nodo |

Solo existe la cuenta `root@pam`. No es una cuenta limitada: tiene control total sobre el nodo, sin segundo factor de autenticación y sin fecha de caducidad. La pestaña de permisos está vacía, no hay grupos y solo existen los roles predefinidos. Las cuentas de los invitados (por ejemplo `adminlab`) son independientes de las del panel de Proxmox.

### Reparto de recursos

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Anfitrión físico | 4 hilos | 8 GB (unos 5 GB libres para el anfitrión) | VDI dinámico de hasta 80 GB | Margen para el sistema anfitrión y VirtualBox |
| Nodo Proxmox (VM) | 2 vCPU | 3 GB | 80 GiB virtuales (VDI) | Gestionar el nodo con los invitados en marcha |
| srv-aso (901) | 1 núcleo | 1024 MB | 8 GiB (local-lvm) | Servicios ASO |
| cli-linux (902) | 1 núcleo | 512 MB | 8 GiB (local-lvm) | Cliente de pruebas |
| Plantilla (900), ISO, copias y margen | Sin CPU en uso | Sin RAM en uso | 8 GiB (local-lvm); local: ~24 GiB libres | Plantilla base y destino de copias |

## Comandos usados

```bash
hostnamectl   
ip -br addr    
pveversion df -h
nano /etc/network/interfaces
ifreload
```

## Evidencias

    Captura del panel Proxmox.
    Captura de red y almacenamiento.
    Salida de:

hostnamectl   
ip -br addr    
pveversion df -h  



[CAPTURA DE LOS COMANDOS](https://private-user-images.githubusercontent.com/265017921/700687226-8f18f28a-8b67-436c-a03c-8eb8c1b43cb6.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTQzMDA4OTgsIm5iZiI6MTc5NDMwMDU5OCwicGF0aCI6Ii8yNjUwMTc5MjEvNzAwNjg3MjI2LThmMThmMjhhLThiNjctNDM2Yy1hMDNjLThlYjhjMWI0M2NiNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMTEwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTExMFQwODQ5NThaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04NGI3ZTkxZDE5MDBmZTJkMzJmNzgwYzE1NGUwZTExMjJlY2MyM2Y0MTI1NTE1YWUxY2ViODFkOTJjNzAwN2E2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.bb_dMDbaLqsjoFKscoq78HygCwu41XzHbEwXnpwei1A)

[evidencias](../evidencias)

## Conclusion

Hemos instalado proxmox correctamente con la configuracion de red que habiamos organizado previamente

[Volver al indice](../README.md)
