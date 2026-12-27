# 来源与适配

2026-11-28 从上游 `main` 核实最新提交后引入；执行任务时使用这些固定版本。上游文件除 `SKILL.md` 改名为 `guide.md` 外，正文逐字保留；本地组合规则集中在 [编码入口](../SKILL.md)。

| 来源 | 固定 commit | 引入内容 |
|---|---|---|
| [github/spec-kit](https://github.com/github/spec-kit/tree/f2010547121b3351e4923fe467205079e4593a32) | `f2010547121b3351e4923fe467205079e4593a32` | 官方 lean preset 的 `presets/lean/commands/speckit.tasks.md` → `spec-kit/planning.md` |
| [obra/superpowers](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7) | `22f0b463e7a5e579904dd6211a520321035526f7` | `skills/writing-plans`、`skills/test-driven-development`、`skills/systematic-debugging` → 同名本地目录 |

各仓库的 MIT LICENSE 保留在 [Spec Kit LICENSE](spec-kit/LICENSE) 和 [Superpowers LICENSE](superpowers/LICENSE)。Superpowers 三个目录内的附属文件一并保留，避免参考链接断裂；不引入整套插件或执行器。

插件在 `skills/coding` 维护编码入口、共享规约和参考资料，代码审查入口直接引用这里的规约。

## 本地组合

- **Spec Kit**：复用依赖排序和带文件路径的任务清单；输入映射到需求／技术方案、规约和当前代码，输出映射到一份 Spec 总览及每步实施文档，总览默认保存为与工作区最外层 `.codex` 同级的 `docs/<任务名>/<任务名>Spec.md`，步骤文档放在同一任务目录。没有安装 `.specify` 运行时，也不要求额外 constitution、plan、tasks 文档。
- **writing-plans**：复用文件定位、接口约定、可验证增量和自检方法。本地模板将纲领与进度放在总览，实施要点与执行留痕放在各步文档；Task 内完成 TDD，Task 之间等待人工检查。默认路径、模板头、执行方式选择及自动提交不适用。
- **TDD**：保留先观察失败再实现的方法及测试质量参考；保护已有／用户代码，不能照搬删除重写。每步验证受影响项目／模块的相关单测与必要检查，最后一步做受影响项目整体回归；所有已观察的失败如实报告。
- **排障**：保留根因调查、对照、假设验证和修复四阶段；预期 TDD 红灯不启动排障。TDD 和完成验证依赖由本地入口提供，`writing-skills` 仅为原文出处。多层防御、日志、辅助脚本按实际需要和团队规约选用，不引入重复校验或新流程。

`find-polluter.sh` 是 npm 测试污染定位辅助脚本，会忽略测试退出码；运行前应确认待检查产物不存在。其“未发现污染”不代表测试通过。`condition-based-waiting-example.ts` 是依赖上游 Lace 类型的示例，按需参考，不作为本项目可直接运行的工具。

## 团队规约与模板

- `references/frontend.md` 来自原 `.codex/skills/shipyard/references/frontend.md`，仅将旧 workflow 覆盖率链接改为本步单测和项目验证要求。
- `references/Java开发规约.md` 原样迁入最外层 `.codex/skills/shipyard/references/java.md` 的当前内容，不采用子工程的旧副本。
- `assets/spec-template.md` 定义总览的目标、步骤索引、状态与人工检查结果；`assets/step-template.md` 定义各步实施要点、实际验证和检查记录。同一步返工续写原步骤文档，不另建交接文件或运行状态系统。
- 未引入 ECC；前后端规范以项目 `AGENTS.md` 和这里保留的团队规约为准。

更新上游时重新核实 commit、许可与附属引用，并复核本地输入输出映射、逐步停止和已有代码保护规则。
