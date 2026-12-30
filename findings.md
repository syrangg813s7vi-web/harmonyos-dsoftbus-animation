# Findings

## 当前项目主题：OpenHarmony IoT Connect

- IoT Connect 面向资源受限的 OpenHarmony mini/L0 设备，支持 BLE-only、BLE + Wi‑Fi Combo 等形态。
- 核心闭环是：BLE 发现 → PIN/SPEKE 安全建立 → BLE 辅助 Wi‑Fi 配网 → CoAP 端云注册/登录 → BLE 直连或云端控制 → 状态/事件上报。
- IF1.1：BLE Adv / JSON over BLE GATT，用于发现、连接、配网和 BLE 直连控制。
- IF2.1：CoAP over TLS 或 CoAP over TCP，用于 Wi‑Fi 设备注册、登录和云端控制；具体安全方式取决于资源条件。
- IF3.1：HTTPS / MQTT，用于通用互联 App 与云端交互及推送。
- 物模型不是传输协议，而是对设备服务、读、写、状态和事件的统一业务描述。
- BLE 是近场发现、认证、配网和直连入口；Wi‑Fi 是设备接入网络和云端的出口。
- 设备侧内部主线：厂商应用 → IoT Connect 接口/核心服务 → Bluetooth lite / Wi‑Fi lite → 芯片适配与硬件。

- 官方 OpenHarmony 文档将 DSoftBus 描述为：不依赖具体通信方式的近场分布式通信、设备发现、连接建立、组网和数据传输能力。
- 官方仓库的核心目录包括 authentication、bus_center、connection、discovery、transmission、frame、adapter；对外提供 bus center、discovery、transport/session 等接口。
- DSoftBus 不是单一的物理协议，也不替代 Wi-Fi、Bluetooth、TCP、UDP；它在上层统一设备发现、认证、连接、会话/通道和数据传输。
- 官方文档示例的传输流程是：创建 socket/session、服务端监听、客户端绑定、绑定成功后收发数据、结束后关闭会话。
- 动画中将“协议栈”作为教学抽象展示，并注明不同设备/版本会选择不同底层链路，不能把每一层都理解成固定线上报文格式。

## Sources
- https://gitee.com/openharmony/docs/blob/master/en/readme/dsoftbus.md
- https://gitee.com/openharmony/communication_dsoftbus
- https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V3/harmonyos-features-0000000000011907-V3/
