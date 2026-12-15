# IMSM-PIS: Intelligent Mining Safety Management and Predictive Intelligence System

**Status: Phase 1 (Discovery) complete as a draft. No source code exists yet. Nothing is implemented or verified.**

Work proceeds one phase at a time with an approval gate after each (see `docs/PROJECT_OVERVIEW.md`).

## Repository layout
- `docs/` project documents (requirements, architecture, security, governance, registers)
- `CHATGPT_HANDOFF_REPORT.md` current status for independent review
- `.env.example` safe configuration template (no real secrets)
- `.github/pull_request_template.md` required pull-request content

## Rules
- Never commit secrets. Real `.env` files are git-ignored.
- `main` should be a protected branch with pull-request review (set this in GitHub settings, see `docs/DEPLOYMENT_GUIDE.md`).
- No production deployment, permission change or destructive migration without explicit owner approval.
