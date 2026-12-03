# PLE · desenho do benchmark de harnesses

**Estado** · Proposta para revisão. 3 de dezembro de 2026.

## Objetivo

Medir quanto Pi, Hermes e uma variante própria Plan-Verify mudam a qualidade e o custo de resolver as mesmas tarefas públicas do Physical-Engineering’s Last Exam. O produto desta fase é um relatório rastreável por tarefa e um eventual candidato à competição. O PLE usa 29 tarefas públicas de desenvolvimento, 56 reservadas para teste oficial e teto de 6 h por tarefa. O resultado público local mede desempenho de desenvolvimento. [Visão oficial da competição](https://ple-bench.com/competition).

## Abordagens e desenho escolhido

| Abordagem | Consequência |
| --- | --- |
| Comparação pareada com modelo, juiz, dataset e kit fixados | Permite atribuir diferenças à configuração do harness e examinar cada tarefa pareada. |
| Comparação com o modelo favorito de cada harness | Mede configurações completas e serve para exploração posterior, com efeito do modelo misturado ao do harness. |

Proposta inicial: partir das amostras oficiais `pi-opus` e `hermes-opus`. A variante Plan-Verify começa no mesmo Pi fixado, acrescentando etapas de planejamento e conferência de entregáveis. Congelar prompt inicial, tools disponibilizadas pelo avaliador e opções do modelo quando equivalentes. Plan-Verify pode organizar seu trabalho e validar arquivos gerados, sem acesso a rubricas privadas, resultados esperados ou saídas dos concorrentes. Fixar o mesmo modelo autorizado (candidato inicial `google-cloud/claude-opus-5-5`), esforço quando configurável, juiz e política de retries. Divergência relevante de configuração precisa constar da análise. [Guia oficial](https://ple-bench.com/competition/guide).

## Classes de execução

| Classe | Evidência | Uso |
| --- | --- | --- |
| `local-diagnostic` | Smoke ou rodada com modelo externo, endpoint próprio, juiz alternativo ou modo `--url` | Exploração e depuração. |
| `controlled-dev` | Mesmo kit, dataset, juiz e modelo autorizado para o bloco pareado | Comparação local. Artefatos de piloto ficam fora da fila de submissão. |
| `submission-candidate` | Conjunto integral de 29 tarefas, artefatos rastreáveis ao commit, revisão e validação oficial do kit | Pode seguir para autorização de submissão. |
| `submitted` | Confirmação registrada da plataforma | Estado posterior a uma submissão realizada por autorização explícita. |

A política do projeto exige que um candidato percorra o dev set integralmente e tenha origem consistente. Os requisitos da competição e o comportamento do kit são definidos por suas fontes vigentes. [Artefatos e regras do kit](https://github.com/google-research/ple/blob/main/docs/artifacts.md).

## Aceitação

1. Cada bloco comparativo liga resultados ao commit do kit, revisão dos dados, hash da árvore das tarefas, revisão de cada entrada, modelo, juiz e parâmetros.
2. O piloto executa as mesmas tarefas e registra nota normalizada, cobertura, latência, consumo conhecido e falhas lado a lado. Dados ausentes aparecem como tal.
3. O aumento de paralelismo é condicionado a evidência local de memória, CPU e disco, respeitando o orçamento global de slots e evitando concorrência não controlada entre verificadores.
4. Um candidato final preserva o `artifacts/` gerado pelo avaliador e respeita a relação entre digest do harness, commit e artefatos. A auditoria de origem e conteúdo ocorre antes de publicar.
5. Aprovações para gasto, publicação de artefatos e submissão são vinculadas à ação, ao escopo e à revisão correspondentes. Resultados e decisões permanecem pendentes até haver evidência.

## Limites

Os planos e modelos de registro descrevem a execução futura. A atividade deste PR é documental. O kit oficial continua a fonte operacional para a submissão. Nenhum comparativo, consumo de créditos ou resultado qualificatório foi registrado nesta etapa.
