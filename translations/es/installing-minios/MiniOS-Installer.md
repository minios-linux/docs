---
updated: 2026-11-30
program_commits:
    minios-installer: bec06adcd0fd717d1184edaf6995b68ed1ee6d4f
---

# Instalador de MiniOS

El Instalador de MiniOS es un asistente GTK y backend de línea de comandos para desplegar un sistema desde una sesión en vivo de MiniOS en ejecución. Escribir o copiar MiniOS en un medio extraíble ya es un método de instalación; el Instalador de MiniOS es la herramienta de despliegue gestionado que se utiliza cuando se requiere un diseño de destino controlado, configuración de persistencia u opción de conversión nativa.

## Antes de comenzar

Una selección incorrecta de destino o particionado puede destruir datos. Haz una copia de seguridad de los archivos importantes, desconecta los discos que no sean necesarios e identifica el destino por ruta de dispositivo, modelo y capacidad. La confirmación final es el último punto en el que se puede cancelar la instalación de forma segura.

El disco que contiene el sistema en vivo de MiniOS en ejecución se excluye de la selección de destino. Para orientación general sobre la capacidad, consulta la [Guía de compatibilidad de hardware](/getting-started/Hardware-Compatibility).

## Modos de instalación

**Modo en vivo** copia los módulos MiniOS comprimidos seleccionados y los recursos de arranque. El resultado permanece MiniOS: mantiene el diseño modular del sistema en vivo, la configuración de arranque MiniOS, los flujos de trabajo de gestión MiniOS y la persistencia de sesión opcional.

**Modo nativo** crea un escritorio Debian convencional a partir de la imagen MiniOS seleccionada. Expande los módulos elegidos en un sistema de archivos raíz escribible, mantiene el entorno de escritorio y las aplicaciones seleccionadas, elimina el entorno en vivo MiniOS y las utilidades específicas de live, instala los paquetes Debian necesarios, genera un initramfs convencional e instala el gestor de arranque. El instalador detecta el soporte nativo desde la imagen arrancada. Si faltan los metadatos requeridos del kernel y el contrato de arquitectura EFI, el modo de compatibilidad solo permite la instalación en modo live.

::: warning El modo nativo cambia la gestión del sistema
El sistema instalado mantiene la experiencia de escritorio MiniOS habitual —su apariencia, entorno de escritorio seleccionado y aplicaciones comunes—, pero ya no utiliza la arquitectura en vivo MiniOS. Durante la conversión, el instalador elimina los `minios-*` paquetes y otras utilidades específicas de live, ya que las sesiones, `.sb` módulos, la gestión modular del kernel y la configuración de arranque en vivo dejan de ser aplicables. Tras reiniciar, mantén el sistema como un escritorio Debian convencional con APT, paquetes de kernel Debian, el initramfs normal y el gestor de arranque instalado. Consulta [Acerca de MiniOS](/getting-started/About-MiniOS).
:::

Este despliegue es diferente de una escritura directa de ISO, una configuración multiboot con archivo ISO de Ventoy o una instalación en vivo basada en archivos. Consulta [Métodos de instalación](/installing-minios/Installation-Methods) para conocer la diferencia.

## Iniciar el instalador gráfico

Abre el Instalador de MiniOS desde el **MiniOS** menú de aplicaciones. También puedes iniciarlo desde una terminal y solicitar autorización de administrador si es necesario:

```bash
minios-installer
```

El asistente recopila la configuración de modo de instalación, seguridad, ubicación, red cableada, teclado, cuenta, módulo, almacenamiento y arranque. Revisa la geometría exacta de las particiones y el resumen de operaciones antes de aceptar la confirmación final, que es irreversible.

## Opciones de ubicación e inicio

El instalador gráfico ofrece estas opciones de ubicación cuando el destino es compatible:

- Borrar todo crea una nueva tabla de particiones y destruye todos los datos del disco de destino.
- Usar espacio libre aprovecha el espacio sin asignar adecuado sin reducir un sistema de archivos existente.
- En el modo Live, **Instalar Live en /minios en una partición existente** conserva la partición y su etiqueta. Esta opción admite ext2, ext3, ext4, FAT32 o NTFS compatible. En ext2 y FAT32, `/minios` no debe existir ya. En ext3/ext4, la sustitución requiere compatibilidad con el intercambio atómico de directorios; NTFS debe estar limpio y permitir escritura. Al confirmar la sustitución, se reemplaza el **árbol completo**, incluidas las sesiones guardadas y los módulos personalizados. Haz una copia de seguridad antes.
- La opción Instalar junto a reduce el tamaño de una partición final ext2, ext3, ext4 o NTFS compatible y desmontada. Se rechazan las estructuras sucias, montadas, anidadas, ambiguas o que no sean seguras por otros motivos. Es posible que el instalador solicite permiso antes de descargar las herramientas del sistema de archivos que falten.
- El particionado manual solo está disponible para conversiones nativas desde la interfaz gráfica y en discos directos compatibles. Los cambios se preparan, pero no se aplican hasta la confirmación final.

