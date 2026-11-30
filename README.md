<div align="center">

# 🎵 Alili 分轨提取
### 本地 AI 音频分轨工作站 · **人声 / 伴奏 / 多轨拆解 / 模型训练一条龙**

![Platform](https://img.shields.io/badge/Windows_10%2F11-64--bit-0078D6?style=flat-square)
![Framework](https://img.shields.io/badge/Electron-45-2b2e3a?style=flat-square)
![AI](https://img.shields.io/badge/PyTorch-2.14.1%20%2B%20CUDA-ee4c2c?style=flat-square)
![Models](https://img.shields.io/badge/模型清单-320%2B-019799?style=flat-square)
![License](https://img.shields.io/badge/License-免费(ISC)-2ecc71?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-ff6aa9?style=flat-square)

**不把 3.5GB 运行时塞进安装包：首次启动按你的显卡自动装 PyTorch，模型按需下载。**

[📺 基础功能教程](#-基础功能教程) • [✨ 功能亮点](#-功能亮点) • [❓ 常见问题](#-常见问题)

---

| 平台 | 下载方式 |
| :--- | :--- |
| 🪟 Windows | [![Quark](https://img.shields.io/badge/☁️_夸克网盘下载-1e90ff?style=flat-square)](https://pan.quark.cn/s/13d1a88fb82c) &nbsp;&nbsp; [![Releases](https://img.shields.io/badge/🚀_Releases下载-24292e?style=flat-square)](https://github.com/xtooou/Alili-StemExtract/releases) |

当前提供 NSIS 安装版、单文件版（standalone）与便携压缩包三种形态，按需选择。

</div>

## 📖 项目简介

**Alili 分轨提取（Alili StemExtract）** 是一款完全本地运行的 AI 音频分轨软件。底层跑的是 pymss / MSST 的 BS-RoFormer 系列模型，界面用 Electron 做成一整套无边框毛玻璃工作台：左边选模型，中间画波形、框时间段，右边试听每一轨，分完直接落到你指定的文件夹。

软件本体只有源码和界面，**Python、PyTorch、ffmpeg、模型都不进安装包**：首次启动按显卡算力自动装配运行时，进模型下载中心挑模型，下载完立刻出现在左侧栏目。训练台也并进同一个安装包，和分轨台共用同一套 runtime 与模型库，训完的权重一键归档就能直接拿来分离。

---

## ✨ 功能亮点

### 🎚️ 五类分离工作流
- **人声提取 / 伴奏提取 / 多轨拆解 / 主唱和声 / 混响降噪**，左侧五个分类栏只列已安装的模型。
- 点模型时现读它自己的 `config.yaml`，按 `training.instruments` 画出轨道 chip（bass / drums / guitar / piano…），勾哪轨出哪轨。
- 多轨模型可任意组合输出，不写死轨道表，换自研模型也不用改代码。

### 🎧 波形选区与边界试听
- WaveSurfer 画整段彩色声波，点一下定起点、再点定终点；两条竖杠可直接拖动改边界。
- 点/拖左右边界自动试听 3 秒，确认切口再分离。
- 只解码选中的那一段送后端，输出文件本身就是选区音频，不做二次裁剪。

### 🧠 320+ 模型库与下载中心
- 内置 320 多条模型清单，按 **首选（同场景最强）→ 备选（按需求换）→ 常规备选 → 专用（特定任务）→ 经典老模型** 的评测梯队排序；每个场景只有一个首选，分数优先采信第三方独立实测，不迷信文件名里的自报 SDR。
- ModelScope / HF 镜像 / HF 官方三源可选，卡片直接显示架构、发布日期、体积、SDR 与中文说明。
- 下载按分类落到 `models\<人声提取|伴奏提取|多轨拆解|主唱和声|混响降噪>\<模型名>\`，权重和 `config.yaml` 一起落盘。

### ⚙️ 运行时按显卡自动装配
- Python 3.13 embeddable → pip → torch 三件套 → 依赖，一条链装完，约 3.5GB。
- 先读 `nvidia-smi` 的算力：sm 7.5 及以上走 `cu130`，Pascal 10 系与无独显走 `cu126`，版本号一致只换后缀，也可手动指定。
- 内置 6 路分段并发 + 断点续传 + 停滞判死换源，装完写 `.ready`，下次启动直接跳过。
- ffmpeg 不预装，首次分离时才按需拉取，只解压 `ffmpeg.exe` / `ffprobe.exe`。

### 💾 输出与工程化细节
- 输出格式 **WAV（24bit PCM）/ MP3（320kbps）**，后端统一出无损 wav 再由自带 ffmpeg 转码。
- 可指定输出目录并记忆，下次启动继续用；跑完一键打开当次输出子目录。
- 支持 `wav / flac / mp3 / m4a / ogg / opus` 输入。

### 🧪 训练台一体化
- 右上角「训练台」打开同一进程的第二个窗口，共用 runtime、models 与显卡。
- 选数据集与 `configs\*.yaml` 模板，界面回填乐器、batch、epoch、lr；改的参数只写进本次运行的 `config.yaml` 副本，不污染模板。
- 实时解析训练日志画 loss 曲线、显示最新 ckpt；训完「归档到模型库」，分轨台刷新即可用。
- 内置环境自检：torch / CUDA 版本、模型参数量、前向显存，失败会把真实异常带回来。

### 🎨 界面与体验
- `chrome-light` / `chrome-default` / `glass-rose` / `glass-lavender` / `aurora-midnight` 五套主题，无边框磨砂窗口 + 横向滑出色盘。
- 作者打赏卡片内置「手动更新（夸克网盘）」与「作者仓库」入口；在线更新走 GitHub Releases，国内自动切加速节点。

---

## 📸 界面预览

| 主界面 | 模型下载中心 |
| :---: | :---: |
| ![主界面](docs/preview-main.png) | ![模型下载中心](docs/preview-download.png) |
| 五类模型栏 + 波形舞台 | 梯队排序 / 三源下载 |

| 训练台 | 主题换肤 |
| :---: | :---: |
| ![训练台](docs/preview-trainer.png) | ![主题](docs/preview-theme.png) |
| 模板回填 + loss 曲线 | 五套主题随时切换 |

---

## 📺 基础功能教程

> 完整视频教程正在筹备中，可先关注作者 B 站主页获取最新动态：
>
> 👉 **B 站教程空间**：https://space.bilibili.com/67359822
>
> （具体教学视频上线后，此处会补充对应分集链接。）

**图文速览：**
1. 首次启动 → 点「运行时未装配」按提示装配 Python / PyTorch（放后台跑，可中断续装）。
2. 打开左下角「模型下载中心」，选下载源，按分类挑模型，下载完自动出现在左侧栏目。
3. 拖入音频 → 在波形上框选时间段 → 勾选要输出的轨道、选 WAV / MP3 → 开始分离。
4. 想自己训练：右上角「训练台」→ 选数据集与模板 → 起进程 → 训完归档到模型库。

---

## ❓ 常见问题

**Q：为什么首次启动要下载好几个 GB？**
> 安装包里只有软件本体与源码，Python、PyTorch（约 3.5GB）和模型都在首次使用时按需拉取。这样安装包能小一半以上，也避免把用不到的 CUDA 版本塞进硬盘。装配在后台进行，中途关掉下次继续。

**Q：没有 NVIDIA 显卡能用吗？**
> 能。程序会按算力自动选 `cu130` 或 `cu126` 轮子；没有独显时走 cu126，CPU 也能跑，只是速度慢很多。换显卡后重跑一次 `--steps torch --force` 即可换装对应版本。

**Q：模型存在哪？换电脑怎么迁移？**
> 默认在软件目录的 `models\<分类>\<模型名>\`，也可以在「全局设置」里改默认模型目录。整个 `models` 文件夹拷走即可迁移；自己训练的模型归档后也是同样的目录结构。

**Q：想删掉某个已安装的模型怎么弄？**
> 左栏模型列表里对着模型点右键 →「删除模型」→ 确认即可。权重和配套 `config.yaml` 会进系统回收站（能还原），文件夹空了会一起收掉；需要时还能在下载中心重新下载。

**Q：支持哪些音频格式？能只分一段吗？**
> 输入支持 `wav / flac / mp3 / m4a / ogg / opus`。波形上可以直接框选起止时间，只分离这一段，输出就是选区内容。

**Q：软件会把我的音频上传到云端吗？**
> 不会。分离、训练、试听全部在本机完成，模型从公开镜像下载，音频不出本地。

**Q：安装版、单文件版、便携包有什么区别？**
> 安装版（setup）走 NSIS，带卸载与自动更新，推荐日常使用；单文件版（standalone）双击即用，适合临时机器；便携包是解压目录，放移动硬盘或 U 盘最方便，三种形态功能完全一致。

**Q：怎么更新？**
> 在线更新读取 GitHub Releases 的最新版本；国内网络可在「作者打赏」卡片点「手动更新」跳转夸克网盘。

---

## 📄 开源协议

本项目采用 **ISC** 协议，可免费用于个人与商业用途。作者：**阿里里**。

⭐ 如果这个项目帮到了你，欢迎 Star 与分享！
