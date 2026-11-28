# Sigil

**Site oficial:** [Sigil — navegador para Windows e Android experimental](https://wizardneko94.github.io)

Navegador para Windows x64. As versões são públicas; o repositório do código-fonte é privado.

## Windows — versão recomendada: 0.7.4

[Notas e arquivos da versão 0.7.4](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.4)

- [Instalador](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.4/Sigil-0.7.4-instalador-x64.exe)
- [Portátil](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.4/Sigil-0.7.4-portatil-x64.exe)
- [Portátil rápida — ZIP completo](https://github.com/WizardNeko94/sigil-releases/releases/download/v0.7.4/Sigil-0.7.4-portatil-rapido-x64.zip)

A portátil rápida deve ser extraída por inteiro. Abra `Sigil.exe` fora do ZIP, mantendo as pastas `resources`, `locales` e as DLLs.

A 0.7.4 ativa as atualizações automáticas ao migrar cópias antigas e preenche o servidor oficial se estava vazio, no instalado e nos dois portáteis. Servidores personalizados e demais preferências são preservados. Você pode desativar novamente depois da migração.

A [0.7.0](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.0) foi preservada com seus arquivos originais e um aviso sobre incompatibilidades do atualizador corrigidas desde a 0.7.1.

## Android — experimental

[Baixar APK de teste 0.1.0-dev](https://github.com/WizardNeko94/sigil-releases/releases/download/android-v0.1.0-dev/Sigil-Android-0.1.0-dev-arm64.apk) · [Notas e limites](https://github.com/WizardNeko94/sigil-releases/releases/tag/android-v0.1.0-dev)

Para Android 10 ou superior, ARM64. Distribuição experimental para validar no celular; ainda não foi executada em aparelho real nesta validação e não está na Play Store. DNS, logins e estabilidade precisam ser confirmados no aparelho. Não é necessário ADB para baixar e instalar o APK no celular.

## Atualizações do Windows

A 0.7.4 ativa as automáticas ao atualizar versões anteriores, incluindo a 0.7.3, e preenche o servidor oficial quando o endereço está vazio. Um endereço personalizado é mantido. A ativação é única: uma escolha de desativar feita depois da migração é respeitada nas próximas aberturas.

Cópias 0.7.1 ou posteriores que já consultam o servidor oficial podem receber a nova versão automaticamente. Cópias hoje desativadas ou sem servidor precisam receber a 0.7.4 manualmente uma vez; ao abrir, a própria versão nova configura essa opção. A 0.7.0 e anteriores também precisam da atualização manual. Feche todas as janelas e preserve suas configurações antes de instalar ou substituir o portátil.

Fonte oficial:

```text
https://raw.githubusercontent.com/WizardNeko94/sigil-releases/main/updates/stable.json
```

Use **Buscar atualização** nas configurações protegidas para consultar agora. Os pacotes verificados são baixados em segundo plano e preparados para aplicação ao fechar todas as janelas. Isso depende de internet e permissão de escrita na pasta do aplicativo.

O manifesto usa assinatura Ed25519 e os pacotes são conferidos por tamanho e SHA-256. Os executáveis não possuem certificado Authenticode de editor do Windows.

## Código-fonte

O código-fonte do aplicativo fica em repositório privado. Este repositório contém apenas informações da distribuição e o manifesto público. Os arquivos **Source code** gerados automaticamente pelo GitHub representam o conteúdo deste repositório público, sem o projeto do aplicativo.

