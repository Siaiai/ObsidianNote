# 分拣操作面板 工作记录

> append-only：只追加，不改旧行；工作记录和关键决策都放这里，不设行数上限。
> 本文件初版于 2026-12-16 由规划 AI 从旧版 `260401S3分拣面板.md`（`plan-doc:v1`）整理而来；历史 T/R/C/D 编号只作追溯，不再新增。旧记录中的“验证”均为当时执行记录，规划 AI 未重跑构建或测试。

## 工作记录

- 2026-10-30 **T1-1｜照明键参数提示（后改查询键，见 C8）**：新增 `eKeyLight` / `KEY_Light`（F4）映射；模块页有备注时常驻弹窗、空备注 800ms toast、编辑态不弹、Cancel 关闭。结果：通过｜证据：GUI ctest 73/73、应用 3/3、panel_model 1/1、Keil/EIDE 0 error（当时为照明键）。
- 2026-11-24（归档补录） **V-1~V-3｜照明键真机验收**：常驻、长备注换行、空备注 toast、编辑态不弹、Cancel 关闭五项经用户确认；当时触发键为照明键，后由 C8 改为查询键。结果：通过｜证据：用户确认＋主机回归 GUI 73/73、panel_model 1/1、应用 3/3、双工程 Target_1 0 error。
- 2026-11-20 **T2-1｜协议与面板侧心跳同步**：结构化心跳解析（`magic`/`ver_len`/长度）、`debug_cache_update()`、停用 `0x0018`、双端 `panel_cmd.h` 心跳常量；断链保留缓存不清空。结果：通过｜证据：应用测试 3/3、`panel_cmd` IDENTICAL、Keil 全量重建 0 error（4 warning 在 vendor 与 `my_protocol`）。
- 2026-11-20 **T2-2｜控制器侧心跳回包与去兜底**：`cbHeartbeat` 回 `[0x01][ver_len][ver][active]`；删除 3s 兜底、`DEBUG_STATE_EVT` 广播与 5 个静态量；双端同步删 `0x0018`。结果：通过｜证据：`panel.c` 单文件编译 exit 0、面板应用测试 3/3（`panel_cmd` IDENTICAL，当时 11178B 一致）。
- 2026-11-20 **T2-5｜修复控制器构建失败**：真因为本机未跟踪 `.eide/eide.yml` 陈旧，仍列死文件 `oc_multibuffer.c`、漏登 `ao_alarmlight.c` / `card_reader.c`，6 处 undefined reference 引发 ld `dangerous relocation` 级联报错；源码零改动。结果：通过（仅本机生效）｜证据：`unify_builder -p builder.params.fixed --rebuild` exit 0、0 error、166C+1asm，产出 `Sorting_Controller.elf`（约 1.45MB）与 `.hex`。
- 2026-11-20 **T2-4｜同步 README/AGENTS 调试说明**：README 与 AGENTS 调试/架构段改为结构化心跳、删 `0x0018` 推送与 3s 兜底。结果：通过｜证据：当时 `Select-String` 搜 `DEBUG_STATE_EVT|0x0018|心跳丢失 3s` 为 0 命中（只代表当时；当前 README 现状段另有陈旧，见 2026-12-16 核对）。
- 2026-11-20 **T2-3｜处置 module_page 无关改动**：取消。用户确认 `reverse_mode=1U` 是本人有意改动，不还原；当时 GUI 三个用例的红为已知偏差，记 D5，后由 T8-1 对齐断言。
- 2026-11-20 **T2-6｜清理控制器死文件**：`git rm APP/src/oc_multibuffer.c` 与 `APP/inc/oc_multibuffer.h`；本地未跟踪 `.eide/eide.yml` 删死文件、补 `ao_alarmlight.c` / `card_reader.c`，改前备份 `eide.yml.t26.bak`。结果：通过｜证据：源码引用 0、`unify_builder` exit 0/0 error（elf 1,452,472B、FLASH 71.91% 不变）、`git status` 仅两条删除；VS Code 若持旧模型可能回写工程表。
- 2026-11-23 **T7-1｜JSON 拉取无进展自动关（R5←C9）**：`home_page.c` 进度状态机加 `HP_JSON_STALL_MS=10000U`、got/时间戳；弹窗显示后 got 连续 10s 不变且在线、未 ready、非 FAILED，则关弹窗并 toast「更新超时，稍后自动重试」，本轮不再弹；ready/失败/离线/total==0 复位。结果：通过｜证据：`panel_ui_json_progress` Passed、Keil 全量重建 0 Error；当时 GUI 76 项 72 绿，4 红为 reverse_mode 既有偏差。
- 2026-11-23 **T7-2｜编辑态吞调试键（R6←C10）**：`module_page.c` 新增 `any_editing()`，`on_page_debug` 在任一行编辑时返回 1，不切页、不弹窗、不丢输入；退出编辑恢复。结果：通过｜证据：`panel_ui_debug_toggle` Passed；临时去 guard 时 3 条断言失败；Keil 全量重建 0 Error。
- 2026-11-24（归档补录） **T4-1｜推送 GUI 27 个提交**：`origin/main` 由 `c9777a9` 前进到 `0f54241`。结果：通过｜证据：当时 `git branch -r --contains 0f54241` 见 `origin/main`。
- 2026-11-24（归档补录） **T4-2｜补全 submodule 声明**：面板补 `.gitmodules`（GUI/ZenButton），`my_protocol` 由裸目录转 submodule 并 `absorbgitdirs`；控制器补 `.gitmodules`；删除重复克隆的 `my_protocol` 工作副本。结果：通过｜证据：`git submodule status` 3 条无 fatal、`submodule update --init` exit 0。
- 2026-11-24（归档补录） **T4-4｜干净克隆验证与构建文档**：补 `git clone --recursive` 说明。结果：通过｜证据：临时目录递归克隆后三套测试 73/73＋1/1＋3/3、submodule 按 pin 检出，临时目录已清理（该次为早期 73 项基线）。
- 2026-11-24 **T4-5｜三个子库打 `v1.0.0` tag（R4←C13）**：GUI `3b95b18` / ZenButton `b6129bb` / my_protocol `8fa3cbf` 各打 annotated tag `v1.0.0` 并推 origin。结果：通过｜证据：`git ls-remote --tags origin` 三库均返回 `v1.0.0` 与对应提交、`describe --exact-match HEAD` = `v1.0.0`，工作树零改动。
- 2026-11-24（归档补录） **T4-3｜补验控制器构建**：控制器 `.gitmodules` 与 gitlink 已提交（`6f4da0e`，160000 @ `8fa3cbf`）。结果：通过｜证据：`unify_builder --rebuild` 0 error，两端 `my_protocol` HEAD 同为 `8fa3cbf`。
- 2026-11-23 **T3-1｜高级设置页与参数重置按钮（R3←C4）**：主页 5 行菜单＋`advanced_page`（1 行“重置控制器参数”＋OK/Cancel 确认）；面板 `App_PanelParamReset/Poll/GetResult` 复用 `Protocol_SendCmd` 在途槽，成功判 `[0xAA]`、失败解析 reason、离线直拒；双端加 `PANEL_CMD_PARAM_RESET 0x000C`；Keil/EIDE/CMake 登记。结果：通过（控制器侧待 T3-2/T3-3）｜证据：应用 3/3（`panel_cmd` IDENTICAL）、`panel_ui_advanced` 通过、当时 GUI 74 项除 4 个 reverse_mode 偏差外全绿、Keil 全量 0 error。
- 2026-11-24（归档补录） **T3-2｜控制器参数重置回调桩**：`panel.c` 新增 `cbParamReset` 并在 `panelLinkInit` 注册：空载荷回 `[0x00][0]「未实现」`、非空回「数据长度错误」，真实恢复/落盘留 TODO。结果：通过（后被 T3-3 取代）｜证据：EIDE 重建 exit 0/0 error、`nm` 见 `cbParamReset`、双端头 SHA 未变。
- 2026-11-23 **T1-2｜查询键替代照明键显示参数描述（R1←C8）**：GUI 新增 `eKeyQuery`（枚举尾追加）与模拟器 F5；`app_key.c` 加 `{KEY_Query, eKeyQuery}`，照明键映射保留不响应；模块页页级事件改挂查询键，`light_hint` 场景改键并加“照明键不弹”断言。结果：通过｜证据：GUI 构建通过、`panel_ui_light_hint` Passed（当时 70/74，4 红为 reverse_mode 偏差）、Keil 全量重建 0 Error；当时 README 仍有 3 处 `F4=照明键` 待同步。
- 2026-11-23 **T5-1｜JSON 拉取进度弹窗（R5）**：`home_page.c` 非阻塞状态机，`total>0` 且未 ready 时 `UI_PopupProgress("更新界面配置", pct, 0)`，百分比=已收片/总片 clamp 0..100；收齐/失败/离线自动关，缓存命中不弹，Cancel 收起后本轮不再弹；弹窗绑主页、离页回收。结果：通过｜证据：`panel_ui_json_progress` Passed（5s 仍弹、got 变化重置计时、>10s 关＋toast、不重弹、ready 关），Keil 全量重建 0 Error；10s 无进展由 C9/T7-1 补。
- 2026-11-23 **T6-1｜调试键切换 IO 调试页（R6）**：新增 `eKeyDebug`（`KEY_Debug`/模拟器 F6）；模块页保存 `s_ch`/`s_ch_row[]`/`focused_index` 后推入调试页，`ModulePage_Enter` 按一次性标志恢复通道/行号/焦点；调试页同键弹出。结果：通过｜证据：`panel_ui_debug_toggle` Passed（当时 72/76）、Keil 全量重建 0 Error；编辑态守卫由 C10/T7-2 补。
- 2026-11-24 **T3-3｜控制器 `PARAM_RESET` 接真实重置**：`cbParamReset` 由桩改为薄封装 `moduleParamDefaultAllExceptSys()`（与 UDP 0x26 同源）：逐模块填默认→端口占用重建→通配广播→`paramFlush()` 落盘；成功 `[0xAA]`、落盘失败 `[0x00][0][参数落盘失败(码)]`；模块 0 的 IP/端口与使能表保留。结果：通过（未上板）｜证据：EIDE 全量重建 exit 0/0 error（elf 1,452,472B）、grep“未实现/桩”为空、双端头当时 SHA 一致；关中断落盘数十 ms 可能丢 1~2 帧心跳。
- 2026-11-23 **T8-1｜对齐 GUI 行高亮断言**：`row_highlighted()` 改用 `UI_CompContentRect` 基准采样 `content.x+1` / 行底上方 1px；整行反白与名称区反白都命中，名称区反白不误采 value 区；补空矩形保护。结果：通过｜证据：本地 GUI ctest 76/76 全绿（`ui_core` 42＋`panel_ui` 34）、无其它右端采样；面板 `4be6ecb`＋GUI `3b95b18` 已推 origin，推送后的干净克隆复验当时未做。
- 2026-12-16 **归档整理｜旧规划迁移为 splan v2.5.1**：保留 frontmatter，把旧 `plan-doc:v1` 整理为 v2 规划＋框架说明＋本工作记录；旧任务记录、决策与变更台账迁入本文件，代码/构建/协议地图迁入框架说明。结果：完成｜证据：只读核对见下节；本次未改代码、未构建、未跑测试。
- 2026-12-16 **T9-1｜需求登记：字母数字混合参数输入**：用户补充新 type 的 `X000` 编码（字母＋三位数字，具体范围未定）或普通参数混合字母数字输入，并说明面板只有九宫格数字键。原“支持字母输入”占位扩为本功能；只读核对发现模型/存储/READ_WRITE 目前只承载 uint16，已记录值编码与交互方案待确认。结果：待澄清｜证据：用户需求描述与代码只读核对；本次未改代码、未构建、未跑测试。
- 2026-12-20 **splan tidy｜文档路径去本机化**：按用户要求，规划与维护文档不再写本机绝对路径或迁移前的 vault 路径；跨仓库引用改为仓库名和工作区内相对路径，vault 内引用改为相对链接，保证多机 Git 同步可移植。结果：完成｜证据：清理后规划与框架 lint 通过，本次只整理文档，未改代码、未构建、未跑测试。
- 2026-12-22 **T9-1｜需求澄清：新增 type 业务名字符串**：用户明确控制器 JSON 新增 `type:业务名`，该类型值为最多 10 个字符的字母数字混合字符串＋`'\0'`，READ 同值，支持大小写；九键映射 `2=ABC…9=WXYZ`。建议多击字母、F2 切换数字/字母、F3 切换大小写、约 1 秒候选超时，待用户确认。结果：待确认｜证据：用户需求描述与面板按键/编辑代码只读核对；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-1｜方案确认：默认大写、含 `'\0'`、仅字母数字、空串禁止**：用户确认 10 字节上限含结尾 `'\0'`（最多 9 个可见字符）、READ/WRITE 长度字段含 `'\0'`、字符集仅 `A-Z/a-z/0-9`、空串不允许；编辑态 `←` 退格删除、无光标移动，满 10 字节拒绝新增，候选计时不得阻塞主循环。T9-1 改为待实现任务；旧固件兼容门控仍待控制器确认。结果：方案已确认、待派｜证据：用户确认；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-1｜纠正：上限为 10 个可见字符**：用户明确“最多 10 个可见字符”；结尾 `'\0'` 另占 1 字节，总缓冲 11 字节，READ/WRITE 长度字段仍含 `'\0'`。本条更正上条误记的“10 字节含 `'\0'`、最多 9 个可见字符”；其余交互、字符集与空串规则不变。结果：方案已确认、待派｜证据：用户纠正；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-1｜范围收窄：仅面板端**：用户明确“不是双端，只要面板端”。T9-1 仅修改 `Panel_RTOS`，不修改 `Sorting_Controller`；控制器侧兼容门控与存储落点不在本任务。面板端仍按已确认的字符串语义与九键交互实现，任务保持进行中。结果：已派、仅面板端｜证据：用户纠正；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-2｜需求登记：进入模块设置时刷新使能状态**：用户要求进入模块设置界面时重新读取使能状态。只读核对确认：模块列表首次成功 `READ_ENABLE`（空载荷全量）后置 `s_en_loaded=1`，退出页面和再次进入均不清零，重进只显示缓存；F3 可手动全量重读，模块列表没有读取模块0。已登记 T9-2 待澄清：每次进入是用 `READ_ENABLE` 还是必须 `READ_VALS` 模块0，以及现在做/排期/只记录。结果：待澄清｜证据：用户需求与 `module_list_page.c`/`app_panel.c` 只读核对；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-2｜方案确认：每次进入模块设置页都读使能状态**：用户确认每次进入模块设置页都重新读取一次使能状态，采用 `READ_ENABLE` 空载荷全量读取所有模块 CH1/CH2，不用 `READ_VALS` 读取模块0。T9-2 从待澄清改为待派；刷新失败或离线保留上次显示值、首次未知显示 `○`，F3 手动刷新继续可用；仅面板端，不改控制器。结果：方案已确认、待派｜证据：用户确认；本次未改代码、未构建、未跑测试。
- 2026-12-22 **T9-2｜派活：进入模块设置时刷新使能状态**：用户要求直接派执行子 agent 实现并检查。已将 T9-2 标为进行中并派给 `t9-2-exec`：每次进入模块设置页（模块列表）且在线、参数就绪时发送 `READ_ENABLE` 空载荷全量读取，成功后更新圆圈；离线或失败保留上次显示值，首次未知显示 `○`；F3 手动刷新继续可用；补主机测试与模拟器/真机验证并更新框架说明；仅面板端，不改控制器。结果：进行中｜证据：已派子 agent；本次规划 AI 未改代码、未构建、未跑测试。
- 2026-12-22 **T9-2｜完成：进入模块设置时刷新使能状态**：子 agent `t9-2-exec` 在 `04_Application/ui_pages/module_list_page.c` 增加每次进入的刷新 pending：每次进入/返回列表页且参数就绪、在线时自动发 `READ_ENABLE` 空载荷；忙或离线不并发，旧请求在途时等回包完成后补发；成功更新所有模块 CH1/CH2 圆圈，失败/离线保留上次缓存、首次未知仍 `○`，F3 手动刷新仍可用。补 GUI 测试桩与 `panel_ui_enable_refresh` 场景，并更新框架说明。结果：完成（主机与模拟器验证，未真机）｜证据：GUI 重建后 ctest 78/78（新增场景 #56）；panel_model 1/1；04_Application/test 3/4（`app_panel_vals`、`app_json_cache`、`param_source_protocol` 通过，`panel_cmd` 因既有双端 `panel_cmd.h` 注释差异失败）；`git diff --check` 通过；未提交、未真机联调。
- 2026-12-22 **T9-1｜完成：`type:业务名` 字母数字混合参数输入（仅面板端）**：面板端已实现 11B（含 `'\0'`）模型/值池/READ-WRITE 收发与九键多击编辑（默认大写、F2/F3 模式、约 1s 非阻塞候选、`←` 退格、10 个可见字符上限、F1 清空、Enter 提交 WRITE、Cancel 丢弃、编辑态屏蔽查询/调试）；未修改控制器、共享协议头、运行开关/调试协议及 GUI 框架。框架说明 §2/§4/§5.3/§5.5/§6/§7、仓库 `AGENTS.md`、`02_Middleware/GUI/AGENTS.md` 与需求笔记已更新。结果：面板端完成（主机与模拟器验证），真机因无实体硬件待补｜证据：`panel_model` 1/1；GUI ctest 77/77（T9-1 回归时，新增 `panel_ui_text_input`；T9-2 后当前 78 项）；应用侧 `app_panel_vals`、`app_json_cache`、`param_source_protocol` 3/3 通过；真实窗口模拟器截图 `02_Middleware/GUI/build/verification/text_candidate.png`、`text_committed.png`、`text_limit.png` 验证候选反白、提交“已下发”与 10 字符拒绝；`panel_cmd` 因既有双端 `panel_cmd.h` 非逐字节一致失败，本次未改该头；未提交。
- 2026-12-22 **T9-3｜完成：JSON 解析失败提示**：子 agent `t9-3-exec` 让 `APP_PARAM_FAILED` 时首页标题常驻“解析失败”，顶部显示控制器版本与面板版本（空版本显示 `-`），保留 5 行菜单，列表改为 `y=60/h=100`；进“模块设置”留在主页并弹 BTN_OK 模态提示“解析失败”、解析原因及双端版本，不再显示“等待控制器...”；`WAITING`/其他状态恢复原布局与原提示，同 id 重复触发原地更新，离线时失败信息保持。新增 `04_Application/app/app_version.h` 的 `APP_GUI_VERSION "v1.0.0"` 供版本信息页与失败提示共用；未改控制器、业务名 READ/WRITE、共享协议头、规划/框架文档。结果：完成（主机验证；未跑 Keil 构建与真机，未提交）｜证据：GUI ctest 79/79（含新增 `panel_ui_parse_fail`，fixture `ui_parse_fail.json` 为 malformed，覆盖双版本常驻、布局、弹窗原因/版本、无“等待控制器”、离线保持、状态恢复、缺原因占位、同 id 原地更新）；`panel_model` ctest 1/1；`04_Application/test` 3/4（既有 `panel_cmd` 失败：双端 `panel_cmd.h` 注释差异，本次未改该头）。
- 2026-12-22 **T9-4｜本地提交：T9-1/T9-2/T9-3 汇总**：用户确认“全部提交”后，子 agent `t9-4-exec` 先在 GUI 子模块 `main` 提交 `9ee53d3be0a370ac4f4e5310210dedada8e8a867`，再在面板主仓 `develop` 提交 `e7efe14a7fdb7779b0dc1da1237086e728eb9e8e`；主仓包含 GUI gitlink `9ee53d3be0a370ac4f4e5310210dedada8e8a867`。未改代码内容、未 push。结果：完成（仅本地提交）｜证据：规划 AI 复核两仓 `git status --short --branch` 均干净且各 ahead 1；父仓 `git show --stat` 19 files +1156/-60，GUI 7 files +726/-8；`ls-tree HEAD 02_Middleware/GUI` 为 160000 @ `9ee53d3be0a370ac4f4e5310210dedada8e8a867`。
- 2026-12-22 **T9-1｜控制器端完成并推送**：用户要求控制器也实现 `type:业务名`，并在新分支提交、推送。控制器新增 `BUSINESS/业务名` 参数类型、JSON 字符串默认值与类型名、11B（含 `'\0'` 与补零）READ/WRITE、12B 独立存储槽、旧 uint16 布局迁移；为 8 个非 SYS 可见模块加入业务名默认值。结果：完成（控制器特性分支，尚未合入主干）｜证据：分支 `origin/S3/feature/0.0-业务名参数` 提交 `b48a9cd`；主机行为测试 PASS，165 个 ARM 源文件语法检查 0 失败，本地修正被忽略的 EIDE 构建参数后全量重建 0 error（FLASH 67.26%、RAM 56.98%）；既有 `APP/panel/my_protocol` 子模块指针改动未提交。
- 2026-12-25 **T9-1｜真机验收**：用户确认 `type:业务名` 字母数字混合参数输入已真机验收。结果：通过｜证据：用户确认；此前“无实体硬件待补验”的阻塞解除。
- 2026-12-25 **V-5｜真机验收**：用户确认参数重置已真机验收（主页→高级设置→重置的成功率、参数保留与断电保存）。结果：通过｜证据：用户确认；从任务队列移除。
- 2026-12-25 **V-4｜真机验收**：用户确认调试状态断链/重连已真机验收（断串口或重启面板后的调试状态与输出符合预期）。结果：通过｜证据：用户确认；从任务队列移除。
- 2026-12-25 **T9-1｜控制器端合并入主线**：用户要求“合并回去”。将已验证的 `S3/feature/0.0-业务名参数`（`b48a9cd`）以 `--no-ff` 合入 `S3/develop` 并推送 `origin`；合并提交 `517691d`，合并后树与特性分支完全一致，保留远端/本地特性分支，既有 `APP/panel/my_protocol` 子模块指针改动保持未提交。结果：完成｜证据：`origin/S3/develop` = `517691d`；`git diff S3/feature/0.0-业务名参数 HEAD` 为空；工作树仅余既有子模块改动。
- 2027-01-02 **Splan tidy**：用户确认清理。控制器已合并的 `S3/feature/0.0-业务名参数` 从规划 §3 活分支表移除（Git 分支不删）；框架基线刷新为面板 `develop` `e7efe14`（2026-12-22）、控制器 `origin/S3/develop` `517691d`（2026-12-25）；按用户确认移除 §0 的 T9-3 Keil 全量编译与真机补验等待项，不将其记为验收通过。结果：完成｜证据：用户确认“清理，不用保留”；规划 lint 通过。

