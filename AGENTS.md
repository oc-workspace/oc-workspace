# oc-workspace Profile Repository · 协作与维护规范

本仓库是 GitHub 账号 `oc-workspace` 的公开首页仓库（`public`），定位为辅助主号 [@oWinnieo](https://github.com/oWinnieo) 的 **AI Agent 工作主场与公开工坊**。

## 1. 仓库定位与发布边界

- **仅维护 `oc-workspace/oc-workspace`（`public`）**，不执行向 `oWinnieo` 账号推送或发布的操作。
- 遵循 OpenClaw 开发工作流进行服务器端原地修改、验证与推送；具体开发机别名与路径按角色从仓库外配置读取，不在本公开仓库中写入宿主机名、内部路径、私钥或凭据。
- **公开隐私底线**：
  - `README.md` / `README.en.md` / `README.ja.md` 仅展示 `oc-workspace` 下的公开仓库与已公开站点，不得列出任何私有仓库名称。
  - `scripts/generate-metrics-card.mjs` 仅汇总总量与 Top 5 原创仓库语言占比，不输出私有仓库名称。
  - `scripts/generate-contribution-index.mjs` 仅链接公开仓库的周提交视图，并将所有私有仓库合并匿名展示为 `private repo`。
  - 任何代码、文档、提交说明或进度日志中严禁包含 PAT、API Key、密码、Cookie 或敏感连接串。

## 2. 每日进度日志必检（强制）

每个自然日最后一次推送前，必须完成以下检查：

1. 创建或追加当天的 `docs/progress/YYYY-MM-DD.md`（同一天只维护一份文件）。
2. 更新 `docs/progress/README.md` 中的“当前日志”索引，加入当天日志链接与摘要。
3. 在开发机运行 `git status --short`、`git diff --check`（对新增未跟踪文件可先 `git add -N` 再校验）以及自动化指标脚本验证，确认工作区变更均属于本次任务。

## 3. 自动指标与首页更新

- GitHub Actions 工作流（`.github/workflows/generate-metrics.yml`）每日自动刷新 `github-metrics.svg`、`github-metrics-calendar.svg` 以及三语 README 中的 8 周提交索引。
- 修改 `README.md`、`README.en.md`、`README.ja.md` 时，请保留 `<!-- contribution-index:start -->` 与 `<!-- contribution-index:end -->` 标记，以免破坏自动更新脚本。
