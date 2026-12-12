# Preparar agentes em outro ambiente

Este guia permite pedir a um agente que consulte o Triangulum e prepare um novo computador, conta ou workspace com um procedimento comum. A entrada é [INICIAR-AGENTE.md](../../INICIAR-AGENTE.md). A configuração exata do perfil será refinada com o mantenedor; este é um contrato inicial de preparação e diagnóstico.

![Fluxo proposto de preparação de um novo agente](../diagramas/configuracao-agentes.png)

[Entrada editável do Nodiagranm](../diagramas/configuracao-agentes.json). A intervenção é solicitada quando necessária; nenhuma autenticação é herdada da imagem.

## O que pode ser reutilizado

Reutilizar instruções genéricas, roteiro de perguntas, catálogo, critérios de decisão, contratos de ferramentas e procedimento de validação. Adaptar caminhos, sistema operacional, conta, organização, workspace, ferramentas e versões. O [modelo global](../../modelos/agentes/AGENTS.global.example.md) e o [perfil de capacidades](../../modelos/agentes/perfil.example.json) são exemplos para o agente adaptar com autorização; o JSON não é um instalador nem formato nativo de configuração do Codex.

Não copiar tokens, arquivos de autenticação, cofres, variáveis secretas, dados de outro workspace ou permissões de uma conta. Reproduzir um fluxo não significa reproduzir credenciais ou conceder acesso automaticamente.

## Descobrir antes de instalar

O agente deve identificar produto e superfície, sistema operacional, instruções aplicáveis, conta/workspace e alvo. Conferir o que os conectores já conseguem fazer antes de instalar uma CLI. Se uma ferramenta for necessária, verificar comando e caminho; PATH incompleto não significa ausência da instalação.

