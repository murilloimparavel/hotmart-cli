# 🗺️ Roadmap — hotmart-cli

> Plano de execução para construir a primeira CLI + MCP Server completa para Hotmart.

---

## Fase 0 — Fundação (Semana 1-2)

O alicerce. Sem fundação sólida, nada se sustenta.

- [ ] Estrutura do projeto (TypeScript, monorepo com workspaces)
- [ ] Configuração do tsconfig, eslint, prettier
- [ ] Auth module — OAuth2 `client_credentials` flow
- [ ] Auth module — Armazenamento seguro de tokens (keychain/encrypted file)
- [ ] Auth module — Token refresh automático
- [ ] CI/CD básico (GitHub Actions: lint, test, build)
- [ ] Documentação base (README, CONTRIBUTING, ARCHITECTURE)
- [ ] Setup de testes (Vitest + mocks de API)
- [ ] Publicação inicial no npm (pacotes reservados)

**Entregáveis:** `hotmart auth login` funcional, CI rodando, pacotes no npm.

---

## Fase 1 — API Oficial (Semana 3-4)

Cobrir 100% da API pública documentada da Hotmart.

### Products
- [ ] Listar produtos (`GET /products`)
- [ ] Detalhes do produto
- [ ] Ofertas de um produto
- [ ] Criar/editar produto (se API permitir)

### Sales
- [ ] Histórico de vendas com filtros (data, status, produto)
- [ ] Detalhes de uma transação
- [ ] Resumo de comissões
- [ ] Reembolso de venda
- [ ] Exportação (JSON, CSV, tabela)

### Subscriptions
- [ ] Listar assinantes
- [ ] Detalhes de assinatura
- [ ] Cancelar assinatura
- [ ] Compras de assinatura
- [ ] Resumo de assinaturas

### Members Area
- [ ] Listar módulos e páginas
- [ ] Progresso de alunos
- [ ] Gerenciar acesso de membros

### Affiliates
- [ ] Listar afiliados de um produto
- [ ] Detalhes de afiliação
- [ ] Hotlinks
- [ ] Comissões de afiliados

### Webhooks
- [ ] Listar webhooks configurados
- [ ] Criar webhook
- [ ] Editar webhook
- [ ] Deletar webhook
- [ ] Testar webhook (enviar evento fake)

### Qualidade
- [ ] Testes automatizados para todos os módulos (>80% coverage)
- [ ] Testes de integração com API real (opt-in, precisa de credenciais)
- [ ] Documentação de cada endpoint no código (TSDoc)
- [ ] Error handling robusto com mensagens claras em PT-BR

**Entregáveis:** SDK completo para API oficial, todos os módulos testados.

---

## Fase 2 — Reverse Engineering (Semana 5-6)

O diferencial. Funcionalidades que **ninguém** oferece porque a Hotmart não documenta.

### Hotmart Send — Email Marketing
- [ ] Captura e documentação de endpoints internos
- [ ] Autenticação com sessão do Hotmart Send
- [ ] **Campanhas** — Criar, editar, enviar, agendar, duplicar
- [ ] **Contatos** — Importar, exportar, buscar, segmentar
- [ ] **Tags** — Criar, aplicar, remover tags de contatos
- [ ] **Templates** — Listar, criar, editar templates de email
- [ ] **Automações** — Listar, criar, ativar/desativar fluxos
- [ ] **Analytics** — Métricas de campanha (opens, clicks, bounces)
- [ ] **Listas** — Gerenciar listas de contatos

### Hotmart Pages (se viável)
- [ ] Investigar endpoints internos
- [ ] Listar landing pages
- [ ] Duplicar landing page
- [ ] Métricas de páginas

### Documentação de Reverse Engineering
- [ ] Mapa completo de endpoints descobertos
- [ ] Tipos TypeScript para todas as respostas
- [ ] Guia de como contribuir com novos endpoints
- [ ] Aviso legal sobre uso de endpoints não-oficiais

**Entregáveis:** Módulo Send funcional, endpoints documentados, disclaimer legal.

---

## Fase 3 — CLI (Semana 7-8)

A interface. Tudo que o SDK faz, disponível no terminal.

### Framework
- [ ] Setup com Commander.js
- [ ] Sistema de plugins para módulos
- [ ] Configuração global (`~/.hotmart/config.json`)
- [ ] Múltiplas contas/profiles

### Commands
- [ ] `hotmart auth login|logout|status|switch`
- [ ] `hotmart products list|get|offers`
- [ ] `hotmart sales report|get|export|refund`
- [ ] `hotmart subscriptions list|get|cancel`
- [ ] `hotmart members list|progress|access`
- [ ] `hotmart affiliates list|get|commissions`
- [ ] `hotmart webhooks list|create|edit|delete|test`
- [ ] `hotmart send campaign list|create|send|schedule`
- [ ] `hotmart send contacts list|import|export|tag`
- [ ] `hotmart send templates list|create|edit`
- [ ] `hotmart send analytics campaign|overview`

