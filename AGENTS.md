# Agent Instructions

This file binds automated agents and human committers working in this
repository.

## Project conventions

- 文档与提交说明使用中文。英文文档遵循 ASD-STE100 Issue 9。
- 交付前运行 `tools/ci-local.sh all`。提交前运行 `tools/ci-local.sh --staged`，首次使用先运行 `tools/install-hooks.sh`。
- 云端 CI 只跑 `repo`、`docs`、`python` 三个阶段。
- 不提交构建产物：`build/`、`dist/`、`*.pyc`、`*.log`、本地虚拟环境。
- 每份实测报告放在 `reports/<主题>-<YYYYMMDD>/RESULTS.md`，文末含“## 适用范围”。
- 编译器周期与主机侧墙钟分开记录，二者不能相加。
- 每个数字标明机器模型、输入类别与测量环境；条件不同的数字不进同一张表。
