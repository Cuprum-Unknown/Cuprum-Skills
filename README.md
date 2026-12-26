# Cuprum Skills

Agent Skills for authoring, validating, and publishing CUR v3 declarative recipes for Cuprum User Repo (CUR), the community package index for Casualties: Unknown.

## Install

```sh
npx skills add Cuprum-Unknown/Cuprum-Skills --skill cur-developer
```

Run the command from your mod or recipe project and select an agent. The skill includes the CUR v3 recipe specification and policy references, starting templates (`mod`, `patch`, `fork`, `assets`, `localization`, `metapack`), and Python 3.11+ stdlib-only validation and snapshot scripts (`recipe.py`, `snapshot.py`). It does not install Cuprum or publish packages automatically.

## Use

Ask your coding assistant:

> Write a CUR v3 declarative recipe for this mod (or assets/translation/patch/fork). Verify its sources, SHA-256, install rules, and dependencies locally.

The authoritative registry and publication tools live in [Cuprum-Store](https://github.com/Cuprum-Unknown/Cuprum-Store). For an official submission, place `<version>.toml` (or `<version>-<revision>.toml`) under `cur/packages/<namespace>/<name>/` and validate with `snapshot.py check`.

## 简体中文

在模组或配方项目目录下运行上方安装命令，选择你使用的 Agent。Skill 会帮助你按 CUR v3 规范选择包类型（`mod` / `patch` / `fork` / `assets` / `localization` / `metapack`），编写零脚本声明式 TOML/JSON 配方，使用 `recipe.py` 在本地测试，或使用 `snapshot.py` 校验官方投稿与构建只读第三方 CUR v3 仓库。不会自动发布；校验工具需要 Python 3.11+。