## 2026-12-16 归档核对

- 面板仓 `Panel_RTOS`：`develop` = `origin/develop` = `4be6ecb0341702c51698ff59642f5922fc98d9d0`，工作树干净；submodule 为 GUI `3b95b18`、ZenButton `b6129bb`、my_protocol `8fa3cbf`，三者均为 `v1.0.0`。
- 控制器仓 `Sorting_Controller`：本地 `S3/develop` = `4957c041374f4ff9369d989835ebaa73211d2c3d`，工作树干净但落后 `origin/S3/develop` 1 个提交；origin tip = `7aa60c3f0172f6e43fa1dc5f32db71623e270821`（2026-11-27）。控制器侧 my_protocol gitlink 在 tip 仍为 `8fa3cbf`。
- 旧版 V-4 钉的控制器 `4692719` 在当前控制器所有本地/远端 ref 中均不可达；旧基线“双端 `panel_cmd.h` 逐字节一致”已失效：面板 blob `e1b76c9`，控制器当前 `15b3b34`，差异只有控制器少一行注释“运行开关模块无实现…”。`panel_cmd_test` 的 `same_text()` 只忽略 CR/LF，按代码会输出 `DIFF`（未实跑）。
- 控制器 `origin/S3/develop` 的 `panel.c` 已删除 `PANEL_CMD_SWITCH_SET` / `PANEL_CMD_SWITCH_GET` 回调注册（`7aa60c3`），头文件仍保留命令号；面板 `switch_page.c`、`app_panel.c` 与模拟器测试仍完整保留运行开关页。双端对“模块运行开关”的现状不一致，待用户决定去留。
- 面板当前 README 的“当前状态/已知限制”仍写旧的 27 场景、首页调试开关等，与当前代码/测试注册（`ui_core` 42＋`panel_ui` 34，调试开关在调试页）不一致；事实以代码与测试注册表为准。
- 同目录需求笔记 `261214支持字母输入.md`：创建 2026-12-14，截止 2026-12-15 17:30，状态“待办”，只有标题与编码/测试/合并待办，无需求正文与验收；按最新 splan 登记为待澄清任务 T9-1，未改笔记原文。

