# Spec Workflow

客服研发团队的 Codex 插件，包含三个 Skills。

- `coding` 用实施 Spec 拆分任务，每步实现后交由人工检查。
- `code-review` 按需求、当前代码和团队规约审查改动。
- `local-self-test` 生成自测用例，使用项目已有的浏览器工具和 MCP 实测并回填结果。

## 安装

### 通过 Codex 界面安装

1. 在 Codex 插件目录中选择 **Add plugin marketplace**。
2. 在仓库地址栏填入 `https://github.com/MrZhang-jh/spec-workflow.git`，在 **Git ref** 中填入 `main`。
3. 添加后，从「客服研发 Codex 插件」中安装 **Spec Workflow**，然后新建聊天。

### 通过命令行安装

```bash
codex plugin marketplace add https://github.com/MrZhang-jh/spec-workflow.git --ref main
codex plugin add spec-workflow@customer-service-codex
```

安装完成后，新建聊天即可使用插件。

如果 [GitHub 仓库](https://github.com/MrZhang-jh/spec-workflow) 设为私有，请确保本机 Git 在安装和更新时有仓库读取权限。浏览器、数据库和日志接入沿用各项目已有的工具和授权。

## 使用

在聊天输入框输入 `$`，选择已安装的技能 `spec-workflow:coding`、`spec-workflow:code-review` 或 `spec-workflow:local-self-test`。如果项目里还保留同名的本地技能，可以按 `spec-workflow:` 前缀选中团队插件提供的版本。

## 更新

维护者修改插件内容后更新 `plugins/spec-workflow/plugin.json` 的版本号，将变更合入 `main`。Codex 启动时会后台检查。需要立即刷新时运行下面的命令，再开一个新聊天。

```bash
codex plugin marketplace upgrade customer-service-codex
```
