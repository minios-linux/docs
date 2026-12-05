---
updated: 2026-12-04
---

# Parâmetros de inicialização

## Como usar parâmetros de inicialização

Edite a linha de comando do kernel no menu de inicialização para alterar uma única inicialização. Separe os parâmetros com espaços. Após a inicialização, `cat /proc/cmdline`mostra o que o carregador de inicialização transmitiu.

A mesma linha controla várias etapas. O **initramfs** localiza o sistema, seleciona módulos e abre a persistência. **`minios-boot`** aplica políticas de armazenamento antecipadas após a montagem da raiz do sistema live. **`live-config`** configura o sistema em execução, incluindo contas e a rede cabeada. Por exemplo, `ip=` instrui o initramfs a usar a rede para *load MiniOS*; use `network-method=` para configurar a Ethernet *after MiniOS has loaded*. Colocar `from=` ou `perchdir=` em `LIVE_CONFIG_CMDLINE` é tarde demais para alterar a origem da inicialização ou a sessão.

### Syslinux

- Pressione <kbd>Esc</kbd> durante a sequência de inicialização do MiniOS para acessar o menu de inicialização.
- Pressione <kbd>Tab</kbd> para editar as opções de inicialização.
- Digite os parâmetros e pressione <kbd>Enter</kbd> para inicializar.

### GRUB

- Pressione <kbd>E</kbd> no menu do GRUB.
- Edite os parâmetros de inicialização no final da linha de comando.
- Pressione <kbd>F10</kbd> para inicializar com as novas configurações.

## Parâmetros de inicialização

A coluna de aplicação diferencia os parâmetros normalmente aceitos em toda inicialização das configurações de conta destinadas à configuração inicial. Com persistência, os componentes live-config normalmente são executados apenas uma vez; consulte [live-config](/reference/configuration/live-config).

Esta tabela é uma referência rápida. A precedência das fontes e as `from=` formas aceitas são definidas em [Descoberta do sistema initrd](/reference/boot-process/System-Discovery), a filtragem de módulos em [Carregamento de módulos do initrd](/reference/boot-process/Module-Loading), a seleção de persistência em [Persistência do initrd](/reference/boot-process/Persistence-Internals), e as combinações compatíveis em [Modos de inicialização](/using-minios/Boot-Modes).

### Inicialização live, origem e persistência

