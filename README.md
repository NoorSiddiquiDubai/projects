# Projects

Live websites and products I've built and run for my own ventures. Most of the code is private because it runs real businesses; this page shows the work itself. Every site below is live, and each screenshot was taken from the live site in October 2026.

Since January 2021 I've managed hosting for these sites myself through a WHM/cPanel account. Newer products, such as [IZN AI](https://github.com/NoorSiddiquiDubai/izn-ai) and the Agro National trade CRM, run on separate Linux servers with their own deploy pipelines.

---

## Vidharthi Sewa Jan Kalyan Samiti — [vsjksb.world](https://vsjksb.world)

![vsjksb.world](vsjksb.jpg)

Website for an FCRA-registered NGO in Bhopal that has run schools, skills training and welfare programmes since 1989.

- Custom JavaScript front end, not a page builder
- Registration and compliance numbers up front (FCRA, 12A/80G, CSR-1, NGO Darpan), plus transparency pages, so donors and CSR teams can check the organisation before they give
- Programmes, impact and "get involved" sections, a donate flow, a live updates strip and an "Ask about us" assistant

## Agro National — [agronational.ae](https://agronational.ae)

![agronational.ae](agronational.jpg)

Dubai-based B2B trader of fertilizers and agri-chemicals (DAP, Urea, MOP and more) for buyers across the Middle East and Africa.

- WordPress, Elementor and WooCommerce: product catalogue and a "Get a Quote" flow
- WhatsApp contact and Google Site Kit analytics
- Behind the website: a private trade CRM that brings email, web-form and WhatsApp leads into one queue, with AI-drafted replies that a person approves before anything is sent

## eTaxDial — [etaxdial.com](https://etaxdial.com)

![etaxdial.com](etaxdial.jpg)

Business, tax and legal-compliance guides for India, the UAE and the US: company registration, GST and VAT, MSME, PAN, trademarks, export-import registration.

- WordPress publication with categories, a live-updates ticker and author pages
- I write many of the articles myself

## Roshan — [roshantax.com](https://roshantax.com)

![roshantax.com](roshantax.jpg)

Self-serve legal, tax and compliance services for Indian companies: incorporation, income-tax filing, GST, trademarks and accounting.

- WordPress and Elementor, service pages, appointment booking and an expert call line

## Tripvizer — [tripvizer.com](https://tripvizer.com)

![tripvizer.com](tripvizer.jpg)

Tour-package site for trips to Nepal, Sri Lanka, Bhutan and the Maldives.

- WordPress with a travel-booking plugin: trip search by activity, budget, destination and duration
- Customer login and sign-up, destination and tour-type pages, blog

## Aramco India — [aramcoindia.com](https://aramcoindia.com)

![aramcoindia.com](aramcoindia.jpg)

Corporate site for my New Delhi trade company: commodity sourcing (agri products and fertilizers), training and recruitment, and an online payment page.

- WordPress and Elementor, enquiry flow, blog and updates

---

## Open-Source Engineering & Automation Stack

Behind these live businesses is a set of open-source, evidence-first tools and playbooks I publish and reuse across ventures and client engagements:

| Repository | Purpose | Connected Ventures |
|---|---|---|
| [`multimodal-compliance-auditor`](https://github.com/NoorSiddiquiDubai/multimodal-compliance-auditor) | Deterministic PDF/Image OCR & rule engine for FDA 21 CFR, UAE MoIAT, EU EFSA, and UN GHS Agro-Chemical labels | Agro National, Aramco India, eTaxDial, IZN AI |
| [`sovereign-ai-agent-engine`](https://github.com/NoorSiddiquiDubai/sovereign-ai-agent-engine) | Self-hosted multi-tenant HITL workflow engine (Ollama + SQLite + signed webhooks + Operator Console) | Agro National, RoshanTax, Tripvizer, Aramco India |
| [`ai-agent-working-contract`](https://github.com/NoorSiddiquiDubai/ai-agent-working-contract) | Evidence-first `AGENTS.md` contract, reviewer playbook, zero-dependency CLI auditor, and reusable GitHub Action | All repositories & client codebase audits |
| [`devops-case-studies`](https://github.com/NoorSiddiquiDubai/devops-case-studies) | 6 sanitized production DevOps case studies (CI/Playwright, blue/green, RAID-6 rescue, EC2 cutover, secret scanning, Ollama hardening) + reusable shell scripts | Production Linux servers & client rescues |
| [`izn-ai`](https://github.com/NoorSiddiquiDubai/izn-ai) | Public overview, privacy architecture, security policy, roadmap, and beta issue tracker for IZN AI | IZN AI (UAE & GCC) |

```mermaid
flowchart LR
    WEB["Live Ventures (Agro National · eTaxDial · RoshanTax · Tripvizer · Aramco India · VSJKSB)"]
    WEB --> ENGINE["sovereign-ai-agent-engine (HITL Intake & Approvals)"]
    WEB --> COMP["multimodal-compliance-auditor (FDA / MoIAT / EU / GHS)"]
    ENG["ai-agent-working-contract (Honest Audit CLI & Action)"] --> ENGINE & COMP
    OPS["devops-case-studies (Hardening & Zero-Downtime Ops)"] --> ENGINE & COMP
    COMP --> IZN["IZN AI (Private UAE/GCC Platform)"]
```

---

## Work with me

I build websites, B2B CRMs, self-hosted AI automation, and hardened Linux infrastructure for trading companies and regulated businesses, and I run them in production.

- **LinkedIn:** [linkedin.com/in/nooruddinsiddiqui](https://www.linkedin.com/in/nooruddinsiddiqui)
- **Central Directory & Fixed-Price Packages:** [linktr.ee/noorsiddiqui](https://linktr.ee/noorsiddiqui)
- **Email:** [hello@al-izn.com](mailto:hello@al-izn.com)

