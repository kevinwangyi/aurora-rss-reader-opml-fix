# Aurora Phase 3.3 云端测试与 APK 构建报告

## 当前结论

已完成本地构建准备，但尚未执行 GitHub Actions，也未生成 APK。

## 本地最终检查

- 当前分支：`fix/opml-file-picker`
- OPML 修复代码仍在 `lib/features/settings/opml_actions_sheet.dart`
- `git diff --check`：通过
- 未修改 SQLite 或 OPML 解析逻辑

## 本地测试 APK 配置

已准备独立测试配置：

- applicationId：`com.xiongsircool.aurora.mobile.dev`
- 应用名称：`Aurora OPML Test`
- namespace：保持 `com.xiongsircool.aurora.mobile`
- 正式包名未修改
- 未创建签名密钥

修改文件：

```text
android/app/build.gradle.kts
android/app/src/main/AndroidManifest.xml
```

## GitHub Actions 工作流

已创建：

```text
.github/workflows/opml-fix-test.yml
```

工作流配置：

- `push` 到 `fix/opml-file-picker`
- `workflow_dispatch`
- Ubuntu latest
- Temurin Java 17
- Flutter stable `3.44.5`
- `flutter pub get`
- `flutter analyze`
- `flutter test`
- ARM64 split APK 构建
- APK 存在性检查
- 使用 `actions/upload-artifact@v4`
- Artifact：`Aurora-OPML-Test-ARM64`
- 保留 7 天
- 不创建 Release

## 云端执行状态

未执行。原因：

1. 本机未安装 `gh` CLI。
2. 当前仓库没有已配置的远端输出 `git remote -v`。
3. 尚未确认用户个人测试仓库 `aurora-rss-reader-opml-fix` 的完整远端 URL。
4. 未获得可确认的 GitHub 登录/推送授权。

因此没有执行 push，也没有向上游 `xiongsircool/aurora-rss-reader` 推送。

## 尚无的交付物

以下内容尚不存在：

- GitHub 测试仓库地址
- GitHub Actions 运行 URL
- Flutter/Dart/Java 云端实际版本日志
- Analyze 结果
- Test 结果
- APK 文件
- Artifact 下载地址
- APK SHA256
- APK Manifest 元信息

不能将这些项目标记为成功。

## 后续需要用户提供

请提供或确认个人测试仓库地址，例如：

```text
https://github.com/<your-account>/aurora-rss-reader-opml-fix.git
```

并在本机完成 GitHub CLI 登录，或在已授权的 Git 客户端中配置该仓库。确认远端属于用户个人账号后，才能安全执行 push 并触发 Actions。

## 一加真机验收步骤

获得 Artifact 后：

1. 下载 `Aurora-OPML-Test-ARM64` 中的 ARM64 APK。
2. 在一加手机安装；该包名与正式 Aurora 不同，可并行安装。
3. 打开 `Aurora OPML Test`。
4. 进入 OPML 导入，打开 Download 目录。
5. 确认 Feedly `.opml` 文件可见并可选择。
6. 验证订阅数量和分组。
7. 选择非 `.opml/.xml` 文件，确认提示“请选择 .opml 或 .xml 文件”。

未进行一加 ColorOS 真机验证。

