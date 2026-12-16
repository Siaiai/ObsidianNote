# T12-6 合并最新 develop 冲突取舍（2026-12-15）

> 关联规划：[[261118全封闭轨道维护]] §1 T12-6；工作记录：[[261118全封闭轨道维护-worklog]]。  
> 现场：`D:\S3\Project\S3_Controller.worktrees\全封闭develop`，ours=`全封闭轨道/v3/develop@1a3b937`，theirs=`origin/develop@f29a14d`（`MERGE_HEAD`），双历史合并进行中、未提交。  
> 口径：本文件只记用户决定，规划 AI 不改代码、不碰 index；决定由执行方之后按授权处理。当前合并现场保留，未解冲突、未 abort、未编译。第 5 处的完整广播需求与 T12-7 口径另见 [[261216全封闭端口广播参数类型]]；第 6 处派生的 RAM 工作模式改造口径另见 [[261216全封闭算法内存参数与水平仓解耦]]。合并后审查发现的额外问题与 hotfix 归属另见 [[261216合并后全封闭hotfix与审查处置]]，不回写本台账的 11 处冲突取舍。

## 进度

- 共 **7 个文件、11 处**内容冲突（另有 13 个文件自动合并已暂存）。
- **已定 11／11**；**待定 0／11**；11 处取舍口径全部齐备，尚未授权执行，合并现场保持不动。
- 用户 2026-12-15 23:20 定第 1 处、23:33 定第 2 处、23:34 定第 3 处、23:37 定第 4 处；2026-12-16 08:35 确认第 5 处选 A；2026-12-16 09:25 确认第 6 处：算法改为纯 RAM 站参数，恢复水平仓 `WH_En` 与 Flash 的独立口径；2026-12-16 09:46 确认第 7 处选 C：出站读卡按站型分路保留两边的有效逻辑；2026-12-16 09:57 确认第 8 处选 A：节点映射辅助函数整段按 `develop`，全封闭不另写一套；2026-12-16 10:09 确认第 9 处：业务规则按 `develop`，提升电机发送统一走全封闭队列并保留回调，不引入 `StatMotor` 轮询引擎；2026-12-16 10:11 确认第 10 处：水平仓节点选路、默认节点、在线检查与离线提示按 `develop`，CAN 发送统一走全封闭队列并保留回调；2026-12-16 10:17 确认第 11 处：保留全封闭队列全部实现，只引入 `develop` 的 `sUpdate` 提前返回升级门禁。10:57 用户另定：先完成合并，再做只进入全封闭分支、不回 `develop` 的 hotfix；审查对第 11 处补充的升级隔离风险列为待讨论，是否调整实现以之后的明确决定为准，见 [[261216合并后全封闭hotfix与审查处置]]。

## 已决定

### 1. `APP/FaultDetect.h` — 出站电机故障枚举名

- **用户决定（2026-12-15 23:20）：统一叫 `dPowerOut`。**
- 全封闭侧原用 `dOutMtrDrv`，develop 侧新节点映射用 `dPowerOut`；两者是同一个枚举槽，不是两种故障。
- 落实口径：统一保留 `dPowerOut`；执行时全封闭侧引用随名字同步（规划只读盘点旧名 5 处在 `APP/FullyEnclosed.c:161、949、967、1187、1189`，具体由执行方核对）。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**。

### 2. `APP/command.h` — `COMMAND` 位域末尾新增位

- **用户决定（2026-12-15 23:33）：选 A——三个位都保留，全封闭侧的位在前。**
- 定案顺序（接在两边的 `AvoidPDReportFull`、`AvoidPDReportUnFull` 之后）：`AvoidPDEmpty:1` → `GetVerApply:1` → `GetVerResult:1`。
- 含义：全封闭侧 `AvoidPDEmpty` 空推杆上报重发状态保留原位；develop 侧版本号查询申请／完成两位接在后面，功能不丢。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**。

### 3. `APP/UDP_Comu.c` — 版本标识

- **用户决定（2026-12-15 23:34）：选 A——保留 `V3.3.05.a`。**
- 口径：合并后固件沿用全封闭侧现有版本号 `V3.3.05.a`；develop 带来的标准版更新不体现在版本字符串上，不采用 `V3.0.08.4`，也不另升新号。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**。

