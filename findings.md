# Findings

## 当前项目主题：OpenHarmony IoT Connect

## Gitee 官方仓库分析（本轮）

- 以 `OpenHarmony-SIG/communication_iot_connect` Gitee `master` 为准；仓库 README 将组件定位为运行在 `mini/small` 设备上的极简连接控制组件，公开能力分成“发现配网”和“端云连接”。
- 官方文档实际覆盖五类内容：SDK 运行管理、BLE Connect、Wi‑Fi Connect、设备信息/服务/控制，以及 Wi‑Fi/BLE/Combo 三种 Demo；并另有 L2 动态库编译说明。
- 对外 API 的主入口是 `IotcOhSetOption(...)` 配置、`IotcOhBleEnable()`/`IotcOhWifiEnable()`/`IotcOhDevInit()` 能力使能，最后 `IotcOhMain()` 启动业务线程；`IotcOhReset/Stop/Restore` 管理运行态。
- BLE 不只是发现：公开 API 还包括广播启停、`customSecData` 加密通道、GATT Indicate，以及可注册自定义 GATT profile；Wi‑Fi API 则主要做能力使能/关闭，具体配网模式通过 option 配置。
- 配网模式有四种枚举：无需配网、SoftAP、BLE 辅助配网（BLE_SUP）、BLE 代理注册（BLE_AGT）。因此“所有设备都走 BLE→Wi‑Fi”不是官方固定流程，应按产品配置解释。
- 设备业务边界通过回调交给厂商应用：读服务状态、写服务状态、全量上报、PIN、AC KEY、随机数、重启、内存释放；服务属性值是以 `svcId` 标识、内容为 JSON 字符串的 `IotcCharState`。
- 设备身份和服务描述是强约束配置：`prodId`、`model`、`devTypeId`、`manuId`、`svcType` 等字段需要与云测定义严格一致；这说明 IoT Connect 不是只提供通用传输，而是带有互联互通业务模型和认证接入约束。
- 事件回调暴露了 GATT 建链/断链、Wi‑Fi 状态、上行注册、在线/离线等生命周期状态；应用应以事件驱动方式处理连接状态，而不是只看 API 返回值。

### 分析边界与校正

- Gitee 文档没有直接证明“CoAP、MQTT、SPEKE、物模型”是所有版本/模式的固定线上组合；当前仓库更明确的事实是 API、状态机、设备/服务模型和端云能力。协议细节应继续以 `core` 源码、配置和示例为证据。
- README 中的目录注释把 `core/wifi` 描述为“Wi‑Fi发现配网及段云连接”，但公开接口层将 Wi‑Fi 配网模式做成可选项；动画或说明应使用“按配置选择”而非单一路径。

### 源码级确认

- BLE 源码确实包含 `ble_svc_speke`、`ble_svc_netcfg`、`ble_svc_create_session`、`ble_svc_custom_sec_data` 等 profile；设备侧 SPEKE 以 server 角色运行，PIN 由产品回调提供，GATT 断开、复位或退出时清理会话。
- BLE profile 对不同服务声明了不同加密要求：SPEKE 明文协商，配网使用 SPEKE 保护，设备信息/注册清理/自定义安全数据使用 SPEKE 会话密钥保护。因此不能笼统地说“BLE 全部加密”。
- Wi‑Fi 云链路源码明确创建 CoAP endpoint，使用 `CoapTcpV1Encode/Decode`，底层 link 使用 TLS socket；云端状态机是 `CREATE_LINK → CONNECT → REGISTER 或 LOGIN → DEV_INFO_SYNC → ONLINE`，并包含心跳、控制、上报、撤销和退避重连。
- 云注册请求是 JSON payload，包含注册 code 和设备信息；注册响应返回 PSK、主/备 URL 并持久化为登录信息。登录使用 device ID + secret；随后同步服务信息，再进入在线工作态。
- 局域网发现和本地控制另有 CoAP stack；远程云控也通过 CoAP endpoint，但二者不能在讲解中混成同一条链路。
- DCTS 示例把 PIN、AC KEY、设备/服务元数据、服务读写回调和 JSON 属性（如 `{"on":1}`）串在一起，说明业务应用负责真正的设备状态与执行，IoT Connect 负责连接、安全、协议编排和回调分发。

### 对现有动画/说明的修正建议

