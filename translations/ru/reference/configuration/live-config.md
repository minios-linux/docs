---
updated: 2026-12-04
program_commits:
    minios-live-config: 05502c2dcd61bd0b302e9a3d98ad5386edb19a21
---

# live-config

**live-config** – компоненты системной конфигурации

**live-config** содержит компоненты, которые настраивают live-систему во время загрузки (на позднем этапе userspace).

Политика кэширования и журналирования для persistent-session определяется ранее с помощью `minios-boot`, после подготовки live root и его конфигурации, но до запуска обычных сервисов. Компонент `browser-cache` применяет монтирование для каждого пользователя после его создания. Для этих политик требуется успешная активация персистентности на долговременном хранилище или в виде записываемой сессии, скопированной с помощью RAM, с защищённой информацией об источнике, а также initrd с поддержкой `perch-storage-v1`. Сессии, скопированные с помощью RAM, остаются недолговечными до момента сохранения; см. [Производительность](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch).

Загрузка по сети в initramfs (`ip=`, PXE, `from=http://…`) — это отдельный слой LiveKit и **не** управляется live-config. Подробнее см. [Загрузка по сети](/reference/boot-process/Network-Boot).

**live-config** можно настроить с помощью параметров загрузки или файлов конфигурации, подготовленных initramfs во время выполнения. Фактическая командная строка ядра добавляется после значений, указанных в файлах, поэтому более поздние параметры загрузки имеют приоритет.`LIVE_CONFIG_CMDLINE`Компоненты, сохраняющие состояние в `/var/lib/live/config` обычно запускаются только один раз; синхронизирующие и stateless-компоненты могут запускаться при каждом вызове.

Если *live-build*(7) используется для сборки live-системы, то параметры live-config по умолчанию можно задать через опцию `--bootappend-live`; подробнее см. *lb_config*(1) в руководстве.

## Параметры загрузки (компоненты)

**live-config** активируется только если `boot=live` используется как параметр загрузки. По умолчанию запускаются все компоненты. Параметр `live-config.components` позволяет ограничить список запускаемых компонентов, а `live-config.nocomponents` может исключить отдельные компоненты. Если оба параметра указаны или любой из них задан несколько раз, приоритет имеет последнее вхождение.

- **live-config.components | components**: Запускаются все компоненты. Это поведение используется по умолчанию в live-образах.
- **live-config.components=COMPONENT1,COMPONENT2,...COMPONENTn | components=COMPONENT1,COMPONENT2,...COMPONENTn**: Запускаются только указанные компоненты. Компоненты выполняются в порядке, определённом их именами файлов в `/usr/lib/live/config`, независимо от порядка в этом списке.
- **live-config.nocomponents | nocomponents**: Не запускается ни один компонент.
- **live-config.nocomponents=COMPONENT1,COMPONENT2,...COMPONENTn | nocomponents=COMPONENT1,COMPONENT2,...COMPONENTn**: Запускаются все компоненты, кроме указанных.

## Параметры загрузки (опции)

Для конфигурации относительно носителя `medium` означает дерево файлов, выбранное при загрузке. Например, для `from=/systems/test`, поместите хуки в `/systems/test/config-hooks/`а файлы предварительной настройки — в `/systems/test/config-preseed/`. Копии `authorized_keys.<username>` на носителе также относятся к выбранному дереву.

