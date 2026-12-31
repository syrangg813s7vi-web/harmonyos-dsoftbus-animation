# Progress log

## 2026-12-30
- 核对官方 DSoftBus 文档和源码目录结构。
- 完成动画信息架构：分层协议栈 + 五阶段时序 + 场景案例。
- 开始实现单文件可播放 HTML 动画。
- 已确认 GitHub CLI 登录，准备创建私有远程仓库并推送。
- 已创建并推送初版 GitHub 仓库；新增 TEAM.md，细化 planr、developer、reviewer 的职责、方法、交付物和质量门。
- reviewer 已完成三轮独立复核，三轮均判定当前动画不通过；结论已记录在 REVIEW.md。
- GitHub Pages 开启请求被拒：当前私有仓库不在账户方案支持范围内；需用户确认是否改为公开仓库。
- 用户已授权公开仓库；仓库已改为公开并开启 GitHub Pages：https://syrangg813s7vi-web.github.io/harmonyos-dsoftbus-animation/
- 按三轮 reviewer 的 P0 建议修改 index.html：首屏三问、控制面/数据面职责分区、建链后才出现业务数据、摄像头请求链路、链路变化边界。
- legacy Pages 构建失败；已改为 GitHub Actions 静态站点部署，等待 Actions 完成后验证页面。
- GitHub Actions Pages 部署成功，页面返回 HTTP 200。
- 修复最终 reviewer 指出的两点：链路变化显示旧通道失效/新通道重建动画；底层承载拆分为无线/近场、IP 网络层、TCP/UDP 传输协议。
- 用户要求改查开放原子基金会体系下的 Gitee 资料；已定位并浅克隆 `OpenHarmony-SIG/communication_iot_connect`，确认官方 docs 与 public headers。
- 已完成 README、API overview、公开 SDK/BLE/Wi‑Fi/device/event 头文件初读；关键结论写入 `findings.md`。
- 已进一步核对 BLE profile、SPEKE 会话、DCTS 示例、云端 FSM、CoAP/TLS 链路和注册/登录/控制/上报源码；确认现有材料需要把 `HTTPS/MQTT` 修正为源码有证据的 `TLS + CoAP over TCP v1`，并将 Combo 主线标为一种配置示例。
- 已找到 Gitee `ohos-oneconnect/specification` 的独立物模型技术规范，并核对统一互联接口规范中的系统角色、IF1~IF5、传输选择、加密/防重放、控制和上报接口；结论已写入 `findings.md`。
- 已按清华、北大、复旦、上海交通大学检索公开 GitHub 教学项目，并记录 star、fork、维护时间、课程结构和可借鉴的教学方法。
- 已把 reviewer 的职责扩展为：评价外部教学项目时区分受欢迎度、体系完整度、交互清晰度和主题相关性，不能只按 star 判断。
- 已核实清华 THU-MAIC/OpenMAIC：支持从主题或上传文档生成课程、互动实验、测验和项目式学习；同时区分了 OpenMAIC、学科知识引擎与“超越课堂”三个相关概念。
- 已实际试用 OpenMAIC：提交 IoT Connect 智能灯课程需求后，成功生成课堂角色和第 1 页；首屏采用“出厂→发现→配网→上云→控制”的五瞬间主线，并提供播放/暂停/下一场景/白板/课堂角色。试用额度在继续生成前用完，尚未完成整门课。
- 试用过程发现：OpenMAIC 自动检索了 GitHub、GitCode、论坛等混合来源；下一轮必须把 `https://gitee.com/ohos-oneconnect/specification` 和 `https://gitee.com/openharmony-sig/communication_iot_connect` 作为主输入，并把其他网页降为非权威背景资料。
- 已克隆官方 OpenMAIC 仓库到 `openmaic-local/`，使用 Node 24 完成依赖安装并启动本地 Web + Runtime；`http://127.0.0.1:3000/` 已通过浏览器验证。因没有配置模型 key，暂未进行本地完整课程生成。
- 曾误用 Bash 风格的间接变量展开检查 API key，zsh 报 `bad substitution`；已改用 zsh `${(P)name}`，没有输出任何密钥内容。
