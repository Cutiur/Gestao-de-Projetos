# 🏭 Gestão de Portfólio e Programas — FieldOps

> **Projeto:** FieldOps — Plataforma de Inspeção em Campo
> **Equipe:** 404 Not Found
> **Disciplina:** Gestão de Projetos

---

## 1. Contexto do Projeto

A equipe 404 Not Found assume o papel de **PMO** do projeto **FieldOps**, uma plataforma digital para inspeções técnicas em campo. A organização atendida executa inspeções com formulários impressos, planilhas e mensagens informais, o que gera perda de dados, retrabalho e baixa rastreabilidade.

O projeto **não é um único entregável monolítico**, mas um conjunto de frentes interdependentes — API, Web, Mobile e Infraestrutura — que só geram valor quando operam como um fluxo completo. Com recursos limitados, o PMO precisa selecionar, priorizar e organizar o que será desenvolvido em cada sprint.

### Objetivos estratégicos da organização

| Objetivo | Meta |
|---|---|
| 📋 Digitalizar e padronizar as inspeções | Substituir papel e planilhas por um fluxo digital único |
| 🔗 Garantir rastreabilidade | Histórico completo do planejamento à aprovação |
| 📶 Suportar trabalho offline | Técnico opera sem internet; sincronização posterior confiável |
| 🔒 Centralizar dados com segurança | API como fonte oficial após a sincronização |

### Restrições que orientam as decisões do PMO

| Restrição | Valor |
|---|---|
| **Orçamento máximo** | R$ 204.000,00 (teto autorizado no Termo de Abertura do Projeto) |
| **Prazo** | 3 meses, a partir de 21/08/2026 |
| **Equipe** | 9 integrantes com acúmulo de papéis |
| **Stack obrigatória** | Mobile: Expo/React Native · API: Java/Spring Boot · Banco: PostgreSQL + SQLite · Web: React + Vite |
| **Patrocinador** | Fundação Toyota do Brasil |

---

## 2. Etapa 1 — Análise e Classificação do Portfólio

O portfólio do FieldOps é composto pelas **seis frentes de trabalho** definidas na EAP. Cada uma foi analisada por risco, benefício, alinhamento estratégico, dependências e demanda de recursos.

| ID | Frente | Prazo | Risco | Benefício principal | Classificação |
|---|---|---|---|---|:---:|
| **F1** | Gestão e Planejamento | Sprints 1–2 | Baixo | Coordena e viabiliza as demais frentes | 🟢 Prioridade |
| **F2** | API REST (Backend) | Sprints 1–2 | Alto | Núcleo integrador: auth, regras de negócio, sincronização | 🟢 Prioridade |
| **F3** | Interface Web Administrativa | Sprints 1–2 | Médio | Planejamento, revisão e aprovação de inspeções | 🟢 Prioridade |
| **F4** | Aplicativo Mobile | Sprints 1–2 | Alto | Execução offline do checklist e coleta de evidências | 🟢 Prioridade |
| **F5** | Infraestrutura e Nuvem | Sprints 1–2 | Médio | Sustenta API, Web e armazenamento de evidências | 🟢 Prioridade |
| **F6** | Qualidade e Entrega | Sprint 2 | Médio | Validação do fluxo completo e demonstração final | 🟢 Prioridade |

### Justificativa das classificações

Todas as seis frentes foram classificadas como **Prioridade** porque o produto só gera valor quando todas operam juntas. Nenhuma frente pode ser adiada ou descartada sem comprometer o fluxo completo de inspeção.

A **API (F2)** é o núcleo que destrava as demais: Web e Mobile dependem do contrato OpenAPI para avançar. O **Mobile (F4)** carrega o maior risco técnico, especialmente na sincronização offline. A **Infraestrutura (F5)** é pré-requisito para que API e Web operem no ambiente final. A **Qualidade (F6)** valida que o conjunto funciona como um todo, não apenas cada peça isolada.

A gestão aplicou priorização interna dentro de cada frente, separando o núcleo obrigatório das funcionalidades complementares:

| Classificação | Significado no FieldOps | Exemplos |
|---|---|---|
| 🟢 **P0 — Núcleo** | Deve estar íntegro antes do P1 | Auth, cadastros, modelos, execução offline, sincronização, revisão |
| 🟡 **P1 — Complementar** | Executado após o MVP P0 estar completo | Dashboard avançado, notificações push, PDF, CSV, tema escuro, assinatura, biometria |

---

## 3. Etapa 2 — Estrutura de Programas

As seis frentes foram agrupadas em **dois programas** conforme objetivos e dependências.

```text
PORTFÓLIO FIELDOPS
│
├── Programa 1 — Núcleo do Fluxo de Inspeção
│   ├── F2 — API REST (Backend)
│   ├── F3 — Interface Web Administrativa
│   └── F4 — Aplicativo Mobile
│
└── Programa 2 — Plataforma e Entrega
    ├── F1 — Gestão e Planejamento
    ├── F5 — Infraestrutura e Nuvem
    └── F6 — Qualidade e Entrega
```

### Programa 1 — Núcleo do Fluxo de Inspeção

| Campo | Detalhe |
|---|---|
| **Frentes** | F2 (API) · F3 (Web) · F4 (Mobile) |
| **Objetivo** | Entregar o fluxo completo: planejamento (web) → execução em campo (mobile) → revisão e aprovação (web), com persistência offline e sincronização confiável |
| **Benefício esperado** | Substituição total dos formulários impressos por um ciclo digital rastreável, com funcionamento mesmo sem conexão |
| **Lógica de integração** | A API expõe o contrato OpenAPI que destrava Web e Mobile; o snapshot de modelo garante consistência entre o que foi planejado e o que é executado em campo; a sincronização idempotente reconcilia os dados coletados offline à fonte oficial |

### Programa 2 — Plataforma e Entrega

| Campo | Detalhe |
|---|---|
| **Frentes** | F1 (Gestão) · F5 (Infraestrutura) · F6 (Qualidade) |
| **Objetivo** | Sustentar, coordenar e validar o Programa 1 — garantindo que a solução opera no ambiente correto e que o fluxo ponta a ponta funciona como esperado |
| **Benefício esperado** | MVP implantado, testado e demonstrável ao final do prazo, dentro do orçamento aprovado |
| **Lógica de integração** | Gestão coordena o escopo e as prioridades das demais frentes; Infraestrutura provê banco, storage e pipeline; Qualidade valida a integração de todos os componentes antes da entrega |

---

## 4. Etapa 3 — Distribuição do Orçamento

O orçamento de **R$ 204.000,00** foi distribuído em cinco categorias de custo. Os valores vêm do orçamento detalhado (37 itens) elaborado na atividade de custos da disciplina.

| Categoria | Investimento | % do total |
|---|---:|---:|
| A — Recursos Humanos (3.425 h · 9 integrantes) | R$ 184.950,00 | 90,7% |
| B — Infraestrutura e Nuvem | R$ 1.480,00 | 0,7% |
| C — Ferramentas e Licenças de Software | R$ 865,00 | 0,4% |
| D — Equipamentos e Materiais | R$ 2.100,00 | 1,0% |
| **Subtotal — Custos Diretos** | **R$ 189.395,00** | **92,8%** |
| E — Reserva de Contingência (~7,7% dos custos diretos) | R$ 14.605,00 | 7,2% |
| **TOTAL CONSOLIDADO** | **R$ 204.000,00** | **100%** |

A maior parcela (90,7%) está em **Recursos Humanos**, coerente com a base do TAP: 9 integrantes × ~3.400 horas × custo-hora médio de ~R$ 54,00.

### Como a reserva de contingência foi dimensionada

A reserva de R$ 14.605,00 foi calculada a partir da estimativa de três pontos (PERT) nos pacotes de maior incerteza:

