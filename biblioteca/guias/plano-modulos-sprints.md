# Triangulum: base de referência para outros repositórios

**Proposta corrigida para revisão de Pedro.** O Triangulum apoia humanos e agentes a descobrir o escopo, comparar decisões e organizar projetos consumidores. Seus catálogos contêm critérios e modelos adaptáveis. Os requisitos, as regras e a arquitetura resultantes pertencem ao projeto de destino. Referência de planejamento: [#42](https://github.com/PHnsilva/Triangulum/issues/42).

## Prioridade e situação real

Esta revisão já acrescenta [treze fichas de decisão tecnológica](../tecnologias/README.md) e [quatro perfis baseados em convenções oficiais](../../modelos/estruturas/convencoes-oficiais.md), conferidos documentalmente. Isso é conteúdo revisável entregue na branch; não equivale à conclusão das sprints nem à homologação das stacks em execução.

**Prioridade própria: catálogo de estruturas de pastas (T01 e T07).** Existem nove opções iniciais no [catálogo atual](../../modelos/estruturas/README.md); a meta de 24–30 perfis completos ainda é planejada, não entregue por este PR. Em paralelo, T02 define as perguntas e a qualidade técnica das decisões. Organização interna do Triangulum é suporte editorial e não substitui essas entregas.

Módulos são assuntos permanentes de referência. Sprints T01–T10 são rodadas sem datas, duração ou prazo final. Não representam desenvolvimento de um produto de reservas nem adoção formal de Scrum. As sprints didáticas S1–S4 continuam independentes. As três pastas atuais permanecem como contêineres; a seleção de uma árvore para outro repositório depende de seu contexto.

O [escopo e a avaliação da solução](base-referencias.md) detalham perguntas, tipos de ficha, opções de implementação, limites das alegações de economia e o papel das quatro ferramentas. [PDF desse documento](base-referencias.pdf).

## Módulos de referência

Cada módulo ensina como decidir e registrar informações do projeto consumidor. O material existente é um ponto de partida, não cobertura concluída.

### M01 — Produto, domínio e requisitos

Problema, atores, casos de uso, regras de negócio, RF, RNF, restrições, RAS e rastreabilidade.

**Ponto de partida:** [material atual](../../modelos/documentacao/projeto/especificacao.md). **Lacuna:** Falta um percurso generalista com exemplos de RAS além de reservas e regras com origem, exceções e aceite.

### M02 — Organização do projeto

Backlog, prioridades, dependências, riscos, issues, revisões, contribuição e planejamento por entrega.

**Ponto de partida:** [material atual](../../biblioteca/guias/github-project.md). **Lacuna:** O guia está fortemente ligado ao Project didático; falta separar manutenção real de demonstração.

### M03 — Documentação de engenharia

Visão, especificação, ADR, contratos, diagramas, guias de uso e operação; fonte única por informação.

**Ponto de partida:** [material atual](../../modelos/documentacao/projeto/README.md). **Lacuna:** Há templates e opções documentais; falta um índice por necessidade e critério de preenchimento suficiente.

### M04 — Arquitetura de software

Contexto, decomposição, dependências, implantação e evolução: camadas, modular, hexagonal, fatias, orientada a eventos, serviços e sistemas distribuídos.

**Ponto de partida:** [material atual](../../biblioteca/arquitetura/README.md). **Lacuna:** Ampliar os cenários e trade-offs; distinguir organização do código, estilo arquitetural e topologia de execução.

### M05 — Tecnologias e decisões de stack

Linguagens, runtimes, frameworks, bancos, mensageria e hospedagem por contexto, compatibilidade, custo e manutenção.

**Ponto de partida:** [material atual](../../biblioteca/arquitetura/atributos-de-qualidade.md). **Lacuna:** Falta matriz de comparação por requisito; evitar eleger uma stack obrigatória para todo projeto.

### M06 — Estrutura e governança do repositório

Pastas, monorepo/multirepo, limites, ownership, convenções, licenças, versionamento e instruções para agentes.

**Ponto de partida:** [material atual](../../modelos/estruturas/README.md). **Lacuna:** Existem nove estruturas; falta decidir a taxonomia do próprio acervo e a migração sem duplicação.

### M07 — Catálogo de ferramentas

Ferramentas do mantenedor e externas: finalidade, pré-requisitos, instalação, licença, acesso, custos, estado e exemplo seguro.

**Ponto de partida:** [material atual](../../biblioteca/guias/exemplo-organizador.md). **Lacuna:** Não há catálogo único; disponibilidade pública e implementação precisam ser verificadas por ferramenta.

### M08 — Frontend, UX e acessibilidade

Web, mobile e desktop quando pertinentes; jornadas, design system, estado, renderização, formulários, desempenho e acessibilidade.

**Ponto de partida:** [material atual](../../biblioteca/arquitetura/frontend.md). **Lacuna:** O guia cobre decisões iniciais; faltam percursos e exemplos de interfaces por contexto.

### M09 — Backend e integrações

Domínio e aplicação, APIs, contratos, autenticação, autorização, tarefas, filas, idempotência e compatibilidade.

**Ponto de partida:** [material atual](../../biblioteca/arquitetura/backend-servicos.md). **Lacuna:** Faltam exemplos de contratos e erros, integrações substituíveis e prova de concorrência com persistência real.

### M10 — Dados e persistência

Modelagem, invariantes, transações, migrações, índices, cache, ciclo de vida e consistência entre componentes.

**Ponto de partida:** [material atual](../../biblioteca/diagramas/modelagem-de-dados.md). **Lacuna:** Há modelagem documental; falta roteiro de decisão e teste de evolução do esquema.

### M11 — Segurança e privacidade

Ameaças, abuso, menor privilégio, segredos, dados pessoais, dependências e cadeia de fornecimento.

**Ponto de partida:** [material atual](../../modelos/exemplos/reservas-de-recursos/perfis-de-acesso.md). **Lacuna:** Permissões aparecem no exemplo; falta base transversal e critérios por risco.

### M12 — Testes e qualidade

Testes por risco: unidade, contrato, integração, jornada, acessibilidade, desempenho, análise estática e revisão.

**Ponto de partida:** [material atual](../../modelos/documentacao/projeto/plano-testes.md). **Lacuna:** Há oito testes de domínio; não são evidência de frontend, API ou banco funcionando.

### M13 — Entrega, operação e observabilidade

CI/CD, ambientes, configuração, logs, métricas, SLO, deploy, rollback, backup, restauração e incidentes.

**Ponto de partida:** [material atual](../../modelos/exemplos/reservas-de-recursos/README.md). **Lacuna:** Operação é sobretudo planejada; faltam percursos independentes de um provedor e custos verificados.

### M14 — IA, agentes e automação

Uso opcional de assistentes, MCP, limites de ferramentas, dados não confiáveis, avaliação, orçamento e revisão humana.

**Ponto de partida:** [material atual](../../AGENTS.md). **Lacuna:** Há instruções de consulta; falta guia de integração e avaliação que não confunda plano com execução.

### M15 — Exemplos, referências e curadoria

Percursos adaptáveis, resenhas, fontes primárias, licença, evidência, atualização e comparação entre domínios.

**Ponto de partida:** [material atual](../../modelos/exemplos/README.md). **Lacuna:** Um único domínio fictício não comprova generalidade; a curadoria deve partir de necessidades concretas.

### M16 — Configuração e portabilidade de agentes

Preparação reproduzível de Codex local, Codex Cloud e outros agentes em computadores, contas e workspaces distintos. Entrada: [INICIAR-AGENTE.md](../../INICIAR-AGENTE.md), [guia](configurar-agentes.md), modelo global e perfil de capacidades. A configuração exata será refinada; portabilidade ainda requer teste em outro ambiente. O guia não transfere credenciais nem acessos.

## Catálogo de pastas: famílias e variantes candidatas

Os 30 perfis abaixo são candidatos para revisão. Não são trinta estilos arquiteturais independentes: combinam finalidade, arquitetura, orientação, plataforma e topologia. Padrão de dados como CQRS e orientação por processo só ganham variantes de pastas quando suas responsabilidades justificarem. Não multiplicar uma mesma árvore apenas para trocar linguagem.

- **Ferramentas e bibliotecas:** CLI pequena; CLI extensível por plugins; biblioteca de domínio; SDK/cliente de API.
- **Aplicações de negócio:** CRUD em camadas; monólito modular por capacidade; fatias por caso de uso; processos de negócio; portas e adaptadores; Clean Architecture proporcional ao escopo; contextos de domínio com contratos.
- **Eventos e serviços:** Módulos orientados a eventos com outbox; CQRS com leitura/escrita separadas quando justificado; event sourcing quando histórico/reconstrução justificarem o custo; serviço independente; funções serverless; worker/consumidor de fila.
- **Dados:** Pipeline ETL/ELT em lote; análise com notebooks e código de produção separados; serviço de inferência com modelo versionado.
- **Interfaces:** Site estático/conteúdo; aplicação renderizada no servidor; SPA por funcionalidades; frontend híbrido; biblioteca de componentes/design system; mobile multiplataforma; mobile nativo; desktop local.
- **Topologia de repositórios:** Monorepo de apps e pacotes; múltiplos repositórios com contratos e compatibilidade.

Cada ficha pronta terá ID estável, problema/contexto, perguntas de seleção, quando usar/evitar, arquiteturas compatíveis, árvore completa adaptável, arquivos de entrada/configuração, responsabilidades, dependências/imports, testes, documentação e operações pertinentes, exemplo de mudança, fontes e revisão. A pasta não garante a arquitetura: as fronteiras precisam ser verificáveis. Preservar requisitos específicos do framework e registrar desvios.

## Sprints corrigidas

| Rodada | Entrega para a base | Módulos | Depende de |
| --- | --- | --- | --- |
| [T01 · #43](https://github.com/PHnsilva/Triangulum/issues/43) | Catálogo de estruturas de pastas por contexto | M06, M03 | — |
| [T02 · #44](https://github.com/PHnsilva/Triangulum/issues/44) | Roteiro de descoberta do escopo e qualidade de RF/RNF/RAS | M01, M11, M12 | — |
| [T03 · #45](https://github.com/PHnsilva/Triangulum/issues/45) | Fichas de arquitetura e tecnologia para decisões dos consumidores | M04, M05, M09, M10 | T02 |
| [T04 · #46](https://github.com/PHnsilva/Triangulum/issues/46) | Configuração portátil de agentes e consulta seletiva | M02, M03, M07, M14, M16 | T01, T02 |
| [T05 · #47](https://github.com/PHnsilva/Triangulum/issues/47) | Integração documental e backlog com Dodocx e Draftus | M02, M03, M07 | T02, T04 |
| [T06 · #48](https://github.com/PHnsilva/Triangulum/issues/48) | Integração visual com Nodiagranm e Prototypa | M07, M08, M03 | T02, T03 |
| [T07 · #49](https://github.com/PHnsilva/Triangulum/issues/49) | Expansão e validação de dezenas de modelos de pastas | M06, M08, M09, M10, M13 | T01, T02, T03 |
| [T08 · #50](https://github.com/PHnsilva/Triangulum/issues/50) | Curadoria e manutenção de referências de decisão | M15, M05, M11, M12 | T03, T04 |
| [T09 · #51](https://github.com/PHnsilva/Triangulum/issues/51) | Piloto de decisão e medição de utilidade | M12, M14, M15 | T04, T07, T08 |
| [T10 · #52](https://github.com/PHnsilva/Triangulum/issues/52) | Automação futura de seleção e geração de estrutura | M06, M07, M14 | T09 |

T01 e T02 podem avançar juntas. Não é necessário aguardar as quatro ferramentas para escrever, revisar ou testar os catálogos; T05/T06 só aplicam integração real quando a ferramenta correspondente estiver validada. O piloto T09 pode usar o percurso manual. Segurança, acessibilidade, custo e qualidade são critérios transversais desde a descoberta.

![Dependências propostas das rodadas](../diagramas/organizacao-sprints.png)

[Entrada editável do Nodiagranm](../diagramas/organizacao-sprints.json). O desenho indica dependências e não datas, duração ou implementação concluída.

### T01 — Catálogo de estruturas de pastas por contexto

**Issue:** [T01 · #43](https://github.com/PHnsilva/Triangulum/issues/43). **Prioridade:** P0 — prioritária.

- [ ] Definir a ficha e os filtros de seleção por escopo, organização, arquitetura, plataforma e forma de entrega.
- [ ] Revisar as nove estruturas existentes e separar famílias de variantes que apenas mudam tecnologia.
- [ ] Entregar uma primeira seleção de árvores completas e preparar a expansão justificada para 24–30 perfis na T07.
- [ ] Para cada árvore explicar responsabilidade, dependências permitidas, testes, documentação, configuração, migração e quando NÃO usar.

**Aceite:** Um agente compara candidatos a partir do problema e encontra um modelo de árvore adaptável com justificativa. Apenas entradas com conteúdo revisado são marcadas prontas; a lista de 30 é uma meta planejada.

**Revisão de Pedro:** Pedro valida se a estrutura facilita mudanças reais e se respeita o contexto; o catálogo não é a estrutura interna do Triangulum.

### T02 — Roteiro de descoberta do escopo e qualidade de RF/RNF/RAS

**Issue:** [T02 · #44](https://github.com/PHnsilva/Triangulum/issues/44). **Prioridade:** P0 — prioritária.

- [ ] Definir perguntas condicionais sobre problema, pessoas, processos, regras, dados, interfaces, escala, qualidade, operação e orçamento.
- [ ] Separar fatos, hipóteses, preferências, decisões e lacunas; perguntar o que muda uma decisão sem exigir um questionário inteiro.
- [ ] Criar exemplos e contraexemplos de regras, requisitos e RAS dos projetos consumidores.
- [ ] Exigir rastreabilidade e deixar pendente o que não foi confirmado com Pedro.

**Aceite:** Dado um problema incompleto, o agente faz perguntas relevantes e produz um escopo revisável do projeto de destino; importância de negócio isolada não transforma um requisito em RAS.

**Revisão de Pedro:** Confirmar o comportamento e as medidas; não inventar tempos, volumes, tecnologias ou regra de negócio.

### T03 — Fichas de arquitetura e tecnologia para decisões dos consumidores

**Issue:** [T03 · #45](https://github.com/PHnsilva/Triangulum/issues/45). **Prioridade:** P1.

- [ ] Relacionar padrões e tecnologias a problemas e cenários, não a listas de preferidos.
- [ ] Definir fichas com contexto, sinais favoráveis/contrários, alternativas, trade-offs, requisitos afetados e fontes.
- [ ] Usar cache/cache-aside/Redis e bancos relacionais versus Cassandra como casos de seleção com perguntas e custos a verificar.
- [ ] Distinguir padrão arquitetural, organização de código, produto tecnológico, hospedagem e configuração.

**Aceite:** Um consumidor recebe alternativas justificadas e incertezas explícitas; a base ajuda a formular a decisão com Pedro, sem impor Redis, microserviços ou uma stack universal.

**Revisão de Pedro:** Validar necessidades antes de escolher componentes; consultar documentação oficial atual para custo, licença, segurança e compatibilidade.

### T04 — Configuração portátil de agentes e consulta seletiva

**Issue:** [T04 · #46](https://github.com/PHnsilva/Triangulum/issues/46). **Prioridade:** P1.

- [ ] Criar entrada curta com IDs, categorias, metadados e links para leitura sob demanda.
- [ ] Validar a configuração guiada em outro ambiente limpo: ferramentas, identidade, acesso mínimo, pedidos de permissão e processos independentes.
- [ ] Definir o protocolo: compreender problema → perguntar → recuperar fichas pertinentes → comparar → validar com Pedro → registrar no projeto consumidor.
- [ ] Propor uma instrução global curta e um roteiro reutilizável de skill, sem injetar todo o catálogo no AGENTS.md.
- [ ] Registrar a revisão do Triangulum consultada, decisões aceitas e lacunas pesquisadas no repositório consumidor.

**Aceite:** Um humano ou agente localiza material pertinente sem ler todo o acervo; o protocolo respeita as instruções e as autorizações do projeto de destino.

**Revisão de Pedro:** A proposta de instrução global será revisada antes da adoção; esta entrega não altera automaticamente configurações pessoais.

### T05 — Integração documental e backlog com Dodocx e Draftus

**Issue:** [T05 · #47](https://github.com/PHnsilva/Triangulum/issues/47). **Prioridade:** P1.

- [ ] Definir fatos de entrada e saídas esperadas das duas ferramentas sem duplicar escopo ou regras.
- [ ] Dodocx: documentação editável, coerência entre formatos e evidências do projeto consumidor.
- [ ] Draftus: converter entregas acordadas em issues, dependências e Project com preview e aplicação autorizada.
- [ ] Preparar um percurso manual equivalente; habilitar integração real somente quando cada contrato e capacidade estiverem validados.

**Aceite:** Escopo e decisões são fontes dos documentos e do backlog, com IDs e vínculos preservados; tool indisponível não bloqueia construir e testar a base.

**Revisão de Pedro:** Conferir versão, disponibilidade e limites no repositório de cada ferramenta; comparar resultado manual e automatizado antes de adotar.

### T06 — Integração visual com Nodiagranm e Prototypa

**Issue:** [T06 · #48](https://github.com/PHnsilva/Triangulum/issues/48). **Prioridade:** P2.

- [ ] Definir a entrada semântica de diagramas e wireframes a partir de fluxos, módulos, regras e requisitos confirmados.
- [ ] Nodiagranm: gerar a visão adequada aos stakeholders e conferir sua fidelidade.
- [ ] Prototypa: preparar o contrato de jornadas, estados e wireframes sem presumir implementação disponível.
- [ ] Manter fontes e exportações ligadas à revisão documental e distinguir desenho de interface implementada.

**Aceite:** Os stakeholders conseguem revisar fluxos e decisões; o agente também pode usar imagens como evidência complementar, mantendo fatos e contratos em texto estruturado.

**Revisão de Pedro:** A integração com uma ferramenta visual ainda não pronta é planejada; não bloqueia o protocolo textual do Triangulum.

### T07 — Expansão e validação de dezenas de modelos de pastas

**Issue:** [T07 · #49](https://github.com/PHnsilva/Triangulum/issues/49). **Prioridade:** P2.

- [ ] Expandir para 24–30 perfis distintos e úteis, revendo com Pedro a lista candidata.
- [ ] Entregar árvore real adaptável, arquivos de configuração pertinentes, responsabilidades e regras de importação por perfil.
- [ ] Oferecer variações por processo, capacidade, caso de uso, camadas, plataforma e topologia, explicando combinações válidas.
- [ ] Validar amostras por mudança concreta e testes de fronteira; não contar cópias renomeadas como novas arquiteturas.

**Aceite:** O catálogo contém dezenas de modelos prontos para adaptação, com índice e filtros; cada perfil indica arquitetura compatível, escopo, limitações e origem. Entradas vazias não contam.

**Revisão de Pedro:** Quantidade é uma meta de cobertura; rejeitar variantes redundantes e aprovar adaptações às convenções obrigatórias da linguagem/framework.

### T08 — Curadoria e manutenção de referências de decisão

**Issue:** [T08 · #50](https://github.com/PHnsilva/Triangulum/issues/50). **Prioridade:** P2.

- [ ] Definir evidência, autoria, licença, data de verificação e revisão aplicável em cada ficha.
- [ ] Quando houver lacuna, pesquisar fonte externa adequada e propor inclusão revisada por Pedro.
- [ ] Separar princípios duradouros de preços, cotas, APIs, licenças e compatibilidade que exigem nova verificação.
- [ ] Definir atualização por mudança relevante ou necessidade observada; evitar importações indiscriminadas e PRs artificiais.

**Aceite:** Cada recomendação possui contexto, limites e fonte rastreável; material desatualizado é sinalizado e uma informação externa não vira regra universal automaticamente.

**Revisão de Pedro:** Escolher fontes por pertinência, não apenas popularidade ou por estarem dentro da base.

### T09 — Piloto de decisão e medição de utilidade

**Issue:** [T09 · #51](https://github.com/PHnsilva/Triangulum/issues/51). **Prioridade:** P2.

- [ ] Comparar tarefas equivalentes com e sem Triangulum, usando modelo, configuração e critérios de qualidade iguais.
- [ ] Medir chamadas externas, conteúdo lido, tokens/consumo disponível, tempo até decisão aceita, correções e qualidade técnica.
- [ ] Incluir casos ambíguos, estrutura por processo e cache/banco com restrição de custo; alternar ordem e repetir amostras.
- [ ] Reportar resultados negativos, indisponibilidade de métricas e limitações; testar ferramentas manualmente quando integrações não estiverem prontas.

**Aceite:** Há evidência auditável de utilidade ou de falhas sem prometer percentual de economia; menos chamadas não é tratado como prova de menor consumo total.

**Revisão de Pedro:** Pedro avalia compreensão e adequação. Não executar benchmark pago nem compras de créditos por causa desta issue.

### T10 — Automação futura de seleção e geração de estrutura

**Issue:** [T10 · #52](https://github.com/PHnsilva/Triangulum/issues/52). **Prioridade:** P2.

- [ ] Avaliar se os erros do piloto justificam uma CLI ou MCP local determinístico.
- [ ] Separar validação/geração mecânica de pastas da decisão humana sobre escopo e arquitetura.
- [ ] Exigir preview, revisão fixada do catálogo, preservação de arquivos existentes e ação autorizada para aplicar.
- [ ] Considerar interface apenas se filtros, edição ou comparação visual resolverem necessidade demonstrada.

**Aceite:** Uma decisão documentada escolhe manter o repositório ou abrir o escopo de uma ferramenta separada; nenhum sistema novo é construído só para armazenar Markdown.

**Revisão de Pedro:** Não há compromisso de implementar CLI, MCP, busca vetorial ou interface antes de medir a necessidade.

## Retomada e aceite

Começar revisando as famílias de pastas e duas situações reais de uso. Escolher os primeiros perfis para completar; revisar o roteiro de perguntas; só depois aplicar a base a um novo repositório. Referências iniciais e limites estão no [escopo da base](base-referencias.md); as ferramentas estão no [catálogo das quatro ferramentas](catalogo-ferramentas.md). Este [PDF](plano-modulos-sprints.pdf) acompanha o Markdown editável. A entrada e os exemplos de configuração estão preparados para revisão; o teste em outro ambiente e a execução dos catálogos permanecem pendentes.
