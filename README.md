# IUHE 公网可用性检查

本项目使用 GitHub Actions 定时验证 IUHE 公开服务。工作流不检出仓库、不访问数据库、不使用部署凭据。运行权限为空，仅支持定时和手动执行。仅在指定公开仓库的 main 分支运行。

| 检查 | 通过条件 |
| --- | --- |
| API | HTTPS GET /api/health/ 返回 200 和预期服务的健康 JSON |
| 主站 | HTTPS HEAD / 返回 200，并包含 HSTS、CSP 和防止 MIME 嗅探的响应头 |
| 静态域 | TLS 握手通过，无对象下载 |
| 三个证书 | 证书链与主机名匹配，剩余时间不少于 14 天 |

每小时第 7、22、37、52 分钟计划运行。首次失败后等 12 秒，仅重试失败项。任一项再次失败则任务失败。在 Actions 运行摘要中查看结果，不记录响应体、请求凭据或异常堆栈中的业务内容。探测失败可能源于运行器所在网络，需结合第二处探测结果判断。

## 值守

- 在 Actions 中打开 IUHE external availability 查看最近一次成功、失败或跳过状态。可通过 Run workflow 手动验收。失败后下一次运行成功表示该次探测正常。
- 告警依赖 GitHub 账号的 Actions 通知偏好。定时运行通知发给最后修改 cron 表达式的用户。此工作流不对接其他短信或邮件服务。
- 使用标准 ubuntu-24.04 运行器，不使用缓存、制品或第三方 Actions。更改仓库可见性、运行器或计费方案前先停用工作流，重新核对费用。
- GitHub 定时调度可能延迟或跳过。公开仓库连续 60 天无活动，计划任务会被自动停用。每月检查运行历史和工作流状态，必要时手动重新启用。仅在有维护需求时更新代码。
- 要暂停，在工作流页面选择 Disable workflow。这个操作不修改目标网站。

参考 [Actions 计费](https://docs.github.com/en/billing/concepts/product-billing/github-actions) 和 [定时事件](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)。
