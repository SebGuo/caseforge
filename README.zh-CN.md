# CaseForge

**不公开原始资料，如何展示项目？**

[English](README.md) · [案例](EXAMPLES.md) · [评测](tests/USAGE.md)

<a href="https://sebguo.github.io/agent-skills/media/caseforge-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/caseforge-pro.png" alt="CaseForge Pro" title="CaseForge Pro"></a>

**[观看 30 秒演示 ↗](https://sebguo.github.io/agent-skills/#demo-caseforge-pro)**

> [!TIP]
> **[免费查看案例](EXAMPLES.md)**  
> 把获准公开的项目资料整理成案例  
> **[查看 CaseForge Pro · $14.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/caseforge-pro&utm_source=gh_case_zh_caseforge1)**

> 团队选择统一下载页，缺少转化数据，怎么写案例？

Explain the maintenance trade-off and the choice, leaving conversion unmeasured.

## 选择一个任务

| 技能 | 示例问题 |
|---|---|
| [caseforge](skills/caseforge/SKILL.md) | 团队选择统一下载页，缺少转化数据，怎么写案例？ |
| [dashboard-foundry](skills/dashboard-foundry/SKILL.md) | 两个区域转化分别为 1/2 和 9/98，总转化卡片是多少？ |
| [thesis-to-portfolio](skills/thesis-to-portfolio/SKILL.md) | 小组论文三个情景，个人后续六项压力测试，怎么公开介绍？ |

## 单独安装

```sh
npx skills add SebGuo/caseforge --skill caseforge
```

按上表替换技能名。也可将目标目录复制到项目的 `.agents/skills/`，在新会话中用脱敏数据测试。运行 `python3 tests/check.py` 检查文件，实际回答需单独评测。

[Sebastian Guo](https://sebguo.github.io/profile/) · [All collections](https://github.com/SebGuo/fintech-agent-skills) · [Test prompts](tests/routes.json)

我销售这些工具，通过推广链接完成符合条件的购买时，我可能获得佣金。

## 免费版许可

[免费版 caseforge 说明文件](skills/caseforge/SKILL.md) 采用 [Mozilla Public License 2.0](skills/caseforge/LICENSE)。本次授权仅适用于该文件，不包括 Pro 产品、其他技能及未附许可声明的历史版本。
