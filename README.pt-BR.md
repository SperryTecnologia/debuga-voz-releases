<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/debuga-voz-hero-compact-pt.svg" />
    <img src="assets/debuga-voz-hero-pt.svg" alt="Debuga Voz: central telefônica com atendente por voz com IA que atende, identifica quem liga e direciona a ligação. Em breve." width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="#o-produto"><b>Produto</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#progresso"><b>Progresso</b></a> ·
  <a href="#documentação"><b>Documentação</b></a> ·
  <a href="https://voz.debuga.ai"><b>voz.debuga.ai</b></a>
  <br />
  <a href="README.md">English</a> · Português (Brasil)
</p>

> [!NOTE]
> **Em breve.** O Debuga Voz ainda não foi lançado. Esta página mostra o produto completo e, em [Progresso](#progresso), exatamente o que já funciona hoje. Atualizamos a cada parte comprovada.

## O produto

**Uma central telefônica para a empresa inteira.**<br />
Ramais, grupos de toque, horários com feriados e contingência quando ninguém atende.

**Uma atendente por voz com IA, se você quiser.**<br />
Ela atende em português, identifica quem liga (uma empresa, um escritório ou uma pessoa) e direciona a ligação para o ramal certo. Você escolhe: a IA atende primeiro, ou as ligações vão direto aos ramais.

**Seu servidor, sua rede.**<br />
O Debuga Voz roda no seu próprio servidor ou máquina virtual Ubuntu. A configuração e os dados das ligações ficam com você.

**Seguro por padrão.**<br />
Ligações para fora vêm bloqueadas. As ligações não são gravadas nem transcritas.

**Versões que você confere.**<br />
Cada versão vai sair com códigos SHA-256 assinados pela Sperry Tecnologia, para você provar que o que instala é o que publicamos.

## Download

<img src="assets/status/development-pt.svg" height="22" align="absmiddle" alt="Em desenvolvimento:" /> **Em breve.** A primeira versão será publicada aqui, em **Releases**, quando todos os itens de [Progresso](#progresso) estiverem prontos, inclusive ligações de uma operadora real. Nada pela metade será publicado como versão.

Para ser avisado:

- **No GitHub:** clique em **Watch** → **Custom** → **Releases** no alto desta página.
- **Por e-mail:** registre seu interesse em [debuga.ai](https://debuga.ai).
- **Para empresas:** peça uma [avaliação técnica](https://voz.debuga.ai/#formulario) ou teste o [simulador](https://voz.debuga.ai/#simulador) no navegador.

## Progresso

Atualizado em dezembro de 2026. Cada item traz o estágio real.

- [x] Ramais, chamadas internas e áudio nos dois sentidos. **Comprovado em piloto.**
- [x] Atendente por voz com IA que atende, identifica quem liga e direciona a ligação para um ramal. **Comprovado no nosso piloto interno.**
- [ ] Grupos de toque, horários com feriados, contingência quando ninguém atende. **Em laboratório.**
- [ ] Ligações recebidas de uma operadora real (tronco SIP). **Em validação.**
- [ ] Direcionar ligações para celular e outros canais. **Planejado.**
- [ ] Instalador, pacotes assinados, atualização e retorno de versão. **Em desenvolvimento.**
- [ ] Homologação da versão completa. **Planejado.**

Cada recurso e o seu estágio: [Debuga Voz: recursos e estágios](https://github.com/SperryTecnologia/debuga-ecosystem/blob/main/docs/pt-br/debuga-voz.md). O que mudou e quando: [CHANGELOG.md](CHANGELOG.md). Rótulos: [Rótulos de estado](https://github.com/SperryTecnologia/debuga-ecosystem/blob/main/docs/pt-br/status-labels.md).

## Documentação

Os guias são rascunhos. Eles mostram como a instalação vai funcionar e serão concluídos com a primeira versão.

| Você quer | Leia |
|---|---|
| Instalar o Debuga Voz no seu servidor Ubuntu | [Instalação](docs/pt-br/install.md) |
| Passar para uma versão mais nova | [Atualização](docs/pt-br/upgrade.md) |
| Voltar para a versão anterior | [Retorno de versão](docs/pt-br/rollback.md) |
| Conferir se um pacote veio mesmo da Sperry Tecnologia | [Conferência dos pacotes](docs/pt-br/verify.md) |
| Ver uma configuração sem dados reais | [Exemplos de configuração](docs/pt-br/configuration.md) |
| Saber o que é público, o que fica no portal do cliente e o que nunca é publicado | [Repositório público e portal](docs/pt-br/portal.md) |
| Relatar uma vulnerabilidade | [SECURITY.pt-BR.md](SECURITY.pt-BR.md) |

## Código-fonte e licença

O Debuga Voz é software proprietário, e o código-fonte é privado. Este repositório publica o que você precisa para instalar, atualizar, voltar de versão e conferir. Ele nunca contém código do produto, configuração de IA, credenciais ou dados de clientes.

Os documentos daqui são documentação pública da Sperry Tecnologia, com todos os direitos reservados. Os termos de uso das versões serão publicados com a primeira versão.

<p align="center">
  <sub>Debuga™ é uma marca da <a href="https://github.com/SperryTecnologia">Sperry Tecnologia</a> · Porto Alegre, Brasil · <a href="https://www.sperrytecnologia.com.br">sperrytecnologia.com.br</a></sub>
</p>
