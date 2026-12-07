# TileOP 传输入口整理与复核

日期：2026-12-06。当前手册入口为 [接口参考](TileOpReference/README.md)。本次更新本地库接口设计及核对台账。

## 接口变更

| 原入口 | 当前调用 | 合同归属 |
| --- | --- | --- |
| TLOAD_CUBE(dst, src) | TLOAD(dst, src) | [TLOAD](TileOpReference/TLOAD.md)，CUBE 目标默认 Zero |
| TLOAD_CUBE<Pad>(dst, src) | TLOAD<Pad>(dst, src) | Local CUBE 的显式 Pad 重载 |
| TMOV_CUBE_TO_SHARED_ND<PEMask>(dst, src) | TMOV<PEMask>(dst, src) | [TMOV](TileOpReference/TMOV.md)，SharedWritable 输出 |
| TMOV_SHARED_ND_TO_CUBE<PEMask>(dst, src) | TMOV<PEMask>(dst, src) | TMOV，完整 Local CUBE 输出；PEMask 默认15 |
| TSTORE_PART<PEMask>(dst, src) | TSTORE<PEMask>(dst, src) | [TSTORE](TileOpReference/TSTORE.md)，SharedReadable 输入；PEMask 默认15 |

四个专名页面已合入对应操作页。合并保留 Reader/Writer 角色、方向限制、布局、容量、有效形状、PEMask、padding、故障边界及示例。TLOAD 的显式 Pad 无默认模板实参，普通调用继续选择原有重载；Pad 重载约束目标为 CUBE。Shared 目标通过 SharedWritable 选择整数 PEMask 重载。

TCI_2D、TCI_ROW、TCI_COL 保留便利入口及同名查询页，TCI 页提供统一导航。二维及行列序列使用 CUBE 目标，普通 TCI 使用 RowMajor 单行目标；其类型及步长合同由序列公共规则维护。

八个 TSTORE_ATOMIC_* 保留规则地址原子读改写语义；TIMG2COL 保留独立块操作语义。

## 依据与范围

核对基线为 LinxISA 0.59.1 锁定的 PTO 规范 `a89a53d48f5708328be609fe2e6296ac8bdb4bc2`。重点回查 TLOAD.asl 的 CUBE Pad 编码、Shared TMOV 的方向合同及既有逐重载证据。接口名称与模板组织属于库设计。

官网上相对 PTO-ISA catalog 多出的16个名字按语义归类如下：

| 名称 | 分类 | 设计处理 |
| --- | --- | --- |
| TCI_2D、TCI_ROW、TCI_COL | 同一 TCI 指令的库入口；二维步长表达二维序列，ROW/COL 固定其中一个步长 | 保留独立 C++ 便利签名和查询页，并链接到 TCI 及其公共规则 |
| TLOAD_CUBE | TLOAD 的 Local CUBE 与 Pad 选择形式 | Pad 作为 TLOAD 的显式模板重载，默认调用继续使用 Zero |
| TMOV_CUBE_TO_SHARED_ND、TMOV_SHARED_ND_TO_CUBE | TMOV 的 CUBE/Shared 方向重载 | 并入 TMOV，根据目标和源角色选择方向 |
| TSTORE_PART | Shared TSTORE 的 PEMask 形式 | 并入 TSTORE 的 SharedReadable 重载 |
| TSTORE_ATOMIC_ADD/AND/DEC/INC/MAX/MIN/OR/XOR | BSTART.TSTORE 的不同原子读改写模式 | 保留各操作名和逐操作语义页 |
| TIMG2COL | 独立 BSTART.TIMG2COL 块操作 | 保留独立操作页 |

对照 catalog 判断的是名称归属与表达能力；它本身不提供这些额外 C++ 名称首次引入的历史。此文据此记录当前结构及操作语义，不给这些入口附加未经源码或提交记录证实的历史来源。

底层 builtin 的固定源码映射继续记录原 wrapper 名及来源提交；本轮统一的是库入口。历史审查记录保留当时名称，其页面链接指向当前合同。

## 自检结果

- 131个操作页、271条声明，覆盖固定 catalog 的119个操作；额外12项为3个TCI便利入口、8个原子写回入口及TIMG2COL。
- 131页均保持六节结构；本地Markdown链接文件存在，代码围栏配对。
- 合同台账声明、ID、引用及152个参考页指纹匹配。269条闭合，2条保留既有Shared提交身份缺口，见[核对表](TileOpContractLedger.md)。原重复TMOV入口对应的未闭合记录已归入统一TMOV。
- TLOAD显式Pad、默认Zero、Shared模板选择，以及TMOV各方向Reader/Writer角色逐项复核；保留Shared→CUBE完整目标要求。
- 矩阵声明回归检查通过：72条MX声明、396个模拟重载选择用例。

以上属于文档与声明检查。新库实现编译、ASL执行及硬件运行未执行。

## 结构规范复核（2026-12-06）

本轮覆盖全部 131 个操作页的标题顺序、声明位置、角色表、示例及页尾导航，复查 152 个参考页的本地链接和代码围栏。重点人工复核合并后的 TLOAD、TMOV 合同归属。

修正 TCVT 导航后的容量条款，将其归入合法组合；补充 TLOAD 重载选择表，将加载效果归入操作语义；将 TMOV 的实现验证细节集中记录于本节。函数签名和既有语义闭合状态保持原值。

TMOV 的固定测试 `PTO-AVS-BLOCK-SHARED-TMOV-COPIED-VIEW-021` 覆盖 Shared single 提交序列及再次执行的 ordinal；C++ 到同一生产位置、Sx 和动态 offset 的 lowering 仍需实现验证。跨调用点 first/middle/last 由 S-SUBMIT 跟踪。

补齐 TIMG2COL 的统一逐参数角色表；TPREFETCH 清除未声明的 gm_shape 模板参数名。TPREFETCH 仅有 GM 与标量参数，按规范使用参数表。最终检查：131 个操作页六节顺序、页尾导航及示例代码块通过；152 个参考页的本地链接（含标题锚点）与代码围栏通过；271 条声明与台账指纹匹配。结构规范开头同步改为持续验收要求。

本轮检查确认文档组织与引用一致性；未重新执行全部 ISA 语义核验，未编译或运行示例。既有 2 条 Shared 提交身份未闭合记录继续保留。
