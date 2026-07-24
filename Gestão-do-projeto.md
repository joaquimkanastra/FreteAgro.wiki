# Gestão do Projeto

Esta página descreve **como** o FreteAgro foi conduzido: metodologia, papéis da equipe, números do projeto, cerimônias, transbordos de tarefas e a comparação entre backlog inicial e final.

---

## 1. Metodologia de Desenvolvimento

O projeto adotou uma metodologia **ágil, iterativa e incremental**, combinando **Scrum** com o fluxo **Spec-Driven Development (Spec-Kit)**. A escolha se justifica pela natureza do produto — dois aplicativos que compartilham domínio — em que **especificar antes de codar** reduz retrabalho e ambiguidade.

### 1.1 Scrum adaptado

- **Sprints** mais curtas e dinâmicas (duração de aproximadamente 1 semana).
- **Backlog priorizado** por valor de negócio e dependência técnica (prioridades P1–P8 nas histórias).
- **Definition of Done (DoD)** ancorada em *Quality Gates* objetivos (ver seção 6): zero erros de tipo, lint limpo, testes passando e história testável de forma independente.
- Cada história foi desenhada para ser **entregue e testada de forma independente** (*Independent Test* explícito em cada user story).

### 1.2 Spec-Driven Development (Spec-Kit)

Antes de qualquer código, cada funcionalidade passou por um pipeline de artefatos versionados em `specs/`:

```mermaid
flowchart LR
    A["/specify<br/>spec.md"] --> B["/clarify<br/>ambiguidades"]
    B --> C["/plan<br/>plan.md · research.md<br/>data-model.md · contracts/"]
    C --> D["/tasks<br/>tasks.md<br/>(tarefas atômicas)"]
    D --> E["/implement<br/>código + testes"]
    E --> F["/analyze<br/>consistência"]
```

Cada feature branch (`001-frete-agro-saas`, `002-fretagro-mobile`) produziu:
`spec.md` (requisitos) → `plan.md` (arquitetura) → `research.md` (decisões técnicas) → `data-model.md` (entidades) → `contracts/` (contratos de API/telas) → `tasks.md` (tarefas atômicas rastreáveis) → `checklists/` (revisão de qualidade).

Essa abordagem trouxe **rastreabilidade total**: cada tarefa em `tasks.md` referencia o requisito funcional (FR-xxx) que a originou.

---

## 2. Papéis da Equipe

| Integrante | Papel principal | Responsabilidades |
|-----------|-----------------|-------------------|
| Joaquim Cardoso | **Product Owner (PO)** | Dono do backlog e das prioridades; escreve/valida as histórias e critérios de aceite; representa o usuário (dono de frota / motorista); aprova o *Definition of Done*; conduz a *Sprint Review*. |
| Humberto Pimenta | **Scrum Master / Tech Lead** | Facilita cerimônias; remove impedimentos; guardião da arquitetura em camadas e dos *Quality Gates*; revisa PRs. |
| Gabriel Peixoto | **Dev Frontend Web** | Implementação do painel `fretagro-web` (Next.js, Shadcn/UI, dashboards, relatórios). |
| Arthur Flávio | **Dev Mobile** | Implementação do app `fretagro-mobile` (Expo, offline-first, sincronização). |
| Lucas França | **Dev Backend / Dados** | Modelagem Prisma, RLS, contratos de API, lógica financeira em `packages/shared`. |
| Gabriel Peixoto | **QA / DevOps** | Testes (Vitest, Playwright, Jest), cobertura, pipeline de build (Vercel, EAS). |


---

## 3. Números do Projeto (descrição quantitativa)

