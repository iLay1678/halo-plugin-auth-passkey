# Halo 2.28.0 兼容性验收

日期：2026-12-26。版本：3.0.0（最低 Halo 版本提升为 2.28.0，旧 Halo 继续使用相应旧版插件）。未修改通行密钥的 RP、签名、挑战校验、会话或权限语义；修复登录页独立按钮的事件绑定，避免把 Event 当成 HTML 元素。

## 构建和产物检查

- Java 21、Gradle 9.4.0、pnpm 10.12.4；`pnpm install --frozen-lockfile` 成功；Halo SDK、API client、components、ui-shared、bundler-kit 和 design-tokens 使用正式版 2.28.0，无预发布包地址。
- `gradle build` 成功（Java 6 个、Vitest 11 个测试）；UI vue-tsc、Oxlint、ESLint、Vite 构建通过。登录测试覆盖两种入口（登录方式链接、独立提交按钮）及 remember-me 两种状态，保留 OIDC 回跳参数。
- JAR ZIP 完整性检查通过。内含 `ui/ui-plugin.json`，格式为 ESM，并包含入口及 CSS。构建器报告 Vue 3.5.41、Axios 1.20.0、Halo UI shared/components 2.28.0 与宿主快照一致。JS 产物无 CommonJS require 调用。
- UI 产物的 CSS 均在 `@layer halo-plugins.auth-passkey` 内，无宿主 token 重定义、全局根元素/通配规则、全局 keyframes/font-face/property。登录片段样式同样使用插件独立层。
- 本次本地验收 JAR：`plugin-auth-passkey-3.0.0.jar`，3,110,011 字节；SHA-256：`ecdd5dd64341ac517038d0338a0330863d8ba13841df4e9e0125767c96da31b1`。CI 重新构建的文件可能有不同打包时间，不能视为同一份二进制。

## 真实 Halo 2.28.0 浏览器验收

使用官方 2.28.0 JAR（SHA-256 `fdf1327f955a971b733868471e5a8e3eac25f6c9db4141511a00008d81d12808`）、隔离的 H2 数据库及仅回环监听地址。通过 Halo 插件安装和启用 API 上传上面同一份 JAR，安装路径中的 JAR 哈希一致；确认插件状态为 STARTED（200），并单独启用通行密钥认证提供者。

| 场景 | 结果 |
| --- | --- |
| 1440px / 默认浅色、深色 | 通过；页面宽度 1440，插件列表宽度 1168，无横向溢出；前景颜色随宿主改变 |
| 390px / 浅色、深色 | 通过；页面宽度 390，插件列表宽度 366，无横向溢出 |
| 内置 Catppuccin 主题 | 通过；通过宿主主题设置实际切换，surface/foreground 计算值改变 |
| 新建弹窗、Esc 关闭、重新打开 | 通过；关闭后输入状态清空 |
| 新建通行密钥 | 通过；真实 WebAuthn 注册 options/verify 200，列表更新 |
| 编辑、取消 | 通过；真实改名请求 200；390px 模态框宽 358px，左边界 16px，取消关闭 |
| 清除隔离会话后直接通行密钥登录 | 通过；实际 WebAuthn 认证 options/verify 200，建立登录会话 |
| 删除确认 | 通过；DELETE 200，列表更新 |
| 浏览器运行时 | 无 pageerror；上述最终验收全流程完成 |

验收使用 Chromium CDP 虚拟 CTAP2 平台认证器（resident key、user verification），实际验证生成的认证签名，不使用真实用户账户、真实硬件密钥、生产站点或第三方登录服务。OIDC 回跳和 remember-me 状态通过自动测试覆盖，未运行完整第三方 OIDC 登录授权链。
