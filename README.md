### Hi, I'm Yugansh 👋

AI engineer who builds products that move business numbers. Final-year CS at CHARUSAT (graduating 2027) and Tech Intern at 72 Street AI, Mumbai.

#### What I've built

- 🚀 **Venty**: I started it from the first commit. It's a live AI stock-research assistant for Indian investors. I built it alone for its first 4 months, then with the team: the answer engine, evals, guardrails and the market data underneath.
- 💳 **[Recoup](https://github.com/YuganshThacker/recoup)**: an AI agent that wins back failed subscription payments on Razorpay APIs. In a 900-case simulation it recovered **75% of failed payments vs 52%** for the platform default, and every money action passes 9 compliance checks the AI cannot skip. *(Razorpay AI Buildathon)*
- 🧾 **[Payroll Preflight](https://github.com/YuganshThacker/payroll-preflight)**: checks every salary before payday: PF on the new ₹25,000 ceiling, the labour codes' 50% wage rule, ESI, TDS, bank details and bonus approvals. On three simulated 500-person companies it caught **308 of 308 planted errors with 1 false alarm**. An AI reads the approval emails, but every approval must quote the email and fixed rules decide, so spoofed approvers and prompt injection can't release money.
- 🧮 **[TrueCost](https://github.com/YuganshThacker/true-cost)** ([live calculator](https://yuganshthacker.github.io/true-cost/)): one honest yearly number for any loan, EMI, credit card, cash advance, SIP or mutual fund. A "10% flat" loan is really 17.9% a year; one "6% fee" cash advance costs merchants 29% to 320% a year; a 1% fund commission costs Rs 10.6 lakh on a 20-year SIP. XIRR, amortisation and Monte Carlo, checked against Razorpay's, Groww's and Excel's published examples.
- 🧩 **72 Street Studio**: a no-code builder where business teams describe a research assistant in plain English and get a working, tested one in 20 to 40 seconds.

#### How I work

- **Measure before scaling.** I stopped an AI fine-tune once I measured it would make answers only 1.6% faster, and shipped a cheaper fix instead.
- **AI proposes, rules decide.** Anything that touches money or compliance goes through checks the model cannot bypass.
- **Find what's broken first.** I audited 4,708 production questions and ranked the 9 root causes before fixing anything.

#### Open source

| Repo | What it does |
|---|---|
| [recoup](https://github.com/YuganshThacker/recoup) | Revenue-recovery agent with a policy engine, an audit trail and a controlled experiment behind every number |
| [payroll-preflight](https://github.com/YuganshThacker/payroll-preflight) | Pre-payday payroll audit: Indian statutory rules, evidence-checked AI reading of approvals, RazorpayX payouts that can't pay twice |
| [true-cost](https://github.com/YuganshThacker/true-cost) | What loans, EMIs, SIPs and fund fees really cost or earn per year: XIRR, No Cost EMI economics, Monte Carlo pricing, live calculator |
| [Stock-Data-Pipeline](https://github.com/YuganshThacker/Stock-Data-Pipeline) | Daily NSE + BSE market-data pipeline, plus an MCP server that gives AI assistants read-only market data |
| [bhavcopy-automation](https://github.com/YuganshThacker/bhavcopy-automation) | Daily NSE + BSE bhavcopy into Postgres with technical indicators |
| [ODOO-x-Amalthea-OneFlow](https://github.com/YuganshThacker/ODOO-x-Amalthea-OneFlow) | Plan-to-bill project management with profit per project, built in 24 hours at a hackathon |

**Stack:** Python · TypeScript · FastAPI · PostgreSQL · pgvector · OpenAI · Claude · Gemini · AWS · Docker

[LinkedIn](https://linkedin.com/in/yugansh-thacker-34740a28b)