| Métrica | Valor |
|---------|-------|
| **Kick-off** | 08/06/2026 (criação da spec `001` + *Initial commit*) |
| **Encerramento (v1)** | 23/07/2026 (Fim da Sprint 4) |
| **Duração das Sprints** | ~1 semana |
| **Total de Sprints** | 4 sprints documentadas no Jira |
| **Features especificadas (Spec-Kit)** | 2 (`001-frete-agro-saas`, `002-fretagro-mobile`) |
| **Histórias de usuário** | 15 (7 web + 8 mobile) |
| **Requisitos funcionais** | 41 (web) + 36 (mobile) |
| **Tarefas planejadas (tasks.md)** | **169** (101 web + 68 mobile) |
| **Tarefas concluídas** | **169 / 169 (100%)** |
| **Fases de execução** | 10 (web) + 12 (mobile) |
| **Modelos de dados (Prisma)** | 9 (7 base + `TrechoKm` + `Abastecimento`) |
| **Telas (aprox.)** | ~11 rotas web + ~8 telas mobile |

### 3.1 Cronograma de Sprints

| Sprint | Período | Objetivo (incremento) |
|--------|---------|-----------------------|
| **Sprint 1** | Junho – 01/07 | Setup de fundação, repositório e infraestrutura compartilhada. |
| **Sprint 2** | 02/07 – 08/07 | Estruturação de acesso e login, iniciação de viagem e encerramento de viagem. |
| **Sprint 3** | 11/07 – 18/07 | Núcleo de funcionalidades, acerto financeiro, gestão de frota e integrações. |
| **Sprint 4** | 20/07 – 23/07 | Finalização, polimento, testes finais e fechamento do ciclo de desenvolvimento. |

<img width="1663" height="873" alt="image" src="https://github.com/user-attachments/assets/6404cf07-3c1d-46a9-97e9-3c92bb8c286a" />


---

## 4. Cerimônias

| Cerimônia | Frequência | Participantes | Objetivo |
|-----------|-----------|---------------|----------|
| **Sprint Planning** | Início de cada sprint | Toda a equipe | Selecionar histórias do backlog priorizado e quebrar em tarefas (`tasks.md`). |
| **Daily Standup** | Diária (assíncrona) | Toda a equipe | Sincronizar progresso e impedimentos. |
| **Sprint Review** | Fim de cada sprint | Toda a equipe (guiado pelo PO) | Demonstrar o incremento ao PO; validar critérios de aceite. |
| **Sprint Retrospective** | Fim de cada sprint | Toda a equipe | Discutir o que manter/melhorar no processo. |
| **Backlog Refinement** | Contínuo | PO e Tech Lead | Refinar histórias futuras via `/clarify` e `/analyze` do Spec-Kit. |

---

## 5. Gráfico Burndown

Abaixo apresentamos os burndown charts extraídos do Jira, referentes a cada uma das 4 sprints executadas no projeto.

<img width="1631" height="865" alt="image" src="https://github.com/user-attachments/assets/2a780ddb-0030-404f-bb03-a71694ea5883" />

<img width="1635" height="867" alt="image" src="https://github.com/user-attachments/assets/ce92d1fc-a028-4bd7-a4be-f2a3de2d6c66" />

<img width="1630" height="868" alt="image" src="https://github.com/user-attachments/assets/c5704fc1-1217-4f84-ab28-2266c2dd16d9" />

<img width="1631" height="866" alt="image" src="https://github.com/user-attachments/assets/2c7e64bc-d2d9-463a-8924-89b5a6e3197d" />

> **Nota:** Os burndown charts gerados pelo Jira apresentaram inconsistências visuais (linhas retas no eixo zero ou picos isolados) pois as tarefas foram migradas de status e vinculadas retroativamente, muitas vezes fora da janela exata de início/fim registrada formalmente na ferramenta. No entanto, o acompanhamento do progresso foi feito pela equipe e todas as tarefas planejadas para as sprints foram concluídas com sucesso.

---

## 6. Transbordos de Tarefas (Spillover)

**Houve transbordos pontuais**, tratados de forma controlada:

- **Suporte de API ao mobile (US-W7)** teve adaptações entre as Sprints 2 e 3. Motivo: os modelos `TrechoKm` e `Abastecimento` só puderam ser finalizados quando o contrato de sincronização do app ficou estável. A decisão de mover foi consciente — evitou implementar uma API "às cegas" antes de o consumidor (mobile) existir.
- **Testes E2E adicionais** (paginação, isolamento de tenant) foram refinados na fase de *Polish* (Sprint 4), transbordando do fechamento de cada história para a fase final de cada feature.
- **iOS** foi formalmente movido para fora do escopo v1 (Fase 2) já no planejamento, evitando transbordo de esforço sobre uma plataforma não prioritária.

