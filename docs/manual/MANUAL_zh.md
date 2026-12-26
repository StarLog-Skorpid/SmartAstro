<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · 用户手册</h1>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md) · [PDF](../pdf/SmartAstro_Manual_ZH.pdf)

<p align="center"><b>从第一次启动到成品图像：全部菜单、全部步骤、哈勃工作室及其专家模式、自动流程和所有输出方式。</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## 目录

- [1. 入门](#1-入门)
  - [1.1 你需要什么](#11-你需要什么)
  - [1.2 可以打开哪些图像](#12-可以打开哪些图像)
  - [1.3 七步完成第一张图像](#13-七步完成第一张图像)
- [2. 程序窗口](#2-程序窗口)
  - [2.1 概览](#21-概览)
  - [2.2 标题栏](#22-标题栏)
  - [2.3 阶段和步骤](#23-阶段和步骤)
  - [2.4 选项](#24-选项)
  - [2.5 图像和工具栏](#25-图像和工具栏)
  - [2.6 快照](#26-快照)
  - [2.7 比较](#27-比较)
- [3. 菜单](#3-菜单)
  - [3.1 文件](#31-文件)
  - [3.2 输出](#32-输出)
  - [3.3 视图](#33-视图)
  - [3.4 工作流程](#34-工作流程)
  - [3.5 融合、自动流程和 YouTube](#35-融合自动流程和-youtube)
  - [3.6 设置](#36-设置)
- [4. 阶段和步骤](#4-阶段和步骤)
  - [4.1 阶段：准备](#41-阶段准备)
  - [4.2 阶段：校准](#42-阶段校准)
  - [4.3 阶段：净化](#43-阶段净化)
  - [4.4 阶段：拉伸](#44-阶段拉伸)
  - [4.5 阶段：颜色](#45-阶段颜色)
  - [4.6 阶段：精修](#46-阶段精修)
- [5. 哈勃工作室](#5-哈勃工作室)
  - [5.1 三种方式](#51-三种方式)
  - [5.2 简单模式](#52-简单模式)
  - [5.3 三项检查](#53-三项检查)
  - [5.4 专家模式](#54-专家模式)
  - [5.5 十二种调色板](#55-十二种调色板)
  - [5.6 小提示](#56-小提示)
- [6. 自动流程](#6-自动流程)
  - [6.1 选择图像](#61-选择图像)
  - [6.2 设置步骤](#62-设置步骤)
  - [6.3 选择输出](#63-选择输出)
  - [6.4 处理过程中](#64-处理过程中)
  - [6.5 自己的工作流程和收藏](#65-自己的工作流程和收藏)
- [7. 输出结果](#7-输出结果)
  - [7.1 导出](#71-导出)
  - [7.2 标注](#72-标注)
  - [7.3 工作流程图](#73-工作流程图)
  - [7.4 处理前/后](#74-处理前后)
  - [7.5 Processing Clip](#75-processing-clip)
  - [7.6 融合](#76-融合)
- [8. 设置和维护](#8-设置和维护)
  - [8.1 外部工具](#81-外部工具)
  - [8.2 用于离线工作的星表](#82-用于离线工作的星表)
  - [8.3 语言和更新](#83-语言和更新)
  - [8.4 项目和磁盘空间](#84-项目和磁盘空间)
  - [8.5 报告问题](#85-报告问题)
- [9. 问题解决](#9-问题解决)
- [10. 键盘快捷键](#10-键盘快捷键)

---

## 1. 入门

SmartAstro 把智能望远镜的叠加图像变成一张完成的天文照片。程序分六个阶段带你完成处理。每一步都会测量你的图像并自动设置滑块，所以很多时候只需点击 <b>执行</b>。你的原始图像永远不会被改动。

### 1.1 你需要什么

<img src="../img/manual/zh/first_found.jpg" align="right" width="385" alt="你需要什么">

SmartAstro 是一个适用于 Windows 的单独 EXE 文件，无需安装：把文件放进一个单独的文件夹，然后在那里启动。第一次启动时选择语言。接着 SmartAstro 会在你的电脑上查找可以配合使用的程序，并显示找到的结果。

- <b>GraXpert</b>（免费）：去除渐变、降噪、锐化。
- <b>StarNet</b>（免费）：去除星点，让你可以单独处理星云。
- <b>Cosmic Clarity</b>（免费）：锐化、降噪。
- <b>SyQon</b>（免费账号）：锐化、降噪、去除星点。
- <b>RC Astro</b>（付费，非必需）：包含 BlurXTerminator、NoiseXTerminator 和 StarXTerminator。

建议在处理第一张图像之前至少下载 GraXpert 和 StarNet。没有 StarNet、StarXTerminator 或 SyQon 就无法去除星点。如何设置和测试这些程序，请看第 8.1 节。

<br clear="right">

### 1.2 可以打开哪些图像

SmartAstro 可以读取 FITS、XISF（PixInsight）、TIFF、PNG 和 JPG。最好使用线性的叠加图像，也就是望远镜或叠加软件直接保存的文件。把文件拖到窗口上，或者使用 <b>文件 › 打开图片</b>。SmartAstro 会自动识别哪些文件属于同一组，并根据星点把它们精确对齐。

| 你打开的文件 | SmartAstro 的处理 |
|---|---|
| <b>一个文件</b> | 一张彩色图像或双窄带图像。 |
| <b>两个双窄带文件</b>（Hα/OIII 和 SII/OIII） | 一张含有真实硫信号的图像，适合哈勃调色板。 |
| <b>两到三个单独的滤镜</b>（例如 Ha、OIII、SII） | 由发射线合成一张彩色图像。 |
| <b>同一天体的多张叠加图像</b> | 一张噪点更少的图像。相同设备和滤镜的叠加按曝光时间计算权重。 |
| <b>同一星系，一张不用、一张使用双窄带滤镜</b>（例如 Seestar 的 IRCUT 和 LP） | 自然色图像，再加上第二个文件中的红色氢区（步骤 <b>添加 Hα 颜色</b>，第 4.2 节）。 |

<img src="../img/manual/zh/filter_dialog.jpg" align="right" width="364" alt="可以打开哪些图像">

载入后，SmartAstro 会询问<b>拍摄时使用的滤镜</b>。文件里通常已有记录，你只需点击 <b>是的，正确</b> 确认。这个回答很重要：它决定颜色如何校准，以及是否提供哈勃色调。

<br clear="right">

### 1.3 七步完成第一张图像

1. 把图像拖到窗口上并确认滤镜。
2. 左侧是第一个步骤 <b>裁剪</b>。点击 <b>执行</b>。
3. 点击 <b>下一步 →</b> 逐步前进。<b>执行</b> 会计算当前步骤，<b>跳过</b> 则跳过。
4. 完成 <b>拉伸</b> 后图像变亮，你会看到其中真正的内容。
5. 对于使用双窄带滤镜拍摄的星云，在步骤 <b>哈勃工作室</b> 中选择你喜欢的颜色。
6. <b>放回星点</b> 把星点放回图像，然后 <b>精细降噪</b> 平滑最后的颗粒。
7. 点击右上角的 <b>保存结果</b>。

> <b>想更快完成？</b> 菜单栏上的 <b>自动流程</b> 按钮会自动完成全部步骤，可以处理一张图像或整个文件夹（第 6 章）。

<p align="center"><img src="../img/manual/zh/start_page.jpg" width="614" alt="七步完成第一张图像"><br><sub>起始页：拖入文件、载入项目，或直接启动自动流程。下方是最近使用的项目。</sub></p>

## 2. 程序窗口

### 2.1 概览

<p align="center"><img src="../img/manual/zh/window_full.jpg" width="100%" alt="概览"></p>

1. <b>标题栏</b>：文件夹和项目按钮以及全部菜单。
2. <b>阶段</b>：处理的六个部分。
3. <b>步骤</b>：所选阶段中的步骤。
4. <b>选项</b>：所选步骤的设置。
5. <b>图像</b>：上方是工具栏。
6. <b>快照</b>：每个计算过的步骤都有一张小图。
7. <b>保存结果</b>，下面是翻转和旋转按钮。

### 2.2 标题栏

<p align="center"><img src="../img/manual/zh/titlebar.jpg" width="100%" alt="标题栏"></p>

- <b>房子</b>：选择工作文件夹。SmartAstro 把所有图像和项目数据保存在那里。
- <b>纸张</b>：清空一切，重新开始。
- <b>磁盘</b>和<b>文件夹</b>：保存项目、载入项目。
- <b>菜单</b>：第 3 章解释每一个菜单项。
- <b>杯子</b>：版本、联系方式以及在 Ko-fi 上的支持。
- <b>问号</b>：快速指南、手册、视频教程和许可证。

### 2.3 阶段和步骤

<img src="../img/manual/zh/phases.jpg" align="right" width="385" alt="阶段和步骤">

每张卡片代表一个阶段。每完成一个步骤，小星座就多亮一颗星。下面的数字显示已完成多少步骤。点击卡片即可看到其中的步骤。

<br clear="right">

<img src="../img/manual/zh/steplist.jpg" align="right" width="385" alt="阶段和步骤">

在步骤列表中，金色的星表示已完成，空心的星表示未完成，跳过的步骤显示为灰色。你可以用鼠标在同一阶段内移动步骤。<b>+ 插入功能</b> 可以再加入一个步骤，例如第二次 <b>降噪</b>。

彩色标记表示穿过夜晚的路程：开始时天空是暮色的蓝，最后迎来黎明。这样你始终知道自己处理到了哪里。

<br clear="right">

### 2.4 选项

<img src="../img/manual/zh/opt_localcontrast.jpg" align="right" width="343" alt="选项">

在这里设置所选步骤。起始值由你的图像测量得出。

- <b>工具</b>：如果有多种方法，在这里选择一种。<b>全部对比</b> 会计算全部方法并并排显示。
- <b>滑块</b>：<b>↺ Auto</b> 把一个滑块恢复到测量值，<b>推荐值</b> 恢复全部滑块。
- <b>实时预览</b>：每次改动立即显示在图像中，点击 <b>执行</b> 后才会真正应用。
- <b>使用 SmartMask</b>：步骤只作用于星云或星系，天空保持平静。<b>蒙版强度</b> 为 1 时紧贴天体，为 0 时作用于整张图像。<b>在图片上显示蒙版</b> 可以显示蒙版。
- <b>执行</b>：计算步骤并生成快照。
- <b>跳过</b>：跳过该步骤，<b>↺</b> 则撤销该步骤。
- <b>← 上一步</b> 和 <b>下一步 →</b>：只切换步骤，不进行计算。

如果某个外部程序还没有设置好，工具旁会显示 <b>⚙ 设置路径</b>。点击它可直接进入设置。

<br clear="right">

### 2.5 图像和工具栏

<p align="center"><img src="../img/manual/zh/toolbars.jpg" width="100%" alt="图像和工具栏"></p>

- <b>适应窗口</b> 显示整张图像，<b>100 %</b> 则让一个图像像素对应一个屏幕像素。滚轮缩放，拖动可移动图像。
- <b>A/B 对比</b> 和 <b>放到对比窗口</b> 用来比较不同状态（第 2.7 节）。
- <b>信息</b>、<b>网格</b>、<b>天体</b> 和 <b>比例尺</b> 在图像上显示信息。如果还不知道天空中的位置，SmartAstro 会自动查找。
- <b>水平</b>、<b>垂直</b> 和 <b>90°</b> 翻转并旋转图像。所有快照都会一起转动，因此在流程后期需要稍长的时间。
- 右侧显示图像大小和状态：<b>线性</b>（仍然很暗，和刚叠加完一样）或<b>已拉伸</b>。

### 2.6 快照

<img src="../img/manual/zh/snapbar.jpg" align="right" width="218" alt="快照">

每个计算过的步骤都作为快照保留在右侧，带有小图、工具和数值。什么都不会丢失，你可以随时返回。

- <b>双击</b>：回到这个状态。步骤会以当时使用的数值打开。之后的快照会变淡，并保留到你再次执行某个步骤为止。
- <b>右键 › 用于 A/B 对比</b>：把这张快照作为“处理前”图像，并用一颗星标记。
- <b>右键 › 放到对比窗口</b>：在单独的窗口中打开快照。
- <b>右键 › 编辑说明</b>：为快照写上自己的说明，它也会出现在工作流程图上。
- <b>添加自己的图像</b>：中途在其他程序里编辑过图像？在这里把它带回来，从同一位置继续。
- <b>Ctrl+Z</b>：撤销最后一个步骤。

快照保存在工作文件夹中。保存项目后就能长期保留（第 8.4 节）。如果 SmartAstro 意外退出，下次启动时会让你从中断的地方继续。

<br clear="right">

### 2.7 比较

<p align="center"><img src="../img/manual/zh/ab_compare.jpg" width="48%" alt="比较"> <img src="../img/manual/zh/layers_on.jpg" width="48%" alt="比较"><br><sub>左：两个状态之间的 A/B 对比；右：图像上的信息、天体名称和比例尺</sub></p>

- <b>A/B 对比</b>（Ctrl+B）：一条线把图像分开，左边是标记为“处理前”的状态，右边是当前状态。来回拖动这条线。边缘的第二条线可以从另一个方向分割图像。
- <b>放到对比窗口</b>（Ctrl+K）：在单独的窗口中打开任意多个状态，也可以放到第二个屏幕上。使用 <b>联动</b> 后，所有窗口会一起缩放和移动。

## 3. 菜单

### 3.1 文件

<p align="center"><img src="../img/manual/zh/menu_file.jpg" width="260" alt="文件"></p>

| 菜单项 | 作用 |
|---|---|
| <b>新建</b> | 清空一切，如同重新启动。 |
| <b>打开图片</b> | 打开一张图像或多个同组文件。 |
| <b>保存项目</b> | 保存处理过程和全部快照。 |
| <b>打开项目</b> | 打开项目，从原来的位置继续。 |
| <b>显示 FITS 文件头</b> | 显示 FITS 文件中的拍摄数据。 |
| <b>清理存储空间</b> | 查找旧项目并释放空间（第 8.4 节）。 |
| <b>退出</b> | 关闭 SmartAstro，并先询问是否保存。 |

### 3.2 输出

<p align="center"><img src="../img/manual/zh/menu_output.jpg" width="260" alt="输出"></p>

| 菜单项 | 作用 |
|---|---|
| <b>导出</b> | 把当前图像保存为 JPG、PNG、TIFF 或 FITS。 |
| <b>天体名称</b> | 在图像中标出星云、星系和星团的名称。 |
| <b>签名</b> | 在图像中加入你的名字或标志。 |
| <b>信息框</b> | 一个显示天体资料的小框。 |
| <b>流程图</b> | 把所有步骤拼成一张图。 |
| <b>处理前/后</b> | 叠加图像与结果并排显示。 |
| <b>Processing Clip</b> | 用一段短视频展示成图的过程。 |

第 7 章介绍所有输出方式。

### 3.3 视图

<p align="center"><img src="../img/manual/zh/menu_view.jpg" width="250" alt="视图"></p>

| 菜单项 | 作用 |
|---|---|
| <b>放到对比窗口</b> | 在单独的窗口中打开当前状态。 |
| <b>A/B 对比</b> | 打开或关闭两个状态的对比。 |
| <b>适应窗口</b>、<b>100 %</b> | 整张图像或原始大小。 |
| <b>水平翻转</b>、<b>垂直翻转</b> | 翻转图像及全部快照。 |
| <b>顺时针旋转 90°</b> | 旋转图像及全部快照。 |
| <b>开启/关闭提示</b> | 在鼠标下方和选项中显示简短说明。 |

### 3.4 工作流程

<p align="center"><img src="../img/manual/zh/menu_workflow.jpg" width="250" alt="工作流程"></p>

| 菜单项 | 作用 |
|---|---|
| <b>撤销上一步</b> | 撤销最后计算的步骤。 |
| <b>保存工作流程</b> | 保存步骤的顺序、工具和数值。 |
| <b>加载工作流程</b> | 载入已保存的工作流程。 |
| <b>管理工作流程</b> | 设置收藏，载入或删除工作流程（第 6.5 节）。 |
| <b>恢复默认</b> | 恢复标准工作流程。 |

### 3.5 融合、自动流程和 YouTube

这三项是按钮，点击后直接打开。

- <b>融合</b>：以柔和的过渡混合两张快照（第 7.6 节）。
- <b>自动流程</b>：自动处理一张图像或整个文件夹（第 6 章）。
- <b>YouTube</b>：在浏览器中打开视频教程频道。

### 3.6 设置

<p align="center"><img src="../img/manual/zh/menu_settings.jpg" width="260" alt="设置"></p>

| 菜单项 | 作用 |
|---|---|
| <b>外部程序</b> | 查找、测试和设置外部程序。 |
| <b>星表（离线）</b> | 用于离线工作的星表。 |
| <b>语言</b> | 五种语言，重新启动后生效。 |
| <b>检查更新</b> | 查找新版本。 |
| <b>报告问题</b> | 生成用于报告问题的文件。 |
| <b>打开日志文件</b> | 打开程序日志。 |
| <b>显示日志文件夹</b> | 显示日志所在的文件夹。 |

更多内容请看第 8 章。

## 4. 阶段和步骤

本章按照标准工作流程的顺序介绍全部步骤。文字旁边是选项，下面是真实的例子。例子包括使用双窄带滤镜拍摄的<b>北美洲星云（NGC 7000）</b>和 <b>IC 410</b>，以及自然色的星系 <b>M 51</b> 和 <b>M 33</b>。

### 4.1 阶段：准备

这一阶段清理叠加图像。图像仍是线性的，SmartAstro 只是为了显示而把它提亮。

#### 4.1.1 裁剪

<img src="../img/manual/zh/opt_crop.jpg" align="right" width="250" alt="裁剪">

裁掉叠加后留下的参差不齐的边缘。最好作为第一步，这样后续步骤不会受到边缘干扰。<br><i>专业术语：SmartCrop</i>

叠加后，图像边缘会留下帧数少、噪点多的区域。你可以拖动边框的手柄，也可以让程序自动放置：

- <b>✦ Smart Crop</b>：旋转图像，让边框尽可能多地保留信号良好的区域。
- <b>去除空白边缘</b>：只裁掉黑边。
- <b>显示噪点</b>：给噪点多的区域着色。
- <b>角度</b>：手动旋转图像，<b>宽高比</b> 用来固定长宽比。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_crop_1.jpg" width="48%" alt="裁剪"> <img src="../img/manual/common/step_crop_2.jpg" width="48%" alt="裁剪"><br><sub>IC 410 的叠加图像：边缘参差不齐，以及 Smart Crop 之后</sub></p>

#### 4.1.2 确定位置

<img src="../img/manual/zh/opt_solve.jpg" align="right" width="302" alt="确定位置">

把图中的星点与 Gaia 星表比较，找出图片拍的是哪一片天空。颜色校准、天体名称和信息框都需要它。只有第一次处理这片天空时才需要联网。<br><i>专业术语：Plate solving</i>

通常点击 <b>执行</b> 就够了，查找只需几秒钟。之后 SmartAstro 会显示坐标、视场和旋转角度。有了第 8.2 节的星表，没有网络也能使用。

<br clear="right">

#### 4.1.3 去除热像素

<img src="../img/manual/zh/opt_cosmetic.jpg" align="right" width="302" alt="去除热像素">

找出单个过亮（热、红）或过暗（冷、蓝）的像素，并用周围像素替换。数值来自你的图片；星点核心受到保护。<br><i>专业术语：Cosmetic Correction</i>

图表显示有多少异常像素。阈值由你的图像测量得出。数值越小，被替换的像素越多。<b>在图片中显示</b> 会标出找到的位置。

<br clear="right">

#### 4.1.4 去除渐变

<img src="../img/manual/zh/opt_gradient.jpg" align="right" width="302" alt="去除渐变">

去除光污染和背景中不均匀的亮度，让天空各处一样暗。<br><i>专业术语：Background Extraction</i>

- <b>SmartGradient</b> 知道天空中哪里有星云和星系，不会去动它们。它不需要外部程序，适合大多数图像。
- <b>GraXpert</b> 是另一种选择。<b>平滑</b> 决定背景模型的柔和程度。
- <b>两者对比</b> 会计算两种方法并并排显示。点击即可选择，<b>采用</b> 把该版本作为结果。
- <b>显示渐变</b> 显示被去除的部分。如果在里面能看到星云，就说明去除得太多了。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_gradient_1.jpg" width="31%" alt="去除渐变"> <img src="../img/manual/common/step_gradient_2.jpg" width="31%" alt="去除渐变"> <img src="../img/manual/common/step_gradient_3.jpg" width="31%" alt="去除渐变"><br><sub>北美洲星云：处理前、去除的渐变、处理后</sub></p>

#### 4.1.5 背景中和

<img src="../img/manual/zh/opt_bgneutral.jpg" align="right" width="302" alt="背景中和">

让天空背景变成中性灰。自动：SmartAstro 自己找出最暗、没有星点的天空区域（无需画矩形），并在那里用偏移量对齐三个颜色通道。强度 100 % = 完全中性；较低的值会保留一些原来的天空色调。<br><i>专业术语：Background Neutralization</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_bgneutral_1.jpg" width="48%" alt="背景中和"> <img src="../img/manual/common/step_bgneutral_2.jpg" width="48%" alt="背景中和"><br><sub>M 51：处理前和处理后。为便于观察，这里的颜色经过加强。</sub></p>

### 4.2 阶段：校准

#### 4.2.1 颜色校准

<img src="../img/manual/zh/opt_spcc.jpg" align="right" width="302" alt="颜色校准">

还原真实颜色：每颗星在红、绿、蓝中的亮度会与 Gaia 测得的光谱比较，并匹配相机和滤镜。之后，类似太阳的恒星是白色，天空是中性灰。<br><i>专业术语：SPCC</i>

SmartAstro 从文件中读取相机和滤镜。如果你使用了自己的滤镜，请检查选择。对于双窄带滤镜，可以设置以纳米为单位的带宽。<b>使用滤镜时只校准星点，星云保持原样。</b>

恒星光谱来自网络或本地星表（第 8.2 节）。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_spcc_1.jpg" width="48%" alt="颜色校准"> <img src="../img/manual/common/step_spcc_2.jpg" width="48%" alt="颜色校准"><br><sub>M 51：处理前和处理后。为便于观察，这里的颜色经过加强。</sub></p>

#### 4.2.2 去除绿色偏色

<img src="../img/manual/zh/opt_scnr.jpg" align="right" width="302" alt="去除绿色偏色">

去除绿色偏色。强度从图片中测得；通常远小于 1 就够了，否则天空会偏红。<br><i>专业术语：SCNR</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_scnr_1.jpg" width="48%" alt="去除绿色偏色"> <img src="../img/manual/common/step_scnr_2.jpg" width="48%" alt="去除绿色偏色"><br><sub>M 51：绿色偏色消失，旋臂重新呈现蓝色。</sub></p>

#### 4.2.3 添加 Hα 颜色

<img src="../img/manual/zh/opt_halpha.jpg" align="right" width="302" alt="添加 Hα 颜色">

从使用双窄带滤镜拍摄的图像中提取星系的红色氢区，并加入未使用该滤镜的图像。恒星和天空保持原有颜色。0.25 为轻微，0.5 为中等，1 为强烈，0 则图像不变。<br><i>专业术语：来自第二个文件的 Hα</i>

这一步只用于星系。只打开一个文件时它会被锁定，并自动跳过。操作方法如下：

1. 同时打开两张叠加图像，例如 IRCUT 和 LP。
2. SmartAstro 会询问你想怎么做。选择 <b>添加 Hα 颜色</b>。
3. 像平常一样处理自然色图像。这一步会加入红色区域。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_halpha_1.jpg" width="48%" alt="添加 Hα 颜色"> <img src="../img/manual/common/step_halpha_2.jpg" width="48%" alt="添加 Hα 颜色"><br><sub>M 33：自然色图像，以及加入 Hα 之后</sub></p>

### 4.3 阶段：净化

#### 4.3.1 锐化

<img src="../img/manual/zh/opt_sharpen.jpg" align="right" width="302" alt="锐化">

找回被大气和光学系统模糊的细节。在图片仍为线性时效果最好。<br><i>专业术语：Deconvolution</i>

<b>查找推荐值</b> 会在你的图像上尝试多种强度，并检查是否出现噪点或星点周围的暗环。<b>手动</b> 不需要外部程序。GraXpert 需要先载入一次锐化模型，按钮 <b>⤓ 下载模型</b> 会说明方法。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_sharpen_1.jpg" width="48%" alt="锐化"> <img src="../img/manual/common/step_sharpen_2.jpg" width="48%" alt="锐化"><br><sub>M 51：旋臂和星点变得更细致。</sub></p>

#### 4.3.2 降噪

<img src="../img/manual/zh/opt_denoise.jpg" align="right" width="302" alt="降噪">

平滑颗粒状噪点，主要针对暗背景。过度会让图片看起来像蜡一样。<br><i>专业术语：Noise Reduction</i>

在这里，<b>查找推荐值</b> 同样会测量你的图像能承受多少。<b>颜色</b> 把彩色噪点与亮度分开平滑。宁可留一点颗粒：最后的步骤 <b>精细降噪</b> 会再做整理。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_denoise_1.jpg" width="48%" alt="降噪"> <img src="../img/manual/common/step_denoise_2.jpg" width="48%" alt="降噪"><br><sub>M 51：天空中的彩色噪点消失，星系保留了结构。</sub></p>

#### 4.3.3 去除星点

<img src="../img/manual/zh/opt_starless.jpg" align="right" width="302" alt="去除星点">

把星点和星云分开。这样可以更大力度地处理星云；星点在最后放回。<br><i>专业术语：Star Removal</i>

- <b>显示星点</b> 和 <b>显示星点蒙版</b> 显示被取出的内容。
- <b>精细（耗时更长）</b> 在残留星点时很有用。工具会更仔细地计算，时间也明显更长。
- <b>全部对比</b> 会计算所有已设置的工具并并排显示。

> SyQon 的免费模型（Axiom Mini）可能留下残余和错误的颜色。处理后请检查图像，或者改用 StarNet。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_starless_1.jpg" width="31%" alt="去除星点"> <img src="../img/manual/common/step_starless_2.jpg" width="31%" alt="去除星点"> <img src="../img/manual/common/step_starless_3.jpg" width="31%" alt="去除星点"><br><sub>有星点、无星点，以及被取出的星点</sub></p>

### 4.4 阶段：拉伸

#### 4.4.1 拉伸

<img src="../img/manual/zh/opt_stretch.jpg" align="right" width="302" alt="拉伸">

通过提亮暗部，让几乎全黑的原始图片变得可见。最重要的一步。<br><i>专业术语：Stretch</i>

第一次拉伸之前，SmartAstro 会计算 <b>SmartMask</b>。它告诉程序天体在哪里、天空在哪里。每张图像只计算一次，其中一部分会提前在后台完成。

- <b>SmartStretch</b> 分别拉伸天体和天空，几乎适合所有图像。
- <b>均衡拉伸</b> 和 <b>混合拉伸</b> 均匀拉伸，效果更柔和。
- <b>中间调拉伸</b> 是经典方法。
- <b>全部对比</b> 并排显示全部四种。

<b>SmartStretch</b> 最重要的滑块：

- <b>强度</b>：让整张图片拉伸得更强（向右）或更弱（向左）。0 = 根据图片测量。
- <b>背景亮度</b>：成品中空旷天空的亮度。色条显示你的图片在滑块每个位置时真实天空的样子。对所有拉伸同时生效，也包括“全部对比”。“推荐值”会让每种拉伸恢复各自的数值。
- <b>结构</b>：向右：在天体真正有结构的地方增加对比度。向左：更均匀。
- <b>核心亮度</b>：天体最亮部分的亮度。向左可在中心保留更多细节。
- <b>天体中的颜色</b>：向右更浓，向左更淡。自动设置可避免图片过于艳丽。
- <b>微弱延伸</b>：与天体相连的极微弱部分（潮汐尾、外旋臂、微弱羽状结构）会以柔和的光晕轻微提亮。空白天空保持不变。0 = 关闭。
- <b>乳白底色</b>：将 SmartStretch 的结构叠加在 Hybrid 拉伸柔和、乳白的底色上。只有大尺度亮度来自 Hybrid，精细结构、颜色和颗粒仍来自 SmartStretch。0 = 关闭，1 = 底色完全同 Hybrid。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="拉伸"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="拉伸"><br><sub>去除星点的北美洲星云：线性状态（实际上就是这么暗）和拉伸之后</sub></p>

<p align="center"><img src="../img/manual/zh/dock_stretch.jpg" width="650" alt="拉伸"><br><sub>图像下方的直方图：把一根柱子向上拉，对应的亮度范围就会变亮。双击可恢复。</sub></p>

#### 4.4.2 曲线

<img src="../img/manual/zh/opt_curves.jpg" align="right" width="302" alt="曲线">

提亮星云或星系，或者让天空稍微变暗。曲线一开始是中性的，不做任何改变。五个点会放在你的图片中有代表性的位置：天空、精细结构、天体、明亮结构和核心。<br><i>专业术语：Curves</i>

把鼠标移到一个控制点上，SmartAstro 会在图像中标出它作用的位置。双击可重置该点。也有现成的曲线：<b>柔和</b>、<b>强烈</b>、<b>暗天空</b> 和 <b>天体更亮</b>。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_curves_1.jpg" width="48%" alt="曲线"> <img src="../img/manual/common/step_curves_2.jpg" width="48%" alt="曲线"><br><sub>处理前和处理后：对比度略有提高，天空保持平静。</sub></p>

### 4.5 阶段：颜色

#### 4.5.1 哈勃工作室

<img src="../img/manual/zh/opt_hubble.jpg" align="right" width="302" alt="哈勃工作室">

氢变成金色，氧变成蓝色，就像著名的哈勃图像一样。SmartAstro 会测量图像并自动设置，得到典型的哈勃颜色；你只需选择变体。在哈勃工作室中可以单独调整每一步：调色板、结构、目标颜色和色带。适用于双窄带和窄带图像。<br><i>专业术语：Hubble Palette</i>

不用滤镜拍摄的彩色图像会跳过这一步。关于哈勃工作室及其专家模式的全部内容请看第 5 章。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="哈勃工作室"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="哈勃工作室"><br><sub>红色的星云变成金色和蓝色，这里使用的是 Soft 调色板。</sub></p>

#### 4.5.2 颜色偏移

<img src="../img/manual/zh/opt_colorshift.jpg" align="right" width="302" alt="颜色偏移">

把个别颜色向相邻颜色偏转，不改变亮度。只有在哈勃风格之后才会自动进行。自然颜色的图片保持不变。<br><i>专业术语：Selective Color</i>

每个滑块把一种颜色转向相邻的颜色，色条显示转动的方向。例如，浓黄可以变成橙色，青色可以变成蓝色。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_colorshift_1.jpg" width="48%" alt="颜色偏移"> <img src="../img/manual/common/step_colorshift_2.jpg" width="48%" alt="颜色偏移"><br><sub>使用自动数值处理前和处理后</sub></p>

#### 4.5.3 饱和度

<img src="../img/manual/zh/opt_saturation.jpg" align="right" width="302" alt="饱和度">

让颜色更浓或更淡，可以整体调整，也可以单独调整每种颜色。<br><i>专业术语：Saturation</i>

<b>所有颜色</b> 改变整张图像，下面可以单独调整每种颜色。少往往更好：颜色过强会让过渡显得不安静。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_saturation_1.jpg" width="48%" alt="饱和度"> <img src="../img/manual/common/step_saturation_2.jpg" width="48%" alt="饱和度"><br><sub>使用自动数值处理前和处理后</sub></p>

### 4.6 阶段：精修

前三个步骤的默认值有意设得比较轻。为了让你看清效果，例子中使用了更强的数值。

#### 4.6.1 局部对比度

<img src="../img/manual/zh/opt_localcontrast.jpg" align="right" width="302" alt="局部对比度">

让星云中的结构更突出，同时不增加背景噪点。<br><i>专业术语：Local Contrast</i>

- <b>结构大小</b>：向左为细丝，向右为大的形状。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_localcontrast_1.jpg" width="48%" alt="局部对比度"> <img src="../img/manual/common/step_localcontrast_2.jpg" width="48%" alt="局部对比度"><br><sub>强度 0.80 时的处理前和处理后</sub></p>

#### 4.6.2 去除雾感

<img src="../img/manual/zh/opt_veil.jpg" align="right" width="302" alt="去除雾感">

去除星云上的乳白色雾感，增加层次深度。<br><i>专业术语：Veil</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_veil_1.jpg" width="48%" alt="去除雾感"> <img src="../img/manual/common/step_veil_2.jpg" width="48%" alt="去除雾感"><br><sub>强度 0.70 时的处理前和处理后</sub></p>

#### 4.6.3 星云通透度

<img src="../img/manual/zh/opt_transparency.jpg" align="right" width="302" alt="星云通透度">

让浓密的星云看起来更通透，更容易看清内部的层次。<br><i>专业术语：Nebula Transparency</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_transparency_1.jpg" width="48%" alt="星云通透度"> <img src="../img/manual/common/step_transparency_2.jpg" width="48%" alt="星云通透度"><br><sub>强度 0.80 时的处理前和处理后</sub></p>

#### 4.6.4 放回星点

<img src="../img/manual/zh/opt_stars.jpg" align="right" width="302" alt="放回星点">

把星点放回图片。由你选择它们的大小、亮度和颜色。<br><i>专业术语：重新合成星点</i>

- <b>星点大小</b>：更小：星点精细低调，星云更突出。更大：暗弱的星点也会显现。
- <b>星点锐度</b>：让星点边缘更细，中心亮度保持不变。0 = 不锐化。程序会在图像上检查可用的强度上限，避免出现圆环或暗晕。
- <b>减弱光晕</b>：收紧亮星周围的光晕，例如使用 LP 滤镜拍摄的图像。星点中心、星云和星系保持不变。星点不会比周围更暗，因此不会出现黑洞。0 = 关闭。

<b>星点亮度</b> 和三个颜色滑块改变星点的亮度和颜色。<b>不要星点</b> 让图像保持无星状态，<b>加载星点</b> 则使用你自己的星点图像。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stars_1.jpg" width="48%" alt="放回星点"> <img src="../img/manual/common/step_stars_2.jpg" width="48%" alt="放回星点"><br><sub>没有星点，以及放回星点之后</sub></p>

#### 4.6.5 精细降噪

<img src="../img/manual/zh/opt_finedn.jpg" align="right" width="302" alt="精细降噪">

平滑拉伸后图片中剩余的颗粒。四个基于 SCUNet 的 AI 模型协同工作，常用强度为 0.25。根据图片不同，计算需要一到三分钟；之后任何其他强度都能立即得到。<br><i>专业术语：SCUNet</i>

计算之前，SmartAstro 会估计所需时间。在较慢的电脑上可以选择少于四个 AI 网络，差别通常几乎看不出来。

<br clear="right">

<p align="center"><img src="../img/manual/common/step_finedn_1.jpg" width="48%" alt="精细降噪"> <img src="../img/manual/common/step_finedn_2.jpg" width="48%" alt="精细降噪"><br><sub>高倍放大的天空：剩余的颗粒被平滑。</sub></p>

## 5. 哈勃工作室

哈勃色调显示的不是肉眼看到的样子，而是哪些气体在发光：氢（Hα）和硫（S-II）呈金色和锈色，氧（O-III）呈蓝色。你需要一张用双窄带滤镜或单独窄带滤镜拍摄的图像。

### 5.1 三种方式

- <b>一次点击</b>：在步骤 <b>哈勃工作室</b> 中选择调色板并点击 <b>执行</b>。SmartAstro 会设置好一切。
- <b>简单</b>：<b>打开哈勃工作室</b> 用少量滑块带你完成五个步骤。
- <b>专家</b>：点击工作室顶部的切换按钮。这里有十二种调色板，全部设置分为六个步骤。

<p align="center"><img src="../img/manual/zh/studio_window.jpg" width="780" alt="三种方式"><br><sub>哈勃工作室的简单模式。每次改动都立即显示在图像中。</sub></p>

在工作室中始终如此：

- 所有滑块的起始值都由你的图像测量得出。<b>↺ Auto</b> 恢复一个数值，<b>全部自动</b> 重置全部。
- 你可以按顺序完成各步骤，也可以直接点击上方的卡片。
- <b>应用并返回</b> 把效果计算到图像中并生成快照。在此之前图像不会改变。
- <b>取消</b> 离开工作室，不做任何改动。

### 5.2 简单模式

<p align="center"><img src="../img/manual/zh/st_lines.jpg" width="369" alt="简单模式"> <img src="../img/manual/zh/st_palette.jpg" width="266" alt="简单模式"><br><sub>谱线和调色板</sub></p>

- <b>1 · 谱线</b>：SmartAstro 自动识别图像中包含哪些谱线，并减去混入氧通道的氢光。SmartMask 也在这里设置。
- <b>2 · 调色板</b>：<b>Soft</b>（柔和的金色和蓝色）、<b>SHO</b>（经典）、<b>HSO</b>（更暖）、<b>动态</b>（从橙色柔和过渡到青色）或 <b>自然</b>（氢为红色，氧为蓝色）。

<img src="../img/manual/zh/st_targets.jpg" align="right" width="270" alt="简单模式">

- <b>3 · 颜色</b>：<b>铁锈色</b>、<b>金色</b> 和 <b>蓝色</b> 的准确色调。下面是<b>色带</b>：拖动手柄让一种颜色变宽或变窄，或者选择 <b>窄</b>、<b>中</b> 或 <b>宽</b>。目标颜色和色带作用于 <b>Soft</b> 和 <b>SHO</b>。
- <b>4 · 结构</b>：<b>结构</b> 突出细节和边缘，<b>平滑</b> 平滑暗处的彩色噪点。
- <b>5 · 完成</b>：<b>色彩强度</b> 作用于整体效果，另外还有三项检查。

<br clear="right">

<p align="center"><img src="../img/manual/zh/st_structure.jpg" width="52%" alt="简单模式"> <img src="../img/manual/zh/st_finish.jpg" width="43%" alt="简单模式"><br><sub>结构和完成</sub></p>

### 5.3 三项检查

在最后一步，SmartAstro 会测量你的图像，两种模式都是如此。绿点表示一切正常，黄点提示有不足之处。把鼠标移到上面可以看到测量值。

| 检查 | 变黄时怎么办 |
|---|---|
| <b>各谱线的颜色区分明显</b> | 回到 <b>颜色</b>：让金色和蓝色离得更远，或者提高颜色强度。 |
| <b>噪点保持平稳</b> | 打开 SmartMask，提高 <b>平滑</b>，或者降低结构和颜色强度。 |
| <b>亮核保留细节</b> | 降低结构。在专家模式中，曲线形状 <b>核心保护</b> 会有帮助。 |

这些圆点只是提示，不是禁止。黄点时你同样可以应用效果。

### 5.4 专家模式

<p align="center"><img src="../img/manual/zh/expert_window.jpg" width="780" alt="专家模式"><br><sub>专家模式的调色板步骤</sub></p>

专家模式用于手动处理。它沿用简单模式中的调色板，并从推荐值开始。只需改动你不满意的地方。在每一步中，<b>在此步骤中使用 SmartMask</b> 决定天空是否受到保护。

#### 5.4.1 步骤 1 · 谱线

<img src="../img/manual/zh/st_ex_lines.jpg" align="right" width="302" alt="步骤 1 · 谱线">

这里处理的是光本身，还没有涉及颜色。

- <b>增强 O-III</b>：氧的倍数，1 = 按测量值。
- <b>从 O-III 中扣除 Hα</b>：混入氧通道的氢光。推荐值根据你的图像测量。
- <b>Hα 中的 Hα 结构</b>：增强氢中的细节。
- <b>O-III 中的 Hα 结构</b>：用氢的细节补充较弱的氧。
- <b>S-II 中的 Hα 结构</b>：用氢的细节补充较弱的硫。
- <b>由 Hα 得到 S-II (a)</b> 和 <b>S-II 区分度 (b)</b>：如果图像中没有实测的硫，SmartAstro 会用氢和氧模拟出来。这两个滑块决定它有多强、有多突出。如果有真实的 S-II 数据，则会显示 <b>从 S-II 中扣除 Hα</b> 和 <b>扣除 S-II 残余梯度</b>。

<br clear="right">

#### 5.4.2 步骤 2 · 动态

<img src="../img/manual/zh/st_ex_dynamics.jpg" align="right" width="302" alt="步骤 2 · 动态">

与核心相比，一条谱线中较暗的部分应该有多亮？曲线形状决定方向：

- <b>柔和</b>：柔和地提亮暗弱部分，适合大多数图像。
- <b>外壳</b>：强力突出非常暗弱的外壳。
- <b>线性</b>：均匀改变整条谱线。
- <b>核心保护</b>：压住明亮的核心，保留其中的细节。

- <b>O-III 动态</b>：向右时，暗弱的氧区域更突出。
- <b>S-II 动态</b>：向右时，暗弱的硫区域更突出。
- <b>O-III 均衡器</b>：向右外壳变亮，向左核心变亮。
- <b>O-III 和 S-II 降噪</b>：平滑两条谱线暗弱区域的噪点。

<br clear="right">

#### 5.4.3 步骤 3 · 调色板

<img src="../img/manual/zh/st_ex_palette.jpg" align="right" width="302" alt="步骤 3 · 调色板">

有十二种调色板可选。<b>显示全部调色板</b> 用你自己的图像计算并并排显示全部调色板。

- <b>红、绿、蓝</b>：每个颜色通道的强度。括号中标明它来自哪条谱线。<b>联动红、绿、蓝</b> 让三者一起移动。
- <b>自动平衡</b>：测量星云中的三条谱线，并调整到相同强度。
- <b>单独查看</b>：只显示一个颜色通道，仅供查看。
- <b>通道分离</b>：更清楚地区分氧和氢，让颜色更纯净。
- <b>哈勃相似度</b>：1 是典型的哈勃颜色，0 是纯粹的混合。

<br clear="right">

#### 5.4.4 步骤 4 · 颜色

<img src="../img/manual/zh/st_ex_colours.jpg" align="right" width="239" alt="步骤 4 · 颜色">

使用 <b>Soft</b> 和 <b>SHO</b> 时，这里有与简单模式相同的目标颜色和色带。此外还有：

- <b>洋红保护</b>：减少不需要的洋红色。推荐值取决于星云中洋红的多少。
- <b>洋红偏移</b>：只旋转洋红色调：向右偏红，向左偏蓝。
- <b>单条谱线的颜色</b>：选择一条谱线，只在它占优势的地方改变 <b>色相</b>、<b>色彩强度</b> 和 <b>亮度</b>。
- <b>柔和色边</b>：让各色带之间的过渡更柔和。

<br clear="right">

#### 5.4.5 步骤 5 和 6 · 亮度、完成

<img src="../img/manual/zh/st_ex_light.jpg" align="right" width="302" alt="步骤 5 和 6 · 亮度、完成">

通常亮度会保持你拉伸后的样子。它也可以来自单独一条谱线，颜色保持不变。Hα 的细节通常最好，噪点最少。

- <b>该谱线的比例</b>：1 = 亮度完全取自该谱线，0 = 按拉伸结果。
- <b>深度</b>：向右图像更暗、对比更强，向左更亮。1 = 不变。

在最后一步中设置 <b>色彩强度</b>、<b>平滑</b> 和 <b>风格强度</b>。第 5.3 节中的三项检查也在这里。

<br clear="right">

### 5.5 十二种调色板

<p align="center"><img src="../img/manual/zh/all_palettes.jpg" width="100%" alt="十二种调色板"><br><sub>用同一张图像计算出的全部调色板。点击即可把调色板带入工作室。</sub></p>

| 调色板 | 红 · 绿 · 蓝 | 效果 |
|---|---|---|
| <b>Soft</b> | 同 SHO | 柔和的金色和蓝色，几乎适合所有星云 |
| <b>SHO</b> | S-II · Hα · O-III | 经典的哈勃色调 |
| <b>HSO</b> | Hα · S-II · O-III | 类似 SHO，但更暖 |
| <b>动态</b> | 混合 | 从橙色柔和过渡到青色，随图像位置变化 |
| <b>自然</b> | 混合 | 氢偏红，氧为蓝色 |
| <b>自然金</b> | 混合 | 类似自然色，硫呈金色 |
| <b>HOO</b> | Hα · O-III · O-III | 红色和青色，非常适合双窄带图像 |
| <b>OSH、OHS、OHH</b> | O-III 在前 | 蓝色和青色的氛围，适合尝试 |
| <b>HOS、HSS</b> | Hα 在前 | 以红色为主调，S-II 呈蓝色 |

### 5.6 小提示

- 专家模式的数值随<b>项目</b>一起保存。它们只适合这一张图像，所以不会用于工作流程文件和自动流程。
- 对于指环星云这样很小的天体，如果 S-II 是单独拍摄的，在<b>简单</b>模式下使用 SHO 调色板可能会变灰。这时请使用<b>专家</b>模式或 <b>Soft</b> 调色板。
- 色调还不完全满意？步骤 <b>颜色偏移</b> 和 <b>饱和度</b> 紧随其后。

## 6. 自动流程

自动流程可以独立处理一张图像或整个文件夹。它使用与主窗口相同的功能，并为每张图像重新测量数值。

<p align="center"><img src="../img/manual/zh/auto_dialog.jpg" width="718" alt="自动流程"><br><sub>五个文件得到三张图像：M 16 的三个滤镜文件合成为一张图像。</sub></p>

### 6.1 选择图像

- <b>当前图像</b>：继续处理当前打开的图像。已完成的步骤保持关闭。
- <b>选择文件</b> 和 <b>选择文件夹</b>：用于新图像。同组文件会被识别并显示为一张图像。如果有多张叠加图像或多个夜晚的数据，可以选择合并处理或分别处理。
- <b>滤镜</b>：请检查右侧一列。标为金色的文件没有写明已知滤镜，那里是 SmartAstro 的推测。

### 6.2 设置步骤

<img src="../img/manual/zh/auto_steps.jpg" align="right" width="458" alt="设置步骤">

- <b>推荐设置</b>：全部按照 SmartAstro 的建议。
- <b>上次设置</b>：与上次启动时相同。
- <b>收藏</b>：设置收藏后才会出现。
- <b>打开设置</b>：显示完整的步骤列表。在这里开启或关闭步骤、选择工具，点击 <b>推荐值</b> 可设置自己的数值。

滑块旁打勾表示这个数值用于所有图像。不打勾则为每张图像重新测量。图像不需要的步骤，SmartAstro 会自动省略。

<br clear="right">

### 6.3 选择输出

- <b>格式、大小和质量</b>：与导出相同。默认是全分辨率 JPG，质量 100。
- <b>加入图像</b>：天体名称、签名和信息框。
- <b>另外保存</b>：FITS 文件、工作流程图和处理前/后对比图。
- <b>保留所有中间步骤</b>：把每张图像连同全部快照保存为项目，之后可以继续手动处理。

结果保存在图像旁边的 <b>SmartAstro 结果</b> 文件夹中。<b>目标文件夹</b> 可以更改位置。下方会显示 SmartAstro 估计的时间和磁盘空间。

### 6.4 处理过程中

列表显示正在处理哪张图像、哪些已完成、哪些被省略。<b>停止</b> 会在当前步骤结束后停止。最后，<b>打开文件夹</b> 直接带你查看结果。

### 6.5 自己的工作流程和收藏

<img src="../img/manual/zh/workflow_dialog.jpg" align="right" width="406" alt="自己的工作流程和收藏">

你可以保存两种内容：主窗口的流程（<b>工作流程 › 保存工作流程</b>）和自动流程的设置（<b>保存自动流程</b>）。两者保存在同一个文件夹中，可用 <b>选择文件夹</b> 更改。

在 <b>工作流程 › 管理工作流程</b> 中，用 <b>设为收藏</b> 把其中一个设为<b>收藏</b>。之后每张新图像和自动流程都会以它开始。<b>重置收藏</b> 恢复标准流程，已保存的文件会保留。

<br clear="right">

## 7. 输出结果

### 7.1 导出

<img src="../img/manual/zh/export_dialog.jpg" align="right" width="478" alt="导出">

<b>保存结果</b> 或 <b>Ctrl+E</b> 保存当前看到的图像。预览会准确显示将写入文件的内容。

- <b>JPG</b> 体积小，到处都能打开，适合分享。
- <b>PNG</b> 和 <b>TIFF</b> 以 16 位无损保存，适合打印或后期编辑。
- <b>FITS</b> 供其他天文软件使用：包含天球坐标，并且始终不带标注。
- <b>尺寸</b>：全分辨率或更小，例如用于论坛、全高清或 Instagram。
- <b>图片中显示</b>：天体名称、网格、比例尺、签名和信息框。

如果星点还没有放回图像，SmartAstro 会在保存前提醒你。

<br clear="right">

### 7.2 标注

<p align="center"><img src="../img/manual/zh/deco_objects.jpg" width="37%" alt="标注"> <img src="../img/manual/zh/deco_sign.jpg" width="34%" alt="标注"> <img src="../img/manual/zh/deco_info.jpg" width="23%" alt="标注"><br><sub>天体、签名和信息框</sub></p>

- <b>天体</b>：标出星云、星系和星团的名称。可选择样式、数量、字号和颜色。<b>星图（按类型着色）</b> 按天体类型着色。
- <b>签名</b>：你的名字或标志，可设置字体、位置、大小和不透明度。
- <b>信息框</b>：SmartAstro 自动填写名称、星表编号、距离、设备和曝光。每一行都可以修改或关闭。如果没有识别出天体，请在 <b>名称</b> 栏中输入，例如 M 51。

这些设置适用于所有输出和自动流程。在导出和融合窗口中，可用 <b>打开标注设置</b> 打开它们。

### 7.3 工作流程图

<img src="../img/manual/zh/poster_dialog.jpg" align="right" width="478" alt="工作流程图">

工作流程图把从叠加图像到结果的全过程一步一步拼成小图。

- 标题、第二行和你的名字都可以自由填写。
- <b>显示这些步骤</b>：取消勾选不想展示的步骤。
- <b>在下方大图显示结果</b>：在小图下方放大显示成品，可以加上网格、天体名称和比例尺。
- <b>在图片中选择裁切区域</b>：所有小图都只显示这个区域。对于小天体很有用。

<br clear="right">

### 7.4 处理前/后

<img src="../img/manual/zh/beforeafter_dialog.jpg" align="right" width="478" alt="处理前/后">

左边是叠加图像，右边是你的结果，显示同一片天空。

- <b>图片格式</b>：<b>16:9</b> 适合网页和 Facebook，<b>1:1</b> 适合 Instagram，<b>4:5</b> 适合 Reddit 和手机（两张图上下排列），也可以使用整张图像。
- <b>在图片中选择裁切区域</b>：自己决定显示的区域。
- <b>在处理后的图片中显示</b>：天体名称、签名和信息框。

<br clear="right">

### 7.5 Processing Clip

<img src="../img/manual/zh/clip_dialog.jpg" align="right" width="478" alt="Processing Clip">

Processing Clip 用一段短视频展示处理过程，各步骤之间柔和过渡。

- <b>显示这些步骤</b>：至少两个步骤。
- <b>显示步骤名称</b>：每个步骤的名称显示在图像左下角。
- <b>时长</b>：6 到 14 秒。
- <b>MP4（视频）</b>：颜色完整，文件小，适合 Reddit、YouTube、Instagram 和 Facebook。
- <b>GIF（动画）</b>：到处都能循环播放，但颜色较少，文件也大得多。

<br clear="right">

### 7.6 融合

<p align="center"><img src="../img/manual/zh/blend_dialog.jpg" width="666" alt="融合"><br><sub>处理过的星云核心（A）放入拉伸后较平静的版本（B），采用圆形过渡</sub></p>

<b>融合</b> 把两张快照混合成一张新图像。例如，你可以把处理较强的星云核心放进平静的天空，或者让自然颜色逐渐过渡到哈勃色调。

1. <b>图像</b>：选择图像 A 和图像 B。<b>交换 A 和 B</b> 可以交换它们。
2. <b>方向</b>：过渡可以来自一侧、一个角落，或者围绕一点形成圆形。
3. <b>过渡</b>：直接在图像中拖动线条，或者使用滑块 <b>位置</b>、<b>柔和边缘</b>、<b>强度</b> 和 <b>权重 B ↔ A</b>。
4. <b>视图</b>：检查混合结果、单独的每张图像或蒙版。
5. <b>输出</b>：保存为 JPG、PNG 或 TIFF，可以加上签名和信息框。

你的快照保持不变。如果想继续处理融合后的图像，用 <b>添加自己的图像</b> 把它放进快照栏。

## 8. 设置和维护

### 8.1 外部工具

<img src="../img/manual/zh/tools_dialog.jpg" align="right" width="458" alt="外部工具">

<b>设置 › 外部程序</b> 显示所有可以与 SmartAstro 配合使用的程序。

- <b>查找</b>：自动找到已安装的程序。用 <b>…</b> 可以手动选择文件。
- <b>测试</b>：处理一张小测试图像。之后出现绿色对勾就表示一切正常。
- <b>下载</b>：打开开发者的网页。
- <b>GraXpert 运算使用：</b> <b>自动</b> 会使用显卡，出现问题时改用处理器。<b>显卡</b> 在故障后重新尝试。
- <b>SyQon</b>：先启动一次 SyQon Studio 并登录，让它载入 AI 模型。

<br clear="right">

### 8.2 用于离线工作的星表

<p align="center"><img src="../img/manual/zh/catalog_dialog.jpg" width="395" alt="用于离线工作的星表"></p>

两个星表都是可选的。没有它们时，SmartAstro 会从网络获取每个视场所需的数据。

| 星表 | 用途 | 大小 |
|---|---|---|
| <b>星表</b> | <b>确定位置</b> | 约 1.1 GB |
| <b>光谱星表</b> | <b>颜色校准</b> | 20.9 GB，共 48 部分 |

下载在后台进行，可以取消并在以后继续。光谱星表的每个部分下载完成后立即可用。文件保存在 SmartAstro 文件夹的 `catalog` 中。

### 8.3 语言和更新

<img src="../img/manual/zh/update_dialog.jpg" align="right" width="364" alt="语言和更新">

SmartAstro 支持中文、英语、德语、西班牙语和法语。语言可在 <b>设置 › 语言</b> 中更改。

SmartAstro 每天在启动时检查一次新版本，并显示更新内容。更新时只需用新的 EXE 替换旧的。项目、工作流程和设置都会保留。

<br clear="right">

### 8.4 项目和磁盘空间

项目以完整质量保存全部快照，因此很容易占用 1 到 4 GB。<b>文件 › 清理存储空间</b> 列出工作文件夹中的所有项目及其大小：

- <b>删除中间步骤</b>：只保留第一张和最后一张 FITS 图像。之后项目无法再打开。
- <b>全部删除</b>：把整个项目移到回收站。

你的原始图像绝不会被改动。当项目占用大量空间时，SmartAstro 会在启动时提醒你，这个提醒可以关闭。点击标题栏上的<b>房子</b>可以更改工作文件夹，例如换到更大的磁盘。

### 8.5 报告问题

<b>设置 › 报告问题</b> 会生成一个文本文件，包含电脑信息和程序日志。请把它发送到显示的电子邮箱，并简单说明发生了什么。程序不会自动发送任何内容。文件中没有图像、用户名和文件夹名称。其中可能出现文件名，你可以事先打开查看。

## 9. 问题解决

| 你看到的情况 | 解决办法 |
|---|---|
| <b>图像几乎全黑。</b> | 在步骤 <b>拉伸</b> 之前这是正常的。SmartAstro 为显示而提亮，数据仍是线性的。 |
| <b>哈勃色调被跳过。</b> | 它需要双窄带或窄带滤镜。请在步骤 <b>颜色校准</b> 中检查滤镜。 |
| <b>添加 Hα 颜色 被锁定。</b> | 这一步需要同一星系的两个文件，一个不用、一个使用双窄带滤镜。请同时打开两个文件。 |
| <b>找不到位置。</b> | 检查网络连接或下载星表。先确定位置，再去除星点。 |
| <b>去除星点 之后仍有星点。</b> | 勾选 <b>精细（耗时更长）</b>，或者与其他工具比较。 |
| <b>天空有斑块或杂色。</b> | 打开 SmartMask 并降低饱和度。在哈勃工作室中，<b>平滑</b> 会有帮助。 |
| <b>核心过曝。</b> | 在步骤 <b>拉伸</b> 中降低滑块 <b>核心亮度</b>。 |
| <b>某个步骤耗时很长。</b> | 没有高速显卡时，AI 工具会用处理器计算。SmartAstro 会显示进度。设置中的 <b>测试</b> 可以检查程序是否正常。 |
| <b>哈勃工作室中出现黄点。</b> | 把鼠标移到上面，并参阅第 5.3 节。 |
| <b>SmartAstro 意外退出。</b> | 重新启动并点击 <b>继续处理</b>。你的步骤仍然都在。 |

## 10. 键盘快捷键

| 按键 | 功能 | 按键 | 功能 |
|---|---|---|---|
| `Ctrl+N` | <b>新建</b> | `Ctrl+K` | <b>放到对比窗口</b> |
| `Ctrl+O` | <b>打开图片</b> | `Ctrl+B` | <b>A/B 对比</b> |
| `Ctrl+S` | <b>保存项目</b> | `Ctrl+0` | <b>适应窗口</b> |
| `Ctrl+L` | <b>打开项目</b> | `Ctrl+1` | <b>100 %</b> |
| `Ctrl+Q` | <b>退出</b> | `Ctrl+Z` | <b>撤销上一步</b> |
| `Ctrl+E` | <b>导出</b> |  |  |

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>SmartAstro 祝你晴空万里！图为用自动流程处理的 IC 410（蝌蚪星云）。</sub></p>

