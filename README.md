# Plano de Estudos — ISTQB® CTFL v4.0

\!ISTQB CTFL \!Status \!Language

> Repositório de estudos para preparação da certificação **ISTQB® Certified Tester Foundation Level (CTFL)**, com conteúdos teóricos, exemplos práticos, exercícios e simulados.

---

## Objetivo

Conquistar a certificação ISTQB® CTFL v4.0, desenvolvendo uma base sólida em fundamentos de teste, técnicas de teste, gerenciamento de atividades e qualidade de software.

O objetivo deste repositório é organizar a jornada de aprendizado, acompanhar a evolução dos estudos e consolidar os conhecimentos necessários para a aprovação no exame.

## Sobre a certificação

A certificação CTFL é uma qualificação internacional voltada para profissionais que desejam desenvolver conhecimentos fundamentais em testes de software.

**Informações do exame:**

| Característica | Informação |
| --- | --- |
| Certificação | ISTQB® CTFL |
| Versão do syllabus | 4.0 |
| Idioma | Português-BR |
| Questões | 40 |
| Tipo | Múltipla escolha |
| Duração | 60 minutos |
| Pontuação total | 40 pontos |
| Aprovação | 26 pontos (65%) |
| Pré-requisitos | Nenhum |

## Cronograma de estudos

**Duração:** 6 semanas\
**Dedicação sugerida:** 1 a 2 horas por dia\
**Método:** Teoria + Resumos + Exercícios + Revisão.

### Semana 1 — Fundamentos de Teste

**Capítulo 1: Fundamentos de Teste**

- [ ]O que é teste de software?
- [ ]Objetivos dos testes.
- [ ]Diferença entre teste e depuração (debugging).
- [ ]Por que os testes são necessários?
- [ ]Garantia da Qualidade (QA).
- [ ]Erro, defeito, falha e causa raiz.
- [ ]Os 7 princípios de teste.
- [ ]Atividades e tarefas de teste.
- [ ]Testware e rastreabilidade.
- [ ]Papéis e responsabilidades em testes.
- [ ]Habilidades essenciais para um testador.
- [ ]Independência dos testes.
- [ ]Abordagem de equipe completa.

**Atividade prática:**

- Criar um resumo dos sete princípios de teste.
- Identificar exemplos de erros, defeitos e falhas.
- Resolver questões relacionadas ao capítulo.

### Semana 2 — Ciclo de Vida e Teste Estático

**Capítulo 2: Testes ao longo do Ciclo de Vida de Desenvolvimento de Software**

- [ ]Modelos de desenvolvimento de software.
- [ ]Testes em metodologias ágeis.
- [ ]DevOps e testes.
- [ ]Shift-left testing.
- [ ]Retrospectivas e melhoria contínua.
- [ ]Níveis de teste:
  - Teste de componente.
  - Teste de integração.
  - Teste de sistema.
  - Teste de aceitação.
- [ ]Tipos de teste:
  - Funcional.
  - Não funcional.
  - Caixa-preta.
  - Caixa-branca.
  - Relacionado a mudanças.
- [ ]Teste de confirmação.
- [ ]Teste de regressão.
- [ ]Teste de manutenção.

**Capítulo 3: Teste Estático**

- [ ]Conceitos de teste estático.
- [ ]Revisão de documentação.
- [ ]Diferenças entre teste estático e dinâmico.
- [ ]Benefícios do feedback antecipado.
- [ ]Processo de revisão.
- [ ]Papéis e responsabilidades nas revisões.
- [ ]Tipos de revisão.
- [ ]Fatores de sucesso de uma revisão.

**Atividade prática:**

- Criar uma tabela comparativa entre os níveis e tipos de teste.
- Identificar exemplos de testes estáticos e dinâmicos.
- Resolver questões dos capítulos 2 e 3.

### Semana 3 — Técnicas de Teste Caixa-Preta

**Capítulo 4: Análise e Modelagem de Teste**

- [ ]Visão geral das técnicas de teste.
- [ ]Técnicas caixa-preta.
- [ ]Particionamento de equivalência.
- [ ]Análise de valor limite.
- [ ]Tabelas de decisão.
- [ ]Teste de transição de estado.

**Atividade prática:**

Criar casos de teste utilizando cada técnica.

Exemplo de particionamento de equivalência:

Imagine um campo que aceita idade entre 18 e 60 anos.

