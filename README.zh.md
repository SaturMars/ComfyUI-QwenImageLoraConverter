# ComfyUI Qwen LoRA Converter Node

[🇨🇳 中文版本](README.zh.md) | [🇺🇸 English](README.md)

这是一个ComfyUI自定义节点，用于将modelscope平台上训练的Qwen-Image的LoRA文件转换为ComfyUI可以识别的格式。

## 使用方法

1. 将此文件夹复制到ComfyUI的`custom_nodes`目录下
2. 重启ComfyUI
3. 在节点列表中找到"Qwen-Image Lora Converter"节点
4. 从下拉框选择要转换的LoRA文件
5. 运行工作流，节点会自动完成转换并保存

转换后的文件会保存在原Lora目录下，文件名格式为：`原始文件名_converted.safetensors`，按R键或F5刷新ComfyUI即可看到Lora。

## 许可证

本项目是开源项目，采用MIT许可证。
