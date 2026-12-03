# source-code-quality

适用于 Codex 的独立 Skill。为复杂 API、非显然业务逻辑和科研计算编写函数文档，并在审查中核对注释与实际行为。

## 安装

将本仓库克隆到 Codex 用户 Skill 目录。若同名 Skill 已安装，保留原目录并先比较内容，再按需更新。

```powershell
git clone https://github.com/AnXueHua/source-code-quality.git "$env:USERPROFILE/.codex/skills/source-code-quality"
```

若使用自定义 `CODEX_HOME`，将目标目录改为该配置的 `skills/source-code-quality`。在新会话中可显式调用 `$source-code-quality`，复杂任务也可按需自动加载。若希望日常开发默认执行基础注释规范，可将 [user-policy.md](user-policy.md) 整段合入对应的全局 `AGENTS.md`，保留原内容及成对标记。使用 OMX 时可通过 `omx setup --scope user --merge-agents` 刷新配置。

语言格式和数值计算规范分别位于 [languages.md](references/languages.md) 与 [numerics.md](references/numerics.md)，由 Skill 按场景加载。