A configuração global de um Codex local vale no perfil onde foi instalada. A descoberta de AGENTS.md segue escopo global e o caminho do projeto ativo; ler uma URL não instala suas instruções no perfil. A base deve fornecer uma rota curta, e o agente precisa registrar quais alterações de configuração foram realmente aplicadas. [Documentação oficial](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

Uma skill é uma possível forma de distribuir o procedimento de consulta sob demanda. Isso é diferente de instalar um conector ou autenticar um serviço. Começar com uma instrução global curta e fichas seletivas; não carregar o catálogo inteiro em cada tarefa. [Skills oficiais](https://learn.chatgpt.com/docs/build-skills).

## Codex local e Codex Cloud

No computador local, verificar executáveis, dependências, caminhos e armazenamento seguro da própria conta. Não transportar caminhos pessoais do computador de origem. Quando o PATH do usuário mudar, processos antigos podem precisar ser reabertos; usar o caminho validado é uma alternativa explícita.

No Codex Cloud, preparar um ambiente com acesso aos repositórios e dependências necessários. As configurações de rede, ferramentas e segredos pertencem à conta/workspace e podem ter restrições administrativas. Um ambiente preparado pode ser publicado para reutilização quando houver autorização, mas isso não é feito por este guia. Novas tarefas e tarefas já iniciadas podem conservar estados diferentes; conferir os acessos na tarefa que irá executar o trabalho. [Ambientes Cloud oficiais](https://learn.chatgpt.com/docs/environments/cloud-environments).

Outra conta ou workspace precisa autenticar-se com sua própria identidade e permissões. Um setup compartilhado não concede acesso aos dados pessoais de outra pessoa. Nunca considerar que a conta PHnsilva é a conta correta em todos os ambientes.

## GitHub: três acessos que precisam ser distinguidos

- Git: transporte para clone, fetch e push; verificar identidade de commit e leitura do repositório de destino. Preservar gerenciadores de credenciais válidos.
- Conector GitHub: ferramentas disponíveis nesta sessão, sua conta e ações suportadas. Nem todo conector expõe Projects ou administração.
- GitHub CLI: instalação, PATH e autenticação próprios. Consultar o manual da versão instalada; preferir login no navegador e cofre seguro quando uma autenticação for necessária.

Exemplos de diagnóstico sem escrita:

    gh --version
    gh auth status --hostname github.com
    gh api user --jq .login
    gh repo view DONO/REPO --json nameWithOwner,viewerPermission

Não usar opções que mostrem o token. Para Projects, conferir apenas quando necessário:

    gh project view NUMERO --owner DONO --format json

Esse comando pode retornar conteúdo do quadro; apresente só o que for necessário e preserve sua visibilidade. Uma leitura bem-sucedida não comprova toda ação de escrita possível. Um teste de escrita só deve usar recurso e ação autorizados.

Se for necessário autenticar ou ampliar um acesso, explicar por que o acesso existente não basta e pedir a etapa mínima. Diferenciar OAuth/PAT, permissões por repositório, organizações/SSO e políticas do ambiente. Não prescrever token com todos os escopos nem apagar uma autenticação válida para tentar resolver uma falha de PATH. [Login](https://cli.github.com/manual/gh_auth_login) e [diagnóstico](https://cli.github.com/manual/gh_auth_status) oficiais.

## Como pedir intervenção

Um pedido útil contém ferramenta e fonte oficial, ação, alvo, evidência do bloqueio, permissão mínima, custo e passo que o responsável deve executar. Exemplo:

> Preciso consultar os campos do Project indicado para preparar o preview. O login atual consegue ler o repositório, mas a consulta ao quadro foi recusada. É necessário autorizar esse acesso na identidade correta. A leitura não cria nem altera cartões; vou revalidar depois da autorização.

Se um mecanismo de aprovação da sessão ou do workspace rejeitar a ação, respeitar o controle e explicar o motivo disponível. Configurar AGENTS.md para pedir intervenção não concede permissão ao sistema e não altera a política efetiva. Não desativar aprovações, compartilhar tokens ou trocar para um canal sem autorização para contornar a restrição.

Não pedir de novo um acesso que já esteja concedido e suficiente. Se houver uma alternativa autorizada e equivalente, explicitar a escolha. Se o usuário exigiu uma ferramenta ou ela é necessária à fidelidade da entrega, pedir acesso antes de substituir silenciosamente.

## Sessões e recursos ocupados

Usar a mesma CLI não implica compartilhar o mesmo processo. Consultas GitHub independentes podem rodar em terminais próprios. Trabalho de código pode usar branch/worktree próprios; isso não elimina conflitos ao editar o mesmo recurso remoto.

Esperar apenas quando existir dependência real, autenticação interativa já em andamento, limite do serviço ou lock identificado. Não encerrar sessões alheias, apagar locks ou sobrescrever credenciais para liberar uso. Quando a concorrência envolver navegador, app, ambiente compartilhado ou mutação do mesmo recurso, coordenar o acesso explicitamente.

## Validação e relatório de preparação

- Listar versão instalada, origem verificada, comandos localizados e dependências necessárias à tarefa.
- Identificar conta/workspace e alvo confirmado; distinguir instalado, autenticado, autorizado e validado por ação.
- Relatar capacidades de Nodiagranm, Draftus, Dodocx e Prototypa conforme as revisões disponíveis, sem confundir nome no catálogo com instalação funcional.
- Registrar o que foi modificado, o que depende de autenticação/intervenção e o que exige nova sessão.
- Confirmar que segredos e dados privados não entraram no repositório público; registrar apenas evidências técnicas úteis.

Critério de aceite: em um ambiente limpo, outro agente consegue seguir a entrada, diagnosticar suas capacidades, aplicar a preparação autorizada e formular pedidos precisos para o que faltar, sem depender de instruções ocultas de um computador específico. Esse teste de portabilidade ainda é planejado; o sucesso em um único computador não o comprova.

[PDF](configurar-agentes.pdf) · [Escopo da base](base-referencias.md) · [Quatro ferramentas](catalogo-ferramentas.md)
