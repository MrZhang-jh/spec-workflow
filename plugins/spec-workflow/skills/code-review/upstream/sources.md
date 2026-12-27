# 来源与适配

2026-11-28 核实上游 `main` 后固定版本，日常审查使用本地文件，不临时升级。

| 来源 | 固定 commit | 引入内容 |
|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC/tree/4adeee6732a12d1540f49a4d50a38ce8c97f9a53)（原 everything-claude-code） | `4adeee6732a12d1540f49a4d50a38ce8c97f9a53` | [agents/code-reviewer.md](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/agents/code-reviewer.md) → [ecc/code-reviewer.md](ecc/code-reviewer.md) |

上游提交时间为 2026-11-20T01:13:45Z。审查定义及 [MIT LICENSE](ecc/LICENSE) 保留原文，未引入其他 skill、agent 或整套 ECC 插件；原文件是 agent 定义，本地 [SKILL.md](../SKILL.md) 将其适配为一个独立技能。

## 适配边界

- 保留读取上下文、证据过滤、排除常见误报、合并同类问题及允许零问题的方法。上游的置信度数字不作为伪精确评分；不确定的猜测也不能仅通过降低等级进入确定问题列表。
- 触发由用户的审查意图决定，替代上游“每次代码变化必须调用”的要求；`model`、`tools` 元数据不绑定本地模型或工具，也不要求创建子 agent。
- 通用清单按具体路径与技术栈使用，不套用固定行数、层数或默认缓存、限流、不可变等要求。严重程度依据实际影响；规范依据共享团队文件及项目 `AGENTS.md`，不使用 ECC 的前端或 Java 编码规范。
- 输入扩展为用户指定范围或未提交改动（含新文件），保留当前工作区状态；不自动审查最近五次提交。输出改为简洁中文的范围、问题与验证结论，不要求统计表和额外报告。
- 单测交付证据、审查中的针对性验证、独立环境测试分别按本次任务需要处理，不将 review 变成重新执行整个编码流程。

代码审查入口和 `coding` 同属一个插件，前端和 Java 规约通过相对链接共享。

更新时同时核实上游 commit、许可、适配边界及共享引用；不自动扩大审查范围。
