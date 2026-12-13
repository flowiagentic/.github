# Plano de adoção de contas Bot para os agentes do Flowi

> Só plano. Nada foi criado, nenhum token foi gerado e nenhuma API de escrita foi chamada.
> Base: as regras atuais de `flowi-agentic-governance` (`instructions/ISSUES.md`, `instructions/GIT_AND_PRS.md`, `MERGE_POLICY.json`, `AGENT_BOOTSTRAP.md`, `tools/run-orchestrator.mjs`, `tools/worklog-board.mjs`) lidas em 2026-12-13.
> Onde aparece **(a confirmar)**, o dado depende de documentação oficial do GitHub, e a página a consultar vem indicada.
> O cadastro das contas, sem segredos, está em `contas-bot.local.json`, ao lado deste arquivo.

## 0. Nomes das contas e o significado de M4 e M1

- **O `_` não é válido em login do GitHub.** O login aceita apenas letras, números e hífens isolados, e não pode começar nem terminar com hífen (o formulário de cadastro mostra a regra). O substituto mais próximo troca `_` por `-`:

  | Pedido | Login proposto |
  |---|---|
  | `KlaudeM4_1` … `KlaudeM4_4` | `KlaudeM4-1` … `KlaudeM4-4` |
  | `KlaudeM1_1` … `KlaudeM1_4` | `KlaudeM1-1` … `KlaudeM1-4` |

  O GitHub não diferencia maiúsculas de minúsculas no login. Nas ferramentas que exigem minúsculas (a regex de run `v{n}-[a-z0-9-]`), use `klaudem4-1`.
- **M4 e M1 (definido pelo dono em 2026-12-13).** São os dois lugares onde os agentes rodam, e cada grupo de contas fica preso ao seu:
  - **M1**: as sessões do Claude como esta (Claude Code na nuvem, iniciadas pelo dono). Trabalho leve e de bookkeeping.
  - **M4**: o outro Mac, onde rodam as sessões locais do Claude Code. Implementação em paralelo.

  Consequência: os tokens M4 vivem só no Keychain do Mac M4, e os tokens M1 vivem só nos ambientes de nuvem. Nenhum lugar guarda os 8 tokens, e o lease de cada grupo é local ao seu lugar (seções 5 e 6).
- **Já existe uma conta de máquina**, `BotCIFlowi`, dona do segredo `PR_CHECK_TOKEN` da varredura semanal (`GIT_AND_PRS.md`). Ela fica de fora deste plano e continua só com CI.

## 1. Decisão: conta de usuário (bot) ou GitHub App

| Critério | 8 contas de usuário (machine accounts) | GitHub App |
|---|---|---|
| Limite GraphQL | 5.000 pontos/h **por conta**: 8 contas dão 40.000 pontos/h, separados da cota do dono | um orçamento por instalação, compartilhado por todos os agentes que usam o App: 5.000 pontos/h de base, que crescem com o número de repositórios e usuários até um teto **(a confirmar: docs.github.com → "Rate limits for the GraphQL API" e "Rate limits for GitHub Apps")**. Para multiplicar a cota, seriam vários Apps |
| Limite REST | 5.000 req/h por conta, separado do GraphQL | o mesmo modelo por instalação **(a confirmar)** |
| Projects v2 | funciona com `gh project …` como hoje | funciona com a permissão de organização "Projects" **(a confirmar: "Permissions required for GitHub Apps")** |
| **Atribuição de issue** | a conta pode ser *assignee*. Isso atende `ISSUES.md`, passo 4 | **um App comum não pode ser assignee** de issue **(a confirmar: "Assigning issues")**. A regra "quem assume se atribui" e o `pr-check`, que exige assignee, quebram |
| Custo de assento | cada membro conta como assento num plano pago **(a confirmar: plano atual da organização e github.com/pricing)** | não consome assento |
| Auditoria | o audit log mostra o login do bot; o token é do bot | o audit log mostra `nome-do-app[bot]`; tokens de 1 h, emitidos sob demanda |
| Termos de uso | os Termos permitem contas de máquina criadas e controladas por uma pessoa, que responde por elas. O texto fala em "uma conta de máquina", no singular, e **oito contas de máquina de uma só pessoa podem ser lidas como abuso (a confirmar: docs.github.com → "GitHub Terms of Service", seção B.3 "Account Requirements")** | sem esse risco |
| Rotação de segredo | PAT com expiração, rotação manual | chave privada do App; tokens curtos automáticos |

**Recomendação: contas de usuário**, porque a governança exige que o agente que assume a issue apareça como assignee, e só um usuário pode ser assignee. A adoção vai por etapas: piloto com 2 contas (`KlaudeM4-1` e `KlaudeM1-1`) e, depois de confirmar os Termos e o custo de assento, as outras 6.