### UX
- [ ] Output formatado: `--format table|json|csv|yaml`
- [ ] Cores e ícones no terminal (chalk)
- [ ] Progress bars para operações longas
- [ ] Confirmação para operações destrutivas
- [ ] Modo verbose (`--verbose`) e quiet (`--quiet`)

### Distribuição
- [ ] `npx hotmart-cli` funcional
- [ ] Autocomplete para bash
- [ ] Autocomplete para zsh
- [ ] Autocomplete para fish
- [ ] Man pages (help detalhado)
- [ ] Versão binária standalone (pkg)

**Entregáveis:** CLI completa publicada no npm, autocomplete, formatação rica.

---

## Fase 4 — MCP Server (Semana 9-10)

O futuro. Agentes de IA controlando a Hotmart.

### Server
- [ ] Setup com `@modelcontextprotocol/sdk`
- [ ] Transporte stdio (para Claude Code, Cursor)
- [ ] Transporte HTTP/SSE (para aplicações web)

### Tools (write operations)
- [ ] `hotmart_list_products` — Listar produtos
- [ ] `hotmart_get_product` — Detalhes de produto
- [ ] `hotmart_sales_report` — Relatório de vendas
- [ ] `hotmart_get_sale` — Detalhes de venda
- [ ] `hotmart_refund_sale` — Reembolsar venda
- [ ] `hotmart_list_subscriptions` — Listar assinantes
- [ ] `hotmart_cancel_subscription` — Cancelar assinatura
- [ ] `hotmart_list_affiliates` — Listar afiliados
- [ ] `hotmart_create_webhook` — Criar webhook
- [ ] `hotmart_delete_webhook` — Deletar webhook
- [ ] `hotmart_send_campaign` — Criar/enviar campanha
- [ ] `hotmart_manage_contacts` — Gerenciar contatos
- [ ] `hotmart_send_analytics` — Métricas de email

### Resources (read-only data)
- [ ] `hotmart://products` — Lista de produtos
- [ ] `hotmart://sales/summary` — Resumo de vendas
- [ ] `hotmart://subscriptions/active` — Assinantes ativos
- [ ] `hotmart://webhooks` — Webhooks configurados

### Documentação & Distribuição
- [ ] Guia de setup para Claude Code
- [ ] Guia de setup para Gemini CLI
- [ ] Guia de setup para Cursor
- [ ] Guia de setup para Windsurf
- [ ] Publicar no npm como `hotmart-mcp-server`
- [ ] Submeter ao MCP Registry oficial
- [ ] Submeter ao mcp.so
- [ ] Submeter ao Smithery

**Entregáveis:** MCP Server publicado, listado nos registries, docs para todos os clientes.

---

## Fase 5 — Comunidade (Contínuo)

O ecossistema. Transformar uma ferramenta em um movimento.

### Documentação
- [ ] Documentação PT-BR completa (site com Docusaurus/VitePress)
- [ ] Documentação EN para alcance global
- [ ] Guias passo-a-passo para casos de uso comuns
- [ ] FAQ com problemas frequentes

### Conteúdo
- [ ] Vídeo demo: "Gerenciando Hotmart pelo terminal"
- [ ] Vídeo demo: "Claude Code + Hotmart MCP"
- [ ] Blog post: "Como fizemos reverse engineering do Hotmart Send"
- [ ] Thread no Twitter/X explicando o projeto

### Templates & Exemplos
- [ ] Templates de email reutilizáveis para Hotmart Send
- [ ] Scripts de automação prontos
- [ ] Exemplos de integração com n8n
- [ ] Exemplos de integração com Make
- [ ] Exemplos de integração com Zapier

### SDKs em outras linguagens
- [ ] Python SDK (`pip install hotmart`)
- [ ] Go SDK
- [ ] PHP SDK (Laravel community é enorme no BR)
- [ ] Ruby SDK

### Comunidade
- [ ] Discord/Telegram para contribuidores
- [ ] Programa de reconhecimento de contribuidores
- [ ] Hacktoberfest-friendly labels
- [ ] Good first issues catalogadas

---

## Métricas de sucesso

| Métrica | Meta 3 meses | Meta 6 meses |
|---------|-------------|-------------|
| GitHub Stars | 100 | 500 |
| Contributors | 5 | 20 |
| npm downloads/semana | 50 | 500 |
| Módulos cobertos | 8 (API oficial) | 10+ (com Send/Pages) |
| MCP Registry listado | Sim | Sim |
| Cobertura de testes | >80% | >90% |

---

<div align="center">

**Quer ajudar a construir?** Veja o [CONTRIBUTING.md](CONTRIBUTING.md) e escolha uma task.

*Cada checkbox marcado é um passo mais perto de dar aos 300.000 profissionais Hotmart as ferramentas que eles merecem.*

</div>
