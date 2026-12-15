# T12-6 合并最新 develop 冲突取舍（2026-12-15）

> 关联规划：[[261118全封闭轨道维护]] §1 T12-6；工作记录：[[261118全封闭轨道维护-worklog]]。  
> 现场：`D:\S3\Project\S3_Controller.worktrees\全封闭develop`，ours=`全封闭轨道/v3/develop@1a3b937`，theirs=`origin/develop@f29a14d`（`MERGE_HEAD`），双历史合并进行中、未提交。  
> 口径：本文件只记用户决定，规划 AI 不改代码、不碰 index；决定由执行方之后按授权处理。当前合并现场保留，未解冲突、未 abort、未编译。

## 进度

- 共 **7 个文件、11 处**内容冲突（另有 13 个文件自动合并已暂存）。
- **已定 1／11**；**待定 10／11**。
- 用户 2026-12-15 23:20 定第 1 处；后续逐项讨论、逐项记在这里。

## 已决定

### 1. `APP/FaultDetect.h` — 出站电机故障枚举名

- **用户决定（2026-12-15 23:20）：统一叫 `dPowerOut`。**
- 全封闭侧原用 `dOutMtrDrv`，develop 侧新节点映射用 `dPowerOut`；两者是同一个枚举槽，不是两种故障。
- 落实口径：统一保留 `dPowerOut`；执行时全封闭侧引用随名字同步（规划只读盘点旧名 5 处在 `APP/FullyEnclosed.c:161、949、967、1187、1189`，具体由执行方核对）。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**。

## 待讨论

2. **`APP/command.h` — `COMMAND` 位域末尾新增位**：全封闭侧 `AvoidPDEmpty`（空推杆上报重发状态）；develop 侧 `GetVerApply`、`GetVerResult`（RFID 版本查询申请／完成）。待定保留哪些位、顺序。
3. **`APP/UDP_Comu.c` — 版本号**：全封闭侧 `V3.3.05.a`；develop 侧 `V3.0.08.4`。待定最终版本标识。
4. **`APP/main.c` — 主循环入口**：全封闭侧调 `FE_PROCESS()`；develop 侧调 `LineFunction()`（develop 调整调用时机，让 UDP 未通信时仍运行线控）。待定用哪个入口、如何兼容。
5. **`APP/UDP_Comu.c` — `CMD_PORT_BROADCAST` 端口广播**：全封闭侧按站号／范围只播单站；develop 侧末字节为参数类型，系统参数需循环广播全部站。待定协议口径取舍或融合。
6. **`APP/Panel.c` — 水平仓使能保存**：全封闭侧写完回读校验并同步 `exFunction_En`；develop 侧先读旧值、变了才写并同步 `WH_En`。待定写 Flash 条件与状态同步口径。
7. **`APP/RFIDReader.c` — 出站读卡识别**：全封闭侧走 `BridgeOutReady` 门控、申请重发；develop 侧走防晃稳定后再申请新卡出站。待定状态机取舍或融合。
8. **`APP/LineControl.c` — 节点映射辅助函数**：develop 侧新增 `NodeIdToMotorType` 等一组映射函数；全封闭侧该位置为空。待定是否引入并如何接入。
9. **`APP/LineControl.c` — `mtRaise` 提升电机启动**：全封闭侧原有 `PinID==0` 的 CAN 映射；develop 侧按 `LiftMode` 分提升链／提升箱，并做节点在线检查与离线提示。待定。
10. **`APP/LineControl.c` — `mtHorizWarehouse` 水平仓电机启动**：全封闭侧 `PinID==0` 就用默认 CAN 节点；develop 侧支持 `PinDisp` 绑定节点、范围检查、在线检查和离线提示。待定。
11. **`APP/LineControl.c` — `CanMotorRun()` 函数头**：全封闭侧重写命令队列及局部声明；develop 侧增加升级期间独占 SDO、`sUpdate` 时提前返回的保护。待定（升级保护是否保留及如何与全封闭队列逻辑合并）。

## 更新规则

- 每处定案后：从「待讨论」移到「已决定」，写明日期、用户原话或明确口径、已知实现范围。
- 未定的保持原样，不替用户默认选 ours／theirs／union。
- 决定齐备或用户授权部分执行后，再由执行子代理改代码、编译回报；规划只做验证和文档回写。
