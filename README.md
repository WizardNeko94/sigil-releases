# Sigil para Windows x64

Repositório público de versões e manifestos assinados. O código-fonte é mantido em repositório privado.

## Downloads

Baixe o instalador, portátil autoextraível ou ZIP portátil rápido na [versão 0.7.0](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.0).

Feche todas as janelas antes de instalar ou substituir arquivos. Preserve as configurações existentes. No portátil rápido, extraia todo o ZIP e execute `Sigil.exe` fora do ZIP, mantendo DLLs, `resources` e `locales`.

Os executáveis desta versão não possuem certificado Authenticode de editor do Windows.

## Atualizações

A primeira troca de 0.6.9 ou anterior para 0.7.0 é manual. Na 0.7.0, abra as configurações protegidas, habilite atualizações, salve a fonte abaixo e use **Verificar atualizações**:

```text
https://raw.githubusercontent.com/WizardNeko94/sigil-releases/main/updates/stable.json
```

Com o manifesto publicado e a fonte configurada, as próximas versões assinadas são baixadas em segundo plano e preparadas para aplicação ao fechar todas as janelas. O Sigil verifica assinatura Ed25519, SHA-256, tamanho, versão e variante do pacote. Pastas precisam permitir escrita; arquivos travados podem adiar a aplicação.

Nenhum token ou login do GitHub é necessário no navegador para baixar as versões públicas.
