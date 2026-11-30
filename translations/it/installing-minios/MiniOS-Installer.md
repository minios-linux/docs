---
updated: 2026-11-30
program_commits:
    minios-installer: bec06adcd0fd717d1184edaf6995b68ed1ee6d4f
---

# Installatore MiniOS

Installatore MiniOS è una procedura guidata GTK e un backend a riga di comando per distribuire un sistema da una sessione live MiniOS in esecuzione. Scrivere o copiare MiniOS su un supporto rimovibile è già un metodo di installazione; l’Installatore MiniOS è lo strumento di distribuzione gestita da usare quando si desidera controllare la disposizione delle partizioni di destinazione, configurare la persistenza o eseguire la conversione nativa facoltativa.

## Prima di iniziare

Una scelta errata del dispositivo di destinazione o del partizionamento può causare la perdita dei dati. Esegui il backup dei file importanti, scollega i dischi non necessari e identifica il dispositivo di destinazione in base al percorso, al modello e alla capacità. La conferma finale è l’ultimo momento in cui è possibile annullare l’installazione senza rischi.

Il disco che contiene il sistema live MiniOS in esecuzione è escluso dalla selezione della destinazione. Per indicazioni generali sulla capacità, consulta la [Guida alla compatibilità hardware](/getting-started/Hardware-Compatibility).

## Modalità di installazione

**Modalità live** copia i moduli compressi MiniOS e i file di avvio selezionati. Il risultato resta MiniOS: mantiene la struttura modulare del sistema live, la configurazione di avvio MiniOS, i flussi di gestione MiniOS e la persistenza facoltativa della sessione.

**Modalità nativa** crea un ambiente desktop Debian convenzionale dall’immagine MiniOS selezionata. Espande i moduli selezionati in un file system root scrivibile, mantiene l’ambiente desktop selezionato e le applicazioni standard, rimuove il runtime live MiniOS e le utilità specifiche per il sistema live, installa i pacchetti Debian necessari, genera un initramfs convenzionale e installa il bootloader. L’installatore rileva il supporto per la modalità nativa dall’immagine avviata. Se mancano i metadati del kernel necessari e i requisiti di architettura EFI, la modalità di compatibilità consente solo l’installazione live.

::: warning La modalità nativa cambia il modo in cui si gestisce il sistema
Il sistema installato mantiene la familiare esperienza desktop MiniOS — aspetto, ambiente desktop selezionato e applicazioni standard — ma non utilizza più l’architettura live MiniOS. Durante la conversione, l’installatore rimuove i `minios-*` pacchetti e le altre utilità specifiche per il sistema live, perché le sessioni, i `.sb` moduli, la gestione modulare del kernel e la configurazione di avvio live non sono più pertinenti. Dopo il riavvio, gestisci il sistema come un ambiente desktop Debian convenzionale, usando APT, i pacchetti kernel Debian, l’initramfs standard e il bootloader installato. Consulta [Informazioni su MiniOS](/getting-started/About-MiniOS).
:::

Questa modalità di distribuzione è diversa dalla scrittura diretta di un file ISO, da una configurazione multiboot con file ISO Ventoy o da un’installazione live basata su file. Consulta [Metodi di installazione](/installing-minios/Installation-Methods) per conoscere le differenze.

## Avviare il programma di installazione grafico

Apri l’Installatore MiniOS dalla categoria **MiniOS** del menu delle applicazioni. Puoi anche avviarlo da un terminale; quando necessario, richiederà l’autorizzazione di amministratore:

```bash
minios-installer
```

La procedura guidata raccoglie le impostazioni relative a modalità di installazione, sicurezza, località, rete cablata, tastiera, account, moduli, archiviazione e avvio. Prima di confermare l’operazione distruttiva, verifica la geometria esatta delle partizioni e il riepilogo delle operazioni.

## Scelte di installazione e layout di avvio

Quando la destinazione è idonea, il programma di installazione grafico offre le seguenti opzioni:

- Cancella tutto crea una nuova tabella delle partizioni ed elimina tutti i dati presenti sul disco di destinazione.
- Spazio libero usa lo spazio non allocato idoneo senza ridurre un filesystem esistente.
- In modalità Live, **Install Live in /minios su una partizione esistente** mantiene la partizione e la relativa etichetta. Questa opzione supporta ext2, ext3, ext4, FAT32 e NTFS idonei. Su ext2 e FAT32, `/minios` non deve essere già presente. Su ext3/ext4, la sostituzione richiede il supporto allo scambio atomico di directory; NTFS deve essere integro e scrivibile. Confermando la sostituzione, viene sostituito l'**intero albero**, incluse le sessioni salvate e i moduli personalizzati. Esegui prima un backup.
- Affianca riduce una partizione finale ext2, ext3, ext4 o NTFS idonea e non montata. I layout con filesystem non integro, montato, annidato, ambiguo o comunque non sicuro non sono supportati. Il programma di installazione potrebbe chiedere conferma prima di scaricare gli strumenti per i filesystem mancanti.
- Il partizionamento manuale è disponibile solo per le conversioni native, nell'interfaccia grafica e su dischi diretti idonei. Le modifiche vengono applicate solo dopo la conferma finale.

