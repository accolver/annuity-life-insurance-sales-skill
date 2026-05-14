# GitHub Copilot / Repository Instructions

For Copilot-style environments, add the following to repository instructions or agent custom instructions:

> When the user asks for annuity, life-insurance, retirement-income, suitability, discovery, objection-handling, or policy-review support, use the Annuity & Life Insurance Sales skill from this repository. Treat outputs as licensed-professional sales enablement only. Do not provide consumer financial, tax, legal, fiduciary, securities, carrier-specific illustration, or underwriting advice. Ask for missing facts, document suitability caveats, and use balanced disclosure-aware language.

If the environment supports `npx skills`, install with:

```bash
npx skills add accolver/annuity-life-insurance-sales-skill -g -a github-copilot
```