| Partição | Valor | Resultado esperado |
| --- | --- | --- |
| Inválida | 17 | Rejeitar |
| Válida | 30 | Aceitar |
| Inválida | 61 | Rejeitar |

Exemplo de análise de valor limite:

| Valor | Resultado esperado |
| --- | --- |
| 17 | Rejeitar |
| 18 | Aceitar |
| 19 | Aceitar |
| 59 | Aceitar |
| 60 | Aceitar |
| 61 | Rejeitar |

- [ ]Resolver exercícios de particionamento de equivalência.
- [ ]Resolver exercícios de análise de valor limite.
- [ ]Praticar tabelas de decisão.
- [ ]Praticar transições de estado.

### Semana 4 — Técnicas de Teste e Colaboração

**Continuação do Capítulo 4**

- [ ]Técnicas caixa-branca.
- [ ]Teste de instrução (Statement Testing).
- [ ]Cobertura de instrução.
- [ ]Teste de ramificação (Branch Testing).
- [ ]Cobertura de ramificação.
- [ ]Técnicas baseadas na experiência.
- [ ]Suposição de erros.
- [ ]Teste exploratório.
- [ ]Testes baseados em listas de verificação.
- [ ]Histórias de usuário.
- [ ]Critérios de aceite.
- [ ]ATDD (Acceptance Test-Driven Development).

**Atividade prática:**

- Elaborar uma checklist de testes para uma funcionalidade de login.
- Criar uma história de usuário.
- Definir critérios de aceite.
- Derivar casos de teste utilizando ATDD.
- Resolver exercícios do capítulo 4.

### Semana 5 — Gerenciamento das Atividades de Teste

**Capítulo 5: Gerenciamento das Atividades de Teste**

- [ ]Planejamento de teste.
- [ ]Conteúdo de um plano de teste.
- [ ]Planejamento de iteração e lançamento.
- [ ]Critérios de entrada e saída.
- [ ]Estimativa de esforço de teste.
- [ ]Priorização de casos de teste.
- [ ]Pirâmide de teste.
- [ ]Quadrantes de teste.
- [ ]Gerenciamento de riscos.
- [ ]Riscos de projeto e riscos de produto.
- [ ]Análise e controle de riscos.
- [ ]Monitoramento e controle dos testes.
- [ ]Métricas de teste.
- [ ]Relatórios de teste.
- [ ]Gerenciamento de configuração.
- [ ]Gerenciamento de defeitos.

**Atividade prática:**

- Criar um plano de teste simplificado.
- Elaborar uma matriz de risco.
- Criar um relatório de defeito (bug report).
- Definir prioridades para casos de teste.
- Resolver exercícios do capítulo 5.

### Semana 6 — Ferramentas e Revisão Final

**Capítulo 6: Ferramentas de Teste**

- [ ]Tipos de ferramentas de teste.
- [ ]Ferramentas de gerenciamento de testes.
- [ ]Ferramentas de teste estático.
- [ ]Ferramentas de automação.
- [ ]Ferramentas de execução de testes.
- [ ]Benefícios da automação.
- [ ]Riscos e limitações da automação.

**Revisão geral:**

- [ ]Revisar capítulo 1.
- [ ]Revisar capítulo 2.
- [ ]Revisar capítulo 3.
- [ ]Revisar capítulo 4.
- [ ]Revisar capítulo 5.
- [ ]Revisar capítulo 6.
- [ ]Revisar glossário ISTQB.
- [ ]Realizar simulado A.
- [ ]Realizar simulado B.
- [ ]Analisar questões incorretas.
- [ ]Revisar os assuntos com maior dificuldade.
- [ ]Realizar um simulado final cronometrado.

---

## Distribuição das questões do exame

A preparação deve considerar o peso de cada capítulo na prova.

| Capítulo | Assunto | Questões | Peso |
| --- | --- | --- | --- |
| 1 | Fundamentos de Teste | 8 | 20% |
| 2 | Ciclo de Vida | 6 | 15% |
| 3 | Teste Estático | 4 | 10% |
| 4 | Análise e Modelagem | 11 | 27,5% |
| 5 | Gerenciamento de Testes | 9 | 22,5% |
| 6 | Ferramentas de Teste | 2 | 5% |
| **Total** |  | **40** | **100%** |

**Estratégia:** dar atenção especial aos capítulos 4 e 5, que juntos representam 50% da prova.

## Estratégia de aprendizado

Para cada assunto estudado, utilizar o seguinte método:

