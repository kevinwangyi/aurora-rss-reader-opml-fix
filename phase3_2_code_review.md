# Aurora OPML Bug 修复 — Phase 3.2 代码审查报告

## 1. 源码基线确认

- 官方仓库：https://github.com/xiongsircool/aurora-rss-reader
- 官方 Tag：`mobile-v0.1.0`
- 官方 Commit：`38210184b6d5f481df95839c3e76b3e8a9b35f7a`
- 恢复目录：`D:\GitHub_Stock_Projects\codex\aurora-v010-restored-api\rss-mobile`
- 恢复方式：基于官方固定 commit 的逐文件恢复；不假设恢复目录带有官方 Git 历史。

关键文件 Git Blob SHA 校验结果：

| 文件 | 实际 SHA | 结果 |
|---|---|---|
| `lib/features/settings/opml_actions_sheet.dart` | `66693fc0c564b41587c419312ec4b730e182db55` | 匹配 |
| `lib/domain/opml/opml_codec.dart` | `96bca3e0196ec89d57eb6a61dd7f1e3c8f8300be` | 匹配 |
| `lib/features/reader/mobile_reader_controller.dart` | `678e3eb1152b33aa8ddbaa2da4e06ba59f8bb315` | 匹配 |
| `pubspec.lock` | `b3d23e9e8fb40f92875d7e776805d06551861b13` | 匹配 |

已增加来源记录：[SOURCE_ORIGIN.md](SOURCE_ORIGIN.md)。

## 2. 依赖确认

`pubspec.yaml`：

- `file_picker: ^12.2.0`
- `xml: ^6.5.0`（声明约束）

`pubspec.lock`：

- `file_picker`: `12.2.0`
- `android_file_picker`: `1.1.0`
- `xml`: `6.6.1`

锁文件的 `xml` 实际版本为 `6.6.1`，与此前记录的 `6.5.0` 不同。该差异未被修改，以保持官方恢复文件原样。

## 3. 本地 Git 基线

由于恢复目录原本没有有效 `.git` 历史，已初始化独立本地仓库：

- 分支：`fix/opml-file-picker`
- 基线提交：`b6d94b9 baseline official mobile-v0.1.0 source`

该 commit 是本地基线，不是官方 commit，也未向上游仓库推送。

## 4. 修改文件

仅修改：

```text
lib/features/settings/opml_actions_sheet.dart
```

修改范围：12 行变更，9 行新增，3 行删除。

未修改 OPML 解析器、`MobileReaderController.importOpml()`、SQLite、Repository、分组逻辑或导出逻辑。

## 5. 修改前代码

```dart
final files = await FilePicker.pickFiles(
  type: FileType.custom,
  allowedExtensions: const ['opml', 'xml'],
);
if (files.isEmpty) return;
final bytes = await files.single.readAsBytes();
final count = await widget.controller.importOpml(bytes);
```

## 6. 修改后代码

```dart
final files = await FilePicker.pickFiles(
  type: FileType.any,
  allowMultiple: false,
);
if (files.isEmpty) return;
final file = files.single;
final fileName = file.name.toLowerCase();
if (!fileName.endsWith('.opml') && !fileName.endsWith('.xml')) {
  _error = '请选择 .opml 或 .xml 文件';
  return;
}
final bytes = await file.readAsBytes();
final count = await widget.controller.importOpml(bytes);
```

## 7. Diff

```diff
 final files = await FilePicker.pickFiles(
-  type: FileType.custom,
-  allowedExtensions: const ['opml', 'xml'],
+  type: FileType.any,
+  allowMultiple: false,
 );
 if (files.isEmpty) return;
-final bytes = await files.single.readAsBytes();
+final file = files.single;
+final fileName = file.name.toLowerCase();
+if (!fileName.endsWith('.opml') && !fileName.endsWith('.xml')) {
+  _error = '请选择 .opml 或 .xml 文件';
+  return;
+}
+final bytes = await file.readAsBytes();
 final count = await widget.controller.importOpml(bytes);
```

## 8. 预期行为

- Android 文件选择器不再接收 `.opml/.xml` 的 MIME 过滤列表。
- 用户取消选择时直接返回，不显示错误。
- `.opml`、`.OPML`、`.xml`、`.XML` 均允许继续读取。
- 其他扩展名显示：`请选择 .opml 或 .xml 文件`。
- 通过校验后继续使用 `PlatformFile.readAsBytes()`，兼容 `content://` URI。
- 现有 `importOpml(bytes)`、解析和订阅保存逻辑保持不变。

## 9. 测试状态

由于本机缺少 Flutter、Dart 和 Android SDK，以下项目未执行：

- `flutter pub get`
- `flutter analyze`
- `flutter test`
- APK 构建

因此不能声称代码已经通过静态分析、单元测试或真机测试。当前仓库已有 OPML parser 测试，但本次未新增独立 UI 文件选择测试，因为缺少 Flutter 测试运行环境。

## 10. Git 状态

当前分支为 `fix/opml-file-picker`。预期工作区状态为：

```text
M lib/features/settings/opml_actions_sheet.dart
?? phase3_2_code_review.md
```

本阶段未提交修复 commit，等待审核后再决定是否提交。

## 11. 下一阶段云端构建建议

在用户提供可写的个人 Fork 或独立 GitHub 仓库后，将本地分支推送到该仓库，并增加 GitHub Actions：

1. Ubuntu latest。
2. Temurin JDK 17。
3. Flutter stable，需满足 Dart `^3.13.2`。
4. `flutter pub get`、`flutter analyze`、`flutter test`。
5. `flutter build apk --release --split-per-abi`。
6. 检查 `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk` 存在后上传 artifact。

不创建 Release、不触发上游发布流程、不替换手机现有 Aurora。

