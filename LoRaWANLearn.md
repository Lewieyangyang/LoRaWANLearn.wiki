Welcome to the LoRaWANLearn wiki!

当然，以下是学习 LoRa 和 LoRaWAN 的一个基本大纲：

1. **无线通信基础**
    - 数字信号处理
    - 无线电频谱
    - 模拟和数字信号
    - 调制和解调

2. **LoRa 技术原理**
    - LoRa的基本概念
    - LoRa的工作原理
    - 扩频技术的理解
    - LoRa的数据速率和传输距离
    - LoRa的能耗

3. **LoRaWAN 的协议和架构**
    - LoRaWAN 的基本概念
    - LoRaWAN 的网络架构
    - LoRaWAN 的协议栈（PHY/MAC/应用层等）

4. **LoRa 硬件和设备**
    - LoRa 芯片和模块
    - LoRa 设备类型（比如 Class A、Class B 和 Class C 设备）
    - LoRa 网关

5. **LoRaWAN 网络服务器**
    - LoRaWAN 网络服务器的角色和工作原理
    - LoRaWAN 网络服务器的类型和选择（比如开源的 ChirpStack，商业的如 The Things Network）

6. **LoRaWAN 安全**
    - LoRaWAN 的加密机制
    - Session keys
    - 端到端安全

7. **LoRa 和 LoRaWAN 的应用案例**
    - 智能城市
    - 智能农业
    - 智能供应链
    - 环境监测

8. **实践项目**
    - 设计并构建一个基于 LoRa 的简单项目（比如基于 LoRa 的环境监测系统）
    - 使用 LoRaWAN 网络服务器管理设备
    - 数据收集和分析

在学习的过程中，一定要保持理论与实践相结合，理解概念的同时尝试实践操作，这将有助于你更好的理解和掌握 LoRa 和 LoRaWAN 技术。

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

## EU863-870 Summary 

The following table summarizes all the important parameters we have discussed in this section for EU863-870 band.

Default frequency band | 863-870 MHz
-- | --
Mandatory channel frequencies (join-request) | 868.10868.30868.50
Mandatory data rates | 0-5 (minimum set supported for certification)
Optional data rates | 6-7 or 6-11
Number of channels | 163 default + 5 optional by CFlistThese 5 optional channels and the remaining 8 channels can be modified /populated by NewChannelReq command
Default channels | 0, 1, 2
Duty cycle | < 1%
Dwell time limitation | No
Max EIRP / ERP | +16 dBm (40 mW) / +14 dBm (25 mW)This is the power radiated by the isotropic antenna / half-wave dipole antenna (not the transmitter power)
Max antenna gain | 2.15 dBi or 0 dBd
Default RX2 data rate | DR0 (SF12 / 125 kHz)
Default RX2 frequency | 869.525 MHz

# 消息类型

* 上行链路和下行链路消息。
* MAC 消息类型及其用途。
* 在 FOpts 字段中发送 MAC 命令。
* 在 FRMPayload 字段中发送 MAC 命令和应用程序数据。
* 用于加密携带 MAC 命令和应用程序数据的每个字段的密钥。
* 用于计算每条消息的消息完整性代码 (MIC) 的密钥。

## 上行链路和下行链路消息
LoRa消息根据传播方向可以分为上行消息和下行消息。

上行链路消息- 上行链路消息由终端设备发送到由一个或多个网关中继的网络服务器。如果上行消息属于应用服务器或加入服务器，则网络服务器将其转发给正确的接收者。

下行链路消息- 每条下行链路消息均由网络服务器仅发送到一个终端设备，并由单个网关中继。这也包括由应用程序服务器和加入服务器发起的一些消息。

Rx sensitivity and link budget

## MAC Message Types

LoRaWAN 1.0.x | LoRaWAN 1.1 | Description
-- | -- | --
Join-request | Join-request | An uplink message, used by the over-the-air activation (OTAA) procedure
Join-accept | Join-accept | A downlink message, used by the over-the-air activation (OTAA) procedure
Unconfirmed Data Up | Unconfirmed Data Up | An uplink data frame, confirmation is not required
Unconfirmed Data Down | Unconfirmed Data Down | A downlink data frame, confirmation is not required
Confirmed Data Up | Confirmed Data Up | An uplink data frame, confirmation is requested
Confirmed Data Down | Confirmed Data Down | A downlink data frame, confirmation is requested
RFU | Rejoin-request | 1.0.x - Reserved for Future Usage1.1 - Uplink over-the-air activation (OTAA) Rejoin-request
Proprietary | Proprietary | Used to implement non-standard message formats

## 数据消息

LoRaWAN 1.0.x 和 1.1 中使用了 4 种数据消息类型。这些数据消息类型用于传输 MAC 命令和应用数据，这些数据可以组合在单个消息中。数据消息可以是确认的或未确认的。已确认的数据消息必须由接收方确认，而未确认的数据消息则不需要由接收方确认。

数据消息的构造如下所示：
![](https://www.thethingsnetwork.org/docs/lorawan/message-types/payload.png)

MAC payload of the data messages consists of a frame header (**FHDR**) followed by an optional port field (**FPort**) and an optional frame payload (**FRMPayload**).

7 to 22 bytes | 0 to 1 byte | 0 to N bytes
-- | -- | --
FHDR | FPort | FRMPayload

The frame header (**FHDR**) of the MAC payload consists of the following fields.

4 bytes | 1 byte | 2 bytes | 0 to 15 bytes
-- | -- | -- | --
DevAddr | FCtrl | FCnt | FOpts

The maximum length of the MAC Payload field is region and data rate-specific and can be found in the [Regional Parameters chapter](https://www.thethingsnetwork.org/docs/lorawan/regional-parameters/).

## 
The following table shows the possible values for the FPort field depending on what it carries.

FPort Value | Description
-- | --
0 | MAC commands only
1 to 223 | Application-specific data
224 | LoRaWAN MAC layer test protocol
255 | Reserved for Future Use (RFU)

# Security
## Security Keys
LoRaWAN 1.0 specifies a number of security keys: NwkSKey, AppSKey and AppKey. All keys have a length of 128 bits. The algorithm used for this is AES-128, similar to the algorithm used in the 802.15.4 standard.

### Session Keys
When a device joins the network (this is called a join or activation), an application session key AppSKey and a network session key NwkSKey are generated. The NwkSKey is shared with the network, while the AppSKey is kept private. These session keys will be used for the duration of the session.

The Network Session Key (NwkSKey) is used for interaction between the Node and the Network Server. This key is used to validate the integrity of each message by its Message Integrity Code (MIC check). This MIC is similar to a checksum, except that it prevents intentional tampering with a message. For this, LoRaWAN uses AES-CMAC. In the backend of The Things Network this validation is also used to map a non-unique device address (DevAddr) to a unique DevEUI and AppEUI.

The Application Session Key (AppSKey) is used for encryption and decryption of the payload. The payload is fully encrypted between the Node and the Handler/Application Server component of The Things Network (which you will be able to run on your own server). This means that nobody except you is able to read the contents of messages you send or receive.

These two session keys (NwkSKey and AppSKey) are unique per device, per session. If you dynamically activate your device (OTAA), these keys are re-generated on every activation. If you statically activate your device (ABP), these keys stay the same until you change them.

















