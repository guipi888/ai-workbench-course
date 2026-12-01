# 1. 个人成长工作台

个人成长与目标管理工作台的完整可运行案例包，包含页面、本地服务端和占位示例数据，支持 Windows 与 macOS。

## 2. 当前版本

v1.6

本次统一版本标识：修复桌面端顶部插画、日期条、习惯卡与相册 SVG 被裁切的问题，并补充窄屏浮层防重叠与习惯编辑按钮定位。

## 3. 直接下载

[下载个人成长工作台 v1.6](https://github.com/guipi888/ai-workbench-course/releases/download/personal-growth-workbench-v1.6/personal-growth-workbench-v1.6.zip)

旧版兼容入口：[个人成长工作台 v1.4（历史版本）](https://github.com/guipi888/ai-workbench-course/releases/download/personal-growth-workbench-v1.4/personal-growth-workbench-v1.4.zip)

## 4. 包内内容

1. 目标、季度、计划、待办、习惯、专注、心情、日记、复盘、里程碑、知识库等模块。
2. 本地数据服务：数据保存到本地文件，支持 AI 或定时任务写入。
3. Windows 与 macOS 启动器。
4. 占位示例数据与使用说明，解压即跑。

## 5. 使用方法

1. 下载并解压。
2. Windows 双击 `start.bat`；macOS 首次执行 `chmod +x start.command` 后双击。
3. 保持服务窗口打开，浏览器会自动访问 `http://127.0.0.1:8765`。

## 6. 版本迭代记录

| 版本 | 日期 | 更新内容摘要 | 操作人 |
|---|---|---|---|
| v1.4 | 2026-11-30 | 发布前审计：移除本机路径 fallback，修正文档数量与示例文案，对齐 LocalDB/1.6 标识 | 桂皮 |
| v1.4 | 2026-12-01 | 覆盖更新：修复桌面 Grid 行高压扁导致顶部插画、日期条、习惯卡与相册 SVG 裁切；补窄屏浮层与习惯编辑按钮定位 | 皮仔 |
| v1.6 | 2026-12-01 | 统一当前版本标识；修复 hero/相册 SVG intrinsic 尺寸、窄屏浮层与习惯编辑按钮定位，人生经营台同步修复财务印章与奖励金换行 | 皮仔 |
