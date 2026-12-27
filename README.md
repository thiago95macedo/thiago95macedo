<!-- Perfil profissional de Thiago Macêdo | GitHub Profile README -->

<div align="center">

<a href="https://www.thiagomacedo.com.br">
  <img src="assets/banner.svg" alt="Thiago Macêdo — Tecnologia, IA Aplicada e Arquitetura de Soluções" width="100%" />
</a>

<br/><br/>

<a href="https://www.thiagomacedo.com.br">
  <img src="https://img.shields.io/badge/Website-thiagomacedo.com.br-07111f?style=for-the-badge&logo=googlechrome&logoColor=67a8ff&labelColor=0c1824" alt="Website Oficial" />
</a>
<a href="https://www.linkedin.com/in/thiagomacedo-ofc">
  <img src="https://img.shields.io/badge/LinkedIn-thiagomacedo--ofc-07111f?style=for-the-badge&logo=linkedin&logoColor=67a8ff&labelColor=0c1824" alt="LinkedIn" />
</a>
<a href="https://github.com/thiago95macedo?tab=repositories">
  <img src="https://img.shields.io/badge/Reposit%C3%B3rios-GitHub-07111f?style=for-the-badge&logo=github&logoColor=edf2f7&labelColor=0c1824" alt="Repositórios" />
</a>
<a href="https://weth.com.br">
  <img src="https://img.shields.io/badge/WETH-Tecnologia-07111f?style=for-the-badge&labelColor=0c1824" alt="WETH Tecnologia" />
</a>
<a href="mailto:contato@thiagomacedo.com.br">
  <img src="https://img.shields.io/badge/Contato-E--mail-07111f?style=for-the-badge&logo=gmail&logoColor=67a8ff&labelColor=0c1824" alt="E-mail" />
</a>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=850&color=67A8FF&center=true&vCenter=true&width=820&lines=IA+aplicada%2C+agentes+inteligentes+%26+orquestra%C3%A7%C3%A3o;Tool+calling%2C+MCP+%26+automa%C3%A7%C3%A3o+de+processos;Python%2C+FastAPI%2C+TypeScript%2C+Next.js+%26+PostgreSQL;SSO%2C+webhooks+resilientes%2C+Docker+%26+nuvem" />
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=850&color=1D4ED8&center=true&vCenter=true&width=820&lines=IA+aplicada%2C+agentes+inteligentes+%26+orquestra%C3%A7%C3%A3o;Tool+calling%2C+MCP+%26+automa%C3%A7%C3%A3o+de+processos;Python%2C+FastAPI%2C+TypeScript%2C+Next.js+%26+PostgreSQL;SSO%2C+webhooks+resilientes%2C+Docker+%26+nuvem" alt="Especialidades em foco" />
</picture>

<br/>

<sub><strong>10+ anos de experiência</strong> · Bacharel em Ciência da Computação · Atuação no Brasil, África do Sul, Moçambique e Portugal · Vivência em ambientes regulados (ANAC / Infraero)</sub>

</div>

<br/>

<img src="assets/divider.svg" width="100%" alt="" />

## Capacidades e Foco Atual

