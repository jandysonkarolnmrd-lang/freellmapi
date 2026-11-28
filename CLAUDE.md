# CLAUDE.md

Guia para o Claude Code trabalhar neste repositório (FreeLLMAPI).

## O que é
Gateway auto-hospedado, compatível com a API da OpenAI, que agrega os free tiers de ~87 provedores de LLM atrás de um único endpoint /v1. Um router escolhe o melhor modelo saudável dentro dos limites de rate, faz failover em caso de 429/5xx e guarda as chaves dos provedores criptografadas.

## Estrutura (monorepo npm workspaces)
- shared/ - tipos TypeScript compartilhados
- server/ - proxy Express (porta 3001), SQLite
  - src/routes/ - endpoints
  - src/providers/ - um arquivo por provedor (base em base.ts)
  - src/services/ - router, cache, backups, catalog-sync
  - src/db/ - banco e migrations (src/db/migrations/)
  - src/__tests__/ - testes
- client/ - dashboard React + Vite (porta 5173)
- cli/ - CLI do projeto
- desktop/ - app Electron
- docs/ - documentação (comece por docs/en/architecture/00-high-level-index.md)

## Comandos
- npm install
- npm run dev (server :3001 + dashboard :5173)
- npm test
- npm run build
- npm run lint
- npm run db:migration:up
- npm run db:migration:create --name=nome
- npm run check:i18n -w client

Requisitos: Node >=20.18 e <25, npm >=10.

## Regras do projeto
- Todo PR precisa de teste e a suíte deve ficar verde.
- Uma mudança por PR, escopo pequeno.
- Migrations: um arquivo por migration. Nunca edite migrations já aplicadas.
- Traduções: en.json é a fonte da verdade; rode check:i18n antes de concluir.
- Só adicionar serviços realmente gratuitos, sem cartão de crédito.

## Segurança
- Nunca commitar .env, .encryption-key ou chaves de provedores.
- Chaves de API são criptografadas com ENCRYPTION_KEY; não logar chaves em texto puro.

## Como adicionar um provedor
1. Criar server/src/providers/NOME.ts seguindo base.ts.
2. Registrar o provedor e seus modelos/limites no catálogo.
3. Adicionar testes em server/src/__tests__/providers/.
