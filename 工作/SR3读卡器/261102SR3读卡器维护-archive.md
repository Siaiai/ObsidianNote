# 261102 SR3读卡器维护 - 归档

> 归档时间：2026-12-07；源规划：[[261102SR3读卡器维护]]。
> 2026-12-14：源规划已按 splan v2.2 重构（104 行），工作记录/关键决策迁至 [[261102SR3读卡器维护-worklog]]；下文 `§x.y` 均指重构前结构。
> 本文只保留 R1 / R2 / R3 的结论、审查问题和历史方案摘要；当前基线、契约、机制与未修风险以源规划为准。

## R1 深度审查与 260804 同步（2026-11-02）

**目标**：确认 SR3 是否存在错误卡号、错误上报、漏报/误报、升级异常；并把 `260804SR3框架整理.md` 从 RD0311 同步到 RD0312。

**结论**：

- 正常解码路径未发现确定性错误卡号；`verify_frame` 校验停止位、9 位帧头、10 行偶、4 列偶，投票 3 帧 2/3。
- 错误上报/漏报仍存在：P0 升级入口、P0 上位机明文、P1 桌面波特率、协议重同步、上位机超时挂起。
- 升级异常仍存在：P0 两项可使升级无法开始或写入错误固件；P1 还有第 42 包越界、写失败仍判成功、源码 HEAD CRC 不一致。
- 审查共 20 项：P0 2 项、P1 8 项、P2 10 项。

### 问题清单

| ID | 级别 | 位置 | 问题 |
|---|---|---|---|
| P0-1 | P0 | `reader_app.c:285-289` | `10 A0 05` 未写 `update_flag=0x00`；bootloader 仅 `0xFF` 跳 app，升级入口失效 |
| P0-2 | P0 | `FirmwareUpdater.cpp:50-70,232-248` | 上位机发送明文 bin；bootloader 逐包 XOR 解密，写入垃圾固件 |
| P1-1 | P1 | `reader_app.c:99-108` / `bsp_config.h:46-47` / bootloader `Usart.c:19` | 桌面 9600 与 bootloader 19200 冲突，升级握手失败 |
| P1-2 | P1 | `RemoteUpdate.h:10` / `RemoteUpdate.c:154,176,210` | `GetPackFlag[42]` 下标 1..42 越界，第 42 包写相邻数组 |
| P1-3 | P1 | `RemoteUpdate.c:162-166` | 写 Flash 失败仍回 OK、置完成标志，可能跳 app |
| P1-4 | P1 | `protocol.c:100-117,134-149` | 未知/截断帧无超时重同步，可能误执行后续字节 |
| P1-5 | P1 | `protocol.c:169-183,58-83` | TX FIFO 满静默丢帧；1ms 间隔不可实现 |
| P1-6 | P1 | `em4095.c:116-124,159-165` | 全零卡号被当无卡哨兵，可能重复 CardIn/上报（RD0313 已修） |
| P1-7 | P1 | `FirmwareUpdater.cpp:311-314,360-389` | 任意有效 0x55 帧停超时；包号不匹配不重启超时 |
| P1-8 | P1 | `FirmwareUpdater.cpp:144` | 工作区 CRC `^0xFFFF`，HEAD 为 `return crc`；干净重建 CRC 不匹配 |
| P2-1 | P2 | `reader_app.c:75-80,173-176,190-193` | Flash 写失败被忽略；只在擦写前喂狗 |
| P2-2 | P2 | `reader_app.c:126-151,159-177` | `flash_update` 不复检已有字段，损坏值会写回 |
| P2-3 | P2 | `reader_app.c:481-499` | 桌面检测每次启动写 Flash，增加磨损/掉电风险 |
| P2-4 | P2 | `reader_app.c:331-334,347-353` | 离卡清 pending；切模式不清 pending，切回可能补发旧卡 |
| P2-5 | P2 | `em4095.c:516-522` | 未确认事件每 400ms 重复发 |
| P2-6 | P2 | `em4095.c:37` / `bsp_config.h:48-49` / `protocol.h:71-72` | 多级 FIFO 静默丢弃 |
| P2-7 | P2 | `bsp_uart.c:90-99` / `spsc_fifo.h:190-192` | 波特率切换 TX FIFO flush 并发风险 |
| P2-8 | P2 | `ReaderUpdater.cpp:368-374,271-327` | 升级中测试控件未禁用；每次发送重开串口；`kCmds.dataLen` 未用 |
| P2-9 | P2 | `RemoteUpdate.c:52-57` / bootloader `main.c:73-75` | `rUpdated` 掉电停在 bootloader；bootloader 无看门狗 |
| P2-10 | P2 | `bsp_gtim.c:170-174` | 注释 16383 tick≈10.9ms，实际钳位 0x7FFE≈21.8ms |

