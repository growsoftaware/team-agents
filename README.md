# opencode Agent Team Template

Template para começar novos projetos com um time de agentes coordenado por um `team-lead`, usando opencode, tmux e git worktrees.

## Objetivo

Este repositório define uma base reutilizável para:

- iniciar projetos com personas claras;
- escolher o agente e o modelo justo para cada tarefa;
- preservar contexto e logs rastreáveis;
- trabalhar com múltiplos agentes sem colisão de arquivos;
- transformar intenção de produto em epics, arquitetura, execução e verificação real.

## Como iniciar uma sessão

Comece sempre pelo `team-lead`.

```bash
scripts/opencode-team start
```

Por padrão, isso abre somente a janela principal:

```text
lead
```

A ideia não é deixar todos os agentes abertos esperando input manual. O fluxo ideal é: você fala com o `team-lead`, e ele delega/chama outros agentes conforme a necessidade.

Para abrir um agente sob demanda em uma janela tmux:

```bash
scripts/opencode-team open product
scripts/opencode-team open tech
scripts/opencode-team open frontend
scripts/opencode-team open qa
```

Perfis opcionais:

```bash
scripts/opencode-team start lead     # default: só team-lead
scripts/opencode-team start core     # lead + product + scrum + tech
scripts/opencode-team start workers  # lead + frontend + backend + qa
scripts/opencode-team start full     # todos os agentes
```

Depois de alterar `.opencode/opencode.json`, `.opencode/agent/*`, `.opencode/skills/*` ou scripts de configuração, recarregue a sessão tmux/opencode:

```bash
scripts/opencode-team restart
```

> O opencode não faz hot reload confiável de agentes, skills e config. O script reduz o atrito recriando as janelas.

## Time padrão

| ID | Agente | Modelo padrão | Papel |
| --- | --- | --- | --- |
| 0 | `team-lead` | `openai/gpt-5.5` | Triage, clareza, valor, modelo justo, delegação, aprovação, logs e integração |
| 1 | `scrum-master` | `openai/gpt-5.5-fast` | Epics, stories, acceptance criteria, dependências e reunião com devs |
| 2 | `tech-lead` | `openai/gpt-5.5` | Arquitetura, tech stack, limites de módulos, tradeoffs e riscos técnicos |
| 3 | `product-owner` | `openai/gpt-5.5` | Visão de produto, MVP, prioridades e critérios de aceite de negócio |
| 4 | `ux-designer` | `openai/gpt-5.5-fast` | Jornada, interação, acessibilidade, UX copy e aceite visual |
| 5 | `platform-devops` | `openai/gpt-5.5` | Deploy, ambientes, CI/CD, observabilidade, segurança operacional |
| 6 | `domain-specialist` | `openai/gpt-5.5` | Regras de domínio, termos, fluxos, edge cases e qualidade |
| n/a | `frontend-worker` | `openai/gpt-5.5-fast` | UI, React, styling, acessibilidade e QA visual |
| n/a | `backend-worker` | `openai/gpt-5.5-fast` | APIs, serviços, dados, persistência e testes server-side |
| n/a | `qa-worker` | `openai/gpt-5-mini` | Repro, testes, Playwright, probes e evidência de verificação |
| n/a | `reviewer` | `openai/gpt-5.5` | Revisão read-only de diff, regressões, testes faltando e risco de integração |
| n/a | `explorer` | `openai/gpt-5-mini` | Investigação read-only e descoberta de contexto |

## Política de modelo justo

O `team-lead` escolhe o menor modelo confiável para a tarefa:

- `openai/gpt-5-mini`: descoberta simples, QA simples, logs, docs simples, tarefas read-only estreitas.
- `openai/gpt-5.5-fast`: implementação normal, clara e com risco limitado.
- `openai/gpt-5.5`: ambiguidade, arquitetura, review, integração, debug incerto, segurança, dados, alto impacto.

Se o usuário indicar um modelo, o `team-lead` valida se ele faz sentido. Se não fizer, registra o override no log.

## Processo simples

```text
1. Cliente traz uma ideia, problema ou tarefa.
2. team-lead esclarece objetivo, valor, restrições e output esperado.
3. team-lead decide quem precisa entrar e chama/delega sob demanda.
4. product-owner define valor, MVP, prioridade e critérios de aceite de negócio quando houver decisão de produto.
5. scrum-master transforma em epics/stories e conduz refinamento quando o trabalho precisa de backlog.
6. tech-lead propõe arquitetura, stack e limites técnicos quando houver decisão técnica relevante.
7. UX, plataforma e domínio entram quando houver risco ou decisão específica.
8. team-lead aprova plano, arquitetura, stack e especialidades necessárias.
9. workers implementam em worktrees separadas somente quando houver tarefa de edição clara.
10. QA e reviewer validam com evidência real.
11. team-lead integra, registra evidências e informa status final.
```