**Se a decisão for GitHub App**, isto muda:
- O grupo M1 (bookkeeping: campos do projeto, labels, `pr-check`, varreduras de leitura) cabe bem num App **"Flowi Bookkeeper"**, porque nenhuma dessas tarefas exige assignee. É o **caminho híbrido**: 4 contas M4 e 1 App no lugar das 4 contas M1. Ele elimina 4 assentos e reduz o risco nos Termos.
- Todos os agentes do App dividem um orçamento só. As economias da seção 2 deixam de ser opcionais.
- O passo 4 de `ISSUES.md` precisa de uma exceção: o App não se atribui. Quem aparece como assignee é a conta M4 ou o dono (texto na seção 7).
- A entrega muda: em vez de 4 PATs, o dono entrega o App ID, o Installation ID e a chave privada `.pem`. Um script (`flowi-tools`) gera o token de instalação de 1 h e o exporta em `GH_TOKEN`.

## 2. Orçamento de taxa

### 2.1 Como o custo é contado

- O custo de uma consulta GraphQL depende do número de nós pedidos: soma das conexões ÷ 100, com mínimo de 1 ponto. Mutações também têm custo mínimo e contam nos **limites secundários** (pontos por minuto e criação de conteúdo) **(a confirmar: "Rate limits and query limits for the API" → "Calculating a rate limit score" e "Secondary rate limits")**.
- Todo comando `gh` de alto nível faz **várias** chamadas: primeiro resolve IDs (repositório, projeto, campo, opção, usuário) e depois aplica a mudança.
- Os números abaixo são **estimativas para medir** na etapa E1, não valores oficiais. Para medir: `gh api rate_limit --jq .resources.graphql` antes e depois de cada ação (o endpoint `rate_limit` não consome cota), ou `rateLimit { cost remaining resetAt }` dentro da própria consulta.

### 2.2 Estimativa por ação (pontos GraphQL)

| Ação | Como o agente faz hoje | Estimativa | Observação |
|---|---|---|---|
| Criar PR | `gh pr create` | 3–6 | resolve repositório, branch e usuário, depois a mutação |
| Ver PR | `gh pr view --json …` | 1–2 | |
| Mergear | `gh pr merge` | 2–4 | |
| Atribuir e rotular issue | `gh issue edit --add-assignee --add-label` | 2–4 | resolve IDs de usuário e de label |
| Pôr issue no projeto | `gh project item-add 1 …` | 2–3 | |
| Editar os 3 campos (Status, Priority, Run) | `field-list` + `item-list` para achar o item + 3× `item-edit` | **30–200** | o `item-list` é o vilão: pagina **todo** o projeto (100 itens por página, com os `fieldValues` de cada um). O custo cresce com o tamanho do projeto |
| Listar o projeto | `gh project item-list --limit N` / `worklog-board.mjs` | 2–5 por página de 100 itens | multiplicado por quantas vezes cada agente lista |
| `pr-check` | `run-orchestrator.mjs pr-check` | 2–4 | 1 consulta do PR + 1 por issue fechada (a `itemQuery` custa cerca de 1 ponto) + REST para arquivos e `WORKLOG.md` |

**Ciclo de uma issue** (abrir, pôr no projeto, 3 campos, atribuir, PR, `pr-check`, merge, `to-review`): cerca de 20–40 pontos sem `item-list`, e 100–250 com `item-list`. Com 10–20 agentes em paralelo, alguns ciclos por hora cada, um único usuário de 5.000 pontos/h estoura, como se vê hoje.

### 2.3 O que as contas resolvem

| Configuração | Teto GraphQL/h | Efeito |
|---|---|---|
| Hoje: tudo no dono | 5.000 compartilhados por todos os agentes, mais o uso do próprio dono | estoura várias vezes ao dia |
| 4 contas M4 | 4 × 5.000 = 20.000, isolados por agente de implementação | uma varredura pesada não para a implementação |
| 4 contas M1 | 4 × 5.000 = 20.000 para listagens, campos e `pr-check` | o bookkeeping, que mais consome, fica fora da cota de quem escreve código |
| Dono | 5.000 só para o humano | o dono nunca mais fica sem cota |

Os limites secundários também são por conta **(a confirmar)**. Contas separadas reduzem os bloqueios de rajada quando vários agentes criam PRs no mesmo minuto.

### 2.4 Economias que não dependem das contas (fazer antes ou junto)

1. **Nunca usar `item-list` para achar um item.** O ID do item vem da própria issue: `projectItems(first: 5) { nodes { id project { number } } }`. Isso custa 1 ponto, contra dezenas.
2. **IDs fixos em cache.** O ID do projeto, dos campos Status, Priority e Run e das opções mudam raramente. Um arquivo versionado (`flowi-agentic-governance/reference/project-ids.json`) é gerado uma vez por `field-list` e lido pelos scripts. Isso elimina `field-list` em cada edição.
3. **Os 3 campos numa só requisição**: uma mutação GraphQL com aliases (`s: updateProjectV2ItemFieldValue(...)`, `p: …`, `r: …`). Uma requisição em vez de três (os limites secundários ainda contam cada mutação, **a confirmar**).
4. **REST onde houver equivalente** (cota REST separada):
   - PR: `gh api repos/{o}/{r}/pulls` (criar, ver), `PUT …/pulls/{n}/merge` (mergear);
   - issue: `POST …/issues/{n}/assignees`, `POST …/issues/{n}/labels`;
   - projeto: o workspace já usa `gh api orgs/flowiagentic/projectsV2/1/items` e `…/fields` em REST (`WORKLOG_MODEL.md`). Verificar se a API REST de Projects também aceita **adicionar item e editar campo** **(a confirmar: docs.github.com → REST API → "Projects")**. Se aceitar, todo o bookkeeping do projeto sai do GraphQL.
