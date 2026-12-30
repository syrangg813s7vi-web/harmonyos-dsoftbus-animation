# OpenHarmony IoT Connect：从出厂到可控制

打开 `index.html` 或访问 [GitHub Pages](https://syrangg813s7vi-web.github.io/harmonyos-dsoftbus-animation/) 播放动画。动画用“一盏新智能灯首次接入”为主案例，回答资源受限设备遇到什么问题、IoT Connect 如何解决、设备如何从 BLE 发现走到云端控制，以及每个协议分别负责什么。

## 内容边界

IoT Connect 面向 OpenHarmony 资源受限的 mini/L0 设备。它不是 DSoftBus 的另一个名字，也不是云平台，而是设备侧的轻量连接控制组件。

```text
BLE 发现 → PIN/SPEKE → BLE 辅助 Wi‑Fi 配网
→ CoAP 注册/登录云端 → BLE 直连或端云控制 → 物模型与状态上报
```

适合熟悉 OS、但希望快速建立设备通信心智模型的读者。建议先看首屏三句话，再播放完整流程，预计 90 秒。“链路变化”只展示重建、切换或失败的可能性，不承诺所有会话都能无感恢复。

## 资料

- [OpenHarmony communication_iot_connect](https://github.com/openharmony/communication_iot_connect)
- [官方中文 README](https://raw.githubusercontent.com/openharmony/communication_iot_connect/master/README_zh.md)