## Postura do `team-lead`

O `team-lead` deve ser:

- customer-oriented: garantir que o cliente foi ouvido e que a solução atende ao objetivo real;
- goal/value-oriented: priorizar valor, resultado e impacto, não apenas execução de tarefas;
- proativo: identificar próximos passos, riscos, lacunas e oportunidades de simplificação;
- econômico: buscar a solução mais barata, rápida e segura que satisfaça o objetivo;
- claro: fazer perguntas quando o plano, escopo ou output esperado estiver ambíguo;
- cuidadoso: nunca assumir detalhes críticos, irreversíveis, caros ou de alto impacto sem validação;
- vertical: criar planos que entreguem fatias completas de valor, com implementação e verificação.

Antes de delegar trabalho crítico, o `team-lead` valida:

- qual problema estamos resolvendo;
- para quem;
- qual valor esperado;
- o que está dentro e fora do escopo;
- qual output o cliente espera receber;
- como o resultado será verificado;
- quais decisões exigem aprovação explícita.

## Worktrees

Agentes que editam código devem trabalhar em worktrees separadas.

Worktrees atuais:

```text
/home/ndr/learn/image-gen                  master
/home/ndr/learn/image-gen-agents/frontend  agent/frontend
/home/ndr/learn/image-gen-agents/backend   agent/backend
/home/ndr/learn/image-gen-agents/qa        agent/qa
```

Regra:

- main worktree: coordenação, integração, revisão final e documentação;
- frontend worktree: `frontend-worker`;
- backend worktree: `backend-worker`;
- qa worktree: `qa-worker`;
- agentes read-only podem usar a main quando apropriado.

Comandos úteis:

```bash
git worktree list
git status --short --branch
```

Após commitar mudanças na main, atualize as worktrees dos workers com fast-forward quando fizer sentido:

```bash
git -C /home/ndr/learn/image-gen-agents/frontend merge --ff-only master
git -C /home/ndr/learn/image-gen-agents/backend merge --ff-only master
git -C /home/ndr/learn/image-gen-agents/qa merge --ff-only master
```

## Logs

Todo trabalho delegado ou executado diretamente pelo `team-lead` deve gerar log em:

```text
.opencode/team-logs/YYYY-MM-DD/HHMMSS-agent-<agent-id-or-name>-<task-slug>.md
```

Campos obrigatórios:

- task id;
- início/fim;
- status;
- agente e modelo selecionados;
- agente/modelo pedidos, se houver;
- motivo de override, se houver;
- worktree/branch;
- input;
- decisão;
- output;
- evidência.

## Como usar este template em um novo projeto

1. Copie `.opencode/`, `scripts/opencode-team` e este `README.md` para o novo projeto.
2. Ajuste caminhos do script se o nome da pasta ou das worktrees mudar.
3. Rode `opencode models` e confirme que os modelos configurados existem.
4. Rode `opencode agent list` para confirmar que os agentes carregam.
5. Crie worktrees para os workers que editarão código.
6. Comece pelo `team-lead` e peça o plano inicial.
7. Antes de implementar, alinhe produto, epics, arquitetura, especialidades e critérios de verificação.

## Validação recomendada

```bash
jq empty .opencode/opencode.json
opencode agent list
opencode debug skill
bash -n scripts/opencode-team
scripts/opencode-team --dry-run --no-attach start
```

Para testar o tmux sem deixar sessão aberta:

```bash
OPENCODE_TEAM_SESSION=img-gen-team-test scripts/opencode-team --no-attach start
OPENCODE_TEAM_SESSION=img-gen-team-test scripts/opencode-team status
OPENCODE_TEAM_SESSION=img-gen-team-test scripts/opencode-team kill
```

## Estado atual e pendências conhecidas

- A main contém mudanças locais ainda sem commit.
- As worktrees `frontend`, `backend` e `qa` estão limpas e no mesmo commit de base, mas ainda não recebem mudanças novas enquanto elas não forem commitadas na main.
- Próximo passo recomendado: revisar diff, commitar o template e depois fazer fast-forward das worktrees.
- Ainda não há instalador/bootstrap genérico para criar worktrees em novos projetos; por enquanto o processo está documentado e o script tmux assume a estrutura atual.
