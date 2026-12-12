# GPT-SoVITS 云镜像使用指南

适用于已装好 GPT-SoVITS 的 Linux GPU 实例。先选版本，再检查镜像。**如果训练页已有 `v5dev` 和 `v5turbo`，直接跳到[检查权重](#检查权重)，无需合并代码。**

## GSV 各版本对比

| 版本 | 原生输出 | 推理时参考文本 | 本 Fork 的 SoVITS 训练入口 | 选用建议 |
| --- | --- | --- | --- | --- |
| V1 | 32 kHz | 可省略 | 未列出 | 复现早期项目，沿用已有 V1 权重 |
| V2 | 32 kHz | 可省略 | 常规训练 | 增加韩语和粤语支持，改善低音质参考音频的合成效果 |
| V2Pro | 32 kHz | 可省略 | 常规训练，默认选中 | 训练素材质量参差时可先试。原文指出显存占用略高于 V2 |
| V2ProPlus | 32 kHz | 可省略 | 常规训练 | 与 V2Pro 使用不同底模。可用同一段素材试听两者，已有 Plus 权重时选这一项 |
| V3 | 24 kHz | 必填 | 未列出 | 适合复现 V3 项目。原生 24 kHz，超分需额外模型 |
| V4 | 48 kHz | 必填 | LoRA | 修复 V3 的金属音问题。合成风格较依赖参考音频，建议选干净的录音 |
| V5 Dev | 48 kHz | 必填 | LoRA，选 `v5dev` | 想先听零样本音色相似度时可从这里开始，推理管线默认 32 步 |
| V5 Turbo | 48 kHz | 必填 | LoRA，选 `v5turbo` | 优先考虑推理耗时时可先试，推理管线默认 4 步 |

“可省略”仅指参考音频的逐字稿，仍需提供参考音频。原生输出不含超分。V5 的步数取自 [TTS 推理管线](GPT_SoVITS/TTS_infer_pack/TTS.py) 未指定 `sample_steps` 时的设置，WebUI 可另传参数。步数不能直接换算成加速倍数。

表格按[中文版本说明](docs/cn/README.md#v2-更新说明)、[训练版本列表](webui.py)、[底模配置](config.py)和[推理代码](GPT_SoVITS/inference_webui.py)整理。训练入口表示界面可选，V5 两个版本尚未在本镜像完成端到端训练验证。

### 零样本音色相似度

下图来自[项目中文文档](docs/cn/README.md)，测试集为 SeedTTS Eval Testset_CN2020。它比较直接使用底模的音色相似度，不能据此判断微调后的排名、训练显存或推理耗时。

![SeedTTS 中文测试集零样本音色相似度对比](https://github.com/user-attachments/assets/8c2a0e0a-7212-4b77-b5ef-2d192e09127f)

## 检查镜像

打开云平台终端，进入镜像原有的 Python 环境。下面以仓库 Dockerfile 的工作目录为例。其他镜像请换成实际包含 `webui.py` 的目录。

```bash
cd /workspace/GPT-SoVITS
pwd
grep -A 4 'version_checkbox = gr.Radio' webui.py
grep -n 'class CFMV5' GPT_SoVITS/module/models_v5.py
grep -n 'CFMV5' GPT_SoVITS/module/models.py
python -c 'import torch; print(torch.__version__, torch.cuda.is_available())'
```

- **已有两个 V5 选项**，且两个模型文件都有匹配结果，跳过合并。
- **只有选项缺失**，两个模型文件都有匹配结果，可按下节恢复入口。
- **模型文件缺失或没有匹配结果**，先换用包含 V5 实现的镜像，或在独立目录部署[完整 Fork](https://github.com/AI-Hobbyist/GPT-SoVITS)。仅修改菜单无法补齐训练代码。
- **CUDA 显示 False**，先核对实例是否分配了 GPU，以及终端和镜像启动脚本使用的 Python 环境是否一致。

## 只合并 V5 入口

先保存正在进行的任务，停止主 WebUI。以下两种方式任选一种。[提交 25c4fe8](https://github.com/AI-Hobbyist/GPT-SoVITS/commit/25c4fe870c7e828e93e8b673c15faf29cbedd183) 只向版本列表追加两项，不包含权重。

### 方式一 · 镜像保留了 Git 仓库

```bash
git rev-parse --show-toplevel
git status --short
```

确认仓库根目录就是当前项目，工作区干净且 Git 已配置提交身份，再执行以下命令。直接从 Fork 获取代码会保留镜像原有的 `origin`。

```bash
git fetch https://github.com/AI-Hobbyist/GPT-SoVITS.git main &&
git cherry-pick 25c4fe870c7e828e93e8b673c15faf29cbedd183
```

如果出现合并冲突，用 `git cherry-pick --abort` 取消本次操作。成功后用 `git log -1 --oneline` 确认提交。若需撤销，执行 `git revert <本地新提交的哈希>`，使用本地日志显示的哈希。

### 方式二 · 镜像只有源码

在项目根目录执行。脚本只修改与旧版完全匹配的唯一一处选项，并保留原文件备份。如果已有备份或源码不同，脚本会停止。

```bash
python - <<'PY'
from pathlib import Path

path = Path("webui.py")
data = path.read_bytes()
old = b'choices=["v2", "v2Pro", "v2ProPlus", "v4"]'
new = b'choices=["v2", "v2Pro", "v2ProPlus", "v4", "v5dev", "v5turbo"]'
if data.count(old) != 1 or new in data:
    raise SystemExit("版本列表不匹配或已经更新，请检查 webui.py")
updated = data.replace(old, new)
compile(updated, str(path), "exec")
with Path("webui.py.before-v5").open("xb") as backup:
    backup.write(data)
path.write_bytes(updated)
PY
```

如需恢复，确认之后没有其他编辑，再执行 `cp webui.py.before-v5 webui.py`。

## 检查权重

沿用镜像已有的 BERT、HuBERT 等公共模型。V5 还需要以下文件，两个 SoVITS 底模按所选版本准备即可。

| 用途 | 相对项目根目录的路径 |
| --- | --- |
| 两版共用 GPT | `GPT_SoVITS/pretrained_models/s1v3.ckpt` |
| V5 Dev | `GPT_SoVITS/pretrained_models/gsv-v5-pretrained/s2Gv5dev.pth` |
| V5 Turbo | `GPT_SoVITS/pretrained_models/gsv-v5-pretrained/s2Gv5turbo.pth` |
| 当前推理 WebUI 加载的声码器 | `GPT_SoVITS/pretrained_models/gsv-v4-pretrained/vocoder.pth` |

缺少文件时，从[预训练模型库](https://huggingface.co/lj1995/GPT-SoVITS/tree/main)按表中目录下载。若模型目录是符号链接，先用 `readlink -f GPT_SoVITS/pretrained_models` 确认实际存储位置。

## 启动、微调与导出

1. 使用镜像原有启动按钮重启 WebUI。手动启动时，在项目根目录运行 `python webui.py`。两种方式选一种，避免端口冲突。
2. 在云平台的端口映射中打开主界面，默认端口为 `9874`。进入训练页，在“训练模型的版本”选择目标版本，确认预训练权重路径随之更新。若只想试听底模，直接进入 **1C 推理**，选择对应底模和 GPT 权重。
3. 微调时填写新实验名。在 **1A 训练集格式化工具** 中指定音频目录和标注文件，执行“一键三连”。标注每行格式为 `音频路径|说话人|语言|文本`，例如 `/data/wavs/001.wav|speaker01|zh|今天的天气很好。`。路径必须能在实例内访问。
4. 在 **1B 微调训练** 中按需启动 SoVITS 和 GPT 训练。检查训练日志和生成的权重文件。显存不足时先降低 batch size。
5. 在 **1C 推理** 中刷新权重列表，选取对应的 SoVITS 与 GPT 权重。推理页默认端口为 `9872`。使用 V5 时上传清晰的参考录音，填写与录音一致的文本，再输入目标句子合成试听。
6. 释放实例前，将 `logs/<实验名>/`、训练素材和权重复制到持久盘或下载到本地。Dev 权重目录为 `SoVITS_weights_v5dev/` 和 `GPT_weights_v5dev/`，Turbo 对应 `SoVITS_weights_v5turbo/` 和 `GPT_weights_v5turbo/`。保留所用底模，便于后续加载 LoRA。
