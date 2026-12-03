# 03-instalacion-proxmox

## Objetivo

Instalar Proxmox dentro de una máquina virtual de VirtualBox en el equipo de clase y dejarlo con la red que diseñé en la fase 2, para poder entrar al panel web desde el navegador.

## Procedimiento

Lo hice en clase el 27/10/2026.

1. Abrí VirtualBox y apunté la versión: 7.2.4.
2. Usé la ISO de Proxmox VE 9.2.
3. Creé la máquina `pve-rubio`: Debian de 64 bits, 8192 MB de RAM, 4 procesadores y un disco VDI de 80 GB. El PC tiene 8 hilos y 16 GB de RAM, así que me sobran recursos para LliureX y VirtualBox.
4. Le puse dos adaptadores de red: el 1 en NAT, para salir a Internet, y el 2 en solo anfitrión (`vboxnet0`), para entrar al panel desde mi PC.
5. Con la máquina apagada hice los ajustes que pidió el profesor. En Procesador marqué PAE/NX y Nested VT-x/AMD-V, en Aceleración dejé KVM y marqué Nested Paging, y en Almacenamiento puse el controlador SATA de tipo virtio-scsi.
6. Monté la ISO y seguí el instalador: disco `/dev/sda` de 80 GB con ext4, país Spain, zona horaria Europe/Madrid y teclado `es`. En la red usé `nic0`, con el hostname `pve-drubio.local`, la IP `10.0.2.15/24`, el gateway `10.0.2.2` y el DNS `8.8.8.8`.
7. Al terminar quité la ISO y reinicié. La contraseña de root la guardé fuera del repositorio.
8. El instalador solo configura una tarjeta, así que `vmbr1` la añadí a mano en `/etc/network/interfaces`, con `nic1` y la IP `192.168.56.10/24`.
9. Entré desde mi PC a `https://192.168.56.10:8006` con el usuario `root`.
10. Comprobé que KVM está disponible dentro de Proxmox.

## Comandos usados

    # Añadir vmbr1 al final de /etc/network/interfaces
    nano /etc/network/interfaces

    # Lo que escribí
    iface nic1 inet manual

    auto vmbr1
    iface vmbr1 inet static
            address 192.168.56.10/24
            bridge-ports nic1
            bridge-stp off
            bridge-fd 0

    # Aplicar el cambio de red
    systemctl restart networking

    # Comprobaciones de la fase
    hostnamectl
    ip -br addr
    pveversion
    df -h

    # Comprobar KVM
    grep -c vmx /proc/cpuinfo
    ls -l /dev/kvm

## Evidencias

### VirtualBox

![Resumen de la VM](../evidencias/capturas-o-salidas/s04-vbox-resumen.png)

Resumen de la máquina `pve-rubio` con sus recursos y los dos adaptadores de red.

![Procesador](../evidencias/capturas-o-salidas/s04-vbox-procesador.png)

Procesador: 4 CPUs con PAE/NX y Nested VT-x/AMD-V marcados.

![Aceleración](../evidencias/capturas-o-salidas/s04-vbox-aceleracion.png)

Aceleración: interfaz KVM y Nested Paging marcado.

![Almacenamiento de la VM](../evidencias/capturas-o-salidas/s04-vbox-almacenamiento.png)

El disco `pve-rubio.vdi` en el controlador SATA de tipo virtio-scsi. La unidad IDE está vacía porque ya quité la ISO.

### Instalador

![Red del instalador](../evidencias/capturas-o-salidas/s04-instalador-red.png)

Pantalla de red del instalador con la interfaz, el hostname, la IP, el gateway y el DNS.

![Disco del instalador](../evidencias/capturas-o-salidas/s04-instalador-disco.png)

Opciones del disco: ext4 y 80 GB.

![Resumen del instalador](../evidencias/capturas-o-salidas/s04-instalador-resumen.png)

Resumen antes de instalar.

![Usuario y correo del instalador](../evidencias/capturas-o-salidas/s04-instalador-usuario.png)

Contraseña de root (tapada) y un correo inventado.

### Red del nodo

![Archivo interfaces](../evidencias/capturas-o-salidas/s04-interfaces.png)

`/etc/network/interfaces` con `vmbr0` (`10.0.2.15/24`, gateway `10.0.2.2`) y `vmbr1` (`192.168.56.10/24`).

![Red en el panel](../evidencias/capturas-o-salidas/s04-red.png)

