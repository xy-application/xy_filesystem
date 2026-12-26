# 通用格式转换 (FormatConvert)

## 1. 功能概述
统一的跨模态格式转换动作，通过 `FormatConverterRegistry` 可插拔注册表路由至内置转换器（PDF / 图像）或多媒体插件转换器（视频 / 音频），并根据所选 `target_format` 动态显示对应参数组。

## 2. 支持转换能力
- **PDF 导出 (`pdf`)**：支持单图、多图通配符/列表合并、内存 `Image`、文本或字节流导出，提供 `A4/A3/A5/Letter/Legal/Auto` 纸张、`Portrait/Landscape/Auto` 方向、`fit/fit_width/actual` 缩放、`center/top/bottom` 对齐、页边距与 DPI 设置。
- **图像转换 (`png`, `jpg`, `jpeg`, `webp`, `bmp`, `tiff`, `gif`, `ico`)**：支持质量控制、透明底色填充（如 RGBA 转 JPG）、最大边长缩放、ICO 尺寸自动收敛（≤256px）及多图合成动态 GIF。
- **视频 / 音频转换 (`mp4`, `mkv`, `mov`, `webm`, `avi`, `gif`, `mp3`, `wav`, `aac`, `m4a`, `flac`, `ogg`)**：由 `xy_media` 注册转换器，优先调用 FFmpeg 侧车，无 FFmpeg 时提供纯 Rust 原生降级（GIF/图片集转 MP4、音频/视频转 WAV）。

## 3. 输出
- 返回输出目标文件的 `Path` 领域对象。
