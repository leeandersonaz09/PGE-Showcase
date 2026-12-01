<div align="center">
  <h1>🎓 Portal de Gestão Escolar (PGE)</h1>
  <p><strong>Plataforma web para centralizar e modernizar a gestão de instituições de ensino.</strong></p>
  <p>
    <a href="https://pgegea.netlify.app/">🌐 Ver demonstração online</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Status-Em%20produ%C3%A7%C3%A3o-success?style=for-the-badge" alt="Status: Em produção" />
    <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase e PostgreSQL" />
  </p>
</div>

---

## 📖 Sobre o projeto

O **PGE — Portal de Gestão Escolar** é uma plataforma desenvolvida para centralizar operações acadêmicas, administrativas, disciplinares, de saúde e de infraestrutura em um único ambiente.

A aplicação foi projetada com uma arquitetura **multi-tenant**, permitindo que diferentes unidades escolares sejam gerenciadas em uma mesma plataforma, com controle granular de permissões e separação segura dos dados.

> 🔒 Este é um repositório de apresentação. O código-fonte e as configurações da aplicação permanecem em um repositório privado.

## 🚀 Principais módulos

- **Dashboard gerencial** com indicadores e visão geral das operações.
- **Gestão de alunos** com busca unificada, dados acadêmicos, contatos e histórico.
- **Controle de unidades e permissões** com perfis administrativos e acesso por sede.
- **Mala direta inteligente** com editor rich text, personalização por tags e integração com Google Gemini.
- **Sala de repouso/enfermaria** para encaminhamentos, triagem e acompanhamento de atendimentos.
- **Conselho de classe** com importação de planilhas e análise de notas.
- **Locação multimídia** com inventário, reservas e prevenção de conflitos.
- **Relatórios escolares** com geração otimizada para impressão em formato A4.
- **Sorteios** com randomização controlada.
- **Logs de auditoria** para rastreabilidade das operações importantes.
- **Tema claro e escuro**, interface responsiva e foco em usabilidade.

## 🧩 Arquitetura e segurança

- Aplicação construída com **Next.js App Router**, React e TypeScript.
- Persistência em **PostgreSQL via Supabase**.
- Autenticação institucional com OAuth e controle de sessão.
- **Row Level Security (RLS)** para proteção dos dados no banco.
- Middleware e rotas server-side para proteger operações sensíveis.
- Chaves de integração com IA mantidas exclusivamente no servidor.
- Trilha de auditoria para alterações administrativas e importações em massa.
- Testes unitários e de ponta a ponta com **Jest**, React Testing Library e Playwright.

## 🛠️ Tecnologias

| Área | Tecnologias |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Estado e interface | SWR, React Quill, Recharts, Lucide React, SweetAlert2 |
| Backend e dados | Supabase, PostgreSQL, Next.js API Routes |
| Inteligência artificial | Google Gemini API |
| Integrações | Nodemailer, PapaParse, XLSX |
| Qualidade | Jest, React Testing Library, Playwright |
| Deploy | Netlify |

## 🌐 Demonstração

Acesse a versão em funcionamento:

**[https://pgegea.netlify.app/](https://pgegea.netlify.app/)**

O acesso a algumas áreas pode exigir autenticação institucional, pois a aplicação real utiliza rotas protegidas e dados controlados por permissões.

## 👨‍💻 Desenvolvimento

Projeto desenvolvido por **Lee Anderson Martins de Jesus Brasil** — Analista de Infraestrutura / Desenvolvedor Full-Stack.

Este repositório apresenta a proposta, os recursos e as decisões técnicas do PGE. Para informações sobre o código-fonte ou uma demonstração guiada, entre em contato pelo perfil do GitHub.
