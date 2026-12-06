---
updated: 2026-11-30
---

# Detección del sistema

Esta página explica qué cambian `from`, `bootuuid`, `ip`, `cache`, `bext`, `toram`, y `toram=full`los parámetros de arranque. Está dirigida a entradas de arranque personalizadas, al arranque por red y a la resolución de problemas. La mayoría de los usuarios pueden seleccionar una entrada normal en el menú de arranque sin configurar estos parámetros manualmente.

Una vez que el cargador de arranque carga el kernel y el initramfs, este último debe localizar el árbol de datos MiniOS que proporciona los `.sb` módulos del sistema. Esto ocurre antes de que estén activos la pila de red normal del espacio de usuario, el escritorio y la sesión persistente.

## En términos sencillos

MiniOS necesita encontrar el directorio que contiene sus módulos de sistema. Normalmente, busca en las unidades conectadas un directorio `minios/`. El parámetro `from=` le indica un directorio o ISO diferente. Los parámetros de red reemplazan esta búsqueda local por una descarga HTTP de un ISO o PXE.

Encontrar una unidad no garantiza que el conjunto de módulos esté completo, y encontrar los archivos de sistema no habilita la persistencia. Son pasos de inicio separados.

## Explicación de los parámetros

| Parámetro | Qué indica MiniOS | Uso habitual |
|---|---|---|
| `from=PATH` | Busca MiniOS en un directorio o ISO específico, en lugar de aceptar la primera fuente local que coincida. | Arrancar desde un ISO almacenado en un disco o usar un directorio no estándar. |
| `from=askdisk` | Abrir un selector interactivo para elegir la partición que contiene MiniOS. | Hay varias unidades conectadas que contienen posibles fuentes. |
| `from=http://...` | Montar un ISO desde un servidor HTTP sin cifrar. | Arranque controlado por red en el que el sistema en ejecución puede seguir dependiendo del servidor. |
| `bootuuid=UUID` | Dar preferencia al dispositivo con este UUID del sistema de archivos durante la detección local automática. Se ignora si se especifica `from=` explícitamente o se usa la red. | Dar preferencia al dispositivo de arranque si varias unidades contienen MiniOS. |
| `ip=...` | Usar la configuración estática de red anticipada. Si no se especifica un `from=`, se selecciona la descarga de datos PXE y se omiten las unidades locales. | Implementación mediante PXE o direccionamiento estático para un ISO HTTP. |
| `cache=MB` | Asignar una caché httpfs para un ISO HTTP. Esto no garantiza que se descargue el ISO completo. | Reducir las lecturas repetidas desde una fuente HTTP. |
| `bext=EXTENSION` | Buscar nombres de archivo de módulos con otra extensión en lugar de `.sb`. | Solo para imágenes especializadas; no convierte módulos. |
| `toram` o `toram=full` | Copiar los datos del sistema detectados de MiniOS, incluidas las entradas ocultas del nivel superior, pero sin incluir `changes/`, en RAM e intentar desconectar la fuente. La copia de la sesión usa `perchtoram` por separado. La forma sin argumentos significa `full`. | Operación RAM en una máquina con suficiente memoria. |

Si el arranque local desde USB se detiene antes de que aparezca el escritorio, elimina primero los valores personalizados de `from=` y `ip=`. Un valor no vacío accidental de `ip=` impide detectar las unidades locales, mientras que un valor incorrecto de `from=` puede hacer que MiniOS busque una ruta que no existe.

## Precedencia de fuentes

La selección de fuente tiene una precedencia fija:

1. Un valor literal `from=http://...` selecciona un ISO HTTP.
2. De lo contrario, cualquier valor `ip=` no vacío selecciona descarga PXE.
3. Si no, `from=askdisk` o `from=askdisk:...` abre el selector de disco.
4. Si no, el initramfs escanea los dispositivos de bloque locales.

Las dos rutas de red no recurren a medios locales. Tras un intento de ISO HTTP o PXE, el descubrimiento devuelve ese resultado de red en vez de probar discos; un resultado inutilizable o incompleto falla la validación o la configuración posterior.

Este orden tiene dos consecuencias importantes:

- `from=http://...` tiene prioridad sobre `ip=`. El parámetro opcional `ip=` luego proporciona direccionamiento estático para la conexión ISO HTTP.
- Un `ip=` no vacío tiene prioridad sobre cualquier valor local de `from=`, incluyendo dispositivo, directorio, ruta de ISO o `askdisk`. No uses `ip=` solo para configurar la red de un sistema arrancado localmente.

## Detección local

