# Roadmap: de "Meus Editais" a uma plataforma profissional

> **Objetivo:** usar o Meus Editais como projeto de portfólio para virar uma profissional de TI completa, com foco em **desenvolvimento de automações e inteligência artificial para bancos**, cobrindo **arquitetura, cloud e FinOps**.
>
> O app continua útil durante toda a jornada: cada fase entrega algo que funciona e ensina um conjunto de competências que o mercado bancário cobra.

---

## Sumário

1. [Como usar este roadmap](#como-usar-este-roadmap)
2. [Arquitetura alvo](#arquitetura-alvo)
3. [Stack e justificativas](#stack-e-justificativas)
4. [Estrutura do repositório](#estrutura-do-repositório)
5. [Fase 0: Fundamentos e preparação](#fase-0-fundamentos-e-preparação)
6. [Fase 1: API core em Java + Spring Boot](#fase-1-api-core-em-java--spring-boot)
7. [Fase 2: Front-end em Next.js](#fase-2-front-end-em-nextjs)
8. [Fase 3: Serviço de IA em Python](#fase-3-serviço-de-ia-em-python)
9. [Fase 4: Mensageria e processamento assíncrono](#fase-4-mensageria-e-processamento-assíncrono)
10. [Fase 5: Segurança e identidade](#fase-5-segurança-e-identidade)
11. [Fase 6: Qualidade e CI/CD](#fase-6-qualidade-e-cicd)
12. [Fase 7: Cloud AWS + Terraform](#fase-7-cloud-aws--terraform)
13. [Fase 8: Observabilidade e confiabilidade](#fase-8-observabilidade-e-confiabilidade)
14. [Fase 9: FinOps](#fase-9-finops)
15. [Fase 10: Automações](#fase-10-automações)
16. [Fase 11: IA avançada e governança](#fase-11-ia-avançada-e-governança)
17. [Fase 12: Padrões de arquitetura bancária e escala](#fase-12-padrões-de-arquitetura-bancária-e-escala)
18. [Trilha de certificações](#trilha-de-certificações)
19. [Leituras recomendadas](#leituras-recomendadas)
20. [Como transformar isso em portfólio](#como-transformar-isso-em-portfólio)
21. [Painel de progresso](#painel-de-progresso)

---

## Como usar este roadmap

- **Uma fase por vez.** Só avance quando os *critérios de conclusão* da fase estiverem cumpridos.
- **Estimativas** consideram cerca de **10 horas por semana**. Ajuste ao seu ritmo; o importante é a ordem, não o prazo.
- **Cada decisão importante vira um ADR** (*Architecture Decision Record*) em `docs/adr/`. Isso é prática real de arquitetura e ótimo material para entrevistas.
- **Tudo roda localmente até a Fase 7.** A conta na AWS só entra quando houver algo para publicar, e já com alerta de orçamento configurado.
- **Marque o progresso** no [painel](#painel-de-progresso) no fim deste arquivo.

### Modelo de ADR

```markdown
# ADR-000X: <título da decisão>
- Status: proposta | aceita | substituída por ADR-00YY
- Data: AAAA-MM-DD

## Contexto
O problema e as restrições (custo, prazo, segurança, conhecimento do time).

## Decisão
O que foi escolhido.

## Alternativas consideradas
Opção A (prós/contras), opção B (prós/contras).

## Consequências
O que fica mais fácil, o que fica mais difícil, o que precisa ser monitorado.
```

---

## Arquitetura alvo

```
                         ┌───────────────────────────┐
  Usuária ──► Navegador ─┤ Next.js (Vercel)          │
                         └─────────────┬─────────────┘
                                       │ HTTPS + JWT (OIDC)
                         ┌─────────────▼─────────────┐        ┌──────────────┐
                         │ API Java / Spring Boot    │───────►│ PostgreSQL   │
                         │ (hexagonal, casos de uso) │        │ (RDS / Neon) │
                         └──────┬──────────────┬─────┘        └──────────────┘
              upload do PDF     │              │ evento "ImportacaoSolicitada"
                         ┌──────▼─────┐  ┌─────▼──────┐   (via outbox)
                         │ S3         │  │ Fila (SQS) │
                         └──────▲─────┘  └─────┬──────┘
                                │              │
                         ┌──────┴──────────────▼─────┐        ┌──────────────┐
                         │ Worker Python (FastAPI)   │───────►│ API Claude   │
                         │ extração, avaliações, custo│        └──────────────┘
                         └───────────────────────────┘

  Transversal: Terraform (infra), GitHub Actions (CI/CD), OpenTelemetry (observabilidade),
               Keycloak/Cognito (identidade), Secrets Manager, tags + Budgets (FinOps)
```

**Fluxo principal (importar edital):**
1. A usuária envia um PDF ou texto pelo front.
2. A API salva o arquivo no S3 e cria uma `importacao` com status `PENDENTE`, na mesma transação em que grava o evento na tabela *outbox*.
3. Um publicador lê a outbox e envia o evento para a fila.
4. O worker Python consome o evento, chama o Claude, valida o resultado e devolve o edital estruturado e o custo em tokens.
5. A API grava o edital (status `AGUARDANDO_REVISAO`), e a usuária revisa e aprova (*human-in-the-loop*).
6. O progresso de estudo é marcado por **ID de tópico**, nunca por posição.

---

## Stack e justificativas

| Camada | Tecnologia | Por que no contexto bancário |
|---|---|---|
| Backend core | Java 21, Spring Boot 3, Spring Data JPA, Flyway | É o padrão de sistemas bancários e cai em concursos de TI. |
| IA e automação | Python 3.12+, FastAPI, Pydantic, SDK `anthropic` | Linguagem padrão de IA, dados e automação. |
| Front-end | Next.js, TypeScript | Mercado amplo e deploy simples na Vercel. |
| Banco de dados | PostgreSQL | Relacional, ACID, maduro. |
| Mensageria | RabbitMQ (local) e SQS (AWS) | Arquitetura orientada a eventos, como em pagamentos e conciliação. |
| Armazenamento | S3 (MinIO ou LocalStack localmente) | Guarda os documentos. |
| Identidade | Keycloak (local) e Cognito ou Keycloak (AWS) | OAuth2/OIDC, o padrão corporativo. |
| Infraestrutura | Docker, Docker Compose, Terraform | Infraestrutura como código: auditável e reproduzível. |
| CI/CD | GitHub Actions | Pipeline com testes, SAST e deploy. |
| Observabilidade | OpenTelemetry, Prometheus/Grafana ou CloudWatch | Logs, métricas e traces. |
| Cloud | AWS (alternativa: Azure) | Os conceitos são transferíveis entre provedores. |

---

## Estrutura do repositório

Monorepo, para facilitar o estudo e a revisão:

```
meus-editais/
├── apps/
│   └── web/                  # Next.js (Fase 2)
├── services/
│   ├── api/                  # Java / Spring Boot (Fase 1)
│   └── ia-worker/            # Python / FastAPI (Fase 3)
├── infra/
│   ├── docker/               # Dockerfiles auxiliares
│   └── terraform/            # módulos e ambientes (Fase 7)
├── docs/
│   ├── adr/                  # decisões de arquitetura
│   ├── arquitetura/          # diagramas C4
│   └── runbooks/             # o que fazer quando algo quebra
├── evals/                    # conjunto de editais de teste para a IA
├── docker-compose.yml        # sobe tudo localmente
├── index.html                # versão atual (mantida até a Fase 2)
└── ROADMAP.md
```

> Ao mover o front para `apps/web`, configure o *Root Directory* do projeto na Vercel para essa pasta.

---

## Fase 0: Fundamentos e preparação

**Duração estimada:** 2 a 3 semanas

### Objetivos de aprendizado
- Git com fluxo profissional: branches, PRs, commits semânticos (*Conventional Commits*).
- Linux e terminal: navegação, permissões, processos, variáveis de ambiente.
- HTTP: métodos, status codes, headers, cookies, CORS, REST.
- Docker: imagem, container, volume, rede, Compose.
- Modelagem C4 (contexto, containers, componentes).

### Entregas
- [ ] Criar a estrutura de pastas do monorepo.
- [ ] `docker-compose.yml` subindo **PostgreSQL** e **pgAdmin** (ou DBeaver local).
- [ ] Diagrama C4 nível 1 e 2 da arquitetura alvo em `docs/arquitetura/`.
- [ ] ADR-0001: "Monorepo com serviços em Java e Python".
- [ ] Proteção da branch `main` no GitHub (PR obrigatório).

### Critérios de conclusão
- `docker compose up` sobe o banco, e você consegue conectar nele.
- Você sabe explicar a diferença entre imagem e container, e entre 401 e 403.

---

## Fase 1: API core em Java + Spring Boot

**Duração estimada:** 6 a 8 semanas

### Objetivos de aprendizado
- Java moderno: records, *streams*, `Optional`, *sealed classes*.
- Spring Boot: injeção de dependência, *profiles*, configuração, validação (Bean Validation).
- JPA/Hibernate: entidades, relacionamentos, *lazy loading*, problema N+1, transações.
- Migrations com Flyway.
- **Arquitetura hexagonal** (*ports & adapters*) e princípios SOLID.
- Design de API REST: recursos, paginação, versionamento, erros padronizados (RFC 9457, *Problem Details*).

### Modelo de dados

```sql
-- V1__esquema_inicial.sql
create table edital (
  id           uuid primary key,
  usuario_id   uuid not null,
  nome         varchar(200) not null,
  subtitulo    varchar(300),
  status       varchar(30) not null,         -- RASCUNHO, AGUARDANDO_REVISAO, ATIVO, ARQUIVADO
  criado_em    timestamptz not null default now(),
  atualizado_em timestamptz not null default now()
);

create table disciplina (
  id         uuid primary key,
  edital_id  uuid not null references edital(id) on delete cascade,
  ordem      int  not null,
  titulo     varchar(300) not null,
  unique (edital_id, ordem)
);

create table topico (
  id             uuid primary key,
  disciplina_id  uuid not null references disciplina(id) on delete cascade,
  ordem          int  not null,
  texto          text not null,
  unique (disciplina_id, ordem)
);

create table progresso (
  usuario_id   uuid not null,
  topico_id    uuid not null references topico(id) on delete cascade,
  estudado_em  timestamptz not null default now(),
  primary key (usuario_id, topico_id)
);

create table importacao (
  id              uuid primary key,
  usuario_id      uuid not null,
  status          varchar(30) not null,       -- PENDENTE, PROCESSANDO, CONCLUIDA, ERRO
  origem          varchar(10) not null,       -- TEXTO, PDF
  arquivo_chave   varchar(500),               -- chave no S3
  edital_id       uuid references edital(id),
  erro            text,
  tokens_entrada  int,
  tokens_saida    int,
  custo_usd       numeric(10,6),
  criado_em       timestamptz not null default now(),
  concluido_em    timestamptz
);
```

> **Lição de arquitetura:** a versão atual guarda o progresso como `"disciplina-tópico"` (índices). Editar o edital desloca as marcações. Com o `topico_id` estável, esse problema desaparece. Registre essa decisão no ADR-0002.

### Organização do código (hexagonal)

```
services/api/src/main/java/br/meuseditais/
├── domain/            # Edital, Disciplina, Topico, regras puras (sem Spring)
├── application/       # casos de uso: ImportarEdital, MarcarTopico, CalcularProgresso
│   └── port/
│       ├── in/        # interfaces dos casos de uso
│       └── out/       # EditalRepository, ExtratorDeEdital, ArmazenamentoDeArquivos
├── adapter/
│   ├── in/web/        # controllers REST, DTOs
│   └── out/
│       ├── persistence/   # JPA
│       └── storage/       # S3 / MinIO
└── config/
```

### Endpoints iniciais

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/v1/editais` | Lista os editais da usuária |
| `GET` | `/api/v1/editais/{id}` | Detalha um edital com disciplinas e tópicos |
| `POST` | `/api/v1/editais` | Cria um edital manualmente |
| `PUT` | `/api/v1/editais/{id}/topicos/{topicoId}/progresso` | Marca um tópico como estudado |
| `DELETE` | `/api/v1/editais/{id}/topicos/{topicoId}/progresso` | Desmarca |
| `GET` | `/api/v1/editais/{id}/progresso` | Percentual geral e por disciplina |

### Entregas
- [ ] Projeto Spring Boot criado (Spring Initializr): Web, Data JPA, Validation, Flyway, PostgreSQL, Actuator.
- [ ] Migrations com o esquema acima.
- [ ] Script de *seed* importando os 3 editais atuais do `index.html`.
- [ ] Endpoints da tabela, com respostas de erro no formato *Problem Details*.
- [ ] Documentação OpenAPI (springdoc), com Swagger UI em `/swagger-ui`.
- [ ] Testes de unidade do domínio (JUnit 5) e testes de integração com **Testcontainers**.
- [ ] Dockerfile da API e serviço no `docker-compose.yml`.

### Critérios de conclusão
- A API sobe pelo Compose e o Swagger mostra todos os endpoints.
- O domínio não importa nada do Spring (verificável com **ArchUnit**).
- A cobertura de testes do domínio passa de 80%.

---

## Fase 2: Front-end em Next.js

**Duração estimada:** 3 a 4 semanas

### Objetivos de aprendizado
- React: componentes, estado, efeitos, formulários.
- Next.js: App Router, *server components* × *client components*, variáveis de ambiente.
- Consumo de API: tratamento de erro, *loading states*, cache (TanStack Query).
- Acessibilidade básica (você já tem bons hábitos no `index.html`: foco visível, contraste, modo escuro).

### Entregas
- [ ] `apps/web` com Next.js + TypeScript.
- [ ] Recriar a tela atual: abas de editais, barra de progresso, busca, filtros, expandir tudo, copiar tópico.
- [ ] Consumir a API da Fase 1 (cliente gerado a partir do OpenAPI, por exemplo com `openapi-typescript`).
- [ ] Tela "Importar edital": texto ou PDF, envio e acompanhamento do status.
- [ ] Tela de **revisão** do edital gerado antes de ativar.
- [ ] Deploy na Vercel com *preview* por PR.

### Critérios de conclusão
- Tudo o que o `index.html` faz hoje funciona na nova versão.
- O `index.html` antigo pode ser removido (ADR-0003: "Migração do front para Next.js").

---

## Fase 3: Serviço de IA em Python

**Duração estimada:** 4 a 6 semanas

### Objetivos de aprendizado
- Python profissional: ambientes virtuais (`uv` ou `venv`), tipagem, Pydantic, testes com `pytest`.
- FastAPI: rotas, validação, documentação automática.
- LLMs na prática: prompts de sistema, **saídas estruturadas** (JSON validado por esquema), PDFs como entrada, limites de contexto, custo por token.
- **Avaliação (evals):** medir a qualidade da IA com dados, e não por impressão.
- Riscos: alucinação, **prompt injection** (o PDF é uma entrada não confiável), recusas do modelo, timeouts.

### Entregas
- [ ] `services/ia-worker` com FastAPI e o SDK `anthropic`.
- [ ] Porta `ExtratorDeEdital` na API Java, com o adaptador chamando o worker por HTTP (temporário; na Fase 4 isso vira fila).
- [ ] Prompt de sistema versionado em arquivo (`prompts/extrair_edital_v1.md`).
- [ ] Saída validada por um modelo Pydantic: `nome`, `subtitulo`, `disciplinas[].titulo`, `disciplinas[].topicos[]`.
- [ ] Registro de `tokens_entrada`, `tokens_saida` e `custo_usd` em cada chamada.
- [ ] Tratamento de `stop_reason` (resposta cortada, recusa) e de erros da API (retry com *backoff*).
- [ ] **Conjunto de avaliação** em `evals/`: pelo menos 10 editais reais com a saída esperada revisada à mão.
- [ ] Script `evals/rodar.py` com as métricas:
  - acerto do número de disciplinas;
  - precisão e *recall* de tópicos (comparação normalizada);
  - custo e tempo médios por edital.
- [ ] ADR-0004: "Escolha de modelo e nível de esforço", decidida **com base nas métricas dos evals**.

### Boas práticas de segurança para IA
- A chave da API fica só em variável de ambiente ou *secrets manager*, nunca no Git.
- O texto do PDF entra como **dado**, nunca como instrução. O prompt de sistema deixa isso explícito.
- O resultado sempre passa pela revisão humana antes de virar edital ativo.
- Limite de tamanho do arquivo e de importações por usuária por dia.

### Critérios de conclusão
- Os evals rodam com um comando e geram um relatório.
- Você consegue justificar com números por que escolheu aquele modelo e aquele prompt.

---

## Fase 4: Mensageria e processamento assíncrono

**Duração estimada:** 3 a 4 semanas

### Objetivos de aprendizado
- Filas e tópicos; produtor e consumidor; *at-least-once delivery*.
- **Idempotência:** o mesmo evento processado duas vezes não pode duplicar o edital.
- **Transactional Outbox:** gravar o dado e o evento de forma atômica.
- *Retries*, *backoff* e **DLQ** (*dead-letter queue*).
- Máquina de estados de um processo (`PENDENTE → PROCESSANDO → CONCLUIDA | ERRO`).

### Entregas
- [ ] RabbitMQ no `docker-compose.yml` (ou LocalStack com SQS, para já usar a API da AWS).
- [ ] Tabela `outbox` e publicador agendado na API.
- [ ] O worker consome `ImportacaoSolicitada` e publica `ImportacaoConcluida` ou `ImportacaoFalhou`.
- [ ] Chave de idempotência (`importacao_id`) checada antes de processar.
- [ ] DLQ configurada, e um *runbook* em `docs/runbooks/dlq.md` explicando como reprocessar.
- [ ] Atualização de status em tempo real no front (SSE ou *polling*).

### Critérios de conclusão
- Derrubar o worker no meio do processamento não perde nem duplica importações.
- Você sabe explicar por que o outbox existe (o problema do *dual write*).

---

## Fase 5: Segurança e identidade

**Duração estimada:** 3 a 4 semanas

### Objetivos de aprendizado
- OAuth2 e OpenID Connect: *authorization code + PKCE*, tokens de acesso e atualização, *scopes*.
- Spring Security como *resource server* (validação de JWT).
- **OWASP Top 10** e **OWASP API Security Top 10**.
- Gestão de segredos, princípio do menor privilégio, criptografia em trânsito e em repouso.
- **LGPD:** dados pessoais, base legal, minimização, direito de exclusão.

### Entregas
- [ ] Keycloak no Compose, com o *realm* `meus-editais`.
- [ ] Login no front via OIDC e a API validando o JWT.
- [ ] Autorização: a usuária só vê os próprios editais (teste automatizado provando isso).
- [ ] *Rate limiting* na importação.
- [ ] Endpoint de exclusão de conta que apaga todos os dados (LGPD).
- [ ] Cabeçalhos de segurança no front (CSP, HSTS).
- [ ] Documento `docs/seguranca.md` com o modelo de ameaças (STRIDE) do fluxo de importação.

### Critérios de conclusão
- Nenhum segredo no repositório (verificado por *secret scanning*).
- Um usuário não consegue acessar dados de outro, nem manipulando IDs na URL.

---

## Fase 6: Qualidade e CI/CD

**Duração estimada:** 2 a 3 semanas

### Objetivos de aprendizado
- Pirâmide de testes: unidade, integração, contrato, ponta a ponta.
- Integração contínua e entrega contínua.
- **DevSecOps:** SAST, análise de dependências, *container scanning*.
- Versionamento semântico e *changelog*.

### Entregas
- [ ] Workflow do GitHub Actions por serviço, disparado só quando a pasta dele muda:
  - `api`: build Maven/Gradle, testes, ArchUnit, cobertura (JaCoCo);
  - `ia-worker`: `ruff`, `mypy`, `pytest`;
  - `web`: lint, *type check*, testes.
- [ ] Testes ponta a ponta com Playwright no fluxo "importar → revisar → marcar tópico".
- [ ] Segurança no pipeline: CodeQL (SAST), Dependabot, Trivy nas imagens Docker.
- [ ] Evals da IA rodando no CI quando o prompt muda (com orçamento limitado).
- [ ] Badge de status no README.

### Critérios de conclusão
- Nenhum PR entra na `main` com testes quebrados ou vulnerabilidade crítica.

---

## Fase 7: Cloud AWS + Terraform

**Duração estimada:** 6 a 8 semanas

### Antes de criar qualquer recurso
- [ ] Ativar MFA na conta raiz e criar um usuário/perfil IAM para o dia a dia.
- [ ] Criar um **AWS Budget** com alerta (por exemplo, US$ 10/mês) **antes de tudo**.
- [ ] Definir a política de tags: `projeto`, `ambiente`, `componente`, `responsavel`.

### Objetivos de aprendizado
- Fundamentos AWS: regiões, zonas de disponibilidade, VPC, sub-redes públicas e privadas, *security groups*.
- IAM: *roles*, *policies*, menor privilégio, sem chaves de longa duração no CI (OIDC do GitHub com a AWS).
- Serviços: ECS Fargate ou App Runner, RDS PostgreSQL, S3, SQS, Secrets Manager, CloudWatch, ECR.
- Terraform: *providers*, *state* remoto (S3 + *lock*), módulos, *workspaces* ou pastas por ambiente, `plan` × `apply`.
- *Well-Architected Framework*: os 6 pilares (excelência operacional, segurança, confiabilidade, eficiência de performance, otimização de custos, sustentabilidade).
- Regulação: **Resolução CMN nº 4.893/2021** (política de segurança cibernética e contratação de processamento e armazenamento em nuvem por instituições financeiras).

### Entregas
- [ ] `infra/terraform/modules/`: `rede`, `banco`, `fila`, `armazenamento`, `servico`.
- [ ] `infra/terraform/envs/dev` (e depois `prod`).
- [ ] Deploy da API e do worker como containers (imagens no ECR).
- [ ] RDS em sub-rede privada, sem acesso público.
- [ ] Segredos no Secrets Manager e injetados nos containers.
- [ ] Pipeline de deploy: `terraform plan` comentado no PR, `apply` após o *merge*.
- [ ] ADR-0005: "ECS Fargate × App Runner × Lambda", com o custo estimado de cada opção.
- [ ] Desenho da arquitetura AWS em `docs/arquitetura/aws.md`.

### Critérios de conclusão
- `terraform destroy` seguido de `terraform apply` recria o ambiente do zero.
- Todos os recursos têm as tags obrigatórias.

---

## Fase 8: Observabilidade e confiabilidade

**Duração estimada:** 2 a 3 semanas

### Objetivos de aprendizado
- Os três pilares: **logs** estruturados, **métricas** e **traces** distribuídos.
- OpenTelemetry nos três serviços, com o *trace* atravessando a fila.
- SLI, SLO e *error budget*.
- Padrões de resiliência: *timeout*, *retry*, *circuit breaker* (Resilience4j), *bulkhead*.

### Entregas
- [ ] OpenTelemetry na API (Java agent), no worker (Python) e no front.
- [ ] Dashboard com: importações por status, tempo de processamento (p50/p95), taxa de erro, tokens por importação.
- [ ] SLOs definidos, por exemplo:
  - 99% das importações concluídas em menos de 2 minutos;
  - 99,5% de disponibilidade da API de leitura.
- [ ] Alertas para DLQ com mensagens, erro acima do SLO e custo diário acima do esperado.
- [ ] *Circuit breaker* na chamada à API do Claude.
- [ ] *Runbooks* para os alertas.

### Critérios de conclusão
- A partir de um erro no front, você chega ao *trace* completo até a chamada ao Claude.

---

## Fase 9: FinOps

**Duração estimada:** 3 a 4 semanas (e depois contínua)

### Objetivos de aprendizado
- O *framework* da FinOps Foundation: fases **Inform → Optimize → Operate**, princípios e *personas*.
- Modelos de cobrança: sob demanda, *Savings Plans*, instâncias reservadas, *spot*.
- **Economia unitária** (*unit economics*): custo por transação de negócio.
- *Showback* e *chargeback*.
- Custo de IA: tokens de entrada e saída, cache de prompt, escolha de modelo e nível de esforço, processamento em lote.

### Entregas

**Inform (visibilidade)**
- [ ] Tags de alocação de custo ativadas no *Billing*.
- [ ] Relatórios do **Cost Explorer** por `componente` e `ambiente`.
- [ ] Exportação de custos (CUR / *Data Exports*) para o S3 e consulta via Athena.

**Optimize (otimização)**
- [ ] Métrica principal: **custo por edital importado** = (custo de IA + custo proporcional de infraestrutura) ÷ importações.
- [ ] Outras métricas: custo por usuária ativa, % de recursos tagueados, custo ocioso.
- [ ] Experimentos documentados, cada um com o "antes e depois":
  - modelo e nível de esforço diferentes (usando os evals da Fase 3 para garantir a qualidade);
  - cache de prompt no prompt de sistema;
  - API de *batch* para importações sem urgência;
  - desligar o ambiente `dev` fora do horário (agendamento);
  - *right-sizing* dos containers e do RDS;
  - política de ciclo de vida no S3 (PDFs antigos indo para uma classe mais barata).

**Operate (governança)**
- [ ] Orçamentos por ambiente, com alertas.
- [ ] Detecção de anomalias de custo (*Cost Anomaly Detection*).
- [ ] Checagem de custo no PR (por exemplo, **Infracost** comentando o impacto do `terraform plan`).
- [ ] Relatório mensal em `docs/finops/AAAA-MM.md`: gasto, custo unitário, ações e resultados.

### Critérios de conclusão
- Você consegue dizer quanto custa cada importação e o que fez para reduzir esse número.

---

## Fase 10: Automações

**Duração estimada:** 3 a 4 semanas

### Objetivos de aprendizado
- Agendamento e orquestração: cron, EventBridge Scheduler, Step Functions (ou Airflow, para estudo).
- *Web scraping* responsável: respeito a `robots.txt`, limites de requisição, termos de uso.
- Notificações: e-mail (SES), webhooks.
- Automação de processos com IA: classificação, extração, roteamento.

### Entregas
- [ ] **Monitor de editais:** uma tarefa agendada que verifica as fontes públicas cadastradas (sites de bancas, diários oficiais) e detecta novos editais.
- [ ] Classificação automática com IA: o edital é da sua área? (TI, desenvolvimento, dados...)
- [ ] Importação automática dos relevantes, com notificação por e-mail para revisão.
- [ ] **Comparador de editais:** destacar o que mudou entre duas versões (retificações) e entre editais do mesmo órgão.
- [ ] Relatório semanal automático: progresso, tópicos pendentes por disciplina, sugestão de foco.
- [ ] Fluxo orquestrado com Step Functions, com tratamento de erro em cada passo.

### Critérios de conclusão
- Um novo edital publicado numa fonte monitorada chega até você, já estruturado, sem nenhuma ação manual além da revisão.

---

## Fase 11: IA avançada e governança

**Duração estimada:** 6 a 8 semanas

### Objetivos de aprendizado
- **RAG** (*Retrieval-Augmented Generation*): *embeddings*, *chunking*, busca vetorial (pgvector), reordenação.
- Uso de ferramentas (*tool use*) e agentes: quando usar e quando **não** usar.
- Avaliação contínua: conjuntos de teste, LLM como avaliador, regressões.
- **Governança de IA em bancos:** risco de modelo, explicabilidade, rastreabilidade, revisão humana, viés, privacidade.

### Entregas
- [ ] **Assistente de estudo com RAG:** a usuária pergunta "o que estudar sobre LGPD para o Banestes?" e o assistente responde com base nos tópicos do edital e nos materiais que ela carregou, citando as fontes.
- [ ] **Gerador de questões** por tópico, no estilo da banca, com gabarito comentado e avaliação de qualidade.
- [ ] **Plano de estudos** gerado a partir da data da prova, do progresso e do peso das disciplinas.
- [ ] pgvector no PostgreSQL para a busca semântica.
- [ ] Registro de auditoria de cada chamada à IA: prompt (versão), modelo, entrada resumida, saída, custo, usuária, data.
- [ ] Documento `docs/governanca-ia.md`:
  - inventário dos usos de IA no sistema e o risco de cada um;
  - quais dados vão para o provedor de IA e por quê (LGPD);
  - onde há revisão humana;
  - como cada resposta pode ser rastreada e explicada;
  - plano de contingência se o provedor ficar indisponível.

### Critérios de conclusão
- Cada funcionalidade de IA tem eval próprio, custo medido e um responsável pela revisão.

---

## Fase 12: Padrões de arquitetura bancária e escala

**Duração estimada:** contínua (estudo aprofundado)

Esta fase é **para estudo**. Num app deste tamanho, aplicar tudo seria *overengineering*, e saber reconhecer isso também faz parte da arquitetura.

### Temas
- **Event-driven architecture:** eventos de domínio × eventos de integração, *schemas* versionados.
- **Saga** (orquestrada × coreografada) para transações distribuídas.
- **CQRS** e *event sourcing*: quando valem a pena (extratos, auditoria).
- **Kafka:** partições, *consumer groups*, ordenação, retenção.
- **Kubernetes:** *pods*, *deployments*, *services*, *ingress*, HPA; EKS na AWS.
- **API Gateway**, *service mesh*, *zero trust*.
- **Alta disponibilidade e recuperação de desastres:** RTO, RPO, *multi-AZ*, *multi-region*.
- **Open Finance Brasil:** padrões de API, consentimento, segurança (FAPI).
- **PIX:** visão geral da arquitetura e dos requisitos de disponibilidade.
- **Mainframe e modernização:** padrão *strangler fig*, integração com sistemas legados.

### Exercícios sugeridos
- [ ] Escrever um ADR hipotético: "Migrar a fila para Kafka?", com a conclusão de que **não** vale a pena agora, e por quê.
- [ ] Rodar a API num cluster local (kind ou minikube) com HPA.
- [ ] Desenhar (só no papel) uma saga de "transferência entre contas" com compensações.
- [ ] Definir RTO/RPO para o Meus Editais e testar a restauração de um *backup* do RDS.

---

## Trilha de certificações

Em ordem sugerida, alinhada às fases:

| Quando | Certificação | Emissor | Observação |
|---|---|---|---|
| Durante a Fase 7 | **AWS Certified Cloud Practitioner** | AWS | Base de cloud e de cobrança. |
| Após a Fase 7 | **AWS Certified Solutions Architect – Associate** | AWS | A mais valorizada para arquitetura. |
| Durante a Fase 9 | **FinOps Certified Practitioner** | FinOps Foundation | Diferencial raro em perfis de desenvolvimento. |
| Após a Fase 7 | **HashiCorp Certified: Terraform Associate** | HashiCorp | Comprova infraestrutura como código. |
| Opcional | Oracle Certified Professional: Java SE | Oracle | Útil para vagas Java mais tradicionais. |
| Opcional | AWS Certified Machine Learning Engineer – Associate ou equivalente | AWS | Se for aprofundar em ML na AWS. |
| Opcional (Fase 12) | CKAD (Kubernetes Application Developer) | CNCF / Linux Foundation | Se for trabalhar com Kubernetes. |

> Se o banco que você mira for focado em Microsoft, troque as certificações AWS pelas equivalentes da Azure: AZ-900, AZ-104/AZ-204 e AZ-305.
>
> Os nomes e códigos das provas mudam com o tempo. Confira sempre no site oficial do emissor.

---

## Leituras recomendadas

**Arquitetura e design**
- *Fundamentals of Software Architecture*, Mark Richards e Neal Ford
- *Clean Architecture*, Robert C. Martin
- *Designing Data-Intensive Applications*, Martin Kleppmann
- *Building Microservices*, Sam Newman
- *Release It!*, Michael T. Nygard (resiliência em produção)
- *Domain-Driven Design Distilled*, Vaughn Vernon

**Linguagens**
- *Effective Java*, Joshua Bloch
- *Fluent Python*, Luciano Ramalho

**Cloud e FinOps**
- *AWS Well-Architected Framework* (documentação oficial gratuita)
- *Cloud FinOps*, J.R. Storment e Mike Fuller
- Documentação e cursos da FinOps Foundation (finops.org)

**IA**
- *AI Engineering*, Chip Huyen
- Documentação da Anthropic sobre saídas estruturadas, cache de prompt e avaliações

**Regulação e segurança (Brasil)**
- Lei nº 13.709/2018 (LGPD)
- Resolução CMN nº 4.893/2021
- OWASP Top 10 e OWASP API Security Top 10

---

## Como transformar isso em portfólio

- **README principal** contando a história do projeto: problema, arquitetura, decisões, números.
- **ADRs** mostrando como você pensa, e não só o que fez.
- **Métricas reais:** "custo por importação caiu de US$ X para US$ Y", "precisão de tópicos de 85% para 96%".
- **Diagramas** C4 e da AWS atualizados.
- **Posts curtos** (LinkedIn ou blog) ao fim de cada fase: o que aprendeu, o que deu errado, o que faria diferente.
- **Demo em vídeo** de 2 minutos do fluxo "PDF → edital estruturado → estudo".
- Mantenha um **ambiente público barato** (ou só o vídeo e os prints) para não gerar custo contínuo.

---

## Painel de progresso

| Fase | Tema | Status | Início | Conclusão |
|---|---|---|---|---|
| 0 | Fundamentos e preparação | ⬜ não iniciada | | |
| 1 | API core (Java + Spring Boot) | ⬜ não iniciada | | |
| 2 | Front-end (Next.js) | ⬜ não iniciada | | |
| 3 | Serviço de IA (Python) | ⬜ não iniciada | | |
| 4 | Mensageria e processamento assíncrono | ⬜ não iniciada | | |
| 5 | Segurança e identidade | ⬜ não iniciada | | |
| 6 | Qualidade e CI/CD | ⬜ não iniciada | | |
| 7 | Cloud AWS + Terraform | ⬜ não iniciada | | |
| 8 | Observabilidade e confiabilidade | ⬜ não iniciada | | |
| 9 | FinOps | ⬜ não iniciada | | |
| 10 | Automações | ⬜ não iniciada | | |
| 11 | IA avançada e governança | ⬜ não iniciada | | |
| 12 | Arquitetura bancária e escala | ⬜ não iniciada | | |

Legenda: ⬜ não iniciada · 🟨 em andamento · ✅ concluída

**Tempo total estimado (Fases 0 a 11):** de 43 a 59 semanas (cerca de 10 a 14 meses), com cerca de 10 h por semana. Com mais horas semanais, ou pulando partes que você já domina, o prazo cai bastante.