5. **Uma listagem por ciclo, compartilhada**: `worklog-board.mjs --cache FILE --max-age 300`. Os agentes leem o cache em vez de listar cada um.
6. **`pr-check` só pela fila** (`pr-check-queue.mjs`, já com lock e cache de heads verdes), rodando com uma conta M1.
7. **Esperar o reset em vez de repetir**: ler `resetAt` e dormir até lá. A espera de 60 s de hoje (`FLOWI_GH_RATE_WAIT_MS`) repete cedo demais quando a cota horária acabou.

## 3. Permissões mínimas

### 3.1 Organização e acesso a repositórios

| Item | M4 (implementação) | M1 (bookkeeping) |
|---|---|---|
| Papel na organização | Member, **nunca** Owner | Member, **nunca** Owner |
| Equipe | `bots-m4` | `bots-m1` |
| Permissão base da organização | `No permission` (o acesso vem só da equipe) **(a confirmar o valor atual em Settings → Member privileges)** | igual |
| Repositórios de produto (`flowi-frontend`, `flowi-backend`, `flowi-docs`, `flowi-architecture`, `flowi-infra`, `flowi-tools`, `flowi-samples`, `flowi-connectors`) | **Write** | **Triage** (labels, assignee, fechar e reabrir issue, sem push) |
| `flowi-agentic-governance` | **Write** (registros de run e PRs de regra) | **Write** (registros de run, `WORKLOG.md` gerado) |
| `flowiagentic/.github` | Read | Read |
| Projeto Flowi (org project 1) | papel **Write** no projeto, dado à equipe | papel **Write** no projeto, dado à equipe |

`flowi-infra` pede cuidado, porque guarda deploy. Na decisão D5, avalie dar a M4 só Triage em `flowi-infra` e deixar os PRs de infra para um humano.

### 3.2 Token: fine-grained PAT, expiração curta

Cada conta gera **um** fine-grained PAT, com *Resource owner* `flowiagentic`, acesso só aos repositórios da tabela acima e **expiração de 30 dias**. A organização deve exigir aprovação de fine-grained PAT e limitar a vida máxima **(a confirmar: Settings → Personal access tokens → "Require approval" e "maximum lifetime")**.

| Permissão do PAT | M4 | M1 |
|---|---|---|
| Repository → Metadata | Read | Read |
| Repository → Contents | Read and write | Read (governança: Read and write) |
| Repository → Pull requests | Read and write | Read (governança: Read and write) |
| Repository → Issues | Read and write | Read and write |
| Repository → Commit statuses, Checks, Actions | Read | Read |
| Repository → Workflows | **sem acesso** | sem acesso |
| Repository → Administration, Secrets, Variables, Environments, Webhooks, Deployments | **sem acesso** | sem acesso |
| Organization → Projects | Read and write | Read and write |
| Organization → Members | Read | Read |
| Organization → Administration, Secrets, Variables | **sem acesso** | sem acesso |

**Teste obrigatório no piloto (E2):** a API GraphQL de Projects v2 e o `gh project` aceitam fine-grained PAT **(a confirmar: "Permissions required for fine-grained personal access tokens")**. Se não aceitarem, o plano B é um PAT *classic* com escopos `repo`, `project` e `read:org` (nada de `admin:*`, `workflow`, `delete_repo` nem `write:packages`), também com 30 dias.

### 3.3 Ações proibidas (por permissão e por regra)

| Ação | Como fica bloqueada |
|---|---|
| Aprovar o próprio PR | o GitHub já não permite. Em `review`, a aprovação exigida vem de um CODEOWNER humano (equipe `humans`), e nenhuma equipe de bots entra no CODEOWNERS |
| Um bot aprovar o PR de outro bot | regra de branch ou ruleset: "Require review from Code Owners" com CODEOWNERS só humano. Em `review`, bots não contam como aprovação |
| Alterar proteção de branch, rulesets, configurações do repositório | sem Admin nem Maintain, e sem `Administration` no token |
| Ler ou alterar segredos e variáveis (`PR_CHECK_TOKEN`, `PR_CHECK_CI`) | sem `Secrets` nem `Variables` no token. A chave `PR_CHECK_CI` fica com o dono |
| Alterar workflows (`.github/workflows/*`) | sem permissão `Workflows`. O push que mexe em workflow é recusado |
| Force-push ou apagar `main` | ruleset em `main`: bloquear force-push e deleção, sem bots na lista de bypass |
| Deploy de produção, rollback, reescrita de histórico, deleção | já sempre em pausa (`MERGE_POLICY.json`, `alwaysPaused`). Os bots não recebem papel em Environments de produção |
| Convidar membros, criar repositório, mudar equipes | papel Member e política da organização: membros não criam repositórios **(a confirmar em Member privileges)** |

