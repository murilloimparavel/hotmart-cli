# 🏗️ Arquitetura — hotmart-cli

## Visão geral

O `hotmart-cli` é um monorepo composto por três pacotes independentes que compartilham um core comum:

```
hotmart-cli/
├── packages/
│   ├── sdk/              # @hotmart-cli/sdk — Core SDK
│   │   ├── src/
│   │   │   ├── client.ts         # HTTP client base (fetch + interceptors)
│   │   │   ├── auth/             # OAuth2 client_credentials + token management
│   │   │   ├── products/         # Products module
│   │   │   ├── sales/            # Sales module
│   │   │   ├── subscriptions/    # Subscriptions module
│   │   │   ├── members/          # Members Area module
│   │   │   ├── affiliates/       # Affiliates module
│   │   │   ├── webhooks/         # Webhooks module
│   │   │   ├── send/             # Hotmart Send (reverse-engineered) ⚡
│   │   │   ├── pages/            # Hotmart Pages (reverse-engineered) ⚡
│   │   │   └── types/            # Shared TypeScript types
│   │   └── tests/
│   │
│   ├── cli/              # hotmart-cli — CLI tool
│   │   ├── src/
│   │   │   ├── index.ts          # Entry point
│   │   │   ├── commands/         # One file per command group
│   │   │   │   ├── auth.ts
│   │   │   │   ├── products.ts
│   │   │   │   ├── sales.ts
│   │   │   │   ├── send.ts
│   │   │   │   └── ...
│   │   │   ├── formatters/       # Output formatting (table, json, csv)
│   │   │   └── utils/            # CLI utilities
│   │   └── tests/
│   │
│   └── mcp-server/       # hotmart-mcp-server — MCP Server
│       ├── src/
│       │   ├── index.ts          # Server entry point
│       │   ├── tools/            # MCP Tools (write operations)
│       │   ├── resources/        # MCP Resources (read-only data)
│       │   └── prompts/          # MCP Prompts (optional)
│       └── tests/
│
├── docs/
│   ├── ARCHITECTURE.md           # Este arquivo
│   ├── api-reference/            # Referência de API por módulo
│   └── guides/                   # Guias de uso
│
├── examples/                     # Exemplos de integração
│   ├── basic-usage/
│   ├── mcp-setup/
│   └── automations/
│
└── scripts/                      # Scripts de desenvolvimento
```

---

## Tech Stack

| Tecnologia | Uso | Justificativa |
|-----------|-----|---------------|
| **TypeScript 5.x** | Linguagem | Tipagem forte, DX excelente, ecossistema npm |
| **Node.js 20+** | Runtime | LTS, fetch nativo, performance |
| **Commander.js** | CLI framework | Maduro, bem documentado, autocomplete |
| **@modelcontextprotocol/sdk** | MCP Server | SDK oficial do protocolo MCP |
| **Vitest** | Testes | Rápido, compatível com Jest API, ESM nativo |
| **tsup** | Build | Bundler rápido para TypeScript |
| **changesets** | Versionamento | Gerenciamento de versões em monorepo |
| **pnpm** | Package manager | Workspaces eficientes, rápido |

---

## Fluxo de dados

