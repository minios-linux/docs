---
updated: 2026-12-04
---

# Parametri di avvio

## Come usare i parametri di avvio

Modifica la riga di comando del kernel nel menu di avvio per modificare un singolo avvio. Separa i parametri con spazi. Dopo l'avvio, `cat /proc/cmdline` mostra cosa è stato passato dal bootloader.

La stessa riga controlla diverse fasi. **initramfs** individua il sistema, seleziona i moduli e attiva la persistenza. **`minios-boot`** applica le regole di archiviazione iniziali dopo l'assemblaggio della root live. **`live-config`** configura il sistema in esecuzione, inclusi gli account e la rete cablata. Ad esempio, `ip=` indica all'initramfs di usare la rete per *caricare MiniOS*; usa `network-method=` per configurare Ethernet *dopo il caricamento di MiniOS*. Inserire `from=` oppure `perchdir=` in `LIVE_CONFIG_CMDLINE` è troppo tardi per modificare la sorgente di avvio o la sessione.

### Syslinux

- Premi <kbd>Esc</kbd> durante la sequenza di avvio di MiniOS per accedere al menu di avvio.
- Premi <kbd>Tab</kbd> per modificare le opzioni di avvio.
- Inserisci i parametri e premi <kbd>Invio</kbd> per avviare.

### GRUB

- Premi <kbd>E</kbd> nel menu di GRUB.
- Modifica i parametri di avvio alla fine della riga di comando.
- Premi <kbd>F10</kbd> per avviare con le nuove impostazioni.

## Parametri di avvio

La colonna dell'applicazione distingue i parametri normalmente accettati a ogni avvio dalle impostazioni dell'account destinate alla configurazione iniziale. Con la persistenza, i componenti [live-config](/reference/configuration/live-config) vengono normalmente eseguiti una sola volta; consulta