| Parâmetro | Aplicação | Descrição | Exemplo |
|---|---|---|---|
| `boot=live` | Inicialização live | Mantenha isso nas entradas de inicialização personalizadas MiniOS. O módulo MiniOS Dracut usa esse parâmetro para selecionar a raiz live, e `live-config` o utiliza para habilitar a configuração live. Ele não solicita persistência. | `boot=live` |
| `from` | A cada inicialização | Carrega dados de MiniOS de um diretório, caminho de dispositivo compatível ou ISO. UUID, PARTUUID e identificadores de dispositivo by-id não são analisados. Um **`http://` somente** URL tem prioridade sobre `ip=` e inicia a [inicialização pela rede](/reference/boot-process/Network-Boot) usando httpfs2. | `from=/minios/`<br>`from=/Downloads/minios.iso`<br>`from=http://domain.com/minios.iso`<br>`from=/dev/sr0/minios`<br>`from=/dev/disk/by-label/MyFlash/minios`<br>`from=askdisk`<br>`from=askdisk:customdir` |
| `bootuuid` | Detecção local sem `from=` ou rede | Indica o UUID do sistema de arquivos do dispositivo de inicialização preferido. MiniOS resolve-o com `blkid -U`, tentando primeiro um mapeamento Ventoy ativo, depois o dispositivo preferido e, por fim, os candidatos comuns. Não é um caminho de UUID`from=` de UUID. | `bootuuid=1234-ABCD` |
| `load` | A cada inicialização | Mantém os candidatos de `.sb` cujo caminho corresponde a uma expressão regular estendida não ancorada; vírgulas são convertidas em alternância, e um intervalo numérico crescente completo tem expansão especial. Também filtra `toram=trim`. Pode excluir módulos essenciais ou do kernel e impedir a inicialização do sistema. | `load=00-core`<br>`load=core,kernel,firmware`<br>`load=00,01,02`<br>`load=00-03` |
| `noload` | A cada inicialização | Exclui candidatos cujo caminho corresponde a uma expressão regular estendida não ancorada, inclusive de `toram=trim`; é aplicado depois de `load` e pode excluir módulos essenciais ou do kernel. | `noload=05-xfce-apps`<br>`noload=xfce-apps,firefox`<br>`noload=05,06`<br>`noload=04-06` |
| `bext` | A cada inicialização | Define a extensão do bundle. Padrão: `sb`. A coordenação do kernel ainda usa nomes literais de `.sb`, portanto uma extensão personalizada não pode coordenar o módulo `01-kernel` module. | `bext=mymod` |
| `timing` | A cada inicialização | Habilita a saída de tempo de inicialização. | `timing` |
| `union` | A cada inicialização | Seleciona o sistema de arquivos union. | `union=aufs`<br>`union=overlayfs` |
| `ip` | A cada inicialização | Endereço estático para buscar dados antecipadamente pela rede. Formato: `<client-ip>:<server-ip>:<gateway-ip>:<netmask>[:<port>]` (porta HTTP padrão do PXE: **7529**). Um `from=http://...` tem prioridade sobre `ip=` e usa os campos de endereçamento desse valor; caso contrário, qualquer valor não vazio em `ip=` força o download dos dados via PXE e ignora a mídia local. Esta não é uma configuração de sessão do NetworkManager. Consulte [Inicialização pela rede](/reference/boot-process/Network-Boot). | `ip=192.168.1.10:192.168.1.1:192.168.1.1:255.255.255.0` |
| `cache` | A cada inicialização | Tamanho do cache httpfs em MiB para inicialização de rede HTTP ISO (`from=http://…`). Consulte [Inicialização pela rede](/reference/boot-process/Network-Boot). | `cache=512` |
| `rd.break` | A cada inicialização | Abre um shell de depuração no fim da etapa do initramfs. | `rd.break` |
| `perchdir` | A cada inicialização | Seleciona uma sessão de persistência numerada ou uma ação. `resume` abre a sessão compatível padrão; `setup` escolhe interativamente o backend de armazenamento e, em seguida, cria uma nova sessão numerada; `new` cria uma nova sessão diretamente com as configurações solicitadas ou padrão de `perchmode`, criptografia, compactação e tamanho; `ask` oferece sessões salvas e inicia a configuração automaticamente quando não há nenhuma. Um seletor numérico inexistente pode usar o padrão dos metadados; ele não reserva nem cria esse número. Um dispositivo/caminho ou `askdisk` seleciona outro local de persistência. Use um sufixo separado por dois-pontos para especificar um caminho personalizado. Sem um parâmetro de persistência, MiniOS inicia sem problemas. | `perchdir=1`<br>`perchdir=resume`<br>`perchdir=setup`<br>`perchdir=new`<br>`perchdir=ask`<br>`perchdir=/dev/sda1/changes`<br>`perchdir=/dev/disk/by-label/MyFlash/changes`<br>`perchdir=askdisk`<br>`perchdir=askdisk:customdir` |
| `perchsize` | A cada inicialização | Tamanho lógico do contêiner para `dynfilefs`, `dynblk`, `vmdk`, e `raw`; não se aplica a `native` nem a `squashfs`. Um número simples ou valor `M`/`MB` é alocado em MiB; `G`/`GB` e `T`/`TB` são convertidos para 1000 e 1.000.000 MiB. Sem um tamanho explícito, as sessões DynFileFS, DynBlk criadas pelo initrd e as sessões VMDK usam até 16 GiB e reduzem esse padrão quando há menos espaço de apoio disponível após `perchreserve`. As verificações de capacidade do backend ainda se aplicam. DynBlk consulta o limite do backend instalado usando `dynblk limits --format dynblk` (ou `--format vmdk` para VMDK); não há um limite separado de 512 GiB. DynFileFS e DynBlk alocam os dados sob demanda. As solicitações Raw têm limite de 1.000.000 MiB e também são limitadas pelo espaço disponível após `perchreserve`; no FAT32, o Raw tem limite de 4000 MiB, com ou sem criptografia. Novos contêineres Raw têm tamanho padrão de 4000 MiB. O Gerenciador de sessões MiniOS define 4000 MiB como padrão para contêineres DynFileFS criados manualmente e 16 GiB para DynBlk/VMDK. Consulte [Persistência do initrd](/reference/boot-process/Persistence-Internals) para saber sobre o comportamento de memória e armazenamento do backend. | `perchsize=4000`<br>`perchsize=32GB`<br>`perchsize=512GB` |
| `perchreserve` | A cada inicialização | Margem de alocação e limite do aviso de pouco espaço, em MiB. Esse valor é subtraído ao dimensionar contêineres novos ou em expansão, mas não é uma cota em tempo de execução e não impede que gravações futuras preencham o dispositivo. Padrão: 256; máximo: 4096. | `perchreserve=512`<br>`perchreserve=1024` |
| `perchmode` | A cada inicialização | Modo de armazenamento da persistência.<br>`native` (padrão): um diretório em um sistema de arquivos POSIX gravável.<br>`dynfilefs`: um contêiner FUSE expansível que usa o formato 600, inclusive em FAT32, NTFS ou exFAT.<br>`dynblk`: um dispositivo de bloco do kernel separado, no formato 1, com suporte de arquivos `volumeNNN.db` esparsos; o número `/dev/dynblkN` real é alocado dinamicamente e vários volumes podem coexistir.<br>`vmdk`: arquivos `volume.vmdk` / `volume-sNNN.vmdk` esparsos divididos padrão, expostos pelo driver DynBlk; sem compactação. Requer o recurso de initrd versionado`vmdk-session-v1` do initrd.<br>`raw`: uma imagem ext4 de tamanho fixo.<br>`squashfs`: um snapshot compactado descompactado em uma camada superior baseada em RAM. A configuração do initrd cria apenas metadados de geração zero; o sistema em execução cria o primeiro snapshot sob demanda ou durante o desligamento. | `perchmode=native`<br>`perchmode=dynfilefs`<br>`perchmode=dynblk`<br>`perchmode=vmdk`<br>`perchmode=raw`<br>`perchmode=squashfs` |
| `perchencrypt` | Somente na criação | Camada opcional de criptografia para uma nova sessão `raw`, `dynfilefs`, `dynblk`, ou `vmdk` da sessão. `perchencrypt=luks` requer o recurso de initramfs com versão. As sessões existentes obtêm a criptografia somente de `luks-layer-v1`; portanto, este parâmetro não as reinterpreta nem converte.`session_encryption[N]` | `perchmode=raw perchencrypt=luks`<br>`perchmode=dynfilefs perchencrypt=luks`<br>`perchmode=dynblk perchencrypt=luks` |
| `perchcomp` | Somente na criação | Seleciona a compactação do backend DynBlk para uma nova sessão DynBlk: `none`, `lz4`, `lz4hc`, `lzo`, `lzo-rle`, `zstd`, `deflate`, ou `842`. O codec selecionado do kernel precisa estar disponível. Quando `perchencrypt=luks` envolve DynBlk, MiniOS força a compactação DynBlk para `none`. VMDK não oferece compactação: na inicialização, um codec diferente de`none` é ignorado, com um aviso. | `perchmode=dynblk perchcomp=lz4`<br>`perchmode=dynblk perchcomp=zstd` |
| `perch` | A cada inicialização | Habilita o caminho legado de retomada da persistência. Diferentemente de `perchdir=resume`, não cria automaticamente uma substituição compatível quando não há uma sessão padrão utilizável. | `perch` |
| `toram` | A cada inicialização | Controla a cópia dos dados do sistema MiniOS **do sistema** para RAM. O valor simples `toram` é `full`; `trim` copia a configuração necessária e o conjunto de módulos selecionado, omitindo dados de origem não relacionados. A cópia da persistência é controlada separadamente por `perchtoram`. Quando a persistência é solicitada e `perchtoram` não é especificado, qualquer modo ativo de `toram` define a cópia da persistência como `trim`. Remova a mídia somente depois de confirmar que a origem original, os loops, os mapeamentos e qualquer armazenamento de persistência necessário foram desanexados com sucesso. | `toram`<br>`toram=trim`<br>`toram=full` |
| `perchtoram` | A cada inicialização com persistência | `off` mantém o armazenamento original; `trim` copia a sessão selecionada Raw, DynFileFS, DynBlk, VMDK ou SquashFS; `full` copia todos os contêineres/snapshots compatíveis e os metadados correspondentes. Padrão: `trim` com sistema `toram`, caso contrário, `off`. Essa opção não solicita persistência por si só. Dados nativos não são copiados: uma solicitação nativa bem-sucedida de RAM inicia um novo contêiner vazio, exceto durante a redefinição, que desativa a cópia. As alterações de RAM precisam ser salvas no armazenamento original com permissão de gravação ou como uma nova sessão. Ignorado quando o backend selecionado é o plugin de persistência Ventoy. | `perchtoram=off`<br>`perchtoram=trim`<br>`perchtoram=full` |
Para criação nativa em FAT32/NTFS/exFAT ou quando a verificação POSIX falhar, o initrd dá preferência a DynBlk quando disponível e permitido pelo Secure Boot; caso contrário, usa DynFileFS. Essa alternativa não altera o modo de armazenamento de uma sessão existente. Com um backend do Persistence Plugin selecionado (Ventoy), uma solicitação de persistência usa essa única imagem ext4 em vez de sessões numeradas;`perchdir` as opções de sessão são ignoradas. Consulte [Funcionamento interno da persistência](/reference/boot-process/Persistence-Internals).