1. 主线可以保留“BLE 发现/认证/配网 → Wi‑Fi → 云注册/登录 → 控制/上报”，但必须标为 Combo 设备示例，而不是所有 IoT Connect 设备的唯一生命周期。
2. “HTTPS/MQTT”目前在 Gitee `communication_iot_connect` 源码中没有作为设备云链路的直接证据；远程云链路应优先写成“Wi‑Fi + TLS + CoAP over TCP v1”。
3. “物模型”可以作为对 `IotcDeviceInfo`、`IotcServiceInfo`、`IotcCharState` 和服务 JSON 的教学概括，但不要把它写成仓库里的一个独立协议模块或固定标准名称。
4. 初始化图应强调：产品应用先注册元数据/回调，再使能 BLE/Wi‑Fi，配置 option，最后 `IotcOhMain()`；业务控制通过 `PutCharState`/`GetCharState` 回调落到厂商应用。

## Gitee 证据位置

- `README_zh.md`
- `docs/iotc-api-overview.md`
- `docs/iotc-demo-ble.md`、`docs/iotc-demo-wifi.md`、`docs/iotc-demo-combo.md`
- `interfaces/kits/oh_connect/*.h`
- `core/ble/application/profile/ble_profile.c`
- `core/ble/application/base/ble_speke_session.c`
- `core/wifi/application/cloud/m2m_cloud_fsm.c`
- `core/wifi/application/cloud/link/m2m_cloud_link.c`
- `core/wifi/application/cloud/biz/m2m_cloud_{reg,login,ctl,report,sync}.c`

### 物模型的实际数据形态

- 设备层：`IotcDeviceInfo` 描述 SN、产品/型号、设备类型、厂商、软硬件版本和协议类型。
- 服务层：`IotcServiceInfo` 只有 `svcType` 与 `svcId`；云端同步时序列化为 `services: [{"svcType": ..., "svcId": ...}]`。
- 状态/控制层：`IotcCharState` 以 `svcId` 关联服务，`data` 是 JSON 对象字符串，`len` 是长度；转换后的消息形态是 `[ {"sid":"switch", "data":{"on":1}} ]`。
- 能力行为层：`PutCharState` 接收控制、`GetCharState` 查询状态、`ReportAll` 全量上报；真实设备动作由厂商应用完成。
- 在官方 sample 仓库中找到了更接近“实际物模型”的例子：BLE PD31 声明 `switch`、`gear`、`gps`、`deviceTime` 服务；Wi‑Fi digital_signage 声明 `switch`、`restart`、`control`（`cust.switchScreens`）、`gps`。这表明服务清单只负责声明服务身份，属性名和读写逻辑由各服务回调及 JSON 决定。
- 示例属性形态：`switch` 使用 `{"on":0/1}`，`gear` 使用 `{"gear":n}`，`gps` 使用 `{"latitude":30.268681,"longitude":120.110690}`；控制回调按 `svcId` 找到服务，再解析对应 JSON 字段。

### 官方物模型标准已找到

- Gitee 的 `ohos-oneconnect/specification` 仓库明确包含《OpenHarmony设备统一互联 物模型技术规范.md》；README 将物模型规范列为统一互联标准的一部分。
- 规范定义的正式层次是：设备关键信息 → 服务（Service）/事件（Event）→ 特征（Characteristic）。服务由特征组成，事件也可携带特征；特征定义数据类型、读写标识、范围/步进/精度、长度、枚举和单位。
- 服务字段是 `serviceType`、`serviceId`、`characteristics`；事件字段是 `eventType`、`eventId`、`characteristics`。设备实例建议用 JSON 描述。
- 标准基础服务包括 `devInfo`、`ethInfo`、`wifiInfo`、`btInfo`、`os`、`cpu`、`gps`、`switch`、`restart`；基础特征包括 `on`、`restart`、`latitude`、`longitude`、`fault.code` 等。
- 厂商扩展能力必须在特征名、服务类型或事件类型前加 `cust.`，例如 `cust.switchScreens`。这正好解释了 IoT Connect Wi‑Fi Demo 里的 `cust.switchScreens`。
- 因此需要区分：`communication_iot_connect` 是实现 SDK；`ohos-oneconnect/specification` 才是物模型标准来源。SDK 中的 `IotcServiceInfo`/`IotcCharState` 是标准模型在设备侧控制接口中的轻量承载，并不完整表达全部模型元数据。

### 按“场景—问题—思路—技术”整理的标准结论