Las estructuras de inicio automáticas son BIOS/MBR, UEFI/MBR y UEFI/GPT. UEFI funciona con estructuras GPT o MBR primarias. BIOS es compatible con MBR primario, pero no con GPT. Las estructuras MBR extendidas o lógicas no se conservan.

Para **Borrar todo** en el modo Live, **Automático** selecciona MBR incluso si el instalador se ejecuta con UEFI. Los destinos Live con MBR conservan los archivos EFI e instalan un cargador de arranque BIOS, por lo que admiten ambos modos de firmware. Los discos de 2 TiB o más requieren elegir explícitamente **UEFI/GPT**; los destinos Live con GPT solo admiten UEFI. La opción nativa Borrar todo sigue una política distinta, que depende del firmware. Las instalaciones en espacio libre y junto a otro sistema conservan la tabla de particiones existente.

El modo manual permite crear, eliminar, formatear y reutilizar particiones; reducir un sistema de archivos compatible desde su extremo final; asignar puntos de montaje, una partición del sistema EFI y espacio de intercambio; y deshacer o restablecer los cambios preparados. No admite LVM, RAID, sistemas de archivos raíz LUKS nativos, almacenamiento asignado o anidado, bcache, ZFS ni la edición de subvolúmenes Btrfs. El cifrado LUKS2 de una sesión Live persistente no cifra un sistema de archivos raíz nativo.

## Sistemas de archivos

- Los esquemas en vivo pueden usar ext2, ext4, Btrfs, FAT32 o NTFS cuando las herramientas necesarias están instaladas.
- El sistema de archivos raíz creado por la conversión nativa puede usar ext2, ext4 o Btrfs. Ext4 es el valor predeterminado de uso general.
- Los sistemas de archivos ext3 existentes pueden reutilizarse o reducirse donde sea compatible, pero ext3 no se ofrece para formateo nuevo.
- FAT32 está limitado a archivos menores de 4 GiB y solo está disponible para esquemas en vivo.
- NTFS solo está disponible para esquemas en vivo, aunque una partición NTFS elegible puede reducirse para instalar junto a otra.

El espacio requerido incluye los datos de los módulos seleccionados, recursos de arranque, persistencia solicitada y una reserva del 25 por ciento del sistema de archivos. El espacio EFI y swap nativo se calculan por separado.

## Configuración y seguridad

El instalador puede configurar el idioma, zona horaria, teclado, nombre de usuario, contraseñas, grupos de usuarios, nombre del host, servicios, menú de arranque y selección de módulos. Al seleccionar una capa superior del sistema, se incluyen automáticamente las capas inferiores requeridas. Los módulos personalizados de `minios/modules/` se seleccionan de forma independiente, incluso si sus nombres de archivo se parecen a los de módulos del sistema o del kernel.

Los perfiles de seguridad son `convenient`, `balanced` y `strict`. El modo Live utiliza por defecto `convenient`; la conversión nativa comienza desde `balanced`. Los controles de SSH y XRDP son independientes del perfil seleccionado. Revisa los servicios de acceso remoto antes de la primera conexión de red. Tras la conversión nativa, la configuración de seguridad posterior sigue el flujo habitual de administración de sistemas Debian.

La configuración de red abarca el nombre del host y DHCP por cable o IPv4 estática. El instalador no crea ni modifica perfiles Wi-Fi. La conversión nativa y algunas operaciones en paralelo pueden requerir acceso a la red, con tu consentimiento, para obtener paquetes de GRUB, EFI, initramfs, `os-prober`, o de redimensionamiento de sistemas de archivos antes de realizar cambios en el disco.

## Persistencia de sesiones en vivo

La persistencia solo se aplica a las instalaciones en vivo. Si está disponible `minios-session` , el Instalador de MiniOS puede crear y activar una sesión numerada real directamente en el destino antes de que finalice la instalación. **La opción «Configurar automáticamente en el primer arranque»** omite este paso; MiniOS puede crear el almacenamiento de sesión más adelante mediante su lógica habitual de persistencia durante el arranque.

El instalador ofrece estos sistemas de almacenamiento cuando el sistema en ejecución y el destino son compatibles:

