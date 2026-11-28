# Sigil para Windows x64

Repositório público de versões e manifestos assinados. O repositório do código-fonte é privado.

## Versão 0.7.0

A [0.7.0](https://github.com/WizardNeko94/sigil-releases/releases/tag/v0.7.0) está publicada com os três pacotes originais preservados.

**Compatibilidade do atualizador:** o teste com o servidor real encontrou um erro no tratamento do `Content-Length` de respostas gzip. A 0.7.0 pode recusar o manifesto comprimido como `UPDATE_SIZE_INVALID`. A correção 0.7.1 está sendo preparada; o atualizador da 0.7.0 não deve ser considerado funcional neste servidor. O problema não altera os arquivos já publicados nem sua navegação.

A primeira troca para a versão corrigida será manual. Preserve suas configurações e feche todas as janelas antes de substituir arquivos.

## Pacotes

- Instalador: assistente de instalação e atalhos.
- Portátil: executável autoextraível.
- Portátil rápida: extraia todo o ZIP e execute `Sigil.exe` fora do ZIP, mantendo DLLs, `resources` e `locales`.

Os executáveis não possuem certificado Authenticode de editor do Windows.

## Fonte de atualizações

Endereço reservado para as versões assinadas, a usar com o cliente corrigido após validação:

```text
https://raw.githubusercontent.com/WizardNeko94/sigil-releases/main/updates/stable.json
```

Nenhum token ou login do GitHub é necessário no Sigil para baixar versões públicas. A chave privada de publicação não acompanha os repositórios ou binários.