O [site oficial](https://www.thiagomacedo.com.br) apresenta a visão executiva; este perfil reúne o que construo em código, arquitetura e operação.

<div align="center">
  <img src="assets/ai-architecture.svg" alt="Fluxo de arquitetura: IA e LLMs, MCP e APIs, Sistemas, Produção" width="100%" />
</div>

<br/>

> **Inteligência artificial e agentes** — Orquestração com **LLMs** (incluindo **Google Gemini**), *tool calling*, servidores **MCP (Model Context Protocol)** e execução segura em sandbox (**Code Mode**) conectados a APIs e rotinas reais.

> **Arquitetura de soluções e segurança** — Plataformas modulares e serviços em **Python**, **FastAPI**, **TypeScript**, **Node.js/Fastify**, **Next.js** e **PHP**, com identidade centralizada (**SSO/RBAC**, **JWT `RS256`**, **JWKS**), idempotência e assinatura **HMAC-SHA256**.

> **Integrações, filas e dados** — Modelagem relacional em **PostgreSQL 17** e **MySQL**, filas transacionais e assíncronas com **Redis / BullMQ**, storage compatível com **S3**, REST, JSON-RPC e webhooks resilientes.

> **Infraestrutura e operações** — Sustentação **Linux** em produção, containers **Docker**, proxy reverso e roteamento com **Traefik**, **Caddy** e **Dokploy**, DNS, **Cloudflare**, SSL e backups automatizados.

### Foco Atual
- **Evolução do ecossistema WETH:** consolidação do **WETH SGI**, camada central de identidade (**WETH Connect**) e mensageria resiliente de pagamentos.
- **Engenharia de IA & MCP:** expansão de servidores **MCP**, **Code Mode** (sandbox AST auditado) e governança de agentes para engenharia e operações.
- **Qualidade e entrega:** automação de verificação e testes ponta a ponta com **Playwright**, **Vitest** e **pytest**.

<img src="assets/divider.svg" width="100%" alt="" />

## Portfólio de Projetos (Código Privado)

> A maior parte do meu trabalho é desenvolvida em **repositórios privados** (código-fonte proprietário sob confidencialidade, com autoria e entregas reais em produção).

| Projeto / Ecossistema | Status | Escopo Técnico & Arquitetura |
|:--|:--|:--|
| **WETH SGI / Core WETH** | `Em evolução` | Plataforma ERP modular em **Python**, **PostgreSQL** e **Owl 3** (XML/QWeb), com controle granular de acesso, automação e camada de IA. |
| **WETH Connect** | `Em evolução` | Plataforma independente de identidade (**SSO/RBAC**), emissão de **JWT `RS256`**, publicação **JWKS** com rotação de chaves e auditoria em **FastAPI + PostgreSQL**. |
| **WETH Stone Bridge** | `Em produção` | Gateway resiliente para ingestão e roteamento de webhooks de pagamento com idempotência, fila transacional em **PostgreSQL** (`SKIP LOCKED`), **HMAC-SHA256** e worker desacoplado em **FastAPI / Python**. |
| **WETH GPI** | `Em evolução` | Monorepo fullstack com **Next.js 15**, **React 19**, **Fastify**, **TypeScript**, **Redis/BullMQ**, **Leaflet**, storage **S3** e integração com **Google Gemini**. |
| **Ecossistema MCP & Code Mode** | `Uso aplicado` | Servidores **Model Context Protocol** (`weth-mcp`, `codemode-mcp`, `whmcs-mcp`, `whm-mcp`, `cpanel-mcp`, `cloudflare-mcp`, `thunderbird-mcp`, `unsplash-mcp`) com transporte **stdio / JSON-RPC 2.0** e sandbox AST auditado. |
| **WETH Agent Coordination & Skills** | `Uso aplicado` | Arquitetura de governança, catálogo de skills especializadas e coordenação de agentes de IA para engenharia de software e operações. |
| **HostWETH & Infraestrutura WETH** | `Em operação` | Infraestrutura gerenciada **Linux**, automação **WHMCS/PHP**, **Docker**, **Traefik / Dokploy**, **Caddy**, DNS, SSL e rotinas de backup automatizadas. |
| **Plataformas Institucionais** | `Em produção` | Websites institucionais e sistemas administrativos em **PHP** e **MySQL** para entidades e organizações (*SINTRENORTE*, *Patrulha Aérea Civil da Amazônia Legal*, *JTLab*, *INFA*, *WETH Tecnologia*). |

<img src="assets/divider.svg" width="100%" alt="" />

## Base Técnica e Atuação

<div align="center">

<sub><strong>IA, Agentes &amp; Backend</strong></sub><br/>
![Python](https://img.shields.io/badge/Python-07111f?style=flat-square&logo=python&logoColor=67a8ff)
![FastAPI](https://img.shields.io/badge/FastAPI-07111f?style=flat-square&logo=fastapi&logoColor=67a8ff)
![Node.js](https://img.shields.io/badge/Node.js-07111f?style=flat-square&logo=nodedotjs&logoColor=67a8ff)
![Fastify](https://img.shields.io/badge/Fastify-07111f?style=flat-square&logo=fastify&logoColor=67a8ff)
![PHP](https://img.shields.io/badge/PHP-07111f?style=flat-square&logo=php&logoColor=67a8ff)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-07111f?style=flat-square&logo=googlegemini&logoColor=67a8ff)
![MCP](https://img.shields.io/badge/MCP-JSON--RPC%202.0-07111f?style=flat-square&labelColor=0c1824&color=2c6fca)

<br/>

<sub><strong>Frontend, Dados &amp; Filas</strong></sub><br/>
![TypeScript](https://img.shields.io/badge/TypeScript-07111f?style=flat-square&logo=typescript&logoColor=67a8ff)
![React](https://img.shields.io/badge/React%2019-07111f?style=flat-square&logo=react&logoColor=67a8ff)
![Next.js](https://img.shields.io/badge/Next.js%2015-07111f?style=flat-square&logo=nextdotjs&logoColor=edf2f7)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-07111f?style=flat-square&logo=tailwindcss&logoColor=67a8ff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-07111f?style=flat-square&logo=postgresql&logoColor=67a8ff)
![MySQL](https://img.shields.io/badge/MySQL-07111f?style=flat-square&logo=mysql&logoColor=67a8ff)
![Redis](https://img.shields.io/badge/Redis%20%2F%20BullMQ-07111f?style=flat-square&logo=redis&logoColor=67a8ff)

<br/>

<sub><strong>Infraestrutura &amp; Qualidade</strong></sub><br/>
![Linux](https://img.shields.io/badge/Linux-07111f?style=flat-square&logo=linux&logoColor=67a8ff)
![Docker](https://img.shields.io/badge/Docker-07111f?style=flat-square&logo=docker&logoColor=67a8ff)
![Traefik](https://img.shields.io/badge/Traefik-07111f?style=flat-square&logo=traefikproxy&logoColor=67a8ff)
![Caddy](https://img.shields.io/badge/Caddy-07111f?style=flat-square&logo=caddy&logoColor=67a8ff)
![Cloudflare](https://img.shields.io/badge/Cloudflare-07111f?style=flat-square&logo=cloudflare&logoColor=67a8ff)
![Playwright](https://img.shields.io/badge/Playwright-07111f?style=flat-square&logo=playwright&logoColor=67a8ff)
![Vitest](https://img.shields.io/badge/Vitest-07111f?style=flat-square&logo=vitest&logoColor=67a8ff)
![pytest](https://img.shields.io/badge/pytest-07111f?style=flat-square&logo=pytest&logoColor=67a8ff)

</div>

<br/>

**Atuação executiva e institucional:** **WETH Tecnologia** *(CEO e Fundador)* · **JTLab** *(Diretor de Operações e Tecnologia)* · **INFA** *(Diretor de Expansão)* · **Patrulha Aérea Civil da Amazônia Legal** *(Relações Institucionais)* · **SINTRENORTE** *(Representação Setorial e Plataformas Digitais)*.

<img src="assets/divider.svg" width="100%" alt="" />

## Atividade no GitHub

<div align="center">

<img src="assets/github-activity.svg" alt="Pulso visual de fluxo contínuo em repositórios públicos e privados" width="100%" />

</div>

<div align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=thiago95macedo&show_icons=true&hide_border=false&border_color=18283b&border_radius=12&rank_icon=github&include_all_commits=true&bg_color=07111f&title_color=67a8ff&icon_color=2c6fca&text_color=edf2f7" alt="Estatísticas públicas do GitHub" height="175" />
  &nbsp;
  <img src="https://streak-stats.demolab.com?user=thiago95macedo&hide_border=false&border_color=18283b&border_radius=12&background=07111f&ring=2c6fca&fire=67a8ff&currStreakLabel=67a8ff&sideLabels=edf2f7&currStreakNum=edf2f7&sideNums=edf2f7&dates=8b949e" alt="Sequência de contribuições no GitHub" height="175" />
</div>

<br/>

<sub><strong>Visibilidade pública &amp; privada:</strong> a sequência de contribuições acima e o gráfico oficial do perfil incluem contribuições privadas anonimizadas habilitadas no GitHub. O painel de estatísticas reflete apenas repositórios públicos via API aberta.</sub>

<img src="assets/divider.svg" width="100%" alt="" />

<div align="center">

<a href="https://www.thiagomacedo.com.br">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.png" />
    <img src="assets/logo-light.png" alt="Thiago Macêdo" width="150" />
  </picture>
</a>

<br/><br/>

**Vamos construir algo relevante?**  
IA aplicada · Arquitetura de soluções · Automação de processos · Parcerias estratégicas

<br/>

<sub><strong>EN:</strong> Tech Lead, Solutions Architect &amp; Applied AI Engineer with 10+ years building modular ERPs, resilient APIs, SSO/RBAC platforms, and MCP-powered agent workflows (Python, FastAPI, TypeScript, Next.js, PostgreSQL, Docker). Based in Manaus, Brazil — open to remote and international collaboration.</sub>

<br/><br/>

<a href="https://www.thiagomacedo.com.br">thiagomacedo.com.br</a> ·
<a href="https://www.linkedin.com/in/thiagomacedo-ofc">LinkedIn</a> ·
<a href="https://www.instagram.com/thiagomacedo.ofc">Instagram</a> ·
<a href="mailto:contato@thiagomacedo.com.br">contato@thiagomacedo.com.br</a>

</div>