### 4. `APP/main.c` — 主循环入口

- **用户决定（2026-12-15 23:37）：选 A——两个都无条件执行，`LineFunction()` 在前、`FE_PROCESS()` 在后。**
- 合并口径：在 `if/else` 结束后依次调用 `LineFunction();`、`FE_PROCESS();`，再接公共的 `Panel_Comu()` 等；不保留原来 `else` 分支里已被 develop 删除的那次 `LineFunction()`。
- 原因：两个函数各管一摊、互不调用。只留 `FE_PROCESS()` 会丢线控（含 CAN 电机逻辑），只留 `LineFunction()` 会丢全封闭进站／出站／避让上报等流程；顺序上符合 develop 把线控独立到外面的方向，也保留全封闭流程。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**。

### 5. `APP/UDP_Comu.c` — `CMD_PORT_BROADCAST` 端口广播

- **用户决定（2026-12-16 08:35）：选 A——采用 `develop` 带参数类型的广播逻辑。**
- 口径：合并后全封闭控制器作为其他板接收广播时，保留 `develop` 的参数类型语义：`UDP_Line->Len >= 12` 且末字节为 `1` 时，对本机 `sNUM` 所有面执行广播写入；否则（类型 `2/3` 或旧协议无类型字节）只配置命中的对应面。外层站号范围、`n = UDP_Line->Data[2]`、对象 ID、数据指针与功能类型仍按 `Broadcast_WriteData(n, ObjID, &UDP_Line->Data[8], UDP_Line->Data[6])` 组合，不能只取冲突块而丢掉外层定位。
- 关联决定：用户同日确认广播需求六项全覆盖；合并后的通用三项由自动合入的 `develop` 逻辑提供，全封闭三项另立 T12-7 补本机执行与递归保护。T12-7 排在 T12-6 完成后独立实施，需求与验收见 [[261216全封闭端口广播参数类型]]。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码**；本条口径已定，第 6 处另行定案后仍有第 7–11 处待定，合并现场保持不动。

### 6. `APP/Panel.c` — 水平仓使能保存／算法工作模式与水平仓解耦

- **用户决定（2026-12-16 09:25）**：「所以这个点就这么定」。确认按规划提出的方案定案：算法不再借用 `exFunction_En` 工作模式，也不占用水平仓的 `WH_En`／Flash 地址；算法是每个站 RAM 中的运行参数，每次上位机初始化下发；水平仓使能恢复 `develop` 的独立持久化口径。
- **两条独立状态**：
  - 算法：`StatParam[stat]` 新增纯 RAM 字段（规划口径名 `RunAlgorithm`，类型和枚举名执行时可按仓库习惯落地），只区分标准算法／全封闭算法；不写 Flash、不从 Flash 恢复。默认标准算法，只有本次有效初始化参数明确下发全封闭值时才置全封闭。
  - 水平仓：恢复 `develop` 的 `StatParam[stat].WH_En`（0／1），由 `WAREHOUSE_EN_ADDR` 持久化；`Panel.c` 采用 `develop` 的旧值检查、变化才写、同步 `WH_En`、关闭时关阀／停水平仓电机的逻辑。`WH_En` 只表示水平仓使能，不再代表工作模式，也不得写算法字段。
- **组合规则（写全四格）**：

  | 算法（RAM） | `WH_En` | 运行口径 |
  |---|---|---|
  | 标准 | 0 | 普通标准线逻辑 |
  | 标准 | 1 | 标准算法下的水平仓业务；进站阀／水平仓电机检查、水平仓进站分支、水平仓 CAN 配置及状态上报恢复 `develop` 口径 |
  | 全封闭 | 0 | 全封闭线逻辑 |
  | 全封闭 | 1 | 仍是全封闭优先；`WH_En` 不把算法切成水平仓，不进入标准／水平仓进站分支；全封闭启用期间不提供水平仓使能写入 |