```
┌─────────────────────────────────────────────────────┐
│                    Interfaces                        │
│                                                     │
│   ┌──────────┐   ┌──────────┐   ┌──────────────┐  │
│   │   CLI    │   │MCP Server│   │  SDK direto   │  │
│   │(terminal)│   │ (agentes)│   │  (código)     │  │
│   └────┬─────┘   └────┬─────┘   └──────┬───────┘  │
│        │              │                 │           │
│        └──────────────┼─────────────────┘           │
│                       │                             │
│              ┌────────▼────────┐                    │
│              │   @hotmart/sdk  │                    │
│              │                 │                    │
│              │  ┌───────────┐  │                    │
│              │  │  Modules  │  │                    │
│              │  │ products  │  │                    │
│              │  │  sales    │  │                    │
│              │  │  send ⚡  │  │                    │
│              │  │  ...      │  │                    │
│              │  └─────┬─────┘  │                    │
│              │        │        │                    │
│              │  ┌─────▼─────┐  │                    │
│              │  │  HTTP     │  │                    │
│              │  │  Client   │  │                    │
│              │  └─────┬─────┘  │                    │
│              └────────┼────────┘                    │
│                       │                             │
└───────────────────────┼─────────────────────────────┘
                        │
              ┌─────────▼──────────┐
              │   Hotmart APIs     │
              │                    │
              │  ┌──────────────┐  │
              │  │ API Oficial  │  │
              │  │ developers.  │  │
              │  │ hotmart.com  │  │
              │  └──────────────┘  │
              │                    │
              │  ┌──────────────┐  │
              │  │ Endpoints    │  │
              │  │ Internos ⚡  │  │
              │  │ (Send/Pages) │  │
              │  └──────────────┘  │
              └────────────────────┘
```

---

## Princípios de design

### 1. SDK First
Toda funcionalidade é implementada primeiro no SDK. CLI e MCP Server são apenas interfaces que consomem o SDK.

### 2. Modular
Cada domínio (products, sales, send...) é um módulo independente. Você pode importar apenas o que precisa:

```typescript
import { products } from '@hotmart-cli/sdk/products';
import { sales } from '@hotmart-cli/sdk/sales';
```

### 3. Type-safe
Todas as respostas da API são tipadas. Zero `any`. Autocomplete completo na IDE.

### 4. Fail gracefully
Erros são classes tipadas com mensagens claras em português. Nunca um stack trace críptico.

### 5. Reverse engineering isolado
Módulos que usam endpoints não-oficiais (Send, Pages) são claramente marcados com ⚡ e isolados em seus próprios diretórios. Se a Hotmart mudar os endpoints, apenas esses módulos quebram.

### 6. Testável
Cada módulo tem mocks da API para testes offline. Testes de integração com API real são opt-in e requerem credenciais.

---

## Autenticação

### API Oficial
```
OAuth2 client_credentials flow
→ POST https://api-sec-vlc.hotmart.com/security/oauth/token
→ Bearer token com TTL
→ Auto-refresh antes do vencimento
```

### Hotmart Send (reverse-engineered)
```
Session-based authentication
→ Fluxo a ser mapeado durante Fase 2
→ Possível cookie-based ou token interno
```

### Armazenamento de credenciais
```
~/.hotmart/
├── config.json       # Configurações gerais
├── credentials.json  # Tokens (encrypted)
└── profiles/         # Múltiplas contas
    ├── default.json
    └── agency-client1.json
```

---

## MCP Server — Design

### Tools (operações de escrita)

Cada tool segue o padrão:
```typescript
{
  name: "hotmart_list_products",
  description: "Lista os produtos do usuário autenticado na Hotmart",
  inputSchema: {
    type: "object",
    properties: {
      page: { type: "number", description: "Página (default: 1)" },
      limit: { type: "number", description: "Itens por página (default: 20)" },
      status: { type: "string", enum: ["ACTIVE", "INACTIVE"] }
    }
  }
}
```

### Resources (dados read-only)

```typescript
{
  uri: "hotmart://products",
  name: "Produtos Hotmart",
  description: "Lista de todos os produtos do usuário",
  mimeType: "application/json"
}
```

---

## Contribuindo para a arquitetura

A arquitetura está em fase inicial e **aberta a sugestões**. Se você tem experiência com:

- Monorepos TypeScript em escala
- CLIs populares (gh, vercel, railway)
- MCP Servers
- Reverse engineering de APIs web

Abra uma issue com a label `architecture` e vamos discutir.

---

<div align="center">

*Arquitetura simples que funciona > Arquitetura complexa que impressiona.*

</div>
