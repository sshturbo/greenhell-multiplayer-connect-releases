# Green Hell Multiplayer Connect

Mod independente para a edição Steam de **Green Hell** no PC. Acrescenta a opção **Servidores Dedicados** ao menu **Multijogador**. A prévia permite entrar em um mundo experimental que roda no mesmo computador.

**[Baixar os instaladores da prévia v0.4.0](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.4.0)**

| Plataforma | Arquivo | Validação |
| --- | --- | --- |
| Windows x64 | [GHMC-0.4.0-Windows-x64.exe](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.4.0/GHMC-0.4.0-Windows-x64.exe) | Instalador testado com Mono em Linux. Validação no Windows pendente. |
| Linux x86_64 com Proton | [GHMC-0.4.0-Linux-x86_64.tar.gz](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.4.0/GHMC-0.4.0-Linux-x86_64.tar.gz) | Instalador e cliente testados em Linux com Steam e Proton. |

Os pacotes contêm o **cliente**. Para entrar em uma partida, é preciso ter também o servidor Rust compatível e a ponte de acesso local na mesma máquina. Esses componentes não acompanham o instalador nem estão disponíveis para download aqui. A prévia não oferece partidas pela internet ou LAN, diretório público de servidores ou versões para console. Use um mundo de teste. Apenas parte das ações e do inventário persiste no servidor.

## Antes de instalar

O BepInEx é um carregador de plugins instalado à parte. Ele não acompanha o Green Hell original. Os instaladores desta página verificam a presença dos componentes do BepInEx e instalam apenas o mod. Se a pasta `BepInEx/plugins` ainda não existir, ela será criada na instalação.

1. Tenha o Green Hell original na Steam e abra o jogo pelo menos uma vez. Feche o jogo antes de instalar.
2. Confira a versão compatível, Green Hell **2.9.5**, build Steam **21698250** e build interna **114117**. O instalador confere a versão dos arquivos do jogo.
3. Instale o BepInEx 5 x64 na pasta que contém `GH.exe`. A referência testada foi [BepInEx 5.4.23.6](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6), pacote `BepInEx_win_x64_5.4.23.6.zip`. O jogo usa a versão Windows também no [Proton](https://docs.bepinex.dev/articles/advanced/proton_wine.html). Se já usa BepInEx, preserve sua instalação e seus outros mods.
4. Baixe o instalador acima e compare o SHA-256 com o informado nas [notas da versão](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.4.0). Os instaladores desta prévia não possuem assinatura digital.

## Instalar

**Windows** — Execute o arquivo `.exe`, confira a pasta da Steam, clique em **Verificar** e depois em **Instalar**. É necessário o .NET Framework 4.6 ou superior.

**Linux** — Extraia o arquivo `.tar.gz` e abra **Instalar-GHMC**. Selecione **Instalar** e clique em **Continuar**. A janela usa o Zenity. Se preferir o terminal, execute `./Instalar-GHMC --install` na pasta extraída. O instalador configura o carregador para `GH.exe` no prefixo Proton do jogo.

O mod fica em `BepInEx/plugins/GreenHellMultiplayerConnect.dll`. Abra o jogo pela Steam normalmente. Não são necessários parâmetros de inicialização.

## Entrar em um servidor local

Com o servidor e a ponte já iniciados, abra **Multijogador → Servidores Dedicados → Privados**. Use `127.0.0.1`, a porta do serviço local (padrão `27815`) e a senha, caso o servidor exija. Clique em **Verificar servidor**. A opção **Entrar no jogo** fica disponível após a confirmação.

A conta Steam identifica o personagem no servidor local. A conexão requer a sessão Steam do jogador. Não compartilhe dados de acesso, configurações privadas ou arquivos de mundo.

## Atualizar ou remover

Feche o jogo e abra o instalador outra vez. **Instalar** atualiza versões anteriores reconhecidas e guarda uma cópia em `BepInEx/.ghmc-backups`. **Reverter atualização** no Windows ou **Restaurar versão anterior** no Linux recupera a cópia verificada. **Remover** retira o plugin desta versão. Arquivos desconhecidos são preservados.

## Sobre esta distribuição

O mod é um projeto independente da comunidade, sem vínculo oficial com a Creepy Jar. Os instaladores não incluem o jogo, BepInEx, saves ou o servidor. Os arquivos *Source code* gerados pelo GitHub contêm apenas esta página de instruções.
