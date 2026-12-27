# AGENTS.md — Repositório `thiago95macedo`

Este arquivo define a identidade normativa autossuficiente e os critérios de governança para agentes de IA atuando no repositório público de perfil GitHub **`thiago95macedo`** (`https://github.com/thiago95macedo/thiago95macedo`).

---

## 1. Identidade e Escopo do Projeto

- **Natureza:** Repositório público de perfil profissional no GitHub (`README.md` + `assets/`).
- **Stack:** GitHub Flavored Markdown (GFM), HTML inline compatível com renderização do GitHub e SVG vetorial.
- **Arquivos Principais:**
  - `README.md` — Conteúdo principal do perfil profissional, links públicos, portfólio e badges.
  - `assets/banner.svg` — Banner visual vetorial exibido no topo do perfil.
  - `assets/ai-architecture.svg` — Diagrama vetorial do fluxo IA · MCP · Sistemas · Produção.
  - `assets/github-activity.svg` — Pulso visual de fluxo contínuo em repositórios públicos e privados.
  - `assets/divider.svg` — Divisor horizontal vetorial animado entre seções.
  - `assets/logo.png` — Logomarca exibida no rodapé do perfil.
- **Infraestrutura Local:** Não aplicável. Este repositório não utiliza contêineres Docker, Traefik/Dokploy, DNS local, banco de dados ou serviços em background.

---

## 2. Coordenação Inteligente de Agentes

Para demandas técnicas neste repositório, utilize o protocolo de coordenação em sessão única:

- **Skill de Coordenação:** `.agents/skills/weth-agent-coordination/SKILL.md`
- **Skill Especializada Local:** `.agents/skills/svg-design/SKILL.md` (para manutenção ou evolução dos SVGs em `assets/`).
- **Princípio de Parcimônia:** Ative apenas o necessário para Markdown/GFM ou SVG. Não carregue nem vincule frameworks web, bibliotecas externas ou fluxos multiagente legados.

---

## 3. Hierarquia Normativa e os 4 Gates

Em caso de conflito entre instruções, prevalecem nesta ordem:
1. Instruções explícitas do usuário.
2. Governança global de segurança e infraestrutura do ambiente.
3. Regras deste `AGENTS.md` e os **4 Gates** calibrados abaixo.
4. Skills especializadas acionadas sob demanda.
5. Recomendações externas.

### Os 4 Gates (Aprovação Humana Obrigatória)
1. **Gate 1 — Arquitetura / Escopo:** Manter o repositório estritamente como perfil público (`README.md` e `assets/`). Não introduzir código de aplicação, dependências de build ou arquivos fora do escopo do perfil sem aprovação explícita.
2. **Gate 2 — Segurança / Permissões:** Este é um **repositório público**. É estritamente proibido versionar segredos, tokens, credenciais, arquivos `.env`, endereços IP internos, URLs privadas ou nomes/dados confidenciais de clientes.
3. **Gate 3 — Dados / Integridade:** Preservar a veracidade factual da trajetória profissional, links públicos e identidade visual (`assets/banner.svg`), garantindo compatibilidade com a renderização do GitHub (GFM e SVG seguro, sem scripts executáveis).
4. **Gate 4 — Infraestrutura / Integração Externa:** Não adicionar recursos externos não públicos ou instáveis sem verificação; qualquer `git commit` ou `git push` para `origin` exige solicitação/autorização explícita do usuário.

