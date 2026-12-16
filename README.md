# Sigil para Windows

Versão estável **0.8.19** para Windows x64 · [Notas da versão](https://github.com/WizardNeko94/sigil-releases/releases/tag/windows-v0.8.19)

O Sigil usa menos memória ao abrir várias páginas do mesmo site e ao carregar a página inicial com muitos ícones. Cada sessão mantém seus dados separados.

Escolha nas configurações se quer exibir os controles de sessões e de divisão de páginas. Para dividir a tela, abra duas abas e clique em **Dividir ou reunir páginas**.

Na versão 0.8.19, o Sigil só verifica automaticamente se há atualizações ao abrir o navegador. Quando encontra uma nova versão, baixa o pacote em segundo plano e aplica a atualização depois que você fecha todas as janelas do Sigil.

O Sigil não inicia com o Windows nem cria tarefas agendadas. O instalador da 0.8.19 remove a entrada de inicialização automática da versão anterior instalada na mesma conta do Windows.

Corrigimos a busca manual. Em **Configurações → Atualizações do Sigil**, clique em **Buscar e atualizar** para conferir se há uma nova versão. Nesse painel você também pode desligar a busca automática, que vem ativada por padrão. Se você já a desativou, o Sigil mantém sua escolha.

## Downloads para Windows x64

- [Instalador](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.19/Sigil-0.8.19-instalador-x64.exe) · 451,5 MB
- [Portátil EXE](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.19/Sigil-0.8.19-portatil-x64.exe) · 451,2 MB
- [Portátil rápido ZIP](https://github.com/WizardNeko94/sigil-releases/releases/download/windows-v0.8.19/Sigil-0.8.19-portatil-rapido-x64.zip) · 463,7 MB

**Usa a 0.8.17 ou a 0.8.18 instalada?** Feche o Sigil e execute o instalador da 0.8.19 uma única vez. Ele substitui a instalação anterior da mesma conta do Windows e mantém suas configurações. Não é preciso desinstalar antes. Se a 0.8.17 pedir o gerenciador, abra diretamente o novo instalador.

**Usa um portátil?** Feche o Sigil e substitua o pacote antigo pela edição portátil da 0.8.19. Execute o EXE de extração ou descompacte o ZIP em uma pasta nova com permissão de gravação. Abra **Sigil.exe** nessa pasta. Se usava um atalho, aponte-o para o novo arquivo.

Se o Sigil foi instalado para **todos os usuários** do computador, o administrador precisa remover essa instalação em **Aplicativos instalados** antes de executar o novo instalador.

O Sigil verifica a assinatura das informações de atualização e confere o arquivo baixado antes de aplicá-lo. Os executáveis ainda não têm assinatura digital do Windows.

[Manifesto assinado para Windows](updates/windows-v1.json)

## Android

O APK **0.5.10-dev** é experimental e está disponível para teste em aparelhos ARM64. Abra o menu de três pontos e toque em Site Confiável. Digite ou cole o link no formulário oficial para consultá-lo. Feche o painel pelo X ou pelo botão Voltar para retomar a navegação. [Baixar APK](https://github.com/WizardNeko94/sigil-releases/releases/download/android-v0.5.10-dev/Sigil-Android-0.5.10-dev-unificado-arm64.apk) · [Notas da versão Android](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.5.10-dev)

A [página oficial do Sigil](https://wizardneko94.github.io/) reúne os downloads das duas plataformas. Este repositório público contém os pacotes de distribuição e os manifestos de atualização. O código-fonte do navegador fica no repositório privado.
