# Sigil para Windows

Versão estável **0.8.22** para Windows x64 · [Notas da versão](https://github.com/WizardNeko94/sigil-releases/releases/tag/windows-v0.8.22)

O Sigil 0.8.22 corrige o erro 12 que podia interromper a instalação no Windows 10 e 11 quando o nome da pasta do usuário continha espaços. O instalador preserva as configurações em atualizações compatíveis.

## Outras novidades

- Em **Configurações → Atalhos da tela inicial**, importe ou exporte até 24 atalhos em TXT.
- Ao salvar alterações nas configurações, o Sigil reinicia e reabre as abas da web e as divisões de tela. Você pode precisar entrar de novo nos sites. Fechar o navegador normalmente continua encerrando a sessão privada.
- O miniplayer mantém a página aberta e o vídeo sobre as outras janelas, mesmo com o navegador minimizado.
- A abertura de novas sessões foi otimizada.

## Downloads para Windows x64

- [Instalador](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.22/Sigil-0.8.22-instalador-x64.exe) · 451,5 MB
- [Portátil EXE](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.22/Sigil-0.8.22-portatil-x64.exe) · 451,2 MB
- [Portátil ZIP](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.22/Sigil-0.8.22-portatil-rapido-x64.zip) · 463,7 MB

Escolha o instalador para instalar o Sigil na sua conta do Windows. Se preferir usar o portátil, execute o EXE para extrair os arquivos ou descompacte o ZIP em uma pasta com permissão de gravação. Os dois formatos oferecem o mesmo navegador.

## Como atualizar

Se a busca automática estiver ativada em uma versão compatível, abra o Sigil com acesso à internet e aguarde o download. O canal das edições antigas também oferece a 0.8.22. Feche todas as janelas para que a atualização possa ser aplicada. O Sigil não inicia com o Windows nem cria tarefas agendadas.

Se você já desinstalou o Sigil, use o instalador acima. As versões 0.8.17 e 0.8.18 avisam sobre a atualização e exigem instalação manual uma vez. Para atualizar essas versões, ou se o aviso da 0.8.18 persistir em uma instalação mais antiga, feche o Sigil e execute o instalador 0.8.22 na mesma conta do Windows. Não apague as pastas do programa. Se você usa um portátil e precisa atualizar manualmente, extraia o novo pacote em outra pasta e abra o Sigil.exe dessa pasta.

Se a instalação anterior foi feita para todos os usuários do computador, peça ao administrador para removê-la em **Aplicativos instalados** antes de instalar a nova versão.

O Sigil verifica a assinatura do manifesto de atualização e o SHA-256 do arquivo baixado. Os executáveis ainda não têm assinatura digital do Windows.

[Manifesto assinado para Windows](updates/windows-v1.json)

## Android

O APK **0.5.10-dev** é experimental e está disponível para teste em aparelhos ARM64. Abra o menu de três pontos e toque em Site Confiável. Digite ou cole o link no formulário oficial para consultá-lo. Feche o painel pelo X ou pelo botão Voltar para retomar a navegação. [Baixar APK](https://github.com/WizardNeko94/sigil-releases/releases/download/android-v0.5.10-dev/Sigil-Android-0.5.10-dev-unificado-arm64.apk) · [Notas da versão Android](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.5.10-dev)

A [página oficial do Sigil](https://wizardneko94.github.io/) reúne os downloads das duas plataformas. Este repositório público contém os pacotes de distribuição e os manifestos de atualização. O código-fonte do navegador fica no repositório privado.
