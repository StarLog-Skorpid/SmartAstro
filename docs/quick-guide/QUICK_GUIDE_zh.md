<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · 快速指南</h1>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md) · [PDF](../pdf/SmartAstro_Quick_Guide_ZH.pdf)

<p align="center"><b>只需点击几下，就能把智能望远镜的叠加图像变成完成的天文照片。</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## 目录

- [1. 开始之前](#1-开始之前)
  - [1.1 下载和启动](#11-下载和启动)
  - [1.2 附加程序](#12-附加程序)
  - [1.3 你的图像](#13-你的图像)
- [2. 快速方式：自动流程](#2-快速方式自动流程)
- [3. 精细方式：逐步处理](#3-精细方式逐步处理)
  - [3.1 六个阶段](#31-六个阶段)
  - [3.2 哈勃色调](#32-哈勃色调)
- [4. 保存和分享](#4-保存和分享)
- [5. 小提示](#5-小提示)

---

## 1. 开始之前

### 1.1 下载和启动

从 GitHub 的 <b>Releases</b> 页面下载最新的 `SmartAstro.exe`，放进一个单独的文件夹，然后双击启动。无需安装。第一次启动时选择语言。

> <b>Windows SmartScreen：</b> SmartAstro 是免费程序，没有购买签名证书。因此第一次启动时，Windows 可能显示“Windows 已保护你的电脑”。请点击<b>更多信息</b>，然后点击<b>仍要运行</b>。

### 1.2 附加程序

<img src="../img/manual/zh/first_found.jpg" align="right" width="364" alt="附加程序">

第一次启动时，SmartAstro 会在你的电脑上查找可以配合使用的程序。刚开始只需两个免费程序：

- <b>GraXpert</b>：降噪、锐化、去除渐变。
- <b>StarNet</b>：去除星点，让你可以单独处理星云。

也支持 Cosmic Clarity、SyQon 和 RC Astro（付费），但不是必需的。在 <b>设置 › 外部程序</b> 中，<b>下载</b> 会打开开发者的页面，<b>测试</b> 用一张小图检查一切是否正常。

<br clear="right">

### 1.3 你的图像

<img src="../img/manual/zh/filter_dialog.jpg" align="right" width="364" alt="你的图像">

最好使用线性的叠加图像，也就是望远镜直接保存的文件。它看起来还很暗。SmartAstro 可以读取 FITS、XISF、TIFF、PNG 和 JPG。<b>把文件直接拖到窗口上</b>，或者使用 <b>文件 › 打开图片</b>。同一天体的多个文件请一起打开。

接着 SmartAstro 会询问拍摄时使用的滤镜。文件里通常已有记录，你只需点击 <b>是的，正确</b> 确认。

<br clear="right">

## 2. 快速方式：自动流程

自动流程可以独立处理一张图像或整个文件夹。它会测量每张图像，并自动选择合适的数值。

1. 点击顶部菜单栏中的 <b>自动流程</b>。
2. 用 <b>选择文件</b> 或 <b>选择文件夹</b> 选择图像。如果已经打开了一张图像，请选择 <b>当前图像</b>。
3. 保持选中 <b>推荐设置</b>，并检查右侧一列的滤镜。
4. 以后还想修改？请勾选 <b>保留所有中间步骤</b>。
5. 点击 <b>开始</b>。上方会显示大约需要多长时间。

<p align="center"><img src="../img/manual/zh/auto_dialog.jpg" width="728" alt="快速方式：自动流程"><br><sub>五个文件得到三张图像：SmartAstro 会自动识别哪些文件属于同一组。</sub></p>

完成的图像保存在拍摄文件旁边的 <b>SmartAstro 结果</b> 文件夹中。使用双窄带滤镜拍摄的星云已经带有哈勃色调。

## 3. 精细方式：逐步处理

在这里由你自己决定。每个步骤打开时都已填好 SmartAstro 为你的图像推荐的数值，所以不必弄懂每个滑块。

<p align="center"><img src="../img/manual/zh/window_full.jpg" width="100%" alt="精细方式：逐步处理"><br><sub>1 菜单 · 2 阶段 · 3 步骤 · 4 选项 · 5 图像 · 6 快照 · 7 保存结果</sub></p>

1. 左上方是六个<b>阶段</b>，下面是所选阶段的<b>步骤</b>。
2. 点击 <b>执行</b>。程序计算这一步，你会在图像中看到结果。
3. 不满意？移动滑块，再次点击 <b>执行</b>。<b>↺ Auto</b> 可恢复推荐值。
4. <b>下一步 →</b> 进入下一步，<b>跳过</b> 跳过当前步骤。

每个计算过的步骤都会作为<b>快照</b>保留在右侧。双击即可回到该状态，<b>Ctrl+Z</b> 撤销最后一步。你的原始图像永远不会被改动。

### 3.1 六个阶段

| 阶段 | 做什么 |
|---|---|
| <b>准备</b> | 裁掉边缘、确定天空位置、去除热像素、渐变和背景偏色 |
| <b>校准</b> | 根据恒星得到自然的颜色、去除绿色偏色，星系还可以加入 Hα 颜色 |
| <b>净化</b> | 锐化、降噪、去除星点 |
| <b>拉伸</b> | 让暗的图像变亮，然后用曲线微调对比度 |
| <b>颜色</b> | 哈勃色调、颜色偏移和饱和度 |
| <b>精修</b> | 局部对比度、去除雾感、放回星点、平滑最后的颗粒 |

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="六个阶段"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="六个阶段"><br><sub>最重要的时刻：拉伸让图像中的内容显现出来。</sub></p>

### 3.2 哈勃色调

<img src="../img/manual/zh/opt_hubble.jpg" align="right" width="260" alt="哈勃色调">

对于使用双窄带或窄带滤镜拍摄的星云，有一个专门的步骤 <b>哈勃工作室</b>。它把氢和硫染成金色，把氧染成蓝色。

- 最简单：选择 <b>Soft</b>，然后点击 <b>执行</b>。
- 更多控制：<b>打开哈勃工作室</b> 分五步带你调整调色板、颜色和结构。
- 有经验的用户：<b>专家</b>模式提供十二种调色板和全部设置。

普通彩色图像会跳过这一步。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="哈勃色调"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="哈勃色调"><br><sub>使用 Soft 调色板的处理前和处理后</sub></p>

## 4. 保存和分享

<img src="../img/manual/zh/export_dialog.jpg" align="right" width="458" alt="保存和分享">

点击右上角的 <b>保存结果</b>，或按 <b>Ctrl+E</b>。

- <b>JPG</b> 适合分享，<b>PNG</b> 或 <b>TIFF</b> 适合打印和后期编辑，<b>FITS</b> 供其他天文软件使用。
- <b>尺寸</b>：全分辨率或更小，例如用于论坛或 Instagram。
- <b>图片中显示</b>：天体名称、签名、信息框等。

<br clear="right">

<img src="../img/manual/zh/beforeafter_dialog.jpg" align="right" width="458" alt="保存和分享">

<b>输出</b> 菜单中还有更多功能：

- <b>处理前/后</b>：叠加图像和结果并排显示。
- <b>流程图</b>：把所有步骤拼成一张图。
- <b>Processing Clip</b>：用一段短视频展示处理过程。

<br clear="right">

## 5. 小提示

- 以后继续：<b>文件 › 保存项目</b>（Ctrl+S）会保存所有快照。
- 对比：<b>A/B 对比</b>（Ctrl+B）把图像分成处理前和处理后。
- 说明：把鼠标停在按钮或滑块上。
- 自己的流程：<b>工作流程 › 保存工作流程</b> 会记住步骤、工具和数值。
- 遇到问题？<b>设置 › 报告问题</b> 会生成一个文件，你可以把它发送到所显示的地址。
- 更多内容：右上角的<b>问号</b>可以打开完整用户手册和视频教程。

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>IC 410，用 SmartAstro 处理</sub></p>

---

📖 **[每个步骤和每个滑块的详细说明：完整用户手册](../manual/MANUAL_zh.md)**