Nodo → Sistema → Red: `nic0`, `nic1`, `vmbr0` y `vmbr1`, igual que en mi diseño de la fase 2.

### Panel y almacenamiento

![Panel de Proxmox](../evidencias/capturas-o-salidas/s04-panel.png)

Panel de Proxmox VE 9.2.2 abierto desde mi PC, con el nodo `pve-drubio` en línea.

![Almacenamientos](../evidencias/capturas-o-salidas/s04-almacenamiento.png)

Almacenamientos: `local` (directorio, para ISO, copias y plantillas) y `local-lvm` (LVM-Thin, para discos de máquinas).

![local-lvm](../evidencias/capturas-o-salidas/s04-local-lvm.png)

Detalle de `local-lvm`: activo, LVM-Thin y 32,14 GB libres.

![Discos](../evidencias/capturas-o-salidas/s04-discos.png)

Nodo → Discos: un solo disco, `/dev/sda`, con las particiones BIOS boot, EFI y LVM.

### Comprobaciones

![Comprobaciones](../evidencias/capturas-o-salidas/s04-comprobaciones.png)

Salida de `hostnamectl`, `ip -br addr`, `pveversion` y `df -h`. He tapado Machine ID, Boot ID, Product UUID y Hardware Serial. El nodo es `pve-drubio`, con Debian 13 y Proxmox VE 9.2.2, y los dos bridges están UP con sus IPs.

![Comprobación de KVM](../evidencias/capturas-o-salidas/s04-nesting.png)

`grep -c vmx` da 8 (4 vCPU con 2 líneas cada una) y existe `/dev/kvm`, así que la virtualización anidada funciona.

## Incidencias

- **vmbr1 mal escrita.** Puse la IP como `192.168.65.10` sin el `/24` y escribí `bride` en vez de `bridge`, y `vmbr1` no cogía IP. Lo corregí y reinicié la red con `systemctl restart networking`.
- **Nombre del nodo.** La máquina de VirtualBox se llama `pve-rubio`, pero el nodo se quedó como `pve-drubio`. Tengo que igualarlo en el diseño de red de la fase 2.
- **Pendiente.** Arrancar una máquina KVM de verdad dentro de Proxmox. Si no fuera posible, usaría LXC, validándolo antes con el profesor.

## Conclusion

Proxmox VE 9.2.2 está instalado en VirtualBox y entro al panel desde mi PC en `https://192.168.56.10:8006`. La red es la del diseño, con `vmbr0` para salir a Internet y `vmbr1` para el laboratorio, y la virtualización anidada llega a la máquina.

## Fase 4: Configuración base del nodo

De esta fase hago los puntos 1 y 2: revisar dónde se guarda cada cosa y comprobar que la red coincide con mi diseño.

### 1. Dónde se guardará cada cosa

#### Discos del nodo

Desde la consola del nodo miré el disco y cómo está repartido:

    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
    findmnt /
    pvesm status
    df -h

![Discos y almacenamientos](../evidencias/capturas-o-salidas/s05-discos.png)

Proxmox ve un solo disco, `sda`, de 80 GB, que es el VDI `pve-rubio.vdi` de VirtualBox. El sistema está en `/dev/mapper/pve-root`. `local-lvm` no sale en `df -h` porque no se monta como una carpeta.

Como instalé con LVM, también saqué los volúmenes:

    pvs
    vgs
    lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent

![Volúmenes LVM](../evidencias/capturas-o-salidas/s05-lvm.png)

| Dispositivo | Tamaño | Particiones o volúmenes | Uso | VDI |
|---|---|---|---|---|
| `sda` | 80 GB | `sda1` BIOS boot, `sda2` EFI, `sda3` LVM (79,5 GB) | Disco donde está Proxmox | `pve-rubio.vdi` |
| `pve-root` | 29,9 GB | Volumen ext4 montado en `/` | Sistema, `local` y `copias-pi` | `pve-rubio.vdi` |
| `pve-swap` | 7,8 GB | Volumen de swap | Swap | `pve-rubio.vdi` |
| `pve-data` | 29,9 GB | Thin pool (Data 0 %, Meta 1,58 %) | `local-lvm`, discos de las máquinas | `pve-rubio.vdi` |
| Sin asignar | 9,88 GB | Libre en el grupo `pve` | Nada por ahora | `pve-rubio.vdi` |

