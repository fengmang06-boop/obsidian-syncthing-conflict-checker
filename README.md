# Vault Rewind · Obsidian conflict checker

Compare two versions before you reconnect a device. All three tools are free, read-only and work offline after extraction.

## Try one task without sharing your vault

* **A note has two versions.** [Try 3 sample conflicts / 试查笔记冲突](https://vault-rewind.comet-mink-8698.chatgpt.site/syncthing-conflict-files?utm_source=github&utm_medium=community&utm_campaign=checker). Which copy has no original in the sample?
* **An attachment seems missing.** [Try the folder example / 试查缺失附件](https://vault-rewind.comet-mink-8698.chatgpt.site/attachments?utm_source=github&utm_medium=community&utm_campaign=checker_files). Two maps have the same name. Which one changed?

Use the optional feedback buttons after the comparison. If a label was confusing, [tell us which one](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/issues/1) using only the sample names. The discussion is public.

## [Download all three offline tools and examples](https://github.com/fengmang06-boop/obsidian-syncthing-conflict-checker/archive/refs/heads/main.zip)

Extract the ZIP and open the appropriate HTML file in desktop Chrome. You can disconnect from the internet first.

| What do you still have? | Open in the extracted folder | First step |
|---|---|---|
| Two notes or a named conflict copy | [check.html](check.html) | Compare two files or scan a vault copy. Check top-level settings too. |
| Two copies of a PDF, or two attachment folders | [attachments.html](attachments.html) | Select **Two folders** and **Try folder example**. Find the map with changed bytes. |
| An extracted Vault Rewind review | [restore-check.html](restore-check.html) | Check the selected files against their source paths before copying. |

If a version has already disappeared, keep sync paused and look for another backup or version history first. These tools cannot reconstruct missing content.

## Try it without using any personal files

**Two copies of an annotated PDF?** Open [attachments.html](attachments.html) from the extracted download. Click **Try a same-size example**. Both samples have four bytes. The fourth byte differs. This separate free tool compares a pair of local files without rendering, uploading or writing them. [How to keep both versions / 如何保留两份附件](RESTORE.md#attachments).

**Which version would you keep?** Open `restore-check.html` in the download and choose **Try a sample**. Find the two review IDs that point to the same note. [Check your answer and practice restoring into a separate copy / 恢复演练](RESTORE.md). You can try this without a vault or a purchase.

**Two devices edited the same note?** [Try the desktop and phone exercise / 电脑和手机各改了一处](two-devices/README.md). Both copies are named `Plan.md`. Find the two changes before deciding what to keep. No account or connection required after download.

1. Extract the ZIP to a new folder. Open `check.html` in desktop Chrome. You can disconnect from the internet first.
2. Select **Try with sample notes**. It should show three pairs, with one identical, one different and one missing original.
3. Select **Check a folder** and choose the included `sample-vault` folder. Chrome may describe this as uploading. The downloaded file has no network requests or analytics.
4. Look for the extra settings conflict. If the file picker includes the hidden folder, the expected result is one identical pair, two different pairs and one missing original.

| Sample | Result | Reason |
| --- | --- | --- |
| Journal/Friday.md | Identical | The bytes match, including line endings. |
| Projects/Launch.md | Different | The date changed from pending to approved. |
| Notes/Travel.md | Original missing | Only the conflict copy is in the folder. |
| .obsidian/community-plugins.json | Different | One list contains a plugin and the other is empty. |

Use **Needs review** to hide exact matches. **Settings only** isolates named settings conflicts. Search for a filename or folder to narrow the current list. Filtering only changes what appears in the report.

## 中文使用说明

先暂停同步，备份各设备上的笔记库，再用桌面 Chrome 打开 `check.html`。点击 **Try with sample notes** 查看模拟数据。点击 **Check a folder** 并选择副本的根目录。网页只在本地读取文件。可用 **Needs review** 隐藏字节相同的副本，用 **Settings only** 只看配置冲突，或输入路径筛选。如果浏览器没有读到隐藏的 .obsidian 目录，报告会提醒你。不要仅凭检查结果删除笔记。

## Compare without giving folder access

Choose **Paste two versions** and paste one excerpt per side. Select **Compare text**. Editing the text clears the old result. **Clear results** removes both inputs and the preview. The browser normalizes pasted line breaks. Use the file option to check exact bytes. For a folder, use **Review changes** beside a different pair without reselecting the two files.

## Compare just two files

**Two plugin settings files named data.json?** [Try the local settings exercise](settings-example/README.md). Choose the phone copy first, then the Drive copy. See which setting a whole-file replacement would lose. Never post real configuration files.

Select **Compare two files**. Choose two Markdown, TXT or JSON files together or one at a time, up to 2 MiB each. For a quick test, pick both files in the sample Projects folder. Line 2 changes from “Date pending” to “Date approved”. Use **Next** and **Previous** to move between changed sections. A large comparison falls back to the first difference with a visible notice. A file with a generic name such as `Plan (2).md` can be compared this way even when the folder scan cannot pair it automatically.

Use **Clear selection** after reviewing the files. If a browser does not expose folders, use the two-file option. No files are uploaded or modified.

## When checking a real vault

Pause sync and back up each device separately before reconnecting an old device. Choose a **copy** of the vault root. Keep both versions until you have checked the contents. The tool cannot tell you which one is newer. When a file is missing, check for a rename or a backup before doing anything else.

The scanner pairs `Plan.sync-conflict-20261222-113545-ABC1234.md` with `Plan.md` in the same directory. It also recognizes several named Obsidian, Dropbox and Supabase Jump patterns. A generic `Plan (2).md` is ambiguous and skipped. A clean report cannot rule out silent overwrites.

- Supported files include Markdown outside hidden directories and JSON directly inside `.obsidian`. Browser folder access can omit hidden files.
- Up to 12,000 supported files. Only matching pairs are read, up to 2 MiB per file and 32 MiB combined.
- The note scanner skips attachments and plugin subfolders. Use the separate attachment checker for byte comparisons. None of these tools repairs the sync engine.
- If reporting an issue, use invented filenames and synthetic examples. Never post private notes, settings, or account details.

## About the project

This is the free checker from Vault Rewind, developed with AI assistance. We also offer a separate [offline review tool](https://vault-rewind.comet-mink-8698.chatgpt.site/?utm_source=github&utm_medium=community&utm_campaign=checker) for $9 to compare two folders against a shared backup and export reviewed changes. The checker here needs no purchase or account. The web version counts visits and actions by source without collecting file names or contents.

Independent of Obsidian and Syncthing.
