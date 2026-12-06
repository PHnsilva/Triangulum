# Exemplo declarativo de organização

A configuração em [organizer.json](../tools/github-project/organizer.json) descreve as 12 issues didáticas de reservas no Project 13. Usa tipos nativos, prioridade, tamanho, funcionalidade, quatro sprints semanais, peso, datas e dependências. As datas são ilustrativas e permanecem iguais às do caso existente; não representam um novo compromisso de entrega.

As seis views existentes foram preservadas: Kanban por sprints, Sprints e carga, Por funcionalidade, Roadmap, Dependências e Evolução do acervo. Na interface foi conferido que o Roadmap usa Início planejado e Entrega planejada. Milestones e limites de WIP existentes são preservados; esta versão do organizador não os configura.

Em 06/12/2026, a adoção autorizada acrescentou apenas um comentário HTML de identificação a cada descrição. Título e texto original, estado, milestone, campos, itens, views e visibilidade foram comparados antes/depois e preservados. A segunda aplicação executou zero mutações. Os quatro itens descartáveis do teste anterior foram removidos; não integram o exemplo.

## Uso com o organizador local

A ferramenta gh-project-organizer ainda está em desenvolvimento privado, sem pacote público. Este arquivo é uma configuração revisável, não uma promessa de disponibilidade pública. O caminho anterior documentado em tools/github-project/README.md continua válido.

Quando houver uma cópia autorizada da ferramenta, use Node.js >=24 e o GitHub CLI autenticado na conta PHnsilva com acesso ao Project. Não coloque tokens na configuração.

```powershell
node CAMINHO/gh-project-organizer/bin/ghpo.js organize tools/github-project/organizer.json --account PHnsilva
```

O comando consulta diferenças. Acrescente --yes apenas para aplicar operações autorizadas. O journal é local e deve ser preservado. As issues deste exemplo já foram adotadas; não é necessário adotar novamente. Em outra cópia, nunca reaproveite números e alvo sem revisá-los. A adoção inicial exige --adopt-existing e preserveContent: true, além do número explícito de cada issue.

Este repositório é público; o Project mantém sua visibilidade anterior. A configuração não altera permissões, não faz merge e não publica a ferramenta. A meta de redução de pelo menos 50% dos tokens do agente ainda está em validação e não é um resultado deste teste funcional.

Relacionada à issue #36. Pedro é o único revisor e aprovador.
