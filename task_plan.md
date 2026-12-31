# OpenHarmony IoT Connect 动画

## Goal
制作一个可直接在浏览器播放、可暂停和切换章节的中文动画，用“问题—方案—案例—协议”解释 OpenHarmony IoT Connect。

## Phases
- [x] 研究 IoT Connect 官方 README、接口和关键流程
- [x] 设计“资源受限设备从出厂到可控制”的动画脚本
- [in_progress] 实现 IoT Connect 主题的多级展开式动画
- [in_progress] 实现 IoT Connect 主题的多级展开式动画
- [in_progress] 浏览器验证与交付说明
- [in_progress] 基于 Gitee 官方仓库复核技术结论
- [in_progress] 对清华、北大、复旦、上交教学项目做受欢迎度与教学方法对比

## 本轮分析范围

- [x] Gitee 官方仓库和 README
- [x] API overview 与 public headers
- [x] BLE/Wi‑Fi/Combo Demo 初始化顺序
- [x] BLE SPEKE/profile 源码
- [x] CoAP/TLS 云链路与云状态机源码
- [ ] 将结论回写到动画文案并做浏览器复核（如用户要求继续修改）

## Acceptance criteria
- 能说明资源受限 L0/mini 设备遇到的问题和 IoT Connect 的总体解决思路。
- 能用单一智能灯案例演示 BLE 发现、SPEKE 认证、Wi‑Fi 配网、CoAP 注册、控制和状态上报。
- 能明确区分 BLE、Wi‑Fi、CoAP、HTTPS/MQTT 与物模型的职责。
- 每个生命周期阶段可从问题持续展开到交互、消息和帧格式，并标注证据等级。

## 讲解课程顺序（由浅入深）

### 第 0 层：一句话定位

先用一句话回答：

> IoT Connect 让一台资源很小的 IoT 设备，能够被发现、安全配网、接入网络、注册云端并接受控制。

这一层不出现 CoAP、SPEKE、物模型、帧格式等术语。

### 第 1 层：先讲设备和问题

只介绍三个角色：

- 手机：帮助用户发现和配置设备；
- 小灯：资源受限的被控设备；
- 云端：帮助远程管理设备。

先解释小灯为什么需要帮助：没有屏幕、键盘、网络配置能力有限，但必须能被控制。

### 第 2 层：用一个完整故事跑通

只讲“一盏新灯第一次上线”：

```text
手机找到灯
→ 手机和灯确认彼此可信
→ 手机把 Wi‑Fi 信息交给灯
→ 灯连接 Wi‑Fi 并向云端报到
→ 手机近处或远程开灯
```

这一层的验收标准是：不懂通信的人也能复述故事。

### 第 3 层：解释每一步为什么存在

逐步回答：

1. 为什么先找设备？因为手机不知道灯在哪里。
2. 为什么要认证？因为不能把 Wi‑Fi 密码交给陌生设备。
3. 为什么 BLE 之后还要 Wi‑Fi？BLE 适合近距离配置，Wi‑Fi 才能接入网络。
4. 为什么连上 Wi‑Fi 还要注册？云端还不知道这是谁、有什么能力。
5. 为什么需要物模型？手机和云端要理解“开关、亮度、温度”等业务含义。

这一层仍然只讲功能，不讲包格式。

### 第 4 层：画出三条路径

引入协议名称，但只做一一对应：

```text
发现设备       → BLE Advertising
建立近场通道   → BLE GATT
安全建立       → PIN / SPEKE
传 Wi‑Fi 配置  → JSON over BLE GATT
设备接入云端   → Wi‑Fi + CoAP
App 访问云端   → HTTPS / MQTT
表达设备能力   → Thing Model
```

每个协议只回答一个问题：它解决什么问题、两端是谁。

### 第 5 层：解释一次交互时序

以“设置亮度为 80”为例，分别展示：

- 近处：App → BLE GATT → 设备；
- 远处：App → HTTPS/MQTT → 云端 → CoAP/Wi‑Fi → 设备。

两条路径最终汇聚到：

```text
Device Control
→ Thing Model
→ 厂商应用回调
→ LED 硬件
→ 状态上报
```

### 第 6 层：展开消息结构

每个阶段提供“谁发给谁、消息目的、关键字段、成功/失败结果”。例如：

- 配网消息：SSID、密码、云端地址、认证信息；
- 注册消息：sn1、sn2、devId、设备认证码、设备信息；
- 控制消息：svcId、控制 JSON；
- 状态上报：服务状态和事件数据。

### 第 7 层：最后才讲协议帧格式

只对有证据的内容下钻：

- BLE：Advertising / GATT 的通用结构；
- CoAP：Ver、Type、TKL、Code、Message ID、Token、Options、Payload；
- JSON：展示已由官方文档或源码确认的业务字段；
- SPEKE：展示有官方规范依据的握手步骤。

没有官方文档、标准、源码、测试或抓包依据的内容，只能标注为“教学示意”或“待源码验证”。

### 第 8 层：源码和实现细节

最后才介绍 `IotcOhDevInit`、`IotcOhBleEnable`、`IotcOhWifiEnable`、`IotcOhMain` 等接口，以及组件内部模块如何注册、绑定和启动。

## 页面结构要求

页面默认只呈现第 0～3 层；第 4～8 层必须通过明确的“继续展开”进入。任何用户在第 2 层已经看懂故事时，都可以停止，不必被协议细节打断。
- 单文件即可打开，包含播放、暂停、章节跳转和动画说明。
- 三角色职责、交付物、协作顺序和质量门有书面定义。
- reviewer 三轮复核后的 P0 问题已修正：职责分区、业务数据时序、完整使用链路、链路变化边界。

## Errors encountered
暂无。

## 本轮研究决策

- 受欢迎程度不采用单一 star 排名，至少同时记录 star、fork、维护时间和课程材料完整度。
- 当前最值得深入拆解的样本是北大 ICS（高 star、课程材料完整）和清华 rCore Tutorial（分阶段 Guide/Code/Test 体系）；复旦、上交样本重点看实验设计和课程资料组织。
