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

### The Network Session Key (NwkSKey) is used for interaction between the Node and the Network Server. This key is used to validate the integrity of each message by its Message Integrity Code (MIC check). This MIC is similar to a checksum, except that it prevents intentional tampering with a message. For this, LoRaWAN uses AES-CMAC. In the backend of The Things Network this validation is also used to map a non-unique device address (DevAddr) to a unique DevEUI and AppEUI.

### The Application Session Key (AppSKey) is used for encryption and decryption of the payload. The payload is fully encrypted between the Node and the Handler/Application Server component of The Things Network (which you will be able to run on your own server). This means that nobody except you is able to read the contents of messages you send or receive.

These two session keys (NwkSKey and AppSKey) are unique per device, per session. If you dynamically activate your device (OTAA), these keys are re-generated on every activation. If you statically activate your device (ABP), these keys stay the same until you change them.

### 应用密钥（AppKey）
应用密钥（AppKey）只有设备和应用才知道。动态激活的设备（OTAA）在激活过程中使用应用密钥（AppKey）来生成两个会话密钥。在The Things Network中，你可以有一个默认的AppKey，用来激活所有的设备，或者为每个设备定制AppKey。

## 帧计数器（Frame Counters）
因为我们使用的是无线电协议，任何人都能捕获和存储消息。没有AppSKey就无法阅读这些消息，因为它们是加密的。如果没有NwkSKey，也无法篡改它们，因为这将使MIC检查失败。然而，重新传输消息是可能的。这种所谓的重放攻击可以通过使用帧计数器来检测和阻止。

当一个设备被激活时，这些帧计数器（FCntUp和FCntDown）都被设置为0。每次设备发送一个上行消息时，FCntUp就会增加，每次网络发送一个下行消息时，FCntDown就会增加。如果设备或网络接收到一个帧计数器比最后一个低的消息，那么这个消息将被忽略。

这个安全措施对于开发设备有影响，这些设备往往是静态激活的（ABP）。当你这样做时，你应该意识到每次设备重新启动（当你刷新固件或者拔掉电源时），这些帧计数器都会重置为0。因此，The Things Network会阻止设备发送所有的消息，直到FCntUp超过之前的FCntUp。因此，每次你重置设备时，你应该在后端重新注册你的设备。

### 补充帧计数器
帧计数器（Frame Counter）在LoRaWAN网络中主要用于增强消息的安全性，尤其是为了防止所谓的重放攻击（Replay Attacks）。

首先我们要明白什么是重放攻击。重放攻击是一种网络攻击，攻击者在一段时间内截获合法用户的数据包，然后在适当的时机再将这些数据包重新发送。因为这些数据包是合法用户发送的，所以网络服务会接收并处理这些数据包，从而导致不良的影响。

为了避免这种情况，LoRaWAN引入了帧计数器。在LoRaWAN中，每一个设备都有两个帧计数器，一个是上行帧计数器（FCntUp），另一个是下行帧计数器（FCntDown）。这两个计数器在设备激活时都会被初始化为0。

每当设备发送一条上行消息时，FCntUp就会增加1；每当网络发送一条下行消息时，FCntDown就会增加1。这样，每一条消息都会有一个与之相关联的帧计数值。

当网络接收到设备的上行消息时，会检查这条消息的帧计数值。如果这个值比上一条接收到的消息的值小或者相等，那么网络就会认为这是一次重放攻击，于是就会忽略这条消息。同样的，设备也会对下行消息进行相同的处理。

这种方法虽然能够有效地防止重放攻击，但是也会引入一些问题。例如，当设备重启时，帧计数器会被重置为0，这可能导致网络拒绝接收来自设备的消息，因为网络认为设备的帧计数器值应该比上一次接收到的消息的值大。为了解决这个问题，设备每次重启后都需要重新在网络中注册。

# 设备类别
LoRaWAN 规范定义了三种设备类型：A 类、B 类和C 类。所有 LoRaWAN 设备必须实现 A 类，而 B 类和 C 类是 A 类设备规范的扩展。所有设备类别都支持双向通信（上行链路和下行链路）。在无线固件升级 (FUOTA) 期间，设备必须切换到 B 类或 C 类。
**笔记**：
终端设备在接收下行链路消息时无法发送上行链路消息。

## class A

