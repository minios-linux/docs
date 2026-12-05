---
updated: 2026-12-04
---

# Parámetros de arranque

## Cómo usar los parámetros de arranque

Edita la línea de comandos del kernel en el menú de arranque para modificar un único arranque. Separa los parámetros con espacios. Después del inicio, `cat /proc/cmdline` muestra lo que ha pasado el cargador de arranque.

La misma línea controla varias etapas. El **initramfs** detecta el sistema, selecciona los módulos y habilita la persistencia. **`minios-boot`** aplica las políticas de almacenamiento iniciales una vez montado el sistema de archivos raíz live. **`live-config`** configura el sistema en ejecución, incluidas las cuentas y la red cableada. Por ejemplo, `ip=` indica al initramfs que use la red para *cargar MiniOS*; usa `network-method=` para configurar Ethernet *después de que se haya cargado MiniOS*. Añadir `from=` o `perchdir=` en `LIVE_CONFIG_CMDLINE` es demasiado tarde para cambiar el origen del arranque o la sesión.

### Syslinux

- Pulsa <kbd>Esc</kbd> durante la secuencia de arranque de MiniOS para acceder al menú de arranque.
- Pulsa <kbd>Tab</kbd> para editar las opciones de arranque.
- Introduce los parámetros y pulsa <kbd>Enter</kbd> para iniciar.

### GRUB

- Pulsa <kbd>E</kbd> en el menú de GRUB.
- Edita los parámetros de arranque al final de la línea de comandos.
- Pulsa <kbd>F10</kbd> para arrancar con la nueva configuración.

## Parámetros de arranque

La columna de aplicación distingue los parámetros que normalmente se aceptan en cada arranque de los ajustes de cuenta destinados a la configuración inicial. Con la persistencia, los componentes de live-config normalmente se ejecutan una sola vez; consulta [live-config](/reference/configuration/live-config).

Esta tabla es una referencia rápida. La precedencia de las fuentes y las `from=` aceptadas se definen en [Detección del sistema en Initrd](/reference/boot-process/System-Discovery), el filtrado de módulos en [Carga de módulos en Initrd](/reference/boot-process/Module-Loading), la selección de persistencia en [Persistencia en Initrd](/reference/boot-process/Persistence-Internals) y las combinaciones admitidas en [Modos de arranque](/using-minios/Boot-Modes).

### Arranque en vivo, origen y persistencia