- **初始化与旧数据兼容**：
  - `StatParamInit`：恢复 `develop` 读 `WAREHOUSE_EN_ADDR` 恢复 `WH_En`（仅 0／1，其他值按不使能）；算法默认标准，不读 Flash。复位后到上位机初始化前为「标准算法」，运行中再次初始化重新按本次参数确定，不继承上次算法。
  - `Work_Parameter_Init(stat)`：收到上位机初始化并满足原长度门槛后，每次先把本站算法置标准；本次是有效完整帧且原用于切换的 `0x01` 字节明确表示全封闭时才置全封闭。短帧／无效值回落标准，不保留旧值。协议不新增字节；删除该函数中算法写 Flash 及回读逻辑。上位机不需要改，但每次初始化必须按原协议下发算法值。
  - 旧 Flash 不迁移、不擦除：旧 `0`／`1` 自然还原为 `WH_En=0`／`1`；显式写入的旧 `2`（全封闭）不属于 `WH_En` 合法值，恢复时按不使能处理，不误开水平仓；新算法不读取该旧值。
- **涉及代码范围**：删除旧工作模式语义与 `exFunction_En` 字段（含 `wmStandard`／`wmHorizWareHouse`／`wmFullyEnclosed` 的混用），全仓逐处迁移。完整文件清单、逐处口径、验证矩阵见 [[261216全封闭算法内存参数与水平仓解耦]]。执行时以全仓搜索旧字段和 `WH_En` 为准，不能只改冲突块后留下双真相。
- **实施次序**：这次合并解第 6 处时先采用 `develop` 的 `WH_En` 写入口径，并按合并编译所需补回 `WH_En` 字段／恢复逻辑；合并提交只做机械整合，不在其中混入大范围行为重构。T12-6 干净完成后再作为独立任务 **T12-8** 做纯 RAM 算法与全仓迁移、回归、单独提交。T12-8 完成前，第 6 处只能算「口径已定、解耦未完成」。
- 执行状态：**仅记录决定，尚未派发 T12-8／尚未修改代码**；T12-6 仍有第 7–11 处待定，合并现场保持不动。

### 7. `APP/RFIDReader.c` — 出站读卡识别与申请时机

- **用户决定（2026-12-16 09:46）：选 C——全封闭保留原逻辑，非全封闭站采用 `develop` 防晃后申请。**
- **冲突性质**：双方不是同一功能的新旧写法。全封闭侧 `49c0cfe` 为读卡模式下的下放读卡器加了仅检测保护、立即申请和重发；develop 侧 `278ab52` 等修的是标准出站读卡在防晃期间提前申请、被无卡沿清掉应答后重复申请的问题。两套防晃实现不同，不能整段取一边。
- **分路边界**：保留全封闭侧自动合入的外层 `if (!out_detect_only)`，以及外层读卡解析和后续公共更新；只在冲突块内部按站型算法分流。`FE_OUT_READER_DETECT_ONLY` 为真时仍只检测，任何一边的申请逻辑都不执行。
- **全封闭算法（含已配置读卡器的全封闭站）：保留全封闭 HEAD 原逻辑。**
  - 新卡到来且 `BridgeOutReady == 0` 时，按原逻辑清 `BridgeOutAck`／`BridgeOutReady`、更新 `ID_Last`、清出站计时和防晃计时；仅 `OutReaderMode == 1` 时立即置 `OutRDResend = OUT_RD_SEND_CNT`，已登录且尚未挂起时置 `out_RFID_apply = 1`／`Command_Num++`，未登录仍走原 `Msg_NoLogin` 提示。
  - `OutRDResend` 用完、`OutReaderMode == 1` 且 `BridgeOutAck == 0` 时，按原逻辑再次置重发计数并申请；不增加 develop 的 `out_RFID_stable`／`BridgeOutReady` 门控。
  - 全封闭自己的 `FE_OutStation()` 防晃、等待 `BridgeOutAck`、开阀及结束清应答流程原样保留，不把标准防晃逻辑套到全封闭状态机上。
