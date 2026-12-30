# OpenHarmony IoT Connect 动画

## Goal
制作一个可直接在浏览器播放、可暂停和切换章节的中文动画，用“问题—方案—案例—协议”解释 OpenHarmony IoT Connect。

## Phases
- [x] 研究 IoT Connect 官方 README、接口和关键流程
- [x] 设计“资源受限设备从出厂到可控制”的动画脚本
- [in_progress] 实现 IoT Connect 主题的多级展开式动画
- [in_progress] 浏览器验证与交付说明

## Acceptance criteria
- 能说明资源受限 L0/mini 设备遇到的问题和 IoT Connect 的总体解决思路。
- 能用单一智能灯案例演示 BLE 发现、SPEKE 认证、Wi‑Fi 配网、CoAP 注册、控制和状态上报。
- 能明确区分 BLE、Wi‑Fi、CoAP、HTTPS/MQTT 与物模型的职责。
- 每个生命周期阶段可从问题持续展开到交互、消息和帧格式，并标注证据等级。
- 单文件即可打开，包含播放、暂停、章节跳转和动画说明。
- 三角色职责、交付物、协作顺序和质量门有书面定义。
- reviewer 三轮复核后的 P0 问题已修正：职责分区、业务数据时序、完整使用链路、链路变化边界。

## Errors encountered
暂无。
