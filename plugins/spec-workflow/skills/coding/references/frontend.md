# 前端团队规约

既有 Vue/React 项目的版本、组件和工具链优先。新 Vue 项目沿用 techplayweb：Vue 3 + script setup/TypeScript strict、Vite 4、Element Plus、Pinia、Vue Router 4 history、Sass、axios、dayjs、vue-i18n、npm，Node 版本遵循项目约束。不要为单个问题额外引入依赖。

- 目录沿用 api / stores / components / views / hooks / utils / routers / styles，按业务域组织；已有 `@` 别名继续使用。
- props/emits 类型清晰，不改 prop，不用 var；类型检查不能靠关闭规则掩盖。API 请求和响应使用明确类型。
- 请求复用 `@/api` 的 http 封装；鉴权、401、统一错误提示由项目拦截器处理。
- `VITE_*` 会进入浏览器包，只放公开配置，不能放服务端密钥；用户凭证使用项目既有授权链路。
- 颜色、间距、字体等复用项目设计 token；缺失时按现有 DESIGN.md/token 约定最小补齐，不另建主题平台。
- 复用 ESLint/Prettier/Stylelint、既有测试和构建命令；不关闭类型检查或跳过失败用例。
- 测逻辑、store、hooks 和关键交互；真实页面用 Playwright MCP。本步相关单测必须运行并通过，验证命令以项目约定为准。
- 标签、键盘操作、响应式布局满足本次交互需求；XSS、鉴权和敏感信息检查聚焦实际变更路径。
