# Escopo e avaliação do Triangulum

## Finalidade e usuários

Base de referências curadas, catálogos de decisão e modelos adaptáveis para conceber e organizar outros repositórios. O usuário principal é um agente trabalhando com Pedro; humanos também devem conseguir localizar critérios, comparar alternativas e aprender com as fontes. O Triangulum não executa o produto consumidor nem decide sozinho suas regras de negócio.

O núcleo recomendado é um repositório versionado, com Markdown conciso, índice estruturado e fontes. Uma skill opcional pode operacionalizar o roteiro de consulta. Ferramentas separadas materializam documentação, backlog, diagramas e wireframes a partir de fatos acordados. Sistema com interface, serviço de busca e gerador de pastas são evoluções condicionadas à necessidade demonstrada.

## Roteiro de uso no projeto consumidor

1. Ler as instruções aplicáveis e o escopo já registrado no destino. Entender problema, atores, objetivos e restrições; não repetir perguntas já respondidas.
2. Se o problema ainda estiver aberto, usar um índice pequeno de perguntas diagnósticas do Triangulum para esclarecer o que afeta decisões. A descoberta e a consulta são iterativas; não esperar que todo requisito esteja pronto para consultar uma referência.
3. Registrar fatos, hipóteses, preferências e pendências. Definir processos, fluxos, módulos de negócio, regras, casos de uso, RF/RNF e RAS proporcionais ao risco.
4. Recuperar somente as fichas pertinentes de arquitetura, tecnologia e estrutura de pastas; comparar a opção simples, alternativas e seus limites.
5. Propor a Pedro as escolhas, a justificativa e as dúvidas materiais. Confirmar decisões de produto e restrições de custo, sem transformar preferência em evidência técnica.
6. Registrar no repositório consumidor o escopo, decisões, revisão do catálogo, perfil de estrutura escolhido e adaptações. A fonte do escopo concreto é o destino; o Triangulum contém referências genéricas.
7. Usar ferramentas disponíveis e autorizadas para gerar/revisar documentação, backlog, diagramas e wireframes. Dados de planejamento e arquivos gerados devem manter seus vínculos e a diferença entre planejado e implementado.
8. Quando houver lacuna ou informação instável, pesquisar a fonte adequada. Propor atualização curada da base após revisão, sem copiar dados privados ou elevar automaticamente uma solução particular a recomendação universal.

## Perguntas que orientam o escopo

- Problema e resultado: o que ocorre hoje, quem é afetado, o que deve melhorar e como reconhecer um resultado útil?
- Domínio: quais processos, estados, exceções, papéis, regras e limites entre capacidades existem?
- Dados: quais invariantes, relações, consultas, volumes conhecidos, sensibilidade, retenção e formas de concorrência importam?
- Experiência: web, mobile, desktop, CLI ou API; quais jornadas, recuperação de erros e necessidades de acessibilidade?
- Integrações e operação: dependências, falhas, trabalho em segundo plano, ambiente, responsáveis e recuperação?
- Qualidade e custo: quais condições verificáveis afetam arquitetura; o que significa custo zero, incluindo hospedagem, APIs e manutenção?
- Contexto de entrega: linguagem/framework obrigatório, legado, equipe, mudanças esperadas, autonomia e ferramentas disponíveis?

Perguntas são condicionais. Não inventar medidas ausentes nem obrigar o usuário a definir tecnologias antes de entender a necessidade. Uma hipótese reversível pode ser registrada para investigação; uma decisão material exige acordo.

## Estrutura e recuperação do conhecimento

Separar ao menos: roteiros de descoberta, fichas de arquitetura, fichas de tecnologia, perfis de pastas, organização de projeto/documentação, catálogo de ferramentas e exemplos/referências. O mesmo conteúdo tem um dono; os índices cruzam relações. IDs e metadados ajudam tanto leitura humana quanto filtros futuros.

