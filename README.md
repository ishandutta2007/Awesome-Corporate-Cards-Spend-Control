# Awesome-Corporate-Cards-Spend-Control

## Top Corporate Cards & Spend Control Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Card Issuance, Policy Enforcement & Self-Hosted Spend Guardrails*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Cards & Spend Control**. These tools help organizations issue cards, enforce spending policies, and automate expense reconciliation—covering everything from all-in-one commercial platforms with free tiers to open-source gateways that put guardrails around AI agent spending.

**Examples** include Ramp, Brex, Mercury, Stripe Issuing, and agent-bouncer (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted spend control, open-source policy enforcement, and community-driven financial guardrails—ideal for teams seeking data sovereignty, avoiding per-user SaaS fees, and maintaining full control over approval logic and audit trails. The open-source landscape is genuinely functional but bifurcated: **agent-bouncer** provides tamper-evident policy enforcement for AI agent spending , **spendcoder** turns card exports into GL-coded transactions with audit trails , and **tally** offers a local-first CLI for categorizing and visualizing spending .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Ramp](https://ramp.com/)**  
  **The controller stack: spend control, close automation, and the deepest ERP coverage.** **Free: $0/user/month** with unlimited cards, expense policy enforcement, auto-receipt collection, and QuickBooks/Xero integrations . **Plus: $15/user/month** adds AI-driven expense reviews, NetSuite/Sage Intacct integrations, multi-entity support, and batch payments . **Eligibility**: U.S.-registered business with at least **$25,000 in a linked U.S. business bank account**; corporate-liability charge card with no personal guarantee . Best for finance teams wanting the most automated close workflow and ERP sync.

- **[Brex](https://www.brex.com/)**  
  **The consolidation play: cards, cash, bill pay, and travel on one platform.** **Essentials: $0/user/month** with global card acceptance, one local card program, and AI-powered custom rules . **Premium: $12/user/month** adds multiple expense policies, dynamic approval chains, and multi-entity support . **Eligibility**: U.S. EIN, U.S. incorporation and operations; funding and revenue requirements vary by payment terms . **Capital One completed its acquisition of Brex on April 7, 2026**, so roadmap risk is part of the decision . Best for global teams wanting high limits and startup-friendly underwriting.

- **[Mercury](https://mercury.com/)**  
  **Banking-first: cards and bank accounts in one platform.** **Mercury IO** combines unlimited **1.5% cashback** with employee cards, merchant restrictions, spending limits, receipt policies, and accounting integrations . **No personal guarantee**; eligibility based on Mercury financials, with **$15,000 balance unlocking 30-day repayment terms and higher limits** . **Trade-off**: spending controls are more basic than Ramp or Brex; best if your primary goal is cards tied to your banking . Best for early-stage startups wanting simplicity and consolidated banking.

- **[Stripe Corporate Card](https://stripe.com/issuing)**  
  **Free corporate card exclusively for Stripe customers.** **No annual fees, no setup fees, no foreign transaction fees, no late fees**. **Unlimited 1.5% cash back** on all purchases. **Zero cost for employee and virtual cards** via Stripe Issuing. Customizable spending limits, merchant category controls, and real-time visibility. **Charge card only**—must pay balance in full monthly; Stripe auto-debits your bank account. Best for existing Stripe customers wanting a free card integrated into their payment stack.

- **[Rippling Corporate Cards](https://www.rippling.com/)**  
  **Cards integrated into a unified HR, IT, and Finance platform.** Starting at **$8 per user/month** for the core platform. Rippling combines corporate cards with payroll, devices, and app management—managing employee spending alongside HR operations. Best for companies already using Rippling for HR who want spending controls without a separate vendor.

- **[Navan](https://navan.com/)**  
  **All-in-one travel and expense platform with corporate cards.** Combines corporate cards with travel booking, expense automation, and spend management. Positioned for companies wanting to consolidate travel and expense under a single platform.

## Open-Source GitHub Projects

- **[agent-bouncer](https://pypi.org/project/agent-bouncer/)**  
  **The most security-focused open-source spend control gateway for AI agents.** **Policy enforcement point** that sits between an agent and any payment rail, blocks transactions violating a declarative policy, and writes a **tamper-evident, signed audit log** of every decision . **Never custodies funds**—emits a signed authorization; something else settles the payment . **Mandatory per-transaction cap**—there is no unlimited rule set . **Denylist always wins**; missing allowlist is not a constraint; **currency mismatch is denied** . **Approval thresholds** with role-based approvers (`finance`) . **Time windows** (days, hours, timezone) . **CONNECT tunnels denied by default**—inside a TLS tunnel it sees only a hostname, no amount or intent . **Best for teams deploying AI agents** that need enforceable spending limits and audit trails before letting agents transact autonomously.

- **[spendcoder](https://github.com/ansh-shah/spendcoder)**  
  **The most audit-focused open-source tool for coding corporate card exports.** **MIT licensed**, Python CLI . **Turns a corporate-card export into GL-coded transactions** using your categories, rule matrix, and vendor overrides . **Code handles arithmetic and eligibility**; small bounded questions (category, which matching rule, review flags) go to a decision model . **Every row gets an audit trail**; uncertain rows go to a review queue . **Built around Airbase exports**—other exports need column mapping . **Mock backend runs offline**; live runs contact OpenRouter and incur charges . **Best for finance teams wanting month-end card coding acceleration** with auditability—not a card issuer, but a reconciliation layer.

- **[tally](https://github.com/davidfowl/tally)**  
  **The most developer-friendly local-first CLI for spending analysis.** **Custom tags for merchants** (`business|reimbursable`, `entertainment|recurring`) with CLI filtering (`tally explain --tags business`) and UI clickable badges . **Interactive charts**: monthly spending trend (bar), category breakdown (pie), category trends (stacked area) . **Developer mode** with separate CSS/JS output for customization without regenerating reports . **Simplified setup** (`tally init` creates `./tally` directory); **removed built-in merchant rules**—you control all categorization . **Cross-platform install** (Linux/macOS script, Windows PowerShell) . **Best for developers and technical users** wanting a lightweight, local spending analysis tool they can customize and extend .

- **[Quarter](https://github.com/quarterso/quarter)**  
  **Pre-release open-source spend control gateway for AI agents.** **Holds worst-case cost of a call**, checks against caps, forwards with the agent's own vendor key (never stored), records real cost per agent/task/customer, and gives finance a dashboard, approvals, and a month-end journal . **Spending caps** with configurable limits (default $100/month) . **Human approvals** for over-cap or payee-rule matches . **Tamper-evident ledger**. **Shadow mode** logs `would_hold` rows without blocking . **Critical caveat**: without agent keys, the gateway refuses to listen beyond localhost . **Best for teams wanting a self-hosted spend gateway** with a path to production—but validate pre-release stability first.

### Additional Strong Open-Source Options

- **cost-control-plane** — **Unified budget management and policy evaluation service** for query-time costs (Cost Coach) and infrastructure costs (Cost Enforcer) . **Multi-dimensional budgets** (query, infrastructure, aggregated) with real-time checks, spend tracking, and configurable enforcement actions (alert, throttle, block) . **Prometheus metrics** for budget utilization and policy evaluations . **Best for platform teams** wanting a policy engine for infrastructure spend—not a corporate card tool, but a reference for budget enforcement architecture .
- **12Bucks** — **Django-based finance app for freelancers and small businesses** with income/expense tracking, receipt uploads, and PDF export . **MIT licensed** . **Best for solo operators** needing basic expense tracking without corporate card features .
- **ExpenseTrace** — **Privacy-focused expense tracking** with local SQLite storage, CSV/JSON import, and regex-based auto-categorization . **MIT licensed**, Go . **Best for individuals** wanting local-first expense management without bank connections .

**Frameworks for building custom systems**: Choose **agent-bouncer** for enforceable AI agent spending guardrails with tamper-evident audit logs , **spendcoder** for GL-coding card exports with a review queue , and **tally** for local spending analysis. For infrastructure budget enforcement, **cost-control-plane** provides a policy evaluation architecture.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Corporate card and spend control platforms handle payment credentials, employee PII, and financial transactions; enforce PCI DSS compliance, least-privilege card controls, and **never store raw card numbers**—agent-bouncer explicitly refuses to custody funds .
- **The corporate card itself cannot be open-sourced.** Issuing cards requires banking partnerships and regulatory compliance—Stripe Issuing, Brex, and Ramp provide the rails. **Open-source projects handle the layers around the card**: AI agent spending guardrails (agent-bouncer, Quarter), GL coding and reconciliation (spendcoder), and local spending analysis (tally). **Pricing varies significantly**: Ramp Free is $0/user with unlimited cards but requires **$25K in a linked U.S. bank account** , Brex Essentials is $0 with U.S. incorporation requirements , and Mercury IO requires **$15K balance** for 30-day terms . **Capital One acquired Brex in April 2026**—roadmap risk is real . **Quarter is pre-release**—validate stability before production . **Validate whether you need a managed card platform (Ramp, Brex, Mercury) or open-source spend layers (agent-bouncer, spendcoder)** before committing.

---

**Made for finance teams, operations leaders, and developers building spend control infrastructure.**  
Let's make corporate cards and spend control more open, auditable, and agent-safe.
