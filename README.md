# Cuprum Skills

Agent Skills for developing and publishing mods for Cuprum User Repo (CUR), the community package index for Casualties: Unknown.

## Install

```sh
npx skills add Cuprum-Unknown/Cuprum-Skills --skill cur-developer
```

Run the command from your mod project and select an agent. The skill includes a CUR manifest and v2 publishing reference, Mod, Patch and Fork templates, and Python validation tools (Python 3.11+). It does not install Cuprum or publish mods automatically.

## Use

Ask your coding assistant:

> Package this BepInEx plugin for CUR. Identify whether it is a Mod, Patch or Fork, then draft cuprum.toml and validate the ZIP locally.

The authoritative registry and publication tools live in [Cuprum-Store](https://github.com/Cuprum-Unknown/Cuprum-Store). For a real submission, use the latest Store documentation and tooling. The bundled `entry.py` generates the existing `package` and `publication` record; the bundled `check_index.py` only validates the frozen v1 index format, not v2 submissions.

## 简体中文

在模组项目目录下运行上方安装命令，选择你使用的 Agent。Skill 会帮助你选择 Mod、Patch 或 Fork，填写 Manifest、检查 ZIP、生成 CUR v2 发布记录、准备 Fork 投稿，或协助拟定给 Store 维护者的撤销申请。正式投稿用 Store 的 v2 校验工具，不用随附的 v1 索引检查脚本。不需要等待 CUR CLI，也不会自动发布。Python 3.11+ 是检查工具的运行要求。
