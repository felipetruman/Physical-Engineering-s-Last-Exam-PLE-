# PLE Harness Benchmark Implementation Plan

> **Para agentes de implementação** · Revisar a [spec](../specs/2026-12-03-ple-harness-benchmark-design.md) e usar `superpowers:executing-plans` após aprovação do desenho. Registrar em cada tarefa o comando real, o código de saída e a evidência.

**Objetivo** · Comparar Pi, Hermes e Plan-Verify em tarefas públicas do PLE sob configuração comum e preparar um candidato auditável se o resultado justificar.

**Arquitetura** · Um checkout fixado do kit oficial controla três entradas Git temporárias e independentes. A comparação e os logs ficam em um diretório de execução fora das entradas. Só o candidato aprovado entra no fluxo de exportação e submissão. [Registro de execução](../../benchmark/registro-de-execucao.md).

## Arquivos e contratos

| Caminho | Responsabilidade |
| --- | --- |
| `KIT_DIR/eval/dev_set.yaml` | Fonte de IDs de tarefas, verificadores e caminhos de entregáveis. |
| `ENTRY/submission.yaml`, `ENTRY/serve.py` | Manifesto e ponto de entrada de cada candidato. Preservar dependências e adaptadores das amostras oficiais. |
| `ENTRY/prompts/plan-verify.md` | Instrução versionada da variante Plan-Verify. A adaptação do starter carrega o arquivo pelo ponto de composição encontrado na revisão fixada. |
| `RUN_ROOT/<bloco>/<harness>/` | Saída do kit, comandos redigidos, métricas e logs da rodada. |
| `ENTRY/artifacts/` | Exportação gerada pelo kit, reservada à preparação do candidato. |

## 1. Preflight e ambiente Arch Linux

