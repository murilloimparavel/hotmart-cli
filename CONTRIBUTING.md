# 🤝 Contribuindo para o hotmart-cli

Obrigado por considerar contribuir! Este projeto é da comunidade, para a comunidade. **Toda contribuição conta** — não importa se é uma correção de typo ou um módulo inteiro.

---

## Primeiros passos

### 1. Faça um fork

Clique em **Fork** no canto superior direito do repositório.

### 2. Clone o seu fork

```bash
git clone https://github.com/SEU-USUARIO/hotmart-cli.git
cd hotmart-cli
```

### 3. Instale as dependências

```bash
# Requer Node.js 20+
npm install
```

### 4. Crie uma branch

```bash
git checkout -b feat/nome-da-feature
```

Padrão de nomes:
- `feat/nome` — Nova funcionalidade
- `fix/nome` — Correção de bug
- `docs/nome` — Documentação
- `refactor/nome` — Refatoração
- `test/nome` — Testes

### 5. Faça suas alterações

```bash
# Rode os testes enquanto desenvolve
npm run test:watch

# Verifique o lint
npm run lint

# Verifique os tipos
npm run typecheck
```

### 6. Commit suas alterações

Usamos **Conventional Commits**:

```bash
# Exemplos
git commit -m "feat: adiciona listagem de produtos"
git commit -m "fix: corrige token refresh no auth module"
git commit -m "docs: adiciona guia de setup do MCP Server"
git commit -m "test: adiciona testes para sales module"
git commit -m "refactor: simplifica error handling no SDK"
```

Formato: `tipo: descrição curta em português`

Tipos aceitos:
| Tipo | Quando usar |
|------|------------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Apenas documentação |
| `test` | Apenas testes |
| `refactor` | Refatoração sem mudar comportamento |
| `chore` | Tarefas de manutenção |
| `ci` | Mudanças em CI/CD |

### 7. Envie o PR

```bash
git push origin feat/nome-da-feature
```

Abra um Pull Request no GitHub com:
- Descrição clara do que foi feito
- Referência à issue (se existir): `Closes #123`
- Screenshots/vídeos se for mudança visual

---

## Estrutura do projeto

```
hotmart-cli/
├── packages/
│   ├── sdk/            # Core SDK — onde a mágica acontece
│   │   ├── src/
│   │   │   ├── auth/       # OAuth2, tokens
│   │   │   ├── products/   # Módulo de produtos
│   │   │   ├── sales/      # Módulo de vendas
│   │   │   ├── send/       # Hotmart Send (reverse-engineered)
│   │   │   └── ...
│   │   └── tests/
│   ├── cli/            # CLI tool — interface pro terminal
│   │   ├── src/
│   │   │   ├── commands/   # Um arquivo por comando
│   │   │   └── utils/      # Formatação, output
│   │   └── tests/
│   └── mcp-server/     # MCP Server — interface pra IA
│       ├── src/
│       │   ├── tools/      # Tools (write operations)
│       │   └── resources/  # Resources (read-only)
│       └── tests/
├── docs/               # Documentação
├── examples/           # Exemplos de uso
└── scripts/            # Scripts de desenvolvimento
```

---

## Áreas que mais precisam de ajuda

### 🔍 Reverse Engineering (Alta prioridade)

O Hotmart Send não tem API pública. Precisamos de pessoas que:
- Saibam usar DevTools do browser para capturar requests
- Possam documentar endpoints internos
- Tenham conta no Hotmart Send para testar

**Como contribuir:**
1. Abra o Hotmart Send no browser
2. Abra o DevTools (F12) > Network
3. Use a funcionalidade normalmente
4. Capture os requests (URL, method, headers, body, response)
5. Documente em uma issue usando o template

### 🧪 Testes (Alta prioridade)

- Testes unitários para cada módulo
- Testes de integração (com mocks)
- Testes E2E com credenciais reais (opt-in)

### 📝 Documentação (Sempre bem-vinda)

- Melhorar README e guias existentes
- Criar guias para casos de uso específicos
- Traduzir para inglês
- Gravar vídeos de demo

### 🐛 Bug Reports

Encontrou um bug? Abra uma issue com:
- O que você esperava que acontecesse
- O que realmente aconteceu
- Passos para reproduzir
- Versão do Node.js e do hotmart-cli

---

## Padrões de código

### TypeScript

```typescript
// ✅ Bom — tipado, com JSDoc
/**
 * Lista os produtos do usuário autenticado.
 * @param options - Opções de filtro e paginação
 * @returns Lista paginada de produtos
 */
export async function listProducts(
  options: ListProductsOptions
): Promise<PaginatedResponse<Product>> {
  // ...
}

// ❌ Ruim — sem tipos, sem documentação
export async function listProducts(options: any) {
  // ...
}
```

### Testes

```typescript
// Use describe/it em português
describe('Products Module', () => {
  it('deve listar produtos com paginação', async () => {
    // Arrange
    const mockProducts = createMockProducts(5);

    // Act
    const result = await listProducts({ page: 1, limit: 10 });

    // Assert
    expect(result.items).toHaveLength(5);
  });
});
```

### Error Handling

```typescript
// Sempre use classes de erro tipadas
export class HotmartAuthError extends HotmartError {
  constructor(message: string) {
    super(`Erro de autenticação: ${message}`);
    this.name = 'HotmartAuthError';
  }
}
```

---

## Não precisa ser expert

Sério. Veja contribuições que fazem diferença mesmo sem experiência avançada:

- 📝 Corrigir um typo na documentação
- 🐛 Reportar um bug que você encontrou
- 💡 Sugerir uma feature em uma issue
- 🧪 Testar um PR e reportar se funciona
- 🌍 Traduzir uma página de docs
- ⭐ Dar uma star no repo (sim, isso ajuda!)

---

## Código de conduta

Seja respeitoso. Seja construtivo. Lembre-se que atrás de cada PR tem uma pessoa que dedicou tempo para contribuir.

- Sem discriminação de qualquer tipo
- Críticas ao código, não à pessoa
- Ajude iniciantes — todos começaram de algum lugar
- Em caso de conflito, mantenedores têm a palavra final

---

## Dúvidas?

Abra uma [issue](https://github.com/murilloimparavel/hotmart-cli/issues) com a label `question` ou inicie uma [discussion](https://github.com/murilloimparavel/hotmart-cli/discussions).

---

<div align="center">

**Vamos construir juntos o que a Hotmart deveria ter construído.** 🔥

</div>
