# Tasklist — FConts V1

Legenda: `[x]` pronto · `[~]` em andamento · `[ ]` pendente.
Uma task só vira `[x]` depois do commit e de o Bruno explicar com as palavras dele o que foi feito.

## Fase 0 — Ambiente e repositório (S0, 05–06/12)
- [x] 0.1 Instalar JDK, IDE, PostgreSQL e DBeaver
- [x] 0.2 `git init`, primeiro commit e repositório público no GitHub
- [x] 0.3 README, CLAUDE.md, tasklist.md, `.gitignore`, `docs/decisoes.md`
- [x] 0.4 DIARIO.md (versionado e público) com a primeira entrada

## Fase 1 — Memória, Git e especificação (S1, 07–13/12)
- [ ] 1.1 Stack, heap, valor vs referência no Python Tutor (desenhos no papel)
- [ ] 1.2 Learn Git Branching: fetch vs pull, merge
- [ ] 1.3 Conflito proposital numa branch do repo, resolvido no terminal
- [ ] 1.4 Levantar com cada setor os serviços reais (nome, recorrente/avulso, dia de vencimento)
- [ ] 1.5 `docs/exemplo-tarefas.xlsx`: empresas fictícias, vínculos, tarefas esperadas de uma competência, contagens do painel

## Fase 2 — Modelo relacional (S2, 14–20/12)
- [ ] 2.1 SQLBolt; refazer `apartamentos-e-consultas.sql` sem olhar e comparar
- [ ] 2.2 Modelar as tabelas (PK, FK, até 3FN) e registrar as decisões
- [ ] 2.3 Decidir a regra de prazo em fim de semana (antecipa ou posterga) em `docs/decisoes.md`
- [ ] 2.4 `sql/schema.sql` com as restrições (inclusive a de não duplicar tarefa)
- [ ] 2.5 `sql/dados.sql` com os dados fictícios da planilha

## Fase 3 — Consultas SQL (S3, 21–27/12)
- [ ] 3.1 pgexercises (joins e aggregates)
- [ ] 3.2 "Minhas tarefas" de um colaborador
- [ ] 3.3 Tarefas por empresa
- [ ] 3.4 Painel do departamento: contagem por status e atrasadas
- [ ] 3.5 Resultados batendo com a planilha

## Fase 4 — Domínio em Java puro (S4, 28/12–03/01)
- [ ] 4.1 Revisitar POO do 4º semestre (sobrecarga, sobrescrita, abstrata, interface)
- [ ] 4.2 Classes Empresa, Colaborador, TipoServico, Tarefa
- [ ] 4.3 Regras: responsável do mesmo departamento; status só avança; reabrir explícito
- [ ] 4.4 Cálculo do prazo (com a regra de fim de semana)
- [ ] 4.5 Testes JUnit (AAA, `@ParameterizedTest` + `@CsvSource` para bordas)

## Fase 5 — Subtarefas em árvore (S5, 04–10/01)
- [ ] 5.1 Tarefa com filhas (árvore)
- [ ] 5.2 Progresso recursivo: folhas concluídas / total de folhas
- [ ] 5.3 Conclusão só com todas as filhas concluídas (recursivo)
- [ ] 5.4 Testes: sem filhas, um nível, vários níveis, todas/nenhuma concluída

## Fase 6 — Spring Boot + JPA (S6, 11–17/01)
- [ ] 6.1 Projeto Spring Boot ligado ao PostgreSQL
- [ ] 6.2 Entidades JPA a partir do schema
- [ ] 6.3 CRUD REST de departamento, colaborador, empresa, tipo de serviço
- [ ] 6.4 Vínculos empresa ↔ serviço

## Fase 7 — Regras na API (S7, 18–24/01)
- [ ] 7.1 POST gerar competência (idempotente: rodar duas vezes não duplica)
- [ ] 7.2 Mudar status e reabrir, com validação e erros claros
- [ ] 7.3 GET minhas tarefas, tarefas por empresa, painel
- [ ] 7.4 Endpoints batendo com a planilha

## Fase 8 — Telas estáticas (S8, 25–31/01)
- [ ] 8.1 Minhas tarefas
- [ ] 8.2 Tarefas por empresa
- [ ] 8.3 Painel do departamento
- [ ] 8.4 Cadastros

## Fase 9 — Front ligado na API (S9, 01–07/02)
- [ ] 9.1 Escolher colaborador numa lista e carregar as tarefas dele
- [ ] 9.2 Mudar status pela tela
- [ ] 9.3 Painel e cadastros consumindo a API

## Fase 10 — Fechamento (S10, 08–14/02)
- [ ] 10.1 README completo (como rodar, decisões resumidas, prints)
- [ ] 10.2 GitHub Actions rodando `mvn test` a cada push
- [ ] 10.3 Perfil do GitHub atualizado e FConts fixado
- [ ] 10.4 Entrevista simulada sobre o projeto