![](https://www.thethingsnetwork.org/docs/lorawan/classes/class-a.png)


![](https://www.thethingsnetwork.org/docs/lorawan/classes/class-a-alt.png)
1. 终端设备打开两个接收窗口，但在任一接收窗口期间都没有接收到下行链路消息。
2. 终端设备在第一接收窗口期间接收下行链路，因此它不打开第二接收窗口。
3. 终端设备打开第一个接收窗口，但不接收下行链路。因此，它打开第二接收窗口并且它在第二接收窗口期间接收下行链路。

A 类终端设备的功耗非常低。因此，它们可以使用电池供电。它们大部分时间都处于睡眠模式，并且上行链路之间的间隔通常很长。此外，A 类设备具有较高的下行链路延迟，因为它们需要发送上行链路来接收下行链路。

## class B
B 类设备通过定期打开称为ping 时隙的接收窗口来接收下行链路消息来扩展 A 类功能。网络通过网关定期广播时间同步的信标（单播和组播），该信标由终端设备接收。这些信标为终端设备提供定时参考，使它们能够将内部时钟与网络保持一致。这使得网络服务器知道何时向特定设备或一组设备发送下行链路。两个信标之间的时间称为信标周期.
上行链路后，两个短接收窗口 RX1 和 RX2 将打开，类似于 A 类设备。
![](https://www.thethingsnetwork.org/docs/lorawan/classes/class-b.png)
与 A 类终端设备相比，B 类终端设备的下行链路延迟较低，因为它们会定期打开 ping 时隙。然而，它们的延迟比 C 类终端设备高得多。B 类设备通常由电池供电。与 A 类相比，B 类的电池寿命较短，因为设备由于接收信标并具有开放的 ping 时隙而处于活动模式的时间更长。由于下行链路延迟较低，B 类模式可用于需要中等关键驱动的设备，例如公用事业仪表。
## class c
C 类设备通过保持接收窗口打开（除非传输上行链路）来扩展 A 类功能，如下图所示。因此，C类设备几乎可以随时接收下行消息，从而具有非常低的下行延迟。这些下行链路消息可用于激活设备的某些功能，例如降低路灯的亮度或打开水表的截止阀。

C 类设备打开两个接收窗口，RX1 和 RX2，与 A 类类似。但是，RX2 接收窗口保持打开状态，直到下一次上行链路传输。设备发送上行链路后，会打开一个短的 RX2 接收窗口，然后是一个短的 RX1 接收窗口，然后打开连续的 RX2 接收窗口。该 RX2 接收窗口保持打开状态，直到调度下一个上行链路。当没有正在进行的下行链路时，发送上行链路。

![](https://www.thethingsnetwork.org/docs/lorawan/classes/class-c.png)
与 A 类和 B 类设备相比，C 类设备的延迟最低。然而，由于需要打开连续的接收时隙，它们消耗更多的功率。因此，这些设备无法长时间使用电池供电，因此它们通常由市电供电。

# 
## Over The Air Activation in LoRaWAN 1.0.x
In LoRaWAN 1.0.x, the join procedure requires two MAC messages to be exchanged between the end device and the Network Server:

Join-request - from end device to the Network Server
Join-accept - from Network Server to the end device
Before activation, the AppEUI, DevEUI, and AppKey should be stored in the end device. The AppKey is an AES-128 bit secret key known as the root key. The same AppKey should be provisioned onto the network where the end device is going to register. The AppEUI and DevEUI are not secret and are visible to everyone.

Note:
The AppKey is never sent over the network.

The following steps describe the Over-The-Air-Activation (OTAA) procedure.

![](https://www.thethingsnetwork.org/docs/lorawan/end-device-activation/otaa-1.0.png)

### Step 1 
The join procedure is always initiated by the end device. The end device sends the Join-request message to the network that is going to be joined. The Join-request message consists of the following fields.

8 bytes | 8 bytes | 2 bytes
-- | -- | --
AppEUI | DevEUI | DevNonce

AppEUI – a 64-bit globally unique application identifier in IEEE EUI64 address space that uniquely identifies the entity able to process the Join-req frame.
DevEUI – a 64-bit globally unique device identifier in IEEE EUI64 address space that uniquely identifies the end-device.
DevNonce – a unique, random, 2-byte value generated by the end device. The Network Server uses the DevNonce of each end-device to keep track of their join requests. If an end device sends a Join-request with a previously used DevNonce (this situation is known as a replay attack), the Network Server rejects the Join-request and does not allow that end device to register with the network.
The Message Integrity Code (MIC) is calculated over all the fields in the Join-request message using the AppKey. The calculated MIC is then added to the Join-request message.

Note:
The AppKey is not sent with the Join-request message, and the Join-request message is not encrypted.
The Join-request message can be transmitted using any data rate and using one of the region-specific join channels. For example, in Europe an end device can transmit the Join-request message by randomly choosing among 868.10 MHz, 868.30 MHz, or 868.50 MHz. The Join-request message travels through one or more gateways to the Network Server.

### Step 2 
The Network Server processes the Join-request message. The Network Server will generate two session keys (NwkSKey and AppSKey) and the Join-accept message if the end-device is permitted to join a network.

The Join-accept message consists of the following fields.

3 bytes | 3 bytes | 4 bytes | 1 bytes | 1 bytes | 16 bytes (optional)
-- | -- | -- | -- | -- | --
AppNonce | NetID | DevAddr | DLSettings | RXDelay | CFList

AppNonce – a random value or unique ID provided by the Network Server. The AppNonce is used by the end device to derive the two session keys, AppSKey and NwkSKey.
NetID – consists of the network identifier (NwkID), the most significant 7 bits.
DevAddr – a 32-bit device address assigned by the Network Server to identify the end device within the current network.
DLSettings – a 1-byte field consisting of downlink settings which the end device should use.
RxDelay – contains the delay between TX and RX.
CFList – an optional list of channel frequencies for the network the end-device is joining. These frequencies are region-specific.
The Message Integrity Code (MIC) is calculated over all the fields in the Join-accept message using the AppKey. The calculated MIC is then added to the Join-accept message.

The Join-accept message itself is then encrypted with the AppKey. The Network Server uses an AES decrypt operation in ECB mode to encrypt the Join-accept message.

### Step 3 
The Network Server sends the encrypted Join-accept message back to the end device as a normal downlink.

Note:
No response is given to the end-device if the Join-request message is not accepted by the Network Server.

### Step 4 
The Network Server keeps the NwkSKey and distributes the AppSKey to the Application Server.

### Step 5 
The end device decrypts the Join-accept message using AES encrypt operation. The end device uses the AppKey and AppNonce to derive the two session keys, the Network Session Key (NwkSKey) and the Application Session Key (AppSKey).

The end device is now activated on the Network.

After activation, the following additional information is stored in the end device.

DevAddr - a 32-bit device address assigned by the Network Server to identify the end device within the current network.
NwkSKey - the network session key is used by the end device and Network Server to calculate and verify the Message Integrity Code (MIC) of all data messages for ensuring message integrity. The NwkSKey is also used to encrypt and decrypt payloads with MAC commands.
AppSKey - the application session key is used to encrypt and decrypt application payloads in data messages for ensuring message confidentiality.
## 通过个性化激活
个性化激活 (ABP) 直接将终端设备连接到预先选择的网络，绕过无线激活程序。通过个性化激活是安全性较低的激活方法，并且还有一个缺点，即如果不手动更改设备中的密钥，设备就无法切换网络提供商。Join Server 不参与 ABP 过程。

使用 ABP 方法激活的终端设备只能与单个网络一起工作，并在其整个生命周期中保持相同的安全会话。
### LoRaWAN 1.0.x 中的个性化激活 
DevAddr以及两个会话密钥NwkSKey和AppSKey直接存储在终端设备中，而不是DevEUI、AppEUI和AppKey 。每个终端设备都应该有一组唯一的 NwkSKey 和 AppSkey。相同的DevAddr和NwkSKey应存储在网络服务器中，AppSKey应存储在应用程序服务器中

![](https://www.thethingsnetwork.org/docs/lorawan/end-device-activation/abp-1.0.png)


## Over-The-Air-Activation in LoRaWAN 1.1（应该不会用这个版本）

![](https://www.thethingsnetwork.org/docs/lorawan/end-device-activation/otaa-1.1.png)
# 扩频因子
# 自适应数据速率

自适应数据速率 (ADR) 是一种优化网络数据速率、通话时间和能耗的机制。

ADR机制控制终端设备的以下传输参数。

扩频因子
带宽
发射功率
ADR 可以优化设备功耗，同时确保网关仍能收到消息。当使用ADR时，网络服务器将向终端设备指示应降低传输功率或提高数据速率。靠近网关的终端设备应使用较低的扩频因子和较高的数据速率，而较远的设备应使用较高的扩频因子，因为它们需要更高的链路预算。

只要终端设备具有足够稳定的 RF 条件，就应启用 ADR。这意味着通常可以为静态设备启用它。如果静态终端设备可以确定 RF 条件不稳定（例如，当汽车停在停车传感器顶部时），则应（暂时）禁用 ADR。

移动终端设备应该能够检测何时长时间静止，并在这些时间内启用 ADR。终端设备决定是否应使用 ADR，而不是应用程序或网络。

The Things Network 中使用的算法基于 Semtech 推荐的速率自适应算法。下图概述了 The Things Stack 中实现的 ADR 流程：

![](https://www.thethingsnetwork.org/docs/lorawan/adaptive-data-rate/adr.png)










