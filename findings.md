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

## GitHub 可借鉴项目

- [nadeemajl/tcp_visualizer](https://github.com/nadeemajl/tcp_visualizer)：用一个 TCP 场景串起连接、窗口、丢包和重传；可以点击 SYN、ACK、DATA 等具体包查看解释。可借鉴“先看动态，再点包下钻”。
- [chiiinmay/network-protocol-visualizer](https://github.com/chiiinmay/network-protocol-visualizer)：支持 Play/Pause/Step Forward/Step Back，展示封装/解封装和实时 header 字段，还有错误注入实验。可借鉴“每一步都能停下来检查结果”。
- [Deepeshgiri/networkmodel / NetScope](https://github.com/Deepeshgiri/networkmodel)：用端到端场景引导用户，再允许查看 Ethernet → IP → TCP/UDP → TLS → 应用层的逐层封装、字段解释和 hop stepper。可借鉴“场景主线 + packet inspector”。
- [jircik/Visual-Explainer](https://github.com/jircik/Visual-Explainer)：把内容拆成 Overview、Architecture、File Structure、Flows 等独立层级，并使用可折叠结构和真实流程图。可借鉴“默认总览，细节按需展开”。
- [Ericknoffi/Visualizer](https://github.com/Ericknoffi/Visualizer)：每个协议页面结合短解释、实时动画和交互实验，强调让抽象协议“动起来”。可借鉴“一个页面只教一个核心机制”。
- [tt-a1i/archify](https://github.com/tt-a1i/archify)：将复杂系统生成成可探索的交互式图和 story walkthrough。可借鉴“故事式引导 + 可探索架构图”，但不能直接套用其自动生成的技术结论。

## 对 IoT Connect 的具体借鉴结论

1. 主页面应该像 NetScope/TCP Visualizer：只展示“一盏灯首次上线”的引导场景。
2. 每一步应像 network-protocol-visualizer：有上一页/下一页、暂停、回退和当前状态，而不是只靠时间自动播放。
3. 点击“BLE 发现、SPEKE、配网、CoAP 注册、控制命令”时，应像 packet inspector 一样打开详情抽屉：发送方、接收方、目的、消息、字段、证据来源。
4. 页面结构应像 Visual-Explainer：Overview 默认可读，Architecture/Flow/Protocol/Frame 作为逐级展开的独立层。
5. 协议帧格式不应默认出现；只有用户主动进入 Frame 层才显示，而且每个字段要标明“标准事实、源码事实或教学示意”。
