# dev-agents-kit

Kit para automatizar o ciclo de desenvolvimento com o Claude Code: você passa
uma tarefa e ela é planejada, implementada, validada e vira um Pull Request,
sem perguntas no meio do caminho.

## Como funciona

- **Agentes** (`.claude/agents/`): planner, coder, validator, debugger e
  releaser, cada um com contexto isolado e ferramentas restritas.
- **Skills** (`.claude/skills/`): convenções de código, segurança de migrations,
  planejamento de cards e diagnóstico de build.
- **Hooks** (`.claude/hooks/`): bloqueiam comandos perigosos (push, merge,
  edição de arquivos protegidos) mesmo em modo automático.
- **Orquestrador** (`scripts/dev-flow.sh`): roda tudo em um git worktree
  isolado, com gates de build e testes em shell, e abre o PR.
- **GitHub Actions**: CI obrigatório, auto-merge, release-please e deploy por
  SSH com health check e rollback.

## Segurança do merge automático

O merge só é armado quando o risco planejado é baixo, o validator aprova e o
diff não toca áreas sensíveis (migrations, autenticação, CI, código fiscal ou
financeiro). Fora disso, o PR abre com a label `needs-human`. Se o fluxo não
convergir, abre como draft com `agent-failed`.

## Status

Experimental. O controle de fluxo foi testado com `claude`, `gh` e `dotnet`
simulados. Ainda não foi validado de ponta a ponta contra o Claude Code, o `gh`
e o GitHub Actions reais. Comece com `AUTO_MERGE=0`.

## Instalação

Veja o passo a passo em [`README-kit.md`](README-kit.md).

## Licença

MIT



# Kit: fluxo de desenvolvimento com agentes (Claude Code)

Do card ao PR com auto-merge, release e deploy. O documento que explica o desenho está no Claude Docs; este arquivo é só o passo a passo de instalação.

## O que tem aqui

```
CLAUDE.md                          contexto e regras lidos por todos os agentes (ajuste)
.claude/
  agents/    planner · coder · validator · debugger · releaser
  skills/    card-planning · dotnet-cqrs-conventions · ef-migration-safety · debug-build-failure · ship-pr
  hooks/     protect-files.sh · guard-bash.sh
  settings.json                    registra os hooks e nega push/merge/release aos agentes
scripts/
  dev-flow.sh                      o orquestrador (card → PR → auto-merge)
  gate.sh                          build + testes + formatação, sem LLM
  setup-repo.sh                    configura auto-merge e branch protection (rodar uma vez)
  remote/deploy.sh                 vai para o servidor: pull, up, health check, rollback
.github/workflows/ ci.yml · release.yml
release-please-config.json · .release-please-manifest.json
```

## Instalação (uma vez por repositório)

1. Copie o conteúdo para a raiz do repositório (se já tiver `CLAUDE.md`, una os dois) e rode `chmod +x scripts/*.sh scripts/remote/*.sh .claude/hooks/*.sh`.
2. Preencha as seções PREENCHER de `.claude/skills/dotnet-cqrs-conventions/SKILL.md` e ajuste `scripts/gate.sh` (caminho do `.sln`, front-end).
3. Requisitos locais: `bash`, `git`, `jq`, `gh` (logado com `gh auth login`) e `claude` (logado). No Windows, use WSL ou Git Bash.
4. `scripts/setup-repo.sh` configura o GitHub (auto-merge, squash, check `ci` obrigatório, labels).
5. Secrets e variáveis do GitHub: `RELEASE_PLEASE_TOKEN` (PAT ou GitHub App), `DEPLOY_SSH_KEY`, variável `DEPLOY_HOST`, environment `production`. Copie `scripts/remote/deploy.sh` para o servidor (`/srv/app/deploy.sh`) e faça seu `docker-compose.yml` usar `${APP_TAG}` na imagem.
6. Ajuste a lista de caminhos sensíveis em `SENSITIVE_RE` (topo do `dev-flow.sh`) aos nomes das suas pastas.

## Teste de fumaça (nesta ordem)

```bash
# 1. Só abre o PR, nada de merge
AUTO_MERGE=0 scripts/dev-flow.sh "Corrigir typo na mensagem de erro de login"
# 2. Com auto-merge, mas ainda sem release automática (AUTO_RELEASE ausente)
scripts/dev-flow.sh -f card.md
# 3. Só depois: gh variable set AUTO_RELEASE --body true
```

Antes do passo 1, confirme com `claude --help` e `gh repo edit --help` que as flags usadas existem na sua versão (`--agent`, `--permission-mode`, `--allowedTools`, `--max-turns`, `--enable-auto-merge`).

## Como o fluxo decide

| Situação | Resultado |
| --- | --- |
| gate verde + validator PASS + RISK LOW + diff fora de `SENSITIVE_RE` | PR aberto e auto-merge armado (saída 0) |
| RISK HIGH, ou diff em caminho sensível, ou título fora do padrão | PR aberto com label `needs-human` (saída 2) |
| Agentes não convergem em `MAX_ROUNDS` | PR **draft** com `needs-human` e `agent-failed` (saída 2) |

Quer tudo automático, sem exceção? `SENSITIVE_RE="" ` e deixe o planner classificar. Recomendo manter a trava em migrations e código fiscal.

## Onde olhar quando algo der errado

Cada execução vive em um worktree próprio, em `../.flow-worktrees/<repo>/<tarefa>/`, com os artefatos em `.flow/`: `plan.md`, `gate.log`, `review-N.md`, `debug-N.md`, `pr-body.md`.
