# Green Hell Multiplayer Connect

Mod independente para a edição Steam de **Green Hell** no PC. Acrescenta a opção **Servidores Dedicados** ao menu **Multijogador**. A prévia permite entrar em um mundo experimental que roda no mesmo computador.

**[Baixar o instalador v0.4.1 para Windows ou Linux](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.4.1)**

O instalador oferece o BepInEx junto com o mod. Se o seu Multiplayer Connect 0.4.0 já funciona, você pode continuar jogando sem reinstalar. A DLL do cliente é a mesma.

| Plataforma | Download | Requisito do instalador |
| --- | --- | --- |
| Windows x64 | [GHMC-0.4.1-Windows-x64.exe](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.4.1/GHMC-0.4.1-Windows-x64.exe) | .NET Framework 4.6 ou superior |
| Linux x86_64 com Proton | [GHMC-0.4.1-Linux-x86_64.tar.gz](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/download/v0.4.1/GHMC-0.4.1-Linux-x86_64.tar.gz) | Zenity para a janela gráfica |

Os pacotes contêm o **cliente**. Para entrar em uma partida, é preciso ter também o servidor Rust compatível e a ponte de acesso local na mesma máquina. Esses componentes não acompanham o instalador nem estão disponíveis para download aqui. A prévia não oferece partidas pela internet ou LAN, diretório público de servidores ou versões para console. Use um mundo de teste. Apenas parte das ações e do inventário persiste no servidor.

## Como instalar

1. Abra o Green Hell pela Steam pelo menos uma vez e feche o jogo. Use a versão **2.9.5**, build Steam **21698250**, interna **114117**.
2. Baixe o arquivo do seu sistema e confira o SHA-256 das [notas da versão](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.4.1). Os instaladores desta prévia ainda não têm assinatura digital.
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
.\GHMC-0.4.1-Windows-x64.exe --install --with-bepinex --bepinex-zip ".\BepInEx_win_x64_5.4.23.6.zip"
```

O SHA-256 esperado do ZIP é `6c57a714a892efb4e9e1fef63d608a3391f30ec984031c465404e4ee381a0755`. O instalador recusa arquivos diferentes. O comando `--check` apenas verifica a instalação.

</details>

## Entrar em um servidor local

Com o servidor e a ponte já iniciados, abra **Multijogador → Servidores Dedicados → Privados**. Use `127.0.0.1`, a porta do serviço local (padrão `27815`) e a senha, caso o servidor exija. Clique em **Verificar servidor**. A opção **Entrar no jogo** fica disponível após a confirmação.

A conta Steam identifica o personagem no servidor local. A conexão requer a sessão Steam do jogador. Não compartilhe dados de acesso, configurações privadas ou arquivos de mundo.

## Atualizar ou remover

Feche o jogo e abra o instalador outra vez. **Instalar** atualiza versões anteriores reconhecidas e guarda uma cópia em `BepInEx/.ghmc-backups`. **Reverter atualização** no Windows ou **Restaurar versão anterior** no Linux recupera a cópia verificada. **Remover** retira o plugin desta versão de `BepInEx/plugins`. O carregador, seus arquivos de configuração, outros mods e os saves são preservados.

## Sobre esta distribuição

O mod é um projeto independente da comunidade, sem vínculo oficial com a Creepy Jar. A DLL do cliente foi testada no jogo em Linux com Steam e Proton. O instalador Windows foi testado no Mono em Linux. Ainda falta validar a experiência em Windows nativo. Os pacotes não incluem o jogo, o ZIP do BepInEx, saves ou o servidor. Os arquivos *Source code* gerados pelo GitHub contêm apenas esta página de instruções.
