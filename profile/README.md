# Baltarejo Soluções Digitais

Workspace operacional do Gabriel Baltarejo: produtos digitais, automações, hospedagem, conteúdo e marca.

## 📁 Repositórios

### Workspace + conhecimento

| Repositório | O que é |
|---|---|
| **[workspace](https://github.com/baltarejo/workspace)** | Hub central. KBs (Karpathy LLM Wiki), prompts de IA, configs n8n, docs operacionais, governance. CLAUDE.md raiz é a porta de entrada. Cifrado parcialmente via git-crypt |

### Apps Baltarejo

| Repositório | O que é |
|---|---|
| **[dashboard](https://github.com/baltarejo/dashboard)** | Painel central — tarefas IA (`/api/tarefas/ai`), governance, painéis de pousadas (Vila Serrano + Pousada do Tom), dashboards CDS |
| **[admin-panel](https://github.com/baltarejo/admin-panel)** | Painel admin (rewrite de `/admin` no dashboard) |
| **[crm-integrado](https://github.com/baltarejo/crm-integrado)** | CRM hoteleiro |

### Produto CDS

| Repositório | O que é |
|---|---|
| **[metodo-corpo-limpo](https://github.com/baltarejo/metodo-corpo-limpo)** | Plataforma [metodocorpolimpo.com.br](https://metodocorpolimpo.com.br) — loja, área de membros, player Mux, bot Telegram, blog. Stack: Next.js + Supabase + Stripe + Mux |

### Automações

| Repositório | O que é |
|---|---|
| **[n8n-backups](https://github.com/baltarejo/n8n-backups)** | Snapshots cron diários dos workflows n8n (n8n.dioxivita.com.br) |

## 🤖 Como Claude navega aqui

Esta org segue o padrão **LLM Wiki do Karpathy**: Claude começa pelo `CLAUDE.md` raiz do `workspace` e navega por sub-pastas conforme o domínio da tarefa.

Pontos de entrada:
- `workspace/CLAUDE.md` → porta de entrada do ecossistema
- `workspace/CATALOGO-DE-PROJETOS.md` → índice de projetos com `project_keys`
- `workspace/Organizacao/ia-wiki/05-catalogo/indice-geral.md` → índice de protocolos e comportamentos de IA

## 🔒 Segurança

- Repos privados (exceto este perfil)
- Conteúdo sensível (`Credenciais/`, `CDS/consultoria/`, `.env` trackeados) cifrado em AES via [git-crypt](https://github.com/AGWA/git-crypt)
- Push duplo: GitHub (primário) + Forgejo self-hosted (mirror)
