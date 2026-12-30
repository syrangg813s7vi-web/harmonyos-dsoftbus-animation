# 鸿蒙分布式软总线：协议栈与工作原理动画

打开 `index.html` 即可播放交互式动画。动画从应用 API 开始，依次展示 DSoftBus 的会话/通道、传输、认证、组网、连接、发现、适配器和底层网络承载，并演示发现、认证、建链、传输、恢复五个阶段。

## 内容边界

动画将 DSoftBus 模块和 Wi‑Fi、Bluetooth、TCP、UDP 等底层协议分开说明。不同设备与系统版本可能选择不同链路；动画中的“层”是教学抽象，并不表示所有设备都使用完全相同的线上报文格式。

## 资料

- [OpenHarmony DSoftBus 文档](https://gitee.com/openharmony/docs/blob/master/en/readme/dsoftbus.md)
- [OpenHarmony communication_dsoftbus](https://gitee.com/openharmony/communication_dsoftbus)
