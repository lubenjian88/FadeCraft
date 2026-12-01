# 本仓库是发布镜像

这里存放的是 **熄屏幻术 FadeCraft** 的文档与发布脚本副本，方便自己维护和备份。

| 用途 | 地址 |
|---|---|
| **正式发布 / Issue 反馈** | [`Xposed-Modules-Repo/io.github.lubenjian88.fadecraft`](https://github.com/Xposed-Modules-Repo/io.github.lubenjian88.fadecraft) |
| LSPosed 模块索引 | <https://modules.lsposed.org/> |
| 本镜像 | `lubenjian88/FadeCraft`（就是你正在看的这个） |

## 为什么分成两个

`Xposed-Modules-Repo` 组织下的仓库才是 LSPosed App 能识别的那一份——它的**仓库描述（Description）会被当作模块在列表里显示的名字**，Release 的 tag 必须是 `[versionCode]-[versionName]` 格式。

所以那边的仓库不能随便动。这边留一份副本，用来：

- 备份文档与发布脚本（`tools/publish.sh`、`tools/release.sh`）
- 试验 README 改动
- 万一上游仓库出问题，这边还有一份完整的

## 同步方式

从上游拉取最新文档：

```bash
git clone https://github.com/Xposed-Modules-Repo/io.github.lubenjian88.fadecraft upstream
cd upstream
git remote add mine https://github.com/lubenjian88/FadeCraft.git
git push mine main
```

注意：**GitHub Release（含 APK）不在 git 仓库里**，clone 不会带过来。要同步 Release 需要单独重建 tag 并上传 APK。
