# Droidspaces 内核补丁

供 `DROIDSPACES` 构建开关使用。目标是让内核在**不破坏 GKI KABI** 的前提下开启
`CONFIG_SYSVIPC` 等容器所需的配置项，从而让
[Droidspaces](https://github.com/ravindu644/Droidspaces-OSS)（LXC-like 容器运行时）
能在本内核上创建容器。

## 来源

补丁取自 [WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches)
的 `common/droidspaces/` 目录，上游提交 `70c394f16d82b0f85a4f07617630d82dde6d203c`。
功能要求对齐 Droidspaces 官方的
[Kernel-Configuration.md](https://github.com/ravindu644/Droidspaces-OSS/blob/main/Documentation/Kernel-Configuration.md)。

补丁作者：`nullptr-t-oss`、`lateautumn233` 等（见各文件 `From:`/`Signed-off-by:`）。
补丁本身是上游 Linux/GKI 源码的修改，遵循 GPL-2.0。

## 补丁清单

| 补丁 | 目标文件 | 解决的问题 |
| --- | --- | --- |
| `fix_sysvipc_kabi_1_2_3.patch` | `include/linux/sched.h` | 用 `ANDROID_KABI_RESERVE(1..3)` 槽承载 `sysv_sem`/`sysv_shm`，genksyms CRC 与真实布局**都不变** |
| `fix_sysvipc_kabi_3_4_5.patch` | `include/linux/sched.h` | 同上，改用 `(3..5)` 槽 |
| `fix_sysvipc_kabi_6_7_8.patch` | `include/linux/sched.h` | 同上，改用 `(6..8)` 槽 |
| `fix_sysvipc_kabi_a16-6.12.patch` | `include/linux/sched.h` | android16-6.12 专用版本（该代已无可用槽，改用 packed union 占位） |
| `fix_sysvipc_kabi_bypass_a16-6.12_below.patch` | `include/linux/sched.h` | 把 `sysvsem`/`sysvshm` 放进 `#ifndef __GENKSYMS__`，使 CRC 不变；**但字段真实插入，其后所有成员偏移整体后移** |
| `fix_abi_padding_for_posix_mqueue.patch` | `include/linux/sched/user.h` | 把 `user_struct.mq_bytes` 放进 `ANDROID_KABI_USE(1, ...)` 槽，避免 `CONFIG_POSIX_MQUEUE` 改变 `user_struct` 布局。GKI 5.10 及更低必打 |
| `0001-Return-ghost-task-if-task-is-null-and-is-requested-b.patch` | `kernel/pid.c` | `find_task_by_vpid()` 查不到任务且调用方是 `oplus_bsp_midas` 时返回哨兵 `ghost_task`，避免一加专有模块解引用 NULL 导致 **kernel panic** |
| `0001-Guard-USER_NS-for-non-root-users.patch` | `kernel/user_namespace.c` | 非 root 创建 user namespace 需 `CAP_SYS_ADMIN`，收紧 `CONFIG_USER_NS` 攻击面（可选，默认不打） |

## 选型规则：5.10 实证优先 bypass

路线之争理论上偏向槽位，但真机实测推翻了它：

- **槽位路线**（`N_N_N`）：字段落在冻结时预留的 `android_kabi_reserved` 槽里，`sizeof(task_struct)`
  与后续成员偏移都不变，理论上最安全。
- **bypass 路线**：靠 `__GENKSYMS__` 让 genksyms 看不到新字段，CRC 不变，但真实布局 `+24 字节`，
  `sched_class` 之后的成员偏移整体后移。

三个同内核、同 SUSFS（`088fd87d` = `v2.4.0`）的对照构建，唯一变量是 sysvipc 补丁方案：

| 构建 | Droidspaces | sysvipc 补丁 | 刷入结果 |
| --- | --- | --- | --- |
| #17 | On | `6_7_8` | **不开机** |
| #18 | Off | 无 | 可开机 |
| #19 | On | `bypass` | **可开机** |

结论：在 sm8475 / 5.10 上槽位方案会让真机起不来，bypass 才是可用解。因此 5.10 固定优先 `bypass`，
`6_7_8` 仅作候选兜底——理论上更安全不等于实际可用，**以真机开机为准**。

槽号不是内核版本号，而是目标 KMI 里 `task_struct` 尾部空闲的 `ANDROID_KABI_RESERVE` 编号。
选错会触发 `__ANDROID_KABI_CHECK_SIZE_ALIGN` 的编译期断言，或盖掉已被占用的槽。

构建脚本因此按下面的候选顺序，用 `patch -p1 --dry-run --forward -F 0` **实测**挑第一个能干净
应用的补丁，而不是硬编码版本映射（`-F 0` 是刻意的：fuzz 会把别的内核版本的上下文硬塞进来）：

| KMI | 候选顺序 | 附加补丁 |
| --- | --- | --- |
| android12 + 5.10 | `bypass` → `6_7_8` | `fix_abi_padding_for_posix_mqueue.patch` |
| android13 + 5.15、android14 + 6.1/6.6、android15 + 6.6 | `3_4_5` → `6_7_8` → `bypass` | 无 |
| android16 + 6.12 | `a16-6.12` → `bypass` | 无 |
| 其他 | `6_7_8` → `1_2_3` → `bypass` | 无 |

所有场景都会额外应用 ghost task 补丁（一加机型必需）。

## 已在 sm8475 / 5.10.226 上验证

目标树：`OnePlusOSS/android_kernel_common_oneplus_sm8475`，分支
`oneplus/sm8475_v_15.0.0_ace_pro`（内核 5.10.226）。`patch -p1 --dry-run --forward -F 0` 实测：

```
fix_sysvipc_kabi_6_7_8.patch                  Hunk #1 succeeded at 968  (offset -106 lines)
                                              Hunk #2 succeeded at 1382 (offset -131 lines)   零 fuzz
fix_sysvipc_kabi_bypass_a16-6.12_below.patch  checking file include/linux/sched.h            可应用
fix_abi_padding_for_posix_mqueue.patch        checking file include/linux/sched/user.h        可应用
0001-Return-ghost-task-...patch               kernel/pid.c Hunk #2/#3/#4 succeeded (offset -3/-3/-41)
0001-Guard-USER_NS-for-non-root-users.patch   kernel/user_namespace.c Hunk #1/#2 succeeded (-12/-16)
```

同树上 `1_2_3` 会在 `Hunk #2` 失败（槽 1 已被 `ANDROID_KABI_USE(1, void *pf_io_worker)` 占用），
`3_4_5` 需要 fuzz 2 才落位（说明它匹配的是 5.15 的上下文），`a16-6.12` 的 `Hunk #1` 直接失败。
所以 5.10 上 `6_7_8` 能干净应用，但真机不开机；可用解是 `bypass`（见上面的对照表）。

槽位路线（若选用）的成立前提是 `CONFIG_ANDROID_KABI_RESERVE=y`：该符号定义在
`drivers/android/Kconfig:77`（`default y`），合并 `gki_defconfig` 后自动生效。构建里有一道
断言守住这一点——一旦被 OEM 关掉，槽位会退化成"字段真插入 + CRC 改变"，必须在编译阶段拦下。

## 配套的 config

必需（官方白名单）：`SYSVIPC`、`SYSVIPC_SYSCTL`、`POSIX_MQUEUE`、`IPC_NS`、`PID_NS`、
`DEVTMPFS`、`NETFILTER_XT_MATCH_ADDRTYPE`；可选：`USER_NS`、`MACVLAN`、
`IP_NF_TARGET_REJECT`、`IP6_NF_TARGET_REJECT`、`NETFILTER_XT_TARGET_LOG`、
`NETFILTER_XT_MATCH_RECENT`。

**不要开** `CFS_BANDWIDTH` 与 `CGROUP_PIDS`：两者会 resize 调度器与 cgroup 结构体，改变
数千个导出符号的 CRC，而没有任何补丁覆盖——设备会直接 bootloop。代价只是
`--cpus` / `--pids-limit` 在容器里灰显，其余功能正常。

## 运行期注意

- SuSFS 与 Droidspaces 有已知冲突：需要在其设置里关掉 **"Hide sus mounts for all processes"**，
  否则容器起不来（与本目录补丁无关，是 SuSFS 的 mount 隐藏行为）。
- 开 `CONFIG_PID_NS` 后，`oplus_bsp_midas` 用虚拟 PID 查任务会拿到 NULL，这就是 ghost task
  补丁存在的原因；若某棵树的 `msm-kernel` 里根本没有该模块，补丁无害但空转。
- 补丁用 `--forward` 应用：重复执行会跳过而不是报错，CI 为一次性运行，手工重跑前请先
  `git status` 确认工作区干净。

## 不打的后果

- 不打 sysvipc KABI 补丁 + 开 `CONFIG_SYSVIPC`：`task_struct` 布局变化，genksyms 算出的
  CRC 与设备上预编译 vendor 模块记录的 CRC 不一致，模块加载时报
  `disagrees about version of symbol`，严重时无法开机。
- 只打 `CONFIG_POSIX_MQUEUE` 不打 `fix_abi_padding_for_posix_mqueue`：`user_struct` 尺寸变化，
  同样导致 CRC 失配。
- 不打 ghost task 补丁：一加机型在开启 PID 命名空间后触发 `oplus_bsp_midas` 空指针崩溃。