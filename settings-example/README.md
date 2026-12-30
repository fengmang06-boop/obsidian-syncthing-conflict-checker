# Two settings files with the same name

These are invented examples for reviewing a proposed sync preview. They are plain text, with no real plugin identifier or credentials. Keep them outside a live vault. No sync service is needed.

## Can you identify both edits?

1. Compare [phone/data.json](phone/data.json) with [drive/data.json](drive/data.json) in a local text viewer. A is the phone and B is Drive. If using the offline [checker](../check.html) from the extracted repository, choose **Compare two files** and pick one at a time in that order. A folder scan skips nested plugin settings.
2. Check line 2, then select **Next** for line 5. Which value would disappear if you replaced one file with the other?
3. Compare each side separately with the [old copy](backup/data.json). This file is a known common starting point for this exercise. It is not a sync engine's metadata record.

<details>
<summary>Check the result</summary>

The phone changed the theme from light to dark. Drive changed text wrapping from false to true. Uploading the entire phone file loses the wrapping change. Downloading the entire Drive file loses the theme change. Neither file, on its own, contains both changes.

</details>

## What a preview needs to explain

If the app has no previous sync record, it cannot infer a shared history from the two files alone. If it has a record and both sides changed, flag the potential overwrite. The preview should identify the destination and what will be replaced. If either copy changes while the preview is open, stop and recalculate. Cancelling should leave both copies and the sync record unchanged.

This is a two-file text comparison, not a sync simulator. Different formatting may also produce differences. Never share real plugin settings in a public thread.

## 中文复测

先选手机端，再选云端。用“对比两份文件”分两次选择同名文件。第 2 行是主题，第 5 行是自动换行。再分别与旧备份核对，确认两端各改了一处。两份文件本身无法说明同步插件下一步会覆盖哪端。只用虚构样例，请勿公开真实配置。
