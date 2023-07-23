Welcome to the LoRaWANLearn wiki!

# LoRa [#](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/#lora)

LoRa is a wireless modulation technique derived from Chirp Spread Spectrum (CSS) technology. It encodes information on radio waves using chirp pulses - similar to the way dolphins and bats communicate! LoRa modulated transmission is robust against disturbances and can be received across great distances.

# LoRaWAN 

LoRaWAN is a Media Access Control (MAC) layer protocol built on top of LoRa modulation. It is a software layer which defines how devices use the LoRa hardware, for example when they transmit, and the format of messages.


![](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/bandwidth-vs-range.png)


# LoRaWAN架构

![](https://www.thethingsnetwork.org/docs/lorawan/architecture/architecture.png)

终端设备- 传感器或执行器将 LoRa 调制无线消息发送到网关或接收从网关无线返回的消息。。

网关- 从终端设备接收消息并将其转发到网络服务器。

网络服务器- 运行在管理整个网络的服务器上的软件。

应用程序服务器- 在服务器上运行的一个软件，负责安全地处理应用程序数据。

加入服务器- 运行在服务器上的一个软件，用于处理终端设备发送的加入请求消息（上图中未显示加入服务器）。


