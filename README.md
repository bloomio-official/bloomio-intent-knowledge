# AmberKite Retention Marketing for Claude

`amberkite-retention-marketing` is a passive Claude Skill that teaches Claude how to interpret and apply AmberKite's `BrowseIntent` profile property.

It provides canonical signal semantics and overridable lifecycle-marketing playbooks. It contains no connector, executable code, credentials, customer data, scoring formula, or permission to inspect or change Klaviyo—or any other external system. Users connect and authorize the Klaviyo MCP separately.

## Install in Claude

**[Download the Claude skill](https://github.com/bloomio-official/bloomio-intent-knowledge/releases/latest/download/amberkite-retention-marketing-claude-v0.1.1.zip)**

1. Click the download link above. A file named `amberkite-retention-marketing-claude-v0.1.1.zip` will download. Do not unzip it.
2. In Claude, open **Customize > Skills**, then select **+ > Create skill > Upload a skill**.
3. Choose the downloaded ZIP and enable the skill.

Connect and authorize Klaviyo separately if you want Claude to work with your Klaviyo account.

## How it works with Klaviyo

Claude decides when the skill is relevant, reads its canonical guidance, and combines that context with information or actions available through the separately installed Klaviyo MCP.

The AmberKite skill interprets and advises. The Klaviyo MCP reads or changes Klaviyo only when the user's request and Klaviyo's own controls allow it. Installing this skill does not install Klaviyo access, grant permissions, or cause actions by itself.

## First test

Start with a read-only request:

> Confirm whether you can read a custom profile property named `BrowseIntent`. Do not change anything. Report the distinct values you can observe, including missing or unexpected values, and interpret them using AmberKite Retention Marketing.

Then test a recommendation:

> Recommend one campaign hypothesis for profiles whose `BrowseIntent` is `High`. Separate observed facts, canonical AmberKite meaning, and your recommendation. Do not make any Klaviyo changes.

## Repository structure

```text
bloomio-intent-knowledge/
├── skills/
│   └── amberkite-retention-marketing/
│       ├── SKILL.md
│       └── references/
│           ├── activation-playbooks.md
│           └── signal-contract.md
├── tests/
├── CHANGELOG.md
├── LICENSE
└── README.md
```

The files under `skills/amberkite-retention-marketing/` are the canonical knowledge source. The downloadable ZIP contains only that skill folder. The v0.1.1 ZIP is the exact user-tested and approved archive. The v0.1.0 release and asset remain available unchanged.

## Validate locally

From this repository:

```bash
python3 -m unittest discover -s tests -p 'test_*.py'
```

If `skills-ref` is installed:

```bash
skills-ref validate skills/amberkite-retention-marketing
```

## Support boundaries

- This repository covers AmberKite Browse Intent only.
- It does not cover AmberKite agents, automatic campaigns, or deprecated intent scoring.
- It does not bundle or operate the Klaviyo MCP.
- It is currently distributed and documented for Claude only.

## Sources

- [Bloomio whitepaper](https://bloomio.ai/whitepaper/browsing-intent-practical-shopper-intent-signal-ecommerce-phil-roselli-july-2026.pdf)
- [Bloomio Claude activation guide](https://bloomio.ai/blog/how-to-use-bloomio-with-claude-and-klaviyo)
- [Agent Skills specification](https://agentskills.io/specification)
- [Claude custom skills documentation](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)

## License

MIT. See [LICENSE](LICENSE).
