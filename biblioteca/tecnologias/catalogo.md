# Tecnologias: catálogo inicial de decisões

Recorte pesquisado em fontes oficiais em **12/12/2026**: treze fichas. O fato documental é separado do critério de triagem proposto pelo Triangulum. Não é um ranking, lista exaustiva ou homologação para produção. Nenhum serviço foi implantado nesta pesquisa.

## Como consultar

Comece pela necessidade, compare duas opções e a possibilidade de não adicionar o componente. Leia só as fichas pertinentes. Os [metadados de navegação](indice.json) filtram IDs e categorias; não são um resolvedor automático. Os detalhes permanecem neste documento.

Para todas as fichas: custo de execução, licença da versão, hospedagem, suporte, compatibilidade e limites devem ser conferidos antes da adoção. Software e serviço gerenciado têm condições distintas. A verificação documental não garante custo zero, segurança ou desempenho no consumidor.

## Consulta rápida

- [TEC-SQLITE — SQLite](#tec-sqlite) · persistência embarcada
- [TEC-POSTGRESQL — PostgreSQL](#tec-postgresql) · persistência relacional
- [TEC-MYSQL — MySQL com InnoDB](#tec-mysql) · persistência relacional
- [TEC-CASSANDRA — Apache Cassandra](#tec-cassandra) · persistência orientada a consultas
- [TEC-MONGODB — MongoDB](#tec-mongodb) · persistência documental
- [TEC-REDIS — Redis](#tec-redis) · cache e estruturas de dados
- [TEC-RABBITMQ — RabbitMQ](#tec-rabbitmq) · mensageria
- [TEC-REACT — React](#tec-react) · interface por componentes
- [TEC-VUE — Vue](#tec-vue) · interface progressiva
- [TEC-FASTAPI — FastAPI](#tec-fastapi) · API HTTP em Python
- [TEC-DJANGO — Django](#tec-django) · aplicação web integrada em Python
- [TEC-DOCKER — Contêineres com Docker](#tec-docker) · empacotamento e execução
- [TEC-OTEL — OpenTelemetry](#tec-otel) · instrumentação e telemetria

<a id="tec-sqlite"></a>

### TEC-SQLITE — SQLite

**Categoria:** persistência embarcada. **Documentado:** Banco SQL embarcado; sua documentação distingue armazenamento local de um servidor compartilhado. [Fonte oficial](https://www.sqlite.org/whentouse.html).

**Pergunta de seleção:** Os dados pertencem a um aplicativo/dispositivo ou exigem acesso centralizado e muitas escritas concorrentes?

**Triagem proposta:** Considerar para persistência local. Não escolher somente pelo tamanho do projeto; avaliar disco, topologia e concorrência de escrita.

**Decisão e alternativas:** Distribuição do dado, backup e esquema. Comparar com PostgreSQL/MySQL quando precisar de servidor.

<a id="tec-postgresql"></a>

### TEC-POSTGRESQL — PostgreSQL

**Categoria:** persistência relacional. **Documentado:** Transações com commit e rollback agrupam alterações. [Fonte oficial](https://www.postgresql.org/docs/current/tutorial-transactions.html).

**Pergunta de seleção:** Quais invariantes precisam ser atômicas e quais operações disputam os dados?

**Triagem proposta:** Considerar relações e transações centrais ao domínio. Uma transação não resolve automaticamente toda corrida nem escolhe seu isolamento.

**Decisão e alternativas:** Propriedade dos dados, restrições, isolamento e migrações. Comparar SQLite e MySQL conforme contexto.

<a id="tec-mysql"></a>

### TEC-MYSQL — MySQL com InnoDB

**Categoria:** persistência relacional. **Documentado:** InnoDB documenta transações ACID, recuperação e mecanismos de concorrência. [Fonte oficial](https://dev.mysql.com/doc/refman/8.4/en/innodb-introduction.html).

**Pergunta de seleção:** Há compatibilidade de produto ou operação que favoreça esse motor e configuração?

**Triagem proposta:** Considerar aplicações relacionais com suporte operacional adequado. Não tratar todos os motores MySQL como equivalentes.

**Decisão e alternativas:** Motor, isolamento, esquema e operação. Comparar PostgreSQL; SQLite para armazenamento embarcado.

<a id="tec-cassandra"></a>

### TEC-CASSANDRA — Apache Cassandra

**Categoria:** persistência orientada a consultas. **Documentado:** A modelagem documentada é guiada pelas consultas e difere da modelagem relacional. [Fonte oficial](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html).

**Pergunta de seleção:** As consultas e chaves de partição são conhecidas? A distribuição pretendida justifica a modelagem e operação?

**Triagem proposta:** Investigar quando os requisitos de distribuição e acesso justificarem. Não escolher apenas porque o volume parece grande.

**Decisão e alternativas:** Particionamento, redundância e evolução das consultas. Comparar outro modelo conforme invariantes e acessos.

<a id="tec-mongodb"></a>

### TEC-MONGODB — MongoDB

**Categoria:** persistência documental. **Documentado:** A documentação orienta modelar por acesso e decidir entre documentos embutidos e referências; validação de esquema é possível. [Fonte oficial](https://www.mongodb.com/docs/manual/data-modeling/).

**Pergunta de seleção:** Que dados são lidos e alterados juntos? Que relações exigem garantias próprias?

**Triagem proposta:** Considerar agregados adequados ao modelo documental. Esquema flexível não significa ausência de modelagem ou validação.

**Decisão e alternativas:** Limites do documento, índices e evolução. Comparar modelo relacional quando suas relações/consultas forem mais adequadas.

<a id="tec-redis"></a>

### TEC-REDIS — Redis

**Categoria:** cache e estruturas de dados. **Documentado:** Documenta tipos de dados para diferentes usos, incluindo cache. [Fonte oficial](https://redis.io/docs/latest/develop/data-types/). [Fonte do padrão](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside).

**Pergunta de seleção:** Qual leitura é cara, quanto atraso é aceitável e o estado precisa ser compartilhado entre instâncias?

**Triagem proposta:** Avaliar depois de medir a necessidade. Não substituir persistência por cache sem definir durabilidade ou supor consistência automática.

**Decisão e alternativas:** Expiração, invalidação, memória e fonte de verdade. Comparar sem cache, memória local e cache HTTP conforme o requisito.

<a id="tec-rabbitmq"></a>

### TEC-RABBITMQ — RabbitMQ

**Categoria:** mensageria. **Documentado:** Quorum queues usam replicação e acordo por maioria sob condições documentadas. [Fonte oficial](https://www.rabbitmq.com/docs/quorum-queues).

**Pergunta de seleção:** O trabalho pode terminar depois? Que perda, repetição, ordem e recuperação são aceitáveis?

**Triagem proposta:** Considerar processamento assíncrono quando justificar um broker. Não presumir efeito exatamente uma vez no negócio nem tolerância a falhas em qualquer configuração.

**Decisão e alternativas:** Confirmações, idempotência, retry e operação. Comparar chamada síncrona ou fila persistida menor quando suficientes.

<a id="tec-react"></a>

### TEC-REACT — React

**Categoria:** interface por componentes. **Documentado:** O guia oficial organiza UI em componentes, estados visuais e fluxo de dados. [Fonte oficial](https://react.dev/learn/thinking-in-react).

**Pergunta de seleção:** Que interação e estado pertencem a cada parte da jornada? Quem fornece rotas e execução?

**Triagem proposta:** Considerar composição e estado explícito. Uma biblioteca de UI não define backend, renderização ou arquitetura de domínio.

**Decisão e alternativas:** Componentes e contratos da interface. Comparar Vue, HTML com interações localizadas ou framework integrado.

<a id="tec-vue"></a>

### TEC-VUE — Vue

**Categoria:** interface progressiva. **Documentado:** Documenta componentes e adoção progressiva, de HTML enriquecido a aplicações com mais infraestrutura. [Fonte oficial](https://vuejs.org/guide/introduction.html).

**Pergunta de seleção:** O caso pede interação localizada ou aplicação com rotas, dados e execução no servidor?

**Triagem proposta:** Considerar composição reativa na escala necessária. Adotar Vue não define hospedagem nem autorização de negócio.

**Decisão e alternativas:** Componentes e modo de renderização. Comparar React, HTML com interações localizadas ou framework integrado.

<a id="tec-fastapi"></a>

### TEC-FASTAPI — FastAPI

**Categoria:** API HTTP em Python. **Documentado:** Documenta contratos OpenAPI/JSON Schema e validação apoiada em tipos Python. [Fonte oficial](https://fastapi.tiangolo.com/features/).

**Pergunta de seleção:** O produto é centrado em API? Que contratos e integrações precisam ser mantidos?

**Triagem proposta:** Considerar API Python com contratos explícitos. Documentação automática não comprova autorização, testes de domínio ou persistência correta.

**Decisão e alternativas:** Schemas, validação e dependências. Comparar Django para solução integrada ou outro runtime exigido pelo contexto.

<a id="tec-django"></a>

### TEC-DJANGO — Django

**Categoria:** aplicação web integrada em Python. **Documentado:** A visão oficial inclui autenticação e administração entre os componentes do framework. [Fonte oficial](https://www.djangoproject.com/start/overview/).

**Pergunta de seleção:** Uma solução integrada atende ao domínio? Esses componentes serão úteis?

**Triagem proposta:** Comparar quando recursos integrados forem relevantes. Autenticação pronta não implementa as regras de acesso do negócio.

**Decisão e alternativas:** Aplicações, dados e integração com o framework. Comparar FastAPI ou outra composição quando apropriada.

<a id="tec-docker"></a>

### TEC-DOCKER — Contêineres com Docker

**Categoria:** empacotamento e execução. **Documentado:** A documentação apresenta contêineres como processos isolados com arquivos necessários à execução. [Fonte oficial](https://docs.docker.com/learn/content/what-is-a-container/).

**Pergunta de seleção:** Existe problema de reprodução/distribuição do ambiente? Quem operará as imagens?

**Triagem proposta:** Considerar quando o empacotamento ajudar. Contêiner não é VM nem resolve automaticamente estado e segurança.

**Decisão e alternativas:** Build, volumes, configuração e rede. Comparar execução direta com dependências fixadas; conferir termos do produto.

<a id="tec-otel"></a>

### TEC-OTEL — OpenTelemetry

**Categoria:** instrumentação e telemetria. **Documentado:** Fornece APIs, SDKs e ferramentas de telemetria; não é um backend de armazenamento/visualização. [Fonte oficial](https://opentelemetry.io/docs/what-is-opentelemetry/).

**Pergunta de seleção:** Que diagnóstico exige traces, métricas e logs correlacionados? Onde serão processados?

**Triagem proposta:** Considerar padronização de instrumentação. Não instalar sem destino, controle de volume e privacidade.

**Decisão e alternativas:** Propagação de contexto, coleta e exportação. Comparar logs estruturados e métricas menores quando suficientes.

## Relação com o Nodiagranm

O [catálogo visual inspecionado](https://github.com/PHnsilva/Nodiagramn/blob/8d9ea87a19b91ce24586d77465b5dd899e20e511/src/catalog.js), em revisão publicada de desenvolvimento, registra nomes, chaves de ícones e papéis. O Triangulum registra contexto e decisão. Não copia SVGs, cores, licenças de marcas nem a lista de chaves do renderer.

Ter ficha aqui não significa suporte a logo na ferramenta. Ter logo não recomenda uma tecnologia. Quando o catálogo em evolução tiver contrato estável, os projetos poderão vincular IDs por referência. Essa integração não foi implementada e não bloqueia consultar estas fichas. Nenhuma alteração foi feita no repositório da ferramenta.

## Limites

Outros runtimes, plataformas, autenticação, armazenamento de objetos e serviços de nuvem ficam fora desta rodada. Inclusão requer um problema de seleção e fonte adequada, não apenas popularidade. As [convenções oficiais de pastas](../../modelos/estruturas/convencoes-oficiais.md) complementam quatro contextos concretos. [PDF](catalogo.pdf).