#### Almacenamientos

Los revisé en Centro de datos → Almacenamiento y en el resumen de cada uno.

![Almacenamientos](../evidencias/capturas-o-salidas/s05-copias-pi.png)

![Resumen de local](../evidencias/capturas-o-salidas/s05-local.png)

![Resumen de local-lvm](../evidencias/capturas-o-salidas/s04-local-lvm.png)

| Almacenamiento | Backend | Ruta o pool | Disco que lo sostiene | Contenido | Espacio disponible |
|---|---|---|---|---|---|
| `local` | Directorio | `/var/lib/vz` | `pve-root` | Respaldo, Importar, Imagen ISO, Plantilla de contenedor | Unos 24 GB |
| `local-lvm` | LVM-Thin | Pool `data` del grupo `pve` | `pve-data` | Imagen de disco, Contenedor | 29,9 GB |
| `copias-pi` | Directorio | `/var/lib/pi-backups` | `pve-root` | Respaldo | Unos 24 GB |

Aunque haya tres almacenamientos, están todos en el mismo disco.

Abrí la opción de subir una ISO en `local` (sin subir nada):

![Subir ISO en local](../evidencias/capturas-o-salidas/s05-iso-subir.png)

En `local-lvm` esa opción no aparece. Un pool LVM-thin no es una carpeta con archivos, es donde se crean los discos de las máquinas, así que una ISO, que es un archivo, tiene que ir en un almacenamiento de tipo directorio como `local`.

#### Destino de las copias

Creé una carpeta para las copias y la añadí como almacenamiento `copias-pi`, solo para respaldos, en mi nodo y sin compartir:

    mkdir -p /var/lib/pi-backups
    findmnt -T /var/lib/pi-backups
    df -h /var/lib/pi-backups
    pvesm add dir copias-pi --path /var/lib/pi-backups --content backup --nodes pve-drubio --shared 0
    pvesm status

![Creación de copias-pi](../evidencias/capturas-o-salidas/s05-copias-pi-consola.png)

`pvesm status` lo da como `active`. Las copias de verdad se harán en la fase 9.

#### Espacio del anfitrión

También miré el espacio real en el PC de clase:

![Espacio del PC](../evidencias/capturas-o-salidas/s05-anfitrion.png)

![Disco de la VM en VirtualBox](../evidencias/capturas-o-salidas/s05-vbox-disco.png)

El disco del PC tiene 198 GB y le quedan 71 GB libres. El VDI `pve-rubio.vdi` puede llegar a 80 GB pero ahora ocupa 4,33 GB. Si llegara a llenarse necesitaría unos 76 GB más, y el PC solo tiene 71 libres (además comparte el disco con las máquinas de otras asignaturas), así que tengo que vigilarlo.

Las copias van al mismo disco que todo lo demás: si el disco del PC falla, pierdo el laboratorio y las copias a la vez.

### 2. Interfaces y diseño

#### Interfaces y rutas

    ip -br addr
    ip route

![ip -br addr e ip route](../evidencias/capturas-o-salidas/s05-red-consola.png)

![Red en el panel](../evidencias/capturas-o-salidas/s04-red.png)

Relacioné cada interfaz con su adaptador de VirtualBox por la MAC:

![Adaptador 1](../evidencias/capturas-o-salidas/s05-vbox-adaptador1.png)

![Adaptador 2](../evidencias/capturas-o-salidas/s05-vbox-adaptador2.png)

| Interfaz | IP | Gateway | Adaptador de VirtualBox | MAC | Función |
|---|---|---|---|---|---|
| `nic0` | — | — | Adaptador 1 (NAT) | `08:00:27:ED:C9:C2` | Puerto de `vmbr0` |
| `nic1` | — | — | Adaptador 2 (solo anfitrión `vboxnet0`) | `08:00:27:99:3F:0E` | Puerto de `vmbr1` |
| `vmbr0` | `10.0.2.15/24` | `10.0.2.2` | NAT | — | Salida a Internet |
| `vmbr1` | `192.168.56.10/24` | — | Solo anfitrión | — | Gestión y red del laboratorio |

Coincide con el diseño de la fase 2. Solo hay una ruta por defecto, por `vmbr0` hacia `10.0.2.2`. La dirección de gestión es `192.168.56.10`, desde donde abro el panel en `https://192.168.56.10:8006` con el navegador del PC.

