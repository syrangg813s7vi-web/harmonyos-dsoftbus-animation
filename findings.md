# Findings

- 官方 OpenHarmony 文档将 DSoftBus 描述为：不依赖具体通信方式的近场分布式通信、设备发现、连接建立、组网和数据传输能力。
- 官方仓库的核心目录包括 authentication、bus_center、connection、discovery、transmission、frame、adapter；对外提供 bus center、discovery、transport/session 等接口。
- DSoftBus 不是单一的物理协议，也不替代 Wi-Fi、Bluetooth、TCP、UDP；它在上层统一设备发现、认证、连接、会话/通道和数据传输。
- 官方文档示例的传输流程是：创建 socket/session、服务端监听、客户端绑定、绑定成功后收发数据、结束后关闭会话。
- 动画中将“协议栈”作为教学抽象展示，并注明不同设备/版本会选择不同底层链路，不能把每一层都理解成固定线上报文格式。

## Sources
- https://gitee.com/openharmony/docs/blob/master/en/readme/dsoftbus.md
- https://gitee.com/openharmony/communication_dsoftbus
- https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V3/harmonyos-features-0000000000011907-V3/
