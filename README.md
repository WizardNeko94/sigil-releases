# Sigil para Windows

Versão atual: **0.7.9**. [Site oficial e downloads](https://wizardneko94.github.io/#downloads).

A 0.7.9 acrescenta uma barra inferior para baixar vídeo, áudio MP3 e miniatura, com controles separados nas configurações protegidas. Os componentes de mídia são opcionais: baixe uma vez pelo botão “Baixar componentes de vídeo” nas configurações; ocupam cerca de 400 MB em disco. A barra e as permissões de mídia começam desativadas e também respeitam a permissão geral de downloads. A disponibilidade dos formatos depende do site; conteúdos protegidos ou que exigem acesso à conta não são atendidos por esse fluxo.

- [Instalador x64](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.9/Sigil-0.7.9-instalador-x64.exe)
- [Portátil x64](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.9/Sigil-0.7.9-portatil-x64.exe)
- [Portátil rápido x64 — ZIP completo](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.9/Sigil-0.7.9-portatil-rapido-x64.zip)

Quem usa os binários publicados 0.7.2/0.7.3/0.7.4 precisa instalar ou substituir por 0.7.5 ou posterior manualmente uma vez para receber o auxiliar corrigido. Feche todas as janelas e preserve o perfil de configurações. No portátil rápido, extraia todos os arquivos e abra Sigil.exe fora do ZIP.

Na 0.7.5 ou posterior, com atualizações ativadas e a fonte oficial salva, o download ocorre em segundo plano e a aplicação aguarda o fechamento de todas as janelas. O canal estável oferece a 0.7.9.

[Notas e validação da 0.7.9](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.9): os três formatos originais publicados 0.7.8 passaram no ciclo de download em segundo plano, fechamento normal, aplicação e reabertura na 0.7.9 em Windows Sandbox. Foram usados perfis sintéticos e um feed de QA assinado do repositório oficial. A promoção estável usa o mesmo manifesto e os mesmos arquivos. Senha, configurações, ícones e relatório sintéticos foram preservados, com conferência independente de 18 arquivos e nove seeds. A migração 6 → 7 acrescenta somente as quatro permissões de mídia desativadas. As sessões de páginas continuam temporárias por projeto.

As funções anteriores de Copiar/Colar, abertura maximizada, sessões isoladas e escolha do navegador padrão continuam disponíveis. A escolha como navegador padrão é confirmada pelo usuário no Windows e está disponível no instalador; os portáteis não se registram como navegador padrão. Os testes de compatibilidade do ChatGPT de versões anteriores permanecem identificados nas respectivas notas; não foi feito novo teste ao vivo na 0.7.9.

Este repositório público contém a distribuição e os manifestos assinados. O repositório de desenvolvimento e as chaves privadas permanecem privados; os arquivos automáticos “Source code” do GitHub contêm somente este repositório de distribuição.

[Android experimental para validar no celular](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.1.0-dev). O APK não mudou nesta versão Windows.