| Pacote de trabalho | Otimista | Mais provável | Pessimista | Custo esperado (PERT) |
|---|---:|---:|---:|---:|
| Sincronização offline (mobile ↔ API) | R$ 8.000 | R$ 10.500 | R$ 15.000 | **R$ 10.833** |
| Construtor de modelos de inspeção (web) | R$ 7.000 | R$ 9.500 | R$ 13.500 | **R$ 9.750** |
| Execução de checklist dinâmico (mobile) | R$ 7.500 | R$ 10.000 | R$ 14.500 | **R$ 10.167** |
| Autenticação e autorização (JWT) | R$ 6.000 | R$ 8.000 | R$ 12.000 | **R$ 8.333** |
| Provisionamento de infraestrutura/nuvem | R$ 5.000 | R$ 7.500 | R$ 11.000 | **R$ 7.583** |

A maior folga entre cenário otimista e pessimista está na sincronização offline e no construtor de modelos — exatamente os dois componentes identificados pelo diagrama de Ishikawa como de maior risco técnico.

---

## 5. Etapa 4 — Gestão de Recursos

A equipe tem **9 integrantes** distribuídos em quatro frentes de trabalho.

### Equipe, papéis e alocação

| Integrante | Papel no projeto | Frente(s) |
|---|---|---|
| **Natália** | Gerente de Projeto + Líder Mobile | Gestão / Mobile |
| **Marcela** | Líder Backend + Nuvem | Backend / Infraestrutura |
| **Lucas** | Desenvolvedor Backend | Backend |
| **Júlia** | Líder Web + Nuvem | Web / Infraestrutura |
| **Andressa** | Desenvolvedora Web | Web |
| **Carol** | Desenvolvedora Web | Web |
| **Ian** | Desenvolvedor Web | Web |
| **Rodrigo** | Desenvolvedor Mobile | Mobile |
| **Felipe (Cutiur)** | Desenvolvedor Mobile | Mobile |

```text
Product Owner / Cliente (Stakeholders)
└── Natália — Gerente de Projeto
    ├── Backend
    │   ├── Marcela (Líder Backend + Nuvem)
    │   └── Lucas (Dev Backend)
    ├── Web
    │   ├── Júlia (Líder Web + Nuvem)
    │   ├── Andressa (Dev Web)
    │   ├── Carol (Dev Web)
    │   └── Ian (Dev Web)
    └── Mobile
        ├── Natália (Líder Mobile)
        ├── Rodrigo (Dev Mobile)
        └── Felipe / Cutiur (Dev Mobile)
```

### Conflitos identificados e decisões

**Conflito 1 — Acúmulo de papéis nas lideranças**
Natália é GP e Líder Mobile simultaneamente. Marcela e Júlia acumulam Infraestrutura/Nuvem com suas frentes de desenvolvimento. Isso concentra responsabilidade de aprovação em poucas pessoas e reduz a folga das lideranças.

> **Decisão:** a frente Web recebeu quatro desenvolvedores (Júlia, Andressa, Carol e Ian) para absorver picos de demanda sem sobrecarregar a liderança. Quando há conflito de alocação, a Gerente de Projeto reprioriza os cards conforme o cronograma, sem contratar recursos externos.

**Conflito 2 — Web e Mobile bloqueados pela API**
Web e Mobile não podem avançar com segurança enquanto o contrato da API não está estável. Um atraso no Backend ociosaria as outras duas frentes.

> **Decisão:** autenticação, autorização e o contrato OpenAPI inicial (PBI-007 e PBI-006) foram priorizados no início da Sprint 1, destravando Login no Web (PBI-009) e no Mobile (PBI-008) o quanto antes. Qualquer mudança no backend é comunicada pelo contrato antes de impactar Web e Mobile.

**Conflito 3 — Capacidade do GP em múltiplas frentes**
O único GP não pode conduzir todas as frentes com a mesma intensidade.

