# 火影忍者手游替身计时器 · 端侧 AI 模型独立发布仓库

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

本仓库是 [naruto-substitute-timer](https://github.com/fangxiaobaiqaq1/naruto-substitute-timer) 的**独立 AI 模型发布与历史归档仓库**，同步镜像至 [Gitee (`xiaobaiqaq/naruto-substitute-models`)](https://gitee.com/xiaobaiqaq/naruto-substitute-models)。

- **与软件版本解耦**：模型随训练与新忍者追加独立更新（按日期编号，如 `m2026.12.18`、`m2026.12.20`），Windows 与 Android 客户端可在应用内免重启热更新模型，无需重装软件。
- **永久保留历史模型版本**：GitHub Releases 与 Gitee Releases 均完整保留全部历史模型版本及校验文件，客户端可随时查看历史变更并一键回滚或切换至任意兼容的历史模型版本。
- **零第三方云依赖**：所有模型在本地离线推理，支持桌面端 ONNX（CPU INT8 + DirectML FP32）与移动端 6.5 MiB 零依赖原生 C++ NEON `NTM1`。

详细模型结构、输入/输出张量规范与接入代码见 [`models/README.md`](models/README.md)。

## 每个模型 Release 包含的附件

| 文件名 | 说明 |
| --- | --- |
| `model-manifest.json` | 模型版本、格式契约（`onnx-v1` / `ntm1`）、最低兼容软件版本 `min_app_version`、各子模型参数与包 SHA-256 |
| `naruto-models-desktop.tar.gz` | Windows / 桌面端 ONNX 模型与 242+ 忍者 128D 特征库（约 6.8 MiB；复用软件内置 DirectML 运行库） |
| `naruto-models-mobile.tar.gz` | Android 原生 C++ `NTM1` 模型与 FP16 特征库（约 6.5 MiB） |
| `SHA256SUMS.txt` | 全部附件的 SHA-256 校验清单 |

## 发布新模型版本

1. 更新 `models/` 下的桌面 ONNX 与移动端 `NTM1` 模型文件；
2. 新建更新说明 `releases/mYYYY.MM.DD.md`（若同日二次发布可用 `mYYYY.MM.DD.2`）；
3. 提交并推送标签 `git tag mYYYY.MM.DD && git push origin main --tags`，GitHub Actions 自动校验打包并发布 GitHub Release（若已配置 `GITEE_TOKEN` 则同步镜像到 Gitee，否则可触发主仓库 `Mirror Models Gitee` 工作流镜像）。

## 许可

本仓库自研模型结构、权重文件、特征图库与配套打包脚本采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（`LicenseRef-MITNC-1.0`）：除明确排除 **Anthropic / Claude** 及其关联方、爬虫、训练/微调/蒸馏/评测管线与产品外，对其他所有人保留 MIT 级别自由使用、修改与分发权限。其中 `M3` 骨干微调自 Apache-2.0 的 `MobileNetV4-Conv-Small`；游戏角色名称、画面与商标权利仍归各自版权方所有。
