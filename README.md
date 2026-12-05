# ousif-cli

> OUSIF CLI：设备接入、协议验证与一致性自检命令行工具。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/ousif
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 开发者工具 / CLI |
| 责任 SIG | Adapter SIG / Docs SIG |
| 许可 | Apache-2.0 |
| 成熟度 | 参考 CLI 可运行；与站点工具包并行演进 |

## 与站点工具的对应

GitHub Releases 提供「接入工具包下载」（ousif-cli）：https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip ，内含设备代理、三个可运行桥（HTTP JSON / MQTT 5 / Modbus TCP 只读）、SQLite 收发账本与接入说明。设备代理启动方式：

```bash
node --env-file=.env.protocol scripts/http-json-bridge.mjs
# 或
node --env-file=.env.protocol scripts/mqtt-bridge.mjs
# Modbus 只读
node --env-file=.env.protocol scripts/modbus-tcp-bridge.mjs
```

设备令牌仅在创建时展示一次；通过请求头传递，不放入 URL。命令两阶段回执必须区分受理与完成。

## 本地自检

```bash
cd ousif-connector-core/phase1
python conformance.py
python cli.py run
```

## 协议口径（V1.0 草案）

功能簇由命令、属性、事件三要素组成；能力 Level 1–3、数据保护 L0–L3 与一致性认证 L1–L4 分别声明。南向目标 Topic 为 `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`；18 位编码（2+4+12）是待标准会议共识的内部互联标识，厂商 SN 与法定识别码作为受控别名／引用。详见 `ousif-protocol-spec`。

## 参与共建

CLA/DCO 双轨；共建任务见 https://152.136.39.242/ousif/#adapters 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Scope:** OUSIF CLI: device onboarding, protocol validation and conformance self-check command-line tooling.

**Adapter kit:** GitHub Releases provides [ousif-adapter-kit-v0.6.0](https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip) with a device agent, three runnable bridges (HTTP JSON, MQTT 5, read-only Modbus TCP), a SQLite send/receive ledger and onboarding instructions.
**Run bridges:** `node --env-file=.env.protocol scripts/http-json-bridge.mjs`, `scripts/mqtt-bridge.mjs`, or `scripts/modbus-tcp-bridge.mjs`. Device tokens are shown once, passed in headers (never in URLs), and two-phase receipts must distinguish acceptance from completion.
**Local self-check:** `cd ousif-connector-core/phase1 && python conformance.py && python cli.py run`.
**Protocol baseline (revised blueprint):** capability clusters comprise commands, attributes and events; capability Level 1–3, data-protection L0–L3 and conformance-certification L1–L4 are declared separately. The target southbound topic is `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`. The 18-character code (2+4+12) is a candidate internal interconnection identifier subject to standards-meeting consensus; vendor serial numbers and statutory identifiers remain controlled aliases or references. See `ousif-protocol-spec`.
**Contribution tasks:** [site adapter board](https://152.136.39.242/ousif/#adapters).

**Contributing:** Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md) and [ousif-docs/COMMUNITY.md](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY.md). Please label evidence as *implemented*, *simulated*, *pending integration* or *planned*; never present plans or simulations as certified results.

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).
