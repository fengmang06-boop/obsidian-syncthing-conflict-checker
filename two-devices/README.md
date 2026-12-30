# 同名笔记，两端各改了一处

这是一组虚构的本地快照，用来练习在覆盖之前核对两端的修改。三个目录各有一篇 `Plan.md`。没有连接云端，也没有模拟同步引擎。

| 文件 | 第 2 行 | 第 4 行 |
| --- | --- | --- |
| [共同旧版](base/Plan.md) | Room A1 | Time 09:00 |
| [电脑副本](desktop/Plan.md) | Room B2 | Time 09:00 |
| [手机副本](phone/Plan.md) | Room A1 | Time 10:00 |

**先看两份副本，再查旧版。** 电脑只改了房间，手机只改了时间。直接覆盖任一端都会丢掉一项改动。假设两项都有效，核对后应当保留 B2 和 10:00。没有共同旧版时，单看两份文件无法判定哪一端改了什么。

1. 直接打开表格里的文件对照，或[下载免费测试包](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/archive/refs/heads/main.zip)，解压后用桌面浏览器打开根目录的 `check.html`。无需账号，可以断网。
2. 选“对比两份文件”，先选 `two-devices/desktop/Plan.md`，再选 `two-devices/phone/Plan.md`。A 是电脑，B 是手机。第 2 行出现两个不同的房间，点“下一处”看到第 4 行的时间。普通同名文件要手动选，文件夹扫描不会自动配对。
3. 清除后，分别将 `base/Plan.md` 与另两份比较，每次只应出现一处差异。核对过程不会改写文件。真实笔记请先暂停同步，分开备份，再用副本核对。

如已在使用 [Obsidian 三端同步手册的本地检查脚本](https://github.com/makelifeasier/obsidian-sync-deploy/blob/d6bddd45af5028f06976e390a5e9804bc0236ab3/scripts/compare_vaults.py)，将电脑和手机两个目录传给脚本并加上 `--list-paths`，应得到 `content_mismatch = 1`，缺失和额外文件数均为 0，退出码为 1。只有测试数据才适合公开展示文件路径。

## Try it with two copies of the same note

Each folder contains one file with the same name. Open the offline checker, choose **Compare two files**, pick the desktop copy first and the phone copy second. Click **Next** to see the second change. Check each copy against the base separately. If both edits were intentional, the result should have room B2 and time 10:00. Two copies alone cannot establish which change came last.

[反馈这次练习 / Share feedback](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/issues/1) · 能分清 A 和 B 吗？哪一步最难判断？请只描述步骤，不要贴私人笔记、文件路径或截图。 Please use invented examples only.
