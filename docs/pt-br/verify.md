[English](../en/verify.md) · [Voltar ao README](../../README.pt-BR.md)

# Conferência dos pacotes

> [!IMPORTANT]
> **Rascunho.** O instalador ainda não foi lançado. Os comandos e caminhos desta página mostram o procedimento previsto e vão mudar antes da primeira versão. Não os execute.

Cada versão vai publicar um arquivo `SHA256SUMS` com o código SHA-256 de cada arquivo da versão, e um arquivo `SHA256SUMS.asc` com a assinatura OpenPGP feita com a chave de versões do Debuga Voz.

Você confere duas coisas:

1. A assinatura prova que o `SHA256SUMS` foi feito pela Sperry Tecnologia.
2. Os códigos provam que os arquivos baixados são os mesmos do `SHA256SUMS`.

## A chave de versões

- Chave pública: [keys/](../../keys/)
- Impressão digital: publicada com a primeira versão, em três lugares: este repositório, o portal do cliente e o site do Debuga Voz. Instale só se as três forem iguais.

## Comandos previstos

```sh
gpg --import keys/debuga-voz-release.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

O `gpg --verify` precisa informar uma assinatura válida da chave de versões. O `sha256sum` precisa informar `OK` para cada arquivo baixado. Se algum falhar, não instale e relate como descrito em [SECURITY.pt-BR.md](../../SECURITY.pt-BR.md).

## Se a chave mudar

Uma chave nova é anunciada no [CHANGELOG.md](../../CHANGELOG.md), com assinatura da chave antiga, antes de ser usada. Uma chave que apareça sem esse aviso não deve ser aceita.
