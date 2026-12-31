# TensorForge
## Visão, proposta técnica e roadmap de pesquisa e desenvolvimento

**Versão:** 0.1 — documento fundador  
**Data:** 31 de dezembro de 2026  
**Idealizador e mantenedor proposto:** André Luiz Cunha de Oliveira  
**Estado:** proposta em validação; implementação ainda não iniciada  
**Aplicação piloto:** Pimentão Verde / RinoBot — RoboCup Soccer Simulation 2D (Simulation2D)

> Resource-aware compilation and verification for AI inference in autonomous multi-agent systems.

## 1. Visão

TensorForge é uma proposta de projeto open-source de engenharia de compiladores para tornar a execução de modelos de inteligência artificial mais previsível, verificável e eficiente em ambientes com restrições computacionais.

O foco inicial é a inferência de modelos pequenos, com dimensões estáticas, em sistemas autônomos que executam decisões repetidamente sob orçamento de memória e metas de latência. O primeiro ambiente de validação será o Pimentão Verde, sem acoplar o núcleo do TensorForge ao futebol robótico.

O objetivo não é criar um substituto genérico para LLVM, MLIR, PyTorch, ONNX Runtime ou TensorFlow Lite Micro. O projeto deve complementar infraestrutura existente e produzir contribuição demonstrável. Sua continuidade depende de evidências de uma necessidade não suficientemente atendida ou de uma melhoria concreta que possa ser aproveitada por terceiros.

## 2. Problema e hipótese de contribuição

Um modelo funcional em treinamento pode não ser adequado ao ambiente de inferência: tensores intermediários e buffers temporários podem elevar o consumo de memória; alocações no caminho crítico podem introduzir imprevisibilidade; múltiplos agentes podem competir pela CPU; transformações podem produzir resultados incorretos.

**Hipótese H1:** contratos explícitos de recursos, combinados com um plano de memória e um verificador independente, podem detectar violações de orçamento e inconsistências de alocação antes da implantação, para um subconjunto de grafos estáticos.

**Hipótese H2:** a compilação antecipada (AOT) e reutilização de buffers podem diminuir memória de trabalho e/ou overhead de inferência em casos selecionados, preservando a semântica numérica.

**Hipótese H3:** a execução nativa sob contratos explícitos pode ser útil em sistemas multiagentes, permitindo medir e reduzir regressões de recursos ou de latência sem alterar a política de decisão de cada agente.

H1 é o diferencial prioritário. H2 e H3 são hipóteses experimentais, não promessas. A existência de trabalhos prévios torna indispensável a comparação com ferramentas equivalentes; nenhuma originalidade científica está estabelecida neste documento.

### 2.1 Evidências iniciais e referências para investigação

