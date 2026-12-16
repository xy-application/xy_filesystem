# 写入文件内容 (FileWrite)

## 1. 功能概述
将文本字符串、原始字节流、内存图像矩阵或 PDF 文档持久化保存到电脑本地磁盘文件。

## 2. 核心特性
- **多模式写入与格式推导**：
  - `as_auto`（默认）：根据数据源类型与文件扩展名自动推导（图像/PDF/文本/字节）。
  - `as_binary`：将原始字节流写入磁盘。
  - `as_text`：将文本写入磁盘。
  - `as_image`：将内存 `Image` 对象编码为 PNG/JPG/WebP/BMP 保存。
  - `as_pdf`：将 `Image` 转换为 PDF 格式文档导出。
- **目录自动创建与重名解决**：若目标输出文件夹不存在自动递归创建；自动解析重名文件序号解决冲突。
- **检索别名兼容**：支持通过 `ImageSave`、`保存图片`、`save_image` 等关键词检索到本动作。

## 3. 参数说明

| 属性名称 | 参数类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `folder` | `MixedType` | `""` | 输出存储的父文件夹目录路径 |
| `filename` | `MixedType` | `"output.txt"` | 写入目标文件的文件名（含扩展名） |
| `source` | `MixedType` | `""` | 待写入的数据、文本、字节流或 `Image` 领域对象 |
| `write_mode` | `MixedType` | `"as_auto"` | 写入模式：`as_auto`, `as_binary`, `as_text`, `as_image`, `as_pdf` |

## 4. 输出
- 返回写入成功的目标文件绝对路径对象（`Path`）。
