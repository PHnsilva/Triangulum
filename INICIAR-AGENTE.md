# Configurar um agente usando o Triangulum

Entrada para Codex local, Codex Cloud ou outro agente em computador, conta ou workspace novo. Leia este arquivo e o [roteiro de configuração](biblioteca/guias/configurar-agentes.md).

O Triangulum oferece referências e um procedimento de preparação; não concede credenciais nem substitui as políticas do ambiente. A configuração exata do perfil ainda será refinada com o mantenedor.

1. Identifique o produto/superfície, sistema operacional, conta, workspace e repositório de destino. Confirme quais ferramentas, conectores e mecanismos de aprovação este ambiente oferece.
2. Leia as instruções do destino e o escopo disponível. Use a [base de referência](biblioteca/guias/base-referencias.md) e o [catálogo de pastas](modelos/estruturas/README.md) seletivamente. Pergunte lacunas que mudam uma decisão.
3. Compare o [modelo de orientação global](modelos/agentes/AGENTS.global.example.md) e o [perfil de capacidades](modelos/agentes/perfil.example.json) com o ambiente real. Eles são exemplos para adaptação, não configuração já aplicada.
4. Prepare dependências gratuitas e reversíveis autorizadas. Verifique fonte oficial, licença, versão e integridade. Se precisar de intervenção, explique ação, alvo, acesso mínimo e custo antes de pedir.
5. Verifique separadamente Git, conector GitHub e GitHub CLI quando necessários. Autenticação válida em um deles não prova acesso nos demais. Teste a conta e uma leitura do alvo; para Projects, confira a capacidade correspondente.
6. Para cada uma das quatro ferramentas, registre: disponível e validada; instalada mas não validada; precisa de acesso; em desenvolvimento; ou não necessária à tarefa. Não invente instalação nem copie código privado para este repositório.
7. Não aguarde outra sessão por usar a mesma CLI. Execute trabalho independente em processo e checkout próprios; coordene alterações no mesmo recurso. Peça intervenção diante de um lock, conta ou aprovação realmente bloqueante.
8. Apresente o relatório: ações executadas, leituras validadas, configurações aplicadas, passos manuais restantes e como revalidar em outra sessão. Registre decisões técnicas no destino.

No novo ambiente, uma solicitação inicial pode ser:

> Consulte PHnsilva/Triangulum, leia INICIAR-AGENTE.md e prepare este ambiente para o repositório que indiquei. Verifique a conta e as capacidades reais, execute a preparação autorizada e peça apenas os acessos ou decisões que faltarem, explicando o motivo. Não copie credenciais nem altere políticas de segurança.

[Guia completo e limites](biblioteca/guias/configurar-agentes.md) · [PDF](biblioteca/guias/configurar-agentes.pdf)
