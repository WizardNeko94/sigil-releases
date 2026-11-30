# Sigil para Windows

Versão atual: **0.7.8**. [Site oficial e downloads](https://wizardneko94.github.io/#downloads).

Inclui Copiar e Colar no menu de contexto, abertura maximizada e botão nas configurações protegidas para escolher o navegador padrão no Windows. Ajusta a compatibilidade do ChatGPT e a autenticação nativa por chave de segurança; corrige a abertura de links quando o navegador já está aberto.

- [Instalador x64](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.8/Sigil-0.7.8-instalador-x64.exe)
- [Portátil x64](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.8/Sigil-0.7.8-portatil-x64.exe)
- [Portátil rápido x64 — ZIP completo](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.8/Sigil-0.7.8-portatil-rapido-x64.zip)

Quem usa os binários publicados 0.7.2/0.7.3/0.7.4 precisa instalar ou substituir por 0.7.5 ou posterior manualmente uma vez para receber o auxiliar corrigido. Feche todas as janelas e preserve o perfil de configurações. No portátil rápido, extraia todos os arquivos e abra Sigil.exe fora do ZIP.

Na 0.7.5 ou posterior, com atualizações ativadas e a fonte oficial salva, o download ocorre em segundo plano e a aplicação aguarda o fechamento de todas as janelas. O canal estável oferece a 0.7.8.

[Notas e validação da 0.7.8](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.8): os três formatos originais publicados 0.7.6 passaram no ciclo de download, fechamento normal, aplicação e reabertura na 0.7.8 em Windows Sandbox. Foram usados perfis sintéticos e um feed de QA assinado do repositório oficial; o canal estável entrega o mesmo manifesto e os mesmos arquivos. Senha, configurações, ícones e relatório sintéticos foram preservados, com conferência independente de 18 arquivos. As sessões de páginas continuam temporárias por projeto.

A escolha como navegador padrão precisa ser confirmada pelo usuário no Windows e está disponível no instalador. Os portáteis não se registram como navegador padrão. A restrição WebAuthn cobre o caminho nativo do Windows e não todos os avisos do sistema. A compatibilidade do ChatGPT foi testada ao vivo na candidata 0.7.7; a 0.7.8 mantém os mesmos componentes de navegação e segurança verificados.

Este repositório público contém a distribuição e os manifestos assinados. O repositório de desenvolvimento e as chaves privadas permanecem privados; os arquivos automáticos “Source code” do GitHub contêm somente este repositório de distribuição.

[Android experimental para validar no celular](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.1.0-dev). O APK não mudou nesta versão Windows.
