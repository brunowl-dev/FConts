# Estudos — plano diário (07/12/2026 a 14/02/2027)

1 hora por dia: **0–15 min** estruturas de dados (ED) · **15–55 min** bloco da semana · **55–60 min** commit + DIARIO.md.

Legenda: `[x]` feito e explicado sem consultar · `[~]` feito, mas ainda não sei explicar · `[ ]` pendente.

Regras:
- Perdi um dia: não compenso dobrando, sigo de onde parei.
- Travei na explicação de sábado: a segunda seguinte começa revendo esse ponto.
- A mesma dúvida em dois sábados seguidos vira o primeiro item da segunda.
- O código de ED fica no repositório **Studies**, em `estruturas-de-dados/`, com um teste JUnit por estrutura.
- As tasks do projeto (1.1, 2.3...) estão no [tasklist.md](tasklist.md).

---

## S1 — Execução e memória, Git no terminal (07–13/12)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 07/12 | Teoria: Big-O (O(1), O(n), O(n²)); custo de acesso e inserção em array | Teoria: stack, heap, valor vs referência (Python Tutor) + Pro Git cap. 3. Anotar 3 ideias no diário |
| [ ] Ter | 08/12 | Beecrowd: arrays, simulando à mão antes de rodar | 1.1: desenhar no papel stack/heap de 3 programas no Python Tutor |
| [ ] Qua | 09/12 | Beecrowd: strings | 1.2: Learn Git Branching (fetch vs pull, merge) |
| [ ] Qui | 10/12 | Beecrowd: arrays | 1.3: conflito proposital numa branch, resolvido no terminal editando os marcadores |
| [ ] Sex | 11/12 | Beecrowd: strings | 1.4: levantar com os setores os serviços reais (nome, recorrente/avulso, vencimento) |
| [ ] Sáb | 12/12 | Sem código: "Quanto custa inserir no início de um array de n itens? Por quê?" | 1.5: planilha `exemplo-tarefas.xlsx` + parágrafo no diário sobre valor vs referência, sem consultar |
| [ ] Dom | 13/12 | Corrigir as respostas de sábado com o material | Revisão da semana + revisão pela IA + 5 perguntas |

