![语言](https://img.shields.io/badge/语言-VHDL_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接，基于MC20901的D-PHY方案，提供5套工程源码和技术支持</span>
===========================

# 1、前言

Xilinx系列FPGA实现MIPI视频解码现状： MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；

CSI-2属于协议层，依托代码，灵活性很高，方案很多；

所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

目前Xilinx系列FPGA实现提供了多种MIPI D-PHY方案；

第一种是使用专用的D-PHY芯片实现D-PHY功能，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

第三种是使用软核IP实现D-PHY功能，但该方案仅限于UltraScale+和Zynq UltraScale+高端系列FPGA，该方案优点是设计简单，缺点是硬件成本极高；

然后D-PHY信号进入Xilinx官方的MIPI CSI-2 RX Subsystem IP实现CSI功能，即实现MIPI视频解码，另外，也可以使用自己写的CSI模块实现CSI功能；

本设计使用基于MC20901的D-PHY方案，CSI2-RX使用纯VHDL代码方案；

## 工程概述

本设计基于Xilinx系列FPGA纯VHDL代码实现 IMX214 MIPI 视频解码的工程解决方案；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到960x540，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从多路VDMA读出后送入Xilinx官方的Video Mixer IP核实现多路视频拼接；

然后送Xilinx官方的AXI4-Stream To Video Out实现AXI4-Stream到Native视频转换；

然后Native视频送入Silcom9134芯片实现RGB转HDMI，然后送HDMI显示器输出显示即可，这是HDMI的输出方式；

或者直接调用Zynq的DP片内外设，直接从DDR中读取视频，然后送DP接口，然后送DP显示器输出显示即可，这是DP的输出方式；

上述IP和IC需要SDK配置，所以需要调用MicroBlaze或者Zynq软核；

针对目前市面上主流的项目需求，本博客共设计了5套工程源码，详情如下： 现对上述5套工程源码做如下解释，方便读者理解：

![](https://i-blog.csdnimg.cn/direct/b0efd8a768244b7a90acb0ff46a02342.png)

### 工程源码1

开发板FPGA型号为Xilinx–>Kintex7-xc7k325tffg900-2；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到960x540，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从多路VDMA读出后送入Xilinx官方的Video Mixer IP核实现多路视频拼接；

然后送Xilinx官方的AXI4-Stream To Video Out实现AXI4-Stream到Native视频转换；

然后Native视频送入Silcom9134芯片实现RGB转HDMI输出，输出分辨率配置为1920x1080@60Hz；

输出效果为在1920x1080背景下叠加2路960x540的拼接视频，即1920x1080的2分屏显示；

本设计适用于Xilinx-Kintex7系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码2

开发板FPGA型号为Xilinx–>Zynq7035-xc7z035ffg676-2；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到960x540，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从多路VDMA读出后送入Xilinx官方的Video Mixer IP核实现多路视频拼接；

然后送Xilinx官方的AXI4-Stream To Video Out实现AXI4-Stream到Native视频转换；

然后Native视频送入Silcom9134芯片实现RGB转HDMI输出，输出分辨率配置为1920x1080@60Hz；

输出效果为在1920x1080背景下叠加2路960x540的拼接视频，即1920x1080的2分屏显示；

本设计适用于Xilinx-Zynq7000系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码3

开发板FPGA型号为Xilinx–>Kintex UltraScale-xcku040-ffva1156-2-i；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到960x540，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从多路VDMA读出后送入Xilinx官方的Video Mixer IP核实现多路视频拼接；

然后送Xilinx官方的AXI4-Stream To Video Out实现AXI4-Stream到Native视频转换；

然后Native视频送入Silcom9134芯片实现RGB转HDMI输出，输出分辨率配置为1920x1080@60Hz；

输出效果为在1920x1080背景下叠加2路960x540的拼接视频，即1920x1080的2分屏显示；

本设计适用于Xilinx-UltraScale系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码4

开发板FPGA型号为Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到960x540，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

视频从多路VDMA读出后送入Xilinx官方的Video Mixer IP核实现多路视频拼接；

然后送Xilinx官方的AXI4-Stream To Video Out实现AXI4-Stream到Native视频转换；

然后Native视频送入Silcom9134芯片实现RGB转HDMI输出，输出分辨率配置为1920x1080@60Hz；

输出效果为在1920x1080背景下叠加2路960x540的拼接视频，即1920x1080的2分屏显示；

本设计适用于Xilinx-Zynq UltraScale+ MPSoC系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码5

开发板FPGA型号为Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i；

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

然后MIPI视频送入MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路；

然后MIPI视频送入纯VHDL代码实现的CSI-2 RX模块实现MIPI视频解码功能；

然后视频送入纯VHDL代码实现的Bayer To RGB 模块实现RAW10转RGB888功能；

然后视频送入纯VHDL代码实现的Gamma Correction 模块实现伽马校正功能；

然后送入Xilinx官方的Video Processing Subsystem IP核实现视频实时缩放，由1920x1080缩小到1920x960，你也可以缩放为其他分辨率；

然后送入Xilinx官方的VDMA IP核实现视频三帧缓存；

调用Zynq的DP片内外设，直接从DDR中读取视频，然后送DP接口，输出分辨率配置为1920x1080@60Hz；

输出效果为在1920x1080背景下叠加2路1920x540的拼接视频，即1920x1080的2分屏显示；

本设计适用于Xilinx-Zynq UltraScale+ MPSoC系列FPGA实现MIPI视频解码转DP应用；

本博客详细描述了Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计方案，工程代码可综合编译上板调试，可直接项目移植，适用于在校学生、研究生项目开发，也适用于在职工程师做学习提升，可应用于医疗、军工等行业的高速接口或图像处理领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

## 免责声明

本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，禁止用于商业用途，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐

## 我已有的所有工程源码总目录----方便你快速找到自己喜欢的项目

其实一直有朋友反馈，说我的博客文章太多了，乱花渐欲迷人，自己看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。

以下是博客地址： 点击直接前往

## 我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

## 我这里已有的FPGA图像缩放方案

我的主页目前有FPGA图像缩放专栏，改专栏收录了我目前手里已有的FPGA图像缩放方案，从实现方式分类有基于HSL实现的图像缩放、基于纯verilog代码实现的图像缩放；

从应用上分为单路视频图像缩放、多路视频图像缩放、多路视频图像缩放拼接；

从输入视频分类可分为OV5640摄像头视频缩放、SDI视频缩放、MIPI视频缩放等等；

以下是专栏地址： 点击直接前往

## Video Mixer视频拼接方案

Video Mixer是Xilinx官方推出的视频拼接方案，我之前出过专门的博客，博客链接如下： 点击直接前往

## FPGA视频拼接叠加融合方案推荐

我的主页目前有FPGA视频拼接叠加融合专栏，改专栏收录了我目前手里已有的FPGA视频拼接叠加融合方案，从实现方式分类有基于HSL实现的视频拼接、基于纯verilog代码实现的视频拼接；

从应用上分为单路、2路、3路、4路、8路、16路视频拼接；

视频缩放+拼接；

视频融合叠加；

从输入视频分类可分为OV5640摄像头视频拼接、SDI视频拼接、CameraLink视频拼接等等；

以下是专栏地址： 点击直接前往

# 3、详细设计方案

## 设计框图

本设计的工程详细设计方案框图如下：

![](https://i-blog.csdnimg.cn/direct/e6ea7e9fe70b43aab259c1e1c24ab257.png)

## IMX214 摄像头

视频输入源为IMX214 MIPI摄像头，FPGA首先对摄像头进行i2c初始化配置，将IMX214 输出分辨率配置为1920x1080@60Hz，MIPI-4 Lane输出模式；

IMX214 i2c配置在vitis软件代码中；

IMX214摄像头如下：

![](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## MC20901硬件D-PHY方案

MC20901芯片实现硬件D-PHY功能，分离出LP和HS电路，硬件架构如下；

此外，为了方便大家设计，我们提供了PDF版本的MC20901参考原理图；

MC20901不需要软件配置；

![](https://i-blog.csdnimg.cn/direct/a750565eff9b451fbc25cae2663e679a.png)

## 纯VHDL代码的MIPI CSI-2 RX模块

我们采用纯VHDL代码实现MIPI CSI-2-RX功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本MIPI CSI-2-RX只能支持4 line的MIPI视频，数据格式支持RAW10；

本工程中的CSI-2-RX自定义IP调用如下： MIPI CSI-2-RX纯VHDL源码如下： 纯VHDL代码的MIPI CSI-2 RX IP核在Block Design中如下：

![](https://i-blog.csdnimg.cn/blog_migrate/f65e305d3934bb16ce46c2b4361b383c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/07f9d90cbb7b565d4e600f725f0c4b4a.png)

![](https://i-blog.csdnimg.cn/direct/fae335fa5266407bbb1efccc08944424.png)

## 纯VHDL代码的Bayer转RGB模块

我们采用纯VHDL代码实现MIPI Bayer转RGB功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的Bayer转RGB自定义IP调用如下： MIPI Bayer转RGB纯VHDL源码如下： 纯VHDL代码的Bayer转RGB IP核在Block Design中如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9ae8d282a07b63391e20b1717357cf62.png)

![](https://i-blog.csdnimg.cn/direct/3b65c0c16bf94f3e923be785eee5bb52.png)

## 纯VHDL代码伽马校正模块

我们采用纯VHDL代码实现MIPI 伽马矫正功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的伽马矫正自定义IP调用如下： MIPI 伽马矫正纯VHDL源码如下： 纯VHDL代码的伽马校正 IP核在Block Design中如下：

![](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

![](https://i-blog.csdnimg.cn/blog_migrate/bdd7196316dc853ee2b019bed099d490.png)

![](https://i-blog.csdnimg.cn/direct/9afac85fd4344e02bcc08a7db96b7c82.png)

## Video Processing Subsystem 图像缩放

由于工程所用到的IP都是常用IP，所以这里重点介绍一下Video Processing Subsystem；

Video Processing Subsystem有缩放、去隔行、颜色空间转换等功能，这里仅使用图像缩放功能；

其特点如下： 优点1：适用于Xilinx所有系列的FPGA器件和所有的Vivado版本；

优点2：支持8K最大分辨率：即可以处理高达8K的视频；

优点3：输入视频格式：AXI4-Stream，方便对接Xilinx图像处理套路的相关IP；

优点4：输出视频格式：AXI4-Stream，方便对接Xilinx图像处理套路的相关IP；

优点5：模块占用的FPGA逻辑资源更小，相比于自己写的HLS图像缩放而言，官方的Video Processing Subsystem资源占用大约减小30%左右，且更高效： 注意！！！！ 注意！！！！ 缺点1：需要SDK软件配置，其本质为通过AXI_Lite 做寄存器配置，设计难度现对复杂，对新手小白不太友好；

缺点2：Xilinx官方提供的Video Processing Subsystem IAP并不能实现任意尺寸的图像缩放，只能在IAP中视频分辨率查找表范围内进行缩放操作，如果想要实现自定义任意尺寸缩放，需要修改Xilinx官方提供的API源代码，对新手小白极其友好，有此类需求的朋友可以联系博主，提供私人定制服务，也就是我帮你修改Xilinx官方提供的API源代码，以实现自定义任意尺寸缩放操作；

Video Processing Subsystem逻辑资源如下，请谨慎评估你的FPGA资源情况；

Video Processing Subsystem 在Block Design设计中如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bcb206fa34d38b864608b43fca7a0114.png)

![](https://i-blog.csdnimg.cn/direct/6b18dcb42dd844fe955684c2040db9f1.png)

## VDMA 图像缓存

解码后的MIPI视频送入Xilinx官方的VDMA IP核实现视频三帧缓存，功能十分简单，VDMA需要Vitis或者SDK软件配置，Block Design设计中如下：

![](https://i-blog.csdnimg.cn/direct/bb71e41787ae4bb3a4312ccdc7d42cf2.png)

## Video Mixer 多路视频拼接详解

这里重点介绍一下Xilinx官方的Video Mixer IP；

支持最大分辨率：8K，即可以处理高达8K的视频；

支持最多16层视频拼接叠加，即最多可拼接16路视频；

输入视频格式：AXI4-Stream；

输出视频格式：AXI4-Stream；

需要SDK软件配置，其本质为通过AXI_Lite 做寄存器配置；

提供自定义的配置API，通过调用该库函数即可轻松使用，具体参考SDK代码；

模块占用的FPGA逻辑资源更小，相比于自己写的HLS视频拼接而言，官方的Video Mixer资源占用大约减小30%左右，且更高效：以工程源码1的2路视频拼接为例，Video Mixer逻辑资源如下，请谨慎评估你的FPGA资源情况；

关于这个Video Mixer视频拼接方案详情，请参考我之前的博客，博客链接如下： 点击直接前往 以工程源码2为例，其在Block Design中如下：

![](https://i-blog.csdnimg.cn/blog_migrate/875010d3d8aac229a9bdb3ad44d13530.png)

![](https://i-blog.csdnimg.cn/direct/21398f30cf854a70bd6002ddf2f81a4a.png)

## HDMI输出架构

HDMI输出采用silcom9134芯片实现RGB转HDMI完成，silcom9134需要i2c配置才能使用，Kintex7调用MicroBlaze通过SDK软件配置，HDMI输出架构如下：

![](https://i-blog.csdnimg.cn/direct/aaba0dd4e1fb47f38efb1e6fbaacca40.png)

## DP输出架构

Zynq系列FPGA采用DP输出架构，需要在Zynq配置里打开DP外设，如下：

![](https://i-blog.csdnimg.cn/direct/48b51cef8c2641a695237f9bbe000edb.png)

## vivado逻辑工程源码架构

工程源码架构包括vivado Block Design逻辑设计和SDK软件设计；

以工程源码2为例，Block Design逻辑设计架构截图如下： 以工程源码2为例，综合后的源码架构如下：

![](https://i-blog.csdnimg.cn/direct/1b98e59b291647e08601685dc6c29af0.png)

![](https://i-blog.csdnimg.cn/direct/2faa1e6a3883434da02a3085fafda923.png)

## SDK软件工程源码架构

以工程源码2为例，SDK软件代码如下： ！！！注意 ！！！注意 在使用DP输出的SDK工程中，需要修改DP的驱动名称，如下：

![](https://i-blog.csdnimg.cn/direct/056d6d8102644006b7b30807d8a34310.png)

![](https://i-blog.csdnimg.cn/direct/1766515a80674bb5abf6853bbf50e52a.png)

# 4、工程源码1详解–>Kintex7-325T，2路IMX214拼接转HDMI版本

开发板FPGA型号：Xilinx–>Kintex7-xc7k325tffg900-2；

FPGA开发环境：Vivado2019.1；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI，Silicom9134芯片编码，1920x1080分辨率下的2路690x540的视频拼接2分屏显示；

MIPI-D-PHY方案：MC20901芯片方案；

MIPI-CSI2-RX方案：纯VHDL代码实现的CSI-2 RX；

图像缩放方案：Xilinx官方Video Processing Subsystem方案；

图像缩放案例：1920x1080缩小到690x540；

视频拼接方案：Xilinx官方Video Mixer方案；

视频拼接案例：2路IMX214视频拼接；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/913495dc3871436588b846d89da66556.png)

# 5、工程源码2详解–>Zynq7035，2路IMX214拼接转HDMI版本

开发板FPGA型号：Xilinx–>Zynq7035-xc7z035ffg676-2；

FPGA开发环境：Vivado2019.1；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI，ADV7511芯片编码，1920x1080分辨率下的2路690x540的视频拼接2分屏显示；

MIPI-D-PHY方案：MC20901芯片方案；

MIPI-CSI2-RX方案：纯VHDL代码实现的CSI-2 RX；

图像缩放方案：Xilinx官方Video Processing Subsystem方案；

图像缩放案例：1920x1080缩小到690x540；

视频拼接方案：Xilinx官方Video Mixer方案；

视频拼接案例：2路IMX214视频拼接；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/96d3f4f589694c9e9543efe2a6781b0c.png)

# 6、工程源码3详解–>KU040，2路IMX214拼接转HDMI版本

开发板FPGA型号：Xilinx–>Kintex UltraScale-xcku040-ffva1156-2-i；

FPGA开发环境：Vivado2019.1；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI，ADV7511芯片编码，1920x1080分辨率下的2路690x540的视频拼接2分屏显示；

MIPI-D-PHY方案：MC20901芯片方案；

MIPI-CSI2-RX方案：纯VHDL代码实现的CSI-2 RX；

图像缩放方案：Xilinx官方Video Processing Subsystem方案；

图像缩放案例：1920x1080缩小到690x540；

视频拼接方案：Xilinx官方Video Mixer方案；

视频拼接案例：2路IMX214视频拼接；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/d06d8fb113b04ae2a1bc042a3ca62ba6.png)

# 7、工程源码4详解–>ZU4EV，2路IMX214拼接转HDMI版本

开发板FPGA型号：Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-1-i；

FPGA开发环境：Vivado2019.1；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：HDMI，ADV7511芯片编码，1920x1080分辨率下的2路690x540的视频拼接2分屏显示；

MIPI-D-PHY方案：MC20901芯片方案；

MIPI-CSI2-RX方案：纯VHDL代码实现的CSI-2 RX；

图像缩放方案：Xilinx官方Video Processing Subsystem方案；

图像缩放案例：1920x1080缩小到690x540；

视频拼接方案：Xilinx官方Video Mixer方案；

视频拼接案例：2路IMX214视频拼接；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/632002c367234b8ba80656ab0e52aaf8.png)

# 8、工程源码5详解–>ZU4EV，2路IMX214拼接转DP版本

开发板FPGA型号：Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-1-i；

FPGA开发环境：Vivado2019.1；

输入：IMX214 摄像头，分辨率1920x1080@60Hz；

IMX214 模式配置：MIPI-4 Lane模式，RAW10颜色空间，一个时钟输出4个像素；

输出：DP，Zynq片内外设，1920x1080分辨率下的2路690x540的视频拼接2分屏显示；

MIPI-D-PHY方案：MC20901芯片方案；

MIPI-CSI2-RX方案：纯VHDL代码实现的CSI-2 RX；

图像缩放方案：Xilinx官方Video Processing Subsystem方案；

图像缩放案例：1920x1080缩小到690x540；

视频拼接方案：Xilinx官方Video Mixer方案；

视频拼接案例：2路IMX214视频拼接；

图像缓存方案：Xilinx官方VDMA方案，3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：此工程目的是让读者掌握Xilinx系列FPGA纯VHDL代码实现多路IMX214 MIPI 视频缩放拼接的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/0e36d3b6da7d4648bba3ac8561004d18.png)

# 9、工程移植说明

## vivado版本不一致处理

1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件–>另存为；

但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

3：如果你的vivado版本高于本工程vivado版本，解决如下： 打开工程后会发现IP都被锁住了，如下： 此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理

如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下： 更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## 其他注意事项

1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 10、上板调试验证并演示

## 准备工作

FPGA开发板，推荐使用本博的开发板；

IMX214 摄像头；

HDMI显示器或者电视；

HDMI线；

以工程源码2为例，开发板连接如下：

![](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## 2路IMX214 解码缩放拼接转HDMI输出演示

2路IMX214 解码缩放拼接转HDMI输出演示：

[点击前往观看](https://live.csdn.net/v/embed/439859)

# 11、福利：工程源码获取

福利：工程代码的获取 代码太大，无法邮箱发送，以某度网盘链接方式发送， 资料获取方式：私，或者文章末尾的V名片。

网盘资料如下： 此外，有很多朋友给本博主提了很多意见和建议，希望能丰富服务内容和选项，因为不同朋友的需求不一样，所以本博主还提供以下服务：

![](https://i-blog.csdnimg.cn/direct/d1ea927081a44733b62953d79acef70e.png)

![](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=907011819480)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">Pure VHDL Code FPGA Implementation of Multi-Channel IMX214 MIPI Video Scaling + Stitching, MC20901 D-PHY Solution, with 5 Sets of Project Source Code and Technical Support</span>
===========================

# 1. Background

Current state of MIPI video decoding on Xilinx FPGAs: MIPI video decoding consists of two major parts: D-PHY and CSI-2. D-PHY belongs to the physical layer, relying on hardware, with low flexibility and few solutions;

CSI-2 belongs to the protocol layer, relying on code, with high flexibility and many solutions;

So as long as D-PHY is implemented, MIPI-CSI decoding is actually very flexible;

Currently, Xilinx FPGAs provide multiple MIPI D-PHY solutions;

The first is to use a dedicated D-PHY chip to implement the D-PHY function, such as MC20901, which has the advantage of simple design but the disadvantage of higher hardware cost;

The second is to use a resistor network to implement the D-PHY function. This is a simple, low-speed D-PHY solution officially recommended by Xilinx, usually used for testing. It has the advantages of simple circuit and low hardware cost, but the disadvantage of moderate performance, so it cannot be used in high-end scenarios;

The third is to use a soft core IP to implement the D-PHY function, but this solution is limited to UltraScale+ and Zynq UltraScale+ high-end series FPGAs. It has the advantage of simple design but the disadvantage of extremely high hardware cost;

Then the D-PHY signal enters the Xilinx official MIPI CSI-2 RX Subsystem IP to implement the CSI function, that is, to implement MIPI video decoding. In addition, you can also use a self-written CSI module to implement the CSI function;

This design uses the MC20901-based D-PHY solution, and the CSI2-RX uses a pure VHDL code solution;

## Project Overview

This design is based on Xilinx series FPGAs with pure VHDL code to implement an IMX214 MIPI video decoding engineering solution;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 960x540; you can also scale to other resolutions;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from multiple VDMA channels, the video enters the Xilinx official Video Mixer IP core to implement multi-channel video stitching;

Then it enters the Xilinx official AXI4-Stream To Video Out to implement AXI4-Stream to Native video conversion;

Then the Native video enters the Silcom9134 chip to implement RGB to HDMI, and then is sent to an HDMI monitor for output and display. This is the HDMI output method;

Or directly call the Zynq DP on-chip peripheral to read the video directly from DDR, then send it to the DP interface, and then to a DP monitor for output and display. This is the DP output method;

The above IPs and ICs need SDK configuration, so MicroBlaze or Zynq soft cores need to be called;

For the mainstream project demands on the market, this blog designs 5 sets of project source code in total, as follows: The above 5 sets of project source code are explained below to facilitate readers' understanding:

![Overview of the 5 project source releases](./figures/fig01_project_list_EN.png)

### Project Source 1

The development board FPGA model is Xilinx -> Kintex7-xc7k325tffg900-2;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 690x540;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official Video Mixer IP core to implement 2-channel video stitching;

Then it enters the Xilinx official AXI4-Stream To Video Out to implement AXI4-Stream to Native video conversion;

Then the Native video enters the Silcom9134 chip to implement RGB to HDMI output, with an output resolution of 1920x1080@60Hz, displaying 2 channels of 690x540 video stitched in 2 split screens;

This design is suitable for Xilinx-Kintex7 series FPGAs to implement multi-channel MIPI video scaling + stitching to HDMI applications;

### Project Source 2

The development board FPGA model is Xilinx -> Zynq7035-xc7z035ffg676-2;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 690x540;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official Video Mixer IP core to implement 2-channel video stitching;

Then it enters the Xilinx official AXI4-Stream To Video Out to implement AXI4-Stream to Native video conversion;

Then the Native video enters the Silcom9134 chip to implement RGB to HDMI output, with an output resolution of 1920x1080@60Hz, displaying 2 channels of 690x540 video stitched in 2 split screens;

This design is suitable for Xilinx-Zynq7000 series FPGAs to implement multi-channel MIPI video scaling + stitching to HDMI applications;

### Project Source 3

The development board FPGA model is Xilinx -> Kintex UltraScale-xcku040-ffva1156-2-i;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 690x540;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official Video Mixer IP core to implement 2-channel video stitching;

Then it enters the Xilinx official AXI4-Stream To Video Out to implement AXI4-Stream to Native video conversion;

Then the Native video enters the Silcom9134 chip to implement RGB to HDMI output, with an output resolution of 1920x1080@60Hz, displaying 2 channels of 690x540 video stitched in 2 split screens;

This design is suitable for Xilinx-UltraScale series FPGAs to implement multi-channel MIPI video scaling + stitching to HDMI applications;

### Project Source 4

The development board FPGA model is Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 690x540;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official Video Mixer IP core to implement 2-channel video stitching;

Then it enters the Xilinx official AXI4-Stream To Video Out to implement AXI4-Stream to Native video conversion;

Then the Native video enters the Silcom9134 chip to implement RGB to HDMI output, with an output resolution of 1920x1080@60Hz, displaying 2 channels of 690x540 video stitched in 2 split screens;

This design is suitable for Xilinx-Zynq UltraScale+ MPSoC series FPGAs to implement multi-channel MIPI video scaling + stitching to HDMI applications;

### Project Source 5

The development board FPGA model is Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

Then the MIPI video enters the MC20901 chip to implement the hardware D-PHY function, separating the LP and HS circuits;

Then the MIPI video enters the CSI-2 RX module implemented in pure VHDL code to implement MIPI video decoding;

Then the video enters the Bayer To RGB module implemented in pure VHDL code to implement RAW10 to RGB888 conversion;

Then the video enters the Gamma Correction module implemented in pure VHDL code to implement gamma correction;

Then it enters the Xilinx official Video Processing Subsystem IP core to implement real-time video scaling, from 1920x1080 down to 690x540;

Then it enters the Xilinx official VDMA IP core to implement 3-frame video buffering;

After being read from VDMA, the video enters the Xilinx official Video Mixer IP core to implement 2-channel video stitching;

Call the Zynq DP on-chip peripheral to read the video directly from DDR, then send it to the DP interface, with an output resolution of 1920x1080@60Hz, displaying 2 channels of 690x540 video stitched in 2 split screens;

This design is suitable for Xilinx-Zynq UltraScale+ MPSoC series FPGAs to implement multi-channel MIPI video scaling + stitching to DP applications;

This blog describes in detail the design scheme of Xilinx series FPGAs implementing multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code. The project code can be synthesized, compiled and debugged on board, and can be directly ported to projects. It is suitable for college students and graduate project development, as well as for in-service engineers to learn and improve. It can be applied to high-speed interface or image processing fields in medical, military and other industries;

Complete, working project source code and technical support are provided;

The way to obtain the project source code and technical support is placed at the end of the article, please read patiently to the end;

## Disclaimer

This project and its source code contain both parts written by myself and parts obtained from public channels (including CSDN, Xilinx official website, Altera official website and other open-source free channels, etc.). If you feel offended, please send a private message for criticism and education;

Some module source codes are reprinted from the above networks, and the copyright belongs to the original author. If there is any infringement, please contact us to delete;

Based on this, this project and its source code are limited to personal learning and research by readers or fans, and commercial use is prohibited. If legal problems arise from commercial use due to the reader or fan's own reasons, they have nothing to do with this blog and the blogger. Please use with caution.
# 2. Related Solutions

## Complete Index of All My Project Sources

In fact, many friends have been saying that I have too many blog articles and cannot quickly locate the project they want, so this post is pinned to list all the projects I currently have, along with the master index and the article link of each project. This post is updated in real time.

The blog address is as follows: Click to go directly

## MIPI Encode/Decode Solutions I Already Have

I currently have rich FPGA-based MIPI encode/decode solutions, mainly MIPI decoding, including both pure VHDL MIPI decoding and MIPI decoding using Xilinx official IPs, both 2-lane MIPI decoding and 4-lane MIPI decoding, and both 4K resolution MIPI decoding and lower resolutions;

So I built a dedicated MIPI encode/decode column and put all MIPI encode/decode blogs into it. Friends who have project needs or learning interest in FPGA MIPI encode/decode can visit my column. The column address is as follows: Click to go to the column

## FPGA Image Scaling Solutions I Already Have

My homepage currently has an FPGA image scaling column, which collects the FPGA image scaling solutions I currently have. By implementation, they are classified into HLS-based image scaling and pure Verilog code image scaling;

By application, they are divided into single-channel video image scaling, multi-channel video image scaling, and multi-channel video image scaling + stitching;

By input video, they are divided into OV5640 camera video scaling, SDI video scaling, MIPI video scaling, etc.;

The column address is as follows: Click to go directly

## Video Mixer Video Stitching Solution

Video Mixer is an official video stitching solution launched by Xilinx. I have previously published a dedicated blog, the link is as follows: Click to go directly

## FPGA Video Stitching Overlay Fusion Solution Recommendations

My homepage currently has an FPGA video stitching overlay fusion column, which collects the FPGA video stitching overlay fusion solutions I currently have. By implementation, they are classified into HLS-based video stitching and pure Verilog code video stitching;

By application, they are divided into single-channel, 2-channel, 3-channel, 4-channel, 8-channel and 16-channel video stitching;

Video scaling + stitching;

# 3. Detailed Design Scheme

## Design Block Diagram

The detailed design block diagram of this project is as follows:

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## IMX214 Camera

The video input source is the IMX214 MIPI camera. The FPGA first performs I2C initialization configuration on the camera, configuring the IMX214 output resolution to 1920x1080@60Hz in MIPI-4 Lane output mode;

The IMX214 I2C configuration is in the Vitis software code;

The IMX214 camera is as follows:

![IMX214 camera](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## MC20901 Hardware D-PHY Solution

The MC20901 chip implements the hardware D-PHY function, separating the LP and HS circuits. The hardware architecture is as follows;

In addition, to facilitate your design, we provide a PDF reference schematic of the MC20901;

The MC20901 does not require software configuration;

![MC20901 hardware architecture](https://i-blog.csdnimg.cn/direct/a750565eff9b451fbc25cae2663e679a.png)

## Pure VHDL Code MIPI CSI-2 RX Module

We use pure VHDL code to implement the MIPI CSI-2-RX function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to view the source code inside, you can still open it directly;

This MIPI CSI-2-RX only supports 4-lane MIPI video, and the data format supports RAW10;

The CSI-2-RX custom IP call in this project is as follows: The MIPI CSI-2-RX pure VHDL source code is as follows: The pure VHDL MIPI CSI-2 RX IP core in the Block Design is as follows:

![CSI-2-RX custom IP call](https://i-blog.csdnimg.cn/blog_migrate/f65e305d3934bb16ce46c2b4361b383c.png)

![CSI-2-RX pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/07f9d90cbb7b565d4e600f725f0c4b4a.png)

![CSI-2-RX in Block Design](https://i-blog.csdnimg.cn/direct/fae335fa5266407bbb1efccc08944424.png)

## Pure VHDL Code Bayer to RGB Module

We use pure VHDL code to implement the MIPI Bayer to RGB function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to view the source code inside, you can still open it directly;

The Bayer to RGB custom IP call in this project is as follows: The MIPI Bayer to RGB pure VHDL source code is as follows: The pure VHDL Bayer to RGB IP core in the Block Design is as follows:

![Bayer to RGB custom IP call](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

![Bayer to RGB pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/9ae8d282a07b63391e20b1717357cf62.png)

![Bayer to RGB in Block Design](https://i-blog.csdnimg.cn/direct/3b65c0c16bf94f3e923be785eee5bb52.png)

## Pure VHDL Code Gamma Correction Module

We use pure VHDL code to implement the MIPI gamma correction function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to view the source code inside, you can still open it directly;

The gamma correction custom IP call in this project is as follows: The MIPI gamma correction pure VHDL source code is as follows: The pure VHDL gamma correction IP core in the Block Design is as follows:

![Gamma correction custom IP call](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

![Gamma correction pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/bdd7196316dc853ee2b019bed099d490.png)

![Gamma correction in Block Design](https://i-blog.csdnimg.cn/direct/9afac85fd4344e02bcc08a7db96b7c82.png)

## Video Processing Subsystem Image Scaling

Since the IPs used in the project are all common IPs, here we focus on the Video Processing Subsystem;

The Video Processing Subsystem has functions such as scaling, de-interlacing, and color space conversion. Here only the image scaling function is used;

Its features are as follows: Advantage 1: Applicable to all Xilinx FPGA device series and all Vivado versions;

Advantage 2: Supports up to 8K resolution: it can process video up to 8K;

Advantage 3: Input video format: AXI4-Stream, convenient for connecting with related IPs in the Xilinx image processing suite;

Advantage 4: Output video format: AXI4-Stream, convenient for connecting with related IPs in the Xilinx image processing suite;

Advantage 5: The module occupies less FPGA logic resources. Compared with self-written HLS image scaling, the official Video Processing Subsystem resource usage is about 30% less and is more efficient: Note!!!! Note!!!! Disadvantage 1: Requires SDK software configuration, which is essentially done through AXI_Lite;

Disadvantage 2: The Video Processing Subsystem API officially provided by Xilinx cannot implement arbitrary-size image scaling. It can only perform scaling within the video resolution lookup table range of the API. If you want to implement custom arbitrary-size scaling, you need to modify the API source code officially provided by Xilinx, which is extremely unfriendly to beginners;

The Video Processing Subsystem logic resources are as follows. Please carefully evaluate your FPGA resource situation;

The Video Processing Subsystem in the Block Design is as follows:

![VPSS logic resources](https://i-blog.csdnimg.cn/blog_migrate/bcb206fa34d38b864608b43fca7a0114.png)

![VPSS in Block Design](https://i-blog.csdnimg.cn/direct/6b18dcb42dd844fe955684c2040db9f1.png)

## VDMA Image Buffering

The decoded MIPI video enters the Xilinx official VDMA IP core to implement 3-frame video buffering. The function is very simple. VDMA needs to be configured by Vitis or SDK software. In the Block Design it is as follows:

![VDMA in Block Design](https://i-blog.csdnimg.cn/direct/bb71e41787ae4bb3a4312ccdc7d42cf2.png)

## Video Mixer Multi-Channel Video Stitching Details

Here we focus on the Xilinx official Video Mixer IP;

Maximum supported resolution: 8K, that is, it can process video up to 8K;

Supports up to 16 layers of video stitching overlay, that is, up to 16 channels of video can be stitched;

Input video format: AXI4-Stream;

Output video format: AXI4-Stream;

Requires SDK software configuration, which is essentially register configuration through AXI_Lite;

Provides a custom configuration API, which can be easily used by calling the library function. Refer to the SDK code for details;

The module occupies less FPGA logic resources. Compared with self-written HLS video stitching, the official Video Mixer resource usage is about 30% less and is more efficient: Taking the 2-channel video stitching of Project Source 1 as an example, the Video Mixer logic resources are as follows. Please carefully evaluate your FPGA resource situation;

For details of this Video Mixer video stitching solution, please refer to my previous blog, the link is as follows: Click to go directly. Taking Project Source 2 as an example, it is as follows in the Block Design:

![Video Mixer logic resources](https://i-blog.csdnimg.cn/blog_migrate/875010d3d8aac229a9bdb3ad44d13530.png)

![Video Mixer in Block Design](https://i-blog.csdnimg.cn/direct/21398f30cf854a70bd6002ddf2f81a4a.png)

## HDMI Output Architecture

HDMI output uses the silcom9134 chip to implement RGB to HDMI. The silcom9134 needs I2C configuration to be used. Kintex7 calls MicroBlaze to configure it through SDK software. The HDMI output architecture is as follows:

![HDMI output architecture](https://i-blog.csdnimg.cn/direct/aaba0dd4e1fb47f38efb1e6fbaacca40.png)

## DP Output Architecture

Zynq series FPGAs use the DP output architecture, and the DP peripheral needs to be enabled in the Zynq configuration, as follows:

![DP output architecture](https://i-blog.csdnimg.cn/direct/48b51cef8c2641a695237f9bbe000edb.png)

## Vivado Logic Project Source Architecture

The project source architecture includes the Vivado Block Design logic design and the SDK software design;

Taking Project Source 2 as an example, the Block Design logic design architecture screenshot is as follows: Taking Project Source 2 as an example, the post-synthesis source architecture is as follows:

![Block Design architecture](https://i-blog.csdnimg.cn/direct/1b98e59b291647e08601685dc6c29af0.png)

![Post-synthesis source architecture](https://i-blog.csdnimg.cn/direct/2faa1e6a3883434da02a3085fafda923.png)

## SDK Software Project Source Architecture

Taking Project Source 2 as an example, the SDK software code is as follows: !!! Note !!! Note that in the SDK project using DP output, the DP driver name needs to be modified, as follows:

![SDK software code](https://i-blog.csdnimg.cn/direct/056d6d8102644006b7b30807d8a34310.png)

![DP driver name modification](https://i-blog.csdnimg.cn/direct/1766515a80674bb5abf6853bbf50e52a.png)
# 4. Project Source 1 Details -> Kintex7-325T, 2-Channel IMX214 Stitching to HDMI Version

Development board FPGA model: Xilinx -> Kintex7-xc7k325tffg900-2;

FPGA development environment: Vivado2019.1;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI, Silicon9134 chip encoding, 2 channels of 690x540 video stitched in 2 split screens at 1920x1080 resolution;

MIPI-D-PHY solution: MC20901 chip solution;

MIPI-CSI2-RX solution: pure VHDL code CSI-2 RX;

Image scaling solution: Xilinx official Video Processing Subsystem solution;

Image scaling example: 1920x1080 scaled down to 690x540;

Video stitching solution: Xilinx official Video Mixer solution;

Video stitching example: 2-channel IMX214 video stitching;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 1](https://i-blog.csdnimg.cn/direct/913495dc3871436588b846d89da66556.png)

# 5. Project Source 2 Details -> Zynq7035, 2-Channel IMX214 Stitching to HDMI Version

Development board FPGA model: Xilinx -> Zynq7035-xc7z035ffg676-2;

FPGA development environment: Vivado2019.1;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI, Silicon9134 chip encoding, 2 channels of 690x540 video stitched in 2 split screens at 1920x1080 resolution;

MIPI-D-PHY solution: MC20901 chip solution;

MIPI-CSI2-RX solution: pure VHDL code CSI-2 RX;

Image scaling solution: Xilinx official Video Processing Subsystem solution;

Image scaling example: 1920x1080 scaled down to 690x540;

Video stitching solution: Xilinx official Video Mixer solution;

Video stitching example: 2-channel IMX214 video stitching;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 2](https://i-blog.csdnimg.cn/direct/96d3f4f589694c9e9543efe2a6781b0c.png)

# 6. Project Source 3 Details -> KU040, 2-Channel IMX214 Stitching to HDMI Version

Development board FPGA model: Xilinx -> Kintex UltraScale-xcku040-ffva1156-2-i;

FPGA development environment: Vivado2019.1;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI, Silicon9134 chip encoding, 2 channels of 690x540 video stitched in 2 split screens at 1920x1080 resolution;

MIPI-D-PHY solution: MC20901 chip solution;

MIPI-CSI2-RX solution: pure VHDL code CSI-2 RX;

Image scaling solution: Xilinx official Video Processing Subsystem solution;

Image scaling example: 1920x1080 scaled down to 690x540;

Video stitching solution: Xilinx official Video Mixer solution;

Video stitching example: 2-channel IMX214 video stitching;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 3](https://i-blog.csdnimg.cn/direct/d06d8fb113b04ae2a1bc042a3ca62ba6.png)

# 7. Project Source 4 Details -> ZU4EV, 2-Channel IMX214 Stitching to HDMI Version

Development board FPGA model: Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

FPGA development environment: Vivado2019.1;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: HDMI, Silicon9134 chip encoding, 2 channels of 690x540 video stitched in 2 split screens at 1920x1080 resolution;

MIPI-D-PHY solution: MC20901 chip solution;

MIPI-CSI2-RX solution: pure VHDL code CSI-2 RX;

Image scaling solution: Xilinx official Video Processing Subsystem solution;

Image scaling example: 1920x1080 scaled down to 690x540;

Video stitching solution: Xilinx official Video Mixer solution;

Video stitching example: 2-channel IMX214 video stitching;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 4](https://i-blog.csdnimg.cn/direct/632002c367234b8ba80656ab0e52aaf8.png)

# 8. Project Source 5 Details -> ZU4EV, 2-Channel IMX214 Stitching to DP Version

Development board FPGA model: Xilinx-Zynq UltraScale+ xczu4ev-sfvc784-2-i;

FPGA development environment: Vivado2019.1;

Input: IMX214 camera, resolution 1920x1080@60Hz;

IMX214 mode configuration: MIPI-4 Lane mode, RAW10 color space, 4 pixels output per clock;

Output: DP, Zynq peripheral, 2 channels of 690x540 video stitched in 2 split screens at 1920x1080 resolution;

MIPI-D-PHY solution: MC20901 chip solution;

MIPI-CSI2-RX solution: pure VHDL code CSI-2 RX;

Image scaling solution: Xilinx official Video Processing Subsystem solution;

Image scaling example: 1920x1080 scaled down to 690x540;

Video stitching solution: Xilinx official Video Mixer solution;

Video stitching example: 2-channel IMX214 video stitching;

Image buffering solution: Xilinx official VDMA solution, 3-frame buffering;

For the project source architecture, please refer to the "Project Source Architecture" subsection in Chapter 3 above;

Project purpose: The purpose of this project is to let readers master the design ability of Xilinx series FPGAs to implement multi-channel IMX214 MIPI video scaling + stitching with pure VHDL code, so as to be able to port and design their own projects;

The resource consumption and power consumption of the project are as follows:

![Resource consumption and power consumption of Project Source 5](https://i-blog.csdnimg.cn/direct/0e36d3b6da7d4648bba3ac8561004d18.png)

# 9. Project Porting Instructions

## Vivado Version Mismatch Handling

1: If your vivado version is the same as the project vivado version, open the project directly;

2: If your vivado version is lower than the project vivado version, open the project and click File -> Save As;

But this method is not reliable. The most reliable method is to upgrade your vivado version to the project vivado version or higher;

3: If your vivado version is higher than the project vivado version, the solution is as follows: After opening the project, you will find that the IPs are all locked, as follows: At this time, the IP needs to be upgraded, as follows:

![IP locked](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![IP upgrade step 1](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![IP upgrade step 2](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![IP upgrade step 3](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![IP upgrade step 4](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA Model Mismatch Handling

If your FPGA model is different from mine, you need to change the FPGA model, as follows: After changing the FPGA model, you also need to upgrade the IP. The IP upgrade method has been described above;

![FPGA model change 1](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![FPGA model change 2](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![FPGA model change 3](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## Other Notes

1: Since the DDR of each board is not necessarily the same, the MIG IP needs to be configured according to your own schematic. You can even delete the MIG of my original project and re-add the IP and reconfigure it;

2: Modify the pin constraints according to your own schematic; just modify the xdc file;

3: To port from pure FPGA to Zynq, you need to add a Zynq soft core to the project;

# 10. On-Board Debug and Demonstration

## Preparation

FPGA development board, my development board is recommended;

IMX214 camera;

HDMI monitor or TV;

HDMI cable;

Taking Project Source 2 as an example, the development board connection is as follows:

![Development board connection](https://i-blog.csdnimg.cn/direct/43c6e302c4054da083031ff7b07ba34f.jpeg)

## 2-Channel IMX214 Decoding Scaling Stitching to HDMI Output Demo

The 2-channel IMX214 decoding scaling stitching to HDMI output demo is as follows:

[Watch the video](https://live.csdn.net/v/embed/439859)

# 11. Project Source Acquisition

The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](https://i-blog.csdnimg.cn/direct/d1ea927081a44733b62953d79acef70e.png)

![Additional services](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=907011819480)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