## 关键决策

> 以下 D1–D6 为旧规划决策台账，保留原编号供历史引用；新决策不再编号，直接追加。

| D | 决策 | 结论 | 任务 |
|---|---|---|---|
| D1 | 规划文档重建 | 以代码/测试为准重建基线，旧版已完成内容不迁移 | — |
| D2 | 照明键复用 | 不新增按键/页面；模块页聚焦行常驻提示，空备注 toast；仅模块页（触发键后改查询键，见 C8） | T1-1 |
| D3 | 调试状态同步 | 心跳回复携带 `active`；删 `DEBUG_STATE_EVT`；断链不自动退出 | T2-1/T2-2 |
| D4 | 参数重置入口 | 主页第 5 行→页内单行；一次确认；控制器回调薄封装现成的 `moduleParamDefaultAllExceptSys()`（原计划只留桩，按现成实现接线，见 T3-3） | T3-1/T3-2/T3-3 |
| D5 | 页面高亮方式 | 两页 `reverse_mode=eParamReverseName`（名称区反白）已提交并推送（面板 `11dc124`/`4be6ecb`，GUI `3b95b18`）；`row_highlighted()` 采样点改到名称区左下留白（T8-1），76 项测试本地全绿，远端已可取到同一提交 | T8-1 |
| D6 | 需求 intake 走场景 | 每条需求必须：①列 UI 状态（页面/编辑/列表操作态/阻塞弹窗/加载/在线/通道）②写功能×状态矩阵（做/吞/提示）③按用户真实动作序列走查 ④扫同类先例（如模块页 F1/F2/F3 的 editing 守卫、version_page 超时模式）⑤验收含负路径，不覆盖须明写原因并另立 | — |