## S2 — Modelo relacional (14–20/12)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 14/12 | Teoria: lista ligada (nós e ponteiros; array vs lista). Desenhar no papel | Teoria: chave primária/estrangeira, normalização até 3FN |
| [ ] Ter | 15/12 | Lista ligada: nó + inserir no início | 2.1: SQLBolt + refazer `apartamentos-e-consultas.sql` sem olhar |
| [ ] Qua | 16/12 | Lista ligada: inserir no fim | 2.2: modelar as tabelas no papel |
| [ ] Qui | 17/12 | Lista ligada: buscar | 2.3: regra de prazo no fim de semana em `docs/decisoes.md` |
| [ ] Sex | 18/12 | Lista ligada: remover | 2.4: `schema.sql` |
| [ ] Sáb | 19/12 | Sem código: "Quando a lista ligada ganha do ArrayList? O que acontece ao remover o único nó?" | 2.5: `dados.sql` + parágrafo sobre normalização, sem consultar |
| [ ] Dom | 20/12 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S3 — JOIN e GROUP BY (21–27/12)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 21/12 | Revisar lista ligada no VisuAlgo | Teoria: JOIN como produto cartesiano filtrado; GROUP BY antes do HAVING |
| [ ] Ter | 22/12 | Lista ligada: teste JUnit | 3.1: pgexercises (joins) |
| [ ] Qua | 23/12 | Lista ligada: casos de borda (vazia, 1 nó) | 3.1: pgexercises (aggregates) |
| [ ] Qui | 24/12 | Lista ligada: inverter | 3.2: "minhas tarefas" |
| [ ] Sex | 25/12 | Lista ligada: revisão | 3.3: tarefas por empresa |
| [ ] Sáb | 26/12 | Sem código: refazer as perguntas da S2 sem consultar | 3.4 e 3.5: painel batendo com a planilha + parágrafo sobre JOIN/GROUP BY |
| [ ] Dom | 27/12 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S4 — POO (28/12–03/01)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 28/12 | Teoria: pilha e fila (LIFO vs FIFO) | Teoria: sobrecarga vs sobrescrita, abstrata vs interface, composição vs herança |
| [ ] Ter | 29/12 | Pilha sobre array | 4.1: revisitar as pastas de POO do 4º semestre |
| [ ] Qua | 30/12 | Pilha sobre lista ligada | 4.2: classes do domínio |
| [ ] Qui | 31/12 | Fila sobre array | 4.3: regras (responsável, status, reabrir) |
| [ ] Sex | 01/01 | Fila sobre lista ligada | 4.4: cálculo do prazo |
| [ ] Sáb | 02/01 | Sem código: "Qual estrutura desfaz ações (Ctrl+Z)? Qual atende pedidos em ordem?" | 4.5: testes JUnit + parágrafo sobre sobrecarga vs sobrescrita |
| [ ] Dom | 03/01 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S5 — Recursão e árvore (04–10/01)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 04/01 | Teoria: caso base, pilha de chamadas, StackOverflowError | Teoria: árvores (raiz, filhos, folhas, percurso) |
| [ ] Ter | 05/01 | Fatorial e soma de 1..n recursivos, simulando a pilha | 5.1: tarefa com filhas |
| [ ] Qua | 06/01 | Fibonacci recursivo: desenhar a árvore de chamadas | 5.2: progresso recursivo |
| [ ] Qui | 07/01 | Provocar e ler um StackOverflowError | 5.3: conclusão recursiva |
| [ ] Sex | 08/01 | Recursão em array (soma, máximo) | 5.4: testes da árvore |
| [ ] Sáb | 09/01 | Sem código: "Desenhe a pilha de chamadas de fatorial(4). O que acontece sem caso base?" | Ajustes + parágrafo sobre recursão |
| [ ] Dom | 10/01 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S6 — Spring Boot + JPA (11–17/01)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 11/01 | Teoria: busca binária, por que exige ordenação, O(log n) | Teoria: HTTP e REST; controller/service/repository; ORM |
| [ ] Ter | 12/01 | Busca binária iterativa | Comparar com a AtividadeInvestimento (servlet) + 6.1 |
| [ ] Qua | 13/01 | Busca binária recursiva | 6.2: entidades JPA |
| [ ] Qui | 14/01 | Casos de borda (vazio, 1 item, ausente) | 6.3: CRUD de departamento e colaborador |
| [ ] Sex | 15/01 | Teste JUnit | 6.3: CRUD de empresa e tipo de serviço |
| [ ] Sáb | 16/01 | Sem código: "Quantos passos, no máximo, para achar um item entre 1.000?" | 6.4: vínculos + parágrafo sobre o caminho de uma requisição |
| [ ] Dom | 17/01 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S7 — Regras na API (18–24/01)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 18/01 | Teoria: HashMap (hash, colisão, O(1) em média, equals e hashCode) | Teoria: validação, tratamento de erros, transação |
| [ ] Ter | 19/01 | Usar HashMap em 2 problemas do Beecrowd | 7.1: gerar competência |
| [ ] Qua | 20/01 | HashMap simples próprio (array de listas) | 7.1: gerar duas vezes não duplica |
| [ ] Qui | 21/01 | equals/hashCode numa classe própria | 7.2: status e reabrir |
| [ ] Sex | 22/01 | Teste JUnit | 7.3: GETs |
| [ ] Sáb | 23/01 | Sem código: "O que quebra se eu sobrescrever equals sem hashCode?" | 7.4: bater com a planilha + parágrafo sobre transação |
| [ ] Dom | 24/01 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S8 — HTML e CSS (25–31/01)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 25/01 | Teoria: árvore binária de busca (invariante, percursos) | Teoria: HTML semântico, formulários, box model, flexbox (MDN) |
| [ ] Ter | 26/01 | BST: inserir | 8.1: minhas tarefas |
| [ ] Qua | 27/01 | BST: buscar | 8.2: tarefas por empresa |
| [ ] Qui | 28/01 | BST: percurso em ordem | 8.3: painel |
| [ ] Sex | 29/01 | BST: pré e pós-ordem | 8.4: cadastros |
| [ ] Sáb | 30/01 | Sem código: "Em que ordem inserir 1..7 deixa a árvore no pior caso?" | Ajustes + parágrafo sobre box model |
| [ ] Dom | 31/01 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S9 — JS ligado na API (01–07/02)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 01/02 | Revisar BST no VisuAlgo | Teoria: DOM, event loop, Promises, async/await |
| [ ] Ter | 02/02 | BST: altura (recursiva) | 9.1: escolher colaborador e carregar tarefas |
| [ ] Qua | 03/02 | BST: mínimo e máximo | 9.2: mudar status pela tela |
| [ ] Qui | 04/02 | BST: remover (folha e 1 filho) | 9.3: painel |
| [ ] Sex | 05/02 | BST: teste JUnit | 9.3: cadastros |
| [ ] Sáb | 06/02 | Sem código: "Qual percurso imprime em ordem? Por quê?" | Ajustes + parágrafo sobre o event loop |
| [ ] Dom | 07/02 | Corrigir as respostas de sábado | Revisão da semana + revisão pela IA + 5 perguntas |

## S10 — Fechamento (08–14/02)

| Dia | Data | ED (15 min) | Bloco (40 min) |
|---|---|---|---|
| [ ] Seg | 08/02 | LeetCode fácil: escolher estrutura e complexidade antes de codar | Teoria: revisão pelo checklist final abaixo |
| [ ] Ter | 09/02 | LeetCode fácil | 10.1: README |
| [ ] Qua | 10/02 | LeetCode fácil | 10.2: GitHub Actions com `mvn test` |
| [ ] Qui | 11/02 | LeetCode fácil | 10.3: perfil do GitHub e pinos |
| [ ] Sex | 12/02 | LeetCode fácil | Revisar pontos fracos do checklist |
| [ ] Sáb | 13/02 | Sem código: estrutura + complexidade de cada problema da semana | 10.4: entrevista simulada |
| [ ] Dom | 14/02 | Corrigir as respostas de sábado | Fechamento: checklist final |

---

## Checklist final (14/02)

**Teoria (explicar sem consultar)**
- [ ] Valor vs referência, aliasing e stack/heap, desenhando a memória
- [ ] Sobrecarga vs sobrescrita e abstrata vs interface, com exemplo
- [ ] Big-O de acesso, inserção e busca em array, lista ligada, HashMap e árvore de busca
- [ ] Quando escolher cada estrutura da trilha
- [ ] Como JOIN e GROUP BY funcionam
- [ ] fetch vs pull, merge e o que causa um conflito
- [ ] Como uma requisição passa por controller, service e repository

**Prática**
- [ ] Simular código à mão, linha a linha, sem aproximar
- [ ] Escrever JOIN e GROUP BY sem consultar
- [ ] Estruturas de dados da trilha implementadas por mim, com testes
- [ ] Branch, merge e conflito resolvidos no terminal
- [ ] V1 rodando no navegador
- [ ] README defensável e testes passando no GitHub Actions
- [ ] Perfil do GitHub atualizado, com o app fixado
- [ ] DIARIO.md com 50+ dias
