# BabaPic

**适用于 Mac 的批量图片压缩、格式转换与尺寸调整工具。**

[官方网站](https://www.babapic.cc/zh/) · [下载 Mac 版（.dmg）](https://www.babapic.cc/downloads/BabaPic.dmg) · [English](README.md)

BabaPic 是一款原生 macOS 应用，适合批量处理照片、网站配图和商品图。把一组图片拖入应用，就能一次完成压缩、格式转换、尺寸调整和重命名。处理过程在 Mac 本机完成，支持离线使用。

## 产品演示

[![观看简体中文演示：一张原图导出四种 WebP 尺寸](screenshots/demo-cn.jpg)](https://att.babapic.cc/assets/video/BabaPic-Promo-CN.mp4)

[观看简体中文演示（1 分 20 秒）](https://att.babapic.cc/assets/video/BabaPic-Promo-CN.mp4)

## 主要功能

- **批量处理** · 自定义压缩质量，统一调整尺寸，按模板重命名，并选择是否保留 EXIF 信息。
- **格式转换** · 把 iPhone 的 HEIC 照片转为 JPEG 或 PNG，也可为网站导出 WebP 或 AVIF。支持将 SVG 转为位图，以及压缩 PDF。
- **可复用的输出预设** · 保存格式、尺寸、画质和命名规则。Pro 支持从同一张原图一次导出多种格式和尺寸。
- **快捷处理** · 通过菜单栏快捷窗口或剪贴板压缩处理临时任务。Pro 还可以监控文件夹，自动处理新增图片。

![BabaPic 批量压缩结果，显示原始与压缩后的文件大小](screenshots/batch-results-cn.png)

![输出预设中配置多种宽度的 WebP 图片](screenshots/export-presets.png)

## 安装要求

需要搭载 Apple 芯片（M1 或更新型号）且运行 macOS 13 或更高版本的 Mac。

**Homebrew**

```sh
brew install --cask babageai/tap/babapic
```

**DMG**

打开下载的 DMG，将 BabaPic 拖入「应用程序」文件夹。

免费版每天可处理 30 张图片。BabaPic Pro 一次付费，支持不限量处理、多套输出和文件夹监控。

[下载 BabaPic](https://www.babapic.cc/downloads/BabaPic.dmg) · [更新日志](https://www.babapic.cc/zh/releases/)