| Parámetro | Aplicación | Descripción | Ejemplo |
|---|---|---|---|
| `boot=live` | Arranque en vivo | Conserve este parámetro en las entradas de arranque personalizadas de MiniOS. El módulo MiniOS de Dracut lo usa para seleccionar la raíz del sistema en vivo, y `live-config` lo usa para habilitar la configuración en vivo. No solicita persistencia. | `boot=live` |
| `from` | En cada arranque | Carga los datos de MiniOS desde un directorio, una ruta de dispositivo compatible o una ISO. No analiza UUID, PARTUUID ni identificadores de dispositivo by-id. Una **`http://` únicamente** URL tiene prioridad sobre `ip=` e inicia el [arranque por red](/reference/boot-process/Network-Boot) mediante httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Detección local sin `from=` ni conexión de red | Indica el UUID del sistema de archivos del dispositivo de arranque preferido. MiniOS lo resuelve con `blkid -U`, probando primero una asignación Ventoy activa, luego el dispositivo preferido y, por último, los candidatos habituales. No es una ruta de UUID `from=`. | `bootuuid=1234-ABCD` |
| `load` | En cada arranque | Conserva los `.sb` candidatos cuya ruta coincide con una expresión regular extendida sin anclaje; las comas se convierten en alternativas y un rango numérico ascendente completo se expande de forma especial. También filtra `toram=trim`. Puede excluir módulos esenciales o del kernel y hacer que el sistema no pueda arrancar. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | En cada arranque | Excluye los candidatos cuya ruta coincide con una expresión regular extendida sin anclaje, incluso de `toram=trim`; se aplica después de `load` y puede excluir módulos esenciales o del kernel. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | En cada arranque | Establece la extensión del paquete. Valor predeterminado: `sb`. La coordinación del kernel sigue usando nombres literales `.sb`, por lo que una extensión personalizada no puede coordinar el módulo `01-kernel`. | `bext=mymod` |
| `timing` | En cada arranque | Activa la salida de tiempos de inicio. | `timing` |
| `union` | En cada arranque | Selecciona el sistema de archivos de unión. | `union=aufs`<br>`union=overlayfs` |
| `ip` | En cada arranque | Dirección estática para la descarga temprana por red. Formato: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (puerto HTTP PXE predeterminado: **7529**). Una `from=http://...` tiene prioridad sobre `ip=` y usa sus campos de direccionamiento; de lo contrario, cualquier valor no vacío de `ip=` fuerza la descarga de datos PXE y omite los medios locales. Esto no configura NetworkManager para la sesión. Consulte [Arranque por red](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | En cada arranque | Tamaño de la caché httpfs en MiB para el arranque de red mediante ISO HTTP (`from=http://…`). Consulta [Arranque de red](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | En cada arranque | Abre un shell de depuración al final de la fase initramfs. | `rd.break` |
| `perchdir` | En cada arranque | Selecciona una sesión de persistencia numerada o una acción. `resume` abre la sesión compatible predeterminada; `setup` permite elegir interactivamente el backend de almacenamiento y, a continuación, crea una nueva sesión numerada; `new` crea una sesión nueva directamente con la configuración solicitada o predeterminada de `perchmode`, cifrado, compresión y tamaño; `ask` ofrece las sesiones guardadas y entra automáticamente en la configuración si no hay ninguna. Si no existe el selector numérico indicado, se puede usar el valor predeterminado de los metadatos; no se reserva ni se crea ese número. Un dispositivo/ruta o un formulario `askdisk` selecciona otra ubicación de persistencia. Usa un sufijo separado por dos puntos para indicar una ruta personalizada. Si no se especifica ningún parámetro de persistencia, MiniOS se inicia sin persistencia. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | En cada arranque | Tamaño lógico del contenedor para `dynfilefs`, `dynblk`, `vmdk` y `raw`; no se aplica a `native` ni a `squashfs`. Un número sin unidades o un valor `M`/`MB` se asigna en MiB; `G`/`GB` y `T`/`TB` se convierten en 1000 y 1.000.000 MiB. Si no se especifica un tamaño, las sesiones DynFileFS, DynBlk creadas por initrd y las sesiones VMDK usan hasta 16 GiB, y reducen ese valor predeterminado si queda menos espacio disponible después de `perchreserve`; se siguen aplicando los límites de capacidad del backend. DynBlk consulta el límite del backend instalado mediante `dynblk limits --format dynblk` (o `--format vmdk` para VMDK); no existe un límite máximo independiente de 512 GiB. DynFileFS y DynBlk asignan el espacio de datos según se necesita. Las solicitudes Raw están limitadas a 1.000.000 MiB y al espacio disponible después de `perchreserve`; Raw está limitado a 4000 MiB en FAT32, esté cifrado o no. Los contenedores Raw nuevos tienen un tamaño predeterminado de 4000 MiB. El Gestor de sesiones de MiniOS establece 4000 MiB como tamaño predeterminado para los contenedores DynFileFS creados manualmente y 16 GiB para DynBlk/VMDK. Consulta [Persistencia initrd](/reference/boot-process/Persistence-Internals) para obtener información sobre el comportamiento de memoria y almacenamiento de los backends. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | En cada arranque | Margen de asignación y umbral de advertencia de poco espacio, en MiB. Se resta al dimensionar o ampliar contenedores, pero no es una cuota en tiempo de ejecución ni impide que las escrituras posteriores llenen el dispositivo. Valor predeterminado: 256; máximo: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | En cada arranque | Modo de almacenamiento de persistencia.<br>`native` (predeterminado): un directorio en un sistema de archivos POSIX con permisos de escritura.<br>`dynfilefs`: un contenedor FUSE ampliable que usa el formato 600, incluso en FAT32, NTFS o exFAT.<br>`dynblk`: un dispositivo de bloques del kernel independiente en formato 1, respaldado por archivos `volumeNNN.db` ligeros; el número real de `/dev/dynblkN` se asigna dinámicamente y pueden coexistir varios volúmenes.<br>`vmdk`: archivos `volume.vmdk` / `volume-sNNN.vmdk` dispersos estándar expuestos por el controlador DynBlk; sin compresión. Requiere la capacidad initrd versionada.`vmdk-session-v1` del initrd.<br>`raw`: una imagen ext4 de tamaño fijo.<br>`squashfs`: una instantánea comprimida que se descomprime en una capa superior respaldada por RAM. La configuración del initrd solo crea los metadatos de la generación cero; el sistema en ejecución crea la primera instantánea cuando se necesita o al apagarse. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Solo al crear | Capa de cifrado opcional para una sesión `raw`, `dynfilefs`, `dynblk`, o `vmdk` nueva. `perchencrypt=luks` requiere la capacidad de initramfs con versión. Las sesiones existentes obtienen el cifrado únicamente de `luks-layer-v1`; por tanto, este parámetro no las reinterpreta ni las convierte.`session_encryption[N]` | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Solo al crear | Selecciona la compresión del backend DynBlk para una sesión DynBlk recién creada: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, o `842`. El códec del kernel seleccionado debe estar disponible. Cuando `perchencrypt=luks` encapsula DynBlk, MiniOS fuerza la compresión DynBlk a `none`. VMDK no admite compresión: boot ignora los códecs que no sean`none` y muestra una advertencia. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | En cada arranque | Activa la ruta heredada para reanudar la persistencia. A diferencia de `perchdir=resume`, no crea automáticamente un reemplazo compatible cuando no hay una sesión predeterminada utilizable. | `perch` |
| `toram` | En cada arranque | Controla la copia de MiniOS **datos del sistema** a RAM. El valor `toram` sin opciones es `full`; `trim` copia la configuración necesaria y el conjunto de módulos seleccionado, y omite los datos de origen no relacionados. La copia de persistencia se controla por separado mediante `perchtoram`. Si se solicita persistencia y no se especifica `perchtoram`, cualquier modo `toram` activo establece la copia de persistencia en `trim`. Retira el medio solo después de confirmar que el origen original, los bucles, las asignaciones y cualquier almacén de persistencia necesario se hayan desconectado correctamente. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | En cada arranque con persistencia | `off` conserva el almacén original; `trim` copia la sesión seleccionada Raw, DynFileFS, DynBlk, VMDK o SquashFS; `full` copia todos los contenedores y snapshots compatibles, junto con sus metadatos correspondientes. Valor predeterminado: `trim` con el sistema `toram`, de lo contrario `off`. No solicita persistencia por sí solo. Los datos nativos no se copian: una solicitud nativa correcta de RAM inicia un contenedor vacío, excepto durante el restablecimiento, que desactiva la copia. Los cambios de RAM requieren guardar en el almacén original con permisos de escritura o como una sesión nueva. Se ignora con el backend Persistence Plugin seleccionado Ventoy. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Para la creación nativa en FAT32/NTFS/exFAT o si falla la comprobación de POSIX, initrd prefiere DynBlk cuando está disponible y Secure Boot lo permite; de lo contrario, usa DynFileFS. Esta alternativa no cambia el modo de almacenamiento de una sesión existente. Si se selecciona el backend Ventoy del complemento de persistencia, una solicitud de persistencia usa esa única imagen ext4 en lugar de sesiones numeradas; `perchdir` se ignoran las opciones de sesión. Consulta [Funcionamiento interno de la persistencia](/reference/boot-process/Persistence-Internals).

En un montaje normal, el helper DynFileFS actual convierte automáticamente el formato 400 o 500 a 600 en el mismo sitio si el tamaño de la división heredada es un número par de MiB. Si la división tiene un tamaño impar en MiB, se rechaza sin realizar cambios. Ningún parámetro de arranque permite seleccionar los formatos antiguos ni habilita la conversión.

### Consola, dispositivos y servicios

| Parámetro | Aplicación | Descripción | Ejemplo |
|---|---|---|---|
| `text` | En cada arranque | Inicia en modo de consola de texto. | `text` |
| `automount` | En cada arranque | Activa el montaje automático de dispositivos de almacenamiento. | `automount` |
| `noautomount` | Eventos de dispositivos tras el inicio | Hace que `minios-automount` ignore los eventos de dispositivos, incluso cuando `automount` también está presente. Esto no desactiva todos los montajes: initramfs busca por separado el texto `automount` (también presente en `noautomount`) al generar `/etc/fstab`. | `noautomount` |
| `debug` | En cada arranque | Activa diagnósticos adicionales durante el inicio. | `debug` |
| `nozram` | En cada arranque | Desactiva el espacio de intercambio zram. | `nozram` |
| `zramsize` | En cada arranque | Establece el tamaño del espacio de intercambio zram en MiB. Si se omite, lo calcula a partir de MiniOS total de RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | En cada arranque | Selecciona `lzo`, `lzo-rle`, `lz4`, `lz4hc`, o `zstd`; la disponibilidad depende del kernel en ejecución. Si se omite, se mantiene el valor predeterminado del kernel. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | En cada arranque | Establece el destino predeterminado de systemd. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | En cada arranque | Activa los servicios de systemd especificados durante el arranque. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | En cada arranque | Desactiva los servicios de systemd especificados durante el arranque. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | En cada arranque | Desactiva los cambios automáticos de resolución de pantalla en máquinas virtuales. La resolución predeterminada de XFCE es 1280x800. | `novirtres` |
| `virtres` | En cada arranque | Establece la resolución de pantalla de XFCE en máquinas virtuales. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Configuración activa después de ensamblar la raíz

Estas opciones las utilizan `live-config`. La tabla usa nombres abreviados; la referencia de [configuración activa](/reference/configuration/live-config) proporciona las `live-config.`formas correspondientes, las variables de configuración y las condiciones específicas de cada componente. Volver a pasar una opción no necesariamente vuelve a ejecutar un componente que ya se haya completado en una sesión persistente.

| Parámetro | Aplicación | Descripción | Ejemplo |
|---|---|---|---|
| `components` | En cada arranque | Ejecuta únicamente los componentes de configuración activa indicados, en el orden de los componentes. | `components=hostname,user-setup,sudo` |
| `nocomponents` | En cada arranque | Ejecuta todos los componentes de configuración activa excepto los indicados. | `nocomponents=anacron,apport` |
| `hostname` | En cada arranque | Establece el nombre de host del sistema. | `hostname=minios` |
| `username` | Configuración inicial | Establece el nombre de usuario creado para el inicio de sesión automático. | `username=live` |
| `user-default-groups` | Configuración inicial | Establece los grupos predeterminados del usuario creado. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Configuración inicial | Establece el nombre completo del usuario creado. | `user-fullname="MiniOS Live User"` |
| `root-password` | Configuración inicial | Establece la contraseña de root en texto sin formato. | `root-password=toor` |
| `root-password-crypted` | Configuración inicial | Establece la contraseña de root como hash crypt. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Configuración inicial | Establece la contraseña del usuario en texto sin formato. | `user-password=live` |
| `user-password-crypted` | Configuración inicial | Establece la contraseña del usuario como hash crypt. | `user-password-crypted=$y$j9T$...` |
| `locales` | En cada arranque | Establece una o varias configuraciones regionales del sistema. | `locales=en_US.UTF-8` |
| `timezone` | En cada arranque | Establece la zona horaria del sistema. | `timezone=Europe/Berlin` |
| `keyboard-model` | En cada arranque | Establece el modelo de teclado. | `keyboard-model=pc105` |
| `keyboard-layouts` | En cada arranque | Establece las distribuciones de teclado separadas por comas. | `keyboard-layouts=us,de` |
| `keyboard-variants` | En cada arranque | Establece las variantes de teclado separadas por comas que corresponden a las distribuciones. | `keyboard-variants=,dvorak` |
| `keyboard-options` | En cada arranque | Establece las opciones del teclado. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Configuración inicial | Impide que live-config conceda privilegios de sudo y PolicyKit. | `noroot` |
| `noautologin` | En cada arranque | Impide que live-config configure el inicio de sesión automático en la consola y en el entorno gráfico; no elimina la configuración persistente existente. | `noautologin` |
| `nottyautologin` | En cada arranque | Impide configurar el inicio de sesión automático en la consola; no elimina la configuración persistente existente. | `nottyautologin` |
| `nox11autologin` | En cada arranque | Impide configurar el inicio de sesión automático en el entorno gráfico; no elimina la configuración persistente existente. | `nox11autologin` |
| `xorg-driver` | En cada arranque | Selecciona un controlador de Xorg en lugar de detectarlo automáticamente. | `xorg-driver=nouveau` |
| `xorg-resolution` | En cada arranque | Establece la resolución de Xorg en lugar de detectarla automáticamente. | `xorg-resolution=1920x1080` |
| `module-mode` | Cada inicio | Selecciona `simple` o `merged` [integración de módulos](/reference/configuration/live-config#module-integration-and-package-state). El `merged` modo también actualiza los usuarios y las cachés. | `module-mode=merged` |
| `link-user-dirs` | En cada arranque | Enlaza los directorios de usuario gestionados con el medio MiniOS con permisos de escritura. Es incompatible con `bind-user-dirs` y no está disponible con ningún modo de `toram` ni mientras la sesión de persistencia activa esté cifrada con LUKS. El cifrado activo se determina a partir de la sesión en ejecución, no de la solicitud de creación de `perchencrypt`. | `link-user-dirs` |
| `bind-user-dirs` | En cada arranque | Monta mediante bind los directorios de usuario gestionados desde el medio MiniOS con permisos de escritura. Tiene las mismas restricciones de `toram` y de cifrado de la sesión activa que `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | En cada arranque | Establece la ubicación relativa al medio que usan `link-user-dirs` o `bind-user-dirs`. Valor predeterminado: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | En cada arranque | Obtiene y ejecuta hooks del sistema de archivos, del medio live o de URL compatibles con wget. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Consideraciones de seguridad

La línea de comandos del kernel es texto sin formato y normalmente está visible en la configuración del gestor de arranque, `/proc/cmdline`, y en los diagnósticos. No incluyas secretos reutilizables en `root-password=` ni en `user-password=`. Es preferible usar los parámetros correspondientes de `*-crypted` parámetros, pero trata como confidenciales los hashes de contraseñas expuestos.

Los hooks se ejecutan como código privilegiado durante el arranque. Un `http://` hook no ofrece cifrado del transporte ni autenticación del servidor, por lo que cualquiera que pueda alterar la ruta de red puede sustituirlo. Usa solo contenido y mecanismos de entrega de confianza; no uses un hook HTTP sin autenticar para un inicio que requiera seguridad.

Consulta `man 7 bootparam` para obtener información general sobre los parámetros del kernel de Linux.

Para obtener información detallada sobre los parámetros de live-config, consulta [live-config](/reference/configuration/live-config).

Para cargar MiniOS a través de la red (PXE e ISO HTTP), consulta [Arranque por red](/reference/boot-process/Network-Boot).

## Parámetros de caché de sesión persistente y registro

| Parámetro | Aplicación | Descripción | Ejemplo |
|---|---|---|---|
| `log-storage` o `live-config.log-storage` | Cada inicio con persistencia validada | `persistent` (predeterminado) o `volatile`. En modo volátil, journald utiliza hasta 32 MiB y el `/var/log` utiliza un tmpfs de 32 MiB. Los diagnósticos de arranque se conservan por separado; con persistencia duradera permanecen en el almacenamiento. Un sistema de archivos de registro RAM lleno no se desborda hacia el dispositivo USB. | `log-storage=volatile` |
| `apt-cache` o `live-config.apt-cache` | Cada inicio con persistencia validada | `persistent` (predeterminado) o `volatile` para `/var/cache/apt/archives`. El tmpfs es de 256 MiB si hay al menos 1 GiB disponible, o de 512 MiB si hay al menos 2 GiB. Si el swap no es zRAM, se desactiva; las descargas grandes pueden agotarlo. Las listas de repositorios y el estado de dpkg permanecen en la capa de sesión. | `apt-cache=volatile` |
| `browser-cache` o `live-config.browser-cache` | Cada inicio con persistencia validada | `persistent` (predeterminado) o `volatile`. Con al menos 1 GiB disponible y sin swap que no sea zRAM, los directorios de caché del navegador estándar del usuario en vivo utilizan un tmpfs compartido de 512 MiB. Una política gestionada de Firefox desactiva el almacenamiento en disco cuando no existe otro archivo de políticas. Los perfiles y otras cachés no relacionadas permanecen en la capa de sesión. | `browser-cache=volatile` |

Los tres parámetros de política de almacenamiento son interpretados por `minios-boot` antes del sistema de inicio normal, **no** por el selector de persistencia temprana. No habilitan `perch`. Requieren activación exitosa en almacenamiento duradero o una sesión RAM escribible con información protegida de `ram-origin`; no hacen que los cambios de RAM sean duraderos sin guardar. Un initrd compatible anuncia `perch-storage-v1` en `/run/initramfs/etc/minios-initramfs-storage`. Configurator y `config.conf` ofrecen las mismas opciones; consulte [Rendimiento](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) para conocer los límites, la precedencia y advertencias sobre la instalación del navegador.