- [ ] Verificar as versões efetivas com `uname -m`, `nproc`, `free -h`, `docker version`, `docker info`, `uv --version`, `git --version`, `node --version` e `df -h` para o volume de execuções e o armazenamento Docker. Registrar CPUs, RAM, espaço, imagem e limites efetivos do daemon. A máquina de referência tem 32 CPUs e 62 GiB; usar as medições do host para decidir capacidade.
- [ ] Fixar um commit do [kit oficial](https://github.com/google-research/ple) e anotar a revisão. Conferir a versão exigida do Harbor nesse commit. No kit consultado, a instalação é `uv tool install harbor==0.20.0 --with websockets`. Manter as versões de Node/Python e os lockfiles exigidos em cada imagem de entrada.
- [ ] Obter acesso autorizado ao [dataset](https://huggingface.co/datasets/google/physical-engineerings-last-exam), congelar um snapshot e conferir a lista de tarefas e os hashes. Usar a mesma árvore extraída para todas as entradas via `--tasks-dir` e registrar externamente o commit do dataset, mesmo se o runner não o preencher nesse modo. Para candidatura, revisar que a revisão é aceita e que o kit gera metadados de proveniência aproveitáveis; usar o fluxo gerenciado do kit se a exportação com snapshot local não preservar esses metadados.
- [ ] Criar um arquivo de ambiente fora das entradas, privado e com permissões restritas, com proxy, juiz e token necessários. Registrar os nomes das variáveis, nunca valores. Confirmar orçamento, acesso e egress para o endpoint permitido, com aprovação antes de qualquer comando que possa chamar o modelo/juiz, inclusive `kit check`.
- [ ] Verificar espaço para base, imagens world e saídas. O upstream indica cerca de 10 GB para imagens base e imagens world na ordem de 17 GB, com builds longos. Inspecionar uso real com `docker system df` e conferir volume. Limpeza se restringe aos recursos identificados da rodada e só ocorre após preservar o necessário.

**Saída** · Revisões fixadas, variáveis por nome, verificação do host e limites registrados no preflight. Rodadas com credenciais, orçamento ou autorização pendentes ficam bloqueadas. [Guia local do avaliador](https://github.com/google-research/ple/blob/main/eval/README.md).

## 2. Preparar e validar as três entradas

- [ ] Criar repos locais separados a partir de `sample_submissions/pi-opus` e `sample_submissions/hermes-opus`. Usar cópias da revisão fixada, sem incluir os artefatos de exemplo. Confirmar `model_api`, arquivo `serve.py` e lockfiles. Criar Plan-Verify em terceira cópia da entrada Pi.
- [ ] Em Plan-Verify, versionar uma instrução com três ações: enumerar os entregáveis e verificações do enunciado, executar o trabalho com as mesmas tools do Pi e conferir existência, formato e coerência dos arquivos antes de `done`. Registrar as alterações com `git diff`. A fase de conferência consome tempo e tokens do mesmo orçamento da tarefa.
- [ ] Confirmar, com smoke do kit após aprovação, inicialização WebSocket, conectividade do modelo, execução básica e MCP. Aceite: os três passam com o mesmo modelo, sem segredos nos manifests, sem downloads na fase de execução e via protocolo oficial. Referência da sandbox do harness: 2 CPUs, 4 GB de RAM e início WebSocket em até 120 s. [Requisitos do harness](https://ple-bench.com/competition/guide).
- [ ] Testar em Plan-Verify uma tarefa simples controlada em que o arquivo exigido começa ausente. Conferir no log, sem gravar conteúdo privado, que a verificação detecta a ausência, a entrada usa tools permitidas e o resultado inclui o arquivo no caminho solicitado. Verificar que uma falha terminal é reportada sem fabricar entregável.

**Saída** · Três revisões de entrada congeladas e resultados de preflight, incluindo eventuais falhas do starter ou do wrapper.

## 3. Rodar a fila priorizada com isolamento

| Prioridade | Rodada | Aceitação |
| --- | --- | --- |
| P0 | Smoke e MCP oficiais, uma entrada por vez | Continuidade do protocolo e acesso ao mesmo endpoint/modelo. |
| P1 | `engineers-estimate-check,data-center-site-model` nos três harnesses | Dois casos públicos confirmados no kit, medição pareada e trilha de falhas. |
| P2 | Amostra estratificada de quatro tarefas: `footing-settlement-verification,wind-diaphragm-shear,lv-cable-sizing,heat-rejection-life-cycle-cost` | Cobertura de casos diferentes. Confirmar IDs e disciplina no kit fixado antes de reservar o bloco. |
| P3 | Repetir o bloco com maior divergência ou falha, mantendo parâmetros | Mostrar variabilidade separadamente e regraduar falhas de juiz quando suportado. |
| P4 | Todas as 29 tarefas para o candidato selecionado | Gerar artefatos canônicos numa entrada limpa e revisar após a execução. |

- [ ] Executar um processo avaliador por vez no piloto e começar com `--trials 1`. Usar diretório por bloco/entrada e containers separados pelo avaliador. O orçamento de slots é global, inclusive juízes e builds. Alternar a ordem dos harnesses por bloco se as condições permanecerem iguais. O piloto usa `--no-export`.
- [ ] Aplicar os perfis de capacidade abaixo. Reservar slots para os avaliadores e registrar picos avaliando processos de build e grading. Reduzir a 1 quando houver swap ativo, OOM, pressão de I/O, limitação do provedor, CPU disputada pelos verificadores ou degradação de latência que invalide o pareamento.
- [ ] Classificar falhas de harness, infraestrutura, provedor, juiz e exportação. Permitir uma nova tentativa de infraestrutura por slot no piloto com `--attempts 2`, budget vinculado e evidência das duas tentativas. Manter falha própria do harness como resultado observado. Regradação de erro do juiz usa o run ID e `--regrade` quando a ferramenta oferecer suporte.
- [ ] Gravar em cada execução aprovação, comandos, revisões, modelo e juiz, tarefa, saída do kit e consumo medido. Interromper a fila ao alcançar teto de custo, prazo ou capacidade aprovado. Se o provedor não oferecer forma confiável de policiar o teto, reduzir a janela/escopo autorizado ou manter o bloco bloqueado.

| Recursos calculados no host de referência | Slots simultâneos | Reserva aproximada antes do uso do host e build |
| --- | ---: | --- |
| Arranque | 1 | 26 CPUs e 45,75 GiB |
| Operação após piloto estável | 2 | 20 CPUs e 29,5 GiB |
| Teto experimental condicionado à medição | 3 | 14 CPUs e 13,25 GiB |

Cada slot foi dimensionado pelo pior caso documentado do dev set, 6 CPUs e 16,25 GB contabilizados conservadoramente como GiB. Quatro slots excederiam a memória de referência. O teto efetivo também deve respeitar o menor limite do daemon, rate limit do provedor e espaço livre. [Capacidade por tarefa](https://github.com/google-research/ple/blob/main/eval/README.md#time-and-cost).

### Template de execução

Executar a partir de `KIT_DIR`, com as variáveis de caminhos definidas como absolutas no terminal. Os comandos de smoke, rodadas e regradação podem consumir créditos.

```bash
cd "$KIT_DIR"
uv run python -m kit check "$ENTRY"
uv run python eval/run.py "$ENTRY" \
  --env-file "$PLE_LOCAL_ENV" --tasks-dir "$PLE_TASKS_DIR" \
  --tasks engineers-estimate-check,data-center-site-model \
  --trials 1 --attempts 2 --no-export --out "$PLE_RUN_DIR"
uv run python eval/run.py --regrade "$PLE_RUN_DIR" --env-file "$PLE_LOCAL_ENV"
```

Para `kit check`, disponibilizar as variáveis de proxy/modelo exigidas pela revisão no ambiente do comando, sem imprimi-las. Usar a regradação somente quando couber e houver aprovação. A lista `--tasks` vale para o piloto.

**Saída** · Resultados, eventos de retry e medições preservados por bloco, sem misturar exportações do piloto.

## 4. Comparar e decidir

- [ ] Extrair nota normalizada por tarefa e métricas de `results.json`, identificação do ensaio e logs. Informar média do kit, cobertura e média pareada no subconjunto medido por todos. Preservar zeros imputados pelo kit e distinguir ausência de medição no relatório comparativo.
- [ ] Medir latência do harness e tempo total separadamente, com p50/p95 e N quando houver amostra. Registrar tokens e uso de modelo e juiz. Calcular estimativa com tarifa e data separadas de custo efetivamente medido. Mostrar amostra e dispersão.
- [ ] Registrar hipótese, observação, link/caminho de evidência e decisão lado a lado para Pi, Hermes e Plan-Verify. Se poucos pares ou resultados instáveis, marcar comparação como inconclusiva. Selecione o candidato por regra registrada antes da rodada final: maximizar cobertura válida e nota pareada sob o teto aprovado, usando custo e tempo como desempate e anotando a amostra.

**Saída** · Uma tabela de resultados por tarefa, síntese de qualidade/custo/tempo e decisão de avançar, repetir ou encerrar.

## 5. Validar o candidato e revisar a submissão

- [ ] Revisar a vigência do [guia](https://ple-bench.com/competition/guide) e das [regras de submissão](https://www.kaggle.com/competitions/physical-engineerings-last-exam/rules). Fixar uma entrada limpa, com os 29 casos públicos e modelo patrocinado permitido. Após aprovação de gasto, rodar o kit sem `--tasks` e sem `--no-export`, no diretório isolado do candidato.
- [ ] Conferir `manifest.json`, digest do harness, IDs, cobertura, relatórios de exportação, paths, tamanhos e avisos. Usar arquivos gerados pelo harness e exportados pelo kit. Reproduzir falha antes de regenerar. Preservar stdout/exit code do kit e documentar qualquer warning de proveniência como bloqueio para este projeto.
- [ ] Rodar validação dos artefatos, revisar Git e fazer commit local do harness com artefatos. Rodar `kit check` no commit e anotar se conclui com `ready to submit`. Regradação no modo `--artifacts` é opcional e requer cobertura de custo autorizada para o juiz.
- [ ] Submeter ao responsável o SHA, README reproduzível, classificação de execução, relatório de custo, origem dos artefatos e links de evidência. Conferir regras de distribuição dos arquivos, estado do repositório e ausência de credenciais. Só fazer push do candidato e qualquer publicação de evidência após autorização correspondente. A submissão no Kaggle requer aprovação distinta, vinculada ao SHA final.

```bash
uv run python eval/run.py "$ENTRY" \
  --env-file "$PLE_LOCAL_ENV" --trials 1 --attempts 2 --out "$PLE_FINAL_RUN_DIR"
uv run python -m kit artifacts "$ENTRY"
git -C "$ENTRY" status --short
uv run python -m kit check "$ENTRY"
```

A sequência inclui revisão e commit local entre a primeira validação e o último comando. Conferir a revisão do dataset que o kit vai obter no fluxo gerenciado antes de faturar, e interromper se ela não coincidir com o bloco comparativo ou a revisão aprovada para a submissão. [Contrato de artefatos](https://github.com/google-research/ple/blob/main/docs/artifacts.md).

**Saída** · Candidato revisado e aprovável, ou bloqueio explícito com evidência. O resultado oficial exige confirmação da plataforma.