> **Decisão:** itens P0 concentram a atenção do GP nas Sprints 1 e 2. Itens P1 (complementares) têm autonomia maior de execução pelos líderes de área. A ordem de redução de escopo em caso de atraso foi pré-definida:
> 1. Remover dashboard avançado
> 2. Limitar tipos de resposta do checklist
> 3. Permitir apenas foto capturada (sem galeria)
> 4. Construtor de modelos sem drag-and-drop
> 5. Conflito de sincronização com detecção/bloqueio (sem resolução automática)
> 6. Adiar notificações push, PDF e assinatura

Essa escada preserva o núcleo (auth · checklist · foto · offline · sync · revisão) mesmo no pior cenário.

---

## 6. Etapa 5 — Roadmap de 3 Meses

O projeto foi organizado em **duas sprints**, com início em 21/08/2026 e entrega final em 02/10/2026.

| Iniciativa | Sprint 1 (21/08 → 14/09) | Sprint 2 (15/09 → 02/10) | Marco |
|---|---|---|---|
| **F1 — Gestão** | ████████████████ | ████████████████ | Contínuo |
| **F2 — API P0** | ████████████████ | ████████ | — |
| **F3 — Web P0** | ████████████████ | ████████ | — |
| **F4 — Mobile P0** | ████████████████ | ████████████████ | — |
| **F5 — Infraestrutura** | ████ | ████████████████ | — |
| **F6 — Qualidade** | | ████████████████ | — |
| **P1 — Complementares** | | ████ | Após MVP P0 |
| 🏁 **MVP funcional P0** | | | **28/09/2026** |
| 🎯 **Entrega final com P1** | | | **02/10/2026** |

### Lógica do sequenciamento

**Sprint 1 — fundação e destravamento (21/08 → 14/09):**
As três frentes partem em paralelo desde o primeiro dia. Backend funda a API e publica o contrato OpenAPI inicial (PBI-004, PBI-006); Web monta base, layout e rotas protegidas (PBI-003); Mobile estrutura o projeto Expo (PBI-002). Na semana seguinte, Backend entrega autenticação e refresh token (PBI-007, PBI-010), destravando Login no Web e no Mobile. Backend então entrega CRUDs, modelos e snapshot — Web avança no construtor de modelos e Mobile inicia o checklist dinâmico.

**Sprint 2 — integração, qualidade e entrega (15/09 → 02/10):**
Mobile completa a coleta offline (conclusão, QR Code, fotos, GPS, outbox — PBIs 040–055). Backend entrega sincronização em lote com idempotência (PBI-051, PBI-052) e aprovação/reprovação (PBI-060, PBI-061). Web implementa a revisão completa (PBIs 056–059). Infraestrutura finaliza o ambiente (seed, Docker, OpenAPI completo — PBIs 066–071). Qualidade executa testes críticos e a demonstração ponta a ponta (PBI-065, PBI-072). Itens P1 são incorporados se houver capacidade após o MVP P0.

---

## 📊 Slide Executivo — Proposta do PMO para a Diretoria

