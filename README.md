<!--
  hotmart-cli — A revolução começa aqui.
-->

<div align="center">

<!-- Logo placeholder -->
<h1>🔥 hotmart-cli</h1>

<h3>A primeira CLI + MCP Server completa para Hotmart</h3>

<p><strong>Gerencie produtos, vendas, email marketing, afiliados e mais — direto do terminal, com IA.</strong></p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-blue.svg)](https://modelcontextprotocol.io)
[![Made with Claude Code](https://img.shields.io/badge/Made%20with-Claude%20Code-blueviolet.svg)](https://claude.ai/code)

---

</div>

## **35 milhões de usuários. US$10 bilhões em vendas. Zero ferramentas para desenvolvedores.**

---

## O Problema

A **Hotmart** é a maior plataforma de produtos digitais da América Latina:

- 🌍 **580.000+ produtos** vendidos em **188 países**
- 💼 **300.000+ empregos** gerados no ecossistema
- 💰 **US$10 bilhões** em vendas acumuladas
- 👥 **35 milhões** de usuários registrados

E o ecossistema de developer tooling? **Inexistente.**

- A melhor ferramenta open source tem **8 stars**
- **Não existe CLI** para gerenciar produtos, vendas ou afiliados
- **Não existe MCP Server** funcional para agentes de IA
- **Não existem SDKs** decentes em nenhuma linguagem
- O **Hotmart Send** (email marketing) **não tem sequer API pública**
- Produtores, afiliados e agências fazem **tudo manualmente na UI**

Enquanto Stripe tem 500+ ferramentas, Shopify tem ecossistema completo, e até plataformas menores como Gumroad têm CLIs... **a Hotmart tem zero.**

---

## O Movimento

> **Estamos construindo o que a Hotmart deveria ter construído.**
>
> Uma CLI completa, um MCP Server universal, e um SDK moderno — tudo open source, em português primeiro, feito com IA.
>
> **Se a Hotmart não constrói, a comunidade constrói.**

---

## O que estamos construindo

| Módulo | Descrição | Status |
|--------|-----------|--------|
| 🔑 **Auth** | OAuth2 + gerenciamento de sessão | 🔜 Planejado |
| 📦 **Products** | CRUD de produtos e ofertas | 🔜 Planejado |
| 💰 **Sales** | Relatórios, reembolsos, comissões | 🔜 Planejado |
| 🔄 **Subscriptions** | Assinantes, cancelamentos, billing | 🔜 Planejado |
| 👥 **Members** | Área de membros, progresso de alunos | 🔜 Planejado |
| 🤝 **Affiliates** | Hotlinks, afiliados, comissões | 🔜 Planejado |
| 🔔 **Webhooks** | Configurar, listar, testar webhooks | 🔜 Planejado |
| 📧 **Send** | Campanhas, contatos, templates, automações | ⚡ Reverse-engineered |
| 📄 **Pages** | Landing pages | ⚡ Reverse-engineered |
| 🤖 **MCP Server** | Tudo acima como tools para Claude Code, Gemini CLI, Cursor | 🔜 Planejado |

> ⚡ = Funcionalidade obtida via engenharia reversa (endpoints sem API pública oficial)

---

## Exemplos de uso

### CLI

```bash
# Autenticar
hotmart auth login

# Listar seus produtos
hotmart products list

# Ver detalhes de um produto
hotmart products get --id 123456 --format json

# Ver vendas do mês
hotmart sales report --period month --format table

# Exportar vendas para CSV
hotmart sales export --from 2026-01-01 --to 2026-03-31 --output vendas-q1.csv

# Criar campanha de email (Hotmart Send)
hotmart send campaign create \
  --subject "Lançamento!" \
  --template welcome.html \
  --list "Compradores"

# Ver métricas de email
hotmart send analytics --campaign "Lançamento!" --format table

# Configurar webhook
hotmart webhooks create \
  --event PURCHASE_APPROVED \
  --url https://myapp.com/hook

# Listar afiliados de um produto
hotmart affiliates list --product 123456

# Ver assinantes ativos
hotmart subscriptions list --status active --format table
```

### MCP Server — IA no controle

Adicione ao seu `claude_desktop_config.json`, `.claude.json` ou equivalente:

```json
{
  "mcpServers": {
    "hotmart": {
      "command": "npx",
      "args": ["hotmart-mcp-server"],
      "env": {
        "HOTMART_CLIENT_ID": "seu-client-id",
        "HOTMART_CLIENT_SECRET": "seu-client-secret"
      }
    }
  }
}
```

Depois, basta pedir ao Claude Code, Gemini CLI ou Cursor:

- *"Liste minhas vendas de hoje"*
- *"Crie uma campanha de email para os compradores do curso X"*
- *"Quantos reembolsos tive este mês?"*
- *"Configure um webhook para compras aprovadas"*
- *"Exporte todos os afiliados do meu produto principal"*

O agente de IA usa as tools do MCP Server automaticamente. **Sem código, sem UI, sem fricção.**

---

## Por que agora?

A revolução das AI CLIs está acontecendo **agora mesmo**:

- **Claude Code** tem $2.5B de revenue, 58% dos devs já usam
- **Gemini CLI** tem 98K+ stars no GitHub
- **17.000+ MCP Servers** já existem
- Toda plataforma que não oferece API será **reverse-engineered**
- **Quem construir tooling para Hotmart primeiro, captura o mercado inteiro**

A janela está aberta. E nós vamos passar por ela.

---

## Por que open source?

Porque **300.000 pessoas** trabalham com Hotmart no Brasil.

Porque produtores merecem ferramentas melhores do que planilhas e cliques manuais.

Porque a comunidade dev brasileira é **capaz de construir o que falta**.

Porque não precisamos esperar a Hotmart decidir priorizar developers. **Nós somos os developers.**

> Leia o [Manifesto completo](MANIFESTO.md) para entender a visão.

---

## Roadmap

Veja o [ROADMAP.md](ROADMAP.md) detalhado com todas as fases:

- **Fase 0** — Fundação (estrutura, auth, CI/CD)
- **Fase 1** — API Oficial (products, sales, subscriptions, webhooks)
- **Fase 2** — Reverse Engineering (Send, Pages)
- **Fase 3** — CLI completa
- **Fase 4** — MCP Server
- **Fase 5** — Comunidade (docs, vídeos, integrações)

---

## Arquitetura

```
hotmart-cli/
├── packages/
│   ├── sdk/          # Core SDK (TypeScript)
│   ├── cli/          # CLI tool
│   └── mcp-server/   # MCP Server
├── docs/
│   ├── ARCHITECTURE.md
│   ├── api-reference/
│   └── guides/
└── examples/
```

Tech stack: **TypeScript**, **Node.js 20+**, **Commander.js**, **@modelcontextprotocol/sdk**, **Vitest**

> Detalhes completos em [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## Como contribuir

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) para começar.

**Não precisa ser expert.** Se você usa Hotmart, já sabe mais sobre o problema do que a maioria. Toda contribuição conta — código, docs, testes, ideias, reportar bugs.

### Áreas que mais precisam de ajuda:

- 🔍 **Reverse engineering** — Mapear endpoints internos do Hotmart Send e Pages
- 🧪 **Testes** — Testar com contas reais de produtor/afiliado
- 📝 **Documentação** — Melhorar docs, criar guias, gravar vídeos
- 🌍 **Tradução** — Docs em inglês para alcance global

---

## Status

🚧 **Em construção** — Fase de idealização e arquitetura.

Este projeto acabou de nascer. Estamos definindo a arquitetura, mapeando endpoints e construindo a fundação. É o momento perfeito para entrar e ajudar a moldar o futuro.

⭐ **Dê uma star** para acompanhar o progresso e mostrar que existe demanda.

---

## Licença

[MIT](LICENSE) — Use, modifique, distribua. Sem restrições.

---

<div align="center">

**Feito com 🔥 pela comunidade brasileira de developers**

*Porque quem constrói ferramentas, constrói o futuro.*

</div>