- TensorFlow Lite Micro, [Memory Management](https://github.com/tensorflow/tflite-micro/blob/main/docs/memory_management.md): possui planejamento e auditoria de memória em uma arena.
- TFLM, [issue #2738](https://github.com/tensorflow/tflite-micro/issues/2738): relato histórico de discrepância entre memória reportada e necessária, envolvendo os estágios de preparação e execução. Encerrada como não planejada; não implica que a limitação persista.
- TFLM, [issue #1104](https://github.com/tensorflow/tflite-micro/issues/1104): solicitação histórica de contabilização do total necessário para alocações, inclusive temporárias. Não é prova de lacuna atual.
- Apache TVM, [RFC de Unified Static Memory Planning](https://github.com/apache/tvm-rfcs/blob/main/rfcs/0009_Unified_Static_Memory_Planning.md): planejamento estático e distribuição de memória; referência obrigatória para evitar duplicação.
- [MLIR](https://mlir.llvm.org/), [LLVM](https://llvm.org/), [ONNX](https://onnx.ai/), [ONNX Runtime](https://onnxruntime.ai/) e [IREE](https://iree.dev/): ecossistemas a avaliar para importação, lowering, execução e comparação.

Essas referências são pontos de partida, não uma revisão sistemática. Verificar versões, implementações, artigos, ferramentas de verificação e issues vigentes na etapa R0.

## 3. Escopo inicial

### Incluído na primeira versão útil

- Grafos acíclicos, tensores densos de dimensão estática e execução sequencial.
- Tipos f32 inicialmente; operações elementares Add, MatMul, Relu e constantes, com broadcasting inicialmente excluído ou explicitamente especificado.
- Validação semântica: dimensões, tipos, overflow de tamanho, dependências, entradas e saídas.
- Análise de tempo de vida; alocação estática, com alinhamento e reutilização.
- Contratos de recursos: orçamento de workspace, alinhamento, proibição de alocações dinâmicas pelo código gerado durante inferência.
- Plano de memória serializável e verificador separado do planejador.
- Relatório de consumo planejado, por categoria e fase suportada, e diagnóstico das violações.
- Execução de referência e testes diferenciais.
- Linux x86-64 e integração inicial com C++ do Pimentão Verde.

### Fora do escopo imediato

Treinamento de redes neurais, GPU, formas dinâmicas, loops de grafo, otimização geral de qualquer modelo, quantização complexa, suporte universal a ONNX, execução distribuída, prova de tempo real, certificação de segurança funcional e substituição do motor tático do Pimentão Verde. ARM, RISC-V e microcontroladores ficam para uma etapa posterior, motivada por resultados.

## 4. Aplicação real: Pimentão Verde

### 4.1 Contexto

O Simulation2D utiliza um servidor de simulação (rcssserver) e processos clientes que representam jogadores. Cada jogador recebe percepções, atualiza seu WorldModel e decide comandos. O TensorForge executará dentro do processo cliente; não substituirá o servidor nem modificará as regras da partida.

O Pimentão Verde já possui um ambiente de desenvolvimento C++, infraestrutura para partidas e experimentos e uma linha de investigação sobre suporte ofensivo. Isso fornece um cenário real de validação. Não se pressupõe que já exista um modelo neural treinado ou um dataset apropriado: sua preparação é uma dependência do piloto.

### 4.2 Primeiro caso de uso: avaliação de posições de suporte ofensivo

```text
rcssserver → percepção → WorldModel
                            ↓
               geração de posições candidatas
                            ↓
               extração de características
                            ↓
             modelo de pontuação compilado
                            ↓
            regras táticas e filtros de viabilidade
                            ↓
                      comando do jogador
```

Sugestão de entradas: distâncias, posições relativas, linhas de passe, pressão adversária, stamina e contexto do jogador. A lista e a representação final dependem de análise do código e dos registros existentes. Modelo inicial sugerido: MLP pequena, com dimensões fixas e saída escalar para cada candidato. O score não substitui critérios existentes de legalidade, segurança tática ou viabilidade; o comportamento de referência continua disponível por flag, desligada por padrão no primeiro piloto.

Treinamento e avaliação tática pertencem ao Pimentão Verde, não ao TensorForge. Uma política ruim não se torna boa por ser compilada mais rapidamente.

### 4.3 Comparação de agentes

| Variante | Execução | Finalidade |
|---|---|---|
| A | Política atual | Referência tática, sem modelo |
| B | Mesmo modelo via ONNX Runtime | Referência para inferência |
| C | Mesmo modelo via TensorForge, sem otimizações opcionais | Corretude e custo do pipeline básico |
| D | Mesmo modelo via TensorForge, com otimizações | Efeito das transformações |

B–D devem compartilhar pesos, entradas, pré-processamento, pós-processamento, precisão, regras e política de seleção. A vs. B avalia a introdução do modelo, não o compilador. Registrar divergências de scores e ações, inclusive casos próximos de empate.

Executar primeiro uma única inferência, depois um agente, onze agentes e, finalmente, partidas paralelas. Controlar adversário, versão do servidor, parâmetros, sementes quando disponíveis, afinidade/threads quando pertinente e condições de execução. Registrar partidas incompletas em vez de tratá-las como partidas normais.

## 5. Arquitetura proposta

```text
Grafo intermediário de entrada / DSL (futuro) / ONNX (subconjunto)
                     ↓
             Frontend e validação
                     ↓
      IR de tensores: operações, tipos e formas
                     ↓
              Passes semânticos e otimizações
                     ↓
          IR de buffers e cronograma explícito
                     ↓
    análise de tempo de vida → planejador → plano
                                             ↓
                           verificador independente
                                             ↓
                           contrato e relatório
                                             ↓
                     lowering via MLIR / LLVM (proposto)
                                             ↓
            AOT: biblioteca nativa + metadados + ABI
                                             ↓
               aplicação C++ (ex.: Pimentão Verde)
```

A infraestrutura LLVM/MLIR será avaliada na R0; inicialmente o laboratório de memória não depende dela. O verificador deve operar sobre uma especificação explícita do modelo e do plano, sem confiar cegamente no resultado do planejador. Alterações de grafo ou cronograma após a verificação invalidam o plano ou exigem nova verificação. Na geração nativa, demonstrar que o código respeita os offsets e não introduz workspace oculto fora do domínio contabilizado.

### 5.1 Contratos (sintaxe conceitual, não implementada)

```text
target simulation2d_player {
    architecture: x86_64;
    workspace: 512 KiB;
    workspace_alignment: 64;
    dynamic_allocation_during_inference: forbidden;
}
```

Exemplo de CLI pretendida:
```bash
tensorforge analyze model.json --contract player.tf
tensorforge verify model.json --plan plan.json --contract player.tf
tensorforge compile model.onnx --contract player.tf --output player_model
tensorforge benchmark player_model --iterations 10000
```
Os formatos e nomes são provisórios. Não criar uma linguagem extensa antes de validar a utilidade dos contratos; um formato estruturado simples pode ser suficiente para a primeira entrega. Metas iniciais como 512 KiB e 2 ms são apenas exemplos até medir a máquina e o modelo reais.

### 5.2 Artefato de verificação

O plano deve registrar versão do formato, identificação/hash do grafo e do cronograma, configuração e arquitetura alvo, identificador dos buffers, tamanho em bytes, alinhamento, região, offset, intervalos de vida e requisitos de scratch das operações suportadas.

O verificador checa integridade estrutural e consistência do plano com o grafo/cronograma, aritmética com overflow detectável, limites, alinhamento, sobreposição de intervalos de memória de buffers simultaneamente vivos e orçamento. Alias/in-place fica proibido inicialmente, salvo semântica explicitamente especificada. Scratch desconhecido implica resultado não verificável, nunca aprovação silenciosa.

**Estados:** VERIFIED (contrato satisfeito dentro do modelo formal), REJECTED (violação), UNSUPPORTED (informação/semântica insuficiente). O verificador não certifica correção de código nativo arbitrário nem segurança integral do sistema.

### 5.3 Contabilização de memória

Distinguir pesos/constantes, entradas e saídas do chamador, workspace (ativações e scratch), estruturas persistentes, memória de inicialização, código, pilha e overhead externo. Declarar o que pertence a cada contrato. Não equiparar o workspace ao RSS total do processo. Para o piloto medir também RSS/PSS conforme disponibilidade, CPU e pico durante inicialização e inferência.

### 5.4 Tecnologias candidatas

C++20, CMake, CTest/GoogleTest, Python/NumPy para referência, sanitizers, Git/GitHub Actions, MLIR/LLVM e FileCheck/lit quando integrados, ONNX para intercâmbio de modelos e ONNX Runtime como baseline. O formato de licença sugerido é Apache-2.0; confirmar compatibilidade das dependências e escolha definitiva antes de publicar. Nome TensorForge provisório até checar colisões no ecossistema.

## 6. Validação e critérios de qualidade

| Dimensão | Método | Critério inicial de aceitação |
|---|---|---|
| Corretude de operações | Teste diferencial com NumPy e runtime de referência | Todos os casos suportados passam tolerâncias previamente documentadas |
| Verificação de planos | Corpus válido/inválido, testes de propriedade e mutações | Todos os casos sabidamente inválidos são rejeitados; válidos aceitos |
| Qualidade do planejador | Baseline sem reutilização, heurísticas e solução exata para grafos pequenos | Medir diferença em bytes em relação ao ótimo; nunca violar contrato |
| Memória | Logs, instrumentação e testes de limites | Nenhuma violação observada; comparar planejado e observado no escopo declarado |
| Robustez | Fuzzing, ASan/UBSan, validação de entrada e regressão | Sem falhas não explicadas no corpus testado; resultados reproduzíveis |
| Desempenho | Microbenchmarks e inferência AOT | Comparar mediana/P95/P99, throughput e inicialização; reportar inclusive resultados negativos |
| Integração | Testes com um agente, 11 agentes e partidas paralelas | Inferência equivalente à referência, sem regressão não explicada de ciclos/comandos |
| Utilidade externa | Reprodução de um problema real e revisão de comunidade | Evidência de uma melhoria útil ou decisão motivada de mudar o escopo |

Tolerâncias numéricas por operação/tipo serão definidas antes dos experimentos; testar valores extremos, zeros, formas inválidas e comportamento de NaN/Inf conforme semântica acordada. A ausência de falhas observadas não constitui prova universal.

### 6.1 Protocolo de benchmarking

Versionar modelos e pesos, entradas, sementes, flags, compiladores, dependências, hardware e SO. Medir fases separadas, controlar número de threads, aquecimento e repetições, randomizar ordem quando adequado. Reportar distribuição e incerteza, não só média. Não selecionar apenas modelos favoráveis. Preservar dados brutos, scripts, resultados e falhas.

Para Simulation2D: comparar números de inferências, tempo de decisão, distribuição de latência, ciclos perdidos e desempenho de partida (gols, resultado e indicadores táticos do estudo em uso). Separar variação esportiva de diferenças de backend. Dimensionar o número de partidas após estudo piloto e definir critérios de parada antes de rodar avaliações conclusivas. Uma meta de latência aprovada em benchmark não garante prazo máximo de execução em produção.

## 7. Roadmap orientado a evidências

Os prazos são estimativas em semanas de trabalho parcial, não compromissos. Dependem de disponibilidade, revisão de estado da arte e complexidade encontrada. Entregas podem se sobrepor; critérios têm precedência sobre calendário.

| Fase | Estimativa | Entrega e condição de avanço |
|---|---:|---|
| R0 — Discovery | 1–2 sem. | Mapa comparativo de ferramentas/artigos, problemas atualizados e no mínimo um cenário reproduzível ou lacuna explicitamente delimitada; decidir avançar, contribuir upstream ou pivotar. |
| R1 — Memory Lab | 2–3 sem. | CLI C++ com grafo estático, cálculo de liveness, baseline linear e algoritmo de reutilização; corpus sintético, comparação exata em instâncias pequenas; testes e dados publicados. |
| R2 — Contratos e verificador | 2–3 sem. | Plano versionado, checador independente, contrato de workspace, saídas VERIFIED/REJECTED/UNSUPPORTED; corpus mutado, casos de alinhamento e scratch, testes negativos. |
| R3 — IR e execução de referência | 2–3 sem. | IR tipada, operações mínimas, validação de formas e interpretação de referência; resultado diferencial em grafos pequenos; delimitar semântica de cada operação. |
| R4 — Backend nativo | 3–5 sem. | Pipeline de lowering MLIR/LLVM ou alternativa justificada, ABI C, AOT x86-64 e integração com buffers; validação de resultados e instrumentação de memória. |
| R5 — Interoperabilidade e benchmarks | 2–4 sem. | Importador ONNX limitado e inventário de operações suportadas; modelos pequenos (meta sugerida: cinco); comparação com runtime de referência; script reproduzível. |
| R6 — Piloto Simulation2D | 3–5 sem. | Modelo real de score, referência ONNX Runtime, integração por flag e experimentos de um agente; depois 11 jogadores e partidas paralelas; análise de equivalência, memória e latência. |
| R7 — Consolidação open-source | 2–4 sem. | Relatório experimental, docs em inglês, tutorial, CI, primeira release, revisão de usuários, issue/PR upstream quando houver oportunidade concreta. |
| R8 — Expansão opcional | A definir | ARM/RISC-V/microcontrolador, quantização, planejamento multi-região ou verificação mais forte; somente se evidências e demanda justificarem. |

### 7.1 Primeira milestone: v0.1 — Memory Lab

Nenhum treinamento, MLIR ou hardware novo é obrigatório para esta milestone.

- [ ] TF-001: construir matriz do estado da arte e validar hipótese H1.
- [ ] TF-002: publicar especificação de grafo estático e cronograma, incluindo entradas e saídas.
- [ ] TF-003: implementar cálculo seguro de tamanho e intervalos de vida.
- [ ] TF-004: implementar baseline sem reutilização de buffers.
- [ ] TF-005: implementar heurística de reutilização/pool com alinhamento.
- [ ] TF-006: implementar solução exata para grafos pequenos e comparar heurísticas.
- [ ] TF-007: implementar exportação de plano e verificação independente inicial.
- [ ] TF-008: testar sobreposição simultânea, offsets fora dos limites, overflow, alinhamento e corrupção do plano.
- [ ] TF-009: produzir CLI de análise, corpus, CI, benchmark e um gráfico/tabela reproduzível.
- [ ] TF-010: revisar resultados, decidir se a abordagem justifica aprofundamento e atualizar roadmap.

O verificador inicial pode começar na R1 e ser consolidado em R2. O critério de conclusão é evidência reproduzível de corretude e utilidade potencial, e não apenas uma demonstração visual.

## 8. Organização proposta do repositório

```text
tensorforge/
  README.md
  LICENSE
  CONTRIBUTING.md
  CMakeLists.txt
  docs/
    vision.md
    roadmap.md
    architecture.md
    contracts.md
    adr/                # decisões de arquitetura
    research/           # estado da arte, hipóteses, experimentos
  include/tensorforge/
  src/
    ir/
    analysis/
    memory/
    verifier/
    codegen/            # futuro
    frontend/           # futuro
  tools/
  tests/
    unit/
    integration/
    differential/
    fuzz/
  benchmarks/
  examples/
    simulation2d/       # exemplo desacoplado; integração real no repo do time
  .github/workflows/
```

Estrutura proposta; não criar diretórios vazios apenas por antecipação. README, documentação pública e interface de usuário em inglês para facilitar colaboração internacional; notas internas podem ser em português. O projeto deverá manter commits pequenos, decisões arquiteturais registradas, testes junto às funcionalidades e changelog.

## 9. Riscos e decisões

| Risco | Mitigação |
|---|---|
| Já existe ferramenta equivalente | R0 com critérios explícitos; adaptar, contribuir upstream ou cancelar componente redundante |
| Escopo excessivo | Priorizar Memory Lab, grafo estático e CPU; adiar DSL completa e suporte amplo |
| Verificador confia no próprio planejador | Especificação separada, entradas/adversarial tests e corpus independente |
| Backend introduz memória não modelada | Medir e auditar; não alegar garantia fora do escopo |
| Modelo esportivo não melhora o jogo | Separar validação do compilador da pesquisa de IA; modelo ainda pode validar inferência |
| Benchmark injusto | Modelos e entradas idênticos, threads e precisão controladas, protocolos registrados |
| Tempo/recursos de 11 agentes | Testes escalonados, coleta de métricas e critérios de interrupção |
| Dependências pesadas | Memory Lab independente, versões fixadas e CI incremental |
| Dados ou código do time | Confirmar autorização/licenças antes de redistribuir logs, modelos ou código; manter integração desacoplada |

Decisões iniciais: C++ como núcleo, execução CPU primeiro, prioridade em verificação de memória, Simulation2D como aplicação piloto e comparação com ferramentas existentes. A DSL própria, LLVM/MLIR, escolha final de licença, hardware, dataset e modelo são propostas sujeitas a evidências e aprovação. Não foi criado repositório nem executado experimento nesta versão.

## 10. Definição de sucesso e próximo passo

Sucesso técnico: demonstrar uma verificação ou melhoria concreta de recursos com testes e resultados reproduzíveis, documentando limites e comparando soluções equivalentes. Sucesso prático: integração funcional no Pimentão Verde ou em outro sistema real, sem depender de alterações artificiais apenas para justificar a ferramenta. Sucesso open-source: possibilitar que terceiros reproduzam e utilizem o trabalho, e reportar/contribuir de forma responsável quando houver oportunidade upstream.

**Próximo passo proposto:** iniciar R0, criando a matriz de estado da arte e um protocolo de reprodução de casos reais; em seguida decidir a especificação mínima do Memory Lab (TF-001 a TF-010).

**Registro de revisão:** v0.1 (31/12/2026) — consolidação da ideia, hipóteses, arquitetura proposta, critérios de validação e roadmap. Este documento deve evoluir após cada milestone, preservando o histórico das decisões.