```
╔══════════════════════════════════════════════════════════════════════════════╗
║          FIELDOPS — RECOMENDAÇÃO DO PMO (3 MESES · R$ 204.000)             ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║  PORTFÓLIO                      PROGRAMAS                                   ║
║  🟢 F1 Gestão e Planejamento    [Prog. 1 — Núcleo do Fluxo]                 ║
║  🟢 F2 API REST (Backend)          F2 (API) → F3 (Web) + F4 (Mobile)        ║
║  🟢 F3 Interface Web                                                         ║
║  🟢 F4 Aplicativo Mobile        [Prog. 2 — Plataforma e Entrega]            ║
║  🟢 F5 Infraestrutura e Nuvem      F1 (Gestão) + F5 (Infra) + F6 (QA)      ║
║  🟢 F6 Qualidade e Entrega                                                   ║
║                                                                              ║
╠══════════════╦═══════════════════╦══════════════╦════════════════════════════╣
║ INVESTIMENTO ║     RECURSOS      ║   ROADMAP    ║   RISCOS PRINCIPAIS       ║
║              ║                   ║              ║                           ║
║ RH:          ║ 9 integrantes     ║ Sprint 1:    ║ ⚠ Sync offline (Crítico)  ║
║ R$ 184.950   ║ GP + 3 líderes    ║ API funda o  ║   → outbox idempotente    ║
║ Infra:       ║ + 6 devs          ║ contrato;    ║   + testes dedicados      ║
║ R$ 1.480     ║                   ║ Web e Mobile ║                           ║
║ Ferramentas: ║ Conflito central: ║ partem em    ║ ⚠ Prazo apertado          ║
║ R$ 865       ║ acúmulo de papéis ║ paralelo     ║   → escada de escopo      ║
║ Equip.:      ║ nas lideranças    ║              ║     pré-definida          ║
║ R$ 2.100     ║ → 4 devs no Web   ║ Sprint 2:    ║                           ║
║ Contingência:║   para distribuir ║ Sync, revisão║ ⚠ Acúmulo de papéis       ║
║ R$ 14.605    ║   a carga         ║ QA, deploy   ║   → Web absorve picos     ║
║              ║                   ║              ║                           ║
║ TOTAL:       ║                   ║ MVP P0:      ║                           ║
║ R$ 204.000   ║                   ║ 28/09/2026   ║                           ║
║ (= teto TAP) ║                   ║ Final: 02/10 ║                           ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  RECOMENDAÇÃO DO PMO                                                         ║
║                                                                              ║
║  Executar as 6 frentes organizadas em 2 programas, dentro do teto de        ║
║  R$ 204.000 e 3 meses. API destrava Web e Mobile em paralelo desde a        ║
║  Sprint 1. Núcleo P0 completo em 28/09; entrega final com P1 em 02/10.      ║
║  Risco principal (sync offline) mitigado por outbox idempotente e           ║
║  reserva de contingência de R$ 14.605.                                      ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## 🎯 Recomendação Final

A estratégia executa as seis frentes em dois programas coordenados, dentro do orçamento aprovado e do prazo de três meses. As principais justificativas:

**Por que nenhuma frente foi adiada?** O FieldOps só entrega valor quando todas as partes funcionam como um sistema único. Adiar qualquer frente quebraria o fluxo completo de inspeção — o único entregável que atende aos objetivos da organização.

**Por que a API vem primeiro?** Web e Mobile dependem do contrato OpenAPI para avançar. Entregar autenticação e o contrato inicial cedo na Sprint 1 é a decisão que mais impacta o prazo geral do portfólio.

**Por que há reserva de contingência?** A sincronização offline é o ponto de maior incerteza técnica — confirmado pelo diagrama de Ishikawa como causa-raiz principal e pelo diagrama de Pareto como responsável por 35% dos defeitos registrados nos testes. Os R$ 14.605 de reserva cobrem retrabalho nesse componente sem comprometer o teto orçamentário do TAP.

**O que acontece se o prazo apertar?** A escada de redução de escopo pré-definida preserva o núcleo (auth · checklist · foto · offline · sync · revisão) e posterga gradualmente os itens P1, garantindo que a demonstração ponta a ponta ocorra mesmo no cenário pessimista.

---

## 📂 Documentação do Projeto

| Pasta | Conteúdo |
|---|---|
| [`docs/gestao/`](./docs/gestao/) | Relatório final (capítulos 1–13): integração, escopo, cronograma, custos, qualidade, RH, comunicação, riscos, aquisições, partes interessadas |
| [`docs/arquitetura/`](./docs/arquitetura/) | Diagramas de API, arquitetura AWS, runbooks de infraestrutura |
| [`docs/analises/`](./docs/analises/) | Análises de sprint e integração entre frentes |
| [`docs/avaliacao/`](./docs/avaliacao/) | Evidências de testes, auditorias, matriz de rastreabilidade, guia do avaliador |
| [`docs/requisitos/`](./docs/requisitos/) | Requisitos funcionais e rubrica de avaliação |
| [`docs/referencias/`](./docs/referencias/) | Templates e modelos utilizados |
