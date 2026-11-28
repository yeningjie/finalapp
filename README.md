# 校园学习助手

一个 Material 3 风格的课程表管理应用，支持从教务系统课表截图导入课程、AI 视觉识别、周次切换、待办管理和本地持久化。

## 扫码下载 Android App

<img src="qrcode-apk.png" width="240" alt="扫码下载校园学习助手 APK">

手机扫码下载；微信扫码可能拦截 APK，请改用手机系统浏览器扫码，安装时允许“未知来源”。

直接下载：[CampusStudyAssistant-v1.0.1.apk](CampusStudyAssistant-v1.0.1.apk)

## 功能

- 课表截图导入：AI 按星期逐列识别（通义千问 VL），本地 OCR 离线兜底
- 星期、节次、教学周次自动解析，支持单双周和不连续周次
- 第 1-20 教学周自由切换，首页按当前周显示课程
- 逐条人工校对、新增、删除课程
- 当日待办管理，删除二次确认
- 数据保存在本机，不上传服务器

## AI 识别配置

安装后首次进入「添加课表 → AI 识图复核 → 设置」，填写阿里云百炼 API Key 并保存一次即可。
API Key 只保存在本机，不会写入安装包或上传。未配置 Key 时仍可使用离线 OCR。

## 本地构建

需要 JDK 17+ 与 Android SDK 35。

```bash
cd android
./gradlew assembleDebug
```

APK 输出在 `android/app/build/outputs/apk/debug/`。

## 目录

- `campus-study-assistant.html`：应用前端（单文件 HTML）
- `ocr-models/`：本地 OCR 模型与运行时
- `android/`：Android WebView 工程
- `.github/workflows/android.yml`：GitHub Actions 自动构建 APK