- **非全封闭站（标准站、标准算法下的水平仓站）：采用 `develop@f29a14d` 的防晃后申请逻辑。**
  - 新卡到来且 `BridgeOutReady == 0` 时照常清公共出站计时和应答；仅 `OutReaderMode == 1` 时清 `OutValve[j].AS_First = 0`（新卡重新防晃）、`OutRDResend = 0`、`out_RFID_stable = 0`，此时不立即申请。
  - 只有标准出站防晃结束、`out_RFID_stable == 1`，且 `OutRDResend == 0`、`OutReaderMode == 1`、`BridgeOutAck == 0`、`BridgeOutReady == 0` 时，才置重发计数并申请；首次／重发登录分支仍保持原逻辑。
  - 保留已自动合入的 `main.h` 中 `out_RFID_stable` 字段及 `APP/BusinessLogic.c` 非全封闭分支里的防晃置稳定、`BridgeOutAck`／`BridgeOutReady` 处理。该字段只服务标准出站防晃，不是算法字段。
- **不能整文件取 ours／theirs**：`develop` 在同文件自动合入的版本查询等非冲突更新必须保留；`develop` 的 `else if (out_RFID_stable == 1 ...)` 不可直接用于全封闭，因为全封闭被标准 `Func_OutStation()` 排除，`out_RFID_stable` 没有置 1 的路径，申请不会发出，而全封闭读卡出站还会等待应答。
- **与 T12-8 衔接**：合并阶段暂用现有站型判断区分全封闭算法（`exFunction_En == wmFullyEnclosed`）。T12-8 做纯 RAM 算法迁移时，必须把这里新加的分支一并改成读新算法字段，不能残留旧 `exFunction_En`；`FullyEnclosed.h` 的仅检测宏也随 T12-8 迁移。T12-8 规范已补记此联动。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码或 index**；合并现场保持不动。

### 8. `APP/LineControl.c` — 节点映射辅助函数

- **用户决定（2026-12-16 09:57）**：「这部分按照develop，全封闭不另写一套。」选 **A——整段采用 `develop` 的节点映射辅助函数，全封闭不另写平行实现。**
- **采用范围**：`APP/LineControl.c` 顶部冲突整段取 `develop@f29a14d` 新增的 5 个函数：`NodeIdToMotorType`、`NodeIdToFaultType`、`NodeIdToStatNo`、`NodeIdToMotorNo`、`NodeIdToMsgType`。全封闭侧不保留空实现、不新增同名兼容函数，也不在调用处再写一套全封闭专用映射。
- **节点口径随 `develop` 统一**：提升电机每站 2 个，`RAISE_MOTOR_NUM = 2`，默认节点为站 0 的 101、102 与站 1 的 103、104；水平仓 CAN 节点 111～114；动力出站节点 121、122。`NodeIdToStatNo`／`NodeIdToMotorNo` 优先按面板实际绑定的 `PinDisp` 反查站号／站内电机序号，未绑定时按上述 `develop` 区间推导。`RAISE_MOTOR_NUM` 与 `WH_MOTOR_NODE_NUM` 等宏、头文件声明均沿用已合并的 `develop` 口径，不再保留全封闭原单提升节点的默认兼容分支。
- **映射用途**：提升节点归 `mtRaise`／`dLiftBoxMtrDrv`／`Msg_RaiseMotorTimeOut`；水平仓库节点归 `mtHorizWarehouse`／`dBinMtrDrv`／`Msg_HorizMotorTimeOut`；动力出站节点归 `mtPowerOut`／`dPowerOut`／`Msg_PowerOutTimeOut`。动力出站故障名与第 1 处统一 `dPowerOut` 一致。第 8 处只确定这套公共映射，不代替后续第 9、10 处对提升电机、水平仓电机启动路径的取舍。
- **调用衔接**：自动合并已保留 `APP/FaultDetect.c` 用这些函数上报其它电机错误／离线，并按 `NodeIdToMotorType(i) == mtRaise` 更新 `StatParam[...].RaiseFaultFlag[NodeIdToMotorNo(i)]`；`LineControl.c` 自身 CAN 结果异常上报也使用 `NodeIdToStatNo`／`NodeIdToMsgType`。采用这 5 个函数后这些调用保留，不再为绕开映射去改回旧上报或删除调用。
- 执行状态：**仅记录决定，尚未派活／尚未修改代码或 index**；合并现场保持不动。

### 9. `APP/LineControl.c` — `mtRaise` 提升电机启动

