# 读取完整文件 (FileRead)

## 1. 功能概述
从磁盘读取指定文件的全部内容为原始二进制字节流 (`Bytes`)、文本字符串 (`String`) 或内存图像对象 (`Image`)。

## 2. 核心特性
- **多模式融合读取**：
  - `as_binary`（默认）：读取无损字节流，输出 `Bytes` 领域对象。
  - `as_text`：使用 UTF-8 及平滑容错解码读取文本，杜绝非标文本崩塌。
  - `as_image`：快速解码 PNG/JPG/BMP/WebP 等图像为 `Image` 领域对象。
- **无锁 Python 安全防护**：防范 PyO3 线程指示器残留引发的级联崩溃。
- **检索别名兼容**：支持通过 `ImageLoad`、`加载图片`、`load_image` 等关键词直接检索到本动作。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `file` | `MixedType` | `""` | 待读取的目标磁盘文件路径 |
| `read_mode` | `MixedType` | `"as_binary"` | 读取模式：`as_binary`(原始字节), `as_text`(UTF-8文本), `as_image`(图像对象) |

## 4. 输出
- `as_binary` 模式：返回二进制字节流 (`Bytes`)。
- `as_text` 模式：返回字符串 (`String`)。
- `as_image` 模式：返回图像对象 (`Image`)。
