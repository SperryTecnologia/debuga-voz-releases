[English](../en/upgrade.md) · [Voltar ao README](../../README.pt-BR.md)

# Atualização

> [!IMPORTANT]
> **Rascunho.** O instalador ainda não foi lançado. Os comandos e caminhos desta página mostram o procedimento previsto e vão mudar antes da primeira versão. Não os execute.

As atualizações são aplicadas pelo cliente no próprio servidor. A Sperry Tecnologia entrega as versões e orienta a aplicação, conforme a proposta.

## Passos previstos

1. Leia as notas da versão em [CHANGELOG.md](../../CHANGELOG.md). Procure passos marcados como **Ação necessária**.
2. Faça o backup do servidor, como previsto para a sua instalação. Guarde-o fora do servidor.
3. Baixe e confira a nova versão. Veja [Conferência dos pacotes](verify.md).
4. Aplique a atualização em horário combinado, fora do expediente.
5. Faça ligações de teste: de ramal para ramal e, se estiver ligado, o atendimento com IA.
6. Se algo falhar, siga [Retorno de versão](rollback.md).

```sh
# Ilustrativo. O instalador ainda não existe.
sudo ./debuga-voz-install.sh --upgrade
```

## Números de versão

As versões vão seguir o versionamento semântico: `MAIOR.MENOR.CORREÇÃO`. Uma mudança no número `MAIOR` pode exigir passos manuais, que as notas da versão vão listar.