- **用户决定（2026-12-16 10:09）**：「可以，按照第一条。」即采纳规划建议：**业务规则按 `develop`，发送统一走全封闭队列，保留 `Callback`。**
- **选节点规则采用 `develop`**：
  - `StatParam[StatNo].LiftMode == LiftChain`：读取 `RaiseMotor[StatNo][MotorNo].PinDisp`；落在 `[mtRaise, mtRaise + RAISE_MOTOR_NUM * sNUM)` 内则把该值作为 CAN 节点，超出该范围仍走 `RaiseMotor[StatNo][MotorNo].MOTOR_IO(s)`。
  - `StatParam[StatNo].LiftMode == LiftStd`：读取 `LiftArm[StatNo][MotorNo].PinDisp`；同样范围检查，命中则作为 CAN 节点，否则走 `LiftArm[StatNo][MotorNo].MOTOR_IO(s)`。
  - 其它 `LiftMode` 保持 `develop` 的 `if／else if` 行为，不进入上述两路。全封闭不再以 `RaiseMotor[][].PinID == 0` 加算术公式决定提升电机走 CAN 还是本地 IO。
- **在线检查与提示采用 `develop`**：命中有效 CAN 节点后检查 `NodeOnlineStat[nodeId]`；离线时只有启动命令 `s == 1` 调用一次 `PanelFaultTips("提升电机节点不在线:", nodeId, StatNo)`，不发送、不入队；`s == 0` 离线不提示也不发送。在线时保持原来的 `LineControl.CanTimeOut = SDO_OTTP` 和启动／停止值，但**不写** `StatMotor.SingleFlag`、`StatMotor.RunCmd`、`StatMotor.AllFlag`。
- **执行唯一走全封闭队列**：调用 `MotorCmdPush(mtRaise, StatNo, nodeId, s, Callback)`；节点编号用上面选出的真实 `nodeId`，`Callback` 原样保留。队列继续负责发送、重试、`R_SUCCESS`／`R_TIMEOUT`／发送失败／处理时发现离线等回调；本地 `MOTOR_IO` 分支保持原调用。`CanMotorRun()` 保留全封闭队列引擎，不引入 `develop` 的 `StatMotor` 轮询引擎（升级保护的取舍归第 11 处另议）。
- **收掉重复入口**：无回调的 `StatMotorInit()` 改为薄封装，转调 `StatMotorInitCallback(..., NULL)`；合并进来的两种调用形式必须共用这一条提升电机路由与队列路径，不能一个走新规则、一个继续走旧的 `PinID` 实现。该收口覆盖 `mtRaise`；`mtHorizWarehouse` 的规则仍待第 10 处决定。
- **边界**：本次只定 `mtRaise`。`mtPowerOut`、水平仓分支、`CanMotorRun()` 升级保护和整个队列引擎的去留均不在第 9 处扩大决定。执行尚未授权，源码、index、编译状态均未改变。

### 10. `APP/LineControl.c` — `mtHorizWarehouse` 水平仓电机启动

- **用户决定（2026-12-16 10:11）**：「可以啊。」确认采纳建议：**节点选路与在线规则完全采用 `develop`，CAN 发送统一走全封闭队列并保留 `Callback`。**
- **节点优先级采用 `develop`**：
  - `StorageMotorCtr[StatNo].PinDisp` 落在 `[mtHorizWarehouse, mtHorizWarehouse + WH_MOTOR_NODE_NUM)`（即 111～114）时优先取该 `PinDisp` 作为 CAN 节点。
  - 否则若 `StorageMotorCtr[StatNo].PinID == 0`，默认 CAN 节点为 `StatNo + mtHorizWarehouse`（111 + 站号）。
  - 否则（配置了输出口且没有有效 `PinDisp`）`nodeId = 0`，调用 `StorageMotorCtr[StatNo].OUT_IO(s)`，走本地 DC 输出。
  - 全封闭旧版只看 `PinID == 0` 决定 CAN／IO 的规则不再保留；绑定范围和默认节点使用第 8 处已统一的 `WH_MOTOR_NODE_NUM = 4`、水平仓节点 111～114。
