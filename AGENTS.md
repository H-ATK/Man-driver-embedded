# AGENTS.md — Man-driver-embedded（嵌入式驱动库）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- 嵌入式专用驱动（MCU/SBC 专用、Flash/显示/片上外设变体等；BSP 仍在板级项目）；四驱动库之一。
- **阶段**：**post-Gate-E**；Gate-E 前只文档/契约，不写实现；当前只有 README/规划。

## 硬规则
1. `kind=driver`，`supported_modes` 仅 embedded；只由 driver 模式开发/构建/测试；无 UI；BSP/板级不混入驱动 core。
2. 四仓：core（依赖）、common、iso、embedded（本仓）；不复制/不混放；BSP 不进库；不做服务器完整栈；不新增语言特性。
3. 安全：Volatile/Mmio/Cap/unsafe 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；未经声明 Pure 接口不得进本仓；BSP/启动/时钟/板级初始化留板级项目。
4. 发布：D98 `.manpkg`（driver；静态链接固件；不是 `.so`/文件夹；Releases/registry）；D99 全量验证（嵌入禁宿主/系统 API）；D95 的 probe/烧录算法/BSP 对接后续评估，不写 UI；当前无实现/包。
5. 规划：`docs/驱动库-开发规划清单.md`；GitHub `H-ATK/Man-driver-embedded`；只写本仓；Android 相关设计已删除。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。

