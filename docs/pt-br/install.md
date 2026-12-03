[English](../en/install.md) · [Voltar ao README](../../README.pt-BR.md)

# Instalação

> [!IMPORTANT]
> **Rascunho.** O instalador ainda não foi lançado. Os comandos e caminhos desta página mostram o procedimento previsto e vão mudar antes da primeira versão. Não os execute.

O Debuga Voz roda no seu próprio servidor ou máquina virtual Ubuntu. Haverá dois jeitos de instalar:

- **Laboratório e estudo.** Qualquer pessoa baixa a versão deste repositório e instala num servidor de teste, seguindo este guia.
- **Implantação em empresa (Debuga Voz Local).** Instalado na rede da empresa depois de uma avaliação técnica da Sperry Tecnologia, com suporte conforme a proposta.

## Antes de começar

- Um servidor ou máquina virtual Ubuntu dedicado. Versões suportadas e dimensionamento: publicados com a primeira versão.
- Acesso de administrador (`sudo`) nesse servidor.
- A impressão digital da chave de versões, conferida como descrito em [Conferência dos pacotes](verify.md).

## Passos previstos

1. Baixe o instalador e os arquivos `SHA256SUMS` e `SHA256SUMS.asc` da versão.
2. Confira a assinatura e os códigos. Veja [Conferência dos pacotes](verify.md).
3. Execute o instalador. Nas implantações em empresa, informe também o código de acesso emitido no portal do cliente.
4. Preencha a configuração. Veja [Exemplos de configuração](configuration.md).
5. Faça ligações de teste entre ramais antes de conectar qualquer operadora.

```sh
# Ilustrativo. O instalador ainda não existe.
sha256sum --check --ignore-missing SHA256SUMS
sudo ./debuga-voz-install.sh
```

## O que o instalador não vai fazer

- Não vai enviar a sua configuração, dados de chamadas ou credenciais para o repositório público.
- Não vai liberar ligações para fora. As ligações de saída são bloqueadas por padrão.
- Não vai gravar nem transcrever ligações. Hoje o Debuga Voz não grava áudio nem guarda transcrição.