- **live-config.debconf-preseed=filesystem|medium|URL1|URL2|...|URLn | debconf-preseed=medium|filesystem|URL1|URL2|...|URLn**: Загружает и применяет один или несколько файлов предварительной настройки debconf. Для URL используется `wget`; поддерживаются HTTP, FTP и `file://`. Ключевое слово `filesystem` раскрывает шаблоны файлов в `/usr/lib/live/config-preseed/`; `medium` раскрывает шаблоны файлов в `config-preseed/` в выбранном активном дереве. Для локальных файлов можно указать, например, пути `file:///run/initramfs/memory/data/minios/config-preseed/FILE` или `file:///PATH` в корневом каталоге активной системы. Элементы, разделённые вертикальной чертой, обрабатываются в указанном порядке; файлы, найденные по ключевому слову, — в порядке раскрытия шаблонов оболочкой.
- **live-config.hostname=HOSTNAME | hostname=HOSTNAME**: Позволяет задать имя хоста системы. По умолчанию используется `minios`.
- **live-config.network-method=dhcp|static|off | network-method=dhcp|static|off**: Выбирает политику для проводной сети. Если параметр не задан или задано `dhcp` — сохраняются настройки образа по умолчанию. `static` записывает конфигурацию для выбранной подсистемы; `off` отключает автоматическую настройку IPv4 для выбранного интерфейса.
- **live-config.network-interface=INTERFACE | network-interface=INTERFACE**: Выбирает проводной интерфейс. Если при `static` или `off` параметр не задан, интерфейс выбирается автоматически, если он единственный проводной интерфейс, отличный от loopback. Если подходящих интерфейсов нет или их несколько, необходимо указать значение явно.
- **live-config.network-address=IPV4 | network-address=IPV4**: Задаёт статический адрес IPv4.
- **live-config.network-prefix=PREFIX | network-prefix=PREFIX**: Задаёт длину префикса IPv4 от 0 до 32. По умолчанию для статической конфигурации используется `24`.
- **live-config.network-gateway=IPV4 | network-gateway=IPV4**: Задаёт необязательный шлюз IPv4.
- **live-config.network-dns=ADDRESS1,ADDRESS2 | network-dns=ADDRESS1,ADDRESS2**: Задаёт необязательные адреса DNS-серверов, разделённые запятыми.
- **live-config.network-backend=auto|nm|ifupdown | network-backend=auto|nm|ifupdown**: Выбирает сетевую подсистему. `auto` отдаёт предпочтение NetworkManager и при необходимости переключается на ifupdown. При принудительном выборе `ifupdown` интерфейс помечается как неуправляемый NetworkManager, если установлены обе подсистемы.
- **live-config.username=USERNAME | username=USERNAME**: Позволяет задать имя пользователя, создаваемого для автоматического входа в систему. Значение по умолчанию — `live`.
- **live-config.user-default-groups=GROUP1,GROUP2,...GROUPn | user-default-groups=GROUP1,GROUP2,...GROUPn**: Задает дополнительные группы для пользователя, создаваемого для автоматического входа в систему. Названия групп можно разделять запятыми или пробелами. Значение по умолчанию для MiniOS — `dialout cdrom floppy audio video plugdev users fuse plugdev netdev powerdev scanner bluetooth weston-launch kvm libvirt libvirt-qemu vboxusers lpadmin dip sambashare docker wireshark`.
- **live-config.user-fullname="USER FULLNAME" | user-fullname="USER FULLNAME"**: Позволяет задать полное имя пользователя, создаваемого для автоматического входа в систему. Значение по умолчанию для MiniOS — `MiniOS Live User`.
- **live-config.root-password=PASSWORD | root-password=PASSWORD**: Позволяет задать пароль root в открытом виде.
- **live-config.root-password-crypted=PASSWORD | root-password-crypted=PASSWORD**: Позволяет задать пароль root в зашифрованном виде.
- **live-config.user-password=PASSWORD | user-password=PASSWORD**: Позволяет задать пароль пользователя в открытом виде.
- **live-config.user-password-crypted=PASSWORD | user-password-crypted=PASSWORD**: Позволяет задать пароль пользователя в зашифрованном виде.
- **live-config.locales=LOCALE1,LOCALE2,...LOCALEn | locales=LOCALE1,LOCALE2,...LOCALEn**: Позволяет задать языковой стандарт системы, например `de_CH.UTF-8`. Значение по умолчанию — `en_US.UTF-8`. Если выбранный языковой стандарт еще не установлен в системе, он будет создан автоматически.
- **live-config.timezone=TIMEZONE | timezone=TIMEZONE**: Позволяет задать часовой пояс системы, например `Europe/Zurich`. Значение по умолчанию — `UTC`.
- **live-config.keyboard-model=KEYBOARD_MODEL | keyboard-model=KEYBOARD_MODEL**: Позволяет изменить модель клавиатуры. Значение по умолчанию не задано.
- **live-config.keyboard-layouts=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn | keyboard-layouts=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn**: Позволяет изменить раскладки клавиатуры. Если указано несколько раскладок, средства среды рабочего стола позволят переключаться между ними в X11. Значение по умолчанию не задано.
- **live-config.keyboard-variants=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn | keyboard-variants=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn**: Позволяет изменить варианты раскладки клавиатуры. Если указано несколько вариантов, их количество должно совпадать с количеством значений параметра keyboard-layouts: они будут сопоставлены по порядку. Допускаются пустые значения. Средства среды рабочего стола позволят переключаться между каждой парой раскладки и варианта в X11. Значение по умолчанию не задано.
- **live-config.keyboard-options=KEYBOARD_OPTIONS | keyboard-options=KEYBOARD_OPTIONS**: Позволяет изменить параметры клавиатуры. Значение по умолчанию не задано.
- **live-config.sysv-rc=SERVICE1,SERVICE2,...SERVICEn | sysv-rc=SERVICE1,SERVICE2,...SERVICEn**: Позволяет отключить службы sysv с помощью update-rc.d.
- **live-config.utc=yes|no | utc=yes|no**: Позволяет указать, считать ли, что аппаратные часы системы настроены на UTC. Значение по умолчанию — `yes`.
- **live-config.xorg-xsession-manager=X_SESSION_MANAGER | x-session-manager=X_SESSION_MANAGER**: Позволяет задать диспетчер сеансов X с помощью update-alternatives.
- **live-config.xorg-driver=XORG_DRIVER | xorg-driver=XORG_DRIVER**: Позволяет задать драйвер Xorg вместо его автоматического определения. Если в `/usr/share/live/config/xserver-xorg/*DRIVER*.ids` в работающей live-системе указан идентификатор PCI, для этих устройств принудительно используется драйвер *DRIVER*. Если заданы и параметр загрузки, и переопределение, приоритет имеет параметр загрузки.
- **live-config.xorg-resolution=XORG_RESOLUTION | xorg-resolution=XORG_RESOLUTION**: Позволяет задать разрешение Xorg вместо его автоматического определения, например 1024x768.
- **live-config.wlan-driver=WLAN_DRIVER | wlan-driver=WLAN_DRIVER**: Позволяет задать драйвер WLAN вместо его автоматического определения. Если в `/usr/share/live/config/broadcom-sta/*DRIVER*.ids` в работающей live-системе указан идентификатор PCI, для этих устройств принудительно используется драйвер *DRIVER*. Если заданы и параметр загрузки, и переопределение, приоритет имеет параметр загрузки.
- **live-config.module-mode=simple|merged | module-mode=simple|merged**: Выбирает режим [интеграции модулей](#module-integration-and-package-state) после сборки корневой файловой системы live-системы. Режим `merged` также обновляет сведения о пользователях и кэши.
- **live-config.link-user-dirs | link-user-dirs**: Создаёт ссылки на управляемые пользовательские каталоги, ведущие к настроенному пути на носителе данных MiniOS. Этот режим несовместим с режимом bind и недоступен в любом режиме `toram` или при шифровании активного сеанса с помощью LUKS.
- **live-config.bind-user-dirs | bind-user-dirs**: Подключает управляемые пользовательские каталоги из настроенного пути на носителе данных MiniOS с помощью bind-mount. Этот режим несовместим с режимом link и имеет те же ограничения для режима `toram` и шифрования активного сеанса.
- **live-config.user-dirs-path=PATH | user-dirs-path=PATH**: Задаёт путь относительно носителя, используемый режимами `link-user-dirs` и `bind-user-dirs`. По умолчанию используется путь `/minios/userdata`.
- **live-config.hooks=filesystem|medium|URL1|URL2|...|URLn | hooks=medium|filesystem|URL1|URL2|...|URLn**: Загружает и запускает произвольные файлы из временного файла в работающей live-системе. URL обрабатываются с помощью `wget` и могут использовать HTTP, FTP или `file://`; необходимые интерпретаторы и другие зависимости должны быть установлены заранее. Ключевое слово `filesystem` разворачивается в файлы в `/usr/lib/live/config-hooks/`; `medium` разворачивается в файлы в `config-hooks/` в выбранном live-дереве (в старых системах без авторитетного дерева также поддерживаются устаревшие пути на носителе и в ISO). Для явных локальных файлов можно указать `file:///run/initramfs/memory/data/minios/config-hooks/FILE` или `file:///PATH` в корне live-системы. Элементы, разделённые вертикальной чертой, выполняются в указанном порядке; файлы, найденные по ключевому слову, обрабатываются в порядке shell glob. Примеры устанавливаются в `/usr/share/doc/live-config/examples/hooks/`.

> **Предупреждение безопасности:** `live-config` выполняется с правами root. Хуки получают права на выполнение и запускаются от имени root; файлы preseed изменяют базу данных debconf системы с правами root. Протоколы HTTP и FTP без шифрования не обеспечивают аутентификацию загружаемого содержимого и его целостность. Предпочтительно использовать проверенные локальные файлы или доверенный аутентифицированный канал передачи с независимой проверкой целостности. Не используйте удалённые хуки или файлы preseed в недоверенных сетях.

### MiniOS ранние параметры хранения

Эти параметры считываются `minios-boot` до запуска обычных сервисов. Для их работы требуется успешная активация постоянного хранения или доступная для записи сессия RAM с защищённой `ram-origin` информацией. Они сами по себе не активируют постоянное хранение и не могут сделать изменения RAM постоянными без сохранения.

- **live-config.log-storage=persistent|volatile | log-storage=persistent|volatile**: `volatile` размещает журнал systemd и обычные `/var/log` файлы в ограниченном RAM; диагностические данные загрузки остаются на постоянном хранилище. По умолчанию: `persistent`.
- **live-config.apt-cache=persistent|volatile | apt-cache=persistent|volatile**: `volatile` сохраняет загруженные архивы APT в ограниченном tmpfs, если позволяют условия RAM и swap. Базы данных пакетов и списки репозиториев остаются постоянными. По умолчанию: `persistent`.
- **live-config.browser-cache=persistent|volatile | browser-cache=persistent|volatile**: `volatile` запрашивает нативные кэши браузера в RAM. `browser-cache`Компонент монтирует выбранные каталоги кэша пользователя live после создания учётной записи. По умолчанию: `persistent`.

<a id="module-integration-and-package-state"></a>

## Интеграция модулей и состояние пакетов

И `simple`, и `merged` поддерживают APT и могут использовать один из [форматов состояния пакетов на этапе сборки](/development/Building-MiniOS#configuration). Формат определяет, как `live-config` обрабатывает состояние dpkg перед запуском компонентов конфигурации:

- При использовании записей для каждого модуля в `var/lib/dpkg/status.d/`, оба режима объединяют записи загруженных модулей в обычный доступный для записи `/var/lib/dpkg/status`, учитывая изменения пакетов, внесённые в доступной для записи сессии.
- При использовании устаревших `var/lib/dpkg/status` снимков `simple` использует файл состояния, уже видимый в слоистой файловой системе. Режим `merged` объединяет записи о состоянии из загруженных модулей и согласует их с доступной для записи сессией.

Все модули с пакетами должны использовать один и тот же формат.

## Параметры загрузки (ярлыки)

Для некоторых типичных сценариев, где обычно требуется комбинировать несколько отдельных параметров, **live-config** предоставляет ярлыки. Это позволяет как получить полный контроль над всеми опциями, так и упростить настройку.

- **live-config.noroot | noroot**: Отключает установку пароля root и предоставление привилегий через MiniOS sudo и PolicyKit.
- **live-config.sudo-mode=passwordless|password|disabled | sudo-mode=passwordless|password|disabled**: Управляет настройкой sudo для live-пользователя. Значение по умолчанию и историческое поведение MiniOS при отсутствии параметра — `passwordless`. Режим `password` сохраняет доступ к sudo, но требует пароль live-пользователя. Режим `disabled` удаляет предоставление sudo через MiniOS и не добавляет live-пользователя в группу sudo при создании. Старый ярлык `noroot` переопределяет это и полностью отключает настройку root-привилегий.
- **live-config.polkit-mode=passwordless|password|disabled | polkit-mode=passwordless|password|disabled**: Управляет правилами удобства PolicyKit MiniOS. Значение по умолчанию и историческое поведение MiniOS при отсутствии параметра — `passwordless`. Режимы `password` и `disabled` удаляют это правило, и применяется обычная аутентификация PolicyKit дистрибутива. `disabled` не является жёсткой политикой запрета; используйте `noroot` если live-пользователь не должен получать административные права.
- **live-config.ssh-permit-root-login=true|false | ssh-permit-root-login=true|false**: Записывает политику OpenSSH `PermitRootLogin` при явном указании и установленном openssh-server.
- **live-config.ssh-password-authentication=true|false | ssh-password-authentication=true|false**: Записывает политику OpenSSH `PasswordAuthentication` при явном указании и установленном openssh-server.
- **live-config.xrdp-mode=relaxed|hardened|disabled | xrdp-mode=relaxed|hardened|disabled**: Управляет режимом XRDP при установленном xrdp. `relaxed` сохраняет исторические значения по умолчанию MiniOS. `hardened` ограничивает XRDP localhost, включает повышенные настройки безопасности и запрещает вход root через XRDP. `disabled` отключает и останавливает XRDP через `minios-svc` при наличии.
- **live-config.x11-mode=relaxed|hardened | x11-mode=relaxed|hardened**: Управляет режимом X11 MiniOS для удобства. `relaxed` сохраняет совместимость с прежними версиями. `hardened` удаляет разрешительный параметр `-ac` X-сервера и усиливает `Xwrapper.config` при наличии.
- **live-config.issue-password-hints=true|false | issue-password-hints=true|false**: Управляет тем, будет ли `/etc/issue` показывать стандартные подсказки пароля root/live MiniOS.
- **live-config.lockscreen-mode=relaxed|hardened | lockscreen-mode=relaxed|hardened**: Определяет, будет ли live-config ослаблять блокировку экрана. `relaxed` сохраняет удобство для live-сессии, как в прежних версиях. `hardened` не отключает блокировку в GNOME и включает блокировку xscreensaver, если файл присутствует.
- **live-config.noautologin | noautologin**: Запрещает live-config настраивать автологин в консоли и графической среде. Не удаляет автологин, уже настроенный в persistent-сессии.
- **live-config.nottyautologin | nottyautologin**: Запрещает live-config настраивать автологин в консоли, не затрагивая графическую среду. Существующая persistent-конфигурация не удаляется.
- **live-config.nox11autologin | nox11autologin**: Запрещает live-config настраивать автологин через display-manager, не затрагивая настройку TTY. Существующая persistent-конфигурация не удаляется.

## Параметры загрузки (специальные опции)

Для особых сценариев предусмотрены специальные параметры загрузки.

- **live-config.debug | debug**: Включает вывод отладки в live-config.

## Файлы конфигурации

**live-config** можно настроить (но не активировать) с помощью файлов конфигурации. Любой поддерживаемый параметр загрузки можно поместить в `LIVE_CONFIG_CMDLINE`, а большинство параметров можно также задать с помощью отдельных переменных. Для активации `boot=live` по-прежнему требуется параметр **live-config**.

**Примечание:** Если используются файлы конфигурации, все параметры загрузки следует поместить либо (предпочтительно) в переменную **LIVE_CONFIG_CMDLINE** либо задать с помощью отдельных переменных. При использовании отдельных переменных пользователь должен убедиться, что заданы все необходимые переменные для создания корректной конфигурации.

`live-config` сам подключает `/etc/live/config.conf` и затем `/etc/live/config.conf.d/*.conf` в порядке glob-шаблона оболочки. Поэтому более поздние фрагменты могут заменять значения из основного файла или предыдущих фрагментов. Отдельный второй слой конфигурации носителя не подключается.

На носителях MiniOS исходные файлы находятся в `minios/config.conf` и `minios/config.conf.d/*.conf`. Перед запуском `live-config` initramfs MiniOS синхронизирует их с файлами среды выполнения `/etc/live/` по времени изменения. Если исходный файл новее, он заменяет соответствующий файл среды выполнения; более новый файл среды выполнения копируется обратно, только если выбранный каталог данных MiniOS доступен для записи. При одинаковых временных метках копирование не выполняется; отсутствующие файлы добавляются, а файлы не удаляются. Эта синхронизация выполняется во время загрузки, а не постоянно. Полные правила синхронизации и приоритета параметров командной строки см. в разделе [Файл конфигурации](/reference/configuration/config.conf).

В качестве запасного варианта для реализаций initramfs, которые не подготовили файл среды выполнения, сценарии запуска systemd и SysV копируют `minios/config.conf` с обнаруженного носителя, только если `/etc/live/config.conf` отсутствует. Этот запасной вариант не копирует `config.conf.d` фрагменты. Стандартный актуальный initramfs LiveKit MiniOS выполняет синхронизацию ранее.

Файлы фрагментов должны соответствовать `*.conf`. Рекомендуются имена, например `vendor.conf` или `project.conf`; выбирайте имена в лексикографическом порядке осознанно, поскольку более поздние фрагменты переопределяют предыдущие.

Фактическое содержимое файлов конфигурации составляют одна или несколько следующих переменных.

- **LIVE_CONFIG_CMDLINE=PARAMETER1 PARAMETER2...PARAMETERn**: Эта переменная соответствует командной строке загрузчика.
- **LIVE_CONFIG_COMPONENTS=COMPONENT1,COMPONENT2,...COMPONENTn**: Эта переменная соответствует параметру `**live-config.components**=*COMPONENT1*,*COMPONENT2*,...*COMPONENTn*`.
- **LIVE\_CONFIG\_NOCOMPONENTS=COMPONENT1,COMPONENT2,...,COMPONENTn**: Эта переменная соответствует параметру `**live-config.nocomponents**=*COMPONENT1*,*COMPONENT2*,...*COMPONENTn*`.
- **LIVE_DEBCONF_PRESEED=filesystem|medium|URL1|URL2|...|URLn**: Эта переменная соответствует параметру `**live-config.debconf-preseed**=filesystem|medium|*URL1*\|*URL2*\|...|*URLn*`.
- **LIVE_HOSTNAME=HOSTNAME**: Эта переменная соответствует параметру `**live-config.hostname**=*HOSTNAME*`. Значение по умолчанию — `minios`.
- **LIVE_NETWORK_METHOD=dhcp|static|off**: Выбирает политику для проводной сети. `dhcp` и неуказанное значение не приводят к изменениям и не удаляют ранее созданный статический профиль MiniOS.
- **LIVE_NETWORK_INTERFACE=INTERFACE**: Выбирает проводной интерфейс для политики `static` или `off`.
- **LIVE_NETWORK_ADDRESS=IPV4**: Задаёт статический IPv4-адрес.
- **LIVE_NETWORK_PREFIX=PREFIX**: Задаёт длину статического префикса; значение по умолчанию — `24`.
- **LIVE_NETWORK_GATEWAY=IPV4**: Задаёт необязательный статический шлюз.
- **LIVE_NETWORK_DNS=ADDRESS1,ADDRESS2**: Задаёт необязательные DNS-серверы, разделённые запятыми.
- **LIVE_NETWORK_BACKEND=auto|nm|ifupdown**: Выбирает реализованный механизм.

Компонент сети записывает `/var/lib/live/config/network` после успешной записи политики. Удалите эту отметку, чтобы применить изменённую политику в постоянной системе. Чтобы удалить прежний статический профиль, используйте `network-method=off` или вручную удалите профиль, управляемый MiniOS, и отметку.

- **LIVE_USERNAME=USERNAME**: Эта переменная соответствует параметру `**live-config.username**=*USERNAME*`. Значение по умолчанию — `live`.
- **LIVE_USER_DEFAULT_GROUPS=GROUP1,GROUP2,...GROUPn**: Эта переменная соответствует параметру `**live-config.user-default-groups**="*GROUP1*,*GROUP2*...*GROUPn*"`.
- **LIVE_USER_FULLNAME="USER FULLNAME"**: Эта переменная соответствует параметру `**live-config.user-fullname**="*USER FULLNAME*"`.
- **LIVE_ROOT_PASSWORD=PASSWORD**: Эта переменная соответствует параметру `**live-config.root-password**=*PASSWORD*`. Задаёт пароль root в открытом виде.
- **LIVE_ROOT_PASSWORD_CRYPTED=PASSWORD**: Эта переменная соответствует параметру `**live-config.root-password-crypted**=*PASSWORD*`. Задаёт пароль root в зашифрованном виде.
- **LIVE_USER_PASSWORD=PASSWORD**: Эта переменная соответствует параметру `**live-config.user-password**=*PASSWORD*`. В ней указывается пароль пользователя в открытом виде.
- **LIVE_USER_PASSWORD_CRYPTED=PASSWORD**: Эта переменная соответствует параметру `**live-config.user-password-crypted**=*PASSWORD*`. В ней указывается пароль пользователя в зашифрованном виде.
- **LIVE_CONFIG_NOROOT=true|false**: Эта переменная соответствует параметру `**live-config.noroot**` и отключает настройку привилегий root, sudo и PolicyKit, если задано значение `true`.
- **LIVE_SUDO_MODE=passwordless|password|disabled**: Эта переменная соответствует параметру `**live-config.sudo-mode**=...`. Если значение не задано, MiniOS сохраняет прежнее поведение sudo без пароля.
- **LIVE_POLKIT_MODE=passwordless|password|disabled**: Эта переменная соответствует параметру `**live-config.polkit-mode**=...`. `password` и `disabled`удаляют правило MiniOS без пароля и восстанавливают стандартную аутентификацию PolicyKit в дистрибутиве.
- **LIVE_SSH_PERMIT_ROOT_LOGIN=true|false**: Эта переменная соответствует параметру `**live-config.ssh-permit-root-login**=...`.
- **LIVE_SSH_PASSWORD_AUTHENTICATION=true|false**: Эта переменная соответствует параметру `**live-config.ssh-password-authentication**=...`.
- **LIVE_XRDP_MODE=relaxed|hardened|disabled**: Эта переменная соответствует параметру `**live-config.xrdp-mode**=...`.
- **LIVE_X11_MODE=relaxed|hardened**: Эта переменная соответствует параметру `**live-config.x11-mode**=...`.
- **LIVE_ISSUE_PASSWORD_HINTS=true|false**: Эта переменная соответствует параметру `**live-config.issue-password-hints**=...`.
- **LIVE_LOCKSCREEN_MODE=relaxed|hardened**: Эта переменная соответствует параметру `**live-config.lockscreen-mode**=...`.
- **LIVE_LOCALES=LOCALE1,LOCALE2,...LOCALEn**: Эта переменная соответствует параметру `**live-config.locales**=*LOCALE1*,*LOCALE2*...*LOCALEn*`.
- **LIVE_TIMEZONE=TIMEZONE**: Эта переменная соответствует параметру `**live-config.timezone**=*TIMEZONE*`.
- **LIVE_KEYBOARD_MODEL=KEYBOARD_MODEL**: Эта переменная соответствует параметру `**live-config.keyboard-model**=*KEYBOARD_MODEL*`.
- **LIVE_KEYBOARD_LAYOUTS=KEYBOARD_LAYOUT1,KEYBOARD_LAYOUT2,...KEYBOARD_LAYOUTn**: Эта переменная соответствует параметру `**live-config.keyboard-layouts**=*KEYBOARD_LAYOUT1*,*KEYBOARD_LAYOUT2*...*KEYBOARD_LAYOUTn*`.
- **LIVE_KEYBOARD_VARIANTS=KEYBOARD_VARIANT1,KEYBOARD_VARIANT2,...KEYBOARD_VARIANTn**: Эта переменная соответствует параметру `**live-config.keyboard-variants**=*KEYBOARD_VARIANT1*,*KEYBOARD_VARIANT2*...*KEYBOARD_VARIANTn*`.
- **LIVE_KEYBOARD_OPTIONS=KEYBOARD_OPTIONS**: Эта переменная соответствует параметру `**live-config.keyboard-options**=*KEYBOARD_OPTIONS*`.
- **LIVE_SYSV_RC=SERVICE1,SERVICE2,...SERVICEn**: Эта переменная соответствует параметру `**live-config.sysv-rc**=*SERVICE1*,*SERVICE2*...*SERVICEn*`.
- **LIVE_UTC=yes|no**: Эта переменная соответствует параметру `**live-config.utc**=**yes**|no`.
- **LIVE_X_SESSION_MANAGER=X_SESSION_MANAGER**: Эта переменная соответствует параметру `**live-config.xorg-xsession-manager**=*X_SESSION_MANAGER*`.
- **LIVE_XORG_DRIVER=XORG_DRIVER**: Эта переменная соответствует параметру `**live-config.xorg-driver**=*XORG_DRIVER*`.
- **LIVE_XORG_RESOLUTION=XORG_RESOLUTION**: Эта переменная соответствует параметру `**live-config.xorg-resolution**=*XORG_RESOLUTION*`.
- **LIVE_WLAN_DRIVER=WLAN_DRIVER**: Эта переменная соответствует параметру `**live-config.wlan-driver**=*WLAN_DRIVER*`.
- **LIVE_HOOKS=filesystem|medium|URL1|URL2|...|URLn**: Эта переменная соответствует параметру `**live-config.hooks**=filesystem|medium|*URL1*\|*URL2*\|...|*URLn*`.
- **LIVE_LINK_USER_DIRS=true|false**: Включает или отключает создание ссылок из стандартных каталогов данных пользователя на доступный для записи диск MiniOS. Соответствующий параметр загрузки — `live-config.link-user-dirs`без значения. Режим ссылок нельзя сочетать с режимом bind-монтирования или режимом `toram`.
- **LIVE_BIND_USER_DIRS=true|false**: Включает или отключает bind-монтирование стандартных каталогов данных пользователя с доступного для записи диска MiniOS. Соответствующий параметр загрузки — `live-config.bind-user-dirs`без значения. Режим bind-монтирования нельзя сочетать с режимом ссылок или режимом `toram`.
- **LIVE_USER_DIRS_PATH=PATH**: Эта переменная соответствует параметру `**live-config.user-dirs-path**=*PATH*` . Она задаёт безопасный путь на диске FAT32, exFAT или NTFS MiniOS. По умолчанию используется `/minios/userdata`; сегменты точки и родительского каталога отклоняются.

Настройка пользовательских каталогов никогда не объединяет автоматически два непустых каталога. Локальный непустой каталог переносится, только если целевой каталог для данных пуст. При отключении функции управляемые медиаданные копируются обратно до удаления ссылок. Активация пользовательских каталогов и копирование данных обратно блокируются, пока активный сеанс постоянного хранилища зашифрован с помощью LUKS. Это предотвращает перенос данных сеанса на незашифрованный носитель MiniOS. При принятии этого решения учитывается фактическое состояние шифрования: `perchencrypt=luks` запрашивает шифрование только при создании нового сеанса и не описывает существующий сеанс. Если проверка или копирование завершается ошибкой, существующие пользовательские каталоги остаются на месте, а причина записывается в `/var/lib/live/config/user-media.status`.
- **LIVE_MODULE_MODE=simple|merged**: задаёт тот же [режим интеграции модулей](#module-integration-and-package-state), что и параметр загрузки `live-config.module-mode` или `module-mode`.
- **LIVE_CONFIG_DEBUG=true|false**: Эта переменная соответствует параметру `**live-config.debug**`.

## Переменные MiniOS кэша и логов

- **LIVE_LOG_STORAGE=persistent|volatile**, **LIVE_APT_CACHE=persistent|volatile**, и **LIVE_BROWSER_CACHE=persistent|volatile**: Независимые политики загрузки MiniOS. Также работают в `config.conf.d` и `LIVE_CONFIG_CMDLINE`. Сами по себе они не включают постоянство. Подробнее см. в разделе [Файл конфигурации](/reference/configuration/config.conf#cache-and-log-policy-for-a-persistent-session).

Компонент `browser-cache` читает проверенную политику `minios-boot` после создания live-пользователя и монтирует стандартные каталоги кэша браузера в общий ограниченный файловый раздел RAM, с учетом проверки памяти/подкачки. Отдельно созданная политика для Firefox отключает его кэш на диске без переноса профилей браузера. Если этот компонент исключён через `components=` или `nocomponents=`, то только ранний запрос кэша браузера не создаёт монтирование для каждого пользователя.

В режиме объединения вспомогательные утилиты сохраняют стандартные ошибки, но подробные трассировки команд и отладочные копии создаются только при `LIVE_CONFIG_DEBUG=true`.

# КАСТОМИЗАЦИЯ

**live-config** легко адаптируется для downstream-проектов или локального использования.

## Добавление новых компонентов конфигурации

Downstream-проекты могут размещать свои компоненты в /usr/lib/live/config — ничего дополнительно делать не требуется, компоненты будут запускаться автоматически при загрузке.

Лучше всего размещать компоненты в отдельном debian-пакете. Пример пакета с примером компонента находится в /usr/share/doc/live-config/examples.

## Удаление существующих компонентов конфигурации

На данный момент невозможно корректно удалить компоненты без необходимости либо распространять локально модифицированный пакет **live-config** или использовать dpkg-divert. Однако того же эффекта можно добиться, отключив соответствующие компоненты через механизм live-config.nocomponents (см. выше). Чтобы не указывать отключённые компоненты каждый раз в параметре загрузки, рекомендуется использовать конфигурационный файл (см. выше).

Файлы конфигурации для самой live-системы лучше всего размещать в отдельном debian-пакете. Пример пакета с примером конфигурации находится в /usr/share/doc/live-config/examples.

# КОМПОНЕНТЫ

**live-config** включает следующие компоненты из /usr/lib/live/config.

- **nss-systemd**: удаляет модуль NSS systemd из /etc/nsswitch.conf или восстанавливает его, чтобы обойти известную проблему systemd.
- **debconf**: позволяет применять произвольные файлы предварительной настройки, размещённые на live-носителе или HTTP-/FTP-сервере.
- **hostname**: настраивает /etc/hostname и /etc/hosts.
- **issue-setup**: создаёт файл /etc/issue с приветствием и сведениями о дистрибутиве.
- **live-debconfig_passwd**: настраивает пароли пользователя и root с помощью live-debconfig.
- **user-setup**: добавляет учётную запись live-пользователя.
- **user-groups**: добавляет live-пользователя в дополнительные группы, указанные установленными модулями. Существующие группы, перечисленные в `/usr/share/live/config/user-default-groups.d/*.groups`, применяются после создания пользователя и при последующих запусках live-config.
- **root-setup**: задаёт или обновляет пароль root и настраивает среду пользователя root.
- **sudo**: предоставляет live-пользователю права sudo.
- **user-ssh-keys**: синхронизирует пользовательские `authorized_keys.<username>` файлы между live-носителем и домашними каталогами отдельных пользователей. Поддерживает одновременную работу с несколькими пользователями (например, `authorized_keys.root`, `authorized_keys.live`, `authorized_keys.admin`) и распознаёт отдельные `toram`, `toram=trim` и `toram=full` как варианты для загрузки RAM, чтобы определить, можно ли безопасно обновить live-носитель.
- **user-media**: связывает или монтирует через bind проверенные пользовательские каталоги на существующем доступном для записи носителе данных MiniOS, обеспечивая безопасный перенос данных и их копирование обратно при отключении.
- **locales**: настраивает локали.
- **tzdata**: настраивает /etc/timezone.
- **xorg-service**: настраивает имя пользователя в xorg.service и применяет параметры X11, если они поддерживаются.
- **gdm3**: настраивает автоматический вход в gdm3.
- **sddm**: настраивает автоматический вход в систему через sddm.
- **kdm**: настраивает автоматический вход в систему через kdm.
- **lightdm**: настраивает автоматический вход в систему через lightdm.
- **lxdm**: настраивает автоматический вход в систему через lxdm.
- **nodm**: настраивает автоматический вход в систему через nodm.
- **slim**: настраивает автоматический вход в систему через slim.
- **xinit**: настраивает автоматический вход в систему через xinit.
- **keyboard-configuration**: настраивает клавиатуру.
- **sysvinit**: настраивает автоматический вход в консоль через `/etc/inittab` при установленном sysvinit. Сочетания клавиш `noautologin` и `nottyautologin` отключают эту настройку.
- **sysv-rc**: настраивает sysv-rc, отключая перечисленные службы.
- **apport**: отключает apport.
- **gnome-panel-data**: отключает кнопку блокировки экрана.
- **gnome-power-manager**: отключает режим гибернации.
- **gnome-screensaver**: управляет блокировкой экрана GNOME в соответствии с `LIVE_LOCKSCREEN_MODE`.
- **kaboom**: отключает мастер миграции KDE (начиная с squeeze).
- **kde-services**: отключает некоторые ненужные службы KDE (начиная с squeeze).
- **policykit**: предоставляет пользователям привилегии через PolicyKit.
- **ssl-cert**: повторно создаёт тестовые SSL-сертификаты.
- **xrdp**: настраивает режим безопасности XRDP — ослабленный, усиленный или отключённый, если установлен XRDP.
- **anacron**: отключает anacron.
- **util-linux**: отключает службу hwclock из util-linux.
- **login**: отключает lastlog.
- **xserver-xorg**: настраивает xserver-xorg.
- **network**: настраивает постоянную политику проводной сети IPv4 с помощью защищённого файла конфигурации NetworkManager или секции ifupdown. Запускается до сетевых служб, проверяет все значения и создаёт метку только после успешной записи.
- **openssh-server**: повторно создаёт ключи хоста OpenSSH и задаёт явно запрошенную политику входа root или аутентификации по паролю.
- **xfce4-panel**: восстанавливает настройки xfce4-panel по умолчанию.
- **xscreensaver**: управляет блокировкой xscreensaver в соответствии с `LIVE_LOCKSCREEN_MODE`.
- **broadcom-sta**: настраивает драйверы WLAN broadcom-sta.
- **hyperv**: настраивает параметры X11 для повышения совместимости с платформами Microsoft Hyper-V.
- **ntfs3**: управляет правилами udev для поддержки NTFS3.
- **config-module-mode**: запускает вспомогательные программы обновления пользователей и кэшей только в режиме `merged`.
- **browser-cache**: применяет проверенную политику кэша браузера после создания пользователя с учётом доступной памяти, файла подкачки, безопасных путей кэша и существующих файлов политики Firefox.
- **hooks**: позволяет запускать произвольные команды из файла, размещённого на live-носителе или HTTP/FTP-сервере.

# ФАЙЛЫ

- `minios/config.conf` на выбранном носителе данных MiniOS (исходная копия)
- `minios/config.conf.d/*.conf` на выбранном носителе данных MiniOS (исходные фрагменты)
- `/etc/live/config.conf`
- `/etc/live/config.conf.d/*.conf`
- `/usr/lib/live/init-config.sh`
- `/usr/lib/live/config.sh`
- `/usr/lib/live/config/`
- `/usr/share/live/config/user-default-groups.d/*.groups`
- `/usr/share/minios/capabilities/minios-live-config.json`
- `/var/lib/live/config/`
- `/var/log/live/config.log`
- `/var/log/minios/minios-boot.log`
- `minios/log/YYYYMMDD_HHMMSS/` на выбранных носителях с возможностью записи, если включён экспорт журнала
- `/usr/lib/live/config-hooks/*` (`filesystem`хуки)
- `config-hooks/*` относительно выбранного активного дерева (`medium`хуки)
- `/usr/lib/live/config-preseed/*` (`filesystem`предварительные настройки)
- `config-preseed/*` относительно выбранного активного дерева (`medium`предварительные настройки)

# СМ. ТАКЖЕ

- *live-boot*(7)
- *live-build*(7)
- *live-tools*(7)

# ДОМАШНЯЯ СТРАНИЦА

Больше информации о **minios-live-config** можно найти в [GitHub-репозитории](https://github.com/minios-linux/minios-live-config). Общая информация MiniOS доступна на [minios.dev](https://minios.dev).

# ОШИБКИ

Об ошибках можно сообщить в [трекере ошибок minios-live-config](https://github.com/minios-linux/minios-live-config/issues).

# АВТОР

**live-config** изначально был написан Даниэлем Бауманом ([mail@daniel-baumann.ch](mailto:mail@daniel-baumann.ch)). С 2016 года разработку продолжает команда Debian Live. С 2025 года разработка модифицированной версии **minios-live-config** ведётся командой MiniOS Live.
