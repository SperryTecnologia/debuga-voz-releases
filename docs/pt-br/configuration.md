[English](../en/configuration.md) · [Voltar ao README](../../README.pt-BR.md)

# Exemplos de configuração

> [!IMPORTANT]
> **Rascunho.** O instalador ainda não foi lançado. Os comandos e caminhos desta página mostram o procedimento previsto e vão mudar antes da primeira versão. Não os execute.

Os arquivos em [examples/](../../examples/) mostram o tipo de informação de que uma instalação do Debuga Voz precisa. Todos os dados são fictícios:

- Endereços usam as faixas de documentação `192.0.2.0/24` e `198.51.100.0/24` (RFC 5737).
- Domínios usam `example.com` (RFC 2606).
- Números de telefone, ramais e nomes são inventados.
- Segredos aparecem como `<CHANGE-ME>` e nunca são preenchidos.

O formato final do arquivo é definido pelo instalador e será documentado com a primeira versão.

## O que uma configuração cobre

| Área | Exemplos de ajustes |
|---|---|
| Empresa | Nome, fuso horário, expediente, feriados |
| Ramais | Número, nome, senha do aparelho (gerada no servidor) |
| Grupos de toque | Membros, ordem de toque (em sequência ou todos ao mesmo tempo) |
| Contingência | Ramal de plantão ou mensagem de aviso |
| Atendimento com IA | Ligado ou desligado, para a central inteira |
| Operadora | Tronco SIP, depois de homologada a operadora |

Nunca coloque uma configuração real em um repositório público, nem em uma cópia sua deste.
