[English](../en/rollback.md) · [Voltar ao README](../../README.pt-BR.md)

# Retorno de versão

> [!IMPORTANT]
> **Rascunho.** O instalador ainda não foi lançado. Os comandos e caminhos desta página mostram o procedimento previsto e vão mudar antes da primeira versão. Não os execute.

Cada atualização é planejada com um caminho de volta para a versão anterior. O retorno restaura a versão anterior e a configuração guardada antes da atualização.

## Quando voltar

- As chamadas internas entre ramais param de funcionar depois de uma atualização.
- A central não sobe.
- As notas da versão ou a Sperry Tecnologia recomendam.

## Passos previstos

1. Interrompa a atualização, se ela ainda estiver em andamento, e anote o que viu.
2. Restaure a versão anterior com o instalador.
3. Se a configuração estiver danificada, restaure o backup feito antes da atualização.
4. Faça ligações de teste entre ramais.
5. Conte à Sperry Tecnologia o que aconteceu, pelo canal de suporte combinado na proposta.

```sh
# Ilustrativo. O instalador ainda não existe.
sudo ./debuga-voz-install.sh --rollback
```

O retorno é planejado para manter o histórico de chamadas e o backup que usou.
