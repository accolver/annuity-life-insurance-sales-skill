# Annuity & Life Insurance Sales Skill

A public Agent Skills package for licensed insurance agents and financial professionals who need compliant sales enablement for annuities, life insurance, retirement-income planning, discovery, suitability framing, objection handling, and client-meeting preparation.

[![skills.sh](https://skills.sh/b/accolver/annuity-life-insurance-sales-skill)](https://skills.sh/accolver/annuity-life-insurance-sales-skill)

## Install

```bash
npx skills add accolver/annuity-life-insurance-sales-skill -g
```

Install for a specific supported agent:

```bash
npx skills add accolver/annuity-life-insurance-sales-skill -g -a claude-code
npx skills add accolver/annuity-life-insurance-sales-skill -g -a cursor
npx skills add accolver/annuity-life-insurance-sales-skill -g -a codex
```

List skills in the repo:

```bash
npx skills add accolver/annuity-life-insurance-sales-skill --list
```

## What it helps with

- Prospecting and educational seminar prep
- Discovery and fact-finding questions
- Retirement paycheck-gap analysis
- Paychecks and Playchecks framing
- Suitability and documentation prompts
- Product-category positioning for annuities and life insurance
- QLAC, FIA, MYGA, SPIA, DIA, term, permanent life, and hybrid LTC conversation support
- Objection handling and follow-up language
- Policy review and servicing guidance

## Compliance posture

This skill is designed for **licensed insurance professionals**. It does not provide consumer financial advice, tax advice, legal advice, fiduciary advice, securities advice, carrier-specific illustrations, or underwriting decisions.

Users are responsible for following all applicable laws, state requirements, carrier rules, firm compliance procedures, NAIC suitability/best-interest standards, disclosure obligations, and licensing restrictions.

## Repository structure

```text
.
├── skills/
│   └── annuity-life-insurance-sales/
│       ├── SKILL.md
│       └── references/
│           ├── compliance-checklist.md
│           ├── fact-finding-questions.md
│           ├── objection-handling.md
│           └── product-positioning.md
├── marketplace/
│   └── listing-copy.md
├── chatgpt/
│   └── gpt-instructions.md
├── claude-project/
│   └── project-instructions.md
├── cursor/
│   └── install.md
├── copilot/
│   └── instructions.md
├── gemini/
│   └── gem-instructions.md
└── evals/
    └── smoke-tests.json
```

## License

MIT
