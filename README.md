# Sigil

**Site oficial:** [Sigil — navegador para Windows e Android experimental](https://wizardneko94.github.io)

Navegador para Windows x64. As versões são públicas; o repositório do código-fonte é privado.

## Windows — versão recomendada: 0.7.3

[Notas e arquivos da versão 0.7.3](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.3)

- [Instalador](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.3/Sigil-0.7.3-instalador-x64.exe)
- [Portátil](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.3/Sigil-0.7.3-portatil-x64.exe)
- [Portátil rápida — ZIP completo](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.3/Sigil-0.7.3-portatil-rapido-x64.zip)

A portátil rápida deve ser extraída por inteiro. Abra `Sigil.exe` fora do ZIP, mantendo as pastas `resources`, `locales` e as DLLs.

A 0.7.3 corrige o preenchimento do servidor oficial ao atualizar cópias antigas que estavam com o endereço vazio, inclusive a 0.7.2. A correção vale para o instalado e os dois portáteis e preserva servidores personalizados e a escolha de manter as atualizações desativadas. Os ícones personalizados da tela inicial e o botão **Buscar atualização** continuam disponíveis.

A [0.7.0](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.0) foi preservada com seus arquivos originais e um aviso sobre incompatibilidades do atualizador corrigidas desde a 0.7.1.

## Android — experimental

[Baixar APK de teste 0.1.0-dev](https://github.com/WizardNeko94/sigil-releases/releases/download/android-v0.1.0-dev/Sigil-Android-0.1.0-dev-arm64.apk) · [Notas e limites](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.1.0-dev)

Para Android 10 ou superior, ARM64. Distribuição experimental para validar no celular; ainda não foi executada em aparelho real nesta validação e não está na Play Store. DNS, logins e estabilidade precisam ser confirmados no aparelho. Não é necessário ADB para baixar e instalar o APK no celular.

## Atualizações do Windows

A 0.7.3 preenche automaticamente o servidor oficial quando ele estava vazio nas configurações de uma versão anterior, inclusive a 0.7.2. Isso vale para o instalado, o portátil autoextraível e o portátil rápido. Fontes personalizadas e a escolha de manter as atualizações desativadas são preservadas.

Cópias 0.7.1 e 0.7.2 com a fonte oficial habilitada e salva podem receber a 0.7.3 automaticamente. Uma cópia sem servidor precisa receber a 0.7.3 manualmente uma vez; ao abrir, o endereço será preenchido. A 0.7.0 e anteriores também precisam da atualização manual. Feche todas as janelas e preserve suas configurações antes de instalar ou substituir o portátil.

Fonte oficial:

```text
https://raw.githubusercontent.com/WizardNeko94/sigil-releases/main/updates/stable.json
```

Nas configurações protegidas, ative as atualizações e salve se estavam desativadas. Use **Buscar atualização** para consultar agora. Os pacotes verificados são baixados em segundo plano e preparados para aplicação ao fechar todas as janelas. Isso depende de internet e permissão de escrita na pasta do aplicativo.

O manifesto usa assinatura Ed25519 e os pacotes são conferidos por tamanho e SHA-256. Os executáveis não possuem certificado Authenticode de editor do Windows.

## Código-fonte

O código-fonte do aplicativo fica em repositório privado. Este repositório contém apenas informações da distribuição e o manifesto público. Os arquivos **Source code** gerados automaticamente pelo GitHub representam o conteúdo deste repositório público, sem o projeto do aplicativo.