En el adaptador 2 cambié el modo promiscuo a "Permitir todo", que hace falta para que las máquinas de dentro de Proxmox se comuniquen por esa red.

#### Resolución de nombres

    cat /etc/resolv.conf
    getent hosts deb.debian.org

![DNS](../evidencias/capturas-o-salidas/s05-dns.png)

El DNS es `8.8.8.8` y el nodo resuelve `deb.debian.org`.

#### Repositorio de paquetes

Al hacer `apt update` los repositorios enterprise de Proxmox daban error porque son de pago:

    Err:11 https://enterprise.proxmox.com/debian/ceph-squid trixie InRelease
      401  Unauthorized
    Err:12 https://enterprise.proxmox.com/debian/pve trixie InRelease
      401  Unauthorized

En pve-drubio → Actualizaciones → Repositorios desactivé los dos enterprise (`pve` y `ceph-squid`) y añadí el `pve-no-subscription`:

![Repositorios](../evidencias/capturas-o-salidas/s05-repositorios.png)

Después `apt update` ya descarga de Debian y de `download.proxmox.com` sin errores:

![apt update sin errores](../evidencias/capturas-o-salidas/s05-apt-update.png)

El aviso amarillo del panel solo dice que el repositorio no-subscription no es para producción.

### 3. Quién puede administrar el nodo

#### Cuentas y permisos

Primero miré qué cuentas había en Centro de datos → Permisos → Usuarios y en Permisos, y lo comprobé desde la consola:

    pveum user list
    pveum group list
    pveum acl list
    pve-firewall status

![Usuarios](../evidencias/capturas-o-salidas/s06-usuarios.png)

![Permisos](../evidencias/capturas-o-salidas/s06-permisos.png)

![Cuentas en consola](../evidencias/capturas-o-salidas/s06-cuentas-consola.png)

Solo estaba `root@pam`, que es el root del Debian sobre el que va Proxmox. No hay grupos ni permisos asignados, porque root lo puede hacer todo sin necesitar ninguno. No es una cuenta limitada.

#### Prueba de una cuenta limitada

Para ver cómo funcionan los permisos creé una cuenta que solo puede mirar el estado del nodo.

1. Creé la cuenta `alumno-lectura` en el dominio `pve`, sin grupo y sin permisos.

![Crear usuario](../evidencias/capturas-o-salidas/s06-usuario-crear.png)

2. Entré con ella en una ventana privada. Podía iniciar sesión, pero no veía el resumen del nodo.

![Sin permisos](../evidencias/capturas-o-salidas/s06-lectura-sin-permiso.png)

3. Creé el rol `AulaLectura` solo con `Sys.Audit`, que sirve para mirar pero no para cambiar nada.

![Crear rol](../evidencias/capturas-o-salidas/s06-rol.png)

4. Le di ese rol a la cuenta solo sobre mi nodo (`/nodes/pve-drubio`), sin propagar. Al volver a entrar ya veía el resumen del nodo.

![Permiso asignado](../evidencias/capturas-o-salidas/s06-permiso-asignado.png)

![Con permisos](../evidencias/capturas-o-salidas/s06-lectura-con-permiso.png)

5. Con esa cuenta abrí dos direcciones de la API del nodo en el navegador: `status`, que necesita `Sys.Audit`, y `syslog`, que necesita `Sys.Syslog`.

![status permitido](../evidencias/capturas-o-salidas/s06-api-status.png)

![syslog denegado](../evidencias/capturas-o-salidas/s06-api-syslog.png)

6. Quité el permiso y volví a abrir `status`.

![status sin permiso](../evidencias/capturas-o-salidas/s06-api-sin-permiso.png)

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| `alumno-lectura@pve`, sin permisos | Iniciar sesión | Permitido, sin acceso al estado del nodo | Entra, pero en el nodo solo ve Buscar, Historial de tareas y Suscripción |
| Con `AulaLectura` en el nodo | Consultar `status` | Permitido | Devuelve los datos del nodo: memoria, CPU, kernel y versión |
| Con `AulaLectura` en el nodo | Consultar `syslog` | Denegado, HTTP 403 | 403, `Permission check failed (/nodes/pve-drubio, Sys.Syslog)`: el rol no tiene ese permiso |
| Tras quitar el permiso | Consultar `status` | Denegado, HTTP 403 | 403, `Permission check failed (/nodes/pve-drubio, Sys.Audit)`: la cuenta sigue existiendo, pero ya no puede mirar el nodo |

