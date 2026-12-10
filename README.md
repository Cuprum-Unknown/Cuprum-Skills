# Cuprum Skills

Agent Skills for developing and publishing mods for Cuprum User Repo (CUR), the community package index for Casualties: Unknown.

## Install

```sh
npx skills add Cuprum-Unknown/Cuprum-Skills --skill cur-developer
```

Run the command from your mod project and select an agent. The skill includes a CUR v1 reference, example manifest and Python validation tools (Python 3.11+). It does not install Cuprum or publish mods automatically.

## Use

Ask your coding assistant:

> Package this BepInEx plugin for CUR v1. Generate a manifest, validate the ZIP, and prepare an index entry. Do not publish anything yet.

The authoritative registry and publication tools live in [Cuprum-Store](https://github.com/Cuprum-Unknown/Cuprum-Store). For a real submission, use the latest Store documentation and tooling. The bundled reference and scripts are a snapshot and should be updated together when CUR changes.

## 简体中文

在模组项目目录下运行上方安装命令，选择你使用的 Agent。Skill 会帮助你生成 Manifest、检查 ZIP、生成索引条目及准备 Fork 或撤销投稿。不需要等待 CUR CLI，也不会自动发布。Python 3.11+ 是检查工具的运行要求。
