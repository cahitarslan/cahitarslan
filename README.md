**English** | [Türkçe](README.tr.md)

<img src="banner.png" alt="Cahit Arslan: AI integration, automation, .NET. I build software that solves problems for companies. Open source: payment-core, dayanak, aldanma, evrakci, plus more live demos." width="100%">

<p>
  <a href="https://cahitarslan.com"><img alt="cahitarslan.com" src="https://img.shields.io/badge/site-cahitarslan.com-e8894b?labelColor=12100e"></a>
  <a href="https://cahitarslan.com/en/blog/"><img alt="Blog" src="https://img.shields.io/badge/blog-cahitarslan.com%2Fen%2Fblog-e8894b?labelColor=12100e"></a>
  <a href="https://link.cahitarslan.com"><img alt="Links" src="https://img.shields.io/badge/links-link.cahitarslan.com-e8894b?labelColor=12100e"></a>
  <a href="https://www.linkedin.com/in/cahit-arslan/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-cahit--arslan-e8894b?labelColor=12100e"></a>
</p>

# Hi, I'm Cahit.

I build software that solves problems for companies: AI integration, workflow automation and .NET backends. I work from Ankara, on contract or on fixed-scope projects.

For two and a half years I worked on the backend of an enterprise financial management system at Paranumus. I shipped AI features that companies used every day: a parser that reads bank loan documents and loads the installment schedule into the system, an importer that sorts credit card statement lines into accounting accounts, and an AI financial analyst that turns a cash-flow period into concrete action steps. Around them I built credit and installment management, recurring transactions with business-day rules, more than 50 financial reports and live dashboards. I also cut bulk imports from minutes to seconds and moved more than 200 enterprise users to a new architecture without downtime.

Before that I worked as a Unity developer at Synesthesia Games and as a full stack developer at Kahraman Yazılım. That adds up to about four years of professional work. I studied Computer Engineering at Bülent Ecevit University and graduated first in my faculty.

## Featured: Payment Core

<a href="https://payment-core.cahitarslan.com/demo/"><img src="https://github.com/cahitarslan/payment-core/raw/main/docs/assets/demo.gif" alt="Payment Core live demo: the same payment is sent 20 times at once and money moves exactly once" width="100%"></a>

**Send the same payment 20 times at once. Money moves once.** A small payment core with a double-entry ledger, idempotency keys, row locks, payouts that survive a failing bank, an outbox and end-of-day reconciliation. .NET 10, PostgreSQL, RabbitMQ, OpenTelemetry. 87 tests against a real PostgreSQL.

<a href="https://payment-core.cahitarslan.com/demo/"><img alt="Try it live: payment-core.cahitarslan.com" src="https://img.shields.io/badge/Try_it_live-payment--core.cahitarslan.com-6cc0ae?labelColor=12100e"></a>
<a href="https://github.com/cahitarslan/payment-core"><img alt="Source code" src="https://img.shields.io/badge/Source_code-GitHub-e8894b?labelColor=12100e&logo=github&logoColor=white"></a>

## What I can build for you

- **AI integration.** Features that read documents, sort transactions and interpret your data: an installment schedule pulled out of a loan PDF, statement lines filed into the right accounts, cash flow turned into suggested actions. Fields the model is unsure about go to a person to confirm.
- **Workflow automation.** Recurring transactions, data imports, reports and dashboards that run on their own instead of being stitched together by hand in spreadsheets.
- **.NET backend and web.** APIs, integrations and data migrations, plus fast websites and admin panels for small businesses.

## Projects

