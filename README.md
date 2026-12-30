# 鸿蒙分布式软总线：模块职责与工作流程动画

打开 `index.html` 即可播放交互式动画。动画先用三句话回答“是什么、解决什么、怎么用”，再用“平板使用手机摄像头”的单一案例展示请求、发现、认证/授权、Session/Channel、传输和链路变化。左侧是职责分区，不是严格的 TCP/IP 式协议栈。

## 内容边界

动画将 DSoftBus 模块和 Wi‑Fi、Bluetooth、TCP、UDP 等底层协议分开说明。不同设备与系统版本可能选择不同链路；动画中的“层”是教学抽象，并不表示所有设备都使用完全相同的线上报文格式。

适合熟悉 OS、但希望快速建立设备通信心智模型的读者。建议先看首屏三句话，再播放完整流程，预计 90 秒。“链路变化”只展示重建、切换或失败的可能性，不承诺所有会话都能无感恢复。

## 资料

- [OpenHarmony DSoftBus 文档](https://gitee.com/openharmony/docs/blob/master/en/readme/dsoftbus.md)
- [OpenHarmony communication_dsoftbus](https://gitee.com/openharmony/communication_dsoftbus)
