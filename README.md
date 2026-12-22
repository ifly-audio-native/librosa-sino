# librosa-sino

librosa-sino 基于 [librosa 0.11.0](https://github.com/librosa/librosa/tree/e403272fc984bc4aeb316e5f15899042224bb9fe)，用于在不同 CPU 架构与软件环境中验证音频和音乐分析功能。源码保留 `import librosa`、原有函数签名和音频处理接口。这里提供源代码、复现方法和平台验证记录。

## 移植验证团队

**iFLYTEK Audio Project Team** 负责跨平台兼容性验证和结果整理。上游实现由 Brian McFee 和 [librosa 开发团队](AUTHORS.md)维护。

## 从源码安装

建议使用 Python 3.10 和独立虚拟环境。下面的命令适用于 Linux 或 macOS，需要 Git、Python 的 venv 模块和 pip。运行完整测试还需 FFmpeg、libsndfile 和 libsamplerate。Debian 或 Ubuntu 可通过 `apt install ffmpeg libsndfile1 libsamplerate0-dev` 安装这三项依赖。

```bash
git clone --recurse-submodules https://github.com/ifly-audio-native/librosa-sino.git
cd librosa-sino
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -U pip
python -m pip install -e '.[tests]'
```

只使用库时，可将最后一条命令换成 `python -m pip install -e .`。本项目保留发行名 `librosa` 和版本号 `0.11.0`。直接从 PyPI 安装同名包会得到上游版本。可以用 `python -c "import librosa; print(librosa.__file__)"` 确认实际加载的源码路径。

### 用一秒钟的正弦波检查安装

下面的例子在内存中生成 440 Hz 的音频，计算短时傅里叶变换并验证重建结果，无需下载样例。

```python
import librosa
import numpy as np

sr = 22050
y = np.sin(2 * np.pi * 440 * np.arange(sr) / sr)
spectrum = librosa.stft(y)
restored = librosa.istft(spectrum, length=len(y))
assert np.allclose(y, restored)
print(librosa.__version__, spectrum.shape)
```

## 验证范围与策略

[核心模块导出声明](librosa/core/__init__.pyi) 显式列出 9 个子模块，供 `lazy_loader.attach_stub` 在运行时读取。信号处理算法沿用上游实现。

librosa 是 Python 原生音频和音乐信息检索库，覆盖音频加载、重采样、短时傅里叶变换、滤波器组、节拍/音高/起始点分析、和弦与谱特征、可视化等能力。其核心计算主要依赖 NumPy、SciPy、Numba、SoundFile、soxr、resampy 和 Matplotlib 等科学计算组件。

国产化工作的重点不是改变算法，而是验证同一份源码在不同处理器、操作系统、Python 解释器及科学计算依赖组合上的可安装性、功能正确性、数值稳定性和测试可复现性：

- 保持上游 API、函数签名、输入输出语义和测试数据不变；
- 优先验证原生 CPU/Python 路径，不以某一厂商的专用加速后端作为通过前提；
- 在 NVIDIA、华为昇腾、海光、寒武纪、摩尔线程和阿里平头哥等环境分别执行，结果独立记录；
- 保留上游 README，方便后续差异审阅和版本同步。

## 国产化评估方案

验收以“固定源码提交 + 平台原生运行环境 + 同一测试数据”为基本单元，不将不同平台的耗时或浮点实现差异直接判定为功能失败。

| 层级 | 验证内容 | 通过标准 |
|---|---|---|
| 环境与安装 | Python、依赖导入、editable install、版本信息 | 依赖可导入，librosa 可安装和调用 |
| 原生全量测试 | 上游 `tests/` 的完整 pytest 套件 | 返回码为 0，失败数和错误数为 0 |
| 测试数据与网络边界 | 内置 `tests/data`、隔离测试、网络测试分别执行 | 明确记录跳过项、xfail/xpass 和网络依赖 |
| 跨平台一致性 | 在各国产化平台重复全量测试 | 各平台独立通过；失败需记录环境、用例和原因 |

`tests/data` 是锁定到 [72bd79e](https://github.com/librosa/librosa-test-data/tree/72bd79e448829187f6336818b3f6bdc2c2ae8f5a) 的 Git 子模块。已有源码目录可执行 `git submodule update --init --recursive` 补齐。

## 使用 Docker 镜像执行原生全量测试

为保证测试环境稳定、隔离且可复现，原生全量测试应在固定版本的 Docker 镜像中执行。镜像预置 Python 3.10 及 librosa 测试所需的科学计算依赖；测试时挂载固定源码 worktree 和 `tests/data`，不在宿主机安装依赖，也不直接修改主 checkout。

当前标准镜像按宿主机架构选择：

```text
amd64: open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py310:v1.0.0-amd64
arm64: open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py310:v1.0.0-arm64
ppu : open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-ppu-py310:v1.0.0-amd64
```

amd64/arm64 标准镜像基于 `python:3.10.16-slim`，仅含 librosa CPU 测试依赖；PPU 镜像基于 T-Head PPU 基础镜像（`base_images/ppu-base:cuda12.ppu-torch-2.5.1-py3.10`），在 CPU 依赖之上额外预置 PPU SDK 与 PPU 兼容版 torch 2.6.0/triton 3.2.0。

建议固定使用镜像 tag 对应的 digest，并在测试报告中记录完整镜像地址、digest、源码提交、宿主机架构和依赖版本。公网环境使用上述地址；已接入阿里云 VPC 的机器可将仓库域名替换为 `open-audio-native-registry-vpc.cn-beijing.cr.aliyuncs.com`。

### Docker 全量测试命令

```bash
# 拉取与宿主机架构匹配的固定镜像

docker pull --platform linux/amd64 \
  open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py310:v1.0.0-amd64

# 在独立源码 worktree 中执行全量测试

docker run --rm --platform linux/amd64 \
  -v /path/to/librosa-worktree:/workspace/librosa \
  -w /workspace/librosa \
  -e MPLBACKEND=Agg \
  open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py310:v1.0.0-amd64 \
  bash -lc 'python -m pytest tests/ -v -ra'
```

arm64 主机将命令中的平台和镜像替换为 `linux/arm64` 及 arm64 镜像。测试完成后应保存 pytest 日志和汇总结果，至少记录收集、通过、失败、跳过、xfailed、xpassed 数量、耗时及失败用例详情。网络依赖测试应单独标记；离线验收使用仓库内置测试数据，不将网络可用性混入功能结论。

### PPU 平台验证方式

阿里平头哥 PPU（PPU-ZW810E）物理主机上没有 docker daemon，容器验证使用 podman 完成，并需将 PPU 设备显式挂入容器：

```bash
# 拉取 PPU 镜像并在容器内验证 PPU 可用性（内置校验脚本：
# Python 3.10 / PPU SDK nvcc+ptxas / torch.cuda 探测 + 8×1 张量 PPU 冒烟）

podman pull open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-ppu-py310:v1.0.0-amd64

podman run --rm --network host --shm-size=16g --cgroups=disabled \
  --security-opt label=disable \
  --device /dev/alixpu --device /dev/alixpu_ctl \
  $(for d in /dev/alixpu_ppu*; do echo --device $d; done) \
  -v /path/to/librosa-worktree:/workspace/librosa \
  open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-ppu-py310:v1.0.0-amd64 \
  /usr/local/bin/validate-librosa-ppu

# 通过校验后，在同一容器参数下执行原生全量测试

podman run --rm --network host --shm-size=16g --cgroups=disabled \
  --security-opt label=disable \
  --device /dev/alixpu --device /dev/alixpu_ctl \
  $(for d in /dev/alixpu_ppu*; do echo --device $d; done) \
  -v /path/to/librosa-worktree:/workspace/librosa \
  -v /path/to/librosa-pooch-cache:/root/.cache/librosa:ro \
  -w /workspace/librosa \
  -e MPLBACKEND=Agg \
  -e CUDA_HOME=/usr/local/PPU_SDK/CUDA_SDK -e CUDA_PATH=/usr/local/PPU_SDK/CUDA_SDK \
  open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-ppu-py310:v1.0.0-amd64 \
  bash -lc 'python -m pytest tests/ -v -ra'
```

与 CPU 平台的两点差异需要注意：一是 pooch 示例数据缓存建议以只读方式挂载到 `/root/.cache/librosa`，避免离线环境下少量网络用例因 librosa.org 下载超时被误计为功能失败；二是 PPU 容器需要 `--shm-size=16g --cgroups=disabled --security-opt label=disable` 及全部 `/dev/alixpu*` 设备挂载，缺省时容器内探测不到 PPU。PPU 平台的测试记录同样按下表格式登记。

## 平台测试结果

下表汇总当前已保存的原生测试记录。`通过/收集` 只表示 pytest 通过用例数与收集用例数；`xfailed`、`xpassed` 和 `skipped` 按 pytest 原始结果保留。未通过或未完成的平台不应被描述为已支持。

| 平台 | 最近记录 | 测试范围 | 结果 | 结论 |
|---|---|---|---|---|
| NVIDIA A40 | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，529 xfailed，38 xpassed | 原生全量通过 |
| 华为昇腾 CANN 8.5 | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，529 xfailed，38 xpassed，191 warnings，456.44 s | 原生全量通过 |
| 海光 BW1000 | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，529 xfailed，38 xpassed，191 warnings，456.07 s | 原生全量通过 |
| 寒武纪 MLU590 | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，523 xfailed，44 xpassed | 原生全量通过 |
| 摩尔线程 S5000 | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，529 xfailed，38 xpassed，191 warnings，418.33 s | 原生全量通过 |
| 阿里平头哥 PPU-ZW810E | 2026-10-13 | full，14,544 collected | ✅ 13,975 passed，0 failed，2 skipped，529 xfailed，38 xpassed，191 warnings，266.80 s | 原生全量通过 |

本次源码基线是在独立 worktree 中完成的全量源码复验。发布前如重新执行，应以新报告中的源码提交和镜像 digest 更新本表。不同平台的测试数量只有在相同测试基线下才可比较，不能将某个平台的结果推断到其他平台。

## 上游与许可证

- 上游项目为 [librosa/librosa](https://github.com/librosa/librosa)。详见[上游原始 README](README_UPSTREAM.md)、[API 文档](https://librosa.org/doc/)和[贡献指南](CONTRIBUTING.md)。
- 上游版权为 Copyright (c) 2013--2023, librosa development team. 代码沿用 [ISC 许可证](LICENSE.md)，请保留版权和许可声明。
- 文档中的 3 个音频示例按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，详见[来源与署名](docs/examples/audio/README.md)。外部下载的音频和测试数据适用各自的许可。
- 跨平台验证由移植验证团队（iFLYTEK Audio Project Team）完成。请在[本仓库的 Issues](https://github.com/ifly-audio-native/librosa-sino/issues) 中反馈验证与复现问题。
