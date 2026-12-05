# FConts

To-do list dos serviços de um escritório de contabilidade. Cada colaborador vê as tarefas do seu departamento (Pessoal, Fiscal, Contábil, Administrativo), organizadas por empresa cliente e competência.

> Exemplo: um colaborador do Fiscal abre "minhas tarefas" e vê *ISSQN da Empresa X, competência 11/2026, vence 10/12*.

**Status:** em desenvolvimento (V1, dez/2026 a fev/2027). Progresso em [tasklist.md](tasklist.md).

## Por que este projeto existe

Um to-do list é um projeto comum, e isso foi de propósito. O domínio é simples de entender (eu vivo essa rotina no estágio), e assim o esforço vai para o que importa aqui: **fechar as minhas lacunas em programação**.

Um diagnóstico em dezembro de 2026 mostrou onde eu estava fraco, e cada parte do FConts foi escolhida para treinar uma dessas lacunas:

| Lacuna | Onde o projeto treina |
|---|---|
| JOIN e GROUP BY | "minhas tarefas" e o painel do departamento em SQL |
| POO (sobrescrita, interface, composição) | classes do domínio e as regras de negócio |
| Recursão e árvores | subtarefas em árvore, com progresso e conclusão recursivos |
| Git no terminal (merge, conflito) | todo o desenvolvimento, com branches e conflitos resolvidos à mão |
| Spring Boot, JPA e REST | a API |
| Valor vs referência, estruturas de dados, Big-O | trilha paralela de estudo, ligada ao projeto |

O estudo dura 10 semanas, 1 hora por dia. O plano está em [estudos.md](estudos.md), e o registro de cada dia (o que fiz, onde errei, o que ficou em dúvida) está em [DIARIO.md](DIARIO.md). A meta é conseguir defender cada linha do código numa entrevista.

## O que a V1 faz

- Cadastros: departamentos, colaboradores, empresas clientes e tipos de serviço (recorrentes mensais ou avulsos).
- Vínculos: quais serviços recorrentes cada empresa tem (ex.: empresa do Simples tem DAS).
- Geração das tarefas de uma competência a partir dos vínculos, sem duplicar.
- Tarefas com status (pendente → em andamento → concluída), prazo e responsável.
- Subtarefas em árvore, com progresso calculado.
- Consultas: minhas tarefas, tarefas por empresa, painel do departamento (contagem por status e atrasadas).

Fora da V1: login, cálculo de tributos, integração com órgãos do governo, notificações e deploy.

## Regras de negócio

- O responsável pela tarefa é do mesmo departamento do tipo de serviço.
- Não existe tarefa duplicada para a mesma empresa + serviço + competência.
- Prazo = dia de vencimento do serviço na competência seguinte (regra de fim de semana em [docs/decisoes.md](docs/decisoes.md)).
- Uma tarefa só conclui quando todas as subtarefas estão concluídas.
- Atrasada = não concluída e com prazo vencido.

Os números esperados (tarefas geradas, contagens do painel) estão em `docs/exemplo-tarefas.xlsx`, que serve de especificação para o SQL e para a API.

## Stack

- **Back-end:** Java, Spring Boot, Spring Data JPA
- **Banco:** PostgreSQL
- **Front-end:** HTML, CSS e JavaScript puro
- **Testes:** JUnit 5
- **CI (planejado):** GitHub Actions rodando `mvn test`

## Como rodar

*A preencher quando o back-end existir (S6).*

## Estrutura do repositório

```
docs/          # decisoes.md e a planilha-especificação
tasklist.md    # fases da V1 e progresso
estudos.md     # plano diário de estudo e checklist final
DIARIO.md      # registro de cada dia de estudo
CLAUDE.md      # regras de uso de IA neste projeto
```

## Sobre o uso de IA

Este projeto é de estudo. A IA atua como tutora: explica, faz perguntas e revisa, mas o código é escrito por mim. As regras estão em [CLAUDE.md](CLAUDE.md).

Todos os dados do repositório são fictícios.
