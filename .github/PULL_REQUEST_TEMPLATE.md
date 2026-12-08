<!-- SPDX-FileCopyrightText: 2026 ybblab -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

## 改动内容 / What changed

<!-- 简要说明改了什么、为什么改。 -->

## 验证方式 / How it was verified

<!-- 说明你跑了什么、在哪台设备上看到什么。A build that passes is not proof a feature works. -->

- 手机（机型与 Android 版本）/ Phone (model and Android version):
- 控制端 / Controller:
- 网络 / Network:
- 运行的命令 / Commands run:

## 核对 / Checklist

- [ ] 面向用户的文本已本地化（`values/` 英文、`values-zh/` 中文，网页英中并列）
- [ ] 没有针对特定机型、厂商或包名的写死逻辑
- [ ] 没有保留旧代码路径，旧实现已替换并更新调用方与测试
- [ ] 新依赖已说明理由、许可兼容并登记到 `NOTICE`
- [ ] 改动引擎的 AIDL 或命令协议时，已同时提升 `EngineMain` 与 `EngineBridge` 的 `PROTOCOL_VERSION`