## 4. Identidade e atribuição

| Onde | Como o bot aparece |
|---|---|
| Commit (autor) | `git config user.name "KlaudeM4-1"` e `git config user.email "<ID>+KlaudeM4-1@users.noreply.github.com"`, em que `<ID>` é o ID numérico da conta (`gh api users/KlaudeM4-1 --jq .id`). Com esse e-mail o commit fica ligado à conta no GitHub sem expor e-mail real |
| Configuração | por worktree, **nunca global**: `git -C <worktree> config user.name …`. Assim duas sessões na mesma máquina não trocam identidade |
| Trailers do commit | manter o trailer `Co-Authored-By` que a sessão do Claude já põe (identifica o modelo) e acrescentar três trailers de rastreio: `Flowi-Run: v{n}-klyff`, `Flowi-Account: KlaudeM4-1`, `Flowi-Session: <id da sessão>`. **Não** pôr o dono como `Co-Authored-By`: ele não escreveu o código, e a responsabilidade dele já aparece no Run |
| PR | o autor é o bot. O título segue `runs/v{n}-{gituser}: …` com o **gituser do dono** (`klyff`), porque o run continua dele. O corpo ganha uma linha `Agent: KlaudeM4-1 · session <id>` |
| Issue | o assignee é o bot que assumiu. Em issue pai, o coordenador (dono ou o bot coordenador) |
| Projeto (campo Run) | sem mudança: `v{n}-klyff`. Filtrar por *Assignee* mostra o que cada bot fez; filtrar por *Run* mostra o run inteiro |
| Relatórios (`WORKLOG.md` gerado, `WORKLOG.jsonl` do run) | o registro do run ganha o campo `account` (`run-orchestrator.mjs record --account KlaudeM4-1`) |

Rastreabilidade "qual agente fez o quê": a cadeia é **sessão → conta (lease) → commit/PR/issue**. O lease (seção 6) registra em `~/.flowi/gh-accounts/leases.jsonl` quem pegou e quem devolveu cada conta, com sessão, run e horário. Somado ao audit log da organização, que lista ações por login, isso responde a qualquer pergunta de auditoria.

## 5. Entrega e guarda dos tokens

### 5.1 Onde o token vive

| Onde | Para quê | Recomendação |
|---|---|---|
| **Keychain do Mac M4** | fonte das 4 contas M4 | **sim**: um item por conta, serviço `flowi-gh/<login>`, conta `<login>`. Só os 4 tokens M4 |
| **GCP Secret Manager** (projeto da infra Flowi) | só cópia de recuperação dos 8 tokens | **sim**: segredo `flowi-gh-<login-minúsculo>`, acesso só do dono e da service account do orquestrador, com versões a cada rotação |
| **Ambientes de nuvem do Claude Code** (grupo M1) | fonte das 4 contas M1 | **sim**: **um ambiente por conta** (`flowi-m1-1` … `flowi-m1-4`), cada um com o token da sua conta salvo como segredo de rede para `api.github.com`. O proxy injeta o token nas requisições; a sessão nunca vê o valor, e ele não fica em variável, arquivo nem chat. O segredo vale para toda sessão do ambiente, por isso a regra é um ambiente por conta (seção 6). **A confirmar no piloto**: se o segredo de rede atende também o `git push` para `github.com` e o `gh` da sessão, ou se o push continua pela integração GitHub da sessão (o que faria o commit sair com a identidade errada para M1; M1 quase não dá push em produto, mas dá em governança) |
| Arquivo no repositório, `.env` versionado, chat, issue, PR, worklog, memória do agente | — | **proibido** |

### 5.2 Como o agente recebe o token

**M4 (Mac M4):**

1. O orquestrador faz o lease de uma conta (seção 6).
2. Ele lê o token e o injeta **só no ambiente do processo do agente**:
   ```bash
   GH_TOKEN="$(security find-generic-password -s "flowi-gh/KlaudeM4-1" -a KlaudeM4-1 -w)" \
   FLOWI_GH_ACCOUNT=KlaudeM4-1 \
   claude …
   ```
3. Nada de `gh auth login`, que grava em `~/.config/gh/hosts.yml` e vale para todas as sessões da máquina. O `GH_TOKEN` no ambiente tem precedência sobre o login salvo.
4. Push por HTTPS usa o mesmo token pelo helper do `gh` (`gh auth setup-git`, que lê `GH_TOKEN`) ou por `GIT_ASKPASS`. Nunca embutir o token na URL do remote.
5. O agente nunca imprime o token. O `harm-scan.mjs` ganha um padrão para `github_pat_` e `ghp_` (issue I7).

**M1 (sessões do Claude na nuvem):**

1. O orquestrador escolhe um ambiente `flowi-m1-n` sem sessão ativa e inicia a sessão nele.
2. O token da conta `KlaudeM1-n` já está salvo no ambiente como segredo de rede, e o proxy o injeta nas chamadas para `api.github.com`. O agente não recebe nem guarda o valor.
3. A sessão define `FLOWI_GH_ACCOUNT=KlaudeM1-n` como variável **não secreta** do ambiente, para os scripts e trailers saberem qual conta está em uso.
4. Primeiro passo de toda sessão M1: `gh api user --jq .login` deve devolver `KlaudeM1-n`. Se devolver outro login (o do dono, pela integração GitHub da sessão), a sessão para e avisa, sem escrever nada.

