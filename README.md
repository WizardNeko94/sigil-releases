# Sigil

**Site oficial:** [Sigil — navegador para Windows e Android experimental](https://wizardneko94.github.io)

Navegador para Windows x64. As versões são públicas; o repositório do código-fonte é privado.

## Windows — versão recomendada: 0.7.1

[Notas e arquivos da versão 0.7.1](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.1)

- [Instalador](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.1/Sigil-0.7.1-instalador-x64.exe)
- [Portátil](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.1/Sigil-0.7.1-portatil-x64.exe)
- [Portátil rápida — ZIP completo](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.1/Sigil-0.7.1-portatil-rapido-x64.zip)

A portátil rápida deve ser extraída por inteiro. Abra `Sigil.exe` fora do ZIP, mantendo as pastas `resources`, `locales` e as DLLs.

A 0.7.1 corrige respostas HTTP comprimidas e redirecionamentos de download no atualizador. A [0.7.0](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.0) foi preservada com seus arquivos originais e um aviso sobre essas incompatibilidades.

## Android — experimental

[Baixar APK de teste 0.1.0-dev](https://github.com/WizardNeko94/sigil-releases/releases/download/android-v0.1.0-dev/Sigil-Android-0.1.0-dev-arm64.apk) · [Notas e limites](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.1.0-dev)

Para Android 10 ou superior, ARM64. Distribuição experimental para validar no celular; ainda não foi executada em aparelho real nesta validação e não está na Play Store. DNS, logins e estabilidade precisam ser confirmados no aparelho. Não é necessário ADB para baixar e instalar o APK no celular.

## Atualizações do Windows

A primeira atualização de uma cópia 0.7.0 ou anterior para 0.7.1 deve ser manual. Feche todas as janelas antes de instalar ou substituir a cópia portátil. Preserve suas configurações.

Depois, em cada cópia, abra as configurações protegidas por senha, habilite as atualizações e salve esta fonte:

```text
https://raw.githubusercontent.com/WizardNeko94/sigil-releases/main/updates/stable.json
```

Use **Verificar atualizações** para consultar. As próximas versões assinadas serão baixadas em segundo plano e preparadas para aplicação ao fechar todas as janelas. Isso depende da fonte configurada, internet e permissão de escrita na pasta do aplicativo; não é uma instalação remota em outros computadores.

O manifesto usa assinatura Ed25519 e os pacotes são conferidos por tamanho e SHA-256. Os executáveis não possuem certificado Authenticode de editor do Windows.

## Código-fonte

O código-fonte do aplicativo fica em repositório privado. Este repositório contém apenas informações da distribuição e o manifesto público. Os arquivos **Source code** gerados automaticamente pelo GitHub representam o conteúdo deste repositório público, sem o projeto do aplicativo.