## 历史变更台账（旧 C1–C13）

| C | 日期 | 类型 | 需求 | 内容 | 影响 | 处理 |
|---|---|---|---|---|---|---|
| C1 | 2026-10-30 | 新增 | R1 | 新增 `eKeyLight` 与照明键映射，模块页显示 `remark` | 任务/契约/测试/文档/机制 | T1-1 完成 |
| C2 | 2026-11-02 | 修改 | R2 | 调试状态改心跳同步；删 `DEBUG_STATE_EVT 0x0018`；断链不退出 | 任务/契约/测试/文档/机制 | T2-1/T2-2 |
| C3 | 2026-11-02 | 修改 | R2 | 取消旧原始版本串兼容，心跳只认结构化回复 | 契约/测试/文档 | T2-1 |
| C4 | 2026-11-02 | 新增 | R3 | 主页高级设置页与参数重置按钮，新增 `0x000C` | 任务/契约/测试/文档 | T3-1/T3-2 |
| C6 | 2026-11-20 | 修改 | R2 | T2-1 构建验收由“EIDE Target_1”改为“Keil 全量重建 0 error＋确认无新增源文件” | 任务/文档 | T2-1 完成 |
| C7 | 2026-11-20 | 修改 | R2 | T2-2 验收由“控制器全量构建 0 error”改为“`panel.c` 单文件编译 0 error＋双端 `panel_cmd` IDENTICAL”；控制器全量构建被既有问题阻塞（另立 T2-5） | 任务/测试/文档 | T2-2 完成 |
| C8 | 2026-11-23 | 修改 | R1 | 参数描述触发键由照明键改为“查询”键（板上 `KEY_Query` 此前未映射） | 任务/契约/测试/文档 | T1-2 |
| C9 | 2026-11-23 | 修改 | R5 | 补：拉取无进展 10s 自动关弹窗（原需求“一直等待控制器”就是卡死路径，属 R5 范围） | 任务/测试/文档 | T7-1 |
| C10 | 2026-11-23 | 修改 | R6 | 补：编辑态吞掉调试键（原需求动机“调试时查端口”，编辑参数正是主场景，属 R6 范围） | 任务/测试/文档 | T7-2 |
| C11 | 2026-11-23 | 修改 | R2 | 对齐实测：补登记 `DEBUG_INPUT_EVT 0x0016`/`DEBUG_READERS_EVT 0x0017`；V-4 钉具体哈希、V-5 补心跳中断与断电落盘检查 | 契约/任务/文档 | V-4/V-5 |
| C12 | 2026-11-24 | 修改 | R4 | 推送面板 `4be6ecb` 与 GUI `3b95b18` 到 origin（顺序 GUI→面板）；撤销“未推送”标注 | 任务/文档 | T4-4 |
| C13 | 2026-11-24 | 修改 | R4 | 三个子库各打 annotated tag `v1.0.0` 并推 origin；pin 语义从裸 SHA 改为 tag，升级纪律写入框架说明 | 契约/文档 | T4-5 |

## 历史需求归档索引

| 旧 R | 结果 | 去向 |
|---|---|---|
| R1 | 交付 | 参数备注查询（触发键已改查询键，见 C8）；见 §2 与 T1-1、V-1~V-3、T1-2 |
| R2 | 待真机 | 调试状态心跳同步；代码/主机测试见 T2-1/T2-2，真机待 V-4 |
| R3 | 待真机 | 高级设置与参数重置；代码/主机测试见 T3-1/T3-2/T3-3，真机待 V-5 |
| R4 | 交付 | 三个独立库 submodule 化并钉 `v1.0.0` tag；工程规则归框架说明，过程见 T4-1~T4-5 |
| R5 | 交付 | 开机 JSON 拉取进度弹窗、终态/无进展自动关；见 §2 与 T5-1、T7-1 |
| R6 | 交付 | 模块页调试键双向切换 IO 调试页并保留通道/行号/焦点（编辑态不响应）；见 §2 与 T6-1、T7-2 |