### 5.3 Rotação, revogação e vazamento

- **Rotação**: a cada 30 dias, escalonada (uma conta por vez, nunca as 8 no mesmo dia). O dono gera o novo token na conta do bot, grava no lugar do grupo (Keychain do Mac M4, ou segredo de rede do ambiente `flowi-m1-n`) e no Secret Manager (nova versão), faz o teste de fumaça da conta e só então revoga o antigo. Um aviso 7 dias antes da expiração sai de um job agendado que lê `token_expira_em` do cadastro (issue I5).
- **Revogação de rotina**: conta parada há mais de 30 dias perde o token, e a conta é marcada `suspensa` no cadastro.
- **Vazamento** (token visto em log, chat, commit, issue ou alerta de secret scanning):
  1. Revogar o token na hora (Settings → Developer settings da conta, ou o dono da organização revoga em *Personal access tokens → Active tokens*).
  2. Remover a conta da equipe se houver suspeita de uso.
  3. Ver no audit log da organização o que o login fez desde a última rotação.
  4. Apagar o vestígio (editar o comentário; se estiver em commit, abrir a pausa obrigatória para reescrita de histórico).
  5. Gerar novo token, fazer o teste de fumaça e registrar o incidente numa issue de governança, **sem o valor do token**.
- Secret scanning e push protection ligados em todos os repositórios **(a confirmar se o plano da organização inclui para repositórios privados)**.

### 5.4 Roteiro de entrega que o dono segue (por conta)

1. Criar a conta `KlaudeM4-1` com um e-mail que o dono controla e que seja exclusivo da conta (um alias serve).
2. Ligar 2FA (TOTP) e guardar a semente e os códigos de recuperação no gerenciador de senhas do dono.
3. Anotar o ID numérico (`gh api users/KlaudeM4-1 --jq .id`) em `contas-bot.local.json`.
4. Convidar a conta para a organização como Member, na equipe `bots-m4` ou `bots-m1`, e aceitar o convite logado como o bot.
5. Logado como o bot, gerar o fine-grained PAT da seção 3.2 (30 dias) e aprovar o pedido como dono da organização, se a aprovação estiver ligada.
6. Gravar o token **direto** no lugar do grupo e no Secret Manager, sem passar por chat nem por arquivo.

   **Conta M1:** criar o ambiente de nuvem `flowi-m1-n` (rede limitada, com `api.github.com` e `github.com`) e salvar o token nele como segredo de rede, pelo formulário seguro das configurações do ambiente. Uma sessão do Claude nesse ambiente pode abrir esse formulário (`request_credential`), mas o valor é digitado só pelo dono. A cópia no Secret Manager é feita do terminal do dono, com `gcloud secrets versions add flowi-gh-klaudem1-n --data-file=-`, colando o token no `stdin` sem eco.

   **Conta M4:** no Mac M4, gravar no Keychain e copiar para o Secret Manager:
   ```bash
   security add-generic-password -U -s "flowi-gh/KlaudeM4-1" -a KlaudeM4-1 -w
   ```
   ```bash
   security find-generic-password -s "flowi-gh/KlaudeM4-1" -a KlaudeM4-1 -w | gcloud secrets versions add flowi-gh-klaudem4-1 --data-file=-
   ```
   O `-w` sem valor faz o `security` pedir o token no terminal, sem deixá-lo no histórico do shell.
7. Preencher `token_expira_em` e `status: "ativa"` no cadastro.
8. Rodar o teste de fumaça da conta (seção 9).
9. Avisar o orquestrador, por exemplo numa issue de governança: "conta `KlaudeM4-1` pronta". **Nunca** mandar o token.

## 6. Atribuição de contas aos agentes

- **Regra de escolha: por tipo de tarefa, depois rodízio dentro do grupo.**
  - Tarefa que altera código ou abre PR de produto: grupo M4.
  - Campos do projeto, labels, `pr-check`, `worklog-board`, varreduras e registros: grupo M1.
  - Dentro do grupo, a conta livre com **mais cota restante** (`gh api rate_limit`, que não gasta cota).
- **Exclusividade (lease).** Um script `flowi-tools/gh-account.mjs` com `lease --group m4|m1 --session <id> --run <run>`, `release` e `status`:
  - o lock é atômico por conta: `mkdir ~/.flowi/gh-accounts/<login>.lock` (falha se já existir), com `owner.json` dentro (sessão, PID, run, hora);
  - o heartbeat a cada 60 s atualiza `owner.json`. Um lock sem heartbeat há 10 min é considerado órfão e pode ser tomado, e a tomada é registrada;
  - `leases.jsonl` guarda o histórico (seção 4);
  - esse lock em arquivo vale para o **Mac M4**;
  - no **grupo M1 (nuvem)** o lease é o próprio ambiente: a conta `KlaudeM1-n` é usada só por sessões do ambiente `flowi-m1-n`, e o orquestrador inicia **no máximo uma sessão ativa por ambiente**. Antes de iniciar, ele confere as sessões ativas (`list_sessions`) e escolhe um ambiente M1 sem sessão em andamento.