I layout di avvio automatici sono BIOS/MBR, UEFI/MBR e UEFI/GPT. UEFI funziona con GPT o con layout MBR primari. BIOS è supportato su MBR primario, ma non su GPT. I layout MBR con partizioni estese o logiche non sono supportati per la conservazione delle partizioni.

Per **Cancella tutto** in modalità Live, **Automatico** seleziona MBR anche quando il programma di installazione viene avviato in modalità UEFI. Le destinazioni Live MBR conservano i file EFI e ricevono un bootloader BIOS, quindi supportano entrambe le modalità firmware. Per i dischi da 2 TiB o più è necessario scegliere esplicitamente **UEFI/GPT**; le destinazioni Live GPT supportano solo UEFI. La cancellazione totale nativa segue una politica distinta, in base al firmware. Le installazioni nello spazio libero e in affiancamento mantengono la tabella delle partizioni esistente.

La modalità manuale consente di creare, eliminare, formattare e riutilizzare partizioni; ridurre un filesystem supportato dalla sua estremità; assegnare punti di mount, una partizione di sistema EFI e swap; e annullare o ripristinare le modifiche in sospeso. Non supporta LVM, RAID, root native LUKS, storage mappato o annidato, bcache, ZFS né la modifica dei subvolume Btrfs. La cifratura LUKS2 di una sessione Live persistente non cifra un filesystem root nativo.

## File system

- Le configurazioni Live possono usare ext2, ext4, Btrfs, FAT32 o NTFS, se sono installati gli strumenti necessari.
- Il file system root creato durante la conversione nativa può essere ext2, ext4 o Btrfs. Ext4 è l’opzione predefinita per uso generico.
- I file system ext3 esistenti possono essere riutilizzati o ridimensionati, se supportato; ext3 non è però disponibile per la nuova formattazione.
- FAT32 limita la dimensione dei file a meno di 4 GiB ed è disponibile solo per le configurazioni Live.
- NTFS è disponibile solo per le configurazioni Live, anche se una partizione NTFS idonea può essere ridimensionata per installare il sistema accanto a quello esistente.

Lo spazio necessario include i dati dei moduli selezionati, i file di avvio, la persistenza richiesta e una riserva del 25% per il file system. Lo spazio EFI e quello per lo swap nativo vengono calcolati separatamente.

## Configurazione e sicurezza

L’installatore può impostare lingua e impostazioni locali, fuso orario, tastiera, nome utente, password, gruppi utente, hostname, servizi, menu di avvio e moduli. Selezionando un livello di sistema superiore vengono inclusi i livelli inferiori richiesti. I moduli personalizzati provenienti da `minios/modules/` vengono selezionati separatamente, anche quando i loro nomi di file ricordano quelli dei moduli di sistema o del kernel.

I profili di sicurezza sono `convenient`, `balanced` e `strict`. La modalità Live usa per impostazione predefinita `convenient`; la conversione nativa parte da `balanced`. Le impostazioni per SSH e XRDP sono indipendenti dal profilo selezionato. Controlla i servizi di accesso remoto prima di connetterti per la prima volta alla rete. Dopo la conversione nativa, la configurazione di sicurezza successiva segue la normale procedura di amministrazione di sistema Debian.

La configurazione di rete include l’hostname e la connessione cablata tramite DHCP o IPv4 statico. L’installatore non crea né modifica i profili Wi-Fi. Per la conversione nativa e alcune operazioni di installazione accanto a un sistema esistente potrebbe essere necessario accedere alla rete, con il tuo consenso, per scaricare GRUB, EFI, initramfs, `os-prober` o i pacchetti per il ridimensionamento dei file system prima di apportare modifiche al disco.

## Persistenza delle sessioni live

La persistenza si applica solo alle installazioni live. Se è disponibile `minios-session` , l'Installatore MiniOS può creare e attivare direttamente sul target una sessione numerata effettiva prima del completamento dell'installazione. **Configura automaticamente al primo avvio** salta questo passaggio; MiniOS può quindi creare in seguito lo spazio di archiviazione della sessione tramite la normale logica di persistenza all'avvio.

L'Installatore offre i seguenti backend di archiviazione, se supportati dal sistema in esecuzione e dal target:

