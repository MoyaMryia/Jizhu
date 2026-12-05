# Jizhu

Jizhu 是 Nanloong 的编译器实现仓库。编译器把 kernel 映射到参数化机器模型，
产生确定性的可执行调度；Nanloong 中的编译器相关工作以本仓库的 origin 为准：

```text
git@github.com:MoyaMryia/Jizhu.git
```

## 检查

本地与云端调用同一份检查脚本：

```sh
./tools/install-hooks.sh          # 首次使用，设置 core.hooksPath
tools/ci-local.sh repo             # 仓库卫生
tools/ci-local.sh docs             # Markdown 结构与链接
tools/ci-local.sh python           # 跟踪中的 Python 文件语法
tools/ci-local.sh all              # 依次运行全部阶段
tools/ci-local.sh --staged         # 提交前检查，pre-commit hook 调用
```

GitHub Actions 在每次 push 与 pull request 时运行 `repo`、`docs`、`python`。