Uma ficha de decisão terá: problema, contexto, sinais favoráveis, contraindicações, perguntas pendentes, opções, trade-offs, requisitos/RAS atendidos, evidência, custo/licença a verificar, fontes, data de revisão e itens relacionados. Generalista significa permitir adaptar o raciocínio; não significa descrever toda tecnologia nem despejar listas sem critério.

AGENTS.md global pode conter uma regra curta de consultar o Triangulum; isso não faz um repositório externo ser carregado ou atualizado sozinho. A descoberta automática segue o escopo global e o caminho do projeto ativo. O agente precisa receber uma rota acessível ao catálogo e ler as fichas relevantes. Uma skill pode carregar o roteiro sob demanda. [Instruções oficiais](https://learn.chatgpt.com/docs/agent-configuration/agents-md) e [skills](https://learn.chatgpt.com/docs/build-skills).

Proposta de orientação para revisão posterior: “Em trabalhos de desenvolvimento, use a base Triangulum acessível neste ambiente para esclarecer o escopo e comparar perfis de arquitetura, tecnologia e pastas. Leia o índice e somente os itens pertinentes. Pergunte lacunas materiais, valide decisões comigo e registre a revisão consultada no projeto destino. Respeite suas instruções locais e confira fontes oficiais quando houver custo, segurança, compatibilidade ou mudança relevante.” O [modelo portável](../../modelos/agentes/AGENTS.global.example.md) não se instala automaticamente; alterações em um computador não se propagam para outras contas ou workspaces. O procedimento de preparação está em [INICIAR-AGENTE.md](../../INICIAR-AGENTE.md).

## Qualidade dos requisitos e dos RAS

“O sistema deve fornecer acesso ao usuário” é uma formulação vaga, e não um erro causado pelo uso de “deve”. Falta esclarecer ator, recurso, ação, condições e aceite. Requisito funcional pode ser arquiteturalmente significativo; RAS não se limita a RNF e não é definido apenas pela prioridade comercial.

Exemplo ilustrativo de RF: “Um gestor vinculado ao laboratório pode aprovar pedidos dos equipamentos desse laboratório; um gestor sem esse vínculo tem a operação recusada, sem mudança do pedido.” Os vínculos e regras devem ser confirmados com o dono do projeto. A forma de autenticação não deve ser inventada por esse enunciado.

Exemplo de candidato a RAS: “Na disputa entre confirmações concorrentes de reservas sobrepostas do mesmo equipamento, no máximo uma confirmação deve persistir, inclusive com repetição da requisição.” Sua significância decorre das decisões de consistência, transação, idempotência e propriedade do dado. Outra regra de autorização pode também virar RAS quando isolamento, múltiplos tenants ou federação condicionarem a solução. Registre a justificativa arquitetural e o teste, além do requisito de origem. [Cenários de qualidade, arc42](https://docs.arc42.org/section-10/).

## Exemplos de decisões que a base deve apoiar

Cache: antes de escolher Redis, esclarecer o que é repetido, custo da leitura, atualidade exigida, compartilhamento entre instâncias, volume, segurança e falha aceitável. Comparar sem cache, memória local, cache compartilhado e cache HTTP/navegador conforme o caso. Cache de navegador não substitui automaticamente cache compartilhado do backend. Cache-aside é um padrão, não uma exigência de Redis, e não garante consistência automática com a origem. [Microsoft: cache-aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside).

Bancos: a decisão não deve ser apenas “projeto pequeno = MySQL; grande = Cassandra”. Relacionamentos, transações, consultas, escala e operação são critérios. A documentação do Cassandra descreve modelagem guiada pelas consultas; a ficha deve explicar essa diferença, as contrapartidas e quando outra opção seria mais simples. Não escolher um produto por existir no catálogo. [Modelagem no Cassandra](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html).

“Gratuito” precisa distinguir licença de software, operação local, hospedagem, serviço gerenciado e API. A base pode guardar critérios duradouros; não deve usar uma cota antiga como garantia permanente. Verificar fontes atuais antes de executar serviços. Nenhum serviço pago foi contratado ou benchmark com cobrança foi autorizado por este plano.

## Comparação de soluções

- Repositório curado com índices: melhor ponto de partida proposto; revisão por Git, diferenças auditáveis, leitura local e uso por humanos/agentes. Exige boa seleção, manutenção e recuperação de itens pertinentes.
- Repositório com skill de consulta: adiciona um roteiro reproduzível de perguntas e leitura seletiva; mantém o conteúdo como fonte e reduz repetição de instruções. É uma recomendação futura, não uma skill criada nesta entrega.
- Busca local por metadados/texto: vale quando índices e busca simples deixarem de localizar candidatos; uma CLI pode filtrar IDs e trazer referências sem um servidor.
- Busca semântica/RAG ou MCP: pode ajudar com sinônimos, relações e recuperação em acervo maior. Introduz avaliação de recuperação, indexação, atualização e eventualmente custo. Não corrige conteúdo errado; não é pré-requisito para começar.
- Interface: agrega filtros, comparação visual, edição assistida e revisão por pessoas menos confortáveis com Git. Acrescenta manutenção, autenticação/hosting se publicados e outra representação a manter coerente. Um catálogo estático pode atender parte dessa necessidade antes de criar um backend.
- Gerador de pastas: automatiza árvores aprovadas, arquivos conhecidos e validações. Deve usar preview e revisões fixadas, preservar conteúdo existente e deixar a escolha arquitetural com o processo de decisão. É uma ferramenta futura separada.

## Economia: hipótese, não garantia

A curadoria pode reduzir busca repetida, perguntas vagas e retrabalho; o ganho esperado vem de localizar critérios relevantes e acertar decisões mais cedo. Ler o catálogo inteiro, manter conteúdo duplicado ou confiar em fichas desatualizadas pode aumentar o contexto e induzir escolhas inadequadas. O repositório não treina nem muda os pesos do modelo. O consumo do Codex também depende do modelo, tarefa, contexto, raciocínio e ferramentas. [Uso oficial do Codex](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).

O piloto T09 deve comparar tarefas equivalentes com e sem base, mantendo modelo, configuração, ferramentas e critérios. Alternar ordem e repetir, considerando o efeito de cache de contexto e familiaridade. Medir qualidade das decisões aceitas, erros técnicos, retrabalho, perguntas úteis, chamadas externas, conteúdo recuperado, tempo e consumo/token quando disponível. Se a interface não expuser uma métrica, registrá-la como indisponível em vez de estimar uma economia fictícia. Não confundir redução de payload ou de buscas com redução total ponta a ponta; nenhum percentual é aceito antes do teste.

## Dependência das quatro ferramentas

Começar agora pelos catálogos, critérios, perguntas e formato comum dos fatos. Definir contratos de entrada/saída de Dodocx e Draftus em paralelo. A geração automatizada de documentação e aplicação do backlog dependem de capacidades validadas; a definição do escopo e o piloto manual não. Diagramas e wireframes têm prioridade de comunicação e revisão dos stakeholders, e podem ajudar o agente a detectar inconsistências quando comparados com o texto. [Catálogo e estado verificado](catalogo-ferramentas.md).

## Primeira entrega recomendada

Revisar dois problemas reais, escolher um conjunto inicial de perfis de pasta e construir fichas completas que ajudem a compará-los. Em paralelo, corrigir requisitos/RAS e montar o roteiro de perguntas. Expandir depois para dezenas de modelos úteis. Só após um piloto decidir se vale adicionar geração de pastas, busca semântica ou interface. O [plano por sprints](plano-modulos-sprints.md) registra as entregas e os aceites; esta é uma proposta para revisão e não a implementação de todo o catálogo.

[Versão PDF](base-referencias.pdf). Markdown é a fonte editável.