- `native` archivia le modifiche della sessione live direttamente nella directory della sessione su un filesystem di destinazione compatibile con POSIX. Nonostante il nome, si tratta di un **backend di persistenza live** e non è correlato all'installazione nativa. Non è disponibile su FAT32 o NTFS.
- DynFileFS crea uno spazio ext4 espandibile basato su file, con formato 600. La dimensione selezionata rappresenta il limite massimo logico, non lo spazio riservato in anticipo. La dimensione predefinita è 4000 MiB.
- DynBlk crea un filesystem ext4 su un dispositivo a blocchi thin fornito dal driver del kernel DynBlk. I dati della sessione vengono archiviati in `volumeNNN.db` file segmentati, allocati secondo necessità; la dimensione selezionata rappresenta quindi un limite massimo logico, non lo spazio su disco preallocato. Per le nuove sessioni DynBlk, l'Installatore usa per impostazione predefinita 16384 MiB. Per le sessioni DynBlk non crittografate, l'Installatore può selezionare un codec di compressione supportato sia dal sistema in esecuzione sia dall'initrd copiato sul target.
- VMDK usa il driver DynBlk per creare uno spazio VMDK standard, suddiviso e sparse (`volume.vmdk` e `volume-sNNN.vmdk`). Ha lo stesso modello di allocazione thin e la stessa dimensione predefinita di 16384 MiB di DynBlk, ma la compressione del backend non è disponibile.
- Raw crea un'immagine ext4 di dimensione fissa e riserva subito la capacità selezionata. La dimensione predefinita è 4000 MiB.

LUKS2 è un livello di crittografia separato che può essere applicato allo spazio di archiviazione delle sessioni Raw, DynFileFS, DynBlk o VMDK. L'Installatore richiede la passphrase confermata solo durante la creazione della sessione e la invia a `minios-session` tramite input standard, senza inserirla negli argomenti della riga di comando, nei log o nella configurazione persistente. La passphrase sarà poi necessaria per sbloccare la sessione crittografata all'avvio. LUKS2 è disponibile solo se l'ambiente in esecuzione e l'initrd copiato sul target dichiarano il supporto compatibile. La compressione DynBlk è disabilitata quando si seleziona LUKS2.

DynBlk e lo spazio di archiviazione delle sessioni VMDK non sono disponibili quando UEFI Secure Boot è attivo, perché il modulo del kernel esterno DynBlk usato da questi backend non è firmato da MiniOS. Su FAT32, i container Raw sono limitati a 4000 MiB; DynFileFS, DynBlk e lo spazio VMDK suddiviso non richiedono che un singolo file superi il limite di 4 GiB di FAT32, ma restano soggetti ai limiti del rispettivo backend e dello spazio libero.

Poiché l'Installatore crea e attiva la sessione selezionata sul target, non si affida a `perchmode` e `perchsize` per creare lo spazio di archiviazione al primo avvio. Questi parametri di avvio descrivono comunque la creazione e la selezione della persistenza gestite dall'initrd, al di fuori del flusso dell'Installatore con sessione precreata. Consulta [Gestione delle sessioni](/using-minios/Sessions-and-Persistence), [Persistenza dell'initrd](/reference/boot-process/Persistence-Internals) e [Parametri di avvio](/reference/Boot-Parameters).

<a id="command-line-deployment"></a>

## Installazione da riga di comando

`minios-deploy` è pensata per l'automazione, i test e il ripristino. Il partizionamento manuale e la configurazione interattiva di una rete cablata sono disponibili solo nell'interfaccia grafica.

Elenca i dischi riconosciuti come idonei all'installazione:

```bash
minios-deploy list-disks
```

Per un'installazione Live in una directory, usa `--placement directory --data-partuuid UUID` con `plan` e `install`. Specifica il **PARTUUID** della partizione di destinazione, non il suo UUID del filesystem. Il programma di installazione configura autonomamente la selezione di avvio e richiede il supporto a `bootuuid-v1` in ogni initrd che copia. Se l'immagine sorgente non include tale supporto, usa un'immagine più recente. Aggiungi `--replace-directory` solo se intendi sostituire un `/minios`esistente su un filesystem che supporta la sostituzione.

Sostituisci `/dev/sdb` in ogni esempio con il disco di destinazione verificato. Per prima cosa, genera un piano non distruttivo:

```bash
minios-deploy plan /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000
```

Visualizza in anteprima i comandi di installazione corrispondenti senza scrivere sul disco:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --dry-run
```

Esegui l'installazione effettiva solo dopo aver controllato il piano, l'identità della destinazione e l'output dell'esecuzione di prova. `--yes` autorizza le modifiche distruttive:

```bash
sudo minios-deploy install /dev/sdb --mode live --placement free_space \
  --filesystem ext4 --persistence-mode dynfilefs --persistence-size 8000 \
  --security-profile balanced --yes
```

Se vuoi intenzionalmente eseguire una conversione nativa nello spazio libero esistente, usa le stesse opzioni di storage per pianificare e installare:

```bash
minios-deploy plan /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto
sudo minios-deploy install /dev/sdb --mode native --placement free_space \
  --filesystem ext4 --boot-layout auto --security-profile balanced \
  --download-packages --yes
```

La conversione nativa potrebbe non comparire nell'help della CLI se l'immagine non supporta le installazioni native. La CLI accetta anche opzioni di configurazione per account, impostazioni locali, fuso orario, tastiera, hostname, servizi e un `config.conf`di base. Verifica le opzioni esatte disponibili nell'immagine in esecuzione:

```bash
minios-deploy install --help
man minios-deploy
```

Evita `--password` e `--root-password`negli ambienti condivisi, perché gli argomenti della riga di comando in testo normale possono essere visibili nella cronologia della shell e nell'elenco dei processi. Usa invece il programma di installazione grafico o una procedura di configurazione protetta.
