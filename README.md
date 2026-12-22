# librosa-sino

librosa-sino 基于 [librosa 1.1.0](https://github.com/librosa/librosa/tree/052e15f59e858bc32effb31323284a73314eb0c3)，用于在不同 CPU 架构与软件环境中验证音频和音乐分析功能。Python 导入名仍为 `librosa`。这里提供源代码、复现方法和平台验证记录。

## 移植验证团队

**iFLYTEK Audio Project Team** 负责跨平台兼容性验证和结果整理。上游实现由 Brian McFee 和 [librosa 开发团队](AUTHORS.md)维护。

## 从源码安装

本版本要求 Python 3.13 或更高版本，建议使用独立虚拟环境。下面的命令适用于 Linux 或 macOS，需要 Git、Python 的 venv 模块和 pip。运行完整测试还需 FFmpeg、libsndfile 和 libsamplerate。Debian 或 Ubuntu 可通过 `apt install ffmpeg libsndfile1 libsamplerate0-dev` 安装这三项依赖。

```bash
git clone https://github.com/ifly-audio-native/librosa-sino.git
cd librosa-sino
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -U pip
python -m pip install -e '.[tests]'
```

只使用库时，可将最后一条命令换成 `python -m pip install -e .`。本项目保留发行名 `librosa` 和版本号 `1.1.0`。直接从 PyPI 安装同名包会得到上游版本。可以用 `python -c "import librosa; print(librosa.__file__)"` 确认实际加载的源码路径。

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

[核心模块导出声明](librosa/core/__init__.pyi) 保留 8 个原有子模块的显式导出，供 `lazy_loader.attach_stub` 在运行时读取。信号处理算法沿用上游实现。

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
| 测试数据与网络边界 | 区分本地样本、隔离测试和网络测试 | 明确记录跳过项、xfail/xpass 和网络依赖 |
| 跨平台一致性 | 在各国产化平台重复全量测试 | 各平台独立通过；失败需记录环境、用例和原因 |

### 1.1.0 基线与兼容性

- [依赖声明](pyproject.toml)要求 Python ≥ 3.13、NumPy ≥ 2.3 和 SciPy ≥ 1.15。绘图及图像对比测试要求 Matplotlib ≥ 3.11。
- 部分测试直接生成信号，另有用例使用仓库中的音频文件或下载示例。安装测试依赖后，可运行 `python -m pytest tests/ --librosa-isolation` 跳过标记为需要网络的用例。
- `librosa.stream` 默认重采样至 22,050 Hz。需要原采样率时请显式传入 `sr=None`。接口说明见[上游变更记录](docs/changelog.rst)。

## librosa 1.1.0 镜像与验证记录

本版验证使用 CPU 镜像 `librosa-cpu-py313`，内含 Python 3.13.18、NumPy 2.5.5、SciPy 1.18.1、Matplotlib 3.11.2 和 pytest 9.2.0。镜像提供依赖，运行时挂载同一版本的源码和只读示例缓存。

### 从阿里云拉取镜像

运行 `uname -m` 查看主机架构，选择对应的一组命令。使用 Podman 时，将命令中的 `docker` 换成 `podman`。

**AMD64（x86_64）**

```bash
image=open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py313:v1.0.0-amd64
docker pull --platform linux/amd64 "$image"
```

**ARM64（aarch64）**

```bash
image=open-audio-native-registry.cn-beijing.cr.aliyuncs.com/hy_cnport/librosa-cpu-py313:v1.0.0-arm64
docker pull --platform linux/arm64 "$image"
```

拉取后可运行 `docker run --rm --pull never --network none "$image" python -V`，预期输出为 `Python 3.13.18`。已拉取镜像时，可跳过离线加载，直接[准备示例数据](#准备示例数据)。

### 从本地归档离线加载

| 主机架构 | 导出文件 | 加载后的本地标签 |
|---|---|---|
| x86_64 / amd64 | `librosa-cpu-py313_v1.0.0-amd64.tar` | `librosa-cpu-py313:v1.0.0-amd64` |
| aarch64 / arm64 | `librosa-cpu-py313_v1.0.0-arm64.tar` | `librosa-cpu-py313:v1.0.0-arm64` |

已有镜像归档及配套的 `.sha256` 文件时，可在归档所在目录执行以下命令。ARM64 主机将 `arch` 设为 `arm64`。

```bash
arch=amd64
file="librosa-cpu-py313_v1.0.0-$arch.tar"
image="librosa-cpu-py313:v1.0.0-$arch"
sha256sum -c "$file.sha256" &&
docker load -i "$file" &&
docker run --pull never --rm --network none "$image" python -V
```

### 准备示例数据

全量测试使用 [librosa/data 的 audio 目录](https://github.com/librosa/data/tree/d151e0470d92f6bd3c8822e0f255e4376bdf6184/audio)中的 74 个文件，包括示例音频、许可和引用索引。在联网的 Linux 主机上执行以下命令，获取本次验证使用的版本。

```bash
cache_root=$(mktemp -d) &&
git clone https://github.com/librosa/data.git "$cache_root/data" &&
git -C "$cache_root/data" checkout --detach d151e0470d92f6bd3c8822e0f255e4376bdf6184 &&
export LIBROSA_DATA_DIR="$cache_root/data/audio"
```

已有完整缓存时，可直接将 `LIBROSA_DATA_DIR` 设为 `audio` 目录的绝对路径。复制到离线主机时请保留目录内的符号链接，并在目标机上重新设置该变量。

### 运行全量测试

在同一终端进入源码根目录，确保已设置 `image` 和 `LIBROSA_DATA_DIR`。容器以只读方式挂载源码和示例数据，在独立的临时目录中断网运行测试。

```bash
docker run --rm --pull never --network none --user "$(id -u):$(id -g)" \
  -v "$PWD:/src:ro" -v "${LIBROSA_DATA_DIR:?请先设置示例缓存目录}:/audio:ro" \
  -e LIBROSA_DATA_DIR=/audio -e HOME=/tmp -e NUMBA_CACHE_DIR=/tmp/numba \
  -e OPENBLAS_NUM_THREADS=1 -e MKL_NUM_THREADS=1 -e OMP_NUM_THREADS=1 -e NUMBA_NUM_THREADS=2 \
  "$image" bash -ec '
    mkdir /tmp/test && cd /tmp/test
    cp -R /src/librosa /src/tests /src/pyproject.toml .
    python -m pytest tests/ -v -ra
  '
```

### 1.1.0 原生 CPU 全量测试

以下为 2026-12-22 的完整 pytest 记录。A800 与 910B 的结果来自打包后的本机验证，其余平台从各自的共享存储加载镜像。平台名称标识运行主机，测试仅覆盖 CPU 路径。

| 平台 | 架构 | 容器引擎 | 收集 | 通过 | 失败 | 错误 | 耗时（秒） |
|---|---|---|---:|---:|---:|---:|---:|
| NVIDIA A800 | amd64 | Docker | 10,057 | 10,040 | 0 | 0 | 220.76 |
| 华为昇腾 910B | arm64 | Docker | 10,057 | 10,040 | 0 | 0 | 336.23 |
| 海光 BW1000 | amd64 | Docker | 10,057 | 10,040 | 0 | 0 | 310.63 |
| 寒武纪 MLU590 | amd64 | Docker | 10,057 | 10,040 | 0 | 0 | 346.33 |
| 摩尔线程 S5000 | amd64 | Docker | 10,057 | 10,040 | 0 | 0 | 251.19 |
| 平头哥 PPU-ZW810E | amd64 | Podman | 10,057 | 10,040 | 0 | 0 | 188.66 |

每个平台另有 2 项上游已标记失效的测试跳过。Ogg Vorbis 负偏移定位测试中，6 项按预期失败（XFAIL），9 项意外通过（XPASS）。表中通过数采用 pytest 的普通通过数。

## 上游与许可证

- 上游项目为 [librosa/librosa](https://github.com/librosa/librosa)。详见[上游原始 README](README_UPSTREAM.md)、[API 文档](https://librosa.org/doc/)和[贡献指南](CONTRIBUTING.md)。
- 上游版权为 Copyright (c) 2013--2026, librosa development team. 代码沿用 [ISC 许可证](LICENSE.md)，请保留版权和许可声明。
- 外部下载的音频和测试数据适用各自的许可。
- 跨平台验证由移植验证团队（iFLYTEK Audio Project Team）完成。请在[本仓库的 Issues](https://github.com/ifly-audio-native/librosa-sino/issues) 中反馈验证与复现问题。
