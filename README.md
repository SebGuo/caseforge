# CaseForge

**What can you show without sharing the original files?**

[简体中文](README.zh-CN.md) · [Examples](EXAMPLES.md) · [Test guide](tests/USAGE.md)

> A team chose a shared download page over separate regional pages. No conversion data. Write a case.

Explain the maintenance trade-off and the choice, leaving conversion unmeasured.

## Pick a task

| Skill | Try asking |
|---|---|
| [caseforge](skills/caseforge/SKILL.md) | A team chose a shared download page over separate regional pages. No conversion data. Write a case. |
| [dashboard-foundry](skills/dashboard-foundry/SKILL.md) | Two regions convert 1/2 and 9/98. Specify the total conversion tile. |
| [thesis-to-portfolio](skills/thesis-to-portfolio/SKILL.md) | A group thesis used three scenarios. I later ran six stress tests. Write a public abstract. |

## Install one skill

```sh
npx skills add SebGuo/caseforge --skill caseforge
```

Replace the slug with any linked name. Alternatively, copy its folder into `.agents/skills/` and start a fresh session with redacted input. Run `python3 tests/check.py` to verify files. Grade agent responses separately.

[Sebastian Guo](https://sebguo.github.io/profile/) · [All collections](https://github.com/SebGuo/fintech-agent-skills) · [Test prompts](tests/routes.json)
