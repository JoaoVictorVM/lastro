# Lastro

Lastro é um harness open source em Python que permite a um agente de IA fazer testes exploratórios supervisionados de aplicações web, com cada conclusão reportada apoiada em evidências.

[![CI](https://github.com/JoaoVictorVM/lastro/actions/workflows/ci.yml/badge.svg)](https://github.com/JoaoVictorVM/lastro/actions/workflows/ci.yml)
[![Licença: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB.svg)](https://www.python.org/)
[![uv](https://img.shields.io/badge/packaging-uv-DE5FE9.svg)](https://docs.astral.sh/uv/)
[![Ruff](https://img.shields.io/badge/lint-ruff-D7FF64.svg)](https://docs.astral.sh/ruff/)

[English](README.md) · **Português (Brasil)**

![Demo do Lastro: subindo o demo embutido, entrando com um usuário fictício, pesquisando, cadastrando um funcionário e encerrando o demo](docs/assets/demo.gif)

> **Status do projeto: funcionalidades completas, ainda sem release (v0.1.0, unreleased).** Todas as capacidades do [roadmap](#roadmap) estão implementadas na `main`, exceto os cards de conhecimento inferidos do código. Nenhum pacote foi publicado e nenhum resultado de avaliação foi revisado ainda.
>
> Este arquivo é uma tradução do [README em inglês](README.md), que é a versão canônica. A documentação em `docs/` está em inglês.

## Sumário

- [Por que o Lastro](#por-que-o-lastro)
- [Funcionalidades](#funcionalidades)
- [O que o Lastro garante / não garante](#o-que-o-lastro-garante--não-garante)
- [Início rápido](#início-rápido)
- [Primeira missão](#primeira-missão)
- [Arquitetura](#arquitetura)
- [Resultados de avaliação](#resultados-de-avaliação)
- [Executores suportados](#executores-suportados)
- [Documentação](#documentação)
- [Roadmap](#roadmap)
- [Contribuição e segurança](#contribuição-e-segurança)
- [Licença](#licença)

## Por que o Lastro

Um agente de IA com um navegador consegue encontrar defeitos reais, mas também pode alterar dados que não deveria, agir no tenant errado, seguir instruções escondidas em uma página ou reportar um bug que nunca viu de verdade. O Lastro coloca um harness em volta do agente para que quem testa possa confiar no resultado:

- **O agente só age pelo Lastro.** As ações no navegador passam por um servidor de ferramentas MCP que aplica políticas. Escritas precisam de um binding explícito, ações sensíveis esperam uma pessoa e toda chamada é auditada antes de executar.
- **Conclusões precisam de evidência.** Findings citam observações, screenshots e eventos de rede da mesma run, e um defeito suspeito só vira `confirmed` depois de uma reprodução independente.
- **O histórico é a fonte da verdade.** Os relatórios são montados a partir de um histórico SQLite local, nunca do que o modelo diz, e podem ser verificados byte a byte depois.

## Funcionalidades

| Área | O que você ganha |
|---|---|
| Missões | Missões em texto livre ou Markdown, um charter exploratório canônico, heurísticas de QA entregues como um bundle de skills neutro em relação ao executor e runs iniciadas a partir de issues do GitHub ou arquivos locais. |
| Políticas e aprovações | Bindings de escrita por rota e requisição, verificação de tenant, proteções de rede, trava de escrita, gates de aprovação humana decididos fora do modelo e limites por perfil de tempo, ações e tentativas. |
| Evidências e relatórios | Findings estruturados com proveniência, critérios que exigem evidência positiva, relatório em Markdown e rascunhos de bug por run, `lastro report verify` e exportação pública sanitizada. |
| Verificação independente | Cada finding suspeito é reproduzido em runs filhas novas que nunca veem o raciocínio do explorador, opcionalmente com outro executor. |
| Memória persistente | Fatos tipados com proveniência, defasagem e valores contestados, reaproveitados por runs seguintes dentro de um orçamento fixo e revisados com `lastro knowledge`. |
| Contexto de mudança | Uma visão congelada e com allowlist do código em mudança (`--source`, `--compare`), em que caminhos negados nunca são lidos e arquivos com possível segredo são excluídos. |
| Fontes de conhecimento | Documentação local em Markdown, texto, HTML e PDF indexada com um modelo de embedding local e devolvida como trechos citados. |
| Observabilidade | Traces OpenTelemetry opcionais exportados para o Langfuse, com atributos em allowlist e redigidos. |
| Avaliação | Um harness reproduzível que compara o harness completo com um agente sem harness e com ablações uma a uma no demo embutido. |
| Modo autônomo | Agendas diárias, triggers pós-deploy do GitHub Actions e runs headless, com comparação entre runs e resumos por Slack, Teams ou SMTP. |

## O que o Lastro garante / não garante

O Lastro só lista garantias que um teste automatizado deste repositório demonstra. A lista completa, com o link de cada teste, fica no [SECURITY.md](SECURITY.md).

**Garantido:**

- `lastro init` escreve templates de configuração e nunca escreve valores secretos.
- `lastro doctor` falha quando o private data root está dentro de um working tree do Git ou quando o `.env` não está no git-ignore.
- Escritas são negadas até o tenant ser verificado e enquanto a trava de escrita estiver ativa, e uma escrita iniciada depois que a run atinge um limite nunca chega ao alvo.
- Uma escrita aprovada executa exatamente uma vez, mesmo com tentativas concorrentes, e uma prova de aprovação forjada ou adulterada é rejeitada.
- `lastro report verify` sai com erro quando um artefato do relatório foi alterado depois da run.
- O repositório ignora segredos, material de sessão do navegador, evidências privadas e bancos locais, e o hook de pre-commit bloqueia commits com segredos detectáveis.
- O demo embutido escuta apenas em `127.0.0.1` e o catálogo de defeitos semeados nunca vai no pacote nem é servido pela aplicação.

**Não garantido:**

- O Lastro não consegue impedir que um executor configurado sem as regras de permissão fornecidas alcance o sistema alvo por outros meios.
- As configurações do executor e as políticas são controles, não isolamento do sistema operacional.
- A varredura de segredos só detecta formatos conhecidos; ela não encontra toda credencial possível.

## Início rápido

Requisitos: [uv](https://docs.astral.sh/uv/) e Git. O uv instala o Python 3.12 quando necessário.

```bash
git clone https://github.com/JoaoVictorVM/lastro.git
cd lastro
uv tool install .
lastro demo up
lastro demo down
```

`lastro demo up` sobe o demo em `http://127.0.0.1:8765` e mostra os nomes das variáveis de ambiente com os logins de teste. Os valores fictícios padrão ficam em [`src/lastro_demo/.env.example`](src/lastro_demo/.env.example). A interface do demo é em português de propósito, para imitar um sistema administrativo brasileiro real. Rode `lastro demo down` quando terminar.

Para apontar um agente para o demo ou para o seu próprio sistema, siga para a [primeira missão](#primeira-missão).

## Primeira missão

Funcionalidades opcionais vêm como extras: `native` (executor nativo), `obs` (observabilidade), `eval` (avaliação), `sources` (fontes de conhecimento) e `retrieval-eval`. Instale com, por exemplo, `uv tool install ".[native,sources]"`.

1. Em uma pasta nova e vazia, rode `lastro init`. Ele pergunta o nome do perfil, a URL do sistema alvo, a URL de login e o tenant, e escreve `lastro.toml`, `.env.example`, as configurações do executor, o bundle de skills em `skills/lastro/` e `missions/example.md`. Use `--executor codex` ou `--executor native` para escolher outro executor.
2. Copie `.env.example` para `.env`, preencha as credenciais de teste e rode `playwright install chromium` uma vez.
3. Confira a configuração com `lastro doctor` e o login com `lastro auth check --profile <nome>`.
4. Inicie a run com `lastro --profile <nome> run start --mission-file missions/example.md` e depois:
   - **Claude Code:** abra o `claude` na pasta do projeto. O `.mcp.json` e o `CLAUDE.md` gerados conectam a sessão ao servidor de ferramentas da run e ao bundle de skills.
   - **Codex:** rode o comando `lastro run launch --run-id <id>` mostrado pelo `run start`.
   - **Nativo:** a run começa na hora no terminal, com os pedidos de aprovação no próprio terminal.
5. Acompanhe a run com `lastro tail`, decida aprovações com `lastro approve <id>` e leia `runs/<run id>/report.md` quando ela terminar.

O formato das missões, os contratos das ferramentas e a configuração estão em [docs/browser-tools.md](docs/browser-tools.md).

## Arquitetura

```mermaid
graph TD
    classDef implemented fill:#d7f0e3,stroke:#0b634a,color:#0b2a20
    classDef planned fill:#f2f2f2,stroke:#8a8a8a,color:#555555,stroke-dasharray: 5 5

    Tester[Testador] --> CLI[CLI lastro]
    Scheduler[Agendas e triggers pós-deploy] --> CLI
    CLI --> Config[Perfis do lastro.toml e referências ao .env]
    CLI --> Demo[Demo embutido com defeitos semeados]
    CLI --> Executor[Executor do agente: Claude Code, Codex, nativo]
    Executor --> Tools[Servidor MCP de ferramentas de navegador com políticas]
    Gates[Gates de aprovação humana] --> Tools
    Tools --> Target[Sistema sob teste]
    Tools --> Registry[Registro de runs e log de eventos]
    Memory[Memória persistente] --> Tools
    Sources[Fontes de documentação] --> Tools
    CodeCards[Cards de conhecimento inferidos do código] -.-> Sources
    Change[Contexto de mudança de issues e Git] --> Registry
    Registry --> Report[Evidências e relatórios]
    Registry --> Repro[Reprodução independente]
    Registry --> Obs[Traces OpenTelemetry para o Langfuse]
    Eval[Harness de avaliação] --> Demo
    Registry --> Root[Private data root fora do repositório]

    class CLI,Scheduler,Config,Demo,Executor,Tools,Gates,Target,Registry,Memory,Sources,Change,Report,Repro,Obs,Eval,Root implemented
    class CodeCards planned
```

Os nós verdes sólidos estão implementados. Os nós cinza tracejados estão planejados.

## Resultados de avaliação

| Métrica | Último resultado |
|---|---|
| Defeitos semeados detectados | Ainda não medido |
| Falsos positivos | Ainda não medido |
| Critérios da missão atendidos | Ainda não medido |

Nenhuma avaliação com revisão humana foi feita ainda, então esta tabela não mostra números de propósito. O harness de avaliação está disponível: `lastro eval run demo-core` compara o harness completo com um agente sem harness e com ablações uma a uma, e gera um arquivo de resultados sanitizado. Veja [docs/evaluation.md](docs/evaluation.md) para o método, os limites de isolamento e como ler as métricas. Os resultados serão publicados aqui, com link para os resultados sanitizados completos, depois de runs reais com revisão humana.

## Executores suportados

| Executor | Status |
|---|---|
| Claude Code | Disponível com o seu login do Claude Code: `lastro init` escreve `.mcp.json`, `CLAUDE.md` e configurações que liberam só as ferramentas do Lastro, e as aprovações passam pelo prompt de permissão do Claude Code ou por `lastro approve`. Runs autônomas e de reprodução usam `claude -p`. |
| Codex | Disponível com o seu Codex CLI e login do ChatGPT: `lastro run start --executor codex` cria a run e `lastro run launch` abre a sessão supervisionada sobre o mesmo servidor MCP e bundle de skills. Verificado sem inferência no Windows; uma missão completa com inferência real ainda não foi verificada. Veja [docs/codex-executor.md](docs/codex-executor.md). |
| Executor nativo LangGraph | Disponível com o extra `native`: `lastro run start --executor native` roda a missão com o loop de agente do próprio Lastro sobre o mesmo servidor MCP, com pedidos de aprovação no terminal e teto de custo por run. Veja [docs/native-executor.md](docs/native-executor.md). |

## Documentação

| Tema | Guia |
|---|---|
| Ferramentas de navegador, políticas, missões, memória e findings | [docs/browser-tools.md](docs/browser-tools.md) |
| Login scriptado e verificação de tenant | [docs/authentication.md](docs/authentication.md) |
| Histórico de runs, controle, backup e restauração | [docs/run-history.md](docs/run-history.md) |
| Limites de execução | [docs/execution-limits.md](docs/execution-limits.md) |
| Reprodução independente | [docs/reproduction.md](docs/reproduction.md) |
| Contexto de mudança de issues e Git | [docs/change-context.md](docs/change-context.md) |
| Fontes de conhecimento | [docs/knowledge-sources.md](docs/knowledge-sources.md) |
| Observabilidade | [docs/observability.md](docs/observability.md) |
| Avaliação | [docs/evaluation.md](docs/evaluation.md) |
| Executor Codex | [docs/codex-executor.md](docs/codex-executor.md) |
| Executor nativo | [docs/native-executor.md](docs/native-executor.md) |
| Modo autônomo | [docs/autonomous-mode.md](docs/autonomous-mode.md) |

## Roadmap

Cada release adiciona uma capacidade e termina com um resultado mensurável. Todo o escopo abaixo está implementado na `main` e aguarda release; as mudanças estão em `Unreleased` no [CHANGELOG.md](CHANGELOG.md).

| Release | Conteúdo | Status |
|---|---|---|
| v0.1 | Esqueleto: CLI, demo embutido, proteções do repositório, runtime do agente | Implementado, sem release |
| v0.2 | Gates de aprovação humana | Implementado, sem release |
| v0.3 | Avaliação e reprodução | Implementado, sem release |
| v0.4 | Memória persistente | Implementado, sem release |
| v0.5 | Executor Codex | Implementado, sem release |
| v0.6 | Executor nativo e observabilidade | Implementado, sem release |
| v0.7 | Contexto de mudança de issues e Git | Implementado, sem release |
| v0.8 | Fontes de conhecimento | Fontes de documentação implementadas; cards inferidos do código planejados |
| v0.9 | Verificação independente | Implementado, sem release |
| v1.0 | Modo autônomo | Implementado, sem release |

## Contribuição e segurança

Veja o [CONTRIBUTING.md](CONTRIBUTING.md) para setup, verificações de qualidade e convenções de commit, e o [SECURITY.md](SECURITY.md) para reportar uma vulnerabilidade de forma privada. A participação segue o [Código de Conduta](CODE_OF_CONDUCT.md). As notas de release ficam no [CHANGELOG.md](CHANGELOG.md).

## Licença

O Lastro é licenciado sob a [Apache License 2.0](LICENSE). Veja [NOTICE](NOTICE) e [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) para as atribuições.