Si no se usa una fuente HTTP ni una `ip=` no vacía, MiniOS realiza 45 pasadas de detección, aproximadamente una por segundo. En cada pasada actualiza los nodos de dispositivo y obtiene candidatos de dispositivos de bloque de `blkid`. Normalmente, si existe `/dev/mapper/ventoy`, se prueba primero esa asignación ISO; los candidatos restantes se ordenan por nombre de dispositivo y se eliminan los duplicados. Se conserva la primera fuente MiniOS válida. Este orden evita confundir los módulos de reemplazo de la partición de datos Ventoy con la fuente ISO principal.

Cuando no se usa ni `from=` explícita ni la red, `bootuuid=UUID` es una sugerencia opcional de UUID del sistema de archivos. MiniOS la resuelve con `blkid -U`. Una `/dev/mapper/ventoy` activa sigue teniendo prioridad, seguida del dispositivo UUID preferido y, después, de los candidatos habituales. Así, la ISO se mantiene como fuente principal cuando su partición subyacente contiene paquetes de reemplazo. Si aún no se encuentra el UUID, la detección espera hasta tres intentos iniciales antes de continuar con el análisis habitual; una asignación Ventoy activa suprime esta demora. La sugerencia no exige que el dispositivo preferido contenga una fuente válida ni impide recurrir a otros candidatos.

Si `from=` está vacío, MiniOS comprueba el directorio `minios` en cada sistema de archivos candidato. Al menos el nombre de un paquete debe coincidir con `*.sb` directamente en ese directorio (`bext=` cambia la extensión). Se omiten las unidades que solo contienen `minios/modules/50-extra.sb`; los complementos se tienen en cuenta [durante la carga de módulos](/reference/boot-process/Module-Loading), una vez seleccionada la fuente del sistema. Encontrar un paquete en el nivel superior no demuestra que el conjunto esté completo ni que permita arrancar el sistema.

Cada candidato se monta inicialmente como de solo lectura. Cuando cumple los requisitos, MiniOS intenta habilitar la escritura en ese montaje de datos seleccionado, pero no poder hacerlo no invalida una fuente que, por lo demás, sea válida.

### Formatos locales de `from=`

Una ruta relativa ordinaria o que parece absoluta se interpreta dentro de cada sistema de archivos candidato. Las barras iniciales se normalizan al construir la ruta, así que ambas buscan el mismo directorio:

```text
from=minios
from=/minios
```

Si la ruta solicitada es un archivo regular en un sistema de archivos candidato, MiniOS lo trata como un ISO, lo monta en modo solo lectura y prueba el directorio `minios` dentro del ISO:

```text
from=/images/minios.iso
```

Las rutas calificadas por dispositivo solo admiten estos formatos:

```text
from=/dev/sdb1/minios
from=/dev/sr0/minios
from=/dev/disk/by-label/MINIOS/minios
```

`/dev/<name>/path` admite un nombre de dispositivo simple seguido de una ruta. El formato de etiqueta debe ser exactamente `/dev/disk/by-label/LABEL/path`; la etiqueta se resuelve con `blkid` y luego la ruta restante se prueba en ese sistema de archivos.

No hay un analizador correspondiente para rutas UUID, PARTUUID o by-id. Formatos como los siguientes no son compatibles:

```text
from=/dev/disk/by-uuid/UUID/minios
from=/dev/disk/by-partuuid/PARTUUID/minios
from=/dev/disk/by-id/ID/minios
```

### Selección interactiva

Usa `askdisk` para seleccionar una partición y luego probar una ruta en ella:

```text
from=askdisk
from=askdisk:custom:dir
```

El primer formato prueba `minios` en la partición seleccionada. En el segundo formato, los dos puntos se convierten en separadores de ruta, así que `askdisk:custom:dir` prueba `custom/dir`.
La sintaxis con barra como `from=askdisk/custom/dir` también abre el selector pero pierde silenciosamente la ruta personalizada y prueba `minios`; no la uses.

La lista de dispositivos mostrada se actualiza mientras el selector está abierto y excluye sistemas de archivos swap. La selección aún realiza la prueba normal de presencia de módulos; elegir solo una partición no es suficiente.

## ISO HTTP

Una fuente ISO HTTP tiene este formato:

```text
from=http://server.example/path/minios.iso
```

Solo se reconoce HTTP simple. HTTPS y otros esquemas de URL no son compatibles.
El initramfs detecta la primera interfaz de red no loopback, levanta la red y monta el ISO remoto mediante `httpfs2`. La selección de interfaz no verifica enlace, conectividad ni si esa interfaz es la utilizable en un sistema con varias NIC.

Cuando `ip=` está ausente, el arranque ISO HTTP solicita DHCP con `udhcpc`. Cuando `ip=` está presente, usa los campos estáticos esperados por el analizador PXE:

```text
ip=<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]
```

Para el arranque ISO HTTP, la URL sigue determinando el servidor HTTP. Los campos estáticos configuran la dirección del cliente, máscara de red, puerta de enlace predeterminada y DNS temprano; el campo de puerto opcional pertenece a la descarga de archivos PXE y no reemplaza el puerto en la URL del ISO.