- **Uma conta, uma sessão.** Duas sessões nunca dividem a mesma conta ao mesmo tempo. Leitura avulsa (consultas de status) pode usar qualquer conta livre do mesmo grupo sem lease longo.
- **Quando a conta esgota a cota:**
  1. O wrapper `gh` (o `gh()` de `run-orchestrator.mjs` e um equivalente para o agente) detecta "rate limit" e lê `resetAt`.
  2. **Leituras**: troca para outra conta livre do **mesmo grupo** e repete.
  3. **Escritas ligadas a uma issue já assumida** (comentário, push, PR, merge): **não trocam de conta**, para não mudar a identidade no meio da issue. O agente espera até `resetAt`, registra a espera no worklog do run e retoma.
  4. Se a espera passar de 30 min, o agente pode **passar a issue** para outra conta do grupo: remove o próprio assignee, a nova conta se atribui, e a troca fica registrada no worklog. É o mesmo procedimento de "quem para antes de terminar" de `ISSUES.md`.
  5. Um grupo nunca usa conta do outro: M1 não tem permissão de push em produto, e M4 não deve gastar a cota de implementação com bookkeeping.
- **Número de agentes por grupo**: no máximo 4 sessões M4 e 4 M1 em paralelo. A quinta sessão do grupo espera um lease.

## 7. Aderência às regras do workspace

| Regra | Com contas Bot | Precisa alterar? |
|---|---|---|
| Nenhum código sem issue | sem mudança | não |
| Issue no projeto com Status, Priority, Run | sem mudança. Quem faz é M1, ou M4 na própria issue. Run continua `v{n}-klyff` | não |
| Quem assume se atribui (`ISSUES.md`, passo 4) | o texto atual diz "An agent assigns the Git user it works for (the `{gituser}` of the run)", ou seja, o dono. Com bots, o assignee passa a ser **a conta com que o agente roda** | **sim**, texto A |
| `gh issue create … --assignee @me` | `@me` passa a ser o bot, como deve ser | não (o efeito muda, a regra não) |
| PR fecha a issue com `Fixes …` | sem mudança | não |
| Nome de branch e título `runs/v{n}-{gituser}` | o `{gituser}` continua sendo o dono do run, não o bot | **sim**, texto B (só esclarece) |
| `pr-check` passa antes do merge | sem mudança. O `pr-check` exige assignee e aceita qualquer login | não |
| `pr-check-queue.mjs` (um lock por máquina) | roda com uma conta M1 | texto C |
| Modo `fast` | quem abriu o PR (o bot M4) mergeia depois do `pr-check` e põe `to-review`. Permissão Write basta | não |
| Modo `review` | o merge exige revisão de CODEOWNER humano. Os bots não aprovam | **sim**, texto D |
| Rótulo `to-review` | o bot M4 põe depois do merge (Write permite) | não |
| Arquivo de liberação do dono (`/Users/klyff/claude-go-ahead_approved.by.user`) | só existe na máquina do dono. Agentes na nuvem ou em outra máquina não o têm e se comportam como `review`. A conta não muda isso: a liberação continua ligada à máquina, não ao token | **sim**, texto E (só esclarece) |
| `BotCIFlowi` e `PR_CHECK_TOKEN` | sem mudança | não |

**Textos propostos (não aplicados):**

- **A, `instructions/ISSUES.md`, passo 4.** Trocar "An agent assigns the Git user it works for (the `{gituser}` of the run)." por:
  > An agent assigns the GitHub account it runs as (its bot account, `FLOWI_GH_ACCOUNT`, for example `KlaudeM4-1`), not the owner of the run. An agent with no bot account assigns the `{gituser}` of the run. An issue assigned to another bot account is not taken while that account holds a lease; when the lease is gone, take it over and record the handover in the run's worklog.
- **B, `instructions/GIT_AND_PRS.md`, após o passo 5.**
  > `{gituser}` is always the human who owns the run, even when a bot account opens the pull request. The pull request body names the bot account and the session on a line `Agent: <account> · session <id>`.
- **C, `instructions/GIT_AND_PRS.md`, seção do `pr-check`.**
  > On a machine with bot accounts, run the queue under a leased M1 account (`node flowi-tools/gh-account.mjs lease --group m1`), never under the owner's token.
- **D, `instructions/PAUSE_PROTOCOL.md` e `MERGE_POLICY.json` (`modes.review`).**
  > Under `review`, the required approval comes from a human code owner. An approval from a bot account (`KlaudeM4-*`, `KlaudeM1-*`, `BotCIFlowi`) never counts.
- **E, `AGENT_BOOTSTRAP.md`, item *Merge policy*.**
  > The approval file is read on the owner's machine only. A bot account does not carry it: an agent on any other machine behaves as `review`, whatever account it runs as.
