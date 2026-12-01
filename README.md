# PLCY Gateway

**The open-source data plane for the PLCY AI gateway.**

> **Status: not yet released.** This repository holds no gateway code today. The open-source release is planned to follow PLCY V1, which is planned for Q1 2027, after a code review. Watch this repository to be notified when the code lands.

## What PLCY is

PLCY is an AI gateway with security built in. Your application sends its LLM requests to one endpoint. PLCY routes them to the model provider, protects sensitive data on the way, and records what it enforced.

**Protect every AI request. Prove what was enforced.**

## What will be open source

The **data plane**: the part of PLCY that your prompts and responses pass through. You should be able to read the code that handles your data.

Planned scope for the first release:

| Capability | What it does |
|---|---|
| Model routing | One endpoint for OpenAI, Claude, Gemini and other LLMs |
| PII and secrets protection | Detects sensitive data in a request, then redacts, masks, tokenizes or blocks it by policy |
| Policy enforcement | Applies your rules to every request, for every model |
| Decision Receipts | A verifiable record of what was enforced on each request |

The hosted **control plane** (dashboard, projects and API keys, usage and budgets, plans and billing) is the PLCY Cloud service and is not part of this repository.

Scope may change before release. This page will be updated when it does.

## License

The data plane is planned for release under the [Apache License 2.0](LICENSE).

## Timeline

See [ROADMAP.md](ROADMAP.md). Dates are plans, not commitments.

## Get early access

- **Hosted gateway:** join the waitlist at [plcy.app](https://www.plcy.app/).
- **Open-source release:** click **Watch** on this repository, or email info@plcy.app.

## Contributing

Contributions will open with the first code release. Until then, questions and feedback are welcome at info@plcy.app.

---

© 2026 PLCY, Inc. PLCY™ is a trademark of PLCY, Inc.
