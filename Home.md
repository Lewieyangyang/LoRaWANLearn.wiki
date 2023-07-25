Welcome to the LoRaWANLearn wiki!

# LoRa 和 LoRaWAN 是什么

## LoRa [#](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/#lora)

LoRa is a wireless modulation technique derived from Chirp Spread Spectrum (CSS) technology. It encodes information on radio waves using chirp pulses - similar to the way dolphins and bats communicate! LoRa modulated transmission is robust against disturbances and can be received across great distances.

## LoRaWAN 

LoRaWAN is a Media Access Control (MAC) layer protocol built on top of LoRa modulation. It is a software layer which defines how devices use the LoRa hardware, for example when they transmit, and the format of messages.


![](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/bandwidth-vs-range.png)


# LoRaWAN架构

![](https://www.thethingsnetwork.org/docs/lorawan/architecture/architecture.png)

终端设备- 传感器或执行器将 LoRa 调制无线消息发送到网关或接收从网关无线返回的消息。。

网关- 从终端设备接收消息并将其转发到网络服务器。

网络服务器- 运行在管理整个网络的服务器上的软件。

应用程序服务器- 在服务器上运行的一个软件，负责安全地处理应用程序数据。

加入服务器- 运行在服务器上的一个软件，用于处理终端设备发送的加入请求消息（上图中未显示加入服务器）。

## 网关 
每个网关都注册（使用配置设置）到 LoRaWAN 网络服务器。网关从终端设备接收 LoRa 消息，然后将其转发到 LoRaWAN 网络服务器。网关使用蜂窝(3G/4G/5G)、WiFi、以太网、光纤或 2.4 GHz 无线电链路等回程连接到网络服务器。

LoRaWAN 网关的类型 
LoRaWAN网关可分为室内（微微蜂窝）和室外（宏蜂窝）网关。室内网关性价比高，适用于室内深处（多层墙体覆盖的空间）、地下室、多层建筑等场所的覆盖。这些网关具有内部天线或外部“尾纤”天线。然而，根据室内物理环境，一些室内网关可以接收来自几公里外的传感器的消息。

下图显示了 The Things Indoor 网关设计为直接插入交流电源插座。

![](https://www.thethingsnetwork.org/docs/lorawan/architecture/indoor-gateway.png)

室外网关比室内网关提供更大的覆盖范围。它们适合在农村和城市地区提供覆盖。。这些网关可以安装在蜂窝塔、非常高的建筑物的屋顶、金属管道（桅杆）等上。通常室外网关具有使用同轴电缆连接的外部天线（即玻璃纤维天线）。如果您擅长黑客电子产品，您可以使用防水/防尘外壳并添加外部天线将一些室内网关转换为室外网关。

下图显示了 LoRaWAN 室外网关。它具有用于连接外部 LoRaWAN、3G/4G 和 GPS 天线的连接器。

![](https://www.thethingsnetwork.org/docs/lorawan/architecture/outdoor-gateway.png)

## 加入服务器 
加入服务器协助安全设备激活、根密钥存储和会话密钥生成。加入过程由终端设备通过网络服务器向加入服务器发送加入请求消息来发起。Join-server处理Join-request消息，生成会话密钥，并将NwkSKey和AppSKey分别传输给网络服务器和应用服务器。Join Server 首次在 LoRaWAN v1.1 中引入。LoRaWAN v1.0.4 中也提供了该功能。

# 区域参数
物联网基础认证要求您详细了解 EU863-870 和 US902-928 频率计划。

## EU863-870 默认频道
每个支持 EU863-870 频段的终端设备都必须实现以下三个默认通道。终端设备使用这些通道来广播加入请求消息。终端设备随机选择默认通道之一来发送加入请求消息。
频道频率 (MHz) | 带宽（kHz） | LoRa数据速率 | 比特率
-- | -- | -- | --
868.10 | 125 | DR0 – DR5 | 0.3 – 5 kbps
868.30 | 125 | DR0 – DR5 | 0.3 – 5 kbps
868.50 | 125 | DR0 – DR5 | 0.3 – 5 kbps

对于符合 LoRaWAN 版本 1.0.x 的设备，这三个默认通道不得修改，但对于符合 LoRaWAN 版本 1.1 及更高版本的设备，可以通过 NewChannelReq 命令修改这些通道。

对于 下行链路，物联网为 RX2 接收槽使用一个额外的固定频率：
DR0时为869.525 MHz （SF12/125 kHz）

## EU863-870 工作周期

占空比（取最大值） | 公式：播出时间 = 每天的秒数X占空比 | 每台设备每天允许的最大播出时间
-- | -- | --
0.1% | 86400×0.1% | 每天 86 秒
1% | 86400×1% | 每天 864 秒
10% | 86400×10% | 每天 8640 秒

## EU863-870 Data Rates
Data Rate | Configuration (SF + BW) | Bit rate (bit/s)
-- | -- | --
0 | LoRa: SF12 / 125 kHz | 250
1 | LoRa: SF11 / 125 kHz | 440
2 | LoRa: SF10 / 125 kHz | 980
3 | LoRa: SF9 / 125 kHz | 1760
4 | LoRa: SF8 / 125 kHz | 3125
5 | LoRa: SF7 / 125 kHz | 5470
6 | LoRa: SF7 / 250 kHz | 11000












