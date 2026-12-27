# Spec Workflow

客服研发团队的 Codex 插件，包含三个 Skills。

- `coding` 用实施 Spec 拆分任务，每步实现后交由人工检查。
- `code-review` 按需求、当前代码和团队规约审查改动。
- `local-self-test` 生成自测用例，使用项目已有的浏览器工具和 MCP 实测并回填结果。

## 安装

在 Codex 插件目录选择 **Add plugin marketplace**，填入 `https://xxh.pookgitlab.com/customer-service/spec-workflow.git`，Git ref 填 `main`。添加后从「客服研发 Codex 插件」安装 **Spec Workflow**，再开一个新聊天。也可以用 CLI。

```bash
codex plugin marketplace add https://xxh.pookgitlab.com/customer-service/spec-workflow.git --ref main
codex plugin add spec-workflow@customer-service-codex
```

安装和更新使用当前设备的 GitLab 读取凭证。浏览器、数据库和日志接入沿用各项目已有的工具和授权。

## 使用

在聊天输入框输入 `$`，选择已安装的技能 `spec-workflow:coding`、`spec-workflow:code-review` 或 `spec-workflow:local-self-test`。如果项目里还保留同名的本地技能，可以按 `spec-workflow:` 前缀选中团队插件提供的版本。

## 更新

维护者修改插件内容后更新 `plugins/spec-workflow/plugin.json` 的版本号，将变更合入 `main`。Codex 启动时会后台检查。需要立即刷新时运行下面的命令，再开一个新聊天。

```bash
codex plugin marketplace upgrade customer-service-codex
```
