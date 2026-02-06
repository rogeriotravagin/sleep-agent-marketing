# Sleep Agent Marketing

Framework de agentes focado em **Marketing, Branding, Dados e Deploy**.

## O que e

Versao do Sleep Agent otimizada para profissionais de marketing digital. Inclui apenas as extensoes essenciais para criar campanhas, landing pages, anuncios e gerenciar deploys.

## Extensoes Incluidas

| Extensao | Comandos | O que faz |
|----------|----------|-----------|
| **Marketing** | `/marketing`, `/copy`, `/headline`, `/email` | Copywriting, ofertas, funis, trafego |
| **Branding** | `/branding`, `/logo`, `/landing` | Identidade visual, design, landing pages |
| **Dados** | `/dados`, `/dashboard`, `/relatorio` | Analise de dados, relatorios, dashboards |
| **Deploy** | `/deploy`, `/preview`, `/domains` | Publicar paginas na Vercel |

## Inicio Rapido

```bash
# 1. Clone o repositorio
git clone https://github.com/rogeriotravagin/sleep-agent-marketing.git

# 2. Entre na pasta
cd sleep-agent-marketing

# 3. Inicie o Claude Code
claude
```

## Comandos Globais

| Comando | O que faz |
|---------|-----------|
| `/ajuda` | Menu de ajuda |
| `/setup` | Configurar workspace |
| `/extensoes` | Lista extensoes (4 disponiveis) |
| `/status` | Status atual |
| `/maturidade` | Ver nivel dos agentes |
| `/memoria` | Ver memoria do sistema |

## Agentes Disponiveis

### Marketing
- `@mkt-copy` - Copywriter (Nivel 3 - Completo)
- `@mkt-estrategia` - Estrategista (Nivel 2)
- `@mkt-trafego` - Trafego Pago (Nivel 2)

### Branding
- `@brand-designer` - Designer Visual (Nivel 3 - Completo)
- `@brand-ux` - UI/UX Specialist (Nivel 2)
- `@brand-estrategia` - Brand Strategist (Nivel 2)
- `@brand-analista` - Design Analyst (Nivel 1)

### Dados
- `@dados-cientista` - Cientista de Dados (Nivel 2)
- `@dados-analista` - Analista de Dados (Nivel 2)

### Deploy
- `@deployer` - Deploy Manager (Nivel 2)

## Estrutura

```
sleep-agent-marketing/
├── .claude/CLAUDE.md           # Configuracao do sistema
├── core/                       # Motor central
├── extensoes/                  # 4 extensoes
│   ├── marketing/              # Copy, estrategia, trafego
│   ├── branding/               # Design, UI/UX, estrategia
│   ├── dados/                  # Analise, dashboards
│   └── deploy/                 # Vercel, dominios
├── frameworks/
│   └── ralph/                  # Motor autonomo
└── workspace/                  # Seu espaco de trabalho
    ├── .config/                # Configuracoes
    ├── .memoria/               # Memoria persistente
    └── .status/                # Status e historico
```

## Versao

- **Base:** Sleep Agent v4.0
- **Foco:** Marketing Digital
- **Extensoes:** 4 (marketing, branding, dados, deploy)
- **Agentes:** 10

## Licenca

MIT
