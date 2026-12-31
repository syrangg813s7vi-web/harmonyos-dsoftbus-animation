# OpenMAIC 本地部署记录

## 当前状态

- 官方仓库已克隆到本项目的 `openmaic-local/` 目录。
- 依赖安装完成，使用 Node.js 24.20.0 和 pnpm 9.15.4。
- 本地 Web 工作台已启动并验证：`http://127.0.0.1:3000/`。
- Runtime 和本地数据库由 `pnpm dev` 自动启动。
- CodexLB API key 由 fnox 加密保存，启动时临时注入；远端连通性已验证。

## 启动

在 `openmaic-local/` 目录执行：

```bash
PATH=/opt/homebrew/opt/node@24/bin:$PATH pnpm dev:fnox
```

然后打开：

```text
http://127.0.0.1:3000/
```

## 配置模型

不要把密钥提交到 Git。当前 `openmaic.yml` 使用 `CODEXLB_COMMON_API_KEY`，由 fnox 在进程启动时注入；密钥明文不会写入项目文件。

通用地，任何程序都可以使用 fnox 临时获得这些环境变量：

```bash
fnox exec -- <program> <arguments>
```

例如：

```bash
fnox exec -- pnpm dev
fnox exec -- curl https://console.foxtiny.com/v1/models
```

`fnox` 的加密配置位于用户配置目录，不要把解密身份文件或明文导出结果提交到 Git。

官方模板：

```bash
cp .env.example .env.local
cp openmaic.example.yml openmaic.yml
```

也可以使用本地 Ollama；配置时使用 OpenAI-compatible 地址，例如 `http://127.0.0.1:11434/v1`，并把对应模型写入 `openmaic.yml`。

## 指定 IoT Connect 资料

生成课程时，应把以下两个地址作为主资料来源：

- https://gitee.com/ohos-oneconnect/specification
- https://gitee.com/openharmony-sig/communication_iot_connect

课程提示词中要要求：官方事实只来自这两个仓库；其他网页只能作为背景参考；协议字段必须标注“规范事实、源码事实或教学示意”。

## 停止与恢复

- 前台运行时按 `Ctrl-C` 停止 Web 服务和 Runtime。
- 本地数据库和数据目录由 OpenMAIC 自动保存，不要删除 `~/.openmaic/` 下的实例目录。
- 重新执行启动命令即可恢复同一个本地实例。

## 当前限制

- 已验证 fnox 提供的 key 可以访问 CodexLB，并返回 `gpt-6.2-sol` 等模型；尚未在本地完成一次新的完整课程生成。
- OpenMAIC 当前版本要求 Node.js 24+；本机原默认 Node 是 22，因此启动命令显式优先使用 Homebrew 的 Node 24。