- 场景：跨厂商、跨形态的 OpenHarmony 生态设备互联，重点覆盖通用互联 APP/配置器对 BLE、Wi‑Fi、以太网和桥接设备的发现、配网、认证、点到点本地控、局域网本地控、云端远程控制和状态上报；标准仓库同时预留投屏、文件互传、应用接续等标准。
- 核心问题：设备如何被发现；如何安全配网和确认身份；不同设备如何选择合适承载；手机/云如何使用统一语义控制设备；云断开后如何继续本地控制；不同厂商如何验证互操作性。
- 总体思路：用统一角色和 IF1~IF5 接口隔离具体链路；用物模型统一设备能力语义；用 CoAP/JSON/BLE GATT 等轻量协议适配不同资源条件；用应用层加密、TLS/PSK、SPEKE、完整性和防重放保证可信；用测试规范和认证把兼容性落地。
- 标准技术分层：IF1 近场 APP↔设备（BLE/Wi‑Fi/ETH），IF2 设备/桥↔云，IF3 APP↔云，IF4 BLE↔桥，IF5 外网断开时 APP↔设备局域网控制。
- 传输选择：BLE 使用 Advertising + GATT/JSON；Wi‑Fi/ETH 本地使用 CoAP over UDP；云端按资源条件使用 CoAP over TLS 或 CoAP over TCP；APP↔云使用 HTTPS，云向 APP 推送使用 MQTT。
- 控制语义：GET `/sid` 查询一个服务，POST `/sid` 修改服务特征；批量控制使用 `/batchCmd` + `actions[{sid,data}]`；设备变化通过 `POST /.sys/data` 上报 `devId`、`sid`、`data`。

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

## 高校教学项目与受欢迎程度（初筛）

本轮重点检索清华、北大、复旦、上海交通大学相关的公开 GitHub 教学/课程项目。受欢迎程度采用公开可见指标，不把 star 当作教学质量的唯一结论：

- star：被收藏/关注的粗粒度信号；
- fork：是否被复用或改造的信号；
- commits / pushed_at：是否持续维护的信号；
- 课程结构：是否有讲义、实验、代码、测试、课程网站或可运行演示。

### 清华