#### Cómo queda

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesito |
|---|---|---|---|---|
| `root@pam` | Panel de Proxmox y consola | Administración completa | Todo el nodo | Instalar, configurar y recuperar el nodo |
| `alumno-lectura@pve` | Panel de Proxmox | Ninguno ahora (tuvo `AulaLectura`, solo `Sys.Audit`) | Tuvo `/nodes/pve-drubio` | Prueba de acceso limitado |

La cuenta `alumno-lectura@pve` y el rol `AulaLectura` siguen creados pero sin ningún permiso, así que esa cuenta no puede hacer nada en el nodo. Los dejo por si se vuelven a usar. Las contraseñas no salen en las capturas ni en el repositorio.

#### Firewall y aislamiento

`pve-firewall status` da `disabled/running`: el servicio está en marcha pero el firewall de Proxmox no está activado, así que no filtra nada. No es obligatorio en la práctica. El laboratorio queda aislado por la propia red: el panel solo se abre desde mi PC por la red solo anfitrión, y por el NAT de VirtualBox el nodo puede salir a Internet, pero desde fuera no se puede entrar.

### 4. Reparto de recursos

Partí del reparto del inventario y lo ajusté con lo que medí ya con Proxmox instalado.

En el PC de clase, con la VM de Proxmox encendida:

    nproc
    free -h

![Recursos del PC](../evidencias/capturas-o-salidas/s07-recursos-pc.png)

En el nodo, sin ninguna máquina encendida:

    nproc
    free -h
    pvesm status

![Recursos del nodo](../evidencias/capturas-o-salidas/s07-recursos-nodo.png)

El PC tiene 8 hilos y 15 GiB de RAM, y con Proxmox encendido le quedan 6,9 GiB disponibles. El nodo tiene 4 vCPU y 7,8 GiB, y sin máquinas Proxmox solo gasta 1,5 GiB. En disco, `local-lvm` tiene 29,9 GiB libres para los discos de las máquinas, y `local` y `copias-pi` comparten 23,6 GiB libres porque están en el mismo sitio. La swap no la cuento como RAM.

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | 4 vCPU, compartidas con las máquinas | 2 GB reservados | Sistema en `local` (23,6 GiB libres) | Sin máquinas gasta 1,5 GiB, así que con 2 GB el panel y la consola van bien aunque estén las dos máquinas encendidas |
| srv-aso | 2 vCPU | 2 GB | 10 GB en `local-lvm` | Es el servidor del servicio y el que más va a trabajar |
| cli-linux | 1 vCPU | 1 GB | 8 GB en `local-lvm` | Solo sirve para probar el servicio desde fuera |
| Plantillas, ISO, copias y margen | No aplica | Unos 2,8 GB libres | Plantilla de 8 GB en `local-lvm`, ISO y copias en `local` y `copias-pi` | Margen para crear la plantilla, clonar y hacer copias en las siguientes fases |
| PC de clase (anfitrión) | 4 hilos | 6,9 GiB disponibles | 71 GB libres | Que LliureX, VirtualBox y el navegador no se queden sin recursos |

Comprobación de que cabe:

- RAM del nodo: 2 + 2 + 1 = 5 GB de 7,8 GiB, y quedan unos 2,8 GB de margen.
- Disco en `local-lvm`: 10 + 8 + 8 de la plantilla = 26 GB de 29,9 GiB. Como es LVM-thin, cada disco solo ocupa lo que se usa de verdad, así que el margen real será mayor.
- CPU: 2 + 1 = 3 vCPU de las 4 del nodo. Las vCPU se comparten, así que el nodo puede seguir funcionando aunque trabajen las dos máquinas.

No gasto todos los recursos: la idea es poder administrar el nodo mientras srv-aso y cli-linux están funcionando.

### Conclusión de la fase 4

El panel se abre desde el PC, la red es la del diseño, el nodo resuelve nombres y descarga del repositorio, y los almacenamientos están listos, con `copias-pi` para las copias. Solo administro con `root@pam`, y he probado con una cuenta limitada cómo funcionan los permisos. El reparto de recursos deja margen al nodo y al PC para seguir con la plantilla. Lo que tengo que vigilar es el disco del PC, porque el de la VM puede crecer hasta 80 GB y quedan 71 libres.

[Volver al indice](../README.md)