- **F, nova seção `instructions/BOT_ACCOUNTS.md`.** Resume as seções 3 a 6 deste plano (grupos, permissões, lease, identidade, proibições, troca de conta), e o `AGENT_BOOTSTRAP.md` aponta para ela.

## 8. Riscos e controles

| Risco | Controle | Responsável |
|---|---|---|
| Vazamento de token | PAT de 30 dias, só no Keychain do Mac M4, no segredo de rede do ambiente M1 e no Secret Manager; `harm-scan` com padrões de token; secret scanning e push protection; roteiro de vazamento (5.3) | dono (revogação); agente (nunca imprimir) |
| Abuso de permissão (bot faz mais do que devia) | papel Member, permissões da seção 3, sem Admin, Secrets ou Workflows; revisão mensal do audit log filtrado pelos 8 logins | dono |
| Merge indevido | ruleset em `main` (sem force-push, sem deleção, sem bypass para bots); em `review`, aprovação de CODEOWNER humano; `pr-check` obrigatório; `alwaysPaused` | dono (rulesets); agente (`pr-check`) |
| Conta banida ou suspensa por política do GitHub | confirmar os Termos antes de criar as 8 (D1); começar com 2; plano B híbrido com App (seção 1); cada conta com e-mail próprio, 2FA e uso só por máquinas; nada de automação que pareça spam (rajadas de issue e comentário) | dono |
| Contas órfãs (sem uso, token ativo, dono esquecido) | cadastro `contas-bot.local.json` com `status`, `ultimo_uso` e `token_expira_em`; revogação depois de 30 dias parada; revisão trimestral; remoção da organização quando a conta for aposentada | dono |
| Custo de assentos | confirmar o plano e o preço (D2); se o custo pesar, híbrido (4 contas e 1 App) | dono |
| Dois agentes na mesma conta | lease atômico com heartbeat (seção 6) | orquestrador |
| Agente troca de conta no meio da issue e perde a rastreabilidade | escrita nunca troca de conta; a passagem é registrada (seção 6) | agente |
| Identidade errada no commit (git global) | `user.name` e `user.email` por worktree; o teste de fumaça confere o autor | agente |
| Fine-grained PAT sem suporte a Projects v2 | teste no piloto (E2); plano B com classic de escopo mínimo | dono e orquestrador |
| Cota do App, no caminho híbrido, insuficiente para M1 | medir em E1 e E6; economias da seção 2.4; um segundo App se preciso | orquestrador |

## 9. Etapas e critérios de aceite

Cada etapa é pequena e pode ser revertida sozinha.

| Etapa | O que fazer | Critério de aceite verificável |
|---|---|---|
| **E0, decisões** | o dono decide D1–D6 | decisões registradas numa issue de governança |
| **E1, medir o consumo** | medir em `rateLimit.cost` as ações da tabela 2.2, na conta atual | tabela com o custo real de cada ação, anexada à issue I1 |
| **E2, piloto com 2 contas** | o dono cria `KlaudeM4-1` e `KlaudeM1-1` e entrega os tokens (roteiro 5.4) | teste de fumaça das 2 contas verde (abaixo) |
| **E3, lease e wrapper** | `gh-account.mjs` (lease, release, status) e o wrapper de troca por cota | dois agentes pedem lease do grupo M1 ao mesmo tempo e recebem contas diferentes; o terceiro espera |
| **E4, economias** | IDs em cache, item pelo `projectItems` da issue, mutação única dos 3 campos, REST para PR e issue | editar os 3 campos de uma issue custa no máximo 3 pontos GraphQL (medido); nenhum script chama `item-list` para achar um item |
| **E5, regras** | aplicar os textos A–F por PR em `flowi-agentic-governance` (depois da aprovação do dono) | PR mergeado; `pr-check` verde |
| **E6, escala** | as outras 6 contas (ou o App, no híbrido) | teste de fumaça das 8 verde; 7 dias sem estouro de cota do dono (`gh api rate_limit` do dono nunca abaixo de 20% em amostra horária) |
| **E7, operação** | aviso de expiração, revisão do audit log, rotação escalonada | primeira rotação feita sem interromper agente |

**Teste de fumaça por conta** (rodar com `GH_TOKEN` da conta, numa issue de teste em `flowi-agentic-governance`, rotulada `documentation` e `project:governance`):

1. `gh api user --jq .login` devolve o login da conta.
2. `gh api rate_limit --jq .resources.graphql` da conta: anotar `used`.
3. `gh issue view <n> -R flowiagentic/flowi-agentic-governance --json title` funciona, e o `used` **da conta** sobe enquanto o `used` **do dono** não muda (o dono roda o mesmo `rate_limit` com o token dele antes e depois). É este o critério do pedido: o consumo aparece na cota da conta, não na do dono.
4. M1: `gh issue edit <n> --add-assignee @me` atribui a conta; Status, Priority e Run da issue de teste são editados no projeto; `gh issue edit <n> --remove-assignee @me` desfaz.
5. M4: num branch `runs/v{n}-klyff/smoke-<login>` com um arquivo em `runs/`, um commit sai com o autor `<login> <ID+login@users.noreply…>`, o PR em draft é aberto, `pr-check` roda, e o PR é fechado sem merge.
6. Negativos (devem falhar): ler `gh secret list -R flowiagentic/flowi-agentic-governance`; editar a proteção de `main`; M1 dar push em `flowi-backend`; alterar um arquivo em `.github/workflows/`.