- `native` almacena los cambios de la sesión en vivo directamente en el directorio de sesión de un sistema de archivos de destino compatible con POSIX. A pesar de su nombre, es un **sistema de persistencia en vivo** y no está relacionado con la instalación nativa. No se ofrece para FAT32 ni NTFS.
- DynFileFS crea un almacenamiento ext4 ampliable basado en archivos con formato 600. El tamaño seleccionado es el máximo lógico, no el espacio reservado por adelantado. El tamaño predeterminado es de 4000 MiB.
- DynBlk crea un sistema de archivos ext4 en un dispositivo de bloques ligero proporcionado por el controlador del kernel DynBlk. Los datos de sesión se almacenan en archivos `volumeNNN.db` segmentados que se asignan según se necesitan, por lo que el tamaño seleccionado es un máximo lógico y no el espacio en disco preasignado. El instalador establece 16384 MiB como tamaño predeterminado para las nuevas sesiones DynBlk. Para las sesiones DynBlk sin cifrar, el instalador puede seleccionar un códec de compresión compatible tanto con el sistema en ejecución como con el initrd copiado en el destino.
- VMDK usa el controlador DynBlk para crear almacenamiento VMDK disperso estándar dividido en varios archivos (`volume.vmdk` y `volume-sNNN.vmdk`). Tiene el mismo modelo de asignación bajo demanda y el mismo tamaño predeterminado de 16384 MiB que DynBlk, pero no permite la compresión del sistema de almacenamiento.
- Raw crea una imagen ext4 de tamaño fijo y reserva de inmediato la capacidad seleccionada. El tamaño predeterminado es de 4000 MiB.

LUKS2 es una capa de cifrado independiente que puede envolver el almacenamiento de sesión Raw, DynFileFS, DynBlk o VMDK. El instalador solicita la frase de contraseña confirmada solo al crear la sesión y la envía a `minios-session` mediante la entrada estándar; no la incluye en los argumentos de la línea de comandos, los registros ni la configuración persistente. Después, se necesitará la frase de contraseña para desbloquear la sesión cifrada durante el arranque. LUKS2 solo se ofrece si el entorno en ejecución y el initrd copiado en el destino admiten opciones compatibles. La compresión DynBlk se desactiva al seleccionar LUKS2.

El almacenamiento de sesión DynBlk y VMDK no está disponible mientras el arranque seguro UEFI esté habilitado, ya que el módulo externo del kernel DynBlk que utilizan estos sistemas de almacenamiento no está firmado por MiniOS. En FAT32, los contenedores Raw están limitados a 4000 MiB. El almacenamiento DynFileFS, DynBlk y VMDK dividido no depende de que un solo archivo supere el límite de 4 GiB de FAT32, aunque siguen aplicándose los límites propios del sistema de almacenamiento y del espacio libre.

Como el instalador crea y activa la sesión seleccionada en el destino, no depende de `perchmode` ni de `perchsize` para crear ese almacenamiento durante el primer arranque. Esos parámetros de arranque siguen describiendo la creación y selección de persistencia mediante initrd, fuera del proceso del instalador que crea la sesión de antemano. Consulta [Gestión de sesiones](/using-minios/Sessions-and-Persistence), [Persistencia del initrd](/reference/boot-process/Persistence-Internals) y [Parámetros de arranque](/reference/Boot-Parameters).

<a id="command-line-deployment"></a>

## Instalación desde la línea de comandos

`minios-deploy` está pensada para la automatización, las pruebas y la recuperación. El particionado manual y la configuración interactiva de redes cableadas solo están disponibles en la interfaz gráfica.

Muestra los discos reconocidos como aptos para la instalación:

```bash
minios-deploy list-disks
```

Para instalar un directorio Live, usa `--placement directory --data-partuuid UUID` con `plan` y `install`. Indica el **PARTUUID** de la partición de destino, no su UUID del sistema de archivos. El instalador configura por sí mismo la selección de inicio y requiere compatibilidad con `bootuuid-v1` en cada initrd que copie. Si la imagen de origen no ofrece esa compatibilidad, usa una imagen más reciente. Añade `--replace-directory` solo si quieres sustituir un `/minios` existente en un sistema de archivos que admita la sustitución.

Sustituye `/dev/sdb` en cada ejemplo por el disco de destino verificado. Primero, muestra un plan que no realice cambios:

```bash
minios-deploy plan /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000
```

Previsualiza los comandos de instalación correspondientes sin escribir en el disco:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --dry-run
```

Ejecuta la instalación real solo después de comprobar el plan, la identidad del destino y el resultado de la ejecución de prueba. `--yes` autoriza cambios destructivos:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --yes
```

Si quieres convertir deliberadamente una instalación nativa en el espacio libre existente, usa las mismas opciones de almacenamiento para planificar e instalar:

```bash
minios-deploy plan /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto
sudo minios-deploy install /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto --security-profile balanced \
  --download-packages --yes
```

Es posible que la conversión nativa no aparezca en la ayuda de la CLI si la imagen no incluye compatibilidad con la instalación nativa. La CLI también acepta opciones de configuración para cuentas, idioma y región, zona horaria, teclado, nombre de host, servicios y una `config.conf` base. Comprueba las opciones exactas que ofrece la imagen en ejecución:

```bash
minios-deploy install --help
man minios-deploy
```

Evita `--password` y `--root-password` en entornos compartidos, ya que los argumentos de línea de comandos en texto sin cifrar pueden quedar expuestos en el historial del shell y en la lista de procesos. En su lugar, usa el instalador gráfico o un flujo de configuración protegido.
