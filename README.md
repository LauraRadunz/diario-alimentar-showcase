<p align="center">
  <img src="docs/icon.png" width="110" alt="Ícone do Diário Alimentar">
</p>

<h1 align="center">Diário Alimentar</h1>
<p align="center">Registro simples e visual das refeições do dia a dia</p>
<p align="center"><em>Food diary web app with calendar, photos and PDF export</em></p>

<p align="center">
  <a href="https://diario-alimentar-jgmq.onrender.com"><strong>🔗 Abrir o Diário Alimentar</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/Flask-3-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?logo=supabase&logoColor=white" alt="PostgreSQL no Supabase">
  <img src="https://img.shields.io/badge/PDF-ReportLab-CC0000" alt="ReportLab">
  <img src="https://img.shields.io/badge/PWA-instalável-5A0FC8?logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/deploy-Render-46E3B7?logo=render&logoColor=black" alt="Render">
  <img src="https://img.shields.io/badge/código-privado-lightgrey" alt="Código privado">
</p>

---

> **Este repositório é uma vitrine.** O código-fonte do Diário Alimentar é privado. Aqui estão as telas, as funcionalidades e as decisões do projeto, e o link para usar o app.
>
> *This is a showcase repository: the source code is private. Below are the app's screens, features and design decisions, plus a link to use it.*

> **English summary:** A mobile-first food diary. Meals are organized by day and by period (morning, afternoon, night) and split into three kinds: main meals, snacks and small bites. Each entry can list foods with quantity, unit and ingredients, plus an optional photo. The app has a monthly calendar, a search across the whole history and a PDF export of any date range. Flask + PostgreSQL backend, vanilla JavaScript frontend, installable as a PWA, deployed with Docker on Render. The interface is in Portuguese.

A ideia era ter um jeito rápido de anotar o que se come ao longo do dia, direto do celular, e depois conseguir olhar um período inteiro de uma vez, inclusive impresso.

Anotar em papel ou no bloco de notas funciona mal: falta horário, fica difícil achar quando determinado alimento apareceu e não dá para mostrar para outra pessoa de forma organizada. O Diário Alimentar resolve essas três coisas.

## Telas

> As telas abaixo são de uma **conta de demonstração**, com refeições de exemplo. Não são dados de outras pessoas.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/calendario.png" width="230" alt="Calendário de dezembro com os dias que têm registro marcados"><br><sub>Calendário</sub></td>
    <td align="center"><img src="docs/screenshots/observacoes.png" width="230" alt="Dia selecionado com a observação do dia e as refeições da manhã"><br><sub>Observação do dia</sub></td>
    <td align="center"><img src="docs/screenshots/refeicoes-do-dia.png" width="230" alt="Refeições, lanches e alimentos de um dia, separados por manhã, tarde e noite"><br><sub>Refeições do dia</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/nova-refeicao.png" width="230" alt="Formulário de nova refeição com horário, alimentos, quantidades, unidades e foto opcional"><br><sub>Nova refeição</sub></td>
    <td align="center" colspan="2"><img src="docs/screenshots/pdf.png" width="400" alt="Primeira página do PDF exportado, com os registros organizados por dia e por período"><br><sub>PDF exportado (<a href="docs/exemplo-relatorio.pdf">ver o exemplo completo</a>)</sub></td>
  </tr>
</table>

## Como usar

1. Acesse **[diario-alimentar-jgmq.onrender.com](https://diario-alimentar-jgmq.onrender.com)** pelo celular ou pelo computador.
2. Crie uma conta com nome, usuário, e-mail e senha.
3. Se quiser, instale na tela inicial do celular: no navegador, use *Adicionar à tela inicial*. Ele abre como um aplicativo.

O app é gratuito. Ele fica hospedado num plano gratuito que "dorme" depois de um tempo sem acessos, então **o primeiro acesso pode levar até um minuto** para carregar. Depois disso, funciona normalmente.

## Funcionalidades

- **Calendário mensal**, com os dias que já têm registro marcados
- **Três períodos por dia** (manhã, tarde e noite), cada um com três tipos de entrada:
  - 🍽️ **refeição**
  - 🥪 **lanche**
  - 🍬 **belisco**, para aquilo que se come sem pensar e costuma ficar de fora das anotações
- **Alimentos com quantidade e unidade**, e um campo opcional de ingredientes para pratos preparados
- **Reordenar alimentos** arrastando
- **Foto da refeição**
- **Copiar uma refeição** para outro dia ou período, útil para o que se repete
- **Observação do dia**, para anotar contexto (um dia atípico, uma viagem)
- **Busca por alimento** em todo o histórico, mostrando em que dias e horários ele aparece
- **Exportação em PDF** de qualquer período, organizada por dia e por período
- **Login que dura 30 dias**, para o app instalado no celular não pedir senha toda hora
- **Painel de administração**, com um interruptor que define se novos cadastros precisam de aprovação

## Como funciona

```mermaid
flowchart LR
    U[Celular<br/>PWA] -- sessão Flask --> S[Flask + Gunicorn<br/>Render]
    S -- SQL --> D[(PostgreSQL<br/>Supabase)]
    S -- upload --> F[Supabase Storage<br/>fotos]
    S -- ReportLab --> P[PDF do período]
    G[GitHub Actions<br/>a cada 3 dias] -. mantém o banco ativo .-> D
```

- O backend em **Flask** serve as páginas e uma API JSON usada pelo JavaScript da tela.
- Cada usuário só enxerga os próprios registros: todas as consultas filtram pelo usuário da sessão.
- As tabelas e os índices são criados automaticamente ao iniciar o servidor.
- As senhas são guardadas com hash com "sal" (scrypt, do Werkzeug), e não com um hash simples.
- O PDF é montado com o **ReportLab**, seguindo a mesma organização da tela (dia → período → entradas), com cores diferentes para refeição, lanche e belisco. Todo texto digitado é escapado antes de entrar no PDF, para que algo como `alho <bastante>` não suma.
- Uma **tarefa agendada no GitHub Actions** consulta o banco a cada 3 dias, para o plano gratuito do Supabase não pausar o projeto por falta de uso.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | HTML (Jinja), CSS e JavaScript puro, PWA com service worker |
| Backend | Python 3.11 + Flask, servido pelo Gunicorn |
| Banco de dados | PostgreSQL hospedado no Supabase |
| Fotos | Supabase Storage |
| PDF | ReportLab |
| Hospedagem | Docker no Render |
| Automação | GitHub Actions |

## Autora

**Laura Radünz Pedro**, formada no Técnico em Informática Integrado ao Ensino Médio pelo IFPR – Campus Cascavel (2026).

[laurarp.dev@gmail.com](mailto:laurarp.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/lauraradunzpedro) · [GitHub](https://github.com/LauraRadunz)

---

© 2026 Laura Radünz Pedro. Todos os direitos reservados. O código-fonte não é público.