**Plano de reversão:**
- Por conta: revogar o token, tirar a conta da equipe e marcá-la `suspensa` no cadastro. Os agentes caem para a próxima conta do grupo.
- Geral: `export FLOWI_GH_ACCOUNTS=off` faz o orquestrador não fazer lease e usar o token do dono, como hoje. Os textos A–F são revertidos por `git revert -m 1 <merge commit>` do PR de regras (pausa de rollback, `alwaysPaused`).
- As issues atribuídas a bots podem ser reatribuídas ao dono em lote: `gh issue edit … --remove-assignee <bot> --add-assignee klyff`, por REST, com uma conta M1.

## 10. Issues a abrir

| # | Repositório | Título | Escopo | Rótulos sugeridos |
|---|---|---|---|---|
| I1 | `flowi-agentic-governance` | Medir o custo de API por ação dos agentes | etapa E1: tabela 2.2 com números reais | `documentation`, `project:governance`, `P1` |
| I2 | `flowi-agentic-governance` | Contas Bot: regras de identidade, atribuição e merge | textos A–F e `instructions/BOT_ACCOUNTS.md` | `documentation`, `project:governance`, `P1` |
| I3 | `flowi-tools` | `gh-account.mjs`: lease, troca de conta por cota e heartbeat | etapa E3 | `enhancement`, `project:tools`, `P1` |
| I4 | `flowi-agentic-governance` | Cortar consumo GraphQL: IDs em cache, item pela issue, 3 campos numa mutação, REST para PR e issue | etapa E4, em `run-orchestrator.mjs`, `worklog-board.mjs` e nos comandos das regras | `enhancement`, `project:governance`, `P0` (resolve parte do estouro sem depender das contas) |
| I5 | `flowi-infra` | Segredos das contas Bot: Secret Manager, acesso e aviso de expiração | segredos `flowi-gh-*`, IAM, job de aviso 7 dias antes | `enhancement`, `project:infra`, `P1` |
| I6 | `flowi-infra` | Rulesets e CODEOWNERS humanos em todos os repositórios | `main` sem force-push nem deleção, sem bypass de bots; CODEOWNERS com a equipe `humans` | `enhancement`, `project:infra`, `P1` |
| I7 | `flowi-agentic-governance` | `harm-scan`: detectar tokens do GitHub | padrões `github_pat_`, `ghp_`, `ghs_` | `enhancement`, `project:governance`, `P2` |
| I8 | `flowi-agentic-governance` | Registro de conta no worklog do run (`record --account`) | campo `account` em `WORKLOG.jsonl` e trailers `Flowi-*` | `enhancement`, `project:governance`, `P2` |
| I9 | `flowi-agentic-governance` | Piloto das contas `KlaudeM4-1` e `KlaudeM1-1` | etapa E2 e teste de fumaça | `enhancement`, `project:governance`, `P1` |
| I10 | `flowi-agentic-governance` | Escala para 8 contas (ou híbrido com App) | etapa E6, depende de I9 e D1/D2 | `enhancement`, `project:governance`, `P2` |

## Decisões que dependem do dono

| # | Decisão | Recomendação |
|---|---|---|
| D1 | Oito contas de máquina de uma só pessoa estão dentro dos Termos do GitHub? | Ler a seção B.3 dos Termos e, se houver dúvida, perguntar ao suporte do GitHub **antes** de criar as 8. Até lá, só o piloto com 2 |
| D2 | Custo de assento | Confirmar o plano atual. Se os 8 assentos pesarem, adotar o híbrido (4 contas M4 e 1 App para M1) |
| D3 | Contas de usuário, App ou híbrido | Contas de usuário para M4 (precisam ser assignee). Para M1, contas se D1 e D2 forem favoráveis, senão App |
| D4 | Fine-grained ou classic | Fine-grained com 30 dias; classic de escopo mínimo só se o piloto mostrar que Projects v2 não funciona com fine-grained |
| D5 | M4 com Write em `flowi-infra`? | Não no início: Triage, com PRs de infra abertos e mergeados por humano até haver rulesets (I6) |
| D6 | Onde guardar os tokens | M4 no Keychain do Mac M4; M1 como segredo de rede de um ambiente de nuvem por conta; Secret Manager do GCP só como cópia de recuperação |
| D7 | Logins com hífen (`KlaudeM4-1`) | Aceitar, porque `_` não é permitido |
| D8 | M4 e M1 | **Decidido pelo dono**: M1 são as sessões do Claude na nuvem, M4 é o outro Mac. Cada grupo fica preso ao seu lugar |
| D9 | Ordem: economias (I4) antes das contas? | Sim, I4 em paralelo ao piloto. Ela reduz o estouro já, sem custo e sem risco nos Termos |