Em uma montagem normal, o helper atual DynFileFS converte automaticamente o formato 400 ou 500 para 600 no próprio local se o tamanho da divisão legada for um número par de MiB. Uma divisão com tamanho ímpar em MiB é recusada sem modificações. Nenhum parâmetro de inicialização seleciona os formatos antigos ou habilita a conversão.

### Console, dispositivos e serviços

| Parâmetro | Aplicativo | Descrição | Exemplo |
|---|---|---|---|
| `text` | A cada inicialização | Inicia no modo de console de texto. | `text` |
| `automount` | A cada inicialização | Ativa a montagem automática de dispositivos de armazenamento. | `automount` |
| `noautomount` | Eventos de dispositivos após a inicialização | Faz com que `minios-automount` ignore os eventos de dispositivos, mesmo quando `automount` também está presente. Isso não desativa todas as montagens: o initramfs procura separadamente o texto `automount` (também presente em `noautomount`) ao gerar `/etc/fstab`. | `noautomount` |
| `debug` | A cada inicialização | Ativa diagnósticos adicionais de inicialização. | `debug` |
| `nozram` | A cada inicialização | Desativa o swap zram. | `nozram` |
| `zramsize` | A cada inicialização | Define o tamanho do swap zram em MiB. Se omitido, MiniOS calcula o tamanho com base no total de RAM. | `zramsize=512`<br>`zramsize=2048` |
| `zramcomp` | A cada inicialização | Seleciona `lzo`, `lzo-rle`, `lz4`, `lz4hc`, ou `zstd`; a disponibilidade depende do kernel em execução. Se omitido, o valor padrão do kernel é mantido. | `zramcomp=lzo`<br>`zramcomp=lz4` |
| `default-target` | A cada inicialização | Define o target padrão do systemd. | `default-target=multi-user`<br>`default-target=rescue` |
| `enable-services` | A cada inicialização | Ativa os serviços systemd especificados na inicialização. | `enable-services=ssh,docker`<br>`enable-services=ssh` |
| `disable-services` | A cada inicialização | Desativa os serviços systemd especificados na inicialização. | `disable-services=apache2`<br>`disable-services=nginx` |
| `novirtres` | A cada inicialização | Desativa as alterações automáticas de resolução de tela em máquinas virtuais. O padrão do XFCE é 1280x800. | `novirtres` |
| `virtres` | A cada inicialização | Define a resolução da tela do XFCE em máquinas virtuais. | `virtres=1920x1080`<br>`virtres=1024x768` |

