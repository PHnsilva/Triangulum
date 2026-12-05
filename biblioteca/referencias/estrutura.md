# Organização do acervo

A raiz tem quatro pastas: `.github/`, `biblioteca/`, `modelos/` e `tools/`. A divisão acompanha o que a pessoa quer fazer: consultar, adaptar ou executar. A configuração do GitHub mantém seu caminho convencional.

| Caminho | Responsabilidade |
| --- | --- |
| [biblioteca/guias/](../guias/README.md) | Início de projeto, acompanhamento e manutenção |
| [biblioteca/arquitetura/](../arquitetura/README.md) | Opções e decisões de arquitetura |
| [biblioteca/diagramas/](../diagramas/README.md) | Catálogo e orientações de modelagem |
| [biblioteca/referencias/](README.md) | Fontes externas, livros e catálogo bibliográfico |
| [biblioteca/resenhas/](../resenhas/README.md) | Textos autorais, PDFs e suas referências |
| [modelos/estruturas/](../../modelos/estruturas/README.md) | Estruturas de código e documentação para comparar |
| [modelos/documentacao/](../../modelos/documentacao/projeto/README.md) | Moldes preenchíveis |
| [modelos/exemplos/](../../modelos/exemplos/README.md) | Casos fictícios preenchidos, código e testes |
| [tools/](../../tools/README.md) | Ferramentas e seus contratos de execução |
| [.github/](../../.github/) | Templates de issue e workflows exigidos pelo GitHub |

## Navegação e crescimento

Cada prateleira tem índice próprio. Um documento tem uma fonte principal; outros índices apontam para ela. Diagramas específicos de um exemplo permanecem junto dele, enquanto o catálogo ensina a escolher e localizar representações.

O README principal apresenta o acervo e os caminhos de consulta. AGENTS orienta a seleção por pessoas e assistentes de IA. Contribuição e licença ficam visíveis na raiz.

Novos relatórios da automação bibliográfica são produzidos em `biblioteca/relatorios/diarios/`, para que a execução não abra uma quinta pasta na raiz. Saídas de exportação são artefatos locais e não precisam ser versionadas.

## Migração de caminhos

| Antes | Agora |
| --- | --- |
| `arquitetura/`, `diagramas/`, `docs/` | `biblioteca/arquitetura/`, `biblioteca/diagramas/`, `biblioteca/guias/` |
| `referencias/`, `resenhas/` | `biblioteca/referencias/`, `biblioteca/resenhas/` |
| `exemplos/` | `modelos/exemplos/` |
| `templates/` | `modelos/documentacao/` |
| `REFERENCIAS.md` | `biblioteca/resenhas/REFERENCIAS.md` |

Links internos, comandos, paths de CI e localização do catálogo acompanham a migração. Links externos antigos para caminhos em `main` precisam adotar os novos caminhos; URLs de uma revisão antiga continuam acessíveis pelo SHA daquela revisão.

## Critérios e pesquisa

Veja a [comparação de fontes primárias e vídeos](../../modelos/estruturas/fontes.md). A organização editorial da Base não é uma arquitetura de aplicação. Os [nove modelos de código](../../modelos/estruturas/README.md) e as [quatro opções documentais](../../modelos/estruturas/documentacao/README.md) mostram alternativas para projetos de destino.