**Lição:** os transbordos ocorreram majoritariamente em **tarefas de integração entre plataformas**, onde a dependência entre web e mobile é maior. Antecipar os **contratos compartilhados** (`@fretagro/types`) reduziu, mas não eliminou, esse acoplamento temporal.

---

## 7. Backlog: Inicial × Final

### 7.1 Backlog Inicial (planejado no kick-off)

Definido nas specs `spec.md` no início de cada feature:

**Web (7 histórias):** Autenticação/Onboarding · Gestão da Frota · Registro de Fretes · Acerto Financeiro · Caixa da Frota · Dashboard/Relatórios · Suporte de API ao Mobile.

**Mobile (8 histórias):** Ativação/Login · Registrar Viagem · Registrar Despesas · Offline/Sync · Histórico · Meu Acerto · Home · Perfil.

### 7.2 Backlog Final (executado)

| História | Planejado | Executado | Observação |
|----------|:---------:|:---------:|-----------|
| US-W1 Autenticação/Onboarding | ✅ | ✅ | Setup concluído nas primeiras sprints |
| US-W2 Gestão da Frota | ✅ | ✅ | — |
| US-W3 Registro de Fretes | ✅ | ✅ | — |
| US-W4 Acerto Financeiro | ✅ | ✅ | Diferencial central, cálculo em centavos exato |
| US-W5 Caixa da Frota | ✅ | ✅ | — |
| US-W6 Dashboard/Relatórios | ✅ | ✅ | Exportação PDF + Excel |
| US-W7 Suporte de API ao Mobile | ✅ | ✅ | Contratos firmados durante as integrações |
| US-M1 Ativação/Login | ✅ | ✅ | Foco da Sprint 2 |
| US-M2 Registrar Viagem | ✅ | ✅ | Foco da Sprint 2 |
| US-M3 Registrar Despesas | ✅ | ✅ | — |
| US-M4 Offline/Sync | ✅ | ✅ | Restrição central; last-write-wins |
| US-M5 Histórico | ✅ | ✅ | — |
| US-M6 Meu Acerto | ✅ | ✅ | Somente-leitura no app |
| US-M7 Home | ✅ | ✅ | — |
| US-M8 Perfil | ✅ | ✅ | — |

## 8. Ferramentas de Gestão

| Ferramenta | Uso |
|-----------|-----|
| **Jira** | Backlog, sprints, quadro Kanban, burndown. |
| **GitHub** | Repositório, branches por feature, Pull Requests, code review, Wiki. |
| **Spec-Kit** | Especificação dirigida (`/specify`, `/plan`, `/tasks`, `/implement`, `/analyze`). |

Como o projeto já foi concluído e todas as sprints foram devidamente encerradas, o quadro ativo (board) do Jira foi limpo pela plataforma. Para evidenciar a gestão das tarefas, apresentamos abaixo o relatório geral do projeto contendo a tabela de itens de trabalho. 

Este relatório comprova o rastreamento do escopo e evidencia que as histórias de usuário foram devidamente quebradas em atividades menores (subtasks) e concluídas ao longo do ciclo de desenvolvimento:

<img width="1635" height="861" alt="image" src="https://github.com/user-attachments/assets/d573a728-5e90-40de-81a4-c17afc5da8f4" />

<img width="1634" height="869" alt="image" src="https://github.com/user-attachments/assets/af6ff4d7-d4fd-4a90-8a77-22d575a07d0c" />

<img width="1631" height="872" alt="image" src="https://github.com/user-attachments/assets/4c58b1a1-d25d-44f3-a849-5811804d5fb3" />

<img width="1615" height="567" alt="image" src="https://github.com/user-attachments/assets/4be70554-932d-41cf-82d6-7116f9297804" />




