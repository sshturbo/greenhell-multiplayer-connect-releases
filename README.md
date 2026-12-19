# Green Hell Multiplayer Connect

Mod independente para a edição Steam de **Green Hell** no PC. Acrescenta a opção **Servidores Dedicados** ao menu **Multijogador**.

Durante a partida dedicada, o canto superior direito mostra apenas **greenhell-multiplayer-connect**. Pressione **F9** para ocultar ou mostrar o nome e **F10** para sair da sessão.

A prévia inclui melhorias no caderno, inventário e construções em mundos compatíveis. O progresso persistente depende dos recursos habilitados no servidor. Use um mundo de teste.

## Testar a versão 0.6.2 em dois computadores

1. Instale a versão 0.6.2 nos dois computadores com o jogo fechado. Cada pessoa precisa de uma conta Steam com o jogo.
2. Abra pela Steam e acesse **Multijogador → Servidores Dedicados → Privados** para conectar pelo endereço, inclusive em servidores sem senha.
3. Informe o domínio fornecido pelo administrador e a porta TCP, normalmente `27816`. Em servidores GHMP1, deixe a senha vazia. No modo privado GHMR1, use a senha individual do servidor.
4. Clique em **Verificar servidor** e em **Entrar no jogo**. Repita no outro computador. O servidor Rust precisa estar em execução com um certificado TLS válido para o domínio.

O modo automático GHMP1 admite até **10 jogadores simultâneos**. O personagem acompanha o SteamID e uma chave criada pelo mod na primeira instalação que entrar. O servidor salva posição, itens suportados e equipamento. O chão e os recipientes do mundo são compartilhados. A persistência é parcial. Use uma cópia de teste.

**Guarde sua chave de perfil.** Para continuar o mesmo personagem em outro PC, transfira de forma privada a pasta `%LOCALAPPDATA%/GreenHellMultiplayerConnect/Profiles` para o perfil do mesmo usuário. No Proton, procure em `steamapps/compatdata/815370/pfx/drive_c/users/steamuser/AppData/Local/GreenHellMultiplayerConnect/Profiles`. Use sempre o mesmo domínio e porta. Sem a chave, o servidor recusará o acesso a um personagem já vinculado. Cada jogador deve manter sua própria chave em segredo.

O servidor ainda não confirma o SteamID com a Valve. Um cliente alterado pode reivindicar uma identidade ainda livre no primeiro acesso. A versão privada GHMR1 continua com duas vagas e cadastro manual. O mod não permite entrar por IP em um lobby comum da Steam.

## Downloads

**[Baixar o instalador v0.6.2 para Windows ou Linux](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.6.2)**

| Plataforma | Download | Requisito do instalador |
| --- | --- | --- |
| Windows x64 | [GHMC-0.6.2-Windows-x64.exe](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.6.2/GHMC-0.6.2-Windows-x64.exe) | .NET Framework 4.6 ou superior |
| Linux x86_64 com Proton | [GHMC-0.6.2-Linux-x86_64.tar.gz](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.6.2/GHMC-0.6.2-Linux-x86_64.tar.gz) | Zenity para a janela gráfica |

Os instaladores contêm apenas o cliente para PC. O administrador hospeda o mundo Rust separadamente. Os jogadores entram pelo endereço informado, sem instalar um servidor no próprio computador.

## Como instalar

1. Abra o Green Hell pela Steam pelo menos uma vez e feche o jogo. Use a versão **2.9.5**, build Steam **21698250**, interna **114117**.
2. Baixe o arquivo do seu sistema e confira o SHA-256 das [notas da versão](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.6.2). Os instaladores desta prévia ainda não têm assinatura digital.
3. No **Windows**, execute o arquivo `.exe`. No **Linux**, extraia o `.tar.gz` e abra `Instalar-GHMC`.
4. Confira a pasta do Green Hell e escolha **Instalar**. Se o BepInEx estiver ausente, autorize o download na própria janela. Aguarde a confirmação de que a instalação terminou.
5. Abra o jogo pela Steam normalmente. O instalador Linux configura o carregamento de `winhttp` para `GH.exe` no Proton. Não é preciso alterar os parâmetros de inicialização.

### O que acontece com o BepInEx?

O BepInEx carrega o mod quando o jogo abre. Ele não vem com o Green Hell original. Na primeira instalação, o programa baixa o [pacote oficial 5.4.23.6 para Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) diretamente do GitHub após sua confirmação. O jogo de Windows também usa esse pacote no [Linux com Proton](https://docs.bepinex.dev/articles/advanced/proton_wine.html). O instalador confere o tamanho e o SHA-256 do ZIP antes de extrair os arquivos necessários.

Se o BepInEx compatível já estiver instalado, o programa usa os arquivos existentes. Se encontrar um carregador incompleto, desativado ou conflitante, ele interrompe a instalação. Preserve sua pasta de mods e confira a mensagem antes de tentar novamente.

<details>
<summary>Instalar pelo terminal ou usar um ZIP já baixado</summary>

Na pasta extraída do Linux, use `./Instalar-GHMC --install --with-bepinex` para autorizar a instalação do carregador se ele estiver ausente. Para instalar sem baixar outro arquivo, coloque o [ZIP oficial](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.6/BepInEx_win_x64_5.4.23.6.zip) na mesma pasta e use o comando do seu sistema.

**Linux**

```bash
./Instalar-GHMC --install --with-bepinex --bepinex-zip "./BepInEx_win_x64_5.4.23.6.zip"
```

**Windows PowerShell**

```powershell
.\GHMC-0.6.2-Windows-x64.exe --install --with-bepinex --bepinex-zip ".\BepInEx_win_x64_5.4.23.6.zip"
```

O SHA-256 esperado do ZIP é `6c57a714a892efb4e9e1fef63d608a3391f30ec984031c465404e4ee381a0755`. O instalador recusa arquivos diferentes. O comando `--check` apenas verifica a instalação.

</details>

## Entrar em um servidor local

Com o servidor e a ponte já iniciados, abra **Multijogador → Servidores Dedicados → Privados**. Use `127.0.0.1`, a porta do serviço local (padrão `27815`) e a senha, caso o servidor exija. Clique em **Verificar servidor**. A opção **Entrar no jogo** fica disponível após a confirmação.

A conta Steam identifica o personagem no servidor local. A conexão requer a sessão Steam do jogador. Não compartilhe dados de acesso, configurações privadas ou arquivos de mundo.

## Atualizar ou remover

Feche o jogo e abra o instalador outra vez. **Instalar** atualiza versões anteriores reconhecidas e guarda uma cópia em `BepInEx/.ghmc-backups`. **Reverter atualização** no Windows ou **Restaurar versão anterior** no Linux recupera a cópia verificada. **Remover** retira o plugin desta versão de `BepInEx/plugins`. O carregador, seus arquivos de configuração, outros mods e os saves são preservados.

## Sobre esta distribuição

O mod é um projeto independente da comunidade, sem vínculo oficial com a Creepy Jar. O suporte a dez vagas foi testado com clientes de protocolo. A validação com dez jogos abertos e a instalação em Windows nativo continuam pendentes. Os pacotes não incluem o jogo, o ZIP do BepInEx, saves ou o servidor. Os arquivos *Source code* gerados pelo GitHub contêm apenas esta página de instruções.