### 260804 同步要点

- Flash 参数实际 `sizeof(FlashData_t)=15B`（packed），不是 16B；字段为 packed_num 2 + target/sector/update_flag/update_res 各 1 + magic 2 + mode/bcc 各 1 + card/nocard 各 2 + vote 1。
- IAP 入口 RD0312 实际未清 `update_flag`：仅停 IWDG + `NVIC_SystemReset()`，标志保持 `0xFF`，bootloader 直接跳 app。
- 上位机不加密；必须使用“每 256B 重置 key”的加密 bin 才能升级。
- bootloader 固定 19200；桌面 app 9600 时无法同一波特率升级。
- 0x55 帧：Len 小端；控制器→设备 PackNo/CRC 小端；设备→控制器数据 ACK PackNo 大端、启动 ACK PackNo 小端、CRC 大端；App 升级结果 PackNo=`0313`、CRC 大端。
- `PACK_MAX=42`；当前 37 包不触发第 42 包越界。
- 桌面离卡 500ms；投票超时 400ms；分类阈值 50/150/165/275%；坏宽预算 0。
- 进站上报固定卡号 `00 00 00 00 55`；特殊卡号 `00 00 00 00 5A` 黄灯；四种模式无卡均红常亮。
- `test_protocol.py` 仍按 RD3.11 / 2 字节间隔，未同步 RD0312 的 6 字节版本。

## R2 下游查询统计脚本（2026-11-02）

**目标**：300ms 发 `10 FF 75`，统计卡号/Fail，每分钟输出，Ctrl+C 输出最终统计，日志落 `hangertest`。

- 文件：`..\Reader\hangertest\test_store_query.py`；默认 `COM14` @ `19200-8-N-1`。
- 查询 `10 FF 75`；解析 `10 FF 05`、`10 FF 06`、`10 FF 04 "Fail"`；按 `0x10` 重同步。
- 统计查询数、响应数、卡号帧、Fail、超时、唯一卡号、每卡次数、新卡事件、读卡率。
- 自测：`--selftest` 喂合成帧；`py_compile` 通过；用户 COM14 真机实测通过。
- 已知限制：逐帧日志约 0.8MB/45min，长时间运行需清理或关闭逐帧输出。

## R3 RD0313 文档同步（2026-11-25）

**目标**：把 2026-11-23 的 RD0313 代码演进纳入基线、契约、机制与审查状态，不改代码。

- 依据：`36f0f76..768e92d`（17 提交）、`reader_app.c/h`、`reader_cmd.c`、`protocol.c/h`、`em4095.c`、`bsp_config.h`、bootloader、ReaderUpdater 工作区 diff、构建日志。
- 结果：基线/契约/机制/审查状态更新；`plan_lint.ps1 -Strict` → 0 error / 1 warn（行数）。
- RD0313 已修 4 项、部分修 4 项、工作区已修未提交 1 项、未修 11 项。

### RD0313 修复状态

- 已修：P1-6 全零卡号、P2-3 桌面检测、P2-5 未确认重复、P2-10 GTIM 注释。
- 部分修：P1-5 TX 丢帧、P2-2 参数复检、P2-7 波特率 flush、P2-8 上位机。
- 工作区已修未提交：P1-8 CRC（`^0xFFFF`）。
- 未修：P0-1、P0-2、P1-1、P1-2、P1-3、P1-4、P1-7、P2-1、P2-4、P2-6、P2-9。

## 历史方案索引

- R1：`§3.4` 审查范围、检查项、输出/验收；`§8.3` 260804 差异清单。
- R2：`§3.5` 串口、协议、统计、输出、自测、验收。
- R3：`§3.6` 来源、范围、不做什么。
- 已交付任务：T1-1、T1-2、T2-1、T3-1；验证记录见源规划 §5。