### Configuração ativa após a montagem da raiz

Estas opções são usadas por `live-config`. A tabela usa nomes abreviados; a referência de [configuração ativa](/reference/configuration/live-config) apresenta as `live-config.` grafias correspondentes, as variáveis de configuração e as condições específicas de cada componente. Repassar uma opção não necessariamente executa novamente um componente que já foi concluído em uma sessão persistente.

| Parâmetro | Aplicação | Descrição | Exemplo |
|---|---|---|---|
| `components` | A cada inicialização | Executa somente os componentes de configuração ativa listados, na ordem dos componentes. | `components=hostname,user-setup,sudo` |
| `nocomponents` | A cada inicialização | Executa todos os componentes de configuração ativa, exceto os listados. | `nocomponents=anacron,apport` |
| `hostname` | A cada inicialização | Define o nome do host do sistema. | `hostname=minios` |
| `username` | Configuração inicial | Define o nome de usuário criado para o login automático. | `username=live` |
| `user-default-groups` | Configuração inicial | Define os grupos padrão do usuário criado. | `user-default-groups=audio,cdrom,video` |
| `user-fullname` | Configuração inicial | Define o nome completo do usuário criado. | `user-fullname="MiniOS Live User"` |
| `root-password` | Configuração inicial | Define a senha do root em texto simples. | `root-password=toor` |
| `root-password-crypted` | Configuração inicial | Define a senha do root como um hash crypt. | `root-password-crypted=$y$j9T$...` |
| `user-password` | Configuração inicial | Define a senha do usuário em texto simples. | `user-password=live` |
| `user-password-crypted` | Configuração inicial | Define a senha do usuário como um hash crypt. | `user-password-crypted=$y$j9T$...` |
| `locales` | A cada inicialização | Define uma ou mais localidades do sistema. | `locales=en_US.UTF-8` |
| `timezone` | A cada inicialização | Define o fuso horário do sistema. | `timezone=Europe/Berlin` |
| `keyboard-model` | A cada inicialização | Define o modelo do teclado. | `keyboard-model=pc105` |
| `keyboard-layouts` | A cada inicialização | Define os layouts de teclado, separados por vírgulas. | `keyboard-layouts=us,de` |
| `keyboard-variants` | A cada inicialização | Define as variantes de teclado correspondentes aos layouts, separadas por vírgulas. | `keyboard-variants=,dvorak` |
| `keyboard-options` | A cada inicialização | Define as opções do teclado. | `keyboard-options=grp:alt_shift_toggle` |
| `noroot` | Configuração inicial | Impede que o live-config conceda privilégios de sudo e PolicyKit. | `noroot` |
| `noautologin` | A cada inicialização | Impede que o live-config configure o login automático no console e no ambiente gráfico; a configuração persistente existente não é removida. | `noautologin` |
| `nottyautologin` | A cada inicialização | Impede apenas a configuração do login automático no console; a configuração persistente existente não é removida. | `nottyautologin` |
| `nox11autologin` | A cada inicialização | Impede apenas a configuração do login automático no ambiente gráfico; a configuração persistente existente não é removida. | `nox11autologin` |
| `xorg-driver` | A cada inicialização | Seleciona um driver Xorg em vez de detectá-lo automaticamente. | `xorg-driver=nouveau` |
| `xorg-resolution` | A cada inicialização | Define a resolução do Xorg em vez de detectá-la automaticamente. | `xorg-resolution=1920x1080` |
| `module-mode` | A cada inicialização | Seleciona `simple` ou `merged` [integração de módulos](/reference/configuration/live-config#module-integration-and-package-state). O modo `merged` também atualiza usuários e caches. | `module-mode=merged` |
| `link-user-dirs` | A cada inicialização | Vincula os diretórios de usuário gerenciados à mídia gravável MiniOS. É incompatível com `bind-user-dirs` e indisponível com qualquer `toram` modo ou quando a sessão de persistência ativa está criptografada com LUKS. A criptografia ativa é determinada com base na sessão em execução, não na solicitação de criação de `perchencrypt` . | `link-user-dirs` |
| `bind-user-dirs` | A cada inicialização | Monta por bind os diretórios de usuário gerenciados a partir da mídia gravável MiniOS. Tem as mesmas restrições de `toram` e de criptografia da sessão ativa que `link-user-dirs`. | `bind-user-dirs` |
| `user-dirs-path` | A cada inicialização | Define o local relativo à mídia usado por `link-user-dirs` ou `bind-user-dirs`. Padrão: `/minios/userdata`. | `user-dirs-path=/minios/userdata` |
| `hooks` | A cada inicialização | Busca e executa hooks do sistema de arquivos, da mídia live ou de URLs compatíveis com wget. | `hooks=filesystem`<br>`hooks=http://example.com/script.sh` |

## Considerações de segurança

A linha de comando do kernel é texto simples e normalmente fica visível na configuração do carregador de inicialização, `/proc/cmdline`, e nos diagnósticos. Não inclua segredos reutilizáveis em `root-password=` ou `user-password=`. Prefira os parâmetros correspondentes de `*-crypted` , mas trate como confidenciais os hashes de senha que forem expostos.

Os hooks são executados como código privilegiado durante a inicialização. Um hook `http://` não oferece criptografia de transporte nem autenticação do servidor; portanto, qualquer pessoa capaz de alterar o caminho da rede pode substituí-lo. Use apenas conteúdo e mecanismos de entrega confiáveis; não use um hook HTTP sem autenticação em uma inicialização que exija segurança.

Consulte `man 7 bootparam` para obter informações gerais sobre os parâmetros do kernel Linux.

Para obter informações detalhadas sobre os parâmetros do live-config, consulte [live-config](/reference/configuration/live-config).

Para carregar MiniOS pela rede (PXE e ISO HTTP), consulte [Inicialização pela rede](/reference/boot-process/Network-Boot).

## Parâmetros de cache e registro da sessão persistente

| Parâmetro | Aplicação | Descrição | Exemplo |
|---|---|---|---|
| `log-storage` ou `live-config.log-storage` | Toda inicialização com persistência validada | `persistent` (padrão) ou `volatile`. No modo volátil, o journald usa até 32 MiB e o `/var/log` comum usa um tmpfs de 32 MiB. Os diagnósticos de inicialização são mantidos separadamente; com persistência durável, permanecem no armazenamento. Um sistema de arquivos de log RAM cheio não ocupa espaço adicional no dispositivo USB. | `log-storage=volatile` |
| `apt-cache` ou `live-config.apt-cache` | Toda inicialização com persistência validada | `persistent` (padrão) ou `volatile` para `/var/cache/apt/archives`. O tmpfs tem 256 MiB quando há pelo menos 1 GiB disponível, ou 512 MiB quando há pelo menos 2 GiB disponíveis. O swap que não seja zRAM o desativa; downloads grandes podem esgotá-lo. As listas de repositórios e o estado do dpkg permanecem na camada da sessão. | `apt-cache=volatile` |
| `browser-cache` ou `live-config.browser-cache` | Toda inicialização com persistência validada | `persistent` (padrão) ou `volatile`. Com pelo menos 1 GiB disponível e sem swap que não seja zRAM, os diretórios padrão de cache do navegador do usuário live compartilham um tmpfs de 512 MiB. Uma política gerenciada do Firefox desativa o cache em disco quando não há outro arquivo de política. Perfis e outros caches permanecem na camada da sessão. | `browser-cache=volatile` |

Os três parâmetros de política de armazenamento são analisados por `minios-boot` antes do sistema de inicialização normal, **não** pelo seletor de persistência inicial. Eles não ativam `perch`. Exigem ativação bem-sucedida em armazenamento durável ou em uma sessão RAM gravável com informações de `ram-origin` protegidas; não tornam duráveis as alterações em RAM sem salvá-las. Um initrd compatível anuncia `perch-storage-v1` em `/run/initramfs/etc/minios-initramfs-storage`. O Configurator e `config.conf` oferecem as mesmas opções; consulte [Desempenho](/maintenance-and-recovery/Performance#reduce-cache-and-log-writes-with-perch) para ver limites, precedência e ressalvas sobre a instalação do navegador.
