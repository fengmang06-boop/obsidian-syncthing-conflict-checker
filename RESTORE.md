# Which copy of Plan.md belongs here?

[Download the free tools](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/archive/refs/heads/main.zip), extract them and open `restore-check.html` in desktop Chrome. Choose **Try a sample**. Which two IDs could overwrite each other if you copied both back?

- **#0001 and #0003** both point to `North/Plan.md`. A comparison between devices and a conflict copy can each produce a decision for the same note. Compare both before choosing or combining edits.
- **#0002** belongs to `South/Plan.md`. Keep its folder even though the filename matches.
- **#0004** is pending. There is no selected version to copy.

[Share a result](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/issues/1) if you tried it. Did you spot the overlapping IDs before reading the answer? Which label was confusing? The discussion is public. Use only the sample IDs. Keep real paths, notes, screenshots, reports and ZIPs private.

## Rehearse with a review ZIP

1. You can export an example from the [free demo](https://vault-rewind.comet-mink-8698.chatgpt.site/demo?utm_source=github&utm_medium=community&utm_campaign=restore). Make a choice, export the review ZIP and extract it to an empty folder outside sync. For actual notes, pause sync first and back up each device separately, including hidden files and attachments.
2. In `restore-check.html`, choose the extracted folder containing `report.json`. Chrome may call this uploading. The local page reads the report, paths and sizes offline. It checks for missing, extra and empty selections and flags possible path collisions, including case and Unicode variants. A hidden folder can appear missing. Stop and check unexpected results before copying.
3. Match each ID to its originals in `Sources` and its decision in `Selected`. For conflict copies, left and right can come from the same device. Pending items have no selection. Unconfirmed edits are excluded. Keep settings ending in `.json.txt` as text.
4. Make a fresh, unsynced **working copy of a complete backup**. Save each reviewed note under a new, unused name in the matching folder, such as `North/Plan.review.md`. Refuse overwrite prompts. Check both edits, links and attachments manually. If anything looks wrong, start again from the untouched backup. Keep sync paused until you have reconciled both devices.

The checker never writes files. It cannot validate the contents, check every source, or tell which version is correct. A review ZIP contains unencrypted text. Attachments and unchanged ordinary notes stay outside it.

## Attachments

Two devices can save different annotations under the same PDF filename. A note comparison alone cannot tell you whether the attachments match. Use the separate free `attachments.html` from the extracted download. No purchase or review ZIP required.

1. Pause sync. Back up each entire vault separately and make sure both files are fully downloaded. Use **Try a same-size example** to see why equal file sizes alone are inconclusive.
2. Choose the attachment from backup A, then its counterpart from backup B. Confirm that you selected distinct locations. Different lengths are reported immediately. For equal lengths the page reads pairs of 1 MiB chunks until the first difference or the end. Byte positions start at 1. Stop and clear drops the selection and ignores any pending result.
3. If the bytes differ, keep both versions under separate names in a fresh unsynced working folder. For a PDF, inspect each annotation in a trusted viewer and check which version each note should link to. If empty or unreadable, return to the original devices for complete copies. Matching bytes cannot prove either file is intact or current.

This check cannot recover a missing version, interpret annotations or merge attachments. The review ZIP still excludes them. If you [share a test result](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/issues/1), say whether the sample made it clear why to keep both. Never post real files or paths.

## Getting a purchase back

The free sample works without payment. The [desktop edition](https://vault-rewind.comet-mink-8698.chatgpt.site/?utm_source=github&utm_medium=community&utm_campaign=restore) costs $9 once for personal use. It compares your own folders and exports review ZIPs. Its software ZIP contains `Vault-Rewind.html`. Keep a local copy for offline use.

Payment verification and delivery require a connection. If offline, reconnect and reopen the Stripe return page or [My download](https://vault-rewind.comet-mink-8698.chatgpt.site/order) in the original browser. Keep its cookies for the 30-day recovery window. Delayed payments must clear first. Retry the download and check your Downloads folder before trying again. Do not pay twice. For missing downloads or refund requests, email service@mensskull.com with only your receipt reference. Never send card details, private links or vault data.

## 中文演练

**单独检查附件。** 同一份 PDF 在两台设备上批注后，即使文件同名、大小相等，内容也可能不同。先暂停同步，分别完整备份两端。确认附件已下载到本机。打开免费包中的 `attachments.html`，点“试用等大小示例”。两份示例各 4 字节，第 4 字节不同。

从备份 A 和 B 各选一份，确认来自不同位置。大小不同会直接提示，大小相同会分块比较到首个差异或文件末尾，位置从 1 开始计数。若不同，在新的非同步目录分别另存两份，再用可信阅读器核对批注与笔记链接。若为空或读取失败，回原设备找完整文件。即使字节一致也不能证明文件完好或更新。工具无法找回丢失版本、解读或合并批注。无需购买，复核 ZIP 仍不含附件。

解压[免费工具](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/archive/refs/heads/main.zip)，在桌面 Chrome 打开 `restore-check.html`，点“查看示例”。哪两个编号如果直接复制回去会互相覆盖？

- #0001 与 #0003 都对应 `North/Plan.md`，分别来自跨设备比较和冲突副本。两份一起核对，最后只做一次决定。
- #0002 对应 `South/Plan.md`，同名但目录不同。#0004 尚未决定，没有选定文件。
- 欢迎在[公开反馈帖](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/issues/1)说说看答案前能否找到这两个编号、哪句提示不清楚。只用示例编号，不发真实路径、截图或笔记。

可先用[免费演示](https://vault-rewind.comet-mink-8698.chatgpt.site/demo?utm_source=github&utm_medium=community&utm_campaign=restore)选择一个版本并导出复核 ZIP。处理自己的文件前，先暂停同步，分别完整备份两台设备，保留隐藏文件和附件。把复核包解压到同步范围外的空目录，选择含 `report.json` 的那层。离线页只读报告、路径和大小。隐藏目录可能显示为缺失。若有缺件、多余文件或空文件，先核实原因。

按编号比对 `Sources` 原文和 `Selected` 选择结果。冲突副本的左右两份可能来自同一设备。未确认的草稿不导出，配置保留为参考文本。复核包含未加密正文，不含附件和未变动的普通笔记。页面不会写回，也无法验证正文和全部原件。另复制一份完整备份到不同步的新目录，在对应目录另存为未被占用的文件名，拒绝覆盖。逐项核对两端修改、链接、附件。发现错误就从原备份重建工作副本。

个人版一次付费 9 美元。断网时验款和下载需等待，延迟支付要等到账。联网后从原浏览器的 Stripe 返回页或[找回下载](https://vault-rewind.comet-mink-8698.chatgpt.site/order)重试，保留原浏览器 30 天下载凭据。不要重复付款。保存软件 ZIP，解压后打开 `Vault-Rewind.html` 即可离线使用。找回或退款求助请发邮件至 service@mensskull.com，仅提供收据编号，勿发卡号、私人链接或笔记。