- **在线检查与提示采用 `develop`**：`nodeId != 0` 时检查 `NodeOnlineStat[nodeId]`；离线时仅启动命令 `s == 1` 提示一次 `PanelFaultTips("水平仓电机节点不在线:", nodeId, StatNo)`，不发送、不入队；`s == 0` 离线不提示也不发送。在线时保持 `LineControl.CanTimeOut = SDO_OTTP`，但**不写** `StatMotor.SingleFlag`、`StatMotor.RunCmd`、`StatMotor.AllFlag`。
- **执行唯一走全封闭队列**：CAN 路径在线时调用 `MotorCmdPush(mtHorizWarehouse, StatNo, nodeId, s, Callback)`，使用选出的真实 `nodeId` 并原样保留 `Callback`；重试、发送成功／失败／超时及处理时离线的回调继续由全封闭队列负责。`nodeId == 0` 的本地输出分支保留 `StorageMotorCtr[StatNo].OUT_IO(s)`。不引入 `develop` 的轮询引擎。
- **入口已统一**：沿用第 9 处的收口，无回调的 `StatMotorInit()` 转调 `StatMotorInitCallback(..., NULL)`；本处只改共同实现，普通调用、带回调调用以及面板下发的水平仓启动／停止均走同一规则，不保留旧的第二份 `PinID` 分支。
- **边界**：本次只定 `mtHorizWarehouse`。`mtPowerOut` 的原有队列及回调路径不在本次改动范围；`CanMotorRun()` 升级保护归第 11 处另议。仅记录决定，尚未派活、未改源码或 index、未编译，合并现场保持不动。

### 11. `APP/LineControl.c` — `CanMotorRun()` 升级期间保护

- **用户决定（2026-12-16 10:17）**：「可以。」确认采纳建议：**保留全封闭环形命令队列、重试和 `Callback` 的全部实现，只在函数入口加入 `develop` 的 `sUpdate` 升级门禁。**
- **原因**：按已定第 4 处，最终主循环同时调用 `LineFunction()`、`FE_PROCESS()`；`LineFunction()` 入口每次调用 `CanMotorRun()`。`sUpdate` 期间 `RemoteUpdate()` 独占 `CanComu`／`CO->SDOclient` 推送固件，而全封闭队列在 `CanMotorRun()` 内直接调用 `CAN_Write_SDO()`，不经过已带保护的 `CAN_Comu()`；不加门禁会抢占升级块传输。只取 `develop` 的队列函数或轮询引擎会丢失全封闭 `Callback`，不可取。
- **实现口径**：保留原有 `M_SubID`、`M_DicNo`、`Ret` 等局部声明；在声明后、第 1 步取命令／`MotorCmdPop()` 之前判断 `if (UpdStat->WorkState == sUpdate) return;`。其余队列体、`CAN_Write_SDO()`、`RESEND_CNT` 重试和回调保持不变；不搬入 `develop` 轮询引擎专用的 `i`、`flag` 或 `StatMotor` 标志逻辑。`UpdStat` 为已存在的公共状态。
- **门禁语义**：`sUpdate` 期间不取新命令、不发送、不增加重试次数、不回调成功／失败／超时；未取出的命令留在队列，已取出的保持 `isProcessingCmd`，升级结束、WorkState 离开 `sUpdate` 后继续处理。启动和停止命令都延后，既不清队列也不丢命令；升级前已取出的停止命令也不会在升级期间发送。本次不新增停止旁路、强制清队或中途失败回调；若另要停止指令绕过 SDO 独占，应另立安全设计，不进本次合并。
- **边界**：只加 `sUpdate` 门禁，不改升级引擎或 `RemoteUpdate()`，不扩展为其它工作状态的处理。仅记录决定，尚未派活、未改源码或 index、未编译；11 处均已定，执行仍须用户另行明确授权。

## 待讨论

（无。11 处取舍均已决定；等用户另行授权执行。）

## 更新规则

- 每处定案后：从「待讨论」移到「已决定」，写明日期、用户原话或明确口径、已知实现范围。
- 未定的保持原样，不替用户默认选 ours／theirs／union。
- 决定齐备或用户授权部分执行后，再由执行子代理改代码、编译回报；规划只做验证和文档回写。
