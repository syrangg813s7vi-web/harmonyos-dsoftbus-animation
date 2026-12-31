# OpenHarmony IoT Connect：从出厂到可控制

打开 [GitHub Pages](https://syrangg813s7vi-web.github.io/harmonyos-dsoftbus-animation/) 直接进入完整互动课程。原来的轻量动画仍保留在 [`overview.html`](overview.html)，用“一盏新智能灯首次接入”为主案例；点击生命周期节点后，还可以继续展开问题、解决思路、交互时序和消息/帧格式。

课程版：打开 [OpenMAIC 完整互动课程](iot-connect-openmaic.html)，包含 22 个场景、协议分层、自测，以及可点击字段和证据追踪的帧检视器。

## 内容边界

IoT Connect 面向 OpenHarmony 资源受限的 mini/L0 设备。它不是 DSoftBus 的另一个名字，也不是云平台，而是设备侧的轻量连接控制组件。

每个阶段按以下层级展开：

```text
问题 → 解决思路 → 交互消息 → 字段/编码/帧格式
```

官方未公开的 IoT Connect 业务字段会明确标记为“需查源码”或“教学示意”，不会伪造为标准报文。

```text
BLE 发现 → PIN/SPEKE → BLE 辅助 Wi‑Fi 配网
→ CoAP 注册/登录云端 → BLE 直连或端云控制 → 物模型与状态上报
```

适合熟悉 OS、但希望快速建立设备通信心智模型的读者。建议先看首屏三句话，再播放完整流程，预计 90 秒。“链路变化”只展示重建、切换或失败的可能性，不承诺所有会话都能无感恢复。

## 资料

- [OpenHarmony communication_iot_connect](https://github.com/openharmony/communication_iot_connect)
- [官方中文 README](https://raw.githubusercontent.com/openharmony/communication_iot_connect/master/README_zh.md)