1. **Teoria:** ler o conteúdo correspondente no syllabus.
2. **Resumo:** registrar os conceitos mais importantes.
3. **Prática:** criar exemplos e casos de teste.
4. **Questões:** resolver exercícios sobre o assunto.
5. **Revisão:** revisar os erros e reforçar os pontos fracos.

### Rotina diária sugerida

| Atividade | Tempo |
| --- | --- |
| Leitura e teoria | 30 minutos |
| Resumos e anotações | 15 minutos |
| Exercícios práticos | 30 minutos |
| Questões de prova | 15 minutos |
| Revisão | 10 minutos |
| **Total** | **100 minutos** |

## Controle de desempenho

Utilize esta tabela para acompanhar sua evolução:

| Semana | Conteúdo | Status | Aproveitamento |
| --- | --- | --- | --- |
| 1 | Fundamentos | ⬜ Pendente | - |
| 2 | Ciclo de vida e estático | ⬜ Pendente | - |
| 3 | Caixa-preta | ⬜ Pendente | - |
| 4 | Caixa-branca e colaboração | ⬜ Pendente | - |
| 5 | Gerenciamento de testes | ⬜ Pendente | - |
| 6 | Ferramentas e simulados | ⬜ Pendente | - |

**Meta pessoal:** atingir pelo menos 80% de aproveitamento nos simulados antes de agendar o exame.

## Materiais e referências

Priorize os materiais oficiais do ISTQB e BSTQB.

| Material | Link |
| --- | --- |
| Página oficial CTFL BSTQB | [https://bstqb.online/ctfl](<https://bstqb.online/ctfl>) |
| Syllabus CTFL v4.0 | [https://bstqb.online/files/syllabus\_ctfl\_4.0br.pdf](<https://bstqb.online/files/syllabus_ctfl_4.0br.pdf>) |
| Glossário ISTQB | https://glossary.istqb.org/ |
| Simulado oficial A | [https://bstqb.online/files/ISTQB\_CTFL\_v4.0\_Sample-Exam-A-Questions\_v1.7BR.pdf](<https://bstqb.online/files/ISTQB_CTFL_v4.0_Sample-Exam-A-Questions_v1.7BR.pdf>) |
| Simulado oficial B | Disponível na página oficial BSTQB |
| Informações sobre exames | [https://bstqb.online/ctfl](<https://bstqb.online/ctfl>) |

## Checklist para o dia da prova

- [ ]Conhecer os sete princípios de teste.
- [ ]Diferenciar os níveis e tipos de teste.
- [ ]Dominar as técnicas de teste caixa-preta.
- [ ]Entender as técnicas caixa-branca.
- [ ]Compreender teste estático e revisões.
- [ ]Conhecer planejamento e gerenciamento de riscos.
- [ ]Saber interpretar métricas e relatórios.
- [ ]Conhecer gerenciamento de defeitos.
- [ ]Entender benefícios e riscos da automação.
- [ ]Revisar o glossário oficial.
- [ ]Realizar simulados completos.
- [ ]Conseguir responder 32 ou mais questões corretamente em 40.

## Objetivo final

Concluir o plano de estudos, consolidar os fundamentos de Qualidade e Teste de Software e conquistar a certificação:

**ISTQB® Certified Tester Foundation Level (CTFL v4.0).**

> "Qualidade não é encontrada por acaso. Ela é construída por meio de processos, conhecimento, colaboração e testes contínuos."

---

**Repositório de estudos CTFL | QA & Software Testing**

## Eestrutura:

```text
istqb-ctfl-study/
│
├── README.md
│
├── materials/
│   ├── syllabus/
│   └── glossary/
│
├── notes/
│   ├── 01-fundamentos-de-teste.md
│   ├── 02-ciclo-de-vida.md
│   ├── 03-teste-estatico.md
│   ├── 04-tecnicas-de-teste.md
│   ├── 05-gerenciamento-de-testes.md
│   └── 06-ferramentas-de-teste.md
│
├── exercises/
│   ├── equivalence-partitioning.md
│   ├── boundary-value-analysis.md
│   ├── decision-tables.md
│   └── state-transition.md
│
└── mock-exams/
    ├── exam-a.md
    └── exam-b.md
```

Uma recomendação importante: mantenha o syllabus oficial como fonte principal e confira a versão vigente antes de realizar a inscrição. Os simulados oficiais também são fundamentais para entender o estilo das questões.