`cache=<MB>` habilita una caché httpfs del tamaño solicitado en `/tmp`. Es una caché, no una descarga completa garantizada. El sistema en ejecución sigue dependiendo del ISO remoto y la red a menos que una copia exitosa con RAM logre separar la fuente.

## Descarga de datos PXE

Cualquier valor `ip=` no vacío selecciona descarga de datos PXE, a menos que primero se haya seleccionado `from=http://...`. La sintaxis admitida es:

```text
ip=<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]
```

La máscara de red es notación IPv4 con puntos. El puerto HTTP opcional por defecto es `7529`.
No se admiten formatos genéricos de kernel o dracut como `ip=dhcp` y `ip=:::::eth0:dhcp`. La descarga de datos PXE no tiene forma DHCP en este analizador.

MiniOS configura la primera interfaz detectada que no sea loopback sin comprobar si tiene enlace activo. Primero solicita `PXEFILELIST` y los archivos MiniOS listados vía HTTP desde el servidor. TFTP es un recurso limitado de respaldo: solo se selecciona cuando la solicitud HTTP inicial de `PXEFILELIST` falla. No es conmutación general de interfaz, ni recurso local, ni recuperación ante cualquier fallo parcial de descarga HTTP.

## Copiar y desacoplar con `toram=full`

`toram=full` es importante para el proceso de descubrimiento, porque puede eliminar la dependencia continua del origen seleccionado. Tras descubrir el origen y cualquier árbol externo MiniOS, copia los datos del sistema en RAM y luego intenta desmontar el origen y mover la copia RAM a su lugar. Solo si el desmontaje y el traslado se completan correctamente se desacopla ese origen; también es necesario liberar los sistemas de archivos del host ISO y las asignaciones Ventoy.

Tras gestionar la copia RAM del sistema, `/run/initramfs/minios-data-path` registra la ruta absoluta del árbol de datos MiniOS activo. Puede tratarse de la ruta de preparación RAM si falla el traslado de la copia a su ubicación; esto no demuestra que el origen original se haya desacoplado.

Limitaciones importantes:

- No se comprueba antes de empezar si el RAM disponible tiene espacio suficiente para la copia.
- La copia completa del sistema incluye las entradas ocultas del nivel superior y omite `changes/` independientemente de si se solicitó la persistencia. El árbol externo MiniOS detectado se copia sobre el árbol de origen, incluidos los módulos de reemplazo.
- Los contenedores de sesión compatibles se copian por separado con `perchtoram=trim|full`; `perchtoram=off` conserva la dependencia del almacenamiento. Las sesiones nativas tienen otra limitación, descrita en [Modos de arranque](/using-minios/Boot-Modes).
- Los errores al copiar el sistema llevan a la ruta de inicialización fatal de initramfs. Si falla el desmontaje o el traslado, el origen original puede seguir montado mientras el arranque utiliza la ruta de preparación RAM. No des por sentado que `toram=full` hace que sea seguro retirar el dispositivo o perder la conexión de red; verifica que se haya desacoplado.

Consulta [Persistencia en initrd](/reference/boot-process/Persistence-Internals) antes de combinar `toram` con `perch` o `perchdir`.

## Fallos y diagnóstico

Si fallan las 45 pasadas locales, MiniOS entra en su ruta de error fatal y abre una shell de initramfs en lugar de iniciar el sistema live. Las rutas de red no realizan la búsqueda local de 45 pasadas ni recurren a medios locales; según el resultado parcial, pueden fallar la comprobación de datos o la configuración posterior. Salir de una shell fatal no repara la fuente faltante y puede que solo permita que la configuración posterior falle de forma menos clara.

Parámetros de diagnóstico útiles:

- `debug` habilita trazado de shell, diagnósticos adicionales y shells interactivos en varios puntos de control del initramfs. Sal de una shell de punto de control para continuar.
- `timing` imprime el tiempo transcurrido entre etapas del initramfs y un total final.
- `rd.break` solicita una shell de initramfs cerca de la entrega al root real; sal de ella para continuar el arranque.

En una shell, inspecciona `/proc/cmdline`, `/proc/net/dev`, `blkid`, los sistemas de archivos montados y `/var/log/livedbg`. Comienza con los valores exactos de `from=`, `ip=` y `bext=` que se muestran en `/proc/cmdline`.

## Documentación relacionada

- [Modos de arranque](/using-minios/Boot-Modes)
- [Carga de módulos](/reference/boot-process/Module-Loading)
- [Persistencia](/reference/boot-process/Persistence-Internals)
- [Arranque por red](/reference/boot-process/Network-Boot)
- [Parámetros de arranque](/reference/Boot-Parameters)
- [Solución de problemas](/maintenance-and-recovery/Troubleshooting)