- [LearningOS/rCore-Tutorial-Guide](https://github.com/LearningOS/rCore-Tutorial-Guide)：3 stars、12 forks；README 明确是清华大学操作系统课程 rCore 实验指导，价值在“实验手册 + 分阶段实验”而非视觉动画。
- [LearningOS/rCore-Tutorial-Code](https://github.com/LearningOS/rCore-Tutorial-Code)：3 stars、12 forks；与 Guide 配套，提供实验代码。二者应作为一个教学项目看待，fork 数高于 star，说明存在复用/派生。

### 北大

- [Halbmond/Introduction-to-Computer-Systems](https://github.com/Halbmond/Introduction-to-Computer-Systems)：237 stars、53 forks；当前初筛中受欢迎程度最高，定位是《计算机系统导论》课程，适合研究“从课程概念到实验任务”的组织方式。
- [PKUFlyingPig/pku-os-course](https://github.com/PKUFlyingPig/pku-os-course)：14 stars、1 fork；北大操作系统课程网站，适合研究课程导航、材料分层和学习路径。
- [PKU-OS/sp22](https://github.com/PKU-OS/sp22)：11 stars、1 fork；北大操作系统课程网站，属于较完整的课程组织样本。

### 复旦

- [wujysh/os2017](https://github.com/wujysh/os2017)：10 stars、3 forks；复旦操作系统实验，属于较早期但与系统教学直接相关的项目。
- [YuiZhou/JOS-LAB](https://github.com/YuiZhou/JOS-LAB)：2 stars、3 forks；复旦操作系统课程实验，基于 MIT 6.828 思路，fork 数高于 star，适合作为实验式教学案例而非受欢迎度样本。
- [Rshcaroline/FDU-Data-Visualization](https://github.com/Rshcaroline/FDU-Data-Visualization)：7 stars、2 forks；复旦数据可视化课程作业/实验合集，可借鉴可视化表达，但不是通信/系统协议教学项目。

### 上海交通大学

- [wzever/ChCore-lab](https://github.com/wzever/ChCore-lab)：5 stars、0 forks；上交 CS3601 操作系统课程实验，主题与系统机制贴近，适合看“实验任务如何落到代码”。
- [zhiyuan5986/CS3611-Computer-Networks](https://github.com/zhiyuan5986/CS3611-Computer-Networks)：4 stars、0 forks；上交计算机网络课程实验，与我们的协议分层主题最接近，但公开受欢迎度不高。
- [hezhaobin/2024-SJTU-Popgen](https://github.com/hezhaobin/2024-SJTU-Popgen)：1 star、0 forks；上交教学讲义项目，重点价值在讲义/幻灯片的课程组织，不是系统技术项目。

### 初步判断

1. 受欢迎度最高的直接相关样本是北大 [Introduction-to-Computer-Systems](https://github.com/Halbmond/Introduction-to-Computer-Systems)，但它是个人课程仓库，不能直接称为北大官方项目。
2. 清华 LearningOS 的 rCore Tutorial 更像体系化课程基础设施，GitHub star 不高，但 Guide、Code、Test 的配套关系和 fork 数值得关注。
3. 复旦、上交目前搜到的项目以学生课程实验/课程资料为主，不能用 star 证明“优秀”，但可以提取实验任务、讲义层级和代码对应关系。
4. 对本项目最有用的组合不是照搬某一个项目，而是：北大 ICS 的课程主线 + 清华 rCore 的分阶段实验 + 上交网络实验的协议实践 + 复旦数据可视化项目的可视化表达。

## 清华平台线索确认：MAIC / OpenMAIC

用户描述的“输入课程原始资料，输出详细讲解”的平台，最符合清华 THU-MAIC 团队的 **OpenMAIC（Open Multi-Agent Interactive Classroom）**：

- 官方项目：[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)
- 官方体验站：[openmaic.io](https://openmaic.io/zh)
- 项目 README 明确支持“描述主题或上传材料”后生成完整课程，包括 slides、quizzes、interactive HTML simulations 和 project-based learning。
- 生成后的课堂由 AI teacher、AI assistant 和 AI classmates 共同参与，可语音讲解、白板绘图、问答、测验和互动实验。
- GitHub 当前可见指标为约 **49.8k stars / 7.6k forks**，远高于本轮四校其他候选项目；这说明它不仅是校内教学试点，也形成了较大的开源传播和复用规模。指标会变化，正式引用时应以项目页面实时数字为准。

需要区分三条清华相关产品/概念：

1. **MAIC / OpenMAIC**：从主题或上传文档生成可互动课程，最接近用户记忆。
2. **学科知识引擎**：清华提出的“模型层—引擎层—应用层”体系，用教材、讲义等资料构建垂直学科知识能力。
3. **超越课堂**：清华环境学院案例中的知识引擎应用，能从知识库生成知识图谱、学习方案、知识点解释和测试题。

### 对 IoT Connect 项目的直接启发

OpenMAIC 值得借鉴的不是“让大模型一次性写一篇长文”，而是把原始资料加工成可学习的课堂对象：

```text
原始资料
  → 知识点/课程大纲
  → 按学习顺序组织的讲解
  → 可交互图、时序、实验或模拟器
  → 小测验/追问
  → 根据回答继续展开或纠错
```

因此 IoT Connect 教程后续应向这种形式靠拢：上传官方 README、API、源码和抓包/标准资料后，先生成“问题—方案—案例”的主线，再生成协议时序、消息字段和帧格式的可交互实验；每个层级都要允许暂停、追问和回到上层，而不是只输出一张静态协议图。

### 实际试用观察

- 已向 OpenMAIC 提交 IoT Connect 智能灯课程生成请求。
- 第 1 页成功生成，标题为“一盏智能灯，如何从出厂走到「可控」”，用五个瞬间组织主线：出厂、靠近、配网、上云、控制。
- 生成页首先提出三个问题：“灯还没有 IP，手机凭什么能控它”“SPEKE 为什么必须排在配网之前”“注册和登录为什么是两件事”，这与本项目的理解优先顺序高度一致。
- 页面具备播放、暂停、上一/下一场景、自动播放、白板和课堂角色等交互。
- 试用额度在第 1 页后用完；未登录情况下无法继续生成完整课程，因此暂不把这一页视为完整技术结论。
- 自动检索来源包含 GitHub、GitCode、论坛和 Gitee 线索。后续如果继续使用，必须把用户指定的两个 Gitee 地址作为显式输入，并对每个事实保留来源标注。

### 参考来源

- [清华大学：“人机对决”之后](https://www.tsinghua.edu.cn/info/1182/126428.htm)：介绍学科知识引擎、超越课堂、知识图谱、学习方案和测试题。
- [清华大学：清华这些 AI 课免费开放](https://www.tsinghua.edu.cn/info/1182/118190.htm)：介绍 MAIC 的课程资料解析、智能体课堂、答疑和生成式辅助备课。
- [OpenMAIC 官方介绍](https://openmaic.io/zh)：介绍上传文档生成互动课程、AI 教师/同学、互动实验和课程导出。
