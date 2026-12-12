# Estruturas apoiadas em convenções oficiais

Quatro perfis com documentação dos mantenedores conferida em **12/12/2026**. Árvores são resumos autorais adaptáveis, não cópia completa de geradores ou projetos executáveis prontos. A verificação foi documental: caminhos, responsabilidades e exemplos oficiais consultados; não foram instaladas quatro stacks nem executados seus builds.

## O que é menos dependente de gosto

Pontos de entrada e nomes interpretados pela ferramenta são verificáveis. A divisão de domínio depende de escopo e arquitetura. Fonte oficial não torna uma árvore universal ou imutável. Preserve o contrato do framework; compare capacidade, processo, fatia ou camada dentro das áreas livres.

O limite editorial da raiz do Triangulum não deve apagar convenções do consumidor. Não renomeie testes ou esconda configurações obrigatórias por estética.

### EST-NEXT-APP — Next.js — App Router

**Aplicação:** Aplicação que já escolheu App Router; não é recomendação de adotá-lo em todo frontend.

page e layout têm papéis no roteamento; segmentos de pasta participam das URLs. A documentação deixa aberta a organização do restante. [Documentação oficial](https://nextjs.org/docs/app/getting-started/project-structure). [Exemplo do mantenedor](https://github.com/vercel/next.js/tree/canary/examples/hello-world).

```text
package.json
next.config.ts
tsconfig.json
app/
  layout.tsx
  page.tsx
```

**Adaptação:** TypeScript é uma variante. O exemplo consultado usa app/ na raiz. Agrupamentos de domínio são escolhas do consumidor, não imposições do framework.

**Verificar no projeto:** Conferir layout raiz e rotas expostas. A pasta de uma rota não implementa autorização.

### EST-SVELTEKIT — SvelteKit 3 — rotas e módulos

**Aplicação:** Aplicação que escolheu SvelteKit; preservar as convenções da versão antes de preferências genéricas.

src/routes e src/app.html são centrais; diretórios server têm restrição de importação no cliente. Outras partes são opcionais. [Documentação oficial](https://svelte.dev/docs/kit/project-structure). [Exemplo do mantenedor](https://github.com/sveltejs/kit/tree/main/playgrounds/basic).

```text
package.json
vite.config.js
src/
  app.html
  routes/
    +page.svelte
  lib/
static/
```

**Adaptação:** Criar só as pastas necessárias. SvelteKit 3 configura o plugin em Vite; não copiar svelte.config.js de exemplos antigos. [Contrato de configuração](https://svelte.dev/docs/kit/@sveltejs-kit-vite).

**Verificar no projeto:** Conferir versão, rotas e fronteira servidor/cliente no scaffold. A divisão de lib/ depende do domínio; não colocar segredos em módulos compartilhados.

### EST-PYPA-SRC — Python — src layout

**Aplicação:** Pacote Python em que separar código importável da raiz ajuda a validar o que será instalado.

src separa código importável e reduz dependência acidental da cópia na raiz. O fluxo exige instalação; comparar modo editável e distribuição. [Documentação oficial](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/). [Exemplo do mantenedor](https://github.com/pypa/sampleproject/tree/main/src).

```text
pyproject.toml
README.md
src/
  meu_pacote/
    __init__.py
tests/
  test_exemplo.py
```

**Adaptação:** Nomes do pacote e teste são ilustrativos; tests/ é escolha de validação. Metadados e build backend precisam ser definidos no consumidor.

**Verificar no projeto:** Testar a distribuição instalada em ambiente isolado; não corrigir empacotamento inserindo sys.path automaticamente.

### EST-CARGO — Rust/Cargo — pacote

**Aplicação:** Pacote gerenciado pelo Cargo, com pontos de entrada reconhecidos pela ferramenta.

Cargo reconhece alvos por convenção. Binário e biblioteca podem coexistir; isso não impõe camadas de negócio. [Documentação oficial](https://doc.rust-lang.org/cargo/guide/project-layout.html). [Exemplo do mantenedor](https://doc.rust-lang.org/cargo/guide/creating-a-new-project.html).

```text
Cargo.toml
src/
  main.rs     # binario, se houver
  lib.rs      # biblioteca, se houver
tests/        # integracao, se necessaria
examples/     # opcionais
benches/      # opcionais
```

**Adaptação:** Criar só os alvos utilizados. Workspace, número de crates e limites de domínio são outras decisões.

**Verificar no projeto:** Conferir alvos e executar testes pertinentes. benches/ vazio não demonstra benchmark.

## Como escolher

1. Definir finalidade, restrições e arquitetura; não adotar uma stack só por existir uma árvore pronta.
2. Preservar os pontos de entrada e limitações da linguagem/framework escolhido.
3. Nas partes livres, comparar os [modelos por contexto](README.md) e registrar escolhas autorais.
4. Antes de migrar, verificar imports, configurações, CI e comandos; avaliar uma mudança real, não só aparência.

Esses perfis não somam quatro novas arquiteturas às nove propostas anteriores. São outra dimensão: contratos de ferramentas. Dezenas de variantes de domínio e orientação por processos continuam planejadas, sem homologação nesta rodada. [PDF](convencoes-oficiais.pdf).