Grouped the same way as on [cahitarslan.com/en/projects](https://cahitarslan.com/en/projects/): apps people use with real data, demos that show a skill, and benchmarks with open code and data, with games at the end. Apps, demos and benchmarks are all open source.

### 🟢 In use: apps running on real data

| Project | What it is | Measured |
|---|---|---|
| **[Aldanma](https://github.com/cahitarslan/aldanma)** · [**▶ live**](https://aldanma.cahitarslan.com) | An open-source scam checker for Türkiye. Paste a phone number, IBAN, link or a whole message and see how risky it is and how many people reported it. .NET 10, PostgreSQL. | 21 scam types; C# and JS engines agree on 304 test inputs |
| **[Evrakçı](https://github.com/cahitarslan/evrakci)** · [**site**](https://evrakci.cahitarslan.com) | A free Windows app for Turkish mediators. One form fills in every document of a mediation file and saves it as Word and UYAP (.udf). Client data never leaves the computer. .NET 10, WPF, AGPL-3.0. | 9 mediation types, 7 templates each |

### 🔵 Demos: built to show a skill, running on sample data

| Project | What it is | Measured |
|---|---|---|
| **[payment-core](https://github.com/cahitarslan/payment-core)** · [**▶ live demo**](https://payment-core.cahitarslan.com/demo/) | A small payment core: double-entry ledger, idempotent payments, safe payouts, outbox and reconciliation. .NET 10, PostgreSQL, RabbitMQ. | 87 tests; 20 identical requests, money moves once |
| **[Dayanak](https://github.com/cahitarslan/dayanak)** · [**▶ live demo**](https://dayanak.cahitarslan.com) | A self-hosted search box for company documents. Ask in Turkish, every sentence of the answer cites its source. With the default local model no data leaves the server. .NET 10, pgvector, Ollama / Claude / OpenAI. | 81% correct on a 1B model with 2 CPU cores; search finds the right passage for 36 of 36 questions |

### ⚪ Benchmarks: open code and data behind the blog posts

| Project | What it measures | Result |
|---|---|---|
| **[payment-failure-lab](https://github.com/cahitarslan/payment-failure-lab)** · [post](https://cahitarslan.com/en/blog/where-payment-systems-lose-money/) | Nine ways payment systems lose money, reproduced on a real PostgreSQL, measured and fixed. | Unprotected: 950 extra charges per 1,000 retries. Protected: 0 |
| **[agent-fanout-lab](https://github.com/cahitarslan/agent-fanout-lab)** · [post](https://cahitarslan.com/en/blog/one-agent-or-ten/) | The same work given to one AI agent and to 3, 5 and 10 parallel workers. | 2.7x faster on simple work; on a code review split workers found 4.8 of 10 bugs, one agent 8.4 |
| **[turkish-token-cost](https://github.com/cahitarslan/turkish-token-cost)** · [post](https://cahitarslan.com/en/blog/turkish-token-cost/) | The same text in Turkish and English. | Turkish takes 1.43 to 1.94 times the tokens |
| **[grounded-qa-benchmark](https://github.com/cahitarslan/grounded-qa-benchmark)** · [post](https://cahitarslan.com/en/blog/ai-without-sources-quotes-old-law/) | Turkish consumer law questions, asked from memory and grounded in the law. | Grounded, wrong answers dropped to zero |
| **[dev-benchmarks](https://github.com/cahitarslan/dev-benchmarks)** | Reproducible .NET and database measurements. | 1M rows into PostgreSQL: 10 min 23 s with EF Core SaveChanges in a loop, 5.5 s with binary COPY |

### 🎮 Games: live in the stores

<img src="https://cahitarslan.com/img/oyunlar/jetjam-icon-v2-192.webp" alt="" width="64" height="64" align="left">

**[Jet Jam: Plane Puzzle](https://arengames.net/games/jetjam/)** · Aren Games · Android and iOS  
Clear the jammed airport in the right order, board passengers of the same colour and get every plane in the air. 50 cities, 500 levels, 14 languages. Free. I developed it in Unity and shipped it to both stores on 30 November 2026.

<a href="https://play.google.com/store/apps/details?id=com.arengames.jetjam"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google_Play-Jet_Jam-6cc0ae?labelColor=12100e&logo=googleplay&logoColor=white"></a>
<a href="https://apps.apple.com/app/jet-jam-plane-puzzle/id6834893118"><img alt="Download on the App Store" src="https://img.shields.io/badge/App_Store-Jet_Jam-6cc0ae?labelColor=12100e&logo=apple&logoColor=white"></a>

More background is on the [blog](https://cahitarslan.com/en/blog/). My repositories from 2021-2022 are kept as a read-only learning archive.

## Other work

- **[Mega İnşaat & Emlak](https://megainsaatemlak.com)**: website for a construction, interior design and real estate firm in Ankara, with a cost calculator, construction progress tracking and a one-tap WhatsApp quote request.
- **[I Bring The Chaos](https://store.steampowered.com/app/2674230)**: a 2D action RPG released on Steam on 5 January 2024. I wrote its gameplay systems in Unity.

## Stack

**Backend:** C#, ASP.NET Core, EF Core, SQL Server, T-SQL, PostgreSQL, Redis  
**Architecture:** microservices, RabbitMQ, Kafka, CQRS, Clean Architecture, Saga and Outbox  
**AI:** OpenAI and Anthropic APIs, OCR and LLM document parsing  
**Delivery:** Docker, Kubernetes, GitHub Actions, Azure DevOps, OpenTelemetry, Grafana  
**Front end:** React, TypeScript, Astro

## Get in touch

Tell me the problem and we'll work out the solution together.

[cahitarslan.com](https://cahitarslan.com) · [Blog](https://cahitarslan.com/en/blog/) · [link.cahitarslan.com](https://link.cahitarslan.com) · [contact@cahitarslan.com](mailto:contact@cahitarslan.com) · [LinkedIn](https://www.linkedin.com/in/cahit-arslan/)
