# 🔥 Manifesto hotmart-cli

## A era dos agentes de IA está aqui. E a Hotmart ficou para trás.

---

## I. O vazio

Existe um buraco no ecossistema de tecnologia brasileiro.

A Hotmart é, sem exagero, uma das empresas mais importantes do Brasil digital. Criou uma economia inteira. Deu ferramentas para 300.000 pessoas ganharem a vida vendendo conhecimento. Movimentou US$10 bilhões.

Mas pergunte a qualquer desenvolvedor: **"como eu integro com a Hotmart programaticamente?"**

O silêncio é ensurdecedor.

A API oficial é limitada. Não há SDK em nenhuma linguagem. Não há CLI. O Hotmart Send — a ferramenta de email marketing usada por milhares de produtores — **não tem API pública**. Para fazer qualquer coisa minimamente avançada, você precisa abrir o navegador, logar na plataforma, e clicar. Manualmente. Em 2026.

Enquanto isso:

- A **Stripe** tem 500+ ferramentas open source, CLIs, SDKs em 7 linguagens
- O **Shopify** tem um ecossistema de developer tooling que gera bilhões
- Até a **Gumroad**, uma fração do tamanho da Hotmart, tem CLI e API completa
- O **Notion** teve APIs não-oficiais antes da oficial porque a comunidade não esperou
- O **WhatsApp** ganhou o `whatsapp-web.js` porque desenvolvedores precisavam de automação

A comunidade **sempre** preenche os vazios. Sempre.

---

## II. A revolução dos agentes

Estamos vivendo a maior transformação na forma como software é construído e usado desde a internet.

**Agentes de IA** não são mais ficção científica. São ferramentas de trabalho. Claude Code, Gemini CLI, Cursor, Windsurf — milhões de desenvolvedores já usam agentes para escrever código, gerenciar projetos, automatizar tarefas.

E esses agentes precisam de **tools**. Precisam de **APIs**. Precisam de **MCP Servers**.

Já existem 17.000+ MCP Servers no ecossistema. Stripe tem. GitHub tem. Notion tem. Linear tem. Supabase tem. Vercel tem.

**Hotmart não tem.**

Isso significa que nenhum agente de IA no mundo consegue:
- Listar seus produtos na Hotmart
- Verificar suas vendas
- Criar uma campanha de email
- Configurar um webhook
- Gerenciar assinantes

300.000 profissionais que trabalham com Hotmart estão **excluídos** da revolução dos agentes de IA.

Até agora.

---

## III. Se a Hotmart não constrói, a comunidade constrói

Este não é um projeto contra a Hotmart. É um projeto **a favor** dos 300.000 produtores, afiliados e desenvolvedores que merecem ferramentas melhores.

Nós não precisamos de permissão. A API oficial existe (mesmo limitada) — vamos usá-la. Os endpoints internos existem (mesmo não documentados) — vamos mapeá-los. As funcionalidades que faltam existem em algum lugar do código do Hotmart Send — vamos encontrá-las.

**Toda plataforma que não oferece API será reverse-engineered.** Não é questão de "se". É questão de "quando". E "quando" é agora.

Precedentes não faltam:

- **whatsapp-web.js** — 16K+ stars. O WhatsApp não oferecia API para business pequenos. A comunidade construiu.
- **notion-py** — A API não-oficial do Notion existiu anos antes da oficial, e foi o que pressionou a empresa a criar uma.
- **instagram-private-api** — Quando a Meta não deu acesso, developers construíram o próprio.
- **spotify-web-api-ts-sdk** — A comunidade construiu SDKs melhores que os oficiais.

O padrão é claro: **a comunidade sempre chega primeiro**. E quando chega, a empresa oficial é forçada a melhorar.

---

## IV. Desenvolvedores brasileiros merecem ferramentas de primeiro mundo

Existe um viés silencioso no mundo open source: as melhores ferramentas são construídas para plataformas americanas, por desenvolvedores americanos, em inglês.

Nada contra. Mas a consequência é que plataformas brasileiras — usadas por milhões — ficam sem tooling. Sem automação. Sem integração com o ecossistema moderno.

Isso acaba aqui.

O `hotmart-cli` é:
- **Português primeiro** — Docs, mensagens, exemplos em PT-BR
- **Construído por brasileiros** — Com conhecimento profundo do ecossistema Hotmart
- **Feito com IA** — Usando Claude Code, provando que devs brasileiros estão na fronteira da inovação
- **Open source desde o dia zero** — Porque o ecossistema inteiro se beneficia

Não é caridade. É estratégia. Quem constrói o tooling, define o padrão. E nós vamos definir o padrão para Hotmart.

---

## V. O que estamos construindo

Não é "mais um wrapper de API".

É um **ecossistema completo**:

1. **SDK TypeScript** — A base. Tipado, testado, documentado. Cada endpoint da Hotmart mapeado.

2. **CLI** — Para o terminal. `hotmart products list`, `hotmart sales report`, `hotmart send campaign create`. Simples, poderoso, com autocomplete.

3. **MCP Server** — Para agentes de IA. Claude Code, Gemini CLI, Cursor — todos conseguem gerenciar sua Hotmart via linguagem natural.

4. **Reverse-engineered modules** — Hotmart Send e Pages. Os endpoints que a Hotmart não documenta, mas que existem. Mapeados, tipados, testáveis.

E tudo isso **open source, MIT license**, para que qualquer pessoa possa usar, modificar e contribuir.

---

## VI. O chamado

Se você é:

- **Produtor Hotmart** frustrado com a falta de automação
- **Desenvolvedor** que quer contribuir para o open source brasileiro
- **Afiliado** que quer escalar suas operações
- **Agência** que gerencia múltiplos produtores manualmente
- **Entusiasta de IA** que quer ver MCP Servers para plataformas brasileiras
- **Curioso** que simplesmente acha que isso deveria existir

**Este projeto é seu.**

Não precisa ser expert. Não precisa saber tudo sobre APIs. Não precisa ter anos de experiência.

Precisa ter vontade de construir. O resto a gente aprende junto.

---

## VII. A visão

Daqui a 6 meses, queremos que:

- Qualquer produtor Hotmart possa digitar `hotmart sales report` no terminal e ver suas vendas
- Qualquer desenvolvedor possa integrar Hotmart em seus sistemas com `npm install hotmart-sdk`
- Qualquer agente de IA possa gerenciar uma conta Hotmart via MCP
- A Hotmart olhe para este projeto e pense: *"precisamos melhorar nossa API oficial"*

**Essa é a visão. E começa hoje.**

---

<div align="center">

### Junte-se ao movimento.

⭐ **[Dê uma star](https://github.com/murilloimparavel/hotmart-cli)** | 🍴 **[Fork o projeto](https://github.com/murilloimparavel/hotmart-cli/fork)** | 💬 **[Abra uma issue](https://github.com/murilloimparavel/hotmart-cli/issues)**

*"O melhor momento para plantar uma árvore foi 20 anos atrás. O segundo melhor momento é agora."*

</div>
