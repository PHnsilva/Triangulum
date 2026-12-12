# Quatro ferramentas para documentação e organização

Estas são as quatro integrações prioritárias indicadas por Pedro. O Triangulum fornece critérios e fatos genéricos para os projetos consumidores; cada ferramenta mantém código, instalação e contrato no próprio repositório. Não é necessário instalar todas para consultar a base.

## Nodiagranm — diagramas

[Repositório público](https://github.com/PHnsilva/Nodiagramn). Entrada: elementos, relações e rótulos coerentes com o escopo. Saída: PNG e fonte editável. A main consultada documenta MVP 0.1 de implantação; a instalação local documenta 0.2 com atividades/casos de uso. Essa diferença não comprova release pública da versão local. Seguir o README da revisão utilizada e inspecionar o resultado com os stakeholders.

## Draftus — GitHub Projects e issues

Repositório privado do mantenedor; nome atual confirmado na cópia local, com comandos ghpo e marcadores antigos preservados. A main remota ainda apresenta um README mínimo sob o nome anterior. A cópia local documenta MVP, integração e medições com resultados variáveis; isso não comprova prontidão de distribuição nem economia universal. Entrada: escopo e entregas acordadas, vínculos e alvo autorizado. Saída: plano/preview e alterações autorizadas no backlog. O [exemplo público do Triangulum](exemplo-organizador.md) contém dados, não o código privado da ferramenta.

## Dodocx — documentação

Repositório privado; o README remoto ainda usa docuforma, enquanto a cópia local usa Dodocx e a declara em desenvolvimento para documentação Markdown, DOCX, PDF, HTML e outros formatos. Entrada desejada: fatos, requisitos e decisões confirmados; saída desejada: documentos editáveis e exportações consistentes. Esses são os objetivos do contrato; geração, revisão e preservação de IDs precisam de validação funcional antes de integrar.

## Prototypa — protótipos e wireframes

Repositório privado localizado, sem implementação confirmada pela consulta. Existe uma cópia local tramaframe cujo README descreve requisitos/fluxos para wireframes, mas não foi confirmada sua correspondência com Prototypa. Não tratar os nomes como equivalentes sem decisão de Pedro. Entrada desejada: jornadas, estados, fluxos e restrições; saída desejada: wireframes e fonte revisável. O contrato e a prontidão permanecem pendentes.

## Contrato comum a validar

- Revisão e capacidade disponível; licença, instalação e acesso, sem divulgar código ou credenciais privadas.
- IDs estáveis para escopo, regras, UC, RF/RNF/RAS, decisões, entregas e evidências; cada artefato deve apontar ao fato de origem.
- Separar dados aceitos, hipóteses e alterações propostas; preview antes de escritas externas quando pertinente.
- Custo de software, execução local, hospedagem e APIs verificado no momento do uso; metadados antigos não garantem custo zero.
- Resultado reproduzível, limites, falhas e percurso manual equivalente quando a tool estiver indisponível.

As demais ferramentas e produtos citados anteriormente deixam de compor o núcleo desta proposta. Poderão ser referências opcionais se resolverem um caso concreto; não são dependências da base. O planejamento detalhado está nas sprints T05/T06 e a evidência de benefício será avaliada em T09.
