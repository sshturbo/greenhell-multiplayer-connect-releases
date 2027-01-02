# Green Hell Multiplayer Connect

Mod independente para a edição Steam de **Green Hell** no PC. Acrescenta a opção **Servidores Dedicados** ao menu **Multijogador**.

Durante a partida dedicada, o canto superior direito mostra apenas **greenhell-multiplayer-connect**. Pressione **F9** para ocultar ou mostrar o nome e **F10** para sair da sessão.

O navegador de servidores atualiza o ping e a ocupação a cada cinco segundos em Públicos, Favoritos e Recentes. A conexão direta usa o nome e a visibilidade confirmados pelo servidor. Salvar um endereço em Privados não altera a visibilidade da sala.

A **versão 0.7.25** volta sozinha ao servidor depois de uma queda e informa a versão do mod ao dono do servidor. Mantém as correções da 0.7.24, para a sessão que caía com muitos animais por perto, e as da pedra grande e dos baús da 0.7.23. Essas mudanças ainda precisam de validação em partida. A lista de servidores públicos já vem configurada. Quem instala pela primeira vez vê os servidores na aba **Públicos** sem editar arquivos. Se você configurou outro endereço em `Directory.Endpoint`, ele é mantido.

A partir da 0.7.23, o próprio jogo avisa quando sai uma atualização do mod, pergunta se você quer baixar e reinicia no final. [Veja como funciona](#atualizar-ou-remover).

O mod também envia o registro dele ao servidor em que você joga. [Veja o que é enviado](#o-que-o-mod-envia-ao-servidor).

O navegador mostra PvE ou PvP nos detalhes da sala. Em uma sala PvE compatível, pressione **F11** para criar um grupo, responder a convites e escolher quem pode usar, editar ou destruir suas construções.

O servidor salva vida, energia, hidratação, nutrientes, sanidade, doenças e ferimentos por personagem nas salas abertas GHMP2 de vinte vagas. Volte com o mesmo perfil. O fôlego momentâneo da corrida continua seguindo o jogo. A atualização não recupera ferimentos nem descobertas que não chegaram ao servidor anterior.

Coletar um cogumelo pode revelar a ficha sem mostrar todos os efeitos. O caderno preserva separadamente as descobertas de consumo, identificação e fervura. O próprio jogo decide o que mostrar.

Use o servidor 0.7.22-rc.1 com o plugin 0.7.25 em todos os PCs. O plugin também entra em servidores 0.7.19. Faça backup completo com a sala vazia e atualize primeiro o servidor. Um mundo usado nesta prévia não abre em um servidor anterior. O novo formato exige restaurar o backup completo e os binários anteriores para reverter. Uma queda pode perder as mudanças de saúde posteriores ao último envio confirmado.

Use a mesma conta, domínio e porta ao voltar. Para abrir o mapa, primeiro encontre uma página no jogo.

A atualização não reconstitui itens que ficaram apenas no cliente antigo. A sincronização de recipientes, fabricação, cozimento, construções e campanha continua parcial.

**Se o mundo ainda usa o formato antigo**, faça uma cópia do mundo, das configurações e dos perfis antes de migrar para vinte vagas. O administrador precisa atualizar o servidor e importar o caderno do mundo. Reverter só o instalador não restaura o mundo.

## Downloads

**[Baixar o instalador v0.7.25 para Windows ou Linux](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.7.25)**

| Plataforma | Download | Requisito do instalador |
| --- | --- | --- |
| Windows x64 | [GHMC-0.7.25-Windows-x64.exe](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.7.25/GHMC-0.7.25-Windows-x64.exe) | .NET Framework 4.6 ou superior |
| Linux x86_64 com Proton | [GHMC-0.7.25-Linux-x86_64.tar.gz](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.7.25/GHMC-0.7.25-Linux-x86_64.tar.gz) | Zenity para a janela gráfica |

Os instaladores contêm apenas o cliente para PC. O administrador hospeda o mundo Rust separadamente. Os jogadores entram pelo endereço informado, sem instalar um servidor no próprio computador.

## Como instalar

1. Abra o Green Hell pela Steam pelo menos uma vez e feche o jogo. Use a versão **2.9.5**, build Steam **21698250**, interna **114117**.
2. Baixe o arquivo do seu sistema e confira o SHA-256 das [notas da versão](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.7.25). Os instaladores desta prévia ainda não têm assinatura digital.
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
.\GHMC-0.7.25-Windows-x64.exe --install --with-bepinex --bepinex-zip ".\BepInEx_win_x64_5.4.23.6.zip"
```

O SHA-256 esperado do ZIP é `6c57a714a892efb4e9e1fef63d608a3391f30ec984031c465404e4ee381a0755`. O instalador recusa arquivos diferentes. O comando `--check` apenas verifica a instalação.

</details>

## Entrar em um servidor remoto

1. Abra o jogo pela Steam e acesse **Multijogador → Servidores Dedicados**. Em **Públicos**, escolha um servidor da lista. Em **Privados**, conecte pelo endereço, inclusive em servidores abertos.
2. Informe o domínio e a porta TCP indicados pelo administrador. O padrão remoto é `27816`. O servidor precisa de certificado TLS válido para o domínio.
3. Em um servidor privado, use a senha individual fornecida pelo administrador. Nunca informe sua senha da Steam. No modo automático, deixe o campo vazio.
4. Clique em **Verificar servidor** e depois em **Entrar no jogo**. Cada jogador precisa de uma conta Steam com o jogo.

O modo privado GHS7 e o modo automático GHMP2 admitem até **20 vagas**. No modo privado, o administrador cadastra cada conta e pode exigir um ticket Steam. O modo automático usa uma chave vinculada ao perfil e não valida a identidade com a Valve. Os modos legados GHMP1 e GHMR1 mantêm os limites de dez e duas vagas, respectivamente.

**Mantenha uma cópia privada do perfil.** No modo automático, para continuar o mesmo personagem em outro PC, transfira a pasta `%LOCALAPPDATA%/GreenHellMultiplayerConnect/Profiles` para o perfil do mesmo usuário. No Proton, procure em `steamapps/compatdata/815370/pfx/drive_c/users/steamuser/AppData/Local/GreenHellMultiplayerConnect/Profiles`. Mantenha o domínio e a porta. Não compartilhe sua chave.

Se o administrador ativou o piloto de recompensas, preserve também a pasta `BepInEx/config/GreenHellMultiplayerConnect/pending`. Se a conexão cair, volte ao mesmo servidor com o mesmo perfil. Uma entrega sem registro suficiente pode ficar bloqueada para evitar duplicação. Guarde os arquivos e avise o administrador antes de tentar recuperar o mundo.

## Entrar em um servidor local

Com o servidor e a ponte já iniciados, abra **Multijogador → Servidores Dedicados → Privados**. Use `127.0.0.1`, a porta do serviço local (padrão `27815`) e a senha, caso o servidor exija. Clique em **Verificar servidor**. A opção **Entrar no jogo** fica disponível após a confirmação.

A conta Steam identifica o personagem no servidor local. A conexão requer a sessão Steam do jogador. Não compartilhe dados de acesso, configurações privadas ou arquivos de mundo.

## Atualizar ou remover

**Pelo jogo.** Uma vez por abertura, o mod procura uma versão nova no GitHub. Se houver, o menu principal pergunta se você quer baixar. Nada é baixado sem a sua confirmação. O arquivo só é aceito com a assinatura do autor do mod. No final, o jogo reinicia sozinho. Se ele não abrir de novo, abra pela Steam. A versão nova já está instalada. Para desligar a procura, use `Check = false` em `[Updates]`, no arquivo `BepInEx/config/local.greenhell.multiplayerconnect.cfg`.

**Pelo instalador.** Quem usa a versão 0.7.22 ou anterior precisa usar o instalador uma vez. Feche o jogo e abra o instalador outra vez. **Instalar** atualiza versões anteriores reconhecidas e guarda uma cópia em `BepInEx/.ghmc-backups`. **Reverter atualização** no Windows ou **Restaurar versão anterior** no Linux recupera a cópia verificada. **Remover** retira o plugin desta versão de `BepInEx/plugins`. O carregador, seus arquivos de configuração, outros mods e os saves são preservados.

## Quando a conexão cai

O jogo volta ao menu e mostra um aviso. Dez segundos depois, entra sozinho no mesmo servidor. **Sim** entra na hora e **Não** fica no menu. Se o servidor ainda não aceitar, o mod tenta até seis vezes. Ele para se a senha mudou, se você foi removido ou se a conexão cair três vezes logo depois de entrar. Sair com F10 não conta como queda.

A senha do servidor fica só na memória e é esquecida quando você sai. Para desligar, use `ReturnAfterFall = false` em `[Servers]`, no arquivo `BepInEx/config/local.greenhell.multiplayerconnect.cfg`.

## O que o mod envia ao servidor

Em servidores 0.7.20-rc.1 ou mais novos, o mod envia ao servidor as linhas que ele escreve em `BepInEx/LogOutput.log`, os erros do jogo, a posição do personagem, o ping, o tamanho da fila de pedidos e a versão do mod. O dono do servidor vê esses dados no painel, e o servidor os guarda por até sete dias. Um aviso aparece na tela durante a entrada. As linhas de outros mods não são enviadas, exceto erros. Antes do envio, o mod oculta nomes de usuário em pastas, SteamIDs, endereços IP, senhas e chaves.

Para não enviar, use `SendLogToServer = false` em `[Diagnostics]`, no arquivo `BepInEx/config/local.greenhell.multiplayerconnect.cfg`, e reinicie o jogo. O servidor continua recebendo a posição, que faz parte da partida, e a versão do mod.

## Sobre esta distribuição

O mod é um projeto independente da comunidade, sem vínculo oficial com a Creepy Jar. Foram testadas vinte conexões simuladas. Ainda falta validar partidas entre computadores com esta versão, a lotação com vinte jogadores reais e a instalação em Windows nativo. Os pacotes não incluem o jogo, o ZIP do BepInEx, saves ou o servidor. Os arquivos *Source code* gerados pelo GitHub contêm apenas esta página de instruções.