Questa tabella è un rapido riferimento. La precedenza delle fonti e le forme `from=` accettate sono definite in [Individuazione del sistema nell'Initrd](/reference/boot-process/System-Discovery), il filtraggio dei moduli in [Caricamento dei moduli nell'Initrd](/reference/boot-process/Module-Loading), la selezione della persistenza in [Persistenza nell'Initrd](/reference/boot-process/Persistence-Internals), e le combinazioni supportate in [Modalità di avvio](/using-minios/Boot-Modes).

### Avvio live, sorgente e persistenza

| Parametro | Applicazione | Descrizione | Esempio |
|---|---|---|---|
| `boot=live` | Avvio live | Mantienilo nelle voci di avvio personalizzate MiniOS. Il modulo Dracut MiniOS lo usa per selezionare la root live, e `live-config` lo usa per abilitare la configurazione live. Non richiede la persistenza. | `boot=live` |
| `from` | A ogni avvio | Carica i dati MiniOS da una directory, da un percorso di dispositivo supportato o da un ISO. I formati UUID, PARTUUID e dei dispositivi by-id non vengono analizzati. Un **`http://` solo** URL ha la precedenza su `ip=` e avvia l'[avvio dalla rete](/reference/boot-process/Network-Boot) tramite httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Rilevamento locale senza `from=` né rete | Suggerisce l'UUID del filesystem del dispositivo di avvio preferito. MiniOS lo individua con `blkid -U`, provando prima un mapping Ventoy attivo, poi il dispositivo preferito e infine i dispositivi candidati usuali. Non è un percorso UUID `from=`. | `bootuuid=1234-ABCD` |
| `load` | A ogni avvio | Mantiene i `.sb` candidati il cui percorso corrisponde a un'espressione regolare estesa non ancorata; le virgole diventano alternative e gli intervalli numerici crescenti completi vengono espansi con una regola speciale. Filtra anche `toram=trim`. Può escludere moduli core o del kernel e rendere il sistema non avviabile. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | A ogni avvio | Esclude i candidati il cui percorso corrisponde a un'espressione regolare estesa non ancorata, anche da `toram=trim`; viene applicato dopo `load` e può escludere moduli core o del kernel. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | A ogni avvio | Imposta l'estensione del bundle. Valore predefinito: `sb`. Il coordinamento del kernel usa comunque nomi `.sb` letterali, quindi un'estensione personalizzata non può coordinare il modulo `01-kernel`. | `bext=mymod` |
| `timing` | A ogni avvio | Abilita l'output dei tempi di avvio. | `timing` |
| `union` | A ogni avvio | Seleziona il filesystem union. | `union=aufs`<br>`union=overlayfs` |
| `ip` | A ogni avvio | Indirizzo statico per il recupero iniziale dalla rete. Formato: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (porta HTTP PXE predefinita **7529**). Un `from=http://...` prevale su `ip=` e usa i relativi campi di indirizzamento; in caso contrario, qualsiasi `ip=` non vuoto forza il download dei dati PXE e salta i supporti locali. Non si tratta della configurazione di sessione di NetworkManager. Vedi [Avvio dalla rete](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | A ogni avvio | Dimensione della cache httpfs in MiB per l'avvio di rete HTTP ISO (`from=http://…`). Vedi [Avvio di rete](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | A ogni avvio | Apre una shell di debug al termine della fase initramfs. | `rd.break` |
| `perchdir` | A ogni avvio | Seleziona una sessione di persistenza numerata o un'azione. `resume` apre la sessione compatibile predefinita; `setup` consente di scegliere interattivamente il backend di archiviazione e crea una nuova sessione numerata; `new` crea direttamente una nuova sessione usando le impostazioni richieste/predefinite di `perchmode`, crittografia, compressione e dimensione; `ask` mostra le sessioni salvate e avvia automaticamente la configurazione se non ne esistono. Se il selettore numerico non corrisponde a una sessione esistente, può essere usato il valore predefinito dei metadati; il numero non viene riservato né creato. Un dispositivo/percorso o un `askdisk` seleziona un'altra posizione di persistenza. Per specificare un percorso personalizzato, usa un suffisso separato da due punti. Se non si specifica un parametro di persistenza, MiniOS si avvia senza dati persistenti. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | A ogni avvio | Dimensione del contenitore logico per `dynfilefs`, `dynblk`, `vmdk` e `raw`; non si applica a `native` o `squashfs`. Un numero semplice o un valore `M`/`MB` viene allocato in MiB; `G`/`GB` e `T`/`TB` vengono convertiti rispettivamente in 1000 e 1.000.000 MiB. Se non si specifica una dimensione, le sessioni DynFileFS, DynBlk e VMDK create da initrd usano fino a 16 GiB e riducono questo valore predefinito se lo spazio disponibile per i dati dopo `perchreserve` è inferiore. Restano validi i controlli sulla capacità del backend. DynBlk interroga il limite del backend installato usando `dynblk limits --format dynblk` (oppure `--format vmdk` per VMDK); non esiste un limite separato di 512 GiB. DynFileFS e DynBlk allocano i dati su richiesta. Le richieste Raw sono limitate a 1.000.000 MiB e allo spazio disponibile dopo `perchreserve`; su FAT32, Raw è limitato a 4000 MiB, sia con crittografia sia senza. I nuovi contenitori Raw hanno una dimensione predefinita di 4000 MiB. Il Gestore sessioni MiniOS imposta una dimensione predefinita di 4000 MiB per i contenitori DynFileFS creati manualmente e di 16 GiB per DynBlk/VMDK. Vedi [Persistenza initrd](/reference/boot-process/Persistence-Internals) per informazioni sul comportamento della memoria e dell'archiviazione dei backend. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | A ogni avvio | Margine di allocazione e soglia di avviso di spazio insufficiente, in MiB. Viene sottratto nel calcolare la dimensione dei nuovi contenitori o nell'aumentarla, ma non è una quota in fase di esecuzione e non impedisce alle scritture successive di riempire il dispositivo. Valore predefinito: 256; massimo: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | A ogni avvio | Modalità di archiviazione della persistenza.<br>`native` (predefinita): una directory su un file system POSIX scrivibile.<br>`dynfilefs`: un contenitore FUSE espandibile che usa il formato 600, anche su FAT32, NTFS o exFAT.<br>`dynblk`: un dispositivo a blocchi kernel separato in formato 1, basato su file `volumeNNN.db` thin; il numero effettivo del `/dev/dynblkN` viene assegnato dinamicamente e possono coesistere più volumi.<br>`vmdk`: file `volume.vmdk` / `volume-sNNN.vmdk` standard, suddivisi e sparse, esposti dal driver DynBlk; senza compressione. Richiede la funzionalità initrd con versione specifica.`vmdk-session-v1` della funzionalità initrd.<br>`raw`: un'immagine ext4 di dimensione fissa.<br>`squashfs`: uno snapshot compresso decompresso in un livello superiore basato su RAM. La configurazione initrd crea solo i metadati della generazione zero; il sistema in esecuzione crea il primo snapshot su richiesta o allo spegnimento. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Solo alla creazione | Livello di cifratura opzionale per una nuova `raw`, `dynfilefs`, `dynblk`, oppure `vmdk` sessione. `perchencrypt=luks` richiede la funzionalità initramfs con versione. Le sessioni esistenti ricavano la cifratura solo da `luks-layer-v1`; pertanto, questo parametro non le reinterpreta né le converte.`session_encryption[N]`Solo alla creazione | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Solo alla creazione | Seleziona la compressione backend DynBlk per una nuova sessione DynBlk: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, oppure `842`. Il codec del kernel selezionato deve essere disponibile. Quando `perchencrypt=luks` avvolge DynBlk, MiniOS forza la compressione DynBlk a `none`. VMDK non supporta la compressione: all'avvio viene ignorato un codec non-`none` e viene mostrato un avviso. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | A ogni avvio | Abilita il percorso legacy di ripristino della persistenza. A differenza di `perchdir=resume`, non crea automaticamente una sostituzione compatibile quando non è disponibile una sessione predefinita utilizzabile. | `perch` |
| `toram` | A ogni avvio | Controlla la copia dei dati di sistema MiniOS **dati di sistema** in RAM. Se usato da solo, `toram` corrisponde a `full`; `trim` copia la configurazione necessaria e il set di moduli selezionato, escludendo i dati sorgente non correlati. La copia della persistenza è controllata separatamente da `perchtoram`. Quando si richiede la persistenza e `perchtoram` non è specificato, qualsiasi modalità `toram` attiva imposta la copia della persistenza su `trim`. Rimuovi il supporto solo dopo aver verificato che la sorgente originale, i loop, le mappature e gli eventuali archivi di persistenza necessari siano stati scollegati correttamente. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | A ogni avvio con persistenza | `off` mantiene l'archivio originale; `trim` copia la sessione selezionata Raw, DynFileFS, DynBlk, VMDK o SquashFS; `full` copia tutti i container e gli snapshot supportati e i metadati corrispondenti. Valore predefinito: `trim` con il sistema `toram`, altrimenti `off`. Non richiede la persistenza da solo. I dati nativi non vengono copiati: una richiesta nativa RAM riuscita avvia un nuovo container vuoto, tranne durante il ripristino, che disabilita la copia. Se la copia non riesce, l'operazione continua sul supporto. Le modifiche a RAM richiedono il salvataggio nell'archivio originale scrivibile o come nuova sessione. Ignorato con il backend Persistence Plugin Ventoy selezionato. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Per la creazione nativa su FAT32/NTFS/exFAT o se il probe POSIX non riesce, initrd preferisce DynBlk quando è disponibile e consentito da Secure Boot; in caso contrario usa DynFileFS. Questo fallback non modifica la modalità di archiviazione di una sessione esistente. Se è selezionato il backend Ventoy Persistence Plugin, una richiesta di persistenza usa quell'unica immagine ext4 anziché sessioni numerate;`perchdir` le opzioni di sessione vengono ignorate. Vedi [Dettagli interni della persistenza](/reference/boot-process/Persistence-Internals).

Durante un mount normale, l'helper DynFileFS corrente converte automaticamente sul posto il formato 400 o 500 in 600, se la dimensione della suddivisione legacy è un numero pari di MiB. Se la suddivisione è di un numero dispari di MiB, l'operazione viene rifiutata senza apportare modifiche. Nessun parametro di avvio consente di selezionare i vecchi formati o di abilitare la conversione.

### Console, dispositivi e servizi

| Parametro | Applicazione | Descrizione | Esempio |
|---|---|---|---|
| `text` | A ogni avvio | Avvia in modalità console testuale. | `text` |
| `automount` | A ogni avvio | Abilita il montaggio automatico dei dispositivi di archiviazione. | `automount` |
| `noautomount` | Eventi dei dispositivi dopo l'avvio | Fa sì che `minios-automount` ignori gli eventi dei dispositivi, anche quando è presente `automount`. Questo non disabilita tutti i montaggi: initramfs cerca separatamente il testo `automount` (presente anche in `noautomount`) durante la generazione di `/etc/fstab`. | `noautomount` |
| `debug` | A ogni avvio | Abilita ulteriori diagnostiche all'avvio. | `debug` |
| `nozram` | A ogni avvio | Disabilita lo swap zram. | `nozram` |
| `zramsize` | A ogni avvio | Imposta la dimensione dello swap zram in MiB. Se non specificata, MiniOS la calcola in base alla quantità totale di RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | A ogni avvio | Seleziona `lzo`, `lzo-rle`, `lz4`, `lz4hc`, oppure `zstd`; la disponibilità dipende dal kernel in esecuzione. Se non specificata, viene mantenuta l'impostazione predefinita del kernel. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | A ogni avvio | Imposta il target predefinito di systemd. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | A ogni avvio | Abilita all'avvio i servizi systemd specificati. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | A ogni avvio | Disabilita all'avvio i servizi systemd specificati. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | A ogni avvio | Disabilita le modifiche automatiche alla risoluzione dello schermo nelle macchine virtuali. La risoluzione predefinita di XFCE è 1280x800. | `novirtres` |
| `virtres` | A ogni avvio | Imposta la risoluzione dello schermo di XFCE nelle macchine virtuali. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Configurazione live dopo l’assemblaggio della root

Queste opzioni vengono utilizzate da `live-config`. La tabella usa nomi abbreviati; il riferimento alla [configurazione live](/reference/configuration/live-config) riporta le `live-config.`forme corrispondenti, le variabili di configurazione e le condizioni specifiche dei componenti. Passare di nuovo un’opzione non comporta necessariamente la riesecuzione di un componente già completato in una sessione persistente.

| Parametro | Applicazione | Descrizione | Esempio |
|---|---|---|---|
| `components` | A ogni avvio | Esegue solo i componenti di configurazione live indicati, nell’ordine dei componenti. | `components=hostname,user-setup,sudo` |
| `nocomponents` | A ogni avvio | Esegue tutti i componenti di configurazione live tranne quelli indicati. | `nocomponents=anacron,apport` |
| `hostname` | A ogni avvio | Imposta il nome host del sistema. | `hostname=minios` |
| `username` | Configurazione iniziale | Imposta il nome utente creato per l’accesso automatico. | `username=live` |
| `user-default-groups` | Configurazione iniziale | Imposta i gruppi predefiniti dell’utente creato. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Configurazione iniziale | Imposta il nome completo dell’utente creato. | `user-fullname="MiniOS Live User"` |
| `root-password` | Configurazione iniziale | Imposta la password di root in testo semplice. | `root-password=toor` |
| `root-password-crypted` | Configurazione iniziale | Imposta la password di root come hash crypt. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Configurazione iniziale | Imposta la password dell’utente in testo semplice. | `user-password=live` |
| `user-password-crypted` | Configurazione iniziale | Imposta la password dell’utente come hash crypt. | `user-password-crypted=$y$j9T$...` |
| `locales` | A ogni avvio | Imposta una o più impostazioni locali di sistema. | `locales=en_US.UTF-8` |
| `timezone` | A ogni avvio | Imposta il fuso orario del sistema. | `timezone=Europe/Berlin` |
| `keyboard-model` | A ogni avvio | Imposta il modello di tastiera. | `keyboard-model=pc105` |
| `keyboard-layouts` | A ogni avvio | Imposta i layout di tastiera separati da virgole. | `keyboard-layouts=us,de` |
| `keyboard-variants` | A ogni avvio | Imposta le varianti di tastiera separate da virgole corrispondenti ai layout. | `keyboard-variants=,dvorak` |
| `keyboard-options` | A ogni avvio | Imposta le opzioni della tastiera. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Configurazione iniziale | Impedisce a live-config di concedere privilegi sudo e PolicyKit. | `noroot` |
| `noautologin` | A ogni avvio | Impedisce a live-config di configurare l'accesso automatico alla console e all'interfaccia grafica; la configurazione persistente esistente non viene rimossa. | `noautologin` |
| `nottyautologin` | A ogni avvio | Impedisce di configurare l'accesso automatico alla sola console; la configurazione persistente esistente non viene rimossa. | `nottyautologin` |
| `nox11autologin` | A ogni avvio | Impedisce di configurare l'accesso automatico alla sola interfaccia grafica; la configurazione persistente esistente non viene rimossa. | `nox11autologin` |
| `xorg-driver` | A ogni avvio | Seleziona un driver Xorg anziché rilevarlo automaticamente. | `xorg-driver=nouveau` |
| `xorg-resolution` | A ogni avvio | Imposta la risoluzione di Xorg anziché rilevarla automaticamente. | `xorg-resolution=1920x1080` |
| `module-mode` | A ogni avvio | Seleziona `simple` o `merged` [integrazione dei moduli](/reference/configuration/live-config#module-integration-and-package-state). La modalità `merged` aggiorna anche gli utenti e le cache. | `module-mode=merged` |
| `link-user-dirs` | A ogni avvio | Collega le directory utente gestite a un supporto scrivibile MiniOS. È incompatibile con `bind-user-dirs` e non è disponibile con alcuna modalità `toram` o quando la sessione di persistenza attiva è crittografata con LUKS. La crittografia attiva viene determinata in base alla sessione in esecuzione, non alla richiesta di creazione di `perchencrypt` della sessione. | `link-user-dirs` |
| `bind-user-dirs` | A ogni avvio | Monta tramite bind le directory utente gestite dal supporto scrivibile MiniOS. Presenta le stesse limitazioni relative a `toram` e alla crittografia della sessione attiva di `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | A ogni avvio | Imposta il percorso relativo al supporto usato da `link-user-dirs` o `bind-user-dirs`. Valore predefinito: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | A ogni avvio | Recupera ed esegue hook dal filesystem, dal supporto live o da URL supportati da wget. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Considerazioni sulla sicurezza

La riga di comando del kernel è in testo semplice ed è normalmente visibile nella configurazione del bootloader, `/proc/cmdline`, e nelle informazioni diagnostiche. Non inserire segreti riutilizzabili in `root-password=` o `user-password=`. Preferisci i parametri `*-crypted`, ma considera comunque sensibili gli hash delle password esposti.

Gli hook vengono eseguiti come codice di avvio con privilegi elevati. Un `http://` hook non offre né cifratura del trasporto né autenticazione del server, quindi chiunque possa modificare il percorso di rete può sostituirlo. Usa solo contenuti e meccanismi di distribuzione di cui ti fidi; non usare un hook HTTP non autenticato per l'avvio di sistemi che richiedono sicurezza.

Vedi `man 7 bootparam` per informazioni generali sui parametri del kernel Linux.

Per informazioni dettagliate sui parametri di live-config, consulta [live-config](/reference/configuration/live-config).

Per caricare MiniOS tramite rete (PXE e ISO HTTP), consulta [Avvio dalla rete](/reference/boot-process/Network-Boot).

## Parametri di cache e log delle sessioni persistenti

| Parametro | Applicazione | Descrizione | Esempio |
|---|---|---|---|
| `log-storage` o `live-config.log-storage` | A ogni avvio con persistenza convalidata | `persistent` (predefinito) o `volatile`. In modalità volatile, journald usa fino a 32 MiB e il normale `/var/log` usa un tmpfs da 32 MiB. La diagnostica di avvio viene conservata separatamente; con la persistenza durevole rimane nell'archivio. Se il filesystem di log RAM è pieno, i dati non vengono riversati sul dispositivo USB. | `log-storage=volatile` |
| `apt-cache` o `live-config.apt-cache` | A ogni avvio con persistenza convalidata | `persistent` (predefinito) o `volatile` per `/var/cache/apt/archives`. Il tmpfs è di 256 MiB con almeno 1 GiB disponibile, oppure di 512 MiB con almeno 2 GiB disponibili. Lo swap diverso da zRAM lo disabilita; i download di grandi dimensioni possono esaurirlo. Gli elenchi dei repository e lo stato di dpkg rimangono nel livello della sessione. | `apt-cache=volatile` |
| `browser-cache` o `live-config.browser-cache` | A ogni avvio con persistenza convalidata | `persistent` (predefinito) o `volatile`. Con almeno 1 GiB disponibile e senza swap diverso da zRAM, le directory standard della cache del browser dell'utente live usano un tmpfs condiviso da 512 MiB. Una policy Firefox gestita disabilita la cache su disco se non esistono altri file di policy. I profili e le cache non correlate rimangono nel livello della sessione. | `browser-cache=volatile` |

I tre parametri dei criteri di archiviazione vengono analizzati da `minios-boot` prima del normale sistema init, **non** dal selettore anticipato della persistenza. Non abilitano `perch`. Richiedono l'attivazione riuscita su un archivio durevole o su una sessione scrivibile RAM con informazioni `ram-origin` protette; non rendono durevoli le modifiche RAM senza salvarle. Un initrd compatibile annuncia `perch-storage-v1` in `/run/initramfs/etc/minios-initramfs-storage`. Configurator e `config.conf` offrono le stesse opzioni; vedi [Prestazioni](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) per limiti, precedenza e avvertenze sull'installazione del browser.
