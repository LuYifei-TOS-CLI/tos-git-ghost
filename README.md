# git-ghost for TerraMaster TOS

将 Git 工作区尚未提交的修改存入 NAS 备份仓库，并在需要时恢复。上游开发者为 Preferred Networks，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-git-ghost/releases)

```sh
export GIT_GHOST_REPO=/path/to/private-backups.git
git-ghost push
# 在相同基线的工作区恢复
git-ghost pull "$BASE_HASH" "$DIFF_HASH"
```

需安装 Git。用访问权限受控的专用仓库存放修改，BASE_HASH 和 DIFF_HASH 分别使用 push 输出的两个哈希。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/pfnet-research/git-ghost/releases/tag/v0.1.5) · [对应版本源码](https://github.com/pfnet-research/git-ghost/tree/v0.1.5)
